# Run & Build Guide

Practical cheat-sheet for running and building Wayera locally. Covers the **two frontend apps**
(consumer + studio, split 2026-06-22), the NestJS backend, and the FastAPI AI service.

> First-time setup details (env vars, DB) live in `docs/SETUP_GUIDE.md`. This doc is the
> day-to-day "how do I run/build X" reference.

---

## TL;DR — the commands you'll use most

```bash
# ── Frontend (cd Wander-waypoints) ─────────────────────────────
npm run start:consumer     # consumer app (B2C)  → http://localhost:4200
npm run start:studio       # studio app (agent CRM) → http://localhost:4200

npm run build:consumer     # build consumer (with SSR)
npm run build:studio       # build studio (static SPA)
npm run serve:ssr:consumer # run the built consumer SSR server → http://localhost:4000

# ── Backend (cd backend/backend-travel) ────────────────────────
docker compose up -d       # Postgres + Redis
npm run start:dev          # NestJS API → http://localhost:3000/api

# ── AI service (cd backend/ai-service) ─────────────────────────
uvicorn app.main:app --reload --port 8000   # FastAPI → http://localhost:8000
```

---

## Architecture & ports

| Service | Dir | Dev URL |
|---|---|---|
| Consumer app (B2C, **SSR**) | `Wander-waypoints/` (target `Wander-Waypoints`) | http://localhost:4200 (dev) / :4000 (SSR server) |
| Studio app (agent CRM, **SPA**) | `Wander-waypoints/` (target `studio`) | http://localhost:4200 |
| NestJS API | `backend/backend-travel/` | http://localhost:3000/api |
| FastAPI AI service | `backend/ai-service/` | http://localhost:8000 |
| Postgres + Redis | `backend/backend-travel/` (docker) | 5432 / 6379 |

---

## Frontend — the two-app split (important)

The Angular workspace (`Wander-waypoints/`) builds **two apps from one source tree**, plus a
shared library:

- **`Wander-Waypoints`** — the **consumer** app (welcome, home, trip-feed, AI planner, tools,
  marketplace, booking, profile…). **SSR is ON.** Entry: `src/main.ts`.
- **`studio`** — the **agent CRM** (dashboard, leads, clients, bookings, itineraries, team…).
  Pure SPA, no SSR. Entry: `src/main.studio.ts`.
- **`wander-library`** — Angular library (map/GPS component, models). **Both app builds depend on
  it**, so it must be built first — the `build:*` and `start` scripts handle this for you.
- **`projects/shared/`** — shared source (core services, guards, interceptors, environments),
  imported via the `@shared/*` path alias.

> Both apps currently use a **per-origin localStorage JWT** — cross-app single-sign-on is not wired
> yet. Logging into one does not log you into the other. (Deferred; see SESSION_LOG.)

### Run a dev server

```bash
cd Wander-waypoints

npm run start:consumer   # = ng serve Wander-Waypoints   → http://localhost:4200
npm run start:studio     # = ng serve studio             → http://localhost:4200
```

Run them on different ports if you want both at once:

```bash
npm run start:consumer -- --port 4200
npm run start:studio   -- --port 4300
```

> `ng serve` is **client-side only** (no SSR) — fine for normal development. To exercise SSR, use
> the build + serve flow below.

### Build

```bash
cd Wander-waypoints

npm run build:consumer   # ng build wander-library && ng build Wander-Waypoints (SSR output)
npm run build:studio     # ng build wander-library && ng build studio (static SPA)
npm run build            # alias for build:consumer
```
 Two ways to handle that:

  # Option A — rebuild once after each library change
  npx ng build wander-library

  # Option B (nicer) — auto-rebuild the library on save, in a SECOND terminal,
  # while your app dev server runs in the first:
  npx ng build wander-library --watch
Output:
- Consumer: `dist/wander-waypoints/` → `browser/` (static) + `server/` (SSR node server).
- Studio: `dist/studio/browser/` (static SPA — deploy as static files).

### Run the consumer SSR server (production-style)

```bash
cd Wander-waypoints
npm run build:consumer
npm run serve:ssr:consumer            # → http://localhost:4000
# custom port:
PORT=4123 node dist/wander-waypoints/server/server.mjs
```

Quick smoke test (server-rendered HTML, no JS):

```bash
curl -s http://localhost:4000/welcome | grep -o '<title>[^<]*</title>'
curl -s http://localhost:4000/tools   | grep -o 'ng-server-context="ssr"'
```

You should see the page `<title>` and `ng-server-context="ssr"` in the raw HTML.

### SSR notes / gotchas
- **Browser-only libraries** (leaflet) are loaded via dynamic `import()` guarded by
  `isPlatformBrowser`. Never add a top-level `import 'leaflet'` (or similar `window`-touching libs)
  to code in the eager/SSR path — it will crash SSR with `window is not defined`.
- **Prerendering (SSG):** the 8 `/tools/*` routes in `prerender-routes.txt` are prerendered to
  static HTML at build time (great for SEO); all other routes are on-demand SSR. If you add a tool
  page that fetches on init, guard that fetch with `isPlatformBrowser` or prerender will time out.

---

## Backend (NestJS API)

```bash
cd backend/backend-travel
cp .env.example .env        # first time — set JWT_SECRET, DB creds, etc.
docker compose up -d        # Postgres + Redis
npm install                 # first time
npm run start:dev           # http://localhost:3000/api  (watch mode)

npm run build               # production build
npm run lint
npm run test
```

Required env vars (crashes on startup if missing): `JWT_SECRET`, `DB_USERNAME`, `DB_PASSWORD`,
`DB_HOST`, `DB_PORT`, `DB_NAME`. `SEED_SECRET` doesn't crash startup but is functionally required —
every `/api/seed*` route fails closed (403) without it, no anonymous DB wipes. Optional:
`REDIS_PASSWORD`, `ALLOWED_ORIGIN` (prod), `GROQ_API_KEY`, `OPEN_ROUTER`, `FRONTEND_URL` + `MAIL_*`.
Generate a secret with `openssl rand -base64 32`.

Seed the database:
```bash
curl -X POST http://localhost:3000/api/seed
# if SEED_SECRET is set:
curl -X POST http://localhost:3000/api/seed -H "x-seed-secret: <your-secret>"
```

---

## AI service (FastAPI)

```bash
cd backend/ai-service
cp .env.example .env        # first time — set OPEN_ROUTER, GROQ_API_KEY
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000   # http://localhost:8000

curl http://localhost:8000/health
```

Fully on OpenRouter (off Gemini). `GROQ_API_KEY` is for audio transcription;
`OPENROUTER_WEB_SEARCH` (default true) toggles per-request web search.

---

## Typical full-stack session

```bash
# Terminal 1 — data + API
cd backend/backend-travel && docker compose up -d && npm run start:dev

# Terminal 2 — AI service
cd backend/ai-service && uvicorn app.main:app --reload --port 8000

# Terminal 3 — the app you're working on
cd Wander-waypoints && npm run start:consumer    # or start:studio
```

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `Cannot find module 'wander-library'` | Run `ng build wander-library` once (the `build:*`/`start` scripts do this). |
| `window is not defined` during SSR build/serve | A `window`-touching lib is imported at module level in the eager path — make it a dynamic, `isPlatformBrowser`-guarded import. |
| SSR prerender "did not render in 30 seconds" | A prerendered route fetches on init — guard that HTTP with `isPlatformBrowser` (the autocomplete/data loads after hydration). |
| Studio login redirects oddly | Cross-app SSO is not wired; log in on the studio origin directly. Studio is for agency users. |
| API 401 / CORS | Check `ALLOWED_ORIGIN` and that the JWT in localStorage matches the origin you're on. |
```
