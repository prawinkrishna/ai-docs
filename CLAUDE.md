# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Brand

**Name:** Wayera (rebranded from Rutera 2026-08-03, which was itself rebranded from Trekio 2026-07-17)
**Tagline:** "The new era of routes."
**Brand config:** `Wander-waypoints/projects/shared/src/core/brand.config.ts` — single source of truth for name, tagline, URLs. Future rename = change this one file. Backend emails mirror it at `backend/backend-travel/src/common/brand.constants.ts`.

## Current Status: Consumer Pivot

**Wayera is a consumer travel-content platform.** Anyone can browse and create itineraries without
logging in; monetization is affiliate links + ads, not agency subscriptions. Phase 1 (Itinerary
Studio, for travel agencies) and Phase 2 (social/consumer features) were both built and are
functionally complete, but **Studio is paused** — it's not the current product focus. Consumer
features are the active surface: destination guides, shareable trips, social (follow/like/comment),
affiliate monetization.

**Change log:** `.agent/CHANGELOG.md` — **read this at the start of every session** to understand recent changes and where work was left off.

**Auto-logging rule:** After completing any significant work in a session (new features, bug fixes, config changes), append a new dated entry to `.agent/CHANGELOG.md` with what was done and which files changed. Do this automatically — the user will never need to ask.

**See:** `.agent/PROJECT_CONTEXT.md` for full current status and roadmap — that file, not this section, is the source of truth for "what's the state of things right now."

---

## Architecture

```
wander/
├── Wander-waypoints/        # Angular 18 frontend (port 4200)
├── backend/
│   ├── backend-travel/      # NestJS API (port 3000)
│   └── ai-service/          # FastAPI Python service (port 8000)
```

### Frontend (Angular 18)
- **Structure**: Pages in `src/app/pages/`, shared components in `src/app/components/`, services in `src/app/core/`
- **Styling**: SCSS with design system (see `design-system-electric-horizon.md`)
- **UI Libraries**: Angular Material 18, Ionic 7

### Backend (NestJS)
- **Modules**: auth, users, trip, place, post, booking, agency, ai-gateway, pdf, itinerary, transport, seed, mailer, marketplace, and more
- **Database**: PostgreSQL 14 via TypeORM
- **Cache/Sessions**: Redis 7 (for JWT session invalidation, email verify tokens, rate limit state)
- **Auth**: JWT with Passport.js — secret from `JWT_SECRET` env var (crashes if missing)
- **Security**: helmet, @nestjs/throttler, forbidNonWhitelisted, bcrypt 12 rounds
- **API Prefix**: All routes under `/api`

### AI Service (FastAPI)
- **Purpose**: Trip generation via OpenRouter (multi-model; audio transcription via Groq Whisper — not Gemini directly)
- **Endpoints**: `POST /api/v1/generate-trip`, `POST /api/v1/generate-agent-trip`, `POST /api/v1/extract`
- **Security**: CORSMiddleware (ALLOWED_ORIGIN), `X-Internal-Key` gate on every `/api/v1/*` route (no rate limiting — removed 2026-10-28, see `.agent/CHANGELOG.md`)

---

## Development Commands

### Frontend
```bash
cd Wander-waypoints
npm run start          # http://localhost:4200
npm run build
npm run test
```

### Backend
```bash
cd backend/backend-travel
cp .env.example .env   # First time: configure env vars
docker compose up -d   # Start PostgreSQL + Redis
npm run start:dev      # http://localhost:3000
npm run lint
npm run test
```

### AI Service
```bash
cd backend/ai-service
cp .env.example .env   # First time: set GEMINI_API_KEY
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

### Seed Database
`SEED_SECRET` is now always required (every `/api/seed*` route fails closed unconditionally — a
prior fail-open pattern on `/seed`, `/seed/amsterdam`, `/seed/goa`, `/seed/youtube` meant the whole
DB could be wiped with an unauthenticated request if the var was ever left unset anywhere, including
in prod). Set it once in `.env` (any value for local dev):
```bash
curl -X POST http://localhost:3000/api/seed -H "x-seed-secret: your-secret"
```

**Production-safe seed routes** (allowed to run against prod, unlike the routes above — always
SEED_SECRET-gated, idempotent):
- `POST /api/seed/minimal` — wipes the DB, seeds only the India destination guide + the Goa demo trip.
- `POST /api/seed/community` — seeds ~18 synthetic community personas (`isSeedAccount: true` on the
  `user` row, generic handles/bios, illustrated DiceBear avatars — never presented as verified real
  travelers, no fabricated first-person reviews) and has them follow each other + like/comment on the
  existing public demo trips. Deliberately scoped to seed-owned content only — it never follows a real
  signup or engages with a real user's trip, so it can't be used to inflate a real person's numbers.
  Safe to call repeatedly; only fills in what's missing.
```bash
curl -X POST https://<prod-host>/api/seed/community -H "x-seed-secret: your-secret"
```

---

## Key Env Vars (Backend)

| Var | Required | Notes |
|-----|----------|-------|
| `JWT_SECRET` | **Yes** | Generate: `openssl rand -base64 32` |
| `DB_USERNAME` | **Yes** | PostgreSQL user |
| `DB_PASSWORD` | **Yes** | PostgreSQL password |
| `REDIS_PASSWORD` | No | Leave blank for local dev |
| `ALLOWED_ORIGIN` | Prod required | Frontend URL (`http://localhost:4200` locally) |
| `SEED_SECRET` | **Yes** | Every `/api/seed*` route fails closed without it — no anonymous DB wipes |
| `TYPEORM_SYNC` | No | `true` in dev only |
| `UNSPLASH_ACCESS_KEY` | No | Fallback photo for share-image slides (cover/day) with no real place/trip photo. No key = graphic-only fallback, never an error. Get one at unsplash.com/developers |
| `AI_SERVICE_INTERNAL_KEY` | **Yes, for `/tools/*`** | Shared secret with ai-service's `INTERNAL_API_KEY` (same value, both `.env` files) — every ai-service-proxied tool route (`compare`, `research`, `extras`, `destinations`) 500s without it, even the non-AI ones like Compare Destinations, since they're still routed through the same internal-auth'd proxy. Generate: `openssl rand -hex 32`. Restart **both** backend-travel and ai-service after setting it — ai-service's `--reload` doesn't pick up `.env` changes. |

---

## Design System

Use ONLY colors from `Wander-waypoints/design-system-electric-horizon.md` (Three-Color Rule: 60-30-10):
- **Primary (60%)**: `#48BB78` Mint Green (nav, headers, brand, buttons)
- **Secondary (30%)**: `#2D3748` Deep Charcoal (text, cards, structure)
- **Accent (10%)**: `#4299E1` Ocean Blue (CTAs like Book Now, links, badges)
- **Success**: `#48BB78` | **Warning**: `#ED8936` | **Error**: `#F56565`

Dark mode: class-based toggle (`.dark-theme`) + `prefers-color-scheme` fallback.
Spacing: 8-point grid. Border radius: 4/8/12/16/24/9999px.

---

## Key Context Files

| File | Purpose |
|------|---------|
| `.agent/PROJECT_CONTEXT.md` | **Start here.** Full current project context, status, and roadmap |
| `.agent/SESSION_LOG.md` | Rolling "what's done recently / what's next" tracker |
| `.agent/CONSUMER_STRATEGY.md` | Current product strategy (the consumer pivot, growth approach) |
| `.agent/MINDTRIP_GAP_ANALYSIS.md` | Competitive feature comparison vs. Mindtrip |
| `.agent/archive/` | **Historical, not current.** Phase 1/2 implementation plans — accurate record of what was built, but Studio (Phase 1's subject) is paused; don't treat these as active plans |
| `Wander-waypoints/design-system-electric-horizon.md` | Colors, spacing, typography |
| `docs/ARCHITECTURE.md` | Full architecture + security model |
| `docs/API_REFERENCE.md` | Complete API documentation |
| `docs/SETUP_GUIDE.md` | Local dev setup guide (first-time setup) |
| `docs/RUN_AND_BUILD.md` | Day-to-day run/build cheat-sheet (two frontend apps + SSR, backend, AI) |
| `backend/backend-travel/src/affiliate/affiliate.config.ts` | **Single source of truth for every affiliate partner** (domain + affiliate ID env var). Never hardcode a partner URL/ID anywhere else — add or change it here only, so all monetized links stay in one auditable place. |

---

## MCP Rules

Always use the Context7 MCP server to fetch live documentation when working with libraries, frameworks, or APIs.
