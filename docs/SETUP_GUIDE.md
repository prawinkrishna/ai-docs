# Setup Guide

Step-by-step instructions to run Wayera locally.

---

## Prerequisites

| Tool | Version | Check |
|------|---------|-------|
| Node.js | 18+ | `node --version` |
| npm | 9+ | `npm --version` |
| Python | 3.9+ | `python3 --version` |
| Docker | 20+ | `docker --version` |
| Docker Compose | 2+ | `docker compose version` |
| Angular CLI | 18+ | `ng version` (install: `npm i -g @angular/cli`) |

---

## 1. Clone & Structure

```bash
git clone <repo-url> wander
cd wander
```

Verify the folder structure:
```
wander/
├── Wander-waypoints/        # Frontend
├── backend/
│   ├── backend-travel/      # NestJS API
│   └── ai-service/          # FastAPI
└── docs/                    # Documentation
```

---

## 2. Configure Environment Variables

### Backend (`backend/backend-travel/.env`)

Copy the example file and fill in values:

```bash
cd backend/backend-travel
cp .env.example .env
```

Then edit `.env`:

```env
# Required — generate with: openssl rand -base64 32
JWT_SECRET=your-secret-key-here

# Database credentials (must match docker-compose)
# NOTE: DB_PORT is 5433 (not 5432) to avoid conflict with macOS native Postgres listener
DB_HOST=localhost
DB_PORT=5433
DB_USERNAME=prawin
DB_PASSWORD=prawin91
DB_NAME=traveldb

# Redis password (leave empty for local dev with no Redis password)
REDIS_PASSWORD=

# CORS — frontend origin allowed to call the API
ALLOWED_ORIGIN=http://localhost:4200

# Seed protection (optional for local dev — if set, POST /api/seed requires header)
SEED_SECRET=

# External API keys
GOOGLE_MAPS_API_KEY=your-google-maps-key
APIFY_TOKEN=your-apify-token

TYPEORM_SYNC=false
```

**Required env vars:** `JWT_SECRET`, `DB_USERNAME`, `DB_PASSWORD`
**Production required:** `ALLOWED_ORIGIN`, `REDIS_PASSWORD`, `SEED_SECRET`

### AI Service (`backend/ai-service/.env`)

```bash
cd backend/ai-service
cp .env.example .env
```

Then edit `.env`:

```env
GEMINI_API_KEY=your-gemini-api-key
ALLOWED_ORIGIN=http://localhost:3000
```

---

## 3. Start PostgreSQL + Redis

```bash
cd backend/backend-travel
docker compose up -d
```

This starts:
- **PostgreSQL 14** — exposed on **host port 5433** → container port 5432 (avoids macOS native Postgres conflict)
- **Redis 7** on port 6379 (with password from `REDIS_PASSWORD` in `.env`)

> ⚠️ **macOS Port Conflict**: macOS ships with its own PostgreSQL process that listens on `5432`. The `docker-compose.yml` maps the container to host port **5433** to avoid this. Always use `DB_PORT=5433` in your `.env`.

Verify they're running:
```bash
docker compose ps
# Should show db and redis containers as "Up"
```

Data is persisted in `./postgres_data/`.

---

## 4. Start the NestJS Backend (Port 3000)

```bash
cd backend/backend-travel

# Install dependencies
npm install

# Start in development mode (hot reload)
npm run start:dev
```

The backend will **crash on startup** if `JWT_SECRET`, `DB_USERNAME`, or `DB_PASSWORD` are missing — this is intentional.

Verify: `curl http://localhost:3000/api` should return `"Hello World!"`

### Seed Sample Data

`SEED_SECRET` is required — set any value in `.env` for local dev, every `/api/seed*` route fails
closed without it:

```bash
curl -X POST http://localhost:3000/api/seed \
  -H "x-seed-secret: your-seed-secret"
```

---

## 5. Start the AI Service (Port 8000)

```bash
cd backend/ai-service

# Create virtual environment (recommended)
python3 -m venv venv
source venv/bin/activate  # macOS/Linux
# venv\Scripts\activate   # Windows

# Install dependencies
pip install -r requirements.txt

# Start the service
uvicorn app.main:app --reload --port 8000
```

Verify: `http://localhost:8000/docs` shows the FastAPI Swagger UI.

### Getting an OpenRouter API Key
1. Go to https://openrouter.ai/keys
2. Create a new API key
3. Add it to `backend/ai-service/.env` as `OPEN_ROUTER`

(The service is fully on OpenRouter, not Gemini directly — a leftover `GEMINI_API_KEY` var is
ignored if present. Audio transcription uses Groq Whisper, `GROQ_API_KEY`.)

---

## 6. Start the Angular Frontend (Port 4200)

```bash
cd Wander-waypoints

# Install dependencies
npm install

# Start dev server
npm run start
```

Verify: `http://localhost:4200` shows the Wayera welcome page.

---

## 7. Verify Everything Works

### Quick Smoke Test

1. Open http://localhost:4200
2. You should see the dual-audience welcome page
3. Click "Sign Up Free"
4. Register with any email
5. After login:
   - **Explorer role** → lands on `/home`
   - **Agency admin role** → lands on `/studio/dashboard`

### Test API Directly

```bash
# Health check
curl http://localhost:3000/api

# Register a user
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"test","email":"test@test.com","password":"test123","role":"explorer"}'

# Login
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"test123"}'

# Use the returned token
export TOKEN="<access_token from login response>"

# Get profile
curl http://localhost:3000/api/users/profile \
  -H "Authorization: Bearer $TOKEN"
```

---

## Environment Variables Reference

### Backend (`backend/backend-travel/.env`)

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `JWT_SECRET` | **Yes** | — | JWT signing secret. Generate: `openssl rand -base64 32` |
| `DB_USERNAME` | **Yes** | — | PostgreSQL username |
| `DB_PASSWORD` | **Yes** | — | PostgreSQL password |
| `DB_HOST` | No | `localhost` | PostgreSQL host |
| `DB_PORT` | No | `5433` | PostgreSQL port — **use 5433** on macOS to avoid native Postgres conflict |
| `DB_NAME` | No | `traveldb` | Database name |
| `REDIS_PASSWORD` | No | — | Redis password (leave empty if Redis has no password) |
| `ALLOWED_ORIGIN` | Prod required | `true` (all) | Frontend origin for CORS. Required in production |
| `SEED_SECRET` | No | — | When set, `POST /api/seed` requires `x-seed-secret` header |
| `GOOGLE_MAPS_API_KEY` | No | — | For geocoding features |
| `APIFY_TOKEN` | No | — | For web scraping features |
| `TYPEORM_SYNC` | No | `false` | Set `true` only in dev to auto-sync schema |

### AI Service (`backend/ai-service/.env`)

| Variable | Required | Description |
|----------|----------|-------------|
| `OPEN_ROUTER` | **Yes** | OpenRouter API key for AI generation — the service is fully on OpenRouter, not Gemini directly; raises an error on first generation if missing |
| `ALLOWED_ORIGIN` | No | Origin allowed to call AI service. Default: `http://localhost:3000` |
| `GROQ_API_KEY` | If audio used | Groq Whisper key, for audio transcription |
| `GEMINI_API_KEY` | No | Deprecated — no longer used, safe to remove |

### Frontend (`Wander-waypoints/src/environments/environment.ts`)

The frontend config is hardcoded in TypeScript (not .env):
```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000/api'
};
```

---

## Common Commands

### Frontend
```bash
cd Wander-waypoints
npm run start              # Dev server at http://localhost:4200
npm run build              # Production build → dist/
npm run test               # Run unit tests
ng generate component xyz  # Generate a new component
```

### Backend
```bash
cd backend/backend-travel
npm run start:dev          # Dev server with hot reload
npm run start:prod         # Production server
npm run build              # Compile TypeScript
npm run lint               # ESLint
npm run test               # Unit tests
npm run test:e2e           # End-to-end tests
```

### AI Service
```bash
cd backend/ai-service
uvicorn app.main:app --reload --port 8000   # Dev server
python -m pytest                             # Run tests (if any)
```

### Database
```bash
cd backend/backend-travel
docker compose up -d       # Start PostgreSQL + Redis
docker compose down        # Stop services
docker compose logs -f     # View logs

# Connect directly with psql
docker exec -it <container_name> psql -U prawin -d traveldb
```

---

## Ports Summary

| Service | Port | URL |
|---------|------|-----|
| Angular Frontend | 4200 | http://localhost:4200 |
| NestJS Backend | 3000 | http://localhost:3000/api |
| FastAPI AI Service | 8000 | http://localhost:8000 |
| PostgreSQL (Docker) | **5433** | `postgresql://<DB_USERNAME>:<DB_PASSWORD>@localhost:5433/traveldb` |
| Redis | 6379 | `redis://:${REDIS_PASSWORD}@localhost:6379` |

---

## Troubleshooting

### "JWT_SECRET must be set" or "DB_USERNAME and DB_PASSWORD env vars are required"
The backend now crashes intentionally if critical env vars are missing.
→ Ensure your `.env` file exists and has these values set.

### "Port 3000 already in use"
```bash
lsof -i :3000
kill -9 <PID>
```

### "Cannot connect to database" / `database "traveldb" does not exist`

This is almost always a **macOS port conflict**. macOS runs its own native PostgreSQL on port 5432, which intercepts connections before Docker's container can respond.

**Fix:**
1. Confirm `docker-compose.yml` maps the db service to host port **5433**:
   ```yaml
   ports:
     - "5433:5432"
   ```
2. Confirm your `.env` has `DB_PORT=5433` (not 5432).
3. Restart Docker services:
   ```bash
   cd backend/backend-travel
   docker compose down && docker compose up -d
   ```
4. Verify the `traveldb` database exists inside the container:
   ```bash
   docker compose exec db psql -U prawin -d postgres -c "\l"
   ```
   If `traveldb` is missing, create it:
   ```bash
   docker compose exec db psql -U prawin -d postgres -c "CREATE DATABASE traveldb;"
   ```

Also check `DB_USERNAME` and `DB_PASSWORD` in `.env` match what Docker is using.

### "CORS error in browser"
- Check `ALLOWED_ORIGIN=http://localhost:4200` is in your `.env`
- Restart the backend after changing `.env`
- Check `environment.ts` points to `http://localhost:3000/api`

### "AI generation fails"
1. Check the AI service is running on port 8000
2. Check `GEMINI_API_KEY` is set in `backend/ai-service/.env`
3. Check the NestJS console for proxy errors

### "POST /api/seed returns 403 Forbidden"
If `SEED_SECRET` is set in `.env`, the seed endpoint requires the header:
```bash
curl -X POST http://localhost:3000/api/seed \
  -H "x-seed-secret: your-seed-secret"
```

### "npm install fails"
```bash
rm -rf node_modules package-lock.json
npm install
```

---

## Known Issues & Fixes Applied

### macOS PostgreSQL Port Conflict (Fixed 2026-03-03)

**Symptom:** `ERROR [TypeOrmModule] Unable to connect to the database` + `database "traveldb" does not exist` even when the Docker container is running.

**Root cause:** macOS runs its own native PostgreSQL on port 5432. NestJS connected to that instead of the Docker container, which has no `traveldb` database.

**Fix applied:**
- `docker-compose.yml` → changed `"5432:5432"` to `"5433:5432"`
- `backend/backend-travel/.env` → changed `DB_PORT=5432` to `DB_PORT=5433`

---

### TypeORM Entity Index Errors (Fixed 2026-03-03)

**Symptom:** `TypeORMError: Index contains column that is missing in the entity (BidMessage): bidId` and similar for `Bid` entity (`tripRequestId`, `agencyId`).

**Root cause:** TypeORM's class-level `@Index(['columnName'])` decorator requires that `columnName` be an explicit `@Column()` property on the entity. Using only `@JoinColumn({ name: 'columnName' })` on a relation is not sufficient.

**Fix applied:**

1. **`bid-message.entity.ts`** — Moved `@Index()` from class level to the relation property:
   ```typescript
   // Before (broken)
   @Entity()
   @Index(['bidId'])
   export class BidMessage { ... }

   // After (fixed)
   @Entity()
   export class BidMessage {
     @Index()
     @ManyToOne(() => Bid, (bid) => bid.messages)
     @JoinColumn({ name: 'bidId' })
     bid: Bid;
   }
   ```

2. **`bid.entity.ts`** — Added explicit `@Column()` properties for FK columns used in class-level `@Index`:
   ```typescript
   @ManyToOne(() => TripRequest, (tr) => tr.bids)
   @JoinColumn({ name: 'tripRequestId' })
   tripRequest: TripRequest;

   @Column()
   tripRequestId: string;  // ← added

   @ManyToOne(() => Agency)
   @JoinColumn({ name: 'agencyId' })
   agency: Agency;

   @Column()
   agencyId: string;       // ← added
   ```
