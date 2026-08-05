# Wayera Deployment Guide

## Architecture

```
                         Internet
                            |
              +-------------+-------------+
              |                           |
     Vercel (Frontend)           Render (Backend)
     Angular 18 SPA              NestJS API
     wander-waypoints-u8ct       trekio-api
              |                     |    |
              |                     |    +---> Render (AI Service)
              |                     |          FastAPI + OpenRouter
              |                     |          trekio-ai
              |                     |
              |              +------+------+
              |              |             |
           Neon (DB)    Upstash (Redis)
           PostgreSQL 17   Redis Cache
           Singapore       Singapore
```

---

## Service URLs

| Service | Production URL | Dashboard |
|---------|---------------|-----------|
| Frontend | `https://trekio-ai.vercel.app` (confusing name — it's the consumer frontend, not the AI service; worth renaming once the real domain is set up) | [Vercel Dashboard](https://vercel.com) |
| Backend API | `https://trekio-api.onrender.com` | [Render Dashboard](https://dashboard.render.com) |
| AI Service | `https://trekio-ai.onrender.com` | [Render Dashboard](https://dashboard.render.com) |
| Database | Neon pooler endpoint (see env vars) | [Neon Console](https://console.neon.tech) |
| Redis Cache | Upstash endpoint (see env vars) | [Upstash Console](https://console.upstash.com) |

---

## Platform Configuration

### Frontend — Vercel

The frontend is **two build targets over one source tree**:
- **consumer** (`Wander-Waypoints` target) — **SSR ON**; `/tools/*` prerendered (SSG). Build:
  `npm run build:consumer` → `dist/wander-waypoints/{browser,server}`.
- **studio** (`studio` target) — static SPA (agent CRM), `npm run build:studio`. Separate
  Vercel project. Cross-app SSO deferred (both use per-origin localStorage).

#### Consumer — SSR config (current `vercel.json`)

```json
{ "buildCommand": "npm run build:consumer", "framework": "angular" }
```

Vercel's Angular preset detects the SSR server output and wires the serverless render function;
static assets are served from `dist/wander-waypoints/browser`. No `/api` rewrite is needed — the
app calls the Render API directly via the absolute `apiUrl` in `environment.prod.ts`. **Do not add
an SPA `"/(.*)" → "/index.html"` rewrite** — it shadows SSR.

> ⚠️ **Validate on a Vercel PREVIEW deploy before promoting to prod.** This is a 3-project repo
> (`Wander-Waypoints`, `studio`, `wander-library`) with a custom library-first build, so confirm
> Vercel picks the consumer SSR output. Check the preview URL returns server-rendered HTML
> (`ng-server-context="ssr"`) and an unknown route returns **404** (NotFoundComponent sets it).

#### Fallback — plain SPA/CSR (the previously-working config)

If SSR detection misbehaves, revert `vercel.json` to the tested CSR setup:

```json
{
  "buildCommand": "ng build wander-library && ng build Wander-Waypoints --configuration production",
  "outputDirectory": "dist/wander-waypoints/browser",
  "framework": null,
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

CSR loses SSR/SEO for destination & trip pages but ships reliably.

| Setting | Value |
|---------|-------|
| **Repo** | `Wander-waypoints` |
| **Branch** | `develop` — verified against the live Vercel deployment 2026-07-13 (this doc previously said `trekio-v1`, which was wrong/stale) |
| **Node Version** | 22.x |

**Key files:**
- `vercel.json` — SSR build config (Angular framework preset)
- `projects/shared/src/environments/environment.prod.ts` — production API URL + feature flags
  (`featureBookingEnabled: false` → booking/marketplace hidden until payments ship)
- `angular.json` — build targets, budgets, SSR/prerender keys

**No environment variables needed** — the frontend has no secrets.

### Backend API — Render

| Setting | Value |
|---------|-------|
| **Repo** | `backend-travel` |
| **Branch** | `develop` — auto-deploys on every merge |
| **Runtime** | Node |
| **Build Command** | `npm install --include=dev && npx nest build` |
| **Start Command** | `node dist/main.js` |
| **Instance Type** | Free |
| **Region** | Singapore |

**Environment Variables:**

| Variable | Description | Required |
|----------|-------------|----------|
| `JWT_SECRET` | JWT signing key (generate: `openssl rand -base64 32`) | Yes |
| `DB_HOST` | Neon PostgreSQL host | Yes |
| `DB_PORT` | `5432` | Yes |
| `DB_USERNAME` | Neon database username | Yes |
| `DB_PASSWORD` | Neon database password | Yes |
| `DB_NAME` | Database name (default: `neondb`) | Yes |
| `DB_SSL` | `true` (required for Neon) | Yes |
| `REDIS_HOST` | Upstash Redis host | Yes |
| `REDIS_PORT` | `6379` | Yes |
| `REDIS_PASSWORD` | Upstash Redis password | Yes |
| `REDIS_TLS` | `true` (required for Upstash) | Yes |
| `ALLOWED_ORIGIN` | Frontend URL (for CORS) | Yes |
| `FRONTEND_URL` | Frontend URL (for email links) | Yes |
| `AI_SERVICE_URL` | AI service Render URL | Yes |
| `AI_SERVICE_INTERNAL_KEY` | Shared secret sent as `X-Internal-Key` on every ai-service call — must exactly match `INTERNAL_API_KEY` on the ai-service side (`trekio-ai`). Neither service boots without it. | **Yes** |
| `TYPEORM_SYNC` | `false` in production (use `true` only for initial schema creation) | Yes |
| `NODE_ENV` | `production` | Yes |
| `SEED_SECRET` | Every `/api/seed*` route fails closed (403) without this — no anonymous DB wipes | **Yes** |
| `APIFY_TOKEN` | Apify API token (for Instagram scraping) | Optional |
| `GOOGLE_MAPS_API_KEY` | Google Maps API key | Optional |
| `MAIL_HOST` | SMTP host (e.g., `smtp.gmail.com`) | For emails |
| `MAIL_PORT` | SMTP port (e.g., `587`) | For emails |
| `MAIL_USER` | SMTP username | For emails |
| `MAIL_PASSWORD` | SMTP password/app password | For emails |
| `MAIL_FROM` | From address (e.g., `Wayera <noreply@wayera.app>`) | For emails |
| `YOUTUBE_API_KEY` | YouTube Data API key | Optional |

### AI Service — Render

| Setting | Value |
|---------|-------|
| **Repo** | `ai-service` |
| **Branch** | `treakio-v1` |
| **Runtime** | Python 3 |
| **Build Command** | `pip install -r requirements.txt` |
| **Start Command** | `uvicorn app.main:app --host 0.0.0.0 --port $PORT` |
| **Instance Type** | Free |
| **Region** | Singapore |

**Environment Variables:**

> ⚠️ The service migrated **off Gemini onto OpenRouter**. `OPEN_ROUTER` is now the
> required LLM key — the service raises `RuntimeError` on the first generation if it's
> missing. A leftover `GEMINI_API_KEY` is ignored (not needed anymore).
>
> ⚠️ `OPENROUTER_MODEL` has **no code default** (removed deliberately — model choice is a
> cost/quality tradeoff, not something to silently default to). `app/core/config.py` fails
> fast at startup (`pydantic_core.ValidationError`) if it isn't set — same pattern as
> `JWT_SECRET` on the Nest side. Every deploy target (Render, and any local `.env`) must set
> it explicitly.

| Variable | Description | Required |
|----------|-------------|----------|
| `OPEN_ROUTER` | OpenRouter API key (LLM generation + streaming) | **Yes** |
| `OPENROUTER_MODEL` | Model slug to use, e.g. `openai/gpt-oss-120b:free` — no code default, startup fails without it | **Yes** |
| `INTERNAL_API_KEY` | Shared secret required as `X-Internal-Key` on every `/api/v1/*` route (except `/health`) — without it, this service is reachable by anyone on the internet, not just the NestJS gateway. Must exactly match `AI_SERVICE_INTERNAL_KEY` on `trekio-api`. | **Yes** |
| `ALLOWED_ORIGIN` | Backend API URL (for CORS) | Yes |
| `DEBUG` | `false` in production | Yes |
| `GROQ_API_KEY` | Groq Whisper key — required only for audio transcription | If audio used |
| `OPENROUTER_FALLBACK_MODEL` | Second model tried once if `OPENROUTER_MODEL` 404s/429s | Optional |
| `OPENROUTER_WEB_SEARCH` | `true`/`false` — web-search grounding for trending agent | Optional |
| `SCORING_V2` | `true`/`false` — bayesian/interest-fit/MMR place scoring vs. flat popularity | Optional |
| `GOOGLE_PLACES_API_KEY` | Google Places data (place lookup/coords) | Optional |
| `PERPLEXITY_API_KEY` | Perplexity (if used) | Optional |
| `OPENWEATHER_API_KEY` | Weather data | Optional |
| `GEMINI_API_KEY` | **Deprecated** — no longer used (safe to remove) | No |

### Database — Neon

| Setting | Value |
|---------|-------|
| **Provider** | AWS |
| **Region** | `ap-southeast-1` (Singapore) |
| **Postgres Version** | 17 |
| **Plan** | Free (0.5GB storage) |
| **Connection** | Pooled (`-pooler` in hostname) |
| **SSL** | Required (`sslmode=require`) |

### Cache — Upstash Redis

| Setting | Value |
|---------|-------|
| **Region** | `ap-southeast-1` (Singapore) |
| **Plan** | Free (10K commands/day) |
| **TLS** | Enabled (required) |

---

## Common Operations

### Applying schema changes

The project now has a **real TypeORM migration framework** (`src/migrations/`, run via
`npm run migration:run -d src/data-source.ts`). New schema changes should ship as a generated
migration (`npm run migration:generate`), not the `TYPEORM_SYNC` toggle below.

Render's **free instance tier doesn't support pre-deploy commands** (paid-tier only), so
`Start Command` (`node dist/main.js`) does **not** run pending migrations automatically —
there's no hook to run them before/during deploy. Until upgraded to a paid Render plan (or the
Start Command is changed to `npm run migration:run -d dist/data-source.js && node dist/main.js`,
which would run migrations on every boot — safe/idempotent, but no traffic-switch gate on
failure like a real pre-deploy hook), **new migrations must be run manually** against the prod
Neon DB after merging: pull the `DB_*` env vars from Render's dashboard into a local `.env`
(or export them inline) and run `npm run migration:run` from a machine with network access to
Neon (Neon is reachable from anywhere, not Render-network-locked).

**Historical schema changes** (before migrations existed, applied via the `TYPEORM_SYNC` toggle
— briefly set `TYPEORM_SYNC=true`, deploy, confirm the new objects exist, then set back to
`false`; sync is additive for new tables/columns but can occasionally drop or alter existing
ones, so a Neon branch/snapshot first is safer):
- `agency_members` table (Team & Roles).
- `destination` table extended: `highlights`, `gettingThere`, `money`, `health`, `festivals`,
  `scams`, `faq`, `affiliates`, `geo`, plus tree fields (`parentDestinationId`, `kind`, `path`,
  `orderIndex`) and the Part-A blocks.
- `trip`: `gettingThere`, `gettingBack`, `airportToHotel` (JSON journey fields).

> A proper TypeORM migration setup is the recommended next hardening step so schema changes
> stop relying on the sync toggle.

### Seed the Database
> ⚠️ `POST /api/seed` **wipes the entire database** then re-seeds base data. Never run it
> against a prod DB with real user data. After a full seed, also run `POST /api/seed/goa`
> (the demo trip is now folded into `seedAll`, but older deploys may not have that change).
```bash
curl -X POST https://trekio-api.onrender.com/api/seed \
  -H "x-seed-secret: <your-seed-secret>"
```

### Redeploy Frontend
Push to the `develop` branch of the Wander-waypoints repo. Vercel auto-deploys.

### Redeploy Backend / AI Service
Push to the `treakio-v1` branch of the respective repo — **unverified**, only the frontend's branch
was confirmed live (2026-07-13); double-check this against the actual Render dashboard before
relying on it, this doc has been wrong about branch names before.

### Rotate JWT Secret
1. Generate new secret: `openssl rand -base64 32`
2. Update `JWT_SECRET` in Render → trekio-api → Environment
3. Save → auto-redeploys
4. All existing user sessions will be invalidated

### Rotate Database Password
1. Go to Neon Console → Settings → Reset password
2. Update `DB_PASSWORD` in Render → trekio-api → Environment
3. Save → auto-redeploys

### Check Service Health
```bash
# Backend
curl https://trekio-api.onrender.com/api

# AI Service
curl https://trekio-ai.onrender.com/docs

# Database (via backend)
curl https://trekio-api.onrender.com/api/users
```

### View Logs
- **Render:** Dashboard → Service → Logs tab
- **Vercel:** Dashboard → Project → Deployments → click deployment → Logs
- **Neon:** Console → Monitoring

---

## Free Tier Limitations

| Service | Limitation | Impact |
|---------|-----------|--------|
| **Render** | Services sleep after 15 min of inactivity | ~50s cold start on first request |
| **Render** | 750 free hours/month (shared across services) | Two services = ~375 hrs each |
| **Neon** | 0.5GB storage | Sufficient for development/demo |
| **Neon** | Scales to zero when inactive | Brief cold start on first query |
| **Upstash** | 10K commands/day | Sufficient for low traffic |
| **Vercel** | 100GB bandwidth/month | Sufficient for most use cases |

---

## Deployment Lessons Learned

### 1. Angular Library Must Build First
The `wander-library` project must be built before the main app. Without it, Angular Material components imported through the library are unknown.
```
Build command: ng build wander-library && ng build
```

### 2. fileReplacements Required for Environment Swap
Angular 18 with the `application` builder does NOT auto-swap `environment.ts` with `environment.prod.ts`. This must be explicitly configured in `angular.json` under `configurations.production.fileReplacements`.

### 3. CSS Budget Limits
Default Angular budgets (`4kB` per component style, `1MB` initial bundle) were too small. Increased to `20kB` per component and `3MB` initial.

### 4. Vercel Proxy Timeout with Render Free Tier
Vercel's rewrite proxy times out before Render's cold start completes (~50s). Solution: call the backend directly from the frontend instead of proxying through Vercel.

### 5. Neon Requires SSL
Always set `DB_SSL=true` and configure TypeORM with `ssl: { rejectUnauthorized: false }`.

### 6. Upstash Requires TLS
Always set `REDIS_TLS=true` and pass `tls: {}` to ioredis options.

### 7. Render Needs `--include=dev` for NestJS
The `@nestjs/cli` is a devDependency. Render skips devDependencies by default. Use `npm install --include=dev` in the build command.

### 8. Render Uses Dynamic $PORT
Render assigns a port via `$PORT` env var. The start command must use it:
- NestJS: `node dist/main.js` (reads `process.env.PORT` in `main.ts`)
- FastAPI: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`

### 9. .env Files Must Never Be Committed
Both backend repos had `.env` files tracked in git with real secrets. Fixed by:
- `git rm --cached .env`
- Adding `.env` to `.gitignore` (with `!.env.example` exception)
- Setting real values in platform environment variables (Render dashboard)

---

## File Reference

| File | Purpose |
|------|---------|
| `Wander-waypoints/vercel.json` | Vercel build config + SPA routing |
| `Wander-waypoints/angular.json` | Angular build config (budgets, fileReplacements) |
| `Wander-waypoints/src/environments/environment.prod.ts` | Production API URL |
| `backend-travel/src/app.module.ts` | TypeORM config (DB host, SSL, sync) |
| `backend-travel/src/auth/auth/auth.service.ts` | Redis connection (host, port, TLS) |
| `backend-travel/src/ai-gateway/ai-gateway.service.ts` | AI service URL (from `AI_SERVICE_URL` env var) |
| `backend-travel/src/main.ts` | CORS, port, helmet config |
| `backend-travel/.env.example` | Template of required env vars |
| `ai-service/app/main.py` | FastAPI entry, dynamic port, CORS |
| `ai-service/app/core/config.py` | Env var loading (OpenRouter key, allowed origin) |
| `ai-service/.env.example` | Template of required env vars |
