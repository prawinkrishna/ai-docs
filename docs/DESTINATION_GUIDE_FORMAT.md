# Destination Guide Format

The reusable schema behind every destination guide (e.g. **India**). Author a new
destination by either:

- **Seed file** — copy `backend/backend-travel/src/seed/destination-template.seed.ts`,
  fill it in, and register it in `seed.service.ts` (see how `INDIA_COUNTRY` /
  `INDIA_CHILDREN` are wired), or
- **Admin UI** — `/admin/destinations/new`. Same fields; the editor pre-seeds one
  empty row per block and shows a completeness checklist.

The flagship worked example is `destination-india.seed.ts`.

## Where the pieces live

| Concern | File |
|---|---|
| Entity / columns | `backend/backend-travel/src/destination/entities/destination.entity.ts` |
| API DTO whitelist | `backend/backend-travel/src/destination/dto/destination.dto.ts` |
| Public read API | `backend/backend-travel/src/destination/destination.controller.ts` (`/resolve`, `/country-facts`, `/weather`) |
| Frontend model + service | `Wander-waypoints/projects/shared/src/core/service/destination.service.ts` |
| Public page render | `Wander-waypoints/src/app/pages/destinations/detail/destination-detail.component.*` |
| Admin editor | `Wander-waypoints/src/app/pages/admin/destinations/editor/*` |

## Identity, routing & the tree

- **Required:** `slug`, `name`, `regionSlug`, `regionName`.
- `kind` — `country | region | state | city | area` (drives breadcrumb + "Explore by…").
- **Tree:** set `parentDestinationId` to nest (e.g. Rajasthan under India). A child
  **inherits its parent's region**, and its `path` is the slug chain
  (`india/rajasthan`). Top-level nodes have `path === slug`. The seed service /
  admin service compute `path` for you.
- Public URL: `/destinations/:regionSlug/<path>` (e.g. `/destinations/asia/india`).
- `aliases` — free-text terms used to match public trips to this guide.
- `published` — must be `true` to appear publicly.

## Blocks (render order = jump-nav order)

Empty blocks are hidden automatically. Each block below maps to one section on the
page; the ⚓ id is its jump-nav anchor.

| Block | Shape (short) | ⚓ id |
|---|---|---|
| `quickFacts` | `{ icon?, label, value }[]` — hero strip | (hero) |
| `ratings` | `{ soloWomen, families, budget, food, transport, english }` 0–10 | (snapshot) |
| `atGlance` | `{ label, value }[]` — reference table | (snapshot) |
| `highlights` | `{ emoji?, title, blurb? }[]` — don't-miss | `highlights` |
| `sections` | `{ key, title, icon?, body, image? }[]` — free-form prose | each `key` |
| `geo` + city `lat/lng` | `{ lat, lng, zoom? }` — interactive Leaflet/OSM map | `map` |
| `seasons` | `{ name, verdict?, months?, blurb? }[]` — `verdict`: best\|good\|avoid | `seasons` |
| *(live)* weather | Open-Meteo current + 12-month climate (auto, needs `geo`) | `seasons` |
| `festivals` | `{ name, emoji?, months?, blurb? }[]` | `festivals` |
| `gettingThere` | `{ intro?, airports?: {name,code?,note?}[], tip? }` | `getting-there` |
| `food` | `{ intro?, items?: {name,emoji?,blurb?}[], tip? }` | `food` |
| `itineraries` | `{ duration, title?, route?, blurb? }[]` | `itineraries` |
| `transport` | `{ intro?, modes?: {name,icon?,price?,note?}[], tip? }` | `transport` |
| `accommodation` | `{ types?: {name,priceRange?,note?}[], tip? }` | `stay` |
| `budget` | `{ tiers?: {name,perDay?,note?}[], priceTable?: {item,price}[], tip? }` | `budget` |
| `money` | `{ cash?, cards?, atms?, tipping?, sim?, wifi?, tip? }` | `money` |
| `visa` | `{ summary?, checklist?: string[], note? }` | `visa` |
| `health` | `{ vaccinations?: string[], waterSafety?, commonIllnesses?, note? }` | `health` |
| `safety` | `{ items?: {label, level?, note?}[] }` | `safety` |
| `scams` | `{ items?: {title, how?, avoid?}[] }` | `scams` |
| `emergency` | `{ numbers?: {label, number}[], note? }` | `emergency` |
| `cities` | `{ name, emoji?, days?, blurb?, image?, mustDos?: string[], lat?, lng? }[]` | `cities` |
| `culture` | `{ dos?: string[], donts?: string[] }` | `culture` |
| `faq` | `{ q, a }[]` — accordion + **FAQPage JSON-LD** | `faq` |
| `affiliates` | `{ label, provider?, category?, url, note? }[]` — `rel="sponsored"` | `book` |

Notes:
- **Icons** are [Material Symbols](https://fonts.google.com/icons) names (e.g. `train`).
- **Map:** set the destination `geo` (center) and give each `cities[]` entry `lat`/`lng`
  to drop pins. Leaflet loads browser-side only (SSR-safe).
- **Live weather** is pulled automatically from Open-Meteo when `geo` is present and
  fails silently — never authored.
- **`children`** (full sub-guides) render as an "Explore" segment picker; `cities`
  are lightweight in-page stops. Use children for places that deserve their own page.

## SEO

The detail page sets per-destination meta + canonical, a `TouristDestination`
JSON-LD block (enriched with `geo`), and — when `faq` is present — a separate
`FAQPage` JSON-LD block for FAQ rich results. The page renders server-side (SSR) so
all authored content is in the crawled HTML.

## External/live data (keyless, fail-silent)

| Source | Used for | Endpoint |
|---|---|---|
| country.io + flagcdn | Country facts strip (flag, capital, currency, dial code) | `GET /api/destinations/country-facts?name=` |
| Open-Meteo | Live weather + 12-month climate normals | `GET /api/destinations/weather?lat=&lng=` |
| OpenStreetMap (Leaflet) | Interactive map tiles | client-side |
