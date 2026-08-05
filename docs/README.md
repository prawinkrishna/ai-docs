# Wayera - Project Documentation

Wayera is a **consumer travel-content platform** — anyone can browse and create itineraries without
logging in, discover destinations with AI, and connect socially. Monetization is affiliate links and
ads, not agency subscriptions.

An earlier phase of the product (the Itinerary Studio, for travel agents/B2B) was fully built and
still works, but is **paused** — not the current focus. See `.agent/PROJECT_CONTEXT.md` (in the
sibling `ai-docs` repo) for the full current status and `.agent/CONSUMER_STRATEGY.md` for why.

---

## Documentation Index

| Document | Description |
|----------|-------------|
| [Architecture](./ARCHITECTURE.md) | System architecture, tech stack, service communication, security model |
| [Setup Guide](./SETUP_GUIDE.md) | Step-by-step local development setup for all three services |
| [API Reference](./API_REFERENCE.md) | Complete REST API documentation with request/response examples |
| [Database Schema](./DATABASE_SCHEMA.md) | All entities, columns, relationships, and ER diagram |
| [Frontend Guide](./FRONTEND_GUIDE.md) | Angular app structure, pages, services, guards, components |
| [User Flows](./USER_FLOWS.md) | End-to-end user journeys for agents, consumers, guests |

---

## Quick Start

```bash
# 1. Set up environment files
cp backend/backend-travel/.env.example backend/backend-travel/.env
cp backend/ai-service/.env.example backend/ai-service/.env
# Edit both .env files with your secrets

# 2. Start PostgreSQL + Redis
cd backend/backend-travel
docker compose up -d

# 3. Start NestJS API (port 3000)
npm install
npm run start:dev

# 4. Start AI Service (port 8000)
cd ../ai-service
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000

# 5. Start Angular Frontend (port 4200)
cd ../../Wander-waypoints
npm install
npm run start

# 6. Seed sample data (SEED_SECRET is required — set any value in .env for local dev)
curl -X POST http://localhost:3000/api/seed -H "x-seed-secret: your-secret"
```

Open http://localhost:4200 in your browser.

See [SETUP_GUIDE.md](./SETUP_GUIDE.md) for full details and environment variable reference.

---

## Repository Layout

```
wander/
├── Wander-waypoints/          # Angular 18 frontend (port 4200)
│   ├── src/app/
│   │   ├── pages/             # Route-level page components
│   │   ├── components/        # Shared UI components
│   │   ├── features/          # Feature modules (AI planner)
│   │   └── core/              # Services, guards, interceptors
│   └── angular.json
│
├── backend/
│   ├── backend-travel/        # NestJS REST API (port 3000)
│   │   ├── src/
│   │   │   ├── auth/          # JWT authentication
│   │   │   ├── users/         # User management + social
│   │   │   ├── trip/          # Trips, sharing, itineraries
│   │   │   ├── booking/       # Booking management
│   │   │   ├── agency/        # Agency profiles
│   │   │   ├── ai-gateway/    # Proxy to AI service
│   │   │   ├── pdf/           # PDF generation
│   │   │   └── ...            # 15+ more modules
│   │   ├── .env               # Local secrets (git-ignored)
│   │   ├── .env.example       # Template with all keys, no real values
│   │   └── docker-compose.yml
│   │
│   └── ai-service/            # FastAPI Python service (port 8000)
│       ├── app/
│       │   ├── main.py
│       │   ├── services/      # OpenRouter, YouTube, transcription
│       │   └── models/        # Pydantic schemas
│       ├── .env               # Local secrets (git-ignored)
│       ├── .env.example       # Template with all keys, no real values
│       └── requirements.txt
│
├── docs/                      # This documentation
│   └── *.md                   # All docs
│
└── .agent/                    # Agent planning files
```

---

## Tech Stack at a Glance

| Layer | Technology |
|-------|-----------|
| Frontend | Angular 18, Angular Material 18, Ionic 7, Leaflet, SCSS |
| Backend API | NestJS 10, TypeORM, Passport.js (JWT), PostgreSQL 14 |
| Security | helmet, @nestjs/throttler, bcrypt (12 rounds) |
| Session store | Redis 7 (token invalidation) |
| AI Service | FastAPI, OpenRouter (multi-model), yt-dlp, slowapi |
| Database | PostgreSQL 14 (Docker) |
| PDF | Custom NestJS PDF generation (Puppeteer) |
| Maps | Leaflet + OpenStreetMap + Leaflet Geosearch |

---

## User Roles

| Role | Access | Default Route |
|------|--------|--------------|
| `guest` | Browse trips, view shared itineraries | `/home` |
| `explorer` | Full social features, bookings, AI planner | `/home` |
| `traveler` | Same as explorer | `/home` |
| `influencer` | Same as explorer + creator profile | `/home` |
| `agency_admin` | Itinerary Studio + all social features | `/studio/dashboard` |
| `admin` | Everything | `/studio/dashboard` |

---

## Security Highlights

- JWT secret, DB credentials, and Redis password are read from environment variables — the backend crashes on startup if missing
- Helmet sets security headers (X-Frame-Options, X-Content-Type-Options, etc.)
- Rate limiting: 60 req/min globally; auth endpoints stricter (10/15min for login, 5/hr for register)
- CORS restricted to `ALLOWED_ORIGIN` env var (required in production)
- Seed endpoints always require a matching `x-seed-secret` header (fails closed, `SEED_SECRET` env var is mandatory) — services like ai-service similarly require `X-Internal-Key` on every call
- bcrypt password hashing at 12 rounds
- `forbidNonWhitelisted: true` in ValidationPipe — unknown fields are rejected
