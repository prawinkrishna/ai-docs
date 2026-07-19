# Rutera Project Context

**Start here for "what's the state of things right now."** For session-by-session detail, see
`.agent/CHANGELOG.md` (append-only history) and `.agent/SESSION_LOG.md` (rolling recent-activity
summary). This doc is the current-state snapshot — keep it updated when the state actually changes,
not a running log of every change.

---

## Project Overview

Rutera is a **consumer travel-content platform**: anyone can browse and create itineraries without
logging in. Monetization is affiliate links (hotels, flights, tours, eSIM, insurance) and — planned —
ads, not agency SaaS subscriptions. See `.agent/CONSUMER_STRATEGY.md` for the full strategic
reasoning.

**Studio** (the Itinerary Studio for travel agencies — Phase 1) was fully built and is functionally
complete, but is **paused**, not the current product focus. Its routes/code still exist and work;
they're just not where active development happens. See `.agent/archive/` for its original plans.

---

## 🎯 Current Status (2026-07-13)

- **Consumer platform is the active product.** Destination guides (India is the flagship, live
  weather + map + affiliate links), shareable/social trips (public itineraries, follow/like/comment,
  notifications), AI + manual/past-trip creation wizard, profile with real photo upload.
- **Security hardening is done.** Auth guard fixed at its root (no more silent guest fallback), real
  refresh-token session architecture (15-min access + 30-day httpOnly-cookie refresh, Redis-backed
  rotation/revocation), every controller-level ownership/IDOR gap an app-wide audit found is fixed,
  password hashes can no longer leak via any `user` relation. Redis is now a **hard dependency** for
  auth — if it's down, login/register fail outright.
- **Affiliate monetization has real (if not-yet-official) links.** `backend/backend-travel/src/affiliate/affiliate.config.ts`
  is the single source of truth for every partner (domain + affiliate ID env var) — see the table
  below. No real affiliate IDs are set yet, so links work but don't earn commission until you drop
  real IDs into `.env`.
- **Not yet real**: payment processing. `Booking` has `paymentId`/`paymentStatus` fields but no
  Stripe/Razorpay SDK and no gateway/webhook verification — the existing 10% agency commission
  (`booking.service.ts`) is a number computed and stored on a row, not settled money.

For the full detailed trail of how it got here, read `.agent/CHANGELOG.md` top-down (newest first).

---

## Tech Stack

- **Frontend:** Angular 18, Angular Material, Ionic 7, SCSS (design system: `Wander-waypoints/design-system-electric-horizon.md`)
- **Backend:** NestJS 10, TypeORM, PostgreSQL 14, Redis 7 (ioredis)
- **AI Service:** Python FastAPI, OpenRouter (not Gemini directly — see `feature_ai_provider_architecture` in memory)
- **Security:** helmet, @nestjs/throttler, forbidNonWhitelisted, bcrypt (12 rounds), httpOnly refresh cookies

---

## Architecture

```
wander/
├── Wander-waypoints/        # Angular 18 frontend (port 4200) — own git repo
├── backend/
│   ├── backend-travel/      # NestJS API (port 3000) — own git repo
│   └── ai-service/          # FastAPI Python service (port 8000) — own git repo
├── docs/                    # Technical reference docs (this repo)
├── .agent/                  # Project status/planning docs (this repo)
└── CLAUDE.md                # Claude Code instructions (this repo)
```

This root folder (`ai-docs`) is a **separate, docs-only git repo** — it does not contain application
code. `Wander-waypoints/`, `backend/backend-travel/`, and `backend/ai-service/` are each their own
independent repos with their own history and remotes.

### Consumer routes (current, `Wander-waypoints/src/app/app-routing.module.ts`)
`/home` `/destinations` `/trip-feed` `/trip-details/:id` `/create-trip` `/onboarding` `/profile`
`/profile/:id` `/profile/edit` `/settings` `/booking` `/marketplace` `/ai-planner` `/import`
`/apply-as-agent` `/tools` `/place-details/:id` `/login` `/welcome` `/shared` `/pax-form`

Studio (agent) routes still exist under `/studio/*` in `studio-app-routing.module.ts` (separate
Angular build target) but are paused — check that file directly if you need them, not this doc.

---

## Required Env Vars

Full, current list lives in `backend/backend-travel/.env.example` and
`backend/ai-service/.env.example` — treat those as the source of truth, not a copy here (copies
drift). Highlights:

| Var | Required | Notes |
|-----|----------|-------|
| `JWT_SECRET` | **Yes** | Crashes on startup if missing |
| `DB_USERNAME` / `DB_PASSWORD` | **Yes** | Crashes on startup if missing |
| `REDIS_PASSWORD` | Prod / hard dep for auth | Login/register fail outright if Redis is unreachable |
| `ALLOWED_ORIGIN` | Prod required | Frontend URL, `http://localhost:4200` locally |
| `TYPEORM_SYNC` | Dev only | `true` locally; needs real migrations before a prod deploy with sync off |
| `SEED_SECRET` | No | Protects `/api/seed*` endpoints when set |
| `BOOKING_AFFILIATE_ID` / `SKYSCANNER_AFFILIATE_ID` / `GYG_PARTNER_ID` / `MMT_AFFILIATE_ID` / `AIRALO_AFFILIATE_ID` / `SAFETYWING_AFFILIATE_ID` / `TWELVEGO_AFFILIATE_ID` | No | All unset today — see `affiliate.config.ts` |

---

## Quick Commands

```bash
# Backend
cd backend/backend-travel
docker compose up -d        # Start PostgreSQL + Redis
npm run start:dev            # Start NestJS (port 3000)

# Frontend
cd Wander-waypoints && ng serve

# Seed database (wipes and reseeds — see gotcha_seed_demo_trips in memory)
curl -X POST http://localhost:3000/api/seed
curl -X POST http://localhost:3000/api/seed -H "x-seed-secret: your-seed-secret"  # if SEED_SECRET set
```

---

## Monetization

- **Agency bookings**: 10% platform commission (`PLATFORM_COMMISSION_PERCENT` in `booking.service.ts`),
  computed and stored per-booking — but no real payment gateway is wired up, so this is a tracked
  number, not settled money, today.
- **Affiliate links**: hotels (Booking.com), flights (Skyscanner/MakeMyTrip), tours (GetYourGuide),
  eSIM (Airalo), insurance (SafetyWing), trains (12Go) — all built, none have real affiliate IDs yet.
- **Creator economy** (future, not built): individual creators earning from bookings + selling
  premium guides. See Phase 3+ below.
- **Currency**: INR default, configurable per trip.

---

## 📋 Phase 3+ (Future)

- Payment gateway (Razorpay) — blocks real settlement for both agency commission and creator economy
- **Creator economy** — let any consumer (not just agencies) earn from their published itineraries:
  platform fee (10-20%) on premium/paid guide sales, and a commission split when a booking is made
  through a creator's trip. See `feature_creator_economy.md` in Claude's memory for the full gap
  analysis (what exists vs. what's needed).
- Agent marketplace & bidding
- In-app chat
- Roamy features (save spots from Instagram/TikTok)
- Push notifications
- Mobile app (Capacitor)
- Mobile responsiveness pass
- Deployment (nginx/Caddy + VPS or Render)
