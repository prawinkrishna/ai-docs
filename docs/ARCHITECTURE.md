# Architecture

## System Overview

Wayera follows a **three-service architecture**: an Angular SPA talks to a NestJS REST API, which delegates AI work to a FastAPI microservice.

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENT (Browser)                        │
│                     Angular 18 + Material UI                    │
│                        http://localhost:4200                    │
└────────────────────────────┬────────────────────────────────────┘
                             │  HTTP (REST)
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                     NESTJS API (backend-travel)                 │
│                        http://localhost:3000                    │
│                                                                 │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐          │
│  │   Auth   │ │  Trips   │ │ Booking  │ │  Agency  │   ...    │
│  │ (JWT)    │ │ + Share  │ │          │ │          │          │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘          │
│       │             │             │             │               │
│       └─────────────┴─────────────┴─────────────┘               │
│                             │                                   │
│                      ┌──────┴──────┐                            │
│                      │  TypeORM    │                            │
│                      └──────┬──────┘                            │
│                             │                                   │
│                  ┌──────────┴──────────┐                        │
│                  │  AI Gateway Module  │                        │
│                  └──────────┬──────────┘                        │
└─────────────────────────────┼───────────────────────────────────┘
              │               │
              ▼               ▼
┌──────────────────┐  ┌────────────────────────────────────────┐
│   PostgreSQL 14  │  │         FASTAPI AI SERVICE             │
│   (Docker)       │  │        http://localhost:8000            │
│   Port 5432      │  │                                        │
│                  │  │  ┌───────────┐  ┌────────────────────┐ │
│  Redis 7         │  │  │ OpenRouter│  │  YouTube + Audio   │ │
│  (Docker)        │  │  │  Service  │  │  Extraction        │ │
│  Port 6379       │  │  └─────┬─────┘  └────────────────────┘ │
│                  │  │        │                                │
│  Tables:         │  │        ▼                                │
│  - user          │  │  OpenRouter API (multi-model)           │
│  - trip          │  └────────────────────────────────────────┘
│  - booking       │
│  - agency        │
│  - place         │
│  - post          │
│  - ...22 total   │
└──────────────────┘
```

---

## Service Details

### 1. Angular Frontend (Wander-waypoints)

| Attribute | Value |
|-----------|-------|
| Framework | Angular 18.2.0 |
| UI Library | Angular Material 18, Ionic 7 |
| Styling | SCSS with design system tokens |
| Maps | Leaflet + OpenStreetMap + marker clustering |
| State | RxJS BehaviorSubjects in services |
| Auth | 15-min access JWT in localStorage (key: `wander_token`, an old internal name, not user-facing) + 30-day refresh token in an httpOnly cookie, silently refreshed via an interceptor |
| Port | 4200 |

**Key architectural decisions:**
- Lazy-loaded route modules for each page (code splitting)
- `SharedModule` exports NavbarComponent and common Material imports
- Guards control access: `authGuard` (allows guests), `authenticatedUserGuard` (no guests), `guestOnlyGuard` (login/register pages)
- Role-based UI: navbar, dashboard, and routing adapt based on `auth.service.isAgencyUser()` vs `isConsumerUser()`

### 2. NestJS Backend (backend-travel)

| Attribute | Value |
|-----------|-------|
| Framework | NestJS 10 |
| ORM | TypeORM with PostgreSQL driver |
| Auth | Passport.js JWT strategy |
| Rate limiting | `@nestjs/throttler` (60 req/min global; auth endpoints stricter) |
| Security headers | `helmet` middleware |
| Global prefix | `/api` |
| Port | 3000 |

**Module breakdown** (`ls backend/backend-travel/src/` is the source of truth — this list drifts, don't trust it blindly):

```
src/
├── auth/                # JWT login/register/verify/forgot-password + refresh-token session
├── redis/                # Global RedisModule (refresh-token store, rate-limit state)
├── users/                # CRUD + social (follow/unfollow, pending requests)
├── trip/                 # CRUD + sharing (tokens) + finalize + like/comment
├── place/                # CRUD + search proxy
├── destination/           # Destination guide tree (country/state/city), affiliate links
├── booking/               # CRUD + cancel + payment confirmation (no real gateway yet)
├── marketplace/           # Consumer bid/request flow
├── agency/                # Agency profile, stats, activity
├── agency-application/    # Admin-reviewed "become an agent" flow
├── ai-gateway/            # Proxy to FastAPI AI service
├── affiliate/              # Single source of truth for every affiliate partner (see affiliate.config.ts)
├── pdf/                   # PDF generation (download + preview)
├── itinerary/              # Day-wise itinerary items per trip
├── transport/              # Transport segments per trip
├── post/                   # Social posts with likes and comments
├── notification/            # In-app notifications (follow/like/comment)
├── messages/                # Agency-client messaging threads
├── documents/                # File uploads (multer, disk storage)
├── influencer/              # Influencer profiles
├── creator/                  # Creator-profile entity — schema only, not wired up (future creator-economy work)
├── geocoding/                # Location search, autocomplete, place details
├── weather/                   # Live weather (Open-Meteo) for destination guides
├── reviews/                   # Entity reviews (trips, places, drivers)
├── leads/                      # Agency lead/CRM tracking (Studio)
├── seed/                        # Database seeding with sample data
├── scraper/, youtube-scraper/, instagram-scraper/  # Web/social content extraction (admin-gated, SSRF-mitigated)
├── travel/, travelers/           # Travel paths/waypoints, traveler records
├── trip-place/, trip-jam/          # Trip-Place junction; trip-jam feature
├── automation/, tools/, visa-requirements/  # Misc supporting modules
└── mailer/                          # Nodemailer email service
```

**Authentication flow** (rewritten after a 2026-07-10 security audit — see `.agent/CHANGELOG.md`
"[2026-07-10 session 7]" for the full story):
```
Client sends: Authorization: Bearer <jwt_token>
                         │
                         ▼
              JwtAuthGuard (Passport)
                         │
              ┌──────────┴──────────┐
              │                     │
         Valid token           No/Invalid token
              │                     │
       Attach user to         Throw 401 Unauthorized
       request.user
       (from JWT payload)
```
Guarded routes now reject unauthenticated requests outright — there is **no more silent guest
fallback**. The handful of routes that genuinely want optional/guest access (public trip viewing,
ai-gateway) use a separate `OptionalJwtAuthGuard` explicitly, instead of every guarded route
defaulting to permissive behavior.

**Session/refresh architecture** (built the same session): access tokens are short-lived (15 min);
a 30-day refresh token lives in an httpOnly, `sameSite: 'strict'` cookie scoped to `/api/auth`, opaque
(not a JWT) and stored hashed in Redis (`refresh:<sha256(token)> → userId`), rotated on every use. The
frontend's `auth.interceptor.ts` silently refreshes on a 401 and replays the original request — the
user never sees a re-login prompt unless the refresh itself fails. **Redis is a hard dependency for
auth** as a result: if Redis is down, login/register fail outright rather than degrading gracefully.

### 3. FastAPI AI Service (ai-service)

| Attribute | Value |
|-----------|-------|
| Framework | FastAPI (Python) |
| AI Provider | OpenRouter (multi-model — not Gemini directly; audio transcription is Groq Whisper) |
| Rate limiting | None — removed 2026-10-28, see below |
| Port | 8000 |

**Endpoints:**
- `POST /api/v1/generate-trip` — Consumer trip generation (20/min per IP)
- `POST /api/v1/generate-agent-trip` — Agent itinerary with hotels, transport, pricing (INR) (20/min per IP)
- `POST /api/v1/extract` — Extract travel places from YouTube video audio

**How AI generation works:**
1. Frontend sends trip preferences to NestJS `/api/ai/generate-agent-trip`
2. NestJS AI Gateway validates the request, forwards to FastAPI
3. FastAPI builds a structured prompt with destination, duration, budget tier, interests
4. Prompt sent to OpenRouter, returns structured JSON
5. Response includes day-wise activities, hotel options, transport, pricing breakdown
6. NestJS creates Trip + Itinerary + Transport entities in PostgreSQL
7. Frontend navigates to the edit-itinerary page

---

## Data Flow Diagrams

### Agent Itinerary Creation

```
Agent fills form          NestJS validates         FastAPI builds prompt
(/studio/create)    →     POST /api/ai/       →    OpenRouter generates
                          generate-agent-trip       itinerary JSON
                                                         │
                                                         ▼
Agent edits itinerary     NestJS saves to DB      Structured response:
(/studio/edit/:id)   ←    Trip + Itinerary    ←   - days[] with activities
                          + Transport entities     - hotels[] with pricing
                                                   - transport segments
                                                   - budget breakdown
```

### Trip Sharing Flow

```
Agent clicks "Share"      NestJS generates        Client opens link
                    →     UUID shareToken    →     /shared/:token
                          stores on Trip            (no auth needed)

Client can:                                        NestJS returns:
- View itinerary                                   - Full trip data
- Approve / Request changes                        - Agency branding
- (If edit mode enabled) modify items              - Client status options
```

### PDF Export Flow

```
Agent clicks "Export PDF"     NestJS PDF module        Browser downloads
                        →     GET /api/pdf/       →    professional PDF
                              itinerary/:tripId         with agency branding
                              (JwtAuthGuard)
```

### Consumer Booking Flow

```
Consumer browses trips     Views trip details     Creates booking
(/trip-feed)          →    (/trip-details/:id) →  POST /api/bookings
                                                       │
                                                       ▼
Views in My Bookings      Booking created         Status: pending
(/booking)           ←    with pricing       ←    Awaiting payment
```

---

## Authentication & Authorization

### JWT Token Structure

```json
{
  "sub": "user-uuid",
  "username": "john",
  "email": "john@example.com",
  "role": "explorer",
  "iat": 1709123456,
  "exp": 1709127056
}
```

- **Expiry:** 15 minutes (was 1 hour before the 2026-07-10 refresh-token rework — a 30-day refresh
  token in an httpOnly cookie now handles staying logged in)
- **Secret:** `JWT_SECRET` environment variable (crashes on startup if missing)
- **Storage:** `localStorage` key `wander_token` (an old internal name that stuck — not user-facing, harmless to leave as-is)

### Role Hierarchy

```
admin
  └── agency_admin       → Studio (paused, not actively developed) + Social + All
  └── influencer         → Social + Creator profile
  └── traveler           → Social + Bookings
  └── explorer           → Social + Bookings (default for new users)
  └── guest              → Read-only browsing (anonymous token)
```

### Guard Matrix

| Guard | Who passes | Use case |
|-------|-----------|----------|
| `authGuard` | Everyone (guests get anonymous token) | Public pages: home, trip-feed, trip-details |
| `authenticatedUserGuard` | Logged-in users only (no guests) | Studio, settings, bookings, profile edit |
| `guestOnlyGuard` | Only unauthenticated users | Login, register, welcome page |

---

## Security

### Rate Limiting (NestJS — `@nestjs/throttler`)

| Endpoint | Limit |
|----------|-------|
| All endpoints (default) | 60 requests / 60 seconds |
| `POST /api/auth/login` | 10 requests / 15 minutes |
| `POST /api/auth/register` | 5 requests / 1 hour |
| `POST /api/auth/forgot-password` | 5 requests / 1 hour |

### Rate Limiting (AI Service)

None. slowapi was removed (2026-10-28) — it was keyed per-caller-user but every real call comes
from the NestJS gateway's internal retry logic, which could burn through its own quota faster than
the window could clear, causing a self-sustaining lockout (every retry both failed *and* consumed
another slot). The `/api/v1/*` routes are already closed to the public by `X-Internal-Key` (see
below); at current traffic levels NestJS's own throttler is the only limiter needed.

### Security Headers (Helmet)

The backend applies `helmet()` middleware which sets:
- `X-Frame-Options: SAMEORIGIN`
- `X-Content-Type-Options: nosniff`
- `X-DNS-Prefetch-Control: off`
- `Strict-Transport-Security` (in HTTPS environments)
- Content Security Policy and others

### CORS

```
Backend allowed origin: ALLOWED_ORIGIN env var (http://localhost:4200 in dev)
Allowed methods:        GET, POST, PUT, DELETE, PATCH, OPTIONS
Allowed headers:        Content-Type, Authorization, x-seed-secret
```

In production, `ALLOWED_ORIGIN` is required or the backend refuses to start.

### Seed Endpoint Protection

`POST /api/seed` (and `/api/seed/amsterdam`, `/api/seed/youtube`) are:
- Blocked entirely in `NODE_ENV=production`
- Protected by `x-seed-secret` header when `SEED_SECRET` env var is set

---

## External Services

| Service | Purpose | Config |
|---------|---------|--------|
| OpenRouter | AI trip generation (multi-model) | `OPEN_ROUTER` key in ai-service/.env |
| Groq (Whisper) | Audio transcription | ai-service/.env |
| Google Maps API | Geocoding, place details | `GOOGLE_MAPS_API_KEY` in backend .env |
| Nodemailer | Email verification, password reset | SMTP config in mailer module (Resend migration planned — not done yet) |
| OpenStreetMap | Map tiles in frontend (free, no key) | Leaflet default provider |
| Open-Meteo | Live weather + climate normals for destination guides (free, no key) | `destination.service.ts` |
| Affiliate partners (Booking.com, Skyscanner, GetYourGuide, etc.) | Monetization links | `affiliate/affiliate.config.ts` — single source of truth, no real IDs set yet |

---

## Design System

The frontend follows the **Electric Horizon** design system defined in `Wander-waypoints/design-system-electric-horizon.md`.

**Colors** (Three-Color Rule: 60-30-10 — see `CLAUDE.md`, the authoritative source; this section
previously listed a different, wrong palette):
- Primary (60%): `#48BB78` Mint Green — nav, headers, brand, buttons
- Secondary (30%): `#2D3748` Deep Charcoal — text, cards, structure
- Accent (10%): `#4299E1` Ocean Blue — CTAs (Book Now), links, badges
- Success: `#48BB78` | Warning: `#ED8936` | Error: `#F56565`

**Spacing:** 8-point grid (8, 16, 24, 32, 40, 48...)

**Border Radius:** 4 / 8 / 12 / 16 / 24 / 9999px

**Typography:** System font stack, weights 400/500/600/700
