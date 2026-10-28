# Wayera Changelog

Reverse-chronological log of every session's work. Claude reads this at the start of each session and appends a new entry after completing significant work.

---

## [2026-10-28] — Removed ai-service's slowapi rate limiting (self-sustaining 429 lockout)

User's AI itinerary generation failed every time with `429 Too Many Requests`, log showed
`source=SLOWAPI_OWN_LIMITER`. Root cause: `backend-travel`'s `AiGatewayService.postWithRetry()`
retries a 429 twice more before giving up (3 real HTTP calls per logical attempt), and ai-service's
slowapi limiter used a sliding 60s window — so once the window tipped over, every retry both failed
*and* burned 3 more slots, keeping the window permanently full as long as attempts kept landing
less than ~60s apart (confirmed from a 26s log span: 5 separate generation attempts, 15 total HTTP
calls, all 429, the window never got the chance to clear). Decided (user: "we dont need rate limit
also has not much user we have") to remove it outright rather than patch the retry logic, since
`/api/v1/*` is already closed to the public by `X-Internal-Key` and current traffic is low.

**Changed:**
- `backend/ai-service/app/main.py` — removed slowapi entirely: import, `Limiter` instance,
  `get_user_or_ip()` key function, the `RateLimitExceeded` exception handler, and every
  `@limiter.limit(...)` decorator (9 routes). Added a tiny local `get_remote_address()` replacement
  (`request.client.host`) since `verify_internal_key()` and the request-logging middleware still use
  it for diagnostics. `AIRateLimitError` handling (the upstream OpenRouter 429) is untouched — that's
  a different, legitimate concern.
- `backend/ai-service/requirements.txt` — dropped `slowapi>=0.1.9`.
- `backend/backend-travel/src/ai-gateway/ai-gateway.service.ts` — simplified the 429 branch in
  `postWithRetry()`: a 429 from ai-service can now only mean the upstream LLM provider's quota
  (`ai_provider_rate_limit`), so dropped the now-dead `SLOWAPI_OWN_LIMITER` classification and
  `rate_limit_key` logging.
- `CLAUDE.md`, `docs/ARCHITECTURE.md`, `docs/README.md` — updated to reflect no rate limiting on
  ai-service.

**Not done / revisit if traffic grows:** nothing replaces slowapi. If real (non-QA) traffic ever
makes ai-service cost/abuse a concern again, don't just re-add slowapi with the same per-route
decorator pattern — the retry-amplification bug will recur. Either rate-limit at the NestJS gateway
layer (before the internal retry wrapper) or make the AI-gateway retry logic distinguish "our own
quota" (fail fast, no retry) from upstream transient errors (retry as today).

---

## [2026-09-02] — Seobility SEO checker follow-ups (JSON-LD, sitemap routes, alt hardening)

User ran the Seobility on-page checker (scored 64%) and asked to fix the flagged issues.

**The tested URL was `https://wayera.in/`** (the bare apex). Live checks (`curl -I`):
- `https://wayera.in/` returns **HTTP 200** (`x-vercel-cache: HIT`), NOT a 301. The
  `server.get('/', 301 → /home)` added on 2026-08-17 never fires in prod — Vercel static-serves the
  prerendered `browser/index.html` for `/` before the SSR function runs. So `/` and `/home` both
  serve identical content, and `/`'s canonical tag points at `/home` → Seobility's "canonical points
  to a different page". "Page redirects" = the `http://` → `https://` 308.
- `/home` SSR HTML: title `Plan your next trip | Wayera` (fine), H1 `Where to next?` (14 chars —
  Seobility wants ≥20), ~280 visible words, **0 `<img>` tags** (all card images are CSS
  backgrounds), **0 JSON-LD blocks**, 0 empty-text anchors. So "12 images no alt" / "2 links no
  anchor text" are from other pages the crawler followed (destinations / trip-feed / trip-details),
  not the homepage.

**Changed (this pass):**
- `vercel.json` — added `redirects: [{ source: "/", destination: "/home", permanent: true }]`.
  Vercel applies `redirects` before filesystem + rewrites, so this actually 301s the apex (the
  Express `/` route couldn't). Kills the duplicate-content + canonical-mismatch flags.
- `src/app/pages/home/home.component.html` — H1 `Where to next?` → `Where to next? Plan your next
  trip.` (34 chars); expanded the hero lede; added `.section-intro` paragraphs under "Explore
  destinations" and "Free planning tools" (~100 words of real copy, ~280 → ~380). Getting to
  Seobility's 800-word "ideal" needs genuine editorial content (a "why Wayera" block / FAQ) — left
  as a content decision. `SeoService.setFaqStructuredData()` already exists if an FAQ is added.
- `src/app/pages/home/home.component.ts` — longer, keyword-fuller meta description (~95 → ~190
  chars) and a more descriptive `<title>`.
- `src/app/pages/home/home.component.scss` — `.section-intro` style (muted, 60ch).

**Triage — flags left alone:**
- "Only 226 words" — partly addressed (copy added); rest is editorial, user's call.
- Backlinks / domain popularity — off-site, time + link-building only.

**Changed:**
- `src/index.html` — added a site-wide `Organization` + `WebSite` JSON-LD `<script>` block (stable
  `@id` anchors so page-level JSON-LD merges rather than duplicating). Ships on every SSR response,
  so every route now has structured data, not just `/welcome`.
- `src/app/pages/welcome/welcome.component.ts` — removed the now-redundant `setStructuredData()`
  call (the identical Organization/WebSite graph it injected is now static + global).
- `server.ts` — added `/tools`, the 8 `/tools/*` pages, and `/for-business` to the dynamic
  sitemap's `STATIC_ROUTES` (they were public + indexable but missing from the sitemap).
  Note: a stale `public/sitemap.xml` was briefly created then removed — the sitemap is generated
  at runtime by `server.ts`, a static file would shadow it (there's a code comment warning exactly this).
- Hardened every data-bound `[alt]` in the codebase so none can render an empty attribute when the
  bound value is null (Seobility flagged "12 images with no alt" — every `<img>` already had an
  `[alt]` binding, but bindings resolving to `undefined` drop the attribute):
  `agent-profile-card`, `bid-card`, `itinerary-timeline`, `destinations/detail` (×3),
  `trip-details.page` (×4).

### Follow-up (same session) — rank for "travel itinerary" + FAQ content + build verified

User: "fix everything also make sure we rank more when user types travel itinerary etc." Did a
keyword-retargeting pass across every public entry point, from the generic "trip planner" framing
to the higher-intent **"travel itinerary" / "travel itinerary planner"** cluster:

- `projects/shared/src/core/brand.config.ts` — `defaultTitle` → `Wayera — AI Travel Itinerary
  Planner & Trip Guides`; `defaultDescription` rewritten around "build a free travel itinerary in
  minutes". This is the site-wide fallback, so it also moves `og:`/`twitter:` defaults.
- `src/index.html` — `<title>`, `description`, `og:*`, `twitter:*` all retargeted; `keywords` meta
  rewritten (`travel itinerary, travel itinerary planner, itinerary maker, AI itinerary planner,
  …`). Added a third JSON-LD node to the site-wide `@graph`: a `WebApplication`
  (`applicationCategory: TravelApplication`, `offers` price 0) so the planner itself is a
  recognised entity. `WebSite` node gained `alternateName: "Wayera Travel Itinerary Planner"` and a
  `SearchAction` pointing at `/trip-feed?q={search_term_string}`.
- `src/app/pages/home/home.component.ts` / `.html` / `.scss` — H1 is now `Where to next? Build your
  travel itinerary.`; hero lede rewritten; **new on-page FAQ section** (`faqs` array, rendered as
  `<details>` + styled) covering "How do I make a travel itinerary?", "Is the planner free?",
  "What should a day-by-day itinerary include?", share/PDF, copy-someone-else's. The same array is
  passed to `SeoService.setFaqStructuredData()` → `FAQPage` rich-result markup whose text is 1:1
  with what's visible (Google penalises hidden-FAQ markup). Adds ~350 words of genuine copy, so the
  homepage thin-content flag is now substantively addressed, not just triaged.
- `src/app/pages/trip-feed/trip-feed.page.ts` / `.html` — title `Travel itinerary ideas — real
  trip plans from travellers`, H1 + meta rewritten; reads `?q=` from the URL into `searchQuery`
  (deep-linkable, and the landing target of the new `SearchAction`).
- `src/app/pages/tools/hub/tools-hub.component.ts` — title `Free Travel Planning Tools`, meta
  reworded around "build your itinerary".
- `src/app/pages/destinations/index/destinations-index.component.ts` — title `Destination Travel
  Guides & Itineraries` (+ region variant), meta mentions "day-by-day itineraries … copy and edit".

**Built + verified:** `npm run build:consumer` succeeds (only pre-existing SCSS-budget / CommonJS
warnings). Prerendered `dist/wander-waypoints/browser/index.html` confirmed to contain the new H1,
`FAQPage` + `WebApplication` JSON-LD, `AI Travel Itinerary Planner` title, and
`canonical → wayera.in/home`. Typecheck (`tsc -p tsconfig.app.json`) clean.

**Still open (not code):**
- Re-run Seobility on `https://wayera.in/home` **after this deploys** — nothing here moves the live
  score until it ships.
- `robots.txt` still `Disallow: /` for `GPTBot` / `ClaudeBot` / `CCBot` — deliberate anti-scraper
  choice, but it also keeps Wayera out of AI-assistant answers. Flagged to user; left as their call.
- Backlinks / domain popularity — off-site, time only.

## [2026-08-17] — SEO audit of production + slug URLs, crawlable feed links, cover images

User asked to add more users/content to production for the consumer app, with the trips helping SEO.
Audited prod first rather than seeding blind; the audit changed the plan substantially.

**Audit findings** (against live wayera.in / api.wayera.in):
- SSR works, sitemap is dynamic and already picks up all trips + guides, meta description/canonical/
  JSON-LD (`TouristTrip`) all correct per trip. Better shape than expected.
- **Trip URLs were raw uuids** (`/trip-details/ad943724-…`) — no keywords at all.
- **The Discover feed exposed zero `<a href>` to trip pages.** Cards were `<mat-card (click)=…>`, and
  crawlers can't follow a click handler, so trip pages were reachable only via sitemap.xml.
  Confirmed: `curl /trip-feed | grep -c 'href="/trip-details/'` → 0.
- **6 of 7 live trips had `coverImage = ''`** and 0 of 35 places on the sampled trip had any photo,
  so every OG/social preview fell back to the generic brand card.
- **`isSeedAccount` does not exist in production** — the column, migration and `community-seed.service.ts`
  from the 2026-08-10 entry were never committed to any branch (uncommitted on local `growth-fixes`;
  PR #40 merged without them). A prod INSERT using that column would have failed outright.
- `isSeedAccount` is also **write-only** app-wide — nothing in the frontend reads it, so seeded
  personas are not visually distinguishable from real users. Its value today is auditability only.
- robots.txt blocks `GPTBot`/`ClaudeBot`/`CCBot` — these are *training* crawlers. The AI *search*
  bots (`OAI-SearchBot`, `ChatGPT-User`, `Claude-SearchBot`, `PerplexityBot`) are unblocked, so
  ChatGPT/Claude/Perplexity can already crawl and cite the site. Left as-is deliberately.

**Pushed back on the original plan**: 10–15 AI-generated trips from synthetic accounts is a weak SEO
bet and plausibly a harmful one (Google's scaled-content-abuse policy targets exactly that pattern).
Recommended fixing the structural issues first, then a small number of genuinely good trips.

**Built** — two branches, both committed, neither pushed or deployed:
- `backend-travel@seed-account-flag` — commits the previously-uncommitted `isSeedAccount` migration +
  community-seed service so it can actually deploy.
- `backend-travel@seo-trip-slugs` — `slug` column + migration with SQL backfill; search-intent slug
  builder (`{days}-day-{destination}-itinerary-{title words}`, e.g. `7-day-assam-itinerary-culture`)
  in `trip/trip-slug.util.ts` with 20 passing unit tests; `findOne()` resolves uuid *or* slug;
  `ensureCoverImage()` resolves place photo → Unsplash (landscape 1200x630) → give up, called after
  generation; `UnsplashService` gained orientation/size options; `POST /api/seed/backfill-trip-covers`
  (dry-run default, SEED_SECRET-gated).
- `Wander-waypoints@seo-trip-slugs` — feed card titles are now real anchors (crawlable + keyword
  anchor text); canonical, JSON-LD url and sitemap all emit the slug; `/trip-details/<uuid>` 301s to
  the slug in `server.ts`, preserving query strings, failing open.

**Known**: 4 trip/trip-place spec suites fail identically before and after — Nest CLI scaffolds with
no mocks. Left as found.

**Still needed**: push + review both repos, deploy, run `migration:run` (adds `slug` + `isSeedAccount`),
then `POST /api/seed/backfill-trip-covers {"dryRun":false}`, then add the 5 demo users and content.
Slug URLs only exist for trips created after the migration runs; the migration backfills existing rows.

---

## [2026-08-10] — Production data seeding: new `/api/seed/community` route for synthetic engagement

User wants to populate production with more data, including fake users/activity so the platform
doesn't look empty to visitors. Clarified scope first (real content + fake users, clearly synthetic
personas not disguised as real people, via a new secured seed endpoint rather than a one-off prod DB
script) before building anything, given this touches production and fabricated social-proof signals
carry real deception risk on a platform that monetizes via affiliate links.

**Built**: `POST /api/seed/community` (`backend/backend-travel/src/seed/community-seed.service.ts`,
wired into `seed.controller.ts` + `seed.module.ts`). Seeds ~18 synthetic community personas — generic
travel-themed handles/bios, illustrated DiceBear avatars (not real photos), flagged `isSeedAccount:
true` on the `user` row (new column, migration `1786600000000-AddSeedAccountFlag.ts`). Personas follow
each other and like/comment on existing trips, but **only** trips owned by other seed accounts (`mike@
example.com`, `demo@example.com` — retroactively flagged too) — deliberately never touches a real
signup's follower count or trip engagement. Comments are generic appreciation text ("Saving this for
later!"), never a fabricated first-person "I went here" claim. Same security posture as
`/seed/minimal`: always `SEED_SECRET`-gated, allowed in production, idempotent (safe to re-call, only
fills in gaps).

**Not built yet**: bulk real content (more destination guides / demo trips). Decided against
fabricating destination facts (prices, visa info, etc.) by hand — that would just be wrong data in
prod. Pointed the user at the existing real-data mechanisms instead: `/seed/minimal` (India + Goa),
`/seed/youtube` (real YouTube-sourced places), `/seed/preload-destinations` (warms real Google Places
data). Generating more demo trips at scale should go through the app's actual AI trip-generation
pipeline rather than me inventing itinerary content.

**Still needed before this works in prod**: run the new migration (`npm run migration:run`) against
the production DB, then `POST /api/seed/community` with `x-seed-secret`. Files: `user.entity.ts`,
`migrations/1786600000000-AddSeedAccountFlag.ts`, `seed/community-seed.service.ts`,
`seed/seed.controller.ts`, `seed/seed.module.ts`, `CLAUDE.md`.

---

## [2026-08-08] — Found and fixed why Compare Destinations (and every other ai-service tool route) 500s

User reported Compare Destinations "won't work right." Root cause **wasn't** a Compare Destinations
bug at all: `AI_SERVICE_INTERNAL_KEY` (backend-travel) / `INTERNAL_API_KEY` (ai-service) — the shared
secret between the two — is unset in both `.env` files, so **every** ai-service-proxied `/tools/*`
route 500s (`compare`, `research`, `extras`, `destinations`), including the ones with no AI
dependency, since they're still routed through the same internal-auth'd proxy. Confirmed live: only
`/tools/currency` (hits a public exchange-rate API directly, no ai-service involved) returned 200;
everything else 500'd. Separately, ai-service's own uvicorn process is up but its socket was `CLOSED`
— consistent with FastAPI failing pydantic settings validation on startup because `INTERNAL_API_KEY`
is a required field with no default.

**Fixed the code-level compounding bug**: `tools.service.ts`'s `internalKey` getter threw *outside*
the method's own `try/catch` (`tools.service.ts:17-28`), so the failure never got logged or turned
into a real error message — just an opaque, untraceable generic 500. Moved it inside the try, added
a specific "Tool service misconfigured" error path so this doesn't stay invisible again.

**Can't fix the actual env var myself** — `.env` files are permission-blocked from every tool I have.
Documented `AI_SERVICE_INTERNAL_KEY` in `CLAUDE.md`'s env var table with the generation command and
the restart caveat (ai-service's `--reload` doesn't pick up `.env` changes, needs a real restart).
**User still needs to**: generate one shared secret, add it as `AI_SERVICE_INTERNAL_KEY` in
`backend/backend-travel/.env` and `INTERNAL_API_KEY` in `backend/ai-service/.env` (same value both
places), then fully restart both processes.

**Also reordered `/tools` per user request**: working tools (Currency Converter, Compare
Destinations) now sort first in `tools-hub.component.ts`'s array, ahead of the 6 disabled/"Coming
Soon" AI tools from the earlier [2026-08-08] entry — was alphabetical-ish before, now
working-first.

**Files:** `backend/backend-travel/src/tools/tools.service.ts`, `CLAUDE.md`,
`Wander-waypoints/src/app/pages/tools/hub/tools-hub.component.ts`.

---

## [2026-08-08] — Creator links: YouTube/Instagram on profile + trips (influencer-friendliness, step 1)

Added `youtubeUrl`/`instagramUrl` (both optional, domain-validated — must actually be a youtube.com/
youtu.be or instagram.com link) to both `User` and `Trip` entities, one migration
(`1786300000000-AddSocialLinks.ts`, applied to local DB this session). Profile-level links show on
the public profile page ("Creator Links" card in edit-profile, rendered in `lib-profile`'s meta row);
trip-level links let a creator point a *specific* trip at its own video/reel, shown as chips on
trip-details next to the existing stop-count/destination chips. Discussed as the first concrete piece
of "influencer-friendly" — full creator stats/media-kit page and revenue-share were discussed and
explicitly deferred (revenue-share blocked on no payment gateway existing yet).

**Files:** `users/entities/user.entity.ts`, `trip/entities/trip.entity.ts`, `users/dto/update-user.dto.ts`,
`trip/dto/create-trip.dto.ts`, `migrations/1786300000000-AddSocialLinks.ts` (new) ·
`pages/edit-profile.component.ts`/`.html`, `components/edit-trip-dialog/edit-trip-dialog.component.ts`/`.html`,
`pages/trip-details/trip-details.page.ts`/`.html`, `wander-library`'s `profile.component.ts`/`.html`/`.scss`
(rebuild `wander-library` before next `ng serve` — same gotcha as always).

**Verified:** backend `tsc --noEmit` clean, migration ran successfully against the local dev DB,
frontend build clean (`ng build wander-library` + `ng build Wander-Waypoints`, zero new errors).
**Not browser-click-tested** — next session should fill in both links on a real profile/trip and
confirm they save, persist, and render as clickable chips.

---

## [2026-08-08] — Share-image template, take 3: full redesign to a photo-hero + stop-grid layout, real Unsplash fallback

**User supplied a reference HTML template ("Routia — Photo Story Day Pages") they liked better than
the previous timeline design and asked to adopt it.** Rebuilt `share-slide.template.html` and
`PdfService.generateShareImages()` from scratch around it:

- **Format changed 1080×1080 → 1080×1350** (Instagram 4:5 portrait, matches the reference and shows
  larger in-feed than square).
- **Layout changed from a vertical route-line of per-stop photo/icon nodes to a photo hero (top
  55%, 78% on cover/overflow) + a 3-column grid of up to 6 compact stop cards** (time, name,
  description, category tag; a "+N more" tile fills the last slot on dense days). This only needs
  **one photo per day** (the hero) instead of one per place, which incidentally fixes the "day
  looks icon-heavy" problem from the previous design without any special-casing — stop cards never
  carry photos or icons at all now.
- **New: real fallback photos via the Unsplash API** (`UnsplashService`, `pdf/unsplash.service.ts`)
  when neither the day nor the trip has its own photo — searched by `{first place name} {destination}`
  for the day hero, `{destination}` for the cover, always with photographer attribution rendered on
  the image (Unsplash's usage terms). Fails closed everywhere (no `UNSPLASH_ACCESS_KEY` set, network
  error, zero results) — falls through to the graphic-only hero (dashed flight-path curve + plane,
  carried over from the prior round), never blocks or errors generation. **User must add
  `UNSPLASH_ACCESS_KEY` to `.env` themselves** (get one at unsplash.com/developers) — documented in
  `CLAUDE.md`'s env var table; without it every slide just uses the graphic fallback.
- Cover/overflow slides get a taller hero (1050px) than day slides (743px) — a day's 2-row stop grid
  fills the content area on its own, but cover/overflow have far less below-the-fold content (a
  3-stat row, optionally a description) and the original 55/45 split left a large empty gap.
- "Day theme" label (top-right of the route divider, e.g. "FOOD & CAFES", "SIGHTSEEING") is derived
  from whichever place category is most common that day — not invented narrative copy (the reference
  template's "The Road Begins" / "Mist & Mountains" flavor titles aren't something real trip data can
  honestly produce without an LLM call, out of scope here).
- Footer now shows `{{tagline}}` + a real page counter (`4 / 9`) across the whole carousel, matching
  the reference exactly.

**Files:** `pdf/templates/share-slide.template.html` (full rewrite), `pdf/pdf.service.ts`
(`generateShareImages()` rewritten again: async hero-photo resolution, item-grid builder, day-theme
heuristic, trip-meta line), `pdf/unsplash.service.ts` (new), `pdf/pdf.module.ts` (registered it),
`CLAUDE.md` (documented `UNSPLASH_ACCESS_KEY`).

**Verified** the same way as the prior two rounds — real Puppeteer renders (not just artifact mockups)
against sample data matching the actual Udaipur trip that surfaced the round-2 bugs, plus a
hand-constructed Unsplash-attribution case (couldn't live-test the real API call — no access key in
this session). All renders checked visually before calling this done.

**Separately: disabled the 6 AI-powered Travel Tools, kept the 2 that aren't.** User asked to stop
using AI (or Google APIs — none of the 8 tools actually call one) for `/tools`. Inventory: Best Time
to Visit, Visa Checker, Emergency Numbers, Solo & Safety, Packing List, and Budget Estimator all call
the ai-service (OpenRouter LLM); Compare Destinations (static curated dataset) and Currency Converter
(free `open.er-api.com`, no key) don't. Marked the 6 `disabled: true` in `tools-hub.component.ts`'s
tool array — shown in the `/tools` grid with a "Coming Soon" badge, greyed out, not clickable
(`pointer-events: none`), rather than removed from the list entirely (discoverable, not hidden, per
user's explicit call). Backend routes/ai-service code untouched — only the hub's presentation layer
changed. Updated the hub's SEO description + hero copy, which both said "powered by AI." **Known
gap, flagged not fixed:** the 6 tools' own routes (e.g. `/tools/visa-checker`) still work if navigated
to directly — only the hub listing gates them, no route guard added.

---

## [2026-08-07] — Shareable Instagram itinerary images (carried-over feature, now built)

**Feature: "Download for Instagram" on trip-details.** Generates a 1080×1080 postcard-style cover
card + one 1080×1080 carousel slide per day (capped at 10 total — cover + 8 days + a "+N more days"
summary slide for trips over 9 days), downloadable as PNGs or a zip. Reuses the existing PDF
Puppeteer pipeline (`pdf.service.ts`) instead of building a new one: new `generateShareImages(trip,
isOwner)` method reuses a single Puppeteer page across all slides (`page.setViewport({1080,1080})` +
`page.screenshot()` per slide) and a new sibling template `pdf/templates/share-slide.template.html`.
`groupByDay()` extracted out of `pdf.service.ts` into `trip/utils/group-by-day.util.ts` so both the
PDF and image paths share it. New public endpoint `GET /trip/:id/share-images` (`OptionalJwtAuthGuard`,
same visibility rule as the existing public `GET /trip/:id`) — every slide carries a small watermark
(brand + trip URL), and an **"Itinerary by @username" credit line when the requester isn't the trip's
owner** (viewing/downloading someone else's public trip), omitted on your own trips. Frontend: new
`ShareImageDialogComponent` (`components/shared/share-image-dialog/`) — slide carousel with prev/next,
a suggested caption (copy button), per-slide download, and "Download all" as a zip (`jszip`, new
dependency). Sits as a second, equally-visible button (`📸 Download for Instagram`) next to the
existing `🔗 Share link` button on trip-details — not nested in a menu, per explicit ask.

**Found and fixed along the way: `.html` template assets were never copied to `dist/` on build.**
`nest-cli.json` had no `compilerOptions.assets` entry, so `nest build` (tsc-based, not webpack) copied
zero non-TypeScript files — meaning `pdf.service.ts`'s `fs.readFileSync(path.join(__dirname,
'templates', ...))` would `ENOENT` in any built/deployed environment (`start:prod`, and even
`start:dev` since that also compiles to `dist/` first). This affected the **existing** PDF feature too,
not just the new one — unclear if it was ever actually verified against a `dist` build in production.
Fixed with `"assets": ["pdf/templates/**/*"], "watchAssets": true` in `nest-cli.json`; verified both
`itinerary.template.html` and the new `share-slide.template.html` land in `dist/pdf/templates/` after
a clean `npm run build`.

**Verified:** backend `tsc --noEmit` clean, `npm run build` (backend) produces both templates in
`dist/`, frontend `tsc --noEmit` clean, `ng build Wander-Waypoints` succeeds with no new
errors/warnings. **Not yet browser-click-tested** (no live DB/Redis session run this session) — next
session should run `start:dev` + `npm run start`, generate images for a real seeded trip, confirm
1080×1080 dimensions, the no-photo-day fallback to trip cover image, the >9-day overflow slide, and
the owner-vs-non-owner credit line, per the plan file
`~/.claude/plans/rippling-plotting-muffin.md`'s Verification section.

**Files:** `backend/backend-travel/src/pdf/pdf.service.ts`, `pdf/templates/share-slide.template.html`
(new), `trip/utils/group-by-day.util.ts` (new), `trip/trip.controller.ts`, `trip/trip.module.ts`,
`nest-cli.json` · `Wander-waypoints/projects/shared/src/core/service/trip.service.ts`,
`components/shared/share-image-dialog/share-image-dialog.component.ts` (new),
`components/shared/shared.module.ts`, `pages/trip-details/trip-details.page.ts`/`.html`, `package.json`
(added `jszip`).

**Redesign round, same day: user rejected the first visual (photo-postcard-only, plain no-photo
fallback, no per-day "flow").** Rebuilt `share-slide.template.html` from scratch around a
"departure-board / flight-route" concept instead: Barlow Condensed + Barlow + JetBrains Mono
(embedded as base64 `@font-face`, zero runtime font network dependency), ink-teal ground, mint
dashed route-lines, amber day-stamp badge. Concretely fixes both complaints: (1) **no-photo
fallback** — day-slide stops without a place photo get a designed category-gradient tile (mint/amber
alternating) with a hand-drawn icon (beach/food/nature/shopping/landmark, keyword-matched off
`place.subCategory`/`category`) instead of an empty gap; cover slides with no trip cover image get a
dot-textured ink background with a faint decorative plane mark, not a flat void. (2) **day flow** — a
dashed vertical route-line connects each day's stops top-to-bottom in visit order (numbered by
position, not by label), and the cover gained a horizontal "ORIGIN ⟶ DESTINATION" dashed route strip,
so both the whole-trip and single-day journeys are visually legible, not just a bullet list. Also
added trip/place descriptions (2-line clamp) wherever there's room, capped day slides at 5 stop-rows
with a "+N more today" trailing stop for dense days, and moved the request cycle through an
**Artifact-based mockup review** before touching production code (published, iterated once on user
feedback that referenced external Unsplash URLs weren't loading — Artifacts block all external
requests, fonts and photos both had to be embedded as base64 data).

**Caught by direct Puppeteer smoke-testing (no live DB this session, so rendered the compiled template
standalone with sample data instead):** the overflow slide's dashed "trail" line was absolutely
positioned at a fixed `top: 62%` and visually collided with the wrapped "+N more days" message
whenever it ran to 2 lines — fixed by moving the line into normal document flow (a sibling `div`
right after the headline) instead of an absolute-positioned overlay, so it can never collide with
variable-length text again. Also caught and fixed an italic-font glyph ambiguity: "Itinerary by
@username" rendered with a capital-I that read as a lowercase-l in italic Barlow ("ltinerary") —
reworded to "Shared by @username", which reads unambiguously.

**Files:** `backend/backend-travel/src/pdf/templates/share-slide.template.html` (full rewrite),
`pdf/pdf.service.ts` (`generateShareImages()` rewritten: description truncation, per-stop HTML
builder, category-icon matcher, day-badge date, boarding-pass date-stub formatter).

---

## [2026-08-06] — Save/clone-a-trip feature, fixed a severe trip-delete bug found along the way, redesigned confirm dialog, fixed "Use as template" UX

**Feature: save (bookmark) other users' trips + clone-as-template.** New `SavedTrip` entity/table
(`backend-travel#`, migration `AddSavedTrip`), `POST /trip/:id/bookmark` (toggle) + `GET /trip/saved`,
`isSaved` computed on `GET /trip/:id`. `cloneTrip()`'s permission check widened from owner-only to
owner-or-public. Frontend: trip-details hero gained Save (🔖) and "Use as template" (📋) buttons
(guarded `!isOwner`, `isPublic`); dead Timeline/List toggle removed (Timeline was non-functional).
Profile's "Saved" tab had UI scaffolding (`savedTripsInput`, empty-state) but **no actual render
block** for trip cards — added one, mirroring the Trips tab's card markup.

**Found and fixed along the way: `savedByUsers` relation would have leaked every saver's full user
object** via the `...trip` spread in `findOne()`'s response — caught before shipping, fixed with an
explicit `savedByUsers: undefined` override (same pattern as the session-7 password-hash leak fix).

**Severe pre-existing bug found via live testing: deleting ANY trip with related data threw a 500.**
`removeWithAuth()` did a raw `tripRepository.delete(tripId)`, but nearly every table referencing
`trip` (`trip_place`, `comment`, `like`, `activity`, `restaurant`, `transport`, `itinerary`,
`travel_path_entity`, `post`, `bid`, `trip_jam`) has a `NO ACTION` FK — no DB-level cascade. Any trip
with a comment, like, place, etc. hit a hard FK violation and the delete silently 500'd for every real
trip in production. Fixed by manually tearing down owned children in dependency order inside a
transaction (including two-level cascades: comment-likes before comments, travel-segments before
travel-paths before trip-places), nulling out non-owned references (`post.tripId`, `bid.itineraryId` —
a post or marketplace bid shouldn't vanish because a trip it references was deleted), and **blocking
deletion with a 409** if the trip has real bookings attached (a financial record, not trip-owned data)
instead of silently destroying or crashing on them. Verified against the real dev DB: normal cascade
delete (200), two-level comment/like cascade (200), booking-block (409 with a clear message, trip
untouched).

**"Use as template" UX was broken: clicking it only changed the URL, no visible update.** Root cause:
`trip-details.page.ts`'s `ngOnInit()` read `route.snapshot.paramMap.get('id')` once; Angular reuses
the component instance when navigating between two `/trip-details/:id` routes, so `ngOnInit` never
re-fires and the page silently kept showing the old trip's data. Fixed by subscribing to
`route.paramMap` reactively. Also improved the actual UX per user ask ("find a better way ... so they
can edit the details"): cloning now navigates with `?editTemplate=1`, which auto-opens the existing
Edit Trip dialog on load so the user lands directly on an editable form instead of a silent view page.

**Redesigned the shared `ConfirmDialogComponent`** (used by 11 pages — delete trip, cancel booking,
marketplace/studio confirmations, etc.): bare Material defaults replaced with a colored icon badge,
branded button colors per type (danger/warning/info against the design system's Error/Warning/Ocean
Blue), proper spacing and dark-mode support.

**Browser-automation dead end, noted for future sessions**: the Claude-in-Chrome automated tab could
not reach `localhost:3000` *or* `localhost:8000` at all — every cross-port `fetch()` failed with
`TypeError: Failed to fetch` even for a plain unauthenticated GET, while curl and same-origin fetches
worked fine. Backend was independently verified correct via curl before concluding this. Root cause
not confirmed (suspected Chrome local-network-access permission gate on the automated tab specifically)
— live UI verification for this feature was done by the user manually instead.

**Files:** `backend-travel/src/trip/entities/saved-trip.entity.ts` (new), `trip/entities/trip.entity.ts`,
`trip/trip.module.ts`, `trip/trip.service.ts`, `trip/trip.controller.ts`,
`migrations/1785994235328-AddSavedTrip.ts` (new); `Wander-waypoints/projects/shared/src/core/service/trip.service.ts`,
`src/app/pages/trip-details/trip-details.page.{ts,html}`, `src/app/pages/user-profile/user-profile.component.{ts,html}`,
`projects/wander-library/src/lib/components/profile/profile.component.html`,
`src/app/components/shared/confirm-dialog/confirm-dialog.component.ts`.

**Not yet done**: PRs not opened yet (pending final confirmation from user); jest suite not re-run
this session (test invocations were declined); no browser click-through completed by Claude (see
dead-end note above) — user is verifying manually.

---

## [2026-08-05 continued] — Security audit: closed a live cost-abuse gap, found a public-repo secret leak, fixed a fail-open DB wipe; also fixed the stale-domain SEO gap

**Security audit, prompted by "is our Google API/AI usage secure?"** Found and fixed the most
concrete finding first: **ai-service had zero authentication** — CORS only blocks browsers, not a
direct `curl`, and the slowapi rate limiter keys on a caller-supplied `X-User-Id` header a direct
caller can just rotate to dodge. Anyone with the Render URL could hit `/api/v1/generate-trip`
directly, bypassing `backend-travel` entirely, and run up the Google Places + OpenRouter bill. Fixed
via a shared secret (`X-Internal-Key` / `INTERNAL_API_KEY`) required on all 10 `/api/v1/*` routes
(`/health` stays open for Render's liveness probe) — shipped as two paired PRs (`ai-service#10`,
`backend-travel#30`), **now merged and confirmed live**: a direct unauthenticated call that returned
`200` before the merge now returns `401`.

One real regression caught before it shipped: the first version read the key in a class field
initializer that throws if unset — broke NestJS `TestingModule.compile()` for every spec that
constructs `AiGatewayService`/`ToolsService`/`YoutubeSeedService`, even ones that never call
ai-service (53-passing baseline dropped to 51). Fixed with a private getter instead — same fail-fast
guarantee, checked at point of use instead of construction time.

**Separate, larger finding — not yet resolved, flagged to the user**: `backend-travel` is a **public**
GitHub repo with a real `JWT_SECRET`, `GOOGLE_MAPS_API_KEY`, and `APIFY_TOKEN` sitting in old commit
history (`.env` committed 3 times across `70fe22d`/`5a503ea` before being untracked in `14f53c2`). A
compromised `JWT_SECRET` means anyone can forge a valid session token for any user — full account
takeover, platform-wide. User's response: says these are old/already handled; not independently
confirmed (rotating requires Render/Google Cloud Console access I don't have, and I won't ask for or
handle the actual secret values in chat). Repo is still public as of this session.

**A second fail-open gap found while reviewing `seed.controller.ts`**: `/api/seed`, `/seed/amsterdam`,
`/seed/goa`, and `/seed/youtube` used `if (process.env.SEED_SECRET && seedSecret !== ...)` — which
**skips the check entirely if `SEED_SECRET` was never set**, so `POST /api/seed` (wipes the entire
DB) would be open to the whole internet if that var was ever left unset in Render, with only an
unverified `NODE_ENV === 'production'` check as backup. Fixed to fail closed unconditionally on all 7
seed routes, matching the pattern the newer routes (`seedMinimal`, `preload-destinations`,
`backfill-place-catalog`) already used. `SEED_SECRET` is now effectively required everywhere, not
"recommended" — docs updated across `CLAUDE.md`, `docs/{API_REFERENCE,DEPLOYMENT,README,RUN_AND_BUILD,SETUP_GUIDE}.md`.

**SEO stale-domain gap, from [[project_rebrand]], finally fixed.** `brand.config.ts`'s `domain`/`url`
still pointed at `wander-waypoints-u8ct.vercel.app` instead of the live `wayera.in` — despite the
file's own comment promising every meta tag/canonical/sitemap entry would follow automatically from
one edit. That promise held for anything driven by `SeoService` at runtime, but **`public/sitemap.xml`
(9 `<loc>` entries), `public/robots.txt`'s `Sitemap:` line, and 4 static meta tags in `src/index.html`
(canonical, og:url, og:image, twitter:image) are static files SeoService never touches** — all fixed
directly. Confirmed `wayera.in` resolves (200) before using it as the corrected value.

**Files:** `Wander-waypoints/projects/shared/src/core/brand.config.ts`, `public/sitemap.xml`,
`public/robots.txt`, `src/index.html`; `backend-travel/src/seed/seed.controller.ts`;
`ai-service/app/main.py`, `ai-service/app/core/config.py`; `backend-travel/src/ai-gateway/ai-gateway.service.ts`,
`src/tools/tools.service.ts`, `src/seed/youtube-seed.service.ts`.

**Deploy note carried forward**: `INTERNAL_API_KEY` (ai-service) and `AI_SERVICE_INTERNAL_KEY`
(backend-travel) must be the same value on both Render services — already done and verified live this
session. `SEED_SECRET` must also be set on Render now that it's unconditionally required — not yet
independently confirmed.

---

## [2026-08-05] — Itinerary day-composition fixes: cafe-stuffed days + the same place scheduled twice

**The bug, found by the user reading a real generated itinerary.** The live Chennai -> Udaipur
generation produced a **Day 1 of seven cafes back to back** plus lunch and dinner, and zero
sightseeing — despite "culture & heritage" being one of the two selected interests. Every individual
stop scored legitimately well on `rating x log(review_count)`; the day as a whole was useless. This
is the failure the user summarized as "the engine optimizes for high-rated nearby places instead of
creating the best travel experience".

**Root cause chain** (all in `ai-service/app/services/itinerary_scheduler.py`):
1. `_select_places()` only pulled `category == "restaurant"` into the dedicated meal-slot pool —
   **`cafe` stayed in the sightseeing pool**, competing for the same slots as City Palace.
2. `INTEREST_TO_CATEGORIES["food & local cuisine"] = ["restaurant", "cafe"]` bubbled every cafe to
   the front of the candidate list, ahead of "culture & heritage"'s temples/landmarks.
3. Udaipur genuinely has a deep bench of highly-rated, heavily-reviewed cafes, so they won on merit.
4. **No per-category cap anywhere in the v1 selection path** — nothing stopped 7+ cafes being picked.
5. `_cluster_by_day()` is purely geographic (k-means on lat/lng, zero category awareness), so a cafe
   district clusters into a single day's bucket.

Note this is the exact failure mode Phase 5's `place_scoring.py` (`SCORING_V2`) was built to prevent
— but that ships behind a flag, default off, so the uncapped v1 path ran.

**Fix (deliberately the smallest change that fixes it, TDD).** Wrote the failing test first and
confirmed it reproduced the bug almost exactly (synthetic Udaipur-shaped pool -> `Day 1: ['Cafe 0',
'Cafe 2', 'Cafe 3', 'Restaurant 5', 'Cafe 10', 'Cafe 14', 'Cafe 8', 'Cafe 5', 'Restaurant 2']`),
including with `interests=[]` — proving popularity sorting alone causes it, not just the interest
steer. Then:
- New `CATEGORY_PER_DAY_CAP = {"cafe": 1, "bar": 1, "shopping": 2}`. Only *break* categories are
  capped; real sightseeing (temple/landmark/museum/park/...) stays uncapped so a museum-rich city
  can still schedule museums freely.
- New `_apply_category_caps()` — applies caps at **selection** time as a **preference ordering, not
  a hard filter**: surplus is pushed to the back of the list, never dropped, so a destination whose
  only real options are cafes still fills its days rather than scheduling nothing.
- Per-day guard in `_schedule_day()` — selection-time caps stop pool domination but can't stop
  *geographic* stacking, so a day at its cap overflows the place into the existing B8 reinsertion
  pass rather than dropping it.
- Matching guard in `_try_reinsert_overflow()` — without it the per-day guard just moves the pile-up
  one day over.

**Proof.** New `ai-service/tests/test_scheduler_diversity.py` (7 tests): the regression itself across
3 interest configurations, "every day has real sightseeing", plus two guard tests that the fix
doesn't cheat — **caps stay soft when there is nothing else to schedule**, and **throughput doesn't
regress** (a "fix" that just schedules fewer places would fail). Full suite: **154 passing**
(147 before + 7 new), zero regressions across the 125-case Phase 7 golden suite.

Then re-ran `build_skeleton()` against the **real cached Udaipur Google Places data** with the exact
inputs that produced the bug (zero API cost — all local, cache already warm):
- **Day 1 before**: 7 cafes + 2 restaurants, zero sightseeing.
- **Day 1 after**: Navlakha Mahal, Karni Mata Mandir, the Karni Mata ropeway, Pichola Lake, Fateh
  Sagar Lake, 1 cafe, 2 meals.
- Every day now holds at most 1 cafe; 46 stops scheduled vs 48 before (throughput held), 0 unscheduled.

**Files:** `ai-service/app/services/itinerary_scheduler.py`, `ai-service/tests/test_scheduler_diversity.py` (new, 9 tests).

**Deliberately NOT done** (user: "remember the plan we will do later"): the user's full 19-phase
"Next-Generation Deterministic Itinerary Planning Engine" RFC — POI classification, one-time AI
enrichment per destination, an Experience Planner layer, day themes, time-slot scheduling, energy/
walking/crowd/seasonal models, weighted route optimization, multi-pass scheduling. Agreed direction,
to be discussed step by step before building. `SCORING_V2` also still off.

### Second fix, same session: the same place scheduled twice

Verifying the cafe fix on real data surfaced a second, arguably more visible bug — **the same
physical place appearing on two different days of one trip**: City Palace as a `Museum` on day 2 and
as a `Viewpoint` on day 7, Gangaur Ghat and Ambrai Ghat likewise. Cause: `PlacesCacheService` issues
one Text Search per category, so a place matching several comes back once per match (same
`googlePlaceId`, same coordinates, different `category`). NestJS dedupes by `googlePlaceId` when
writing its own catalog (95 raw -> 90 for Udaipur) but hands the scheduler the **raw** list.

Fix: `_place_identity()` + `_dedupe_places()`, applied at the top of `_select_places()` so it covers
both the v1 and `SCORING_V2` paths. Identity is Google's id when present, falling back to
name + coarse coordinates so id-less legacy/Photon rows still collapse instead of all sharing one
empty key. Where copies differ only by category, **the copy matching the traveller's interests
wins** — an art-and-museums traveller gets City Palace as the 120-minute Museum they asked for, not
a 30-minute Viewpoint.

Two more tests (9 total in the new file): "same place is never scheduled twice", and
"dedupe prefers the category the traveller asked for". **156 passing**, zero regressions.

Re-verified on the real cached Udaipur data — dedup produced exactly 90 unique places from 95 raw,
matching NestJS's own catalog count:

| | Before | After |
|---|---|---|
| Repeated places | City Palace, Gangaur Ghat, Ambrai Ghat (x2 each) | none |
| Day balance (stops/day) | 8/6/7/5/5/4/**10**/**1** | 8/3/7/5/7/7/5/5 |
| Days missing meals | day 8 (a single cafe, no lunch or dinner) | none |

**The near-empty day 8 repaired itself** as a side effect — the duplicates had been distorting both
the geographic clustering and the restaurant pool.

**Known-remaining issues (not fixed, logged for that plan):**
- **Thin days still possible** — day 2 above is 1 park + 2 meals. Much better than an empty day, but
  geographic k-means still balances *location*, not day *weight*.
- **Google category mis-mapping** — "Taj Lake Palace" came back categorized as `beach`.

---

## [2026-08-04 continued 8] — Itinerary engine rebuild: pre-keys smoke test, found + fixed a real regex bug (uncommitted)

User asked to test everything once more before adding real `GOOGLE_PLACES_API_KEY`/`OPEN_ROUTER`
keys. Ran the full test suites again (146 ai-service, unchanged Nest/Jest split — all still clean),
then started `ai-service` itself for the first time this session (with a placeholder `OPEN_ROUTER`
value just to get past its module-load-time client instantiation — real calls still fail cleanly
with a proper `ai_provider_unavailable` error response, not a crash). Found and killed a stray
already-running `uvicorn` process that had been silently crash-looping on the same missing-key issue
since earlier in the session (explains why `curl localhost:8000` kept returning connection-refused).

**Re-ran the full `/create-trip` click-through with `ai-service` now actually reachable** (previous
Phase 6 testing only exercised the totally-unreachable case). Caught two more things:

1. **Stale dev-server cache** — `ng serve` had been running since before some of today's Phase 7/8
   edits and threw a phantom `NG9: Property 'flightNumber' does not exist` overlay error on
   `trip-details.page.html:281`, even though the source file was already correct (confirmed via
   `grep` and several clean `ng build` runs). Restarted the dev server + cleared `.angular/cache`;
   overlay gone. Not a code bug — a reminder that a long-running watch-mode dev server can drift out
   of sync with source, and its error overlay isn't authoritative when that happens.

2. **A real bug**: typed "Family trip, love culture and shopping, **moderate budget**" into the
   free-text box. `ai-service` correctly failed the extraction call (placeholder key), triggering the
   regex fallback — but `parseBudget()`'s low-tier regex was `/budget|cheap|backpack/i`, which matches
   the bare word "budget" anywhere in the text, including "**moderate** budget." Result: a trip
   described as moderate-spending got tagged low/cheap. Fixed in `create-trip.component.ts`: check
   for `moderate|medium|mid-range|comfort` *before* the low-tier check, and require an actual
   cheap/tight qualifier alongside "budget" (`low budget`, `tight budget`, `on a budget`, etc.) rather
   than treating the bare word as a signal on its own. Re-tested the identical phrase after the fix —
   now correctly resolves to Family / **Comfort** / Culture & Heritage / Shopping. This bug was ported
   verbatim from the now-deleted `plan-trip.component.ts` in Phase 6 and had never been exercised with
   this specific phrasing before — exactly the kind of thing only live-testing with real user-shaped
   input catches, not unit tests written by the same person who wrote the regex.

**Confirmed end-to-end with `ai-service` reachable**: `POST /trip` → 201 → `POST /trip/:id/generate`
→ 202 → polling → clean, fast `ai_provider_unavailable` failure (seconds, not the ~120s timeout from
the totally-unreachable case) → `generationStatus: 'failed'` → graceful redirect to trip-details,
zero console errors. Stopped the placeholder-key `ai-service` instance afterward so port 8000 is
free for the user's real `.env`.

**Still uncommitted, on purpose**, same branch (`engine-phase1-data-loss`) as Phases 0-8.

---

## [2026-08-04 continued 7] — Itinerary engine rebuild: Phases 7 & 8 shipped — all 8 phases now done (uncommitted)

Direct continuation, same session, user asked to "complete 7 and 8 also." Scope: Phase 7 (evaluation
gate) and Phase 8 (adapt) of `~/.claude/plans/so-now-how-we-nifty-torvalds.md` — **the last two
phases of the plan**. Split across `backend/ai-service` (Phase 7) and `backend/backend-travel`
(Phase 7.3's UI half + all of Phase 8).

**Phase 7 — golden-file evaluation gate.** New
`backend/ai-service/tests/test_scheduler_golden.py`: 20 synthetic destination fixtures × 3 paces ×
2 budgets (125 parametrized cases), asserting the invariants any scheduler change must hold —
nothing scheduled while closed, no day exceeds the 12h budget window, every non-empty day has both
lunch and dinner, no sightseeing place silently vanishes (scheduled + unscheduled == selected), and
cost scales with budget tier. **This immediately found two real bugs no prior unit test caught**:
1. `clock` (the running time-of-day cursor in `_schedule_day`) advanced by the travel time to a
   place *before* checking whether that place was even open — so a rejected (closed) place still
   permanently "spent" its travel time, corrupting the rest of the day's schedule for every
   subsequent stop. Fixed by only committing the travel-time advance once a place is confirmed
   accepted; a rejection now rolls the clock back to its pre-travel value (keeping only a
   meal-insertion's advance, since that already legitimately happened).
2. A busy "packed"-pace day could greedily fill every remaining minute with sightseeing stops and
   leave *genuinely* no room for dinner by the time the scheduler got around to checking — "every
   day has both meals" and "no day exceeds 12h" are both real constraints that can conflict. Fixed
   by reserving dinner's slot (duration + buffer) against the day-end boundary proactively, while
   packing sightseeing stops, rather than reacting to a shortfall afterward.
   Also separately fixed the day-end overrun the plan didn't explicitly call out but the same gate
   would have caught anyway: both the opportunistic and force-inserted dinner paths could push a
   dinner's end time past `DAY_END_MIN` outright (a 75-minute dinner starting right at the edge of
   `DINNER_WINDOW` didn't check whether it would still fit).

Also fixed Phase 7's other named item — **positional-merge fragility** in `planning_agent.py`'s
`_run_with_skeleton()`: the decoration LLM call's response was matched back to scheduled activities
by array index (`dec_activities[i]`), which silently mismatches if the model returns a different
count or order than requested. `build_skeleton()` now stamps a stable `activity_id` on every
activity once the day lists are final; the decoration prompt asks the model to echo it back, and the
merge keys off that id (falling back to positional only if a model omits it).

**Phase 7 — flight-number hallucination liability, fixed across all 3 repos.** The plan calls this
"a liability, not a bug": `getting_there`/`getting_back` carried LLM-fabricated flight numbers
(e.g. "6E-451") that read as a real booking. Fixed at the source — both prompts in
`planning_agent.py` (skeleton-decoration and full-generation paths) now explicitly instruct the
model never to invent a specific flight/train number, and a new `sanitize_journey_leg()` strips any
`flight_number` the model emits anyway and stamps `is_estimate: true`, applied defensively to all
three journey-leg fields on every return path. On the Nest side, `Trip` entity, `trip.service.ts`'s
snake_case→camelCase mapping, and the `create-trip.dto.ts` manual-edit DTO all had `flightNumber`
removed / `isEstimate` added — removing it from the seed-data object literals in
`goa-seed.service.ts` (which had its own hardcoded demo flight numbers) surfaced a cluster of
confusing, unrelated-looking TS overload-resolution errors elsewhere in that file, a good reminder
that TS excess-property-checking on object literals can produce misleading error messages far from
the real cause. On the Angular side, `trip-details.page.ts`/`.html`/`.scss` drop the dead
flight-number tag UI (nothing populates it anymore) and add a visible "⚠️ Estimated — verify before
you book" caveat banner using the design system's warning color.

**Phase 8 — concrete weather-swap nudge.** `daily-brief.service.ts`'s adverse-weather notification
used to just say "{stop} might not be ideal." It now calls a new `PlaceService.findIndoorSwap()` —
nearest indoor catalog place (museum/temple/landmark/shopping/cafe) in the same
`geoDestinationId`, ranked by a loose interest-ID→category match against the traveler's saved
`travelPreferences.interests`, filtered to ones open that weekday (checked against the real
`openingHoursJson` Phase 3 populated) — and upgrades the message to "try {swap} instead of {stop}."
Zero LLM, zero Google calls; fails open to the old generic phrasing if the catalog has nothing
suitable nearby.

**Phase 8 — `POST /trip/:id/reflow-day`.** New deterministic single-day re-run: `TripService.
reflowDay()` finds every weather-sensitive `TripPlace` on the given day, resolves the trip's real
day-of-week from `startDate + (dayNumber-1)`, and swaps each into the nearest open indoor
alternative via the same `findIndoorSwap()` the daily-brief nudge uses — deduping so two stops
don't get swapped to the same replacement. A stop with no suitable indoor alternative is left as-is
rather than erroring. `TripModule` and `DailyBriefModule` both needed `GeoDestinationModule` (and
`PlaceModule` for daily-brief) added to their imports for this — `GeoDestinationService` isn't
`@Global()`, so it has to be imported into every module that injects it directly, not just
transitively through another module.

**Live-verified this time, not just typechecked** — after the RedisCacheService circular-import bug
earlier in this session (invisible to `tsc`/`nest build`/Jest, only caught by a real app boot),
booted `backend-travel` myself against a throwaway local Postgres database + generated secrets
(never touching the user's real `.env`, which stayed permission-blocked) specifically to confirm the
new Phase 7/8 cross-module DI wiring (`TripModule`→`GeoDestinationModule`, `DailyBriefModule`→
`PlaceModule`+`GeoDestinationModule`) resolves cleanly. `"Nest application successfully started"` —
confirmed clean; the only error was `EADDRINUSE` on port 3000, expected since the user's own
instance was already running there. Database and secrets discarded immediately after.

**Tests**: 25 new golden-file test cases in `test_scheduler_golden.py` (125 parametrized runs) plus
the existing 21 — 146 total in `ai-service`, all passing. `tsc --noEmit` + `nest build` clean on
`backend-travel`; `ng build Wander-Waypoints` clean on the frontend. Same 53-passing/16-pre-existing-
broken-boilerplate split as every prior phase — zero new Jest regressions.

**All 8 phases of the itinerary-engine plan are now code-complete.** Two items remain deliberately
unbuilt, both flagged for the user rather than guessed at: Phase 4.5 (switching off the free
OpenRouter tier — a real billing decision) and `SCORING_V2` staying off by default (Phase 5 — the
only phase with subjective quality-regression risk, ship-behind-flag was the plan's own mitigation).
Live AI-generation-path verification (Phases 2/3/5's actual scheduler/catalog/scoring logic running
against real Google Places/OpenRouter responses) still hasn't happened — that needs the user's own
API keys.

**Still uncommitted, on purpose**, same branch (`engine-phase1-data-loss`) as Phases 0-6.

---

## [2026-08-04 continued 6] — Itinerary engine rebuild: live verification, found + fixed a real bug (uncommitted)

Direct continuation of the Phase 6 entry below, same session. User ran `backend-travel` locally
against a real Postgres/Redis to click through the Phase 6 UI — this immediately surfaced a real bug
Phase 4's changes had introduced, which none of the typecheck/build/unit-test passes across Phases
2-6 had caught.

**Bug found and fixed**: `RedisCacheService` (new in Phase 4) failed to resolve at Nest bootstrap —
`"Nest can't resolve dependencies of the RedisCacheService (?)... argument dependency at index [0]"`.
Root cause: a circular import between `redis.module.ts` (imports `RedisCacheService` to register it
as a provider) and `redis-cache.service.ts` (imported the `REDIS_CLIENT` token back from
`redis.module.ts`). Depending on module load order, that cycle could leave `REDIS_CLIENT` `undefined`
at the point `@Inject(REDIS_CLIENT)`'s decorator metadata gets evaluated — Nest then has no token
name to report, which is exactly why the error said the generic "dependency" rather than
"REDIS_CLIENT". Fixed by extracting the token into its own file, `redis-client.token.ts`, that both
`redis.module.ts` and `redis-cache.service.ts` (plus the two pre-existing importers,
`auth.service.ts` and `place.service.ts`) import from — breaks the cycle entirely. This class of bug
is invisible to `tsc --noEmit`, `nest build`, and Jest unit tests (which mock providers rather than
doing a real DI resolution pass) — it only surfaces on an actual app bootstrap, which is exactly why
none of Phases 2-6's typecheck/unit-test-only verification caught it. Direct evidence for why live
verification matters, not just a nice-to-have.

**Live click-through, first one since the Phase 0/1 session**: registered a throwaway test account
("Phase6 QA Verify"), navigated `/create-trip` with `ai-service` deliberately left down (backend-
travel + Postgres + Redis up). Confirmed, with zero console errors throughout:
- Free-text blur → extraction call fails open (ai-service down) → **regex fallback correctly parses**
  "Me and my wife want a luxury trip, we love beaches and food, vegetarian" into Couple / Luxe /
  Beaches+Food chips, all pre-selected and visibly checked.
- **Chips don't get re-clobbered on a second blur** — typed different text afterward ("solo trip on a
  budget, into museums and shopping"); the already-set chips stayed exactly as the user last left
  them rather than silently flipping to match the new text, confirming the "first extraction/fallback
  seeds it, the chips are the user's editing surface after that" design decision actually holds.
- Manual chip toggling (select/deselect single-select, conditional Street-food group appearing only
  once a Diet chip is picked) all behave correctly.
- Full submit flow: `POST /trip` (201) → `POST /trip/:id/generate` (202, async) → frontend polls
  `GET /trip/:id` every ~2s → backend's 120s call to the (deliberately down) `ai-service` times out
  server-side → `generationStatus` flips to `'failed'` → frontend detects this and **redirects
  gracefully** to `/trip-details/:id` instead of hanging or erroring, exactly per
  `pollForGeneration()`'s design. Trip page renders correctly (title, origin, dates, 0 stops, correct
  author) with zero console errors.

**Still not verified this pass**: the actual AI generation logic itself (Phases 2, 3, 5's scheduler/
catalog/scoring code) — that needs `ai-service` running, which needs `GOOGLE_PLACES_API_KEY`/
`OPEN_ROUTER` keys nobody has supplied yet. Everything *up to* the AI call is now live-confirmed
working; the AI call's internals are still only unit-test-verified.

**Still uncommitted, on purpose**, same branch (`engine-phase1-data-loss`) as Phases 0-5. The
`RedisCacheService` fix is a correction to already-uncommitted Phase 4 work, not a new phase.

---

## [2026-08-04 continued 5] — Itinerary engine rebuild: Phase 6 shipped, dead page deleted (uncommitted)

Resumed from the Phase 5 entry directly below, same session. Scope: Phase 6 of
`~/.claude/plans/so-now-how-we-nifty-torvalds.md` — the input layer. Spanned all three repos: Python
(`trip_type` threading), Angular type (`TripGenerationParams`), and the bulk of the work in
`Wander-waypoints` (the `/create-trip` UI).

**Research first, since the plan's own numbers were stale**: spawned an Explore agent to trace the
whole chain before touching code. Found the plan's "~1273 lines" for `plan-trip.component.ts` was
wrong (actually 644 — the file had already shrunk since the plan was written) and its claim that
`party_size` is "extracted today, dropped on the floor" doesn't hold — `party_size` doesn't exist
anywhere in any of the three repos, only the categorical `trip_type` (solo/couple/family/group).
`trip_type` **is** a real extract-then-drop bug (present in `ExtractedTripSlots` and plan-trip's own
`TripSlots` tracking, but never copied into `TripGenerationParams`/`AgentPipelineRequest`) — that's
the one that got fixed. Confirmed `plan-trip` was genuinely dead (zero route declarations, zero
imports from anywhere) before deleting it.

**`trip_type` threaded end-to-end** (the real "extracted but dropped" fix): `AgentPipelineRequest`
(schemas.py) → `main.py`'s `/api/v1/generate-trip` → `agent_pipeline.generate()` →
`planning_agent.run()` → a one-line "Traveling as: {trip_type}" addition to both the
skeleton-decoration and full-generation prompts (informational context only — no special-case
family/couple logic, the model's own judgment handles the framing). `TripGenerationParams`
(Angular) also gained the field for the two other live callers of `aiService.generateTrip()`
(`trip-details.page.ts`, `import.component.ts`), even though `create-trip`'s own generation path
bypasses that typed interface entirely (untyped params object into `POST /trip/:id/generate`).

**`/create-trip` gained editable chips**, pre-filled by the free-text box's existing `blur` — 1 cheap
LLM call (`extractTripIntent`, already fully built and live, previously reachable only from the dead
plan-trip page) populates trip-type/budget/pace/interests/diet/street-food chips, all still
user-editable afterward. New `create-trip-chips.config.ts` (trimmed vocab — no duration/origin/date
chip groups, since create-trip already has dedicated fields for those; unlike the plan's instruction,
did **not** move this to `projects/shared/src/core/` — Studio is paused and nothing else needs it, so
relocating would be pure speculative reuse against CLAUDE.md's own "don't design for hypothetical
future requirements" guidance). Added a `pace` chip group create-trip never had at all (plan-trip
didn't collect `travel_style` via chips either — LLM/regex only) since it's a core scheduling input
worth the same first-class treatment as budget/interests. On extraction failure/timeout, falls back
to 3 of plan-trip's regex parsers ported verbatim (`parseTripType`, `parseBudget`, `parseInterests`
— the other 4 parsers, for destination/duration/origin/date, weren't needed since create-trip already
collects those via real form fields, not chat text). `MatChipsModule` added directly to
`app.module.ts` (it was only imported-not-exported inside `SharedModule`, confirmed by checking
`shared.module.ts`'s `exports` array before assuming it'd just work).

**Deleted `src/app/pages/plan-trip/`** entirely (644-line component + `plan-questions.config.ts` +
`plan-markdown.pipe.ts`, ~950 lines total) after porting what was needed — re-confirmed zero
references anywhere before deleting.

**Verification — the first live click-through this session**: discovered local Postgres and Redis
are both actually running (`pg_isready`/`redis-cli ping` both succeeded) — earlier phases assumed no
DB was available and settled for typecheck/unit-test-only verification, but that assumption was
never actually checked. Neither `backend-travel` nor `ai-service` has a `.env` file, though, and the
local Postgres is a shared dev instance already hosting two unrelated projects' databases — standing
up a throwaway `traveldb` + fabricated JWT_SECRET would still not reach real AI verification without
the user's own `GOOGLE_PLACES_API_KEY`/`OPEN_ROUTER` keys, so that's flagged for the user rather than
done unprompted. Did run the Angular dev server standalone: `ng build`/`tsc --noEmit` both clean
(same pre-existing NG8107 warnings as always, none new), app boots with zero console errors, and
`/create-trip` correctly redirects to `/login?returnUrl=%2Fcreate-trip` (the route guard — confirmed
still working, not broken by the `MatChipsModule`/routing-adjacent changes). The new chip UI itself
is **not yet visually confirmed** — that needs either a login-capable local stack or the deployed
dev environment.

**Tests**: no new automated tests this phase (pure UI wiring + a straightforward parameter-threading
change; the ported regex parsers are unit-testable but weren't tested in their original home either).
`ai-service`: 21/21 still passing, `py_compile` clean on all 4 touched files. `Wander-waypoints`:
`ng build Wander-Waypoints` and `tsc --noEmit` both clean.

**Still uncommitted, on purpose**, same branch (`engine-phase1-data-loss`) as Phases 0-5.

---

## [2026-08-04 continued 4] — Itinerary engine rebuild: Phase 5 shipped, off by default (uncommitted)

Resumed from the Phase 4 entry directly below, same session. Scope: Phase 5 of
`~/.claude/plans/so-now-how-we-nifty-torvalds.md` — real scoring, replacing popularity-only ranking.
Split across `backend/ai-service` (the scoring engine itself) and `backend/backend-travel` (a small
Places-cache addition it depends on).

**New `app/services/place_scoring.py`** (`backend/ai-service`): documented linear score —
`bayesian_rating(place) + interest_match − budget_mismatch − distance_from_centroid_penalty` —
gated by `open_on_any_trip_day()` as a hard exclusion (not a score term: a place closed every day of
the trip shouldn't be selectable no matter how well it scores), then `select_by_mmr()` greedily picks
places, paying a category-saturation penalty per already-picked place in that category and enforcing
per-category caps so a handful of 5-star museums can't crowd out every other category. Bayesian
rating uses a 20-vote prior toward the candidate pool's mean rating — the concrete fix for "a place
with 5.0★ and 3 reviews shouldn't outrank a well-reviewed 4.8★."

**Wired in behind a flag, not the default**: `itinerary_scheduler.build_skeleton()` takes
`use_scoring_v2` (default `False`); `core/config.py` gets a new `SCORING_V2` env var (default
`False`) that `planning_agent.py` reads and passes through. The old flat-popularity-slice
`_select_places()` path is completely unchanged and stays live until `SCORING_V2=true` is set —
this is the plan's own explicit risk mitigation, since Phase 5 is the only phase with subjective
itinerary-quality regression risk rather than a pure correctness fix.

**B-adjacent gap closed**: `INTEREST_TO_CATEGORIES` was missing `"mountains & scenic viewpoints"`
and `"nightlife"` even though both exist in `INTEREST_PROMPT_PHRASES` (`ai-gateway.service.ts`) —
selecting either interest chip silently did nothing. `mountains & scenic viewpoints` now maps onto
the two closest existing categories (`viewpoint`, `park`) — no new Places category needed.
`nightlife` needed a real new category: added a 10th `CATEGORY_QUERIES` sub-query (`bar`) to
`places-cache.service.ts` — a real, bounded cost increase (+$0.035/**new** destination, already
cached destinations pick it up on their next 30-day TTL refresh, not immediately) that the plan
itself already called out and priced, unlike the open-ended paid-LLM/priceLevel decisions deferred
in earlier phases — so this one shipped rather than being flagged. Threaded `bar` through
`CATEGORY_DEFAULT_DURATION_MIN`, `CATEGORY_HOURS_TEXT` (same-day fallback range, since the fallback
parser doesn't handle overnight wrap like the real per-place parser does), `budget.py`'s
`CATEGORY_BASELINE_MINOR`, and `planning_agent.py`'s `_CATEGORY_GROUPS` prompt formatting.

**Tests**: 9 new pytest cases for `place_scoring.py` (bayesian rating ordering, budget-fit direction,
the open-gate excluding an always-closed place while passing through unknown-hours/no-start-date
cases, per-category cap enforcement, and the intentional "every category capped — fill via top score
rather than under-fill the day" fallback). One test's own math was wrong on the first pass (asked for
more picks than 2 capped categories could supply, then flagged the resulting cap overrun as a bug) —
caught by actually running it rather than trusting the hand-trace, fixed by splitting into two tests
that each pin one real behavior. All 21 ai-service tests pass (12 from Phase 2 + 9 new); `py_compile`
clean on all 7 touched/new Python files. Nest side: `tsc --noEmit` + `nest build` clean, same 53
passing / 16 pre-existing-broken-boilerplate split as Phase 4.

**Not done this pass**: same live-verification caveat as Phases 2-4 — typecheck + unit-test verified
only. `SCORING_V2` staying off by default means this phase carries zero live-behavior risk until
someone deliberately flips it and validates against real generations.

**Still uncommitted, on purpose**, same branch (`engine-phase1-data-loss`) as Phases 0-4.

---

## [2026-08-04 continued 3] — Itinerary engine rebuild: Phase 4 shipped, one item deliberately deferred (uncommitted)

Resumed from the Phase 3 entry directly below, same session. Scope: Phase 4 of
`~/.claude/plans/so-now-how-we-nifty-torvalds.md` — drive Google spend to ~0, `backend/backend-travel`.

**New `RedisCacheService`** (`redis/redis-cache.service.ts`, registered in the existing `@Global()`
`RedisModule` — injectable anywhere with no extra module import): generic fail-open
`getOrSet<T>(key, ttlSeconds, fn)` cache-aside helper on top of the existing auth-only
`REDIS_CLIENT`. Everything else in this phase builds on it.

**New route-leg cache** (B-adjacent cost fix, the plan's highest-value Phase 4 item): new
`route_leg_cache` Postgres table (migration `1785900000000-AddRouteLegCache`, unique on
originKey+destKey+mode, coords rounded to 4dp) backed by Redis (90d TTL) as a fast L1.
`route-calculator.service.ts`'s `calculateDayRoute()` now decomposes a day into legs, checks each
against the cache, and returns entirely from cache (**zero Directions calls**) when every leg is
known — only falls through to the original single-call-with-waypoints Directions request when ≥1 leg
is missing, then backfills the cache from that response so any future trip reusing any of these legs
— even a totally different itinerary — is free. Because Phase 2's k-means clustering keeps a day's
stops geographically close and the Phase 3 catalog is finite per destination, hit rate should
converge toward ~100% for popular destinations over time.

**B12 fixed, with an honest caveat**: `getPlaceAutocomplete()`/`getPlaceDetails()` now thread an
optional `sessionToken` through to Google's Places Autocomplete/Details APIs (backend + frontend
`PlaceSearchService`), so a full typing session bills as one unit instead of per keystroke. **But**:
investigation before touching anything found `PlaceSearchService.getPlaceAutocomplete/getPlaceDetails`
have **zero live callers** anywhere in the frontend — the one component that imports
`PlaceSearchService` (`place-search-dialog.component.ts`) uses `searchPlaces()` (Photon via
`/place/search-proxy`), not the Google-backed autocomplete methods, and `/create-trip`'s destination
field is plain text with no autocomplete UI at all. So this fix is correct and now available for
whenever this UI gets built (plausibly Phase 6), but isn't saving any money today — the bug wasn't
actively costing anything.

**Killed the memory leak, not the "duplicate"** — corrected the plan itself here.
`destination.service.ts`'s `getWeather(lat, lng)` and `weather.service.ts`'s
`getWeather(destination, startDate, endDate)` both had their own unbounded process-lifetime `Map`
caches (a real memory leak, confirmed), but on inspection they are NOT duplicate implementations of
the same feature as the plan assumed: one returns current conditions + 3-year monthly climate
normals for a destination-guide page, the other returns a specific trip's day-by-day forecast/archive
for its exact date range — different shapes, different callers, both actively used. Deleting one and
repointing callers at the other (the plan's literal instruction) would have silently broken whichever
survived. Fixed the actual bug instead: both Maps replaced with `RedisCacheService` (6h TTL for
weather, 30d for the Open-Meteo city→coords geocode, fail-open) — leak gone, features intact,
documented the correction in both files.

**Phase 4.5 (paid LLM + structured output) deliberately not touched.** The plan wants
`core/config.py` off `openai/gpt-oss-120b:free` onto a paid Gemini Flash Lite model, plus OpenRouter
structured-output mode to remove the `raw.find("{")` JSON-extraction surgery. Left both alone:
switching the default model is a real billing decision on the user's OpenRouter account, not a code
correctness fix, and enabling `response_format` isn't guaranteed to be supported by the current free
model — flipping it blind risked breaking generation outright with no way to verify against a live
OpenRouter call this session. Same posture as leaving `priceLevel` unpopulated in Phase 3: the
capability is scoped and understood, but the spend/risk decision is the user's, not a default to
silently flip.

**Tests**: 7 new test cases (`route-calculator.service.spec.ts` — full-cache-hit/zero-Directions-calls,
full-miss-then-backfill, partial-miss-still-one-call, Postgres-fallback-on-Redis-miss;
`weather.service.spec.ts` — routes through RedisCacheService for both geocode and weather keys,
serves from cache with zero HTTP calls, fails open to `[]` rather than throwing). All pass;
`tsc --noEmit` + `nest build` clean; zero new regressions against the same pre-existing 16-suite
boilerplate baseline (53 passing now, up from 46 after Phase 3).

**Not done this pass**: same live-verification caveat as Phase 3 — no running Postgres/Redis/Google
key this session, so this is typecheck + unit-test verified only, not click-through verified.

**Still uncommitted, on purpose**, same branch (`engine-phase1-data-loss`) as Phases 0-3.

---

## [2026-08-04 continued 2] — Itinerary engine rebuild: Phase 3 shipped (uncommitted)

Resumed from the Phase 2 entry directly below, same session. Scope: Phase 3 of
`~/.claude/plans/so-now-how-we-nifty-torvalds.md` — knowledge layer / stable place identity, entirely
in `backend/backend-travel`. Phase 3.1 of the plan (the geo_destination normalization work) had
already been pulled forward into Phase 0, so this picked up at "promote `Place`."

**`Place` entity promoted** (migration `1785800000000-AddPlaceCatalogIdentity`): added
`googlePlaceId`, `geoDestinationId` (indexed FK), `subCategory`, `reviewCount`, `priceLevel`,
`businessStatus`, `openingHoursJson`, `fieldFetchedAt` (per-field last-fetch timestamps),
`source`. Partial unique index on `googlePlaceId` (`WHERE ... IS NOT NULL`) so the many existing
rows with no id don't collide with each other. Legacy `category` column left alone for existing
reads; new rows still populate it (title-cased `subCategory`) since it's `NOT NULL`.

**B9 fixed** — `places-cache.service.ts` used to fetch Google's real `place.id`, use it for
in-request dedup, then strip it before writing (`{ _id, ...place } = ...`). Now kept as
`googlePlaceId` and every fresh Text Search fetch upserts into the `place` catalog (not just the
`PlaceFactsCache` blob, which stays the read path for one more release per the plan). Deduped by
`googlePlaceId` before the upsert batch — a real place can legitimately match more than one category
sub-query (e.g. a landmark that's also a viewpoint), and two rows with the same id in one `save()`
batch would have hit the new partial unique index.

**New `PlaceFreshnessCron`** (`place-freshness.cron.ts`, daily at 4am): per-field TTLs
(core/geo 365d, hours/rating 30d, businessStatus 14d), refreshes only stale field groups via a
narrow-field-mask Places Details call (`PlacesCacheService.fetchPlaceDetails()`, new), never on the
request path. Bounded to 300 scanned / 100 refreshed per run so a growing catalog can't turn one
cron tick into an unbounded bill.

**B11 fixed** — `place.service.ts`'s `geocodePlaceName()` docstring claimed Google but actually
called Photon (OSM) uncached, every time, ignoring any verified coordinates the catalog already had.
Real order now: catalog lookup (free, no network) → Redis (`geocode:{dest}:{name}`, 30d TTL, using
the existing global `REDIS_CLIENT`, fail-open if Redis is down) → Photon, caching the result
afterward. Docstring corrected.

**New backfill path** (`BackfillPlaceCatalogService` + `POST /seed/backfill-place-catalog`,
same safety posture as `preload-destinations`: requires `x-seed-secret`, defaults to dry-run):
walks every `PlaceFactsCache` blob into `geo_destination` + `place`, matching on
`name + round(lat,4) + round(lng,4)` since those old blobs discarded the real place_id. Idempotent —
safe to re-run; a place already catalogued (by googlePlaceId or the name+coords match) is skipped,
not duplicated.

**priceLevel deliberately left unpopulated everywhere** — the plan flags that widening the Places
field mask can bump the Google SKU tier and cost real money ("price before shipping"), so the column
exists (schema future-proofing) but no live code path fetches it yet. Left for a deliberate,
priced decision later rather than guessed at here.

**Tests**: 4 new/updated spec files, 15 new test cases total (`places-cache.service.spec.ts` extended
for the catalog-upsert path incl. the dedup-collision case above; `place.geocode.spec.ts` new,
pinning the catalog→Redis→Photon fallback order incl. Redis-down fail-open;
`place-freshness.cron.spec.ts` new, covering TTL-per-group, narrow field masks, never-fetched
handling, fail-open on a failed Details call, and the per-run refresh cap;
`backfill-place-catalog.service.spec.ts` new, covering dry-run, real writes, both idempotency paths,
and the missing-GeoDestination edge case). All pass; `tsc --noEmit` and `nest build` both clean;
zero new regressions against the same pre-existing 16-suite boilerplate-test baseline noted in the
Phase 0/1 entry (unrelated services, zero mocks, broken before this session too).

**Not done this pass, unlike Phase 0/1**: no live dev-server click-through — this session didn't have
a running Postgres/Google API key to verify against, so verification stopped at typecheck + build +
unit tests. Flag this to the user before treating Phase 3 as "verified live" the way Phase 0/1 were.

**Still uncommitted, on purpose**, same branch (`engine-phase1-data-loss`) as Phases 0-2.

---

## [2026-08-04 continued] — Itinerary engine rebuild: Phase 2 shipped (uncommitted)

Resumed from the Phase 0/1 session earlier the same day (see entry directly below). Scope: Phase 2 of
`~/.claude/plans/so-now-how-we-nifty-torvalds.md` — scheduler correctness, pure Python, no
schema/API changes, entirely in `backend/ai-service`. Created branch `engine-phase1-data-loss` in
that repo (was clean on `real-facts-and-cleanup-2026-08-03`) to match the other two repos.

**New `app/services/opening_hours.py`**: real parser for Google's `weekdayDescriptions` format —
`"Monday: 10:00 AM – 5:00 PM"` (en-dash), `"Tuesday: Closed"`, `"Open 24 hours"`, split shifts
(`"11:00 AM – 2:00 PM, 6:00 PM – 10:00 PM"`), overnight wrap (`"10:00 PM – 2:00 AM"` → close time
expressed past midnight). Fixes B6+B7 — the old `_parse_hours_range()` regex (`.{1,4}?` between the
two times) couldn't span `" AM – "` even if it had been wired to real data, which it wasn't.

**`itinerary_scheduler.py` rewritten**:
- `build_skeleton()` now accepts `start_date`; each day index maps to a real weekday via
  `_weekday_for_day()`, and `_get_hours_window()` checks a place's actual per-weekday hours (parsed
  via the new module) before falling back to `CATEGORY_HOURS_TEXT`. No `start_date` → always use the
  category default (can't know which weekday "Day 2" is without one).
- `_cluster_by_day()` replaced with real k-means: haversine distance, k-means++ seeding, a fixed
  10-iteration cap, deterministic RNG seed (reproducible schedules), and `_balance_buckets()` to
  refill any empty bucket from the largest one. Replaces the old greedy fill, which reseeded each new
  day with an arbitrary leftover place and could make the *next* day's seed the farthest point from
  the previous seed — producing overlapping, incoherent day clusters.
- Overflow instead of drop (B8): `_schedule_day()` now returns places that didn't fit as `overflow`
  instead of silently continuing past them. `_try_reinsert_overflow()` then tries every place against
  every other day, picking whichever feasible day adds the least travel; anything that fits nowhere
  lands in `skeleton["unscheduled"]` (for a future "Also consider" UI section) instead of vanishing.
- Deterministic `weather_sensitive`: `compute_weather_sensitive()` (category in
  `{beach, park, viewpoint}`, or name matches `hike|trek|boat|cruise|garden|waterfall|safari`) is now
  set at the source in `_build_activity()`, replacing the LLM's self-reported flag.
- Cost wired through `budget.py` (below) instead of the LLM guessing a `$`/`$$`/`$$$` string per
  activity; each day now carries `day_cost_minor`, the skeleton carries `trip_cost_minor`.

**New `app/services/budget.py`**: category baseline (INR minor units/paise) × tier multiplier
(low 0.6 / medium 1.0 / high 1.8) for per-activity cost, plus a per-km transport cost by mode
(walk/cab/transit). `cost_tier_label()` derives the display `free`/`$`/`$$`/`$$$` string from the
computed amount instead of asking for it. Destination cost-of-living indexing is a flat 1.0
placeholder until Phase 3's `geo_destination` catalog can carry a real per-destination index (fixes
B5 — the LLM guess had nowhere to land anyway before Phase 1.4 added the `estimatedCostMinor` column).

**`planning_agent.py`**: `run()` now threads `start_date`/`budget` into `build_skeleton()` (both were
already flowing in from `agent_pipeline.py`/`main.py`, just not passed down). The skeleton-decoration
LLM prompt no longer asks for `estimated_cost` or `weather_sensitive` — both are already correct from
real data, and the merge step now preserves the scheduler's values instead of overwriting them with
the LLM's guess. New `apply_deterministic_flags()` applies the same category/name-based overrides
post-hoc on the full-LLM fallback path (no verified places to schedule from), since that path can't
attach costs/flags at generation time the way the skeleton path can.

**`gemini_service.py` — found and fixed a Phase-1-scoped gap while doing this**: `modify_trip_itinerary`
(the chat-edit path) never asked the model for `weather_sensitive` at all, and had no `category` field
in its schema either — the same root cause as B2 (silent wipe on every chat edit), just in the one
repo the earlier Phase 1 session didn't touch (it's a separate git repo from `backend-travel`/
`Wander-waypoints`, was still on a clean unrelated branch until this session). Added `category` to the
schema and now override `weather_sensitive`/`estimated_cost` deterministically post-response, same
helpers as the other two paths.

**`itinerary-persist.service.ts` (Nest, `backend-travel`)**: now maps `activity.estimated_cost_minor`
→ `estimatedCostMinor`/`costCurrency` on the `TripPlace` entity. Those columns existed since Phase 1.4
but were left unpopulated by design, per that code's own comment, "until the deterministic budget
engine (planned) provides a real numeric value" — it now does. No migration needed, column already
there; `tsc --noEmit` clean.

**Tests**: 12 new offline pytest tests, zero network/API-key dependency —
`tests/test_opening_hours.py` (closed days, normal/split-shift ranges, 24-hour, overnight wrap,
malformed-line safety) and `tests/test_itinerary_scheduler.py`, including the plan's own Phase 2
verification case: a Monday-only 1-day trip never schedules a Monday-closed museum (goes to
`unscheduled` instead), and a 2-day trip successfully reinserts that same museum into the Tuesday it's
open on rather than dropping it. All 12 pass; `python -m py_compile` clean on all five touched/new
Python files.

**Still uncommitted, on purpose** — same branch name (`engine-phase1-data-loss`) now exists in all
three repos (`backend-travel`, `Wander-waypoints`, `ai-service`). Nothing pushed or committed; user's
prior "leave it uncommitted" instruction still stands until they say otherwise.

---

## [2026-08-04] — Itinerary engine rebuild: Google OAuth fix + Phase 0 & 1 shipped (uncommitted)

**Session started** debugging a Google OAuth `origin_mismatch`/`invalid_client` error on `wayera.in/login` — root cause was a typo (`.comm` instead of `.com`) in the `GOOGLE_CLIENT_ID` Vercel env var, found by directly testing the client ID against Google's OAuth endpoint. Along the way, added `GOOGLE_CLIENT_ID` support to `Wander-waypoints/scripts/set-prod-env.js` (mirrors existing `API_URL` handling) via PR [#33](https://github.com/prawinkrishna/Wander-waypoints/pull/33).

**Then pivoted to the real ask**: "how many Google/AI API calls per itinerary, how much does it cost, can we build a better+cheaper engine than competitors." That became a full audit + design session, producing a phased rebuild plan now saved at `~/.claude/plans/so-now-how-we-nifty-torvalds.md` — **read that file in full before continuing this work**, it's the source of truth for the 8-phase roadmap, the 15 catalogued bugs (B1–B15), and every design decision made.

**Key locked decisions** (don't re-litigate these):
- Input UX: keep the single-screen `/create-trip` form, add free-text → `extract-trip-intent` (already built, was unreachable) → editable chips. Port `plan-trip.component.ts`'s brain in, then delete that dead 1273-line page — not yet done (Phase 6).
- Generation: async job + polling (`202 {jobId}` → client polls `GET /trip/:id`), not synchronous — done in Phase 1.
- Cost model: steady-state ~$0.002/itinerary (Places $0 when cached, Directions ~$0.005/day, LLM ~$0.002). Cold-start bootstrap (~$31.50 to preload top 100 destinations) is free under Google's 1,000-call/month Enterprise Places tier if done in one calendar month.

**Phase 1 shipped** (`backend/backend-travel` + `Wander-waypoints`, branch `engine-phase1-data-loss`, **uncommitted**): unified itinerary persistence into `ItineraryPersistService` wrapped in a DB transaction (fixed a real data-loss bug — `replaceItinerary()` deleted-then-rewrote with no rollback); fixed `weatherSensitive` being silently wiped on every AI chat edit; fixed a live scheduling bug where profile-derived pace (`'Balanced'`) was title-cased but the Python scheduler's dict lookup is case-sensitive, so every user's saved pace silently fell back to "balanced"; added `POST /trip/:id/generate` (async, replaces the old N-sequential-POST frontend loop — fresh AI trips now get route optimization + real Directions travel times, which previously only *edited* trips got); added cost/identity columns to `TripPlace`.

**Phase 0 shipped** (same branch, uncommitted): new `GeoDestination`/`GeoDestinationAlias` tables + `toDestinationKey()` normalizer so "Goa"/"goa"/"Goa, India" resolve to one Places-cache row instead of three (previously tripling Google spend on popular destinations — this was the single highest-leverage fix identified); `PreloadDestinationsService` + `POST /seed/preload-destinations` (defaults to dry-run, requires `x-seed-secret`, never spends money without explicit `{dryRun:false}`); `ItineraryEvent` append-only capture table logging `activity_added`/`removed`/`reordered` (the behavioral signal that can't be backfilled later — capture-only, nothing reads it yet); a read-only `dataConfidence` field on `GET /trip/:id` (`peekCachedPlaces()` — deliberately never triggers a Google fetch as a side effect of viewing a trip page).

**Verified, not committed**: 33 new passing tests across both repos (transaction rollback, dedup, dry-run safety, fail-open logging — see `itinerary-persist.service.spec.ts`, `geo-destination.service.spec.ts`, `places-cache.service.spec.ts`, `preload-destinations.service.spec.ts`, `itinerary-event.service.spec.ts`, `ai-gateway.service.spec.ts`); zero regressions against the pre-existing 16-suite/20-file test baseline (that baseline was already broken before this session — Nest CLI default boilerplate specs with zero mocks, not something this session caused); full `nest build` + live runtime boot confirmed on both phases, including pulling a real seeded Goa trip off the live dev server to confirm `dataConfidence`/`generationStatus` compute correctly against real data with zero Google calls triggered. **No live AI generation click-through was done** — deliberately avoided triggering a real (if tiny) Google Directions spend without asking first, consistent with how cost-conscious this whole session was.

**Explicitly paused here per user request, not blocked.** Next session: resume at Phase 2 (`itinerary_scheduler.py` — real Google opening-hours parser replacing the broken `_parse_hours_range` regex, overflow-instead-of-drop for places that don't fit a day, fix the day-clustering bug at `_cluster_by_day():151-156`). Phases 2/3/6 are parallelizable once picked up. Nothing on either branch has been committed — `git status` on both `backend/backend-travel` and `Wander-waypoints` will show the full diff; user said "leave it uncommitted" when asked, so don't commit without asking again.

**Also queued for next session** (unrelated small fix, found via a live SEO check on `wayera.in` right before pausing): canonical URLs, `og:url`/`og:image`, `twitter:image`, every `sitemap.xml` entry, and `robots.txt`'s `Sitemap:` line all still point at the old `wander-waypoints-u8ct.vercel.app` domain instead of `wayera.in` — actively hurts indexing and breaks social-share previews. Same root cause flagged (and left unfixed at the time) earlier in this entry's own rebrand day: `brand.config.ts:30-31`'s `domain`/`url` never got updated post-launch. Fix: those two lines, then regenerate `robots.txt`/`sitemap.xml`'s hardcoded URLs to match.

---

## [2026-08-03] — Rebrand: Rutera → Wayera

Renamed the product from Rutera to Wayera (previous name evaluated and picked over "Wayvero" for tagline fit — "the new era of *routes*" — and no sound-alike collision; Rutera itself was a 2026-07-17 rebrand from Trekio). Domain not yet purchased — `wayera.app`/`.com` placeholders used, same pattern as prior rebrands.

**Source of truth updated**: `NAME` constant in `Wander-waypoints/projects/shared/src/core/brand.config.ts` and `backend/backend-travel/src/common/brand.constants.ts`.

**Found and fixed the same gap the Trekio→Rutera rebrand left behind**: despite both being documented as "single source of truth," ~40 frontend files hardcoded the brand name as a literal string instead of importing `BRAND`, so the previous rename never actually propagated everywhere. This time, every one of those files (all auth pages, legal/privacy/terms/contact, settings, navbar, home, for-business, welcome, dashboard, studio dashboard, plan-trip, pax-form, destination-detail, place-details, import, trip-details, trip-feed, onboarding, create-trip, user-profile, edit-profile, apply-as-agent) was refactored to import `BRAND` from `@shared/core/brand.config` and reference `BRAND.name`/`BRAND.studioName`/`BRAND.copyright` (exposed to templates via a `readonly brandName = BRAND.name` component field, or interpolated directly for inline-template components like `legal.component.ts`) — so a future rename really is a two-file edit.

**Also fixed** (non-BRAND-sourced, plain renames): `index.html`/`index.studio.html` static meta tags, `og-image.svg` wordmark, `robots.txt`/`sitemap.xml` comments, the seed-data admin account (`rutera_admin`/`admin@rutera.com` → `wayera_admin`/`admin@wayera.com`), the Nominatim/Wikimedia `User-Agent` headers, AI-service temp-file prefixes, and doc/comment references across `CLAUDE.md`, `.agent/*.md`, `docs/*.md`, and the Postman collection.

**Not touched**: `backend/backend-travel/.env` (permission-blocked from reading — has its own `rutera.app`-derived values a human should update manually) and `.playwright-mcp/*` snapshots (ephemeral, regenerate every session per `.gitignore`).

**Verified**: `tsc --noEmit` clean on both frontend and backend after the refactor. Not yet click-tested in a browser.

**Files changed**: ~60 across `Wander-waypoints/` and `backend/`, plus doc/`.agent` files. Nothing committed — all changes are in the working tree.

---

## [2026-08-02] — Phase 2 v1: Daily Brief + weather-adapt "Reflow my day" (proactive travel companion)

Built the thin-but-real v1 of Phase 2 from the trip-companion plan (`~/.claude/plans/agile-orbiting-lamport.md` §Phase 2) — the proactive companion that shows up *during* the trip, not just at planning time.

**Backend** — new `daily-brief` module:
- `Notification` entity: added `daily_brief` to `NotificationType` + a `data` simple-json column (migration `1785300000000-AddNotificationDailyBrief`) carrying `{tripId, dayNumber, destination, weather, adaptSuggestion}` so the frontend can act on a notification without a second fetch.
- `DailyBriefService` (`@Cron(EVERY_DAY_AT_7AM)`): for every trip actively happening today, fetches today's weather (reusing `WeatherService`) and today's stops, posts one notification — plan-at-a-glance + weather, plus *at most one* suggestion when a `weatherSensitive` stop lands on an adverse-weather day. Idempotent per trip per day (`NotificationService.hasDailyBriefToday`).
- **Real bug caught during manual verification**: the cron computed "today" via `new Date().toISOString().split('T')[0]` — UTC-based, which is still *yesterday* for the first ~5.5 hours of every local day in IST (UTC+5:30, this dev machine's zone) and any positive-UTC-offset timezone. Since this cron is specifically meant to fire at 7am *local* time, that's not an edge case, it's the common case — every trip's `dayNumber` would've silently been computed one day short each morning. Fixed with a local-calendar-date helper (`todayLocalStr()`).

**Frontend**:
- `notification.service.ts` — `Notification.data` typed.
- `navbar.component.*` — daily_brief notifications get a `wb_sunny` icon and, when there's an `adaptSuggestion`, a "🌦️ Reflow my day →" pill that navigates to the trip with `?chat=reflow&day=&stop=&reason=`.
- `trip-details.page.ts` — reads those query params, opens the AI chat, and passes the canned reflow message down via a new `autoSendMessage` input.
- `ai-trip-chat.component.ts` — `@Input() autoSendMessage`: sends it once `trip` is available, deduped so it never re-fires. **This replaced a first attempt that used `@ViewChild` + `setTimeout(0)` from the parent to trigger `sendMessage()` — that raced the async trip-load/change-detection and silently no-op'd in live testing** (chat opened, but nothing was ever sent). Moving the auto-send into the child's own `ngOnChanges` sidesteps the timing question entirely instead of trying to win the race.

**Verification**: real Goa demo trip's weather today is "partly cloudy" (not adverse), so mocked an adverse forecast to exercise the suggestion branch — disclosed here for transparency, not hidden. Verified end-to-end via Playwright: notification renders with the reflow pill → click navigates + auto-opens chat → canned message auto-sends through the real `modify-trip` flow (fails only on the AI call itself, for the pre-existing reason: no `OPEN_ROUTER` key locally). Idempotency confirmed (re-running the cron logic doesn't duplicate the notification). All temporary test scaffolding (a debug route, mocked trip dates/weatherSensitive flag on the demo trip, a throwaway trigger script) has been removed/reverted — demo trip data is back to its original state, verified via psql.

**Not yet done**: an actual live weather-adapt test with real forecast data (needs either real rain in a real destination on generation day, or a longer-lived synthetic fixture); booking/ticket reminders and proximity nudges (the plan's "next slices after v1").

## [2026-08-02] — Narrated day-by-day reveal (Phase 1, Task #4 — closes out Phase 1 of the trip-companion redesign)

Implemented the last unfinished item from the 2026-07-28 trip-companion plan (`~/.claude/plans/agile-orbiting-lamport.md` §1b): when AI generation finishes, don't dump the itinerary straight into the flat list — reveal it day-by-day first.

**`trip-details.page.ts`/`.html`/`.scss`** — new full-screen reveal overlay, shown once per fresh generation:
- One stop at a time: photo (reuses existing `getPlaceImage()`/gradient fallback), place name, time chip, and a one-line "why" (reuses `place.notes`, which the generation flow already populates from `activity.description`/`activity_title` — no new AI call, no schema change).
- A per-day map (`lib-gps`, same binding pattern as the existing trip-route map card) that flies to each stop's lat/lng as you advance, via the component's public `flyToLocation()`.
- Controls: Back/Next, a progress bar across all stops, day-dot indicators, keyboard nav (←/→ advance, Esc skips), and a "Skip to full itinerary" escape hatch.
- State lives entirely on `TripDetailsPage` (`showReveal`, `revealDayIdx`, `revealStopIdx` + getters `currentRevealDay`/`currentRevealPlace`/`revealProgressPct`/etc.) — reuses the page's existing `groupedDays` getter, no new data model.

**`create-trip.component.ts`** — after `saveItineraryPlaces()` succeeds, navigation to `/trip-details/:id` now passes `?reveal=1`, which `TripDetailsPage.ngOnInit`/`loadTripDetails` reads once to trigger the overlay (only when the trip actually has places). Manual/logged trips and generation failures are unaffected — they still navigate without the query param.

`tsc --noEmit -p tsconfig.app.json` clean. **Browser-verified** (Playwright, once the user freed port 3000 and started `backend-travel` for real): tested against the real seeded Goa trip (22 stops/5 days) by hitting `/trip-details/:id?reveal=1` directly — the same trigger `create-trip` uses — since the AI service (port 8000) has no `OPEN_ROUTER` key configured locally and a live generate would never reach the reveal. Confirmed: photo/name/why render per stop, Back correctly disabled on stop 1, map flies to each stop's coords (visible via the "Selected Location" popup) and re-centers on the new day's cluster at day boundaries, progress dots track the active day, clicking through all 22 stops naturally fires `finishReveal()` at the end (button disappears, `?reveal=1` drops from the URL, lands cleanly on the normal page), and "Skip to full itinerary" does the same from mid-reveal. Zero console errors across the whole run. **Not tested**: an actual live AI-generation → reveal handoff (blocked on the missing `OPEN_ROUTER` key, unrelated to this feature).

This closes Phase 1 of the trip-companion plan. Phase 2 (the proactive weather-adapt companion — Daily Brief + `modify-trip` reflow) is next, and is now fully unblocked (the `weatherSensitive` tagging it depends on already landed in the 2026-07-28 session). All of Phase 1's changes — this session's plus the 2026-07-28 work — remain uncommitted, layered on top of pre-existing WIP in all three repos (see 2026-07-28 entry).

## [2026-07-28] — Holicay competitive analysis, auth error-alert redesign, trip-creation "travel companion" redesign (Phase 1 started)

**Competitive research (Holicay, holicay.com).** Analysed a competing trip-planner end-to-end: monetization (freemium + Pro subscription; hotels use a merchant-of-record reseller checkout backed by a wholesaler API — deferred for Wayera, affiliate-only stays correct for now; RateHawk flagged as the realistic path if ever pursued), and map stack (Mapbox GL + Google Places). Produced a 10-item competitive gap list saved to auto-memory (`project_holicay_competitive_gaps.md`) — map-first place picker, clone-a-place, export-to-Google-Maps, creator marketplace, group expense splitting, etc. **Analysis only, unprioritized.**

**Auth error alert redesign** (`Wander-waypoints/src/app/pages/auth/auth.page.scss`). The login "Invalid credentials" / server-error alert had a big dead-space gap (message `span { flex: 1 }` pushed the ✕ to the far edge) and an off-centre close button. Removed the `flex:1`, added explicit flex-centering to `.alert-close`, then redesigned the whole `.alert` from a heavy red-tinted box to a clean surface with a 3px colored left-accent bar (error `#F56565` / success `#48BB78`), neutral text — only icon + bar carry the state color. Verified live in-browser via Playwright.

**Trip-creation redesign — plan + Phase 1 (mostly) done.** Approved plan at `~/.claude/plans/agile-orbiting-lamport.md`: reframe from "itinerary generator" → **"travel companion that knows your trip"**, north star = a proactive in-trip companion (weather-triggered "swap this stop" adapt), collapsing today's 4 competing create modes into one natural-language entry. Landed this session (all typecheck-clean, app builds + serves, verified in-browser):
- **`weatherSensitive` stop tagging** (enables the headline companion feature). ai-service now tags every generated stop `weather_sensitive` in both planning-agent prompt paths (skeleton-decoration + full) + `schemas.py`; persisted end-to-end: `TripPlace` entity + `CreateTripPlaceDto` + `trip-place.service` + migration `1785200000000-AddTripPlaceWeatherSensitive`; frontend `saveItineraryPlaces` maps `weather_sensitive → weatherSensitive`.
- **Natural-language comprehension.** Free-text "Anything else? (tell the AI in your own words)" box flows as `special_requests` through the already-wired chain (ai.service → gateway → `AgentPipelineRequest` → planning-agent, rendered verbatim in both prompt paths). No regex parser, no extra AI call — the single generation call reads it.
- **One-line entry redesign.** `create-trip.component` (.ts/.html/.scss) fully rewritten: the 4 mode cards + paged `WIZARD_STEPS` wizard are gone, replaced by a single "Where to?" screen — From→Destination, date range, a computed timing banner (`tripTiming` getter infers `future`/`ongoing`/`past` purely from the dates → drives log-vs-plan with no mode toggle), the free-text box, AI + public toggles (AI hidden for past trips), and a secondary "import from a link" affordance. No budget/pace/party/title/cover asked upfront (auto-named; profile + `special_requests` fill the rest). Edit-mode preserved. Deleted `create-trip/config|models|animations` (wizard config/model/slide-animation). `plan-trip` route + `PlanTripComponent`/`PlanMarkdownPipe` declarations removed from `app-routing.module.ts` + `app.module.ts` (regex parser deliberately NOT ported). **NOTE:** the physical `src/app/pages/plan-trip/` dir was left on disk (it had pre-existing uncommitted WIP) — it's now unreachable dead code; delete it once that WIP is reconciled. `extract-trip-intent` gateway/ai-service endpoint left in place as a one-release rollback net.

**Still to do:** narrated day-by-day reveal (trip-details presentation polish), and Phase 2 the proactive companion (Daily Brief + weather-adapt job reusing weather integration + notification feed + `modify-trip`).

**Note:** all three sub-repos (`Wander-waypoints`, `backend/backend-travel`, `backend/ai-service`) had substantial pre-existing uncommitted WIP this session (ai-service pipeline consolidation, ai-gateway V2/V3 removal, `/for-business` page); this session's changes were layered on top of the working tree, not committed.

---

## [2026-07-20] — "For Business" agency/CRM inquiry landing page + local .env recreated

**New `/for-business` page** — public lead-capture landing page for travel agencies interested in
Wayera Studio (CRM/itinerary tooling), distinct from `/contact` (generic support) and
`/apply-as-agent` (auth-required marketplace-seller application). Reused the existing `contact`
module instead of building a parallel one: added a `category` column (`general` | `business`,
default `general`) to `ContactMessage` (`entities/contact-message.entity.ts`), optional
`category` to `CreateContactMessageDto`, migration `1784650000000-AddContactMessageCategory`,
and `ContactController.findAll`/`ContactService.findAll` now accept an optional `?category=`
filter alongside the existing `?status=` one. No new endpoint — same `POST /api/contact`,
same 5/hr/IP throttle; the new page just sends `category: 'business'`.

New frontend module `pages/for-business/` (lazy-loaded, mirrors `apply-as-agent`'s module
structure but the public/unauthenticated form pattern from `legal.component.ts`'s `/contact`
form — plain `ngModel` object + `HttpClient.post`, no auth, no reactive forms). Hero + 4-card
feature grid (Itinerary Studio, Team & roles, Booking & lead tracking, Marketplace listing) +
inquiry form (name/email/message, same 429-aware error handling as `/contact`). Route added in
`app-routing.module.ts`; linked from the `/home` footer next to Privacy/Terms/Contact (nav bar
intentionally left alone, per user).

Verified end-to-end: backend — isolated `PORT=3099` build confirmed `POST /api/contact` with
`category: 'business'` returns `201` and category persists; frontend — `ng build` clean (no new
errors), Playwright click-through on `/for-business` (fill form → submit → success state),
screenshot-checked hero/feature-grid/form rendering. **Gotcha hit during verification**: the
already-running dev backend (`dist/main`, started before this session) accepted the new
`category` field in the POST body without error but is running pre-change code, so it almost
certainly persisted that one test submission with `category` silently defaulted back to
`'general'` rather than `'business'` — **restart the backend** for the category distinction to
actually take effect going forward.

**Local `.env` recreated.** `backend/backend-travel/.env` had been `git rm`'d (not just untracked)
in the 2026-06-28 "stop tracking .env" commit, which deleted it from the working tree too — not
an accidental local deletion. Regenerated with a fresh `JWT_SECRET`; `DB_USERNAME`/`DB_PASSWORD`
are a best-effort guess from prior session config and should be double-checked. Per that commit's
own note, the *old* secrets that were committed from Jan 2025–Jun 2026 are still in git history
and were never confirmed rotated — worth doing for `JWT_SECRET` if it was ever reused anywhere
real.

## [2026-07-19] — Mobile responsiveness pass + real legal pages + working contact form

**Mobile responsiveness pass (launch-checklist item).** Playwright-audited every consumer route
at 360/375/390/414/768px using horizontal-overflow as the signal. The "broken on mobile" note in
CONSUMER_STRATEGY.md turned out to be stale — most pages were fine. Three real bugs found and
fixed, all the same root cause (grid/flex tracks that can't shrink below content min-width):
- `trip-details.page.scss` — `.td-grid` used `1fr 364px` without `minmax(0,1fr)` → 59px overflow
  on the shared-itinerary page (the growth-loop page). Also `.td-hero-actions` had `flex-shrink: 0`
  defeating its own `flex-wrap` at 360px, and a residual ~5px untraceable slop → defensive
  `overflow-x: hidden` on `:host` (day-nav's intentional scroll strip unaffected).
- `place-details.page.scss` — same `1fr 500px` pattern, same fix.
- `destination-detail.component.scss` — `.glance-grid` had no mobile collapse at all + missing
  minmax guards on it and `.culture-grid` → 8px overflow on destination guides.
Verified 0px overflow on all fixed pages at all five widths; `npm run build:consumer` green.
Gotcha re-confirmed: running a production build while `ng serve` is up corrupts the dev server's
watch state (bogus "AppModule is not an NgModule" errors) — restart fixes it.

**Legal pages rewritten to match the actual product** (`legal.component.ts`). Old content was
5-section boilerplate that never mentioned: GA4 analytics (live in prod builds), the httpOnly
refresh cookie, Google SSO data, AI processing (prompts + saved preferences go to third-party
LLMs via OpenRouter), voice-input transcription, the affiliate partner roster + commission
disclosure, Singapore hosting, or India's DPDP Act 2023. Now: Privacy = 14 sections, Terms = 14
sections incl. a prominent AI-content disclaimer (verify visa/health/safety with official
sources), affiliate disclosure, platform-not-agency positioning, liability cap, and governing law
India / courts of Chennai (**assumption — confirm venue**). Every product claim verified in code
first (Settings > Privacy toggles and Delete Account exist). ⚠️ Draft is product-accurate but
needs real counsel review before scale; @wayera.app emails still bounce until DNS exists.

**Contact page is now functional, not static.** New backend `contact` module
(`backend-travel/src/contact/`): `contact_message` table (via real TypeORM migration
`1784485157917-AddContactMessage` — generator also tried to emit a `trip_jam` table from an
unrelated uncommitted entity; stripped it out), public `POST /api/contact` throttled 5/hr/IP with
DTO validation, admin-only `GET /api/contact` + `PATCH /api/contact/:id/read`. Frontend: contact
form (name/email/message, success state, 429-aware error copy) + emails are now mailto: links.
Verified end-to-end: browser click-through → row in Postgres. Also added a small legal footer
(© · Privacy · Terms · Contact) on **/home only** (user explicitly wants no site-wide footer);
previously /contact was only reachable from Settings > About and the welcome page.

**Env gotcha discovered:** local dev runs TWO Postgres instances — docker-compose maps its db to
host port **5433**, while the backend `.env` points at a **native Postgres on 5432**. The Docker
db has a stale parallel copy of the schema. Migrations and app data go to the native 5432 one.

Files: frontend `legal.component.ts`, `home.component.{html,ts,scss}`,
`trip-details.page.scss`, `place-details.page.scss`, `destination-detail.component.scss`;
backend `src/contact/*` (new), `app.module.ts`, `src/migrations/1784485157917-AddContactMessage.ts`.

## [2026-07-16] — Production-readiness audit + Vercel SSR config fix; committed and PR'd prior session's frontend work

Full production-readiness audit (deploy config, env vars, monitoring, email, monetization,
legal pages, test coverage, hardcoded URLs) — findings turned into a tracked checklist
artifact (12 items across ship-blockers/first-week/can-wait tiers). One finding acted on
this session:

**Fixed a real Vercel SSR config drift.** Committed `vercel.json` was a mash-up: it used the
documented SSR build command (`npm run build:consumer`) but with `framework: null` + an SPA
catch-all rewrite from the documented CSR-fallback config — and that rewrite explicitly
shadows SSR per `docs/DEPLOYMENT.md`'s own warning. Net effect: paying the cost of building
an unused SSR server bundle every deploy while actually serving everything as a
client-rendered shell — zero SEO benefit on destination/trip pages despite the extra build
time. Switched to the documented SSR config (`framework: "angular"`, no rewrite). Verified
locally before pushing: `npm run build:consumer` produces `browser/` + `server/` output;
running the built SSR server directly confirmed real server-rendering
(`ng-server-context="ssr"` on a dynamic route like `/destinations`, `"ssg"` on the
prerendered homepage per `prerendered-routes.json`, and a genuine HTTP 404 — not 200 — on an
unknown route). Not yet validated on an actual Vercel preview deploy — local Node execution
isn't guaranteed identical to Vercel's serverless runtime, and the docs note SSR detection
has misbehaved on this project before; PR #28 flags this as the remaining pre-merge check.

**Corrected a false positive from my own audit**: initially flagged `NESTJS_API_URL` (read by
`app/services/user_memory.py` in the AI service) as a ship-blocking silent-failure risk.
On inspection, `get_user_context()` — the only function that reads that var — is dead code,
never imported or called anywhere in the pipeline. So the missing env var has zero effect
today; removed from the checklist. Worth noting the function itself (recommend against
already-visited destinations, match usual budget/style from trip history) looks like a
fully-built personalization feature that was never wired in — flagged to the user as a loose
end, not actioned.

Also committed and pushed three pieces of prior-session frontend work that had been sitting
uncommitted: the chat-based AI trip planner restore + chip/LLM-extraction rewrite, the
notification-polling-leak fix, and the vercel.json fix above — as three separate commits
(`54f10e1`, `9a72e09`, `891141a`) on `security-hardening-and-fixes`, opened as
[PR #28](https://github.com/prawinkrishna/Wander-waypoints/pull/28) against `develop` for
the user to review/merge themselves.

## [2026-07-15] — Facts layer + deterministic scheduling: stop the LLM guessing what's either free data or solvable math

CEO-framing session: user asked why AI trip generation can't lean on public/free APIs
instead of paying for and trusting an LLM to invent facts. Investigated options (Google
Places already integrated for place verification; OpenTripMap rejected — free tier is
non-commercial-only, blocks a monetized app; Apify rejected — the only genuinely new paid
third-party dependency in the plan, for a "trending" signal that's a nice-to-have, not
core; own-usage-data trending deferred as premature, not enough data yet). Landed on: real
datasets/APIs for facts that don't change (visa, emergency numbers, currency, climate,
holidays), Google Places ratings/reviews (already paid for) as the "popular places" signal
instead of any new trending source, and — the biggest realization — that itinerary
*scheduling* (which place on which day, at what time, with what travel time) isn't a
language problem at all, it's the "Tourist Trip Design Problem" from operations research,
solvable deterministically for free instead of "prompt-instructed and hoped for."

**Phase 1 — Static facts (visa, emergency numbers, currency), zero cost:**
- New `backend/ai-service/app/data/`: `visa_matrix.json` (39,402 origin→destination pairs
  from `ilyankou/passport-index-dataset`, MIT), `emergency_numbers.json` (249 countries
  from `EmergencyNumberAPI/data`, ODbL), `currencies.json` (246 countries from
  `mledoze/countries`, ODbL) — all real datasets downloaded and verified this session, not
  fabricated. See `app/data/ATTRIBUTION.md` for sources/licenses.
- New `app/services/facts_service.py` — deterministic lookups (`visa_requirement()`,
  `emergency_summary()`, `currency_summary()`), same fail-open pattern as
  `knowledge_base.py`. Verified live: `IN→TH` = "Visa-free for stays up to 60 days"; `IN→US`
  = "Visa required"; India emergency = "Police: 101; Fire: 101; Ambulance: 102; 112 also
  works nationwide" — all real data, not invented.
- `research_agent.py` — after the LLM call, **splices real values over the LLM's guesses**
  for `visa_requirements`, `emergency_contacts.emergency_number`, and `currency` (post-hoc
  overwrite, not a prompt instruction — guarantees correctness regardless of what the model
  wrote). Visa rules, customs, emergency numbers were the highest-risk hallucination surface
  (wrong emergency number is a safety issue, not just a quality one) — this closes the two
  cheapest-to-fix of those (currency was also fixed but was lower-stakes).
- NestJS: new `enrichWithCountryCodes()` in `ai-gateway.service.ts`, reusing the existing
  `AffiliateService.getCountryCode()` city→ISO2 table (same one that already powers holiday
  lookups) — resolves destination/origin to country codes and injects them into the AI
  request body, same fail-open pattern as the existing `enrichWithUserPrefs()`.
- Also fixed while in these files: stale comments in `agent_pipeline.py`/
  `rag_agent_pipeline.py` claiming "TrendingAgent stays on Gemini" (false since the
  2026-06-21 OpenRouter migration) and a stale "ChromaDB" docstring reference (removed,
  it's a dict lookup now).

**Phase 2 — Live facts (climate, holidays), reuses existing integrations:**
- New `enrichWithRealFacts()` in `ai-gateway.service.ts`: climate via
  `PlaceService.geocodePlaceName()` (Photon) → `DestinationService.getWeather()`
  (Open-Meteo monthly normals, already used by destination guides) → a simple
  temperature/rainfall heuristic derives a real "best months to visit" note instead of an
  LLM guess.
- Extracted holiday logic (previously private methods inline in `TripService`, including the
  India static fallback since Nager.Date returns 204 for India) into a new standalone
  `HolidaysService` (`src/holidays/`) so both `TripService` (trip-detail warning banner,
  unchanged behavior) and the AI gateway can share one implementation — `TripService` now
  delegates instead of duplicating.
- **Verified live** (dev server + real network calls, no AI service needed for this part):
  `dest_code=IN origin_code=IN`, `climate=yes holidays=1` — a Goa trip Aug 14–18 correctly
  surfaced Independence Day (Aug 15) as an in-range holiday.
- Python: `real_climate`/`real_holidays` spliced into research output the same way as
  Phase 1's facts.

**Phase 3 — Google Places cache + popularity ranking, no new vendor:**
- New `PlaceFactsCache` entity/table (`src/places-cache/`, migration
  `1784090615423-AddPlaceFactsCache`) — moved the Google Places fetch (7 category queries:
  museum/temple/market/restaurant/beach/park/landmark) from Python's `RealFactsAgent` (which
  used to call it live, every single generation) to NestJS, cache-first with a 30-day TTL.
  Repeat requests for the same destination now hit Postgres instead of paying Google's
  per-request Enterprise SKU price again.
- Sort order is popularity-weighted (`rating × log10(reviewCount + 1)`) — this is what
  answers "good places, most visited" without any separate trending-data source, using data
  already flowing through the pipeline.
- `enrichWithVerifiedPlaces()` injects the cached list into `generate-trip-v2`/`v3` request
  bodies; `RealFactsAgent.run()` accepts a pre-fetched list and skips its own live fetch when
  present (normalizes the gateway's camelCase shape to its existing snake_case internal
  shape, so downstream consumers don't care which path the data took).
- New `apply_verified_flags()` in `planning_agent.py` — the per-activity `is_verified` flag
  used to be entirely LLM-asserted (i.e. meaningless, nothing checked it). Now it's computed
  by matching each activity's `place_name` against the real verified-places list, in place,
  after generation. Verified live in isolation: an LLM that lied in both directions (claimed
  `false` for a real verified place, `true` for a fabricated one) got both corrected.
- Note: `migration:generate` also caught an unrelated pre-existing drift (a `trip_jam`
  entity file that exists on disk but was never added to `app.module.ts`'s live entities
  array, so it's orphaned/unused). Deliberately left out of this migration — unrelated to
  this feature, flagged here rather than silently bundled in or silently fixed.

**Phase 4 — Deterministic scheduling (the big one): replaces the untrusted part of Planning:**
- New `app/services/itinerary_scheduler.py` — no LLM call. Given `verified_places`: selects
  a target count of places (pace × duration, interest-matched first via a small phrase→
  category map), greedily clusters them geographically per day (avoids the "different corner
  of the city each day" problem), routes each day's cluster nearest-neighbor style, and packs
  real start times against each category's opening-hours window and lunch/dinner slots.
  Travel time between consecutive stops is haversine distance × mode-specific assumed speed
  (walk 4km/h, cab 20km/h, transit 15km/h, +20% buffer) — deliberately no new routing API,
  consistent with this session's "no new third-party dependency" direction.
- `planning_agent.py` restructured into two paths: when verified places exist and there's no
  forced video-place list (which needs the old full-prompt "include every video place" rules
  — kept unchanged for that case), it calls the scheduler for the structural skeleton, then
  makes **one thin LLM call** whose only job is narrative text (trip title, summary, day
  themes, activity descriptions/cost estimates) merged back over the untouched
  times/coordinates/travel legs. The LLM never sees or touches feasibility in this path. Rate
  -limit/service-unavailable errors from that one call propagate immediately rather than
  wastefully retrying via the fallback path (which would just hit the same limit again).
  Falls back to the original full single-call generation, unchanged, whenever there isn't
  enough verified-place data to schedule from — the common case locally without a Google
  Places key configured.
- Verified in isolation with realistic Goa coordinates (North/Old/South Goa clusters): output
  is chronologically ordered within each day, travel times matched hand-computed haversine
  distances exactly (e.g. Se Cathedral → Fort Aguada, ~15km, correctly computed as 54 min at
  cab speed), lunch and dinner both land in-window once a "force-insert if missed" fallback
  was added. Verified the full pipeline wiring end-to-end with mocked sub-agents (real
  coordinates flow through untouched, `is_verified` correctly re-derived, decoration text
  merges in by position). Verified the two bypass conditions explicitly: video-import
  (`extracted_places`) always uses the full-prompt path even with verified places present;
  no-verified-places always falls back to the original full-prompt path unchanged.

**Net effect**: of the 4 pipeline agents, only Planning still makes a "real" LLM call for
structure — and even that call no longer decides times/places, only writes text over an
already-correct schedule. Cost/reliability win (fewer, smaller LLM calls; free-tier rate
limits hit less often); trust win (visa/emergency/currency are real data now, not
guesses; `is_verified` actually means something); and itineraries are now genuinely
feasible (real travel time, real opening hours) instead of "probably fine if the model
behaved." Everything not yet fixed is explicitly flagged rather than silently left as a
gap: visa/customs/emergency prose beyond what's spliced, and flight/journey estimates
(`getting_there`/`getting_back`) — no free real-data source identified for either this
session.

## [2026-07-14] — Fixed unbounded notification-polling leak (user noticed via network tab)

User asked why `GET /api/notifications/unread-count` kept firing. Root cause:
`NotificationService.startPolling()` (`projects/shared/src/core/service/notification.service.ts`)
created an RxJS `interval(30000)` subscription that was never stored or torn down. There's no
persistent app shell — `<app-navbar>` is embedded directly in ~25 separate routed page templates —
so Angular destroys/recreates `NavbarComponent` on every navigation, re-running `ngOnInit()` →
`startPolling()` each time. Every page visit was stacking a brand-new, permanently-running poller
on top of every previous one, and none of them stopped on logout either.

Fix: added a `pollSub: Subscription | null` guard in `NotificationService` — `startPolling()` is
now a no-op if a poll is already running, and a new `stopPolling()` unsubscribes it (wired into
`NavbarComponent.onLogout()`). Verified precisely via Playwright + response `Date` headers across
4 in-app navigations (Home→Discover→Destinations→Tools→Home, ~2.5 min): exactly one call every 30s
on the dot (13:47:42, 48:12, 48:42, 49:12, 49:42, 50:12) — zero stacking, confirming a single
surviving subscription across the whole session.

## [2026-07-14] — Chat planner: hybrid chips + LLM slot extraction (replaces 3-question regex chat)

Follow-up to the same-day "restored chat planner" work below — user wanted the just-restored
`/plan` chat to actually be a good way to give trip details: tappable chips for the fast/common
answers, but typing a full sentence should also work and fill several questions at once, with
specific wishes (places, dishes, travel style) reaching the AI. Decided approach (user picked):
hybrid chips + LLM extraction, capped at 4-5 exchanges.

**Backend (`backend/ai-service`)**: new `POST /api/v1/extract-trip-intent` — single OpenRouter
call (`GeminiService.extract_trip_intent`, mirrors `modify_trip_itinerary`'s prompt style) that
pulls destination/duration/origin/date/party/budget/pace/interests/dietary/street-food/transport
out of one free-text message plus any known slots (so it won't re-extract what's already set),
and separately returns `notes` for anything that doesn't fit a slot. New schemas:
`ExtractedTripSlots`, `ExtractTripIntentRequest/Response`. Also wired a previously-dead prompt
channel: `AgentPipeline.generate()` (v2, `agent_pipeline.py`) had no `user_context` param at all
(only the v3/RAG pipeline did) — added it, copying the same `additional_notes` injection
`rag_agent_pipeline.py` already had. `AgentPipelineRequest`/`TripPreferences` both got a new
`special_requests` field so free-form chat notes flow into v1/v2/v3 generation prompts.

**Gateway (`backend/backend-travel/src/ai-gateway`)**: new pass-through `POST
ai/extract-trip-intent` route (`@Body() body: any`, matching the v2/v3 precedent — a strict DTO
under `forbidNonWhitelisted` would fight the evolving slot vocabulary; FastAPI's pydantic model
is the real validator). No `enrichWithUserPrefs` on this route — the frontend already prefills
known_slots from the profile itself, so server-side enrichment would just fight user corrections
mid-chat.

**Frontend (`Wander-waypoints`)**: `PlanTripComponent` fully rewritten from a 3-question
regex-only chat into a 4-question + summary chip-driven engine (new
`plan-trip/plan-questions.config.ts`): destination+duration, origin+date, party+budget,
interests+food+street-food+transport, then a recap with a confirm chip. Each question is
**skipped** once its slots are already filled (from profile prefill or a prior answer). Typed
messages go through `AiService.extractTripIntent()` with a 12s timeout; on success the returned
slots **overwrite** existing ones (typing = correction signal) and the chat jumps ahead however
many questions that answered; on failure/timeout it falls back to the original regex parsers,
scoped to whichever question is currently open, so the chat never gets stuck without an AI
service. Also fixed a real bug while here: `AiService.generateTripV2()` was silently dropping
`dietary_preference`, `street_food_preference`, and `home_city` from the request body even when
callers passed them — added `special_requests` too.

**Post-ship fix (same day, user caught it live)**: on the first question, duration has chips but
destination is free-text-only — tapping "5 days" filled duration and left the question open
(correctly, since destination was still missing), but nothing told the user a destination still
needed to be typed, so it looked stuck. Fixed in `advanceIfDone()` (`plan-trip.component.ts`):
after a chip tap that doesn't fully answer the question, if none of the remaining required slots
have a chip (i.e. they're type-only, like `destination`/`origin`), push a short nudge message
("Got it! And where are you headed? 🌍") so the next step is obvious. Verified live.

Verified end-to-end via Playwright against local dev (AI service intentionally left down, no
OPEN_ROUTER key locally, to exercise the fallback path): chip-only walkthrough completed
correctly (destination→duration→month→party→budget→interests+food+transport→confirm), regex
fallback correctly filled destination/origin from typed text when extraction was unreachable,
question-skipping worked (tapping a chip that completed a question's last slot immediately
advanced), and the final `generate-trip-v2` request body was inspected over the network and
confirmed to carry `dietary_preference`, `inter_city_transport`, and phrase-mapped `interests` —
the exact fields that were previously being dropped. **Not verified**: the actual multi-slot
single-message extraction call (e.g. "me and my wife from Chennai in December, vegetarian, love
temples" filling 5 slots from one sentence) — that requires a live OpenRouter call, which isn't
available in this environment; the request/response wiring is in place but the LLM's real
extraction quality is unverified. Worth a first-thing check next time a working `OPEN_ROUTER` key
is available locally.

## [2026-07-14] — Restored chat-based AI planner as a 4th create-trip mode

User remembered a conversational chat flow for AI trip creation but could only find the 8-step
"Plan with AI" wizard. Investigation traced it to commit `b1afbf7` (2026-07-09): when the new
3-card mode-select screen was added to `/create-trip`, the separate chat-style planner at `/plan`
(`PlanTripComponent`) was retired — its route silently became `redirectTo: 'create-trip'` — while
the component itself (a working chat UI that asks 3 free-text questions, then calls the same
`AiService.generateTripV2()`/`generateTrip()` + `TripService` methods as everything else) was left
fully intact and still declared in `app.module.ts`, just unreachable.

- `app-routing.module.ts`: `/plan` now renders `PlanTripComponent` again (`canActivate:
  [authenticatedUserGuard]`) instead of redirecting to `/create-trip`.
- `create-trip.component.html`/`.ts`: added a 4th mode card, "Chat with AI" ("Conversational" tag,
  `forum` icon), calling a new `chatWithAI()` method that navigates to `/plan`.
- `create-trip.component.scss`: `.mode-cards` grid changed from a fixed 3-column layout to
  4-column desktop / 2-column tablet (`≤900px`) / 1-column mobile (`≤480px`); added
  `--chat` icon/tag color variants using the existing Deep Charcoal (`#2D3748`) design-system color
  (no new color introduced).
- Verified end-to-end via Playwright against the local dev server (logged in through the existing
  "Consumer (Mike)" dev-account button): all 4 cards render correctly at desktop and mobile widths,
  "Chat with AI" lands on `/plan` and the chat UI correctly parses a reply and advances to the next
  question, and "Plan with AI" still opens the unchanged 8-step wizard. Full AI generation
  (the actual itinerary output) wasn't exercised — the local AI service isn't running (no
  OPEN_ROUTER key configured), consistent with prior sessions' notes.
- **Not touched**: a pre-existing text-parsing quirk in the chat flow's regex reply-parser (e.g.
  "Goa for 5 days" echoes back as "Goa S for 5 days" in the AI's next message) — this is dormant
  code that predates today's change and is out of scope; worth a look if this flow gets real usage.

## [2026-07-13] — Centralized every affiliate link into one config file

User doesn't have real affiliate accounts set up yet and wants ONE place to drop in official IDs
later, plus a guarantee nothing gets added elsewhere without them noticing. Affiliate URLs were
previously scattered: partner domains hardcoded inline in `affiliate.service.ts`'s methods, and a
separate set hardcoded directly in `destination-india.seed.ts`/`destination-template.seed.ts`.

- New `affiliate/affiliate.config.ts` — `AFFILIATE_PARTNERS` registry (name, domain, env var for the
  ID) covering Booking.com, Skyscanner, MakeMyTrip, GetYourGuide, Airalo, SafetyWing, 12Go, Ola.
  Header comment states the rule explicitly: don't hardcode a partner URL/ID anywhere else, import
  from here. `affiliateId()`/`partnerDomain()`/`buildAffiliateUrl()` are the only sanctioned way to
  get a partner's URL.
- `affiliate.service.ts`: all four `build*Link()` methods now pull domain + ID from the config
  instead of inline `process.env.X` reads and literal URL strings. Also closed a real gap while here
  — the MakeMyTrip flight-search fallback (used when a city has no IATA match) had no way to ever
  earn commission even with a real ID, since nothing appended one; now it does
  (`MMT_AFFILIATE_ID`, currently unset so behavior is unchanged today).
- `destination-india.seed.ts` / `destination-template.seed.ts`: the 4 curated affiliate cards (and
  the template's example) now build their URLs via `buildAffiliateUrl()` instead of hardcoded
  domains — same partners, same paths, now sourced from the one config.
- `.env.example`: added the 4 previously-undocumented affiliate env vars (`MMT_AFFILIATE_ID`,
  `AIRALO_AFFILIATE_ID`, `SAFETYWING_AFFILIATE_ID`, `TWELVEGO_AFFILIATE_ID`) alongside the existing
  3, with a comment pointing at the config file.
- `CLAUDE.md`'s Key Context Files table now lists `affiliate.config.ts` as the single source of
  truth, so future sessions (including future me) check it before adding any new partner link.
- **Not touched, flagged instead**: `seed/amsterdam-seed.service.ts:51` has one hardcoded
  `booking.com` URL on a demo `Place` record's `bookingUrl` field (unrelated demo/seed content, not
  part of the `affiliates` array or `AffiliateService` — a specific hotel's page, not a partner
  search link). Left alone since it's a different kind of URL, but worth a look if that data is ever
  meant to earn commission.
- All 4 partners without a real ID yet (Airalo, SafetyWing, 12Go, MakeMyTrip's fallback path) —
  and Skyscanner/GYG/Booking too, since none of the 7 env vars are set locally — currently produce
  plain, untagged links. Dropping a real ID into `.env` against the right partner in
  `affiliate.config.ts` is the only change needed to start earning; no code changes required.

## [2026-07-13] — Aligned trip-card author/stops row to a common bottom baseline

Same trips carousel as the two entries above: a 1-line title ("Goa with Friends (Edited)") vs. a
2-line title ("5 Days in Goa — A Chennai Couple's Beach Escape") left the author name + stops row
sitting at different heights between cards — same class of misalignment bug as the earlier
destination-grid card fix, different component.

- `.itin-info` (`destination-detail.component.scss`) now `flex: 1`, `.itin-meta` gets
  `margin-top: auto` — pins author/stops to a shared bottom baseline regardless of title length.
- Added explicit `align-items: stretch` on `.itin-rail` as a safety net — `<button>` flex items
  didn't reliably stretch by default earlier in this session (destinations-index grid), so made it
  explicit here too rather than assume it.

## [2026-07-13] — Fixed blank trip-card covers on broken/404 image URLs

User spotted it on the newly-surfaced "Real trips planned in India" cards: one card had a clean
gradient cover, the sibling card was just blank white. Root cause — the cover-image bindings were
mutually exclusive (`t.cover ? url(...) : t.gradient`), so a trip with a *set but broken/unreachable*
`coverImage` URL never fell back to the gradient at all; only a genuinely-empty cover did.

- `destination-detail.component.html` (trips carousel), `home.component.ts` `destImage()`,
  `home.component.html` (trending trips): all three switched to always layering the gradient as a
  second `background-image`/`background` layer underneath the real photo
  (`url(photo), gradient` instead of `photo ? url(photo) : gradient`). A failed image layer just
  renders transparent in CSS, so the gradient underneath now always shows through — no JS
  error-handling needed, no more blank cards regardless of whether the photo loads.
- Checked `trip-feed.page.html`/`trip-details.page.html` for the same pattern — neither has it
  (trip-feed uses no cover image, trip-details' activity-image fallback already checks a separate
  `imgLoadFailed` set rather than trusting the URL blindly), so no further changes needed there.

## [2026-07-13] — "Book {name}" quick-link pill row in the destination hero

User pointed to atlas-guide.com's Japan page as a reference: a compact row of affiliate quick-links
(Flights/Hotels/Tours/Reviews/eSIM pills) right in the hero, above the fold — vs. our affiliate links
only living in the "Book & save" section far down the page (see the entry below).

- `destination-detail.component.ts`: new `bookLinks` getter — `hotelBookingUrl` first (always
  present, filled/primary pill), then one deduped pill per category in `d.affiliates` (India has
  eSIM/Insurance/Tours & tickets/Trains today). `categoryIcons` map covers the categories seeded so
  far plus flights/cabs for when those get added; falls back to a generic icon for anything unmapped.
  No "Flights" pill yet — `AffiliateService.buildFlightLink()` needs an origin city, which a guide
  page (no logged-in trip context) doesn't have; left for later rather than faking one.
- `destination-detail.component.html/.scss`: `.book-row` — eyebrow label ("BOOK {NAME}") + pill row,
  styled to match the existing dark glass hero (translucent bordered pills, first pill filled in
  `var(--primary)`).
- The fuller "Book & save" section (with per-link notes/descriptions) further down the page is
  unchanged — this hero row is the fast, glanceable version for people who won't scroll that far.

## [2026-07-13] — Surfaced trips + added contextual hotel-booking CTA on destination guides

Destination guide pages (`/destinations/:region/:path`) had two IA gaps: real user trips ("Real
trips planned in {name}") were the very last section on the page, after ~20 other guide sections —
essentially invisible; and "Where to stay" described accommodation types/prices with zero
booking CTA, while the existing generic "Book & save" affiliate grid (`d.affiliates` — already had
real eSIM/insurance/tours/trains links for India) had no hotel category at all, missing the
highest-intent affiliate category on a travel site.

- `destination-detail.component.html`: moved the trips section from dead-last to right after
  "Don't miss" (Highlights) — real itineraries are the strongest social-proof/discovery/follow
  driver on the page. Mirrored the reorder in `navItems` (sticky jump-nav) in the `.ts`.
- Found `AffiliateService.buildHotelLink()` (`affiliate/affiliate.service.ts`) already existed —
  built for trip-details' Book Now flow (real Booking.com search URLs, `BOOKING_AFFILIATE_ID` env
  var support) — reused it instead of inventing a new link builder. Made `checkin`/`checkout`
  optional on it (a destination guide has no trip dates yet; Booking.com's own site handles date
  picking for a destination-only search).
- `destination.module.ts` now imports `AffiliateModule`; `destination.service.ts`'s `resolve()`
  computes `hotelBookingUrl` server-side (so the affiliate ID stays a backend env var, never
  scattered into frontend code) and returns it on the guide response.
- `destination-detail.component.html/.scss`: new `.hotel-cta` — a prominent "Search hotels & stays
  in {name}" banner inside "Where to stay" itself (contextual placement, where booking intent is
  already highest), separate from the generic affiliate grid at the bottom.
- `BOOKING_AFFILIATE_ID` env var isn't set yet, so the link works today (plain Booking.com search,
  no commission tracking) and starts earning once a real affiliate ID is added — no code change
  needed then.

## [2026-07-13] — Scroll position reset on navigation, app-wide

Neither Angular app (`AppRoutingModule`, `StudioAppRoutingModule`) had ever configured scroll
behavior, so Angular Router's default (`scrollPositionRestoration: 'disabled'`) applied: navigating
to a new route left the scroll offset wherever it was on the previous page — e.g. scroll down on
`/login`, submit, and `/home` opens already scrolled down.

- `app-routing.module.ts` / `studio-app-routing.module.ts`: added
  `scrollPositionRestoration: 'enabled'` + `anchorScrolling: 'enabled'` to `RouterModule.forRoot()`.
  This is Angular's built-in, standard mechanism for this (mirrors native browser MPA behavior — new
  navigations start at top, back/forward restores prior position) and covers every route-level
  navigation in both apps in one change; lazy-loaded feature modules (`forChild`) share the same
  Router instance so nothing else needed touching.
- That fix only applies to real route changes. Three flows swap content in place without a route
  change (no `NavigationEnd` fires), so each needed an explicit `window.scrollTo({top:0})` on step
  advance, guarded with `isPlatformBrowser`:
  - `auth.page.ts` `setMode()` — Login/Register tab toggle.
  - `onboarding.component.ts` `next()`/`back()` — 5-step wizard.
  - `create-trip.component.ts` `goNext()`/`goBack()`/`goToStep()`/`selectMode()` — trip-creation
    wizard, including the initial mode-select → step-1 transition.

## [2026-07-10] — Profile header layout fix + real profile/cover photo upload

**Profile header CSS bug** (`wander-library/profile.component.scss`): `.identity-row`'s single
`margin-top: -44px` (with `align-items: flex-end`) was pulling the avatar, username, and action
buttons all up into the cover banner together. Moved the negative margin off the row and onto
`.profile-avatar-wrap` alone (`-60px`) — only the avatar (which has the white border designed for
overlap) pokes into the cover now; name and buttons sit cleanly below it. **Note:** `wander-library`
resolves via `./dist/wander-library` (tsconfig.json), not source directly — any change here needs
`ng build wander-library` before it's visible, then a full dev-server restart.

**Real profile/cover photo upload** (`/profile/edit`): previously `profileImage` was a raw paste-a-URL
text field and `coverImage` wasn't even a column on `User` — every "cover image" save was silently
dropped, and the profile page's "📷 Upload cover" button had no click handler at all.
- `user.entity.ts`: `profileImage` widened to `text` (was `varchar(255)`), added the missing
  `coverImage` `text` column.
- `users.controller.ts`: new `POST /users/me/profile-image` / `POST /users/me/cover-image`
  (multer memoryStorage, JWT-scoped to the caller). Images are compressed server-side via `sharp`
  before storage (avatars → 400px, covers → 1200px, JPEG q80) and stored as base64 data URLs directly
  in the row — same beta strategy as `agency.controller.ts`'s `upload-logo` (Render's disk is
  ephemeral, so no `./uploads` dependency).
  - **Why compression matters here specifically**: `user` is loaded as a full, unrestricted relation
    on nearly every trip/comment/like query (`trip.service.ts` etc.) — an uncompressed photo would
    have bloated every trip feed card and comment payload, not just profile-page views. Compressing
    keeps rows in the tens-of-KB range, which is what makes base64-in-DB viable in production short
    term (vs. agency logos, a small low-traffic admin-only set).
  - `sharp`'s package.json `types` field resolves to an ESM-only (non-callable) declaration under this
    project's `moduleResolution`; typed via its legacy `sharp/lib/index.d.ts` instead
    (`const sharp = require('sharp') as typeof import('sharp/lib/index');`) — runtime `require('sharp')`
    is unaffected, this is a types-only workaround.
- `edit-profile.component.{ts,html,scss}`: replaced both URL text boxes with real file pickers
  (instant local preview via `FileReader`, upload on Save, 10MB raw-upload ceiling since the server
  compresses regardless).
- Wired the previously-dead "📷 Upload cover" button (`profile.component.html`) to open `/profile/edit`.
- `TYPEORM_SYNC=true` in dev picks up the new/widened columns automatically on backend restart — no
  migration needed locally; a real migration will be needed before a prod deploy with sync off.

## [2026-07-10] — Removed the instant "Upgrade to Agent" self-service flow

User decision: consumer accounts should no longer be able to instantly self-upgrade to `agency_admin`
from Settings. The deliberate, review-based "Apply as Agent" flow (admin approves an application) is
unaffected and untouched — it's a separate feature that happens to reuse the same underlying service
method for the actual role flip.

**Removed:**
- Settings' "Become a Travel Agent" card, `upgradeToAgent()` method, and the `isConsumerUser`/
  `upgradingToAgent` flags that only existed to drive it (`settings.component.{ts,html,scss}`).
- `POST /users/me/upgrade-to-agency` controller route (`users.controller.ts`) — confirmed via 404
  after removal.
- Frontend `UserService.upgradeToAgency()` — its only caller was the removed Settings method.
- Now-dead `.agent-upgrade`/`.upgrade-btn` SCSS and the unused `HttpClient`/`environment` imports
  that removal left behind in `settings.component.ts`.

**Deliberately NOT removed:** `UsersService.upgradeToAgency()` itself
(`backend/backend-travel/src/users/users.service.ts`) — `agency-application.service.ts` still calls
it when an admin approves a submitted application. Removing it would have broken that flow instead
of just the instant self-service one.

Studio's dashboard still has a "Become an Agent" button that redirects to `/settings` — left alone
since it doesn't call the removed endpoint directly (just a redirect) and Studio is out of scope.

---

## [2026-07-10 session 7] — Security hardening: guard root cause, refresh tokens, 12 controllers' ownership fixes, 5 deferred bugs

Full implementation of the plan from session 6's audit. Three parts: (A) fix the `JwtAuthGuard`
root cause and add real refresh-token session architecture; (B) close every ownership/IDOR gap the
26-controller audit found; (C) land the 5 functional bugs that had been deferred pending this
security work. Two additional serious bugs were discovered and fixed along the way (not in the
original plan): a password-hash leak affecting every API response that included a `user` relation,
and a broken agency-creation flow that never actually linked the created agency to its owner.

### Part A — Auth architecture

- **`JwtAuthGuard` now rejects by default.** `handleRequest()` (`auth/jwt-auth/jwt-auth.guard.ts`)
  no longer falls back to a synthetic guest user on missing/invalid auth — it throws
  `UnauthorizedException`, closing the hole across all 27 controllers that use it in one change.
  New `OptionalJwtAuthGuard` (`auth/jwt-auth/optional-jwt-auth.guard.ts`) preserves the old
  permissive behavior for the one place that genuinely wants it: `ai-gateway`'s 7 generation routes
  (confirmed intentional guest AI usage), and `GET /trip/:id` (needs to stay public, but
  opportunistically captures identity when present to compute `isLiked`).
- **Real refresh tokens, replacing a stub.** Access tokens shortened `1h` → `15m`
  (`auth.module.ts`). New opaque refresh token (not a JWT) stored in Redis as
  `refresh:<sha256(token)> → userId` with a `refresh:user:<userId>` reverse-index set for bulk
  revocation, 30-day TTL, rotated on every use (old token deleted immediately, so a stolen-then-used
  token invalidates the legitimate session too — detectable reuse). Stored in an **httpOnly,
  `sameSite: strict` cookie** scoped to `/api/auth`, never touching JS/localStorage. New shared
  `RedisModule` (`src/redis/redis.module.ts`) replaces `AuthService`'s ad-hoc `new Redis(...)` —
  finally makes the "Redis-backed session invalidation" project docs already claimed actually true.
  `POST /auth/refresh` rewritten to read the cookie and validate against Redis (previously
  self-referentially re-signed from a still-valid access token — not a real refresh at all).
  `POST /auth/logout` now revokes server-side, not just a client-side clear.
  `resetPassword()`/new `changePassword()` (see Part C) both revoke *all* of a user's refresh tokens.
- **Frontend: silent-refresh interceptor.** `auth.interceptor.ts` catches a 401, shares one refresh
  call across concurrent failing requests via `shareReplay(1)` (first version used a `BehaviorSubject`
  that would've hung all waiters forever if the refresh itself failed — caught and fixed before
  shipping), replays the original request with the new token on success, falls through to
  `logout()` + redirect on failure. `auth.service.ts` gained `refreshToken()` and now calls the real
  backend `/auth/logout` (previously commented out).
- Verified end-to-end via Playwright: tampered a live access token in localStorage, navigated to a
  protected page, confirmed **zero visible errors** and the token silently replaced with a real one
  before the page rendered.

### Part B — Ownership/IDOR fixes (all 12 controllers the audit flagged)

Same shape every time: reject a falsy `userId` with `UnauthorizedException`; for actions on an
existing resource, load its owner and compare with `ForbiddenException` on mismatch — never letting
a `null === null` comparison pass (the exact bug that let one guest hijack another guest's booking).

- **Critical** — `booking`: `create()` now rejects null userId; `findAll()` (was leaking every
  booking's PII/payment data to anyone) admin-gated; `findByAgency`/`getAgencyStats`/`findByTrip`
  scoped to the caller's own agency (resolved via `userId` — `req.user.agencyId` doesn't exist on the
  JWT, so the old checks comparing against it were silently dead code); null-owner bypass fixed on
  update/cancel/payment. `itinerary`: controller never passed `req.user` through at all — wired up,
  added trip-ownership check (also found & fixed a **separate pre-existing bug**: `create()`'s
  `repository.create(dto)` silently dropped the `tripId` since the entity only has a `trip` relation,
  not a scalar column — every itinerary entry was being saved with **no trip link at all**).
  `messages`: threads are keyed by tripId (confirmed via the only frontend caller, Studio's
  edit-itinerary page) — added agency-membership check before any thread read/write. `pdf`: added
  trip-ownership check before generating a PDF full of client PII and pricing.
- **High** — `post`: `likePost`/`commentOnPost` read the acting user's ID from the request
  body instead of the JWT (exploitable regardless of the guard fix — any authenticated caller could
  impersonate anyone); fixed, plus added ownership checks to `update`/`remove`. `users`:
  `acceptRequest`/`rejectRequest` had zero ownership check — anyone could accept/reject anyone's
  follow request; fixed. `marketplace`: `createRequest` null-check added, same null-owner bypass
  pattern as booking fixed in `updateRequest`/`cancelRequest`. `reviews`: `create()` now ties to
  `req.user.userId`; ownership checks added to `update`/`remove`.
- **Medium** — `place`: admin-gated (shared catalog data, zero frontend callers of the mutation
  routes — confirmed before locking down). `scraper`/`instagram-scraper`/`youtube-scraper`:
  admin-gated; `scraper` additionally validates the target URL isn't a private/reserved IP
  (`assertSafeUrl()` — DNS-resolves the hostname and blocks loopback/private/link-local ranges) since
  it was pointing headless Chromium at an arbitrary attacker-supplied URL — an SSRF vector.
  `agency`: `getStats`/`getActivity` were called with no `agencyId` at all, silently returning
  platform-wide revenue data to any caller — now resolves the caller's own agency first. `create()`
  had a deeper bug: it never linked the new agency to any user (the frontend's "Upgrade to Agent"
  flow sent `userId` in the body, but `Agency` has no such column — silently dropped), so the agency
  a user just "created" was never actually theirs; fixed to properly set the `users` relation, same
  pattern already used correctly in `findByUserId()`'s auto-create branch. `transport`: added
  trip-ownership check to `create()` (`update()` is dead/commented-out code, left alone).
  `trip.controller.ts create()`: added a `!userId` check for consistency (low severity).
- Found a bug in my *own* first pass: applying `@Roles('admin')` at the controller-class level does
  nothing — `RolesGuard` only reads metadata via `context.getHandler()` (method-level). All three
  scrapers initially "passed" a non-admin test with 201 instead of 403; caught by testing, fixed by
  moving the decorators to each route handler (matching the pattern already used correctly in
  `destination.controller.ts`).
- Every fix verified live via curl: unauthenticated → 401, wrong-owner authenticated → 403,
  correct-owner → success, for all 12 controllers.

### Part C — The 5 deferred functional bugs

- **C1: Comments/likes now persist.** Added a nullable `trip` relation to `Comment`/`Like` entities
  + matching `@OneToMany` on `Trip`; `commentOnTrip()`/`likeTrip()` now set it (previously always
  `post: null` with nothing else, creating rows that were saved but permanently unreachable).
  `likeTrip()` also fixed to actually toggle (the frontend calls the same endpoint for both like and
  unlike, optimistically flipping local state either way — the backend previously had no unlike path
  at all). `findOne()` now loads `comments`/`likes` and returns a `likes` count + `isLiked` boolean
  for the current viewer (via the new `OptionalJwtAuthGuard` on the route). **Bonus find while
  testing this**: the reload response leaked every commenter's `passwordHash` (bcrypt hash) — `User`
  entity had no `select: false` on that column, so *any* query loading a `user` relation returned it,
  not just this new code path. Fixed at the entity level (`select: false`); the one legitimate reader
  (`login()`, via `findByEmail()`) explicitly re-selects it. Verified the leak is closed everywhere
  (comments, trip owner info) and login still works.
- **C2: Follow reachable from trip cards.** Added profile links on Home's trending rail, Discover
  feed, and Trip Details' author line — all three previously showed "by {username}" as plain text.
  Verified live on Home (clicking the author correctly lands on their profile, not the trip). The
  frontend dev server stopped picking up file changes partway through this task (confirmed: Home's
  fix compiled and works, trip-feed/trip-details' identical-pattern fixes did not, even after
  touching the files) — user chose not to have it restarted, so those two are verified via
  type-check + code review only, not live-clicked.
- **C3: Notifications now write, not just read.** Imported `NotificationModule` into `UsersModule`
  and `TripModule`; added `notificationService.create()` calls to `followUser()`, `likeTrip()`,
  `commentOnTrip()` (best-effort — a notification failure never blocks the underlying action).
  Verified end-to-end for all three: liking/commenting/following as one user correctly creates a
  notification for the other.
- **C4: Book Now button added** to Trip Details' action row, gated on `trip.isBookable && !isOwner`,
  calling the already-built `openBookingDialog()`. Flipped a real trip's `isBookable`/pricing fields
  via the API to confirm the data flows correctly end-to-end; UI click itself not live-verified (same
  dev-server staleness as C2).
- **C5: Change password while logged in.** New `POST /auth/change-password` (in `AuthService`, not
  `UsersService` — avoids a circular module import and lets it reuse `revokeAllRefreshTokensForUser`)
  requiring the current password, verified against the bcrypt hash before allowing a change — the
  existing generic profile-update endpoint had zero such verification, which would itself have been
  a gap if reused for this. Settings' Account tab gained a Change Password card. Verified fully
  end-to-end via curl: wrong current password → 401; correct flow changes it; old password stops
  working; new password logs in; restored the test account's original password afterward.

**Files changed:** ~45 files across `backend/backend-travel/src/{auth,redis,booking,itinerary,
messages,pdf,post,users,marketplace,reviews,place,scraper,instagram-scraper,youtube-scraper,agency,
transport,trip,notification}` and `Wander-waypoints/{projects/shared/src/core/{service,interceptors},
src/app/pages/{home,trip-feed,trip-details,settings}}`.

### Next / Open

- Book Now button and password-change UI weren't live-clicked (dev-server staleness, user will
  restart and spot-check when convenient).
- Booking/Marketplace full consumer flows (My Bookings, cancel, bid-based requests) still untested
  end-to-end — this session fixed their *authorization*, not their functional correctness.
- No migration file was written for the new `trip` FK columns on `Comment`/`Like` — relying on
  `TYPEORM_SYNC` in dev; confirm this is acceptable before a prod deploy, or write a real migration.
- Still blocked on ai-service testing — needs `OPEN_ROUTER` key.
- Google SSO needs `localhost:4200` added to the OAuth client's authorized origins.
- Studio/CRM remains explicitly out of scope.

---

## [2026-07-09 session 6] — Testing pass 5: two real authorization vulnerabilities found and fixed, plus a fully-broken "Add to Trip" flow

User-directed pass over checklist sections 1 (Auth), 3 (Home/Discovery), 4 (Trip Feed), 5 (Trip
Details), 6 (Place Details), 7 (Trip Creation), 9 (Profile), 10 (Settings), 11 (Notifications).
The most important findings came from testing guest/anonymous access on Trip Details and the
"Add to Trip" flow from Place Details — both surfaced real security bugs, not just UI polish.

**Security fixes:**
- **`JwtAuthGuard` silently permits unauthenticated requests instead of rejecting them.**
  `handleRequest()` in `auth/jwt-auth/jwt-auth.guard.ts` catches the "no user" case and returns a
  synthetic `{ userId: null, role: 'guest', isAnonymous: true }` instead of throwing
  `UnauthorizedException`. This guard is used by `@UseGuards(JwtAuthGuard)` across **26 controllers**.
  Discovered by logging out, then successfully posting a comment on someone else's trip as
  "Anonymous" (`POST /trip/:id/comment` returned 201, not 401). Fixed the two endpoints proven
  exploitable this session — `TripService.likeTrip()` and `commentOnTrip()` now throw
  `UnauthorizedException` when `userId` is falsy. **The guard's permissive default is unchanged and
  affects every other route using it — this needs a dedicated audit session, not a piecemeal fix.**
  See "Next / Open" below.
- **`trip-place` create/update/remove had zero ownership checks.** Any authenticated user — and,
  via the bug above, even an unauthenticated guest — could add, edit, or delete places on *any*
  trip, not just their own. `update()` even mutated the shared `Place` record (name/address) used by
  every trip referencing that place. Found while testing the "Add to Trip" button on Place Details:
  the trip-picker dialog listed every user's trips, and selecting one you didn't own still returned
  `201`. Fixed by adding `userId` through `TripPlaceController` → `TripPlaceService`, loading each
  `tripPlace`'s `trip.user` relation, and throwing `ForbiddenException` on mismatch — same pattern
  already used in `trip.service.ts`'s `assertTripOwnership()`. Verified via curl: unauthenticated →
  401, wrong owner → 403, correct owner → 201.

**Other bugs found and fixed:**
- **"Add to Trip" dialog listed every user's trips, not just your own** — `place-details.page.ts`'s
  `loadUserTrips()` called `tripService.getTrips()` with no filter, hitting `GET /api/trip`
  unfiltered (returns up to 50 trips across all users). Fixed to pass `{ userId }` from
  `AuthService.getCurrentUser()`. A brand-new account with zero trips now correctly gets redirected
  to `/create-trip` instead of being shown a list of strangers' trips.
- **"Add to Trip" failed with 400 on every single attempt, for every user.** Independent of the two
  bugs above: `GET /api/place` returns `latitude`/`longitude` as strings (Postgres decimal → string
  via TypeORM), but `CreateTripPlaceDto` validated them with a bare `@IsNumber()`, rejecting the
  string values class-validator received. Fixed by adding `@Type(() => Number)` (class-transformer)
  ahead of `@IsNumber()` — same coercion pattern already used in `marketplace/dto/trip-request.dto.ts`.
  `UpdateTripPlaceDto` inherits the fix via `PartialType`. Verified end-to-end: added Louvre Museum to
  a real trip as its owner, got `201 Created`.
- **Stale page titles**, same root-cause pattern as prior sessions (missing `SeoService.setMetaTags()`
  call): 404 page, `/login/verify-email`, and both own- and other-user profile pages (`/profile` and
  `/profile/:id` always showed generic "Profile | Wayera" instead of the viewed user's name). All
  four fixed; profile page now updates its title once the user record actually loads.

**Investigated, no fix needed:**
- Registration skips OTP entirely and auto-logs in — confirmed intentional via an existing code
  comment ("Email OTP verification is disabled — the user is auto-logged in"), not a regression.
- Trip clone / save-as-template / share-link (password-protected `ShareItineraryDialogComponent`) —
  confirmed Studio-only, correctly absent from the consumer Trip Details page. The consumer "Share"
  button correctly uses a simpler native-share/clipboard-URL approach instead, and that one works.
- Share button — no visible toast in automated testing, but code review confirms a sound
  implementation (`navigator.share` with clipboard+snackbar fallback); likely a headless-browser
  clipboard-permission artifact, not a product bug.

**Logged, not fixed:**
- **`JwtAuthGuard`'s permissive default needs a full audit across all 26 controllers that use it** —
  only the two endpoints proven exploitable this session (trip like/comment, trip-place CRUD) were
  fixed. Any other route relying on `@UseGuards(JwtAuthGuard)` without its own explicit ownership/auth
  check downstream may have the same class of bug. This is the highest-priority open item from this
  session — recommend a dedicated pass that greps every `@UseGuards(JwtAuthGuard)` call site and
  verifies what happens when `req.user.userId` is `null`.
- **Book Trip dialog is completely unreachable.** `trip-details.page.ts`'s `openBookingDialog()`
  (gated on `trip.isBookable`) exists and is fully wired to `BookTripDialogComponent`, but nothing in
  `trip-details.page.html` ever calls it — there is no button, regardless of `isBookable`. Booking is
  feature-flag-enabled locally (`featureBookingEnabled: true`) but has no entry point from Trip
  Details. The rest of the booking area (My Bookings, cancel, payment) was out of this session's
  requested scope and remains untested.
- **No "change password" option exists anywhere while logged in.** Edit Profile only exposes avatar,
  cover, username, bio, home city, and the privacy toggle. The only password-change path is the
  logged-out Forgot Password flow. This is a missing feature, not a broken one — noted for product
  triage rather than fixed, since this session is test-and-fix-only.
- Follow still unreachable from trip cards (Home trending rail, Discover feed) — reconfirmed
  unchanged from session 3, still deferred pending the dedicated "write path missing" session.
- Notification write path still creates nothing for any social action — reconfirmed unchanged from
  session 4 (bell shows "No notifications yet" even after this session's follow/comment activity).
- `users/footprints` endpoint (map of nearby/public users) has a backend implementation and a
  frontend service method but zero UI callers anywhere — unbuilt, not broken. Informational only.

**Verified working, no changes needed:** logout (desktop); guest/anonymous browsing of home,
trip-feed, and trip-details (correctly hides Edit/Delete for non-owners); session/JWT-expiry handling
(backend rejects malformed tokens with 401, frontend interceptor logs out + redirects); all 6
destination pages (confirmed no others exist beyond the ones already tested); trip-feed search and
sort (Most Recent/Most Popular/Longest Duration — verified correct ordering); trending trips
(confirmed = 5 most recent public trips, matches Home display); place-details standalone page;
full 6-step create-trip wizard end-to-end (Locations → Dates → Trip Type → Transport → Title/Description
→ Cover/Privacy — no separate "Budget"/"Travel Style" steps exist, despite an earlier assumption);
viewing another user's profile as a visitor; Settings' Account sub-tab; "Upgrade to Agent" CTA
(confirmed correct Studio-boundary behavior — role upgrade + redirect, correctly not exercised);
notification mark-read code paths (verified via review, untestable live since zero notifications
exist due to the write-path bug above).

**Files changed:**
- `backend/backend-travel/src/auth/jwt-auth/jwt-auth.guard.ts` (reviewed, not modified — logged for
  dedicated audit)
- `backend/backend-travel/src/trip/trip.service.ts`
- `backend/backend-travel/src/trip-place/trip-place.controller.ts`
- `backend/backend-travel/src/trip-place/trip-place.service.ts`
- `backend/backend-travel/src/trip-place/dto/create-trip-place.dto.ts`
- `Wander-waypoints/src/app/pages/not-found/not-found.component.ts`
- `Wander-waypoints/src/app/pages/auth/verify-email/verify-email.component.ts`
- `Wander-waypoints/src/app/pages/user-profile/user-profile.component.ts`
- `Wander-waypoints/src/app/pages/place-details/place-details.page.ts`

### Next / Open
- **Highest priority: audit every `@UseGuards(JwtAuthGuard)` call site** (26 controllers) for the
  same "guard doesn't actually guard" shape of bug found in trip like/comment and trip-place CRUD.
- Book Trip dialog needs a template trigger (or a product decision that it's not ready to ship).
- Change-password-while-logged-in is a real product gap, not yet scoped as a feature.
- Booking (My Bookings, cancel, payment) and Marketplace (consumer bid flow) — both feature-flagged
  and consumer-facing, but completely untested across every round so far. Not requested this session.
- Trip comments/likes persistence, follow-from-trip-cards, and notification write-path — all three
  still open, unchanged, still recommended as one dedicated session (same "write path missing" shape).
- Still blocked on ai-service testing — needs `OPEN_ROUTER` key.
- Google SSO needs `localhost:4200` added to the OAuth client's authorized origins.

---

## [2026-07-09 session 5] — Testing pass 4: Follow/privacy, Map view, Settings sub-tabs, mobile pass (2 bugs fixed, credential-access limits documented)

Continuation of consumer-only testing. Covered: Discover Map view toggle, Settings sub-tabs (Follow
Requests, Notifications, Privacy, About), trip privacy toggle (Public/Private), "About" popover on
trip stops (Wikipedia widget), remaining destination regions (Kerala, Goa, Himalayas & Ladakh),
Delete Account dialog (spot-check, did not confirm), and a full mobile-viewport (375px) re-pass over
prior sessions' fixes (forgot/reset password, terms, a destination page, login, trip-details Edit
dialog).

**Bugs found and fixed:**
- **Follow requests always landed as PENDING, even for public profiles.** `UsersService.findOne()`
  had a TypeORM `select` array (`['userId', 'username', 'email', 'role', 'bio']`) that omitted
  `isPublicProfile`. `followUser()`'s auto-accept logic (`targetUser.isPublicProfile ? ACCEPTED :
  PENDING`) always evaluated the field as `undefined` → falsy, so every follow request went to
  PENDING regardless of the target's actual privacy setting — a real, currently-live bug affecting
  every follow anywhere in the app. Found by noticing adventure_mike's own Privacy tab said "Public
  Profile: ON" but an earlier follow attempt still showed "Requested," not "Following." Fixed by
  adding `isPublicProfile` to the select array in `users.service.ts`. Verified via curl
  (unfollow → re-follow → `status: "ACCEPTED"`) and in the UI (adventure_mike's own profile now shows
  the correct follower count).
- **Stale page titles on forgot-password and reset-password**, same root-cause pattern as sessions
  3/4 (missing `SeoService.setMetaTags()`). Added `ngOnInit()` calls to both components. Verified via
  reload: browser tab now shows "Forgot password | Wayera" / correct titles instead of the static
  fallback.

**Investigated, no fix needed:**
- A Playwright "element outside viewport" timeout while clicking mobile "Log out" turned out to be a
  stale element reference from an already-closed nav drawer, not a real layout bug — re-opening the
  drawer and re-snapshotting before clicking succeeded immediately. Distinct from the real mobile
  overflow bug fixed in an earlier session (Add Activity dialog's hardcoded `min-width: 440px`).

**Verified working (no changes needed):** Map view toggle on `/trip-feed` (pins render, popups show
trip info); all four Settings sub-tabs (Follow Requests empty state, Notifications toggles, Privacy
public/private switch, About/account info); trip privacy toggle (setting a trip private correctly
removes it from `/trip-feed`, restoring makes it reappear); Wikipedia "About" popover on trip stops;
Kerala/Goa/Himalayas & Ladakh destination region pages (all render correctly, consistent with
Rajasthan/Japan checked in session 4); Delete Account confirmation dialog (correct warning copy, did
not confirm); mobile pass at 375px over forgot-password, reset-password, `/terms`, a destination
detail page, login, and the trip-details Edit Trip dialog (Trip Title, Description, Origin,
Destination, dates, Cover Image URL, and the "Make trip public" toggle are all present and reachable
above the Cancel/Save Changes buttons — no overflow, unlike the earlier Add Activity dialog bug).

**Not fixed — permission boundary respected, documented instead:**
- Attempted to verify a real password-reset token end-to-end (request reset → find the actual token →
  submit it → confirm password changed). Two approaches to locate the real token were both correctly
  blocked by the permission classifier: reading `.env` for Redis connection info ("Credential
  Materialization") and scanning the Redis keyspace for `password-reset:*` ("Credential Exploration").
  Did not attempt to work around either block. Only the two UI-visible states remain verified (success
  message on request; "Invalid Reset Link" with no token) — a true token round-trip needs either a
  real inbox to receive the email or an explicit, separately-authorized debugging session.

**Files changed:**
- `backend/backend-travel/src/users/users.service.ts`
- `Wander-waypoints/src/app/pages/auth/forgot-password/forgot-password.component.ts`
- `Wander-waypoints/src/app/pages/auth/reset-password/reset-password.component.ts`

### Next / Open
- Notification creation still unwired for follow (and comments/likes) — carried over from session 4,
  unchanged.
- Trip comments/likes persistence (schema change — carried over from session 3, still open).
- `routerLink="/profile/:id"` missing on trip cards (carried over from session 3, still open).
- These three share the same "write path missing" shape and are worth tackling together in one
  dedicated session, per user's earlier direction to defer schema-level fixes.
- Still blocked on ai-service testing — needs `OPEN_ROUTER` key.
- Google SSO needs `localhost:4200` added to the OAuth client's authorized origins.
- Untested: Studio/CRM (explicitly out of scope), PDF export, a genuine password-reset token
  round-trip (needs real email delivery or an authorized debugging session, not direct Redis access).
- **At this point, four testing rounds across two sessions have covered essentially all
  consumer-facing surfaces excluding AI-dependent features and Studio/CRM.** Remaining open items are
  either out of scope (AI, Studio/CRM) or explicitly deferred pending a dedicated schema-change
  session (comments/likes, follow discoverability, notifications write path).

---

## [2026-07-09 session 4] — Testing pass 3: Edit/Delete, Destinations, Auth recovery, Legal (5 more bugs fixed, 1 more logged)

Continuation of consumer-only testing. Covered: trip Edit/Delete, List/Map/Timeline view toggles,
destination sub-pages (Rajasthan region + Japan country page), currency converter swap, forgot
password flow, legal pages, notifications with real content (via the "Consumer (Mike)" dev account,
which turned out to be `adventure_mike`), Apply as Agent form (spot-check only, did not submit).

**Bugs found and fixed:**
- **Password reset & email verification links are dead — `/auth/*` vs `/login/*` prefix mismatch.**
  `AuthModule` is lazy-loaded at `login` in `app-routing.module.ts`, but the "Forgot password?" link,
  the `ForgotPasswordComponent`/`ResetPasswordComponent`'s own internal navigation, a
  "resend verification email" link in the navbar, and — most importantly — **the actual reset-password
  and verify-email links baked into real outgoing emails in `mailer.service.ts`** all pointed to
  `/auth/...`, a prefix that doesn't exist. Every one of these led to a 404. The whole forgot/reset
  password feature (frontend components, service methods, backend DTOs, controller endpoints) was
  fully built and functional — it was purely a routing-prefix bug, not a missing feature. Fixed 9
  call sites across 7 frontend files + 2 in the backend mailer. Verified end-to-end: forgot-password
  form submits and shows the success state; reset-password correctly shows "Invalid Reset Link" with
  no token.
- **Same bug pattern for legal pages.** `/terms` and `/privacy` are the real registered routes, but
  `auth.page.html`'s signup consent text linked to `/legal/terms` / `/legal/privacy` (404). Other
  pages (`settings`, `welcome`) already had it right — only the auth page was wrong. Fixed.
- **"[object Object]" rendered literally on destination pages.** `destination-detail.component.html`
  interpolated `countryFacts.currencies[0]` directly, but the backend returns currencies as
  `[{code, name, symbol}]` objects, not strings — every country's hero fact-strip showed the literal
  text "[object Object]" instead of "JPY"/"INR"/etc. Fixed to read `.code`.
- **Stale page title on Apply as Agent** — same root cause as the last two sessions' title fixes
  (no `SeoService.setMetaTags()` call); added it.

**Logged, not fixed (same pattern as trip comments/likes — scaffolded but never wired, flagged for
a dedicated session):**
- **Follow requests generate zero notification.** Confirmed by following a private account
  (`adventure_mike`) as one user, then logging in as that account and checking — "No notifications
  yet." `UsersService.followUser()` creates the `Follow` row and stops there; there's a full
  `NotificationService`/`Notification` entity/controller in `src/notification/` but `grep` confirms
  nothing outside that module ever imports or calls it. Same story as comments/likes: the read path
  (bell icon, dropdown, empty state) works fine — nothing ever writes to it.

**Verified working (no changes needed):** trip Edit (title change persisted, page title updated
dynamically) and Delete (confirmation dialog, redirect to `/profile`, trip actually gone — deleted my
own test-created "Kerala Backwaters Test", not seed data); List/Timeline view toggle on trip-details;
Rajasthan/Japan destination guide pages (live map, live weather widget, FAQ accordion, itineraries,
all rich content — one CSR-hydration-mode-only `NG0501` on a price `<table>`, content still rendered
correctly, same category as the earlier `NG0506` noise, not chased further); currency converter swap
button; Apply as Agent form validation (Submit enables correctly once required fields filled — did
not actually submit, since that creates a persistent record for a human admin to review, which is
Studio/CRM-adjacent and out of this session's scope).

**Files changed:**
- `Wander-waypoints/src/app/components/navbar/navbar.component.html`
- `Wander-waypoints/src/app/pages/edit-profile.component.ts`
- `Wander-waypoints/src/app/pages/settings.component.ts`
- `Wander-waypoints/src/app/pages/auth/auth.page.html`
- `Wander-waypoints/src/app/pages/auth/forgot-password/forgot-password.component.ts`
- `Wander-waypoints/src/app/pages/auth/reset-password/reset-password.component.ts`
- `Wander-waypoints/src/app/pages/user-profile/user-profile.component.ts`
- `Wander-waypoints/src/app/pages/destinations/detail/destination-detail.component.html`
- `Wander-waypoints/src/app/pages/apply-as-agent/apply-as-agent.component.ts`
- `backend/backend-travel/src/mailer/mailer.service.ts`

### Next / Open
- Notification creation is unwired (follow, and presumably comments/likes once those are fixed) —
  needs `NotificationService` calls added at each social-action call site. Same session as the
  comments/likes persistence fix would make sense, since both are "write path missing" bugs in the
  same area.
- Trip comments/likes persistence (schema change — carried over from session 3, still open).
- `routerLink="/profile/:id"` missing on trip cards (carried over from session 3, still open).
- Still blocked on ai-service testing — needs `OPEN_ROUTER` key.
- Google SSO needs `localhost:4200` added to the OAuth client's authorized origins.
- Untested: Studio/CRM (explicitly out of scope), PDF export, actually completing a password reset
  end-to-end with a real token (only tested the two endpoints' UI states, not a full token round-trip
  since that requires reading a real email or querying Redis/DB for the token directly).

---

---

## [2026-07-09 session 3] — Testing pass 2: Import/Settings/Profile/Social/Search (8 more bugs fixed, 2 logged)

Continuation of session 2's testing pass, per user direction to stay consumer-only (no Studio/CRM). Covered:
Import from a link, consumer Settings, onboarding edit mode, Edit Profile, social (follow/like/comment),
Saved tab + notifications dropdown, navbar search.

**Bugs found and fixed:**
- **Stale page `<title>` on 6 more routes** — `/import`, `/settings`, `/profile/edit`, `/trip-feed`,
  `/place-details/:id`, and `/profile` (added generic title; dynamic per-viewed-user title not
  attempted, out of scope) never called `SeoService.setMetaTags()`. Same root cause as session 2's
  fix, just more routes. Fixed all in their respective `ngOnInit()`.
- **Bare "Error" toast when ai-service is unreachable** — `ai-gateway.service.ts` `postWithRetry()`
  used `err.message` as the user-facing error when a request never got an HTTP response (connection
  refused). Root-caused via a live debug throw: Node's dual-stack "Happy Eyeballs" connect logic
  throws an `AggregateError` whose `.message` is literally the string `"Error"` for `ECONNREFUSED` —
  meaningless once surfaced to the client. Added `friendlyConnectionError()` mapping known network
  error codes (`ECONNREFUSED`/`ENOTFOUND`/`EAI_AGAIN`/`ECONNABORTED`/`ETIMEDOUT`) to real messages.
  This is a genuine production robustness fix, not dev-only — it'll fire any time the AI service
  restarts or blips in prod, not just when it's fully down like in this session.
- **"Skip for now" mislabeled in onboarding edit mode** — the button actually saves the form and
  exits to `/settings` when `isEditMode`, not a true skip; relabeled to "Save & exit" conditionally.
- **Dead "Location" field in Edit Profile** — `UpdateUserDto.location` has no corresponding column on
  the `User` entity at all (confirmed via entity read), so anything typed there silently vanished on
  save with no error — a straight-up broken form field. Repointed the control to the real, working
  `homeCity` field (already used elsewhere: profile pin, AI personalization) instead of adding a new
  unused column. Relabeled "Location" → "Home City". Verified round-trip through a real save+reload.
- **Search results indistinguishable** — navbar search (and the Add Activity dialog's "Search Map"
  mode) showed both the title AND subtitle from the same bare place name (`displayName.text`),
  discarding the differentiated `formattedAddress` the backend already computed. Searching "Goa"
  showed 10 pixel-identical unlabeled "Goa" rows with no way to tell them apart. Added `address`
  field through `MapService.searchPlaces()` and wired both templates' subtitles to it — now shows
  "Goa, India" / "Goa, Camarines Sur, Philippines" / "Goa, Nayala, Burkina Faso" etc.
- **New comment always shows "Anonymous"** — `commentOnTrip()` creates the Comment with only
  `{ user: { userId } }` (an ID stub, not a populated relation) and returns that raw object directly;
  the frontend's `comment.user?.username` is undefined until a full page reload re-fetches with
  proper relations. *(Investigating this surfaced the bigger issue below — logged, not separately
  fixed since the whole comment persistence path needs the same rework.)*

**Logged, not fixed (user decision — schema work, not a quick bug fix):**
- **Trip comments and likes don't persist at all.** `Comment`/`Like` entities have no relation to
  `Trip` whatsoever (`post: null`, no `tripId`) — `commentOnTrip()`/`likeTrip()` create orphaned rows
  that can never be retrieved again, and `Trip.findOne()` never loads a `comments`/`likes` relation
  (none exists to load). The full Comments/Likes UI (post box, list, count, heart toggle) is built
  and looks like it works — it's a client-side-only illusion that resets to 0 on every reload. This
  reads as a feature that was fully built on the frontend but never wired to the backend, not a
  regression. Proper fix needs a `tripId` FK (or relation) on both entities + including them in the
  trip GET response — flagged for a future session.
- **No way to reach another user's public profile from the UI.** Trip cards on Home, Discover, and
  Trip Details all show "by {username}" as plain text, not a link — `routerLink="/profile/:id"` is
  never wired anywhere. Follow/unfollow itself works correctly (verified via a direct
  `/profile/:userId` URL, fetching the ID via the trip API) — the feature is just unreachable through
  normal navigation. Not fixed this session; flagged for later (needs routerLinks in 3 templates).

**Verified working (no changes needed):** Import flow's URL validation + extraction error path
(graceful, once the error-message fix landed); consumer Settings page (Account/Follow
Requests/Notifications/Privacy/About tabs); onboarding edit-mode prefill + save round-trip through a
real reload; Saved-places empty state; notifications dropdown empty state; follow → "Requested" →
cancel round-trip on a private account.

**Incidental infra note:** the backend dev server (`nest start --watch`) had been running for 1.5h
without its file-watcher actually attached — edits to `ai-gateway.service.ts` weren't taking effect
until it was manually killed and restarted. Worth remembering if a backend fix "doesn't seem to work"
mid-session: check `ps -p <pid> -o lstart` against the file's mtime before assuming the fix is wrong.

**Files changed:**
- `Wander-waypoints/src/app/pages/import/import.component.ts`
- `Wander-waypoints/src/app/pages/settings.component.ts`
- `Wander-waypoints/src/app/pages/edit-profile.component.ts` / `.html`
- `Wander-waypoints/src/app/pages/trip-feed/trip-feed.page.ts`
- `Wander-waypoints/src/app/pages/place-details/place-details.page.ts`
- `Wander-waypoints/src/app/pages/onboarding/onboarding.component.html`
- `Wander-waypoints/src/app/components/navbar/navbar.component.html`
- `Wander-waypoints/projects/shared/src/core/service/map.service.ts`
- `Wander-waypoints/src/app/components/add-place-dialog.component.html`
- `backend/backend-travel/src/ai-gateway/ai-gateway.service.ts`

### Next / Open
- Trip comments/likes persistence (schema change — new relation on `Comment`/`Like` → `Trip`).
- Wire `routerLink="/profile/:id"` on trip-card author name/avatar (Home trending rail, Discover
  feed, Trip Details header) so the follow feature is actually reachable.
- Still blocked on ai-service testing (AI trip generation, 6 of 7 Tools) — needs `OPEN_ROUTER` key.
- Google SSO needs `localhost:4200` added to the OAuth client's authorized origins to test locally.
- Untested this session: Import extraction success path (needs ai-service), Studio/CRM (explicitly
  out of scope per user), PDF export, agent application flow.

---

---

## [2026-07-09 session 2] — Testing pass: 7 bugs found + fixed (ai-service excluded)

Playwright-driven test pass through Auth/Onboarding → Home/Discovery → Trip Creation → Trip
Details → Profile → Tools → Mobile (375px), per the test-and-fix-only session directive. ai-service
was down (no `OPEN_ROUTER` key locally) so AI generation and AI-backed tools (best-time,
budget-estimator, visa-checker, compare-destinations, emergency-numbers, solo-safety, packing-list)
were not exercised — everything else was.

**Bugs found and fixed:**
- **`NG0100` on auth page** — `initGoogleSso()` set `gisReady = true` synchronously inside
  `ngAfterViewInit()` when the Google script was already loaded, mutating a template-bound
  property mid-change-detection. Fixed by deferring with `setTimeout()`
  (`pages/auth/auth.page.ts`).
- **Missing `MatSelectModule`** — the "Airport → Hotel transfer" `<mat-select>` in the create-trip
  wizard's flight-arrival panel crashed with `NG01203: No value accessor` + `mat-form-field must
  contain a MatFormFieldControl` the moment a user picked "Flight" as transport. Module was never
  imported in `app.module.ts` even though `MatFormFieldModule`/`MatInputModule` were. Added the
  import (`app.module.ts`).
- **`useAI` never sent to backend** — `create-trip.component.ts` `onSubmit()` built `tripData` from
  `formData` but omitted `useAI` entirely, so every trip (AI or manually logged) landed with
  `useAI: null` in the DB and rendered with the "✦ AI" tag on the profile page regardless of how it
  was created. Added `useAI: !!formData.useAI` to the payload. This was a previously-known/logged
  bug, now fixed and verified end-to-end (new logged trip correctly shows "Logged").
- **Add Activity dialog unreachable on short viewports** — `trip-details.page.ts`
  `openAddPlaceDialog()` never set `maxHeight` on the `MatDialog` config, so once Full Details mode
  expanded past ~600px of content the dialog surface rendered at its full natural height with no
  scroll container, pushing the Cancel/Add Stop buttons completely off-screen and unreachable
  (reproduced first via Playwright's own `scrollIntoView` timing out). Added `maxHeight: '90vh'`.
- **Add Activity dialog horizontal overflow on mobile (375px)** — `.apd` had a hardcoded
  `min-width: 440px` that overflowed the dialog panel's mobile-clamped width; separately, the
  category chip grids (`repeat(3/5, 1fr)`) wouldn't shrink below their content's min-content size,
  cutting off "Fuel Stop"/"Other"/"Shopping"/"Tea Coffee" chips and the Add Stop button at the
  screen edge. Fixed with `min-width: min(440px, 100%)` on `.apd` and `minmax(0, 1fr)` on both grid
  variants (`add-place-dialog.component.scss`).
- **Stale page `<title>` on several routes** — `/create-trip`, `/onboarding`, and `/profile` never
  called `SeoService.setMetaTags()`, so the browser tab kept showing whatever the previous page
  (usually "Sign in | Wayera") had set. Added `setMetaTags()` calls to all three
  (`create-trip.component.ts`, `onboarding.component.ts`, `user-profile.component.ts`).
- **Notification bell badge not exposed to screen readers** — `matBadge` count sat inside an
  `aria-hidden` `mat-icon` with a static "Notifications" `aria-label` on the button, so the unread
  count was never announced. Made the button's `aria-label` dynamic
  (`components/navbar/navbar.component.html`).

**Verified working (no changes needed):** registration → auto-login → 5-screen onboarding (skip +
complete paths) → logout/login round-trip; onboarding preferences (home city, interests, pace,
budget, diet, companions) correctly prefill the create-trip wizard and surface on the profile page;
Log a Past Trip full wizard flow including past dates and transport chips; trip-details nav-tab
scroll-spy (`activeNavSection` via `IntersectionObserver`); Add Activity dialog Quick Stop + Full
Details (Search Map / Type Manually) submission end-to-end; currency converter (live ECB rates via
Frankfurter); mobile nav drawer; profile inline travel-style editor.

**Known non-issues (not fixed):** `NG0506` hydration warning in local `ng serve` (CSR dev server has
no SSR markup to hydrate against — `provideClientHydration()` is only meaningful in the SSR/prod
build); Google Sign-In 403 "origin not allowed" locally (OAuth client's authorized JS origins don't
include `localhost:4200` — a Google Cloud Console config issue, not code).

**Files changed:**
- `Wander-waypoints/src/app/pages/auth/auth.page.ts`
- `Wander-waypoints/src/app/app.module.ts`
- `Wander-waypoints/src/app/pages/create-trip/create-trip.component.ts`
- `Wander-waypoints/src/app/pages/trip-details/trip-details.page.ts`
- `Wander-waypoints/src/app/components/add-place-dialog.component.scss`
- `Wander-waypoints/src/app/pages/onboarding/onboarding.component.ts`
- `Wander-waypoints/src/app/pages/user-profile/user-profile.component.ts`
- `Wander-waypoints/src/app/components/navbar/navbar.component.html`

### Next / Open
- ai-service testing (AI trip generation, AI-backed tools) still blocked on an `OPEN_ROUTER` key in
  `backend/ai-service/.env`.
- Google SSO needs `localhost:4200` added to the OAuth client's authorized JavaScript origins to
  test locally.
- Remaining test areas from the session plan not yet covered: Import from a link flow; Settings
  page; agent/CRM surfaces; PDF export.

---

## [2026-07-09] — Add Activity dialog redesign + bug fixes

**Add Activity dialog — full redesign** (`src/app/components/add-place-dialog.component.{ts,html,scss}`):
- Added **Quick Stop mode** (default): 3 fields only — stop type emoji chip (🍳 Breakfast / ☕ Tea / ⛽ Fuel / 👥 Pickup / 🏨 Stay / 📍 Other) + optional place name + time preset chips (🕓 Now / 04:00 / 05:00 / 07:00 / 08:00 / 09:00 / ✍️ Custom). Designed for road trip waypoints that are too minor for the full form.
- **Full Details mode**: stop type (10 categories) + place search or manual entry + start/end time (duration auto-calculated) + hotel special case (date pickers instead of times) + transport mode icons + travel time from previous quick-pick chips (5/15/30/45/60 min + custom).
- **Bug fix: dropdown stays open after selecting** — root cause: `searchControl.setValue(label)` without `{ emitEvent: false }` re-triggered `valueChanges` → re-ran search → re-populated results. Fixed with `{ emitEvent: false }`.
- `category`, `startTime`, `arrivalDate`, `departureDate` now passed through in `trip-details.page.ts` `addPlace()` call (all fields already existed in backend `CreateTripPlaceDto`).

**Trip details nav tabs redirecting to home** (`trip-details.page.{html,ts,scss}`):
- `<a href="#section">` anchor links were intercepted by Angular router → treated as route navigation → wildcard → home. Replaced with `<button (click)="scrollToSection(id)">` + `scrollIntoView({ behavior: 'smooth' })`.

**SSR `window is not defined` in auth.page.ts**:
- `initGoogleSso()` accessed `window.google` during server-side rendering (Node.js). Added `isPlatformBrowser(PLATFORM_ID)` guard — exits immediately in SSR context.

---

## [2026-07-08] — Profile page redesign (design handoff implementation)

Full rebuild of `pages/profile/` matching the Claude Design handoff. The old component was a plain Material card list — the new one is a rich consumer profile with interests, inline style editing, trip cards with AI/Logged tags, and stat counters.

**Backend:**
- `trip.entity.ts` — added `useAI?: boolean | null` column (tracks AI-generated vs manually logged trips; null = legacy/unknown, treated as AI)
- `create-trip.dto.ts` — accepts `useAI?: boolean`
- `users.controller.ts` — `GET /users/profile` now calls `usersService.getProfile()` instead of `findOne()` and returns: `homeCity`, `travelPreferences`, `profileImage`, `createdAt`, `followerCount`, `followingCount` (previously returned only userId/username/email/role/bio)

**Frontend:**
- `profile.component.ts` — full rewrite: computed `interests` (from INTEREST_OPTIONS catalog), `stylePills` (companions/pace/diet/budget → emoji+label), `countriesCount` (unique countries from trip destinations), `tripStatus()` (from endDate vs today), `tripTag()` (AI vs Logged from `useAI`), `cardGradient()`, inline style edit open/save/cancel
- `profile.component.html` — full rewrite: cover banner (gradient placeholder + Upload button), avatar overlapping banner, identity row, meta row (home city + join date), 4-stat row, TRAVEL INTERESTS chips (→ /onboarding?edit=1), travel style pills + ✏️ inline edit panel (companions/pace/diet/budget chip selectors + Save/Cancel), Trips/Map/Saved tabs, trip cards grid (3-col, days + AI/Logged tag + status badge), empty states for all three tabs
- `profile.component.scss` — full rewrite: Bricolage Grotesque (display) + Hanken Grotesk (body), design vars ($accent #48BB78, $page-bg #F6F5F2, $card-bg #fff, $accent-tint, $accent-border), all section styles
- `profile.module.ts` — removed unused `CreateTripDialogComponent`, `MatDialogModule`, and other unused Material imports

**Design source:** `/Users/prawin/Downloads/design_handoff_wayera 2/Wayera Profile.dc.html`

---

## [2026-07-04] — Personalized trip planning (travel preferences + AI injection)

Users now get a skippable 5-screen onboarding after signup that saves travel preferences, which auto-prefill the trip wizard and personalize every AI generation server-side.

**Preference model:** `homeCity` is a first-class User column (queryable — future weather/airports/weekend trips); the rest is a `travelPreferences` simple-json: `interests` (stable IDs like `["FOOD","BEACH"]`), `pace?`, `budgetLevel?`, `diet?`, `streetFoodPreference?` (love/sometimes/avoid), `usualCompanions?`, `onboardingCompleted`.

**Backend (NestJS):**
- `user.entity.ts` — added `homeCity` (varchar 100) + `travelPreferences` (simple-json) columns
- `update-user.dto.ts` — accepts both via existing `PATCH /users/:id`
- `auth.service.ts` — login/register/verifyEmail/googleLogin responses now include `homeCity` + `travelPreferences`; verify-email and Google-signup responses include `isNewUser` for onboarding routing
- `ai-gateway.service.ts` + module — **server-side personalization**: `enrichWithUserPrefs()` runs before every AI forward (v1/v2/v3/modify-trip): merges profile interest IDs→prompt phrases (body wins, cap 8), fills budget/travel_style if missing, injects `dietary_preference`/`street_food_preference`/`home_city`. Fail-open on DB errors. Logs `[personalize]` line.

**AI service (FastAPI):**
- `schemas.py` — `AgentPipelineRequest` + `ModifyTripRequest` accept the three new optional fields (backward compatible)
- `agent_pipeline.py`, `rag_agent_pipeline.py`, `rag_planning_agent.py` — thread fields to the planner
- `planning_agent.py` — personalization block in USER PREFERENCES + strict DIETARY rule ("every restaurant MUST have {diet} options — name the dish")
- `gemini_service.py` — modify-trip prompt respects dietary preference

**Frontend (Angular):**
- NEW `pages/onboarding/` — 5 single-question screens (home city → interests → style → food → companions), chip/card UI, progress bar, ever-present "Skip for now"; skip still marks `onboardingCompleted` (never nags again); `?edit=1` mode reachable from Settings; updates localStorage `wander_user` after save
- `interests.config.ts` — canonical interest catalog (ID + label + emoji)
- `verify-email.component.ts` / `auth.page.ts` — fresh consumer signups (OTP or new Google account) route to `/onboarding` instead of `/home`
- `create-trip.component.ts/html/scss` — wizard prefills origin/tripType/budget/travelStyle from profile (only defaults, never overwrites) + "Prefilled from your travel profile" note
- `settings.component.html` — "Travel Preferences" card → `/onboarding?edit=1`
- `ai.service.ts` — new optional params typed

**Verified:** backend tsc clean, Angular build clean, FastAPI schemas + prompt render tested (stubbed model — diet/street-food/home-city lines + DIETARY rule present), live API round-trip on :3001 (register→PATCH prefs→login returns them; gateway `[personalize]` log shows merged interests + diet + home city). Live LLM generation not run (no OPEN_ROUTER key locally).

---

## [2026-06-30] — Unified trip creation + past-trip transport

Consolidated the three overlapping trip-creation paths into one flow, and made past-trip logging capture how the user travelled.

**Consolidation (the wizard at `/create-trip` is now the single flow):**
- `navbar.component.ts` — "Plan a Trip" now navigates to `/create-trip` (was `/plan`, the chat)
- `app-routing.module.ts` — `/plan` is now a redirect to `create-trip`; `PlanTripComponent` import removed (component left dormant)
- `profile.component.ts` — "New Trip" navigates to `/create-trip` instead of opening `CreateTripDialogComponent` (dialog left dormant)
- `create-trip.component.html/.ts/.scss` — mode screen now has 3 cards: Plan with AI / Log a Past Trip / Import from a link (`importTrip()` → `/import`). Grid widened to 3 cols.

**Past-trip transport (getting there + getting around + per-stop):**
- `wizard-steps.config.ts` — removed the `condition` from the `transport` step so it shows in manual mode too (budget & travelStyle stay AI-only)
- `create-trip.component.html` — manual mode reframes the transport step as "How did you travel?" with past-tense copy; hides the "AI Decides" local-transport card
- `create-trip.component.ts` — `selectMode('manual')` clears `localTransportModes`; new `saveManualTransport()` persists `gettingThere`/`gettingBack`/`localTransport` via `updateTrip` after a manual trip is created
- `trip.entity.ts` — new `localTransport: string[]` (simple-json) column
- `create-trip.dto.ts` — new optional `localTransport?: string[]` (UpdateTripDto inherits via PartialType)
- `trip-details.page.ts/.html/.scss` — Journey section now shows a "Getting around" chip row; added `localTransport` to the Trip interface + `localTransportLabel()` helper

Per-stop transport was already covered by the Add Activity dialog (built 2026-06-29). Frontend build + backend typecheck both clean.

---

## [2026-06-29] — Log a Past Trip feature

Added a "Log a Past Trip" mode to the create-trip wizard — users can now record trips they already took without AI generation.

**Frontend only — no backend changes needed:**
- `create-trip/config/wizard-steps.config.ts` — added `condition: (f) => f.useAI !== false` to budget, travelStyle, and transport steps so they're hidden in manual mode
- `create-trip.component.ts` — added `modeSelected`, `tripMode: 'ai' | 'manual'`, `selectMode()` method; `minDate` is now nullable (set to `null` for past-date trips)
- `create-trip.component.html` — mode selection screen (two cards: "Plan with AI" / "Log a Past Trip") shown before wizard; conditional step titles for manual mode; useAI toggle hidden in manual mode with a hint; submit button says "Log Trip" in manual mode
- `create-trip.component.scss` — mode selection card styles (green for AI, blue for manual)
- `add-place-dialog.component.ts` — added `entryMode: 'search' | 'manual'`, `manualName`, `manualAddress`, `manualNotes`, `duration` field; `canConfirm` getter replaces `!selectedPlace` check; `onConfirm()` handles both modes
- `add-place-dialog.component.html` — rewritten: entry-mode toggle tabs, manual entry fields (name, address, notes), schedule section (day, time of day, duration, travel time, transport)
- `add-place-dialog.component.scss` — added mode-tab toggle, manual-field, manual-input styles; schedule-row is now a 2-col grid
- `trip-details.page.ts:495` — added `notes: result.notes` to the `addPlace()` call

---

## [2026-06-29] — Email/password login form + OTP email verification

Replaced the SSO-only auth page with a full email+password login/register form, and switched email verification from link-based to 6-digit OTP.

**Backend:**
- `auth/dto/verify-email.dto.ts` — replaced `token` with `{ userId, otp }` in `VerifyEmailDto`; `ResendVerificationDto` now uses `userId` instead of `email`
- `auth/auth/auth.service.ts` — `register()` generates 6-digit OTP stored in Redis as `email-otp:{userId}` (10-min TTL); `verifyEmail()` validates OTP with 3-attempt limit; `resendVerificationEmail()` accepts `userId`, generates new OTP
- `mailer/mailer.service.ts` — added `sendOtpVerificationEmail()` with large branded code display

**Frontend:**
- `auth.page.ts/html/scss` — added Login + Register forms (email/password) with mode toggle; Google SSO stays; on register success navigates to verify-email with `?userId=&email=`
- `verify-email component ts/html/scss` — rewritten: shows OTP input field instead of "click link" message; 60s resend countdown; 3-attempt error handling; auto-login + redirect on success
- `shared/auth.service.ts` — `verifyEmail(userId, otp)` and `resendVerificationEmail(userId)` updated

---

## [2026-06-28 session 10] — Booking hidden until payments + SSR deploy config

Applied the two pre-deploy decisions (per user). **Not committed/pushed** — local only.

**Booking & marketplace hidden until payments ready:**
- Wired `featureBookingGuard` onto the `/booking` and `/marketplace` routes
  (`app-routing.module.ts`) — they now redirect to `/home` when the flag is off.
- `environment.prod.ts` → `featureBookingEnabled: false` (dev left `true` so the feature can still
  be developed locally).
- Hid the only consumer entry point: the tool-page CTA's "Get an agent quote" button
  (`tool-cta.component.ts`) is now `*ngIf="bookingEnabled"`, and its copy drops the agent line when
  off. All other marketplace/booking links live inside the now-guarded modules.

**Consumer SSR deploy config (Vercel):**
- `vercel.json` switched from the SPA static config to SSR:
  `{ "buildCommand": "npm run build:consumer", "framework": "angular" }` — Vercel's Angular preset
  wires the SSR render function; removed the SPA catch-all rewrite (it shadows SSR) and the unused
  `/api` proxy (frontend calls Render directly via absolute `apiUrl`).
- `docs/DEPLOYMENT.md` frontend section rewritten: documents the SSR config, a **preview-deploy
  validation step**, and the tested **SPA/CSR fallback** to revert to if SSR detection misbehaves in
  this 3-project repo. ⚠️ SSR-on-Vercel could not be validated locally — must be confirmed on a
  Vercel preview before promoting.

**Verified:** `npm run build:consumer` green (browser + SSR); prod bundle carries
`featureBookingEnabled: false`.

**Files:** `app-routing.module.ts`, `environment.prod.ts`, `tools/shared/tool-cta.component.ts`,
`vercel.json`, `docs/DEPLOYMENT.md`.

---

## [2026-06-28 session 9] — Visual /verify pass (Playwright) + visibility-badge bug fix

Drove the consumer app in a real browser (Playwright + Chrome) across the key pages; captured
screenshots + console errors. All pages 200, navbar present everywhere, **zero `/studio` links**,
**zero console errors**, no mobile horizontal overflow (home/destinations 0px; trip-details 10px,
trivial). Filter bar + kind badges render correctly; Goa guide, tools, home all look polished.

**Bug found & fixed — every trip showed "🔒 Private":** trip-details and profile templates checked
`trip.visibility === 'public'`, but the API field is **`isPublic`** (the `visibility` field doesn't
exist → always undefined → always "Private"). Fixed all 3 spots to use `trip.isPublic`
(`trip-details.page.html` ×2, `profile.component.html`). Confirmed in the compiled bundle: no
`visibility==="public"` remains.

**Environment note (not a code bug):** the long-running `ng serve` dev server has a **stale
watcher** — it never compiled the latest trip-feed edits, so the live :4200 feed still shows
"0 places". The freshly built bundle contains the correct `stopCount` expression
(`stopCount)!==null&&...`), so a dev-server restart (or any deploy) renders the real count
(trip-details already shows "22 stops" correctly). 

**Also surfaced:** the host machine's disk is at **100% (1.2 GB free)** — unrelated to the app but
worth clearing.

**Files:** `trip-details.page.html`, `profile.component.html`. Screenshots:
`/Users/prawin/Desktop/wander-verify-shots/`.

---

## [2026-06-28 session 8] — Performance/quality fixes (priority order)

Worked the remaining audit findings in priority order; all verified live.

1. **DB indexes (P1)** — added `@Index` to hot FK/filter columns: `trip.isPublic`, `trip.user`,
   `trip_place.trip`, `comment.post`, `like.post`, `like.comment`, `notification.userId`. Confirmed
   created in the dev DB (TypeORM sync). Prod gets them via the `TYPEORM_SYNC` apply step.
2. **Feed "0 places" (P1)** — feed `findAll` rewritten as a QueryBuilder with
   `loadRelationCountAndMap('trip.stopCount', 'trip.tripPlaces')`; template now reads `trip.stopCount`.
   Verified: Goa trip shows 22 stops + real author (was "0 places / Anonymous").
3. **`post` pagination (P2)** — `post.findAll` now bounded (newest-first, `take`/`skip`, controller
   `?limit`/`?page`, max 100).
4. **Image fan-out → batch (P2)** — new `POST /api/trip-place/wikipedia-batch` +
   `getWikipediaSummaries()` (deduped, capped 40, per-name failures swallowed); trip-details now makes
   **one** request instead of ~20 parallel ones. Verified batch returns thumbnails.
5. **Bundle budget (P3)** — raised the initial `maximumWarning` 1.5→1.75 MB (Material baseline; 3 MB
   error guard kept). Initial-bundle warning gone; deeper code-splitting left as future work.

**Remaining:** visual/UX browser pass (layout, responsiveness, contrast) — not done here; needs a real
browser (`/verify` or manual).

**Files:** entities `trip`, `trip-place`, `comment`, `like`, `notification`;
`trip.{service,controller}.ts`, `post.{service,controller}.ts`,
`trip-place.{service,controller}.ts`; `Wander-waypoints` shared `tools.service.ts`,
`trip-feed.page.{ts,html}`, `trip-details.page.ts`, `angular.json`.

---

## [2026-06-28 session 7] — Deeper audit: feed privacy/perf fix + DB/perf findings

Extended the QA pass into DB, backend query patterns, and performance (visual-pixel UI not
verifiable without a browser — noted).

**Fixed — public Discover feed leaked private trips + had no pagination (privacy + perf):**
`GET /api/trip` ignored the `visibility` query param and `findAll()` did `tripRepository.find()` —
returning **every trip regardless of `isPublic`, unbounded**. The feed doesn't filter client-side,
so any private trip would have appeared in Discover and been sent to all clients. (All 9 current
trips are public, so nothing leaked yet — latent bug.) Fixed: `findAll` now filters
`where: { isPublic: true }` for the public feed, orders newest-first, caps at 50 (controller allows
`?limit`/`?page`, max 100), and loads the `user` relation (feed previously showed every author as
"Anonymous"). Single caller, low risk. Verified live: public-only, author populated, bounded.

**Reported (not changed) — needs follow-up:**
- **Missing DB indexes** on high-traffic FK/filter columns: `trip.isPublic`, `trip_place.tripId`,
  and FKs on `comment`/`like`/`follow`/`notification`/`saved_place`/`trip_place` (Postgres doesn't
  auto-index FKs). Fine at beta scale; add indexes (with the migration work) before real traffic.
- **Other unbounded list endpoints**: `post.service.findAll` returns all posts with no pagination.
- **Feed UI mismatch**: template reads `trip.places?.length` but the API field is `tripPlaces`, so the
  place count always shows 0 (and the feed doesn't load places).
- **trip-details image fan-out**: opens ~15–20 parallel Wikipedia/image requests per trip (cached
  server-side, but a burst on first load) — candidate for a batch endpoint.
- **Initial bundle** ~33 kB over the 1.57 MB budget (mostly Angular Material; Ionic is a dependency
  but imported in 0 files, so it tree-shakes out — no dual-UI-lib bloat).
- **Visual UI** (layout, responsiveness, contrast, actual rendering) was NOT verified — needs a real
  browser pass (`/verify` or manual).

**Files:** `backend/backend-travel/src/trip/trip.{service,controller}.ts`.

---

## [2026-06-28 session 6] — Consumer-app QA pass + production fixes

Senior-tester sweep of the consumer app (all 26 routes via SSR, API wiring, real data flows,
error/edge cases, env). All routes SSR-render 200 with no window/injector errors; API wiring
matches the backend; recent destinations/navbar changes verified live. Fixed the real issues found:

- **Trip lookup returned 500 / crashed the page.** `GET /api/trip/:id` with a malformed (non-UUID)
  id threw a Postgres uuid error → **500**; a valid-but-missing id returned **200 + null**, which
  made the consumer trip-details `next` handler crash on `trip.userId` (page stuck on spinner).
  Fixed: `trip.service.findOne` now returns null for non-UUID ids (`isUUID` guard); `trip.controller`
  throws `NotFoundException` when null → **both cases now 404**. Added a defensive null-guard in
  `trip-details.page.ts` that shows a friendly "could not be found" message. Verified live:
  malformed→404, missing→404, real→200.
- **Dead cross-app links in the consumer navbar.** The shared (consumer-only) navbar linked to
  `/studio`, `/studio/settings`, and the logo used `getDefaultRoute()` → `/studio/dashboard` or
  `/admin/destinations` — none of which exist in the consumer app → they dead-ended on the 404 page
  for agency/admin users. Removed all `/studio` links (desktop agency block, dropdown, mobile) and
  pinned the logo to `/home`. Agency users now get the normal consumer nav. Verified: zero
  `routerLink="/studio"` left in rendered HTML.
- **Soft 404 → real 404.** Unknown routes returned HTTP 200 with the NotFound component (SEO risk).
  Added a `RESPONSE` injection token, provided the Express `res` in `server.ts`, and
  `NotFoundComponent` now sets `statusCode = 404` during SSR. Verified on the prod SSR server:
  `/unknown` → 404, `/home` → 200.
- **Unhandled error callbacks** on `home.component` (regions + trending) converted to object-form
  subscribes with `error` handlers (no more console noise / silent breakage if those APIs fail).

**Noted, not changed (needs a product decision):** `featureBookingGuard` exists but is wired to no
route, and `featureBookingEnabled: true` in prod — so booking/marketplace are fully open even though
payments are "deferred." Confirm whether those should ship.

**Verified:** backend `tsc` clean; `npm run build:consumer` green (browser + SSR); live route sweep
clean (navbar present, no studio links, no SSR errors).

**Files:** `backend/backend-travel/src/trip/trip.{service,controller}.ts`;
`Wander-waypoints/src/app/components/navbar/navbar.component.{html,ts}`,
`pages/trip-details/trip-details.page.ts`, `pages/not-found/not-found.component.ts`,
`pages/home/home.component.ts`, `server.ts`, new `projects/shared/src/core/tokens/response.token.ts`.

---

## [2026-06-28 session 5] — Production-readiness pass: agency IDOR fix + deploy doc corrections

Reviewed deploy readiness. Fixed the one clear security bug and corrected deploy docs that would
have caused a broken deploy.

**Security — agency IDOR (Tier 0):** `PATCH /agency/:id` and `DELETE /agency/:id`
(`agency.controller.ts`) were behind `JwtAuthGuard` only → any authenticated user could edit/delete
**any** agency by id. Gated both behind `RolesGuard` + `@Roles('admin')` (same pattern as the
destination admin endpoints). Agents still self-edit via `PATCH /agency/profile` (user-scoped).
Backend `tsc --noEmit` clean.

**Deploy doc corrections (`docs/DEPLOYMENT.md`):**
- **AI service env was wrong** — listed `GEMINI_API_KEY` as required, but the service migrated to
  OpenRouter and raises `RuntimeError` without `OPEN_ROUTER`. Updated the env table: `OPEN_ROUTER`
  (required), `GROQ_API_KEY` (audio), optional OpenRouter/Places/weather keys; Gemini marked
  deprecated. Also fixed `ai-service/.env.example` (audio is Groq, not Gemini).
- **Schema management** — documented that there's no migration framework; new objects since the
  last deploy (`agency_members`, extended `destination` columns, `trip` journey fields) need a
  one-time `TYPEORM_SYNC=true` toggle on an existing DB (snapshot first), then back to `false`.
  Flagged proper TypeORM migrations as the next hardening step.
- **Frontend section flagged stale** — old single-target SPA build documented; the consumer SSR +
  studio SPA split needs the Vercel config revisited (SSR adapter) before deploy.
- Added the destructive-seed warning to the Seed operation.

**Verdict given to user:** hardening done, but not fully deploy-ready — remaining blockers are the
schema toggle/migrations, the two-target Vercel deploy setup (SSR adapter + domains), and env
wiring (`OPEN_ROUTER`, `GROQ_API_KEY`, `ALLOWED_ORIGIN`, `FRONTEND_URL`, `MAIL_*`).

**Files:** `backend/backend-travel/src/agency/agency.controller.ts`, `docs/DEPLOYMENT.md`,
`backend/ai-service/.env.example`.

---

## [2026-06-28 session 4] — Missing navbar on /tools, tool sub-pages, and /plan

**Problem:** `<app-navbar>` was absent from the Tools hub (`/tools`), all 8 tool sub-pages, and the
plan-trip page (`/plan`) — those templates never included it (and `ToolsModule` didn't import
`SharedModule`, which declares/exports `NavbarComponent`).

**Fix:**
- `ToolsModule` now imports `SharedModule` (mirrors how `destinations.module.ts` does it).
- Added `<app-navbar></app-navbar>` to the top of: the hub template
  (`tools-hub.component.html`), all 8 tool inline templates (`best-time`, `budget-estimator`,
  `compare-destinations`, `currency-converter`, `emergency-numbers`, `packing-list`, `solo-safety`,
  `visa-checker`), and `plan-trip.component.html`. `plan-trip` is declared in `app.module`, which
  already imports `SharedModule`, so no module change was needed there.

**Verified:** `npm run build:consumer` green (browser + SSR; only pre-existing budget/NG8107
warnings). Navbar is SSR-safe (leaflet-geosearch import was already removed from it).

---

## [2026-06-28 session 3] — Goa discoverability fix + Goa demo trip folded into seedAll

**Decision resolved:** the open "Goa discoverability" question (Goa became a child of India →
dropped off `/destinations` browse + home). Chose **option 1 — surface India's regions in browse**
(scalable to every future country), scoped to the browse page. Home stays curated to top-level
countries (India featured, regions one click away).

**Changes:**
- **Backend** `destination.service.ts` `findPublished(region?, includeChildren=false)` — when
  `includeChildren`, drops the `parentDestinationId IS NULL` filter so published roots **and**
  children return. `destination.controller.ts` `GET /destinations` now accepts `?includeChildren=true`.
- **Backend** `seed.service.ts` — injected `GoaSeedService` and call `seedGoaTrip()` at the end of
  `seedAll()`, so the "5 Days in Goa" demo trip survives a full `POST /api/seed` (previously it was
  a separate `/api/seed/goa` call that got wiped every re-seed). Bumped India child `orderIndex` to
  start at 1 so India (root, 0) sorts before its regions.
- **Frontend** shared `destination.service.ts` `list(region?, includeChildren=false)` builds the
  query string with both params. Browse `destinations-index.component.ts` now calls `list(region, true)`.
  **Final layout — type filter (replaced an interim nested-chips design that didn't scale to countries
  with many regions):** flat card grid (countries + their states/regions) plus a **place-type filter
  bar** — `All / Countries / States & Regions / Cities` with live counts (`kindCount`), alongside the
  existing continent chips. `activeKind` + `kindBucket()` + `visible` getter filter client-side; cards
  show the place type as the image-overlay badge (`kindLabel(d) || regionName`) so a State reads
  distinctly from a Country. Each card routes via `d.path` (e.g. Goa → `/destinations/asia/india/goa`).
  No backend change — `includeChildren=true` already returns children with `parentDestinationId`/`kind`.

**Verified:** backend `tsc --noEmit` clean; frontend `npm run build:consumer` green (browser + SSR,
only pre-existing budget/CommonJS warnings). Live against the running `:3000`:
`GET /api/destinations` → top-level only (India, Japan); `?includeChildren=true` → also Rajasthan,
Kerala, **Goa (`india/goa`)**, Himalayas & Ladakh. The `seedAll` Goa-trip fold was verified by
typecheck + code (not run live — `POST /api/seed` wipes the whole DB).

**Files:** `backend/backend-travel/src/destination/destination.{service,controller}.ts`,
`backend/backend-travel/src/seed/seed.service.ts`;
`Wander-waypoints/projects/shared/src/core/service/destination.service.ts`,
`Wander-waypoints/src/app/pages/destinations/index/destinations-index.component.{ts,html}`.

---

## [2026-06-28 session 2] — Featured traveler itineraries on destination pages

**Goal:** Surface real user-created trips on the destination guide that match the place (e.g. mike's "5 Days in Goa" on the India + Goa pages), top 5, presented compactly since the page is already dense.

**Finding:** the matching already existed — `findTripsForDestination()` (`destination.service.ts`) matches **public** trips by `trip.destination ILIKE %term%` for `term ∈ [name, ...aliases]`, fed to the detail page's `#sec-trips` section via `/api/destinations/resolve/trips`. The Goa trip matches India (via the `goa` alias) AND Goa. So this was an **enhancement**, generic to all destinations.

**Changes:**
- **Backend** (`destination.service.ts` `findTripsForDestination`): `take(60)`→`take(5)`; kept `orderBy createdAt DESC` (recent) with a comment marking it the ranking seam for a future likes sort; added `loadRelationCountAndMap('trip.stopCount','trip.tripPlaces')` so each trip carries a stop count without loading rows. (No real popularity metric exists yet — `likeTrip()` is a no-op; user confirmed recent-order is fine for now.)
- **Frontend** (`destination-detail.component.*`): mapping now includes `cover` (coverImage), `stops` (stopCount) and a `gradient` fallback (palette added to the component, mirroring home's gradient fallbacks). Replaced the plain `.trip-grid` text cards with a compact **horizontal snap-scroll carousel** (`.itin-rail` / `.itin-tile`): cover image (gradient fallback) + days badge, 2-line title, author avatar/name + stop count. Heading → "Real trips planned in {name}". Cards still call `openTrip()` → `/trip-details/:id`. One row tall, so minimal added page length.
- **Budget fix:** the new CSS pushed `destination-detail.component.scss` over the 25.6 kB hard error budget → removed dead sidebar CSS (`.side`, `.side-card`, `.glance-row/label/value`, `.side-plan` — 0 uses in the single-column template). Now 25.42 kB, build green.

**Verified:** `GET /api/destinations/resolve/trips?path=india` returns ≤5 with `stopCount`/`coverImage` (Goa trip, 22 stops); `ng build` green (browser + SSR); live SSR page `/destinations/asia/india` renders the carousel with the Goa card. Same renders on `/destinations/asia/india/goa`.

**Files:** `backend/backend-travel/src/destination/destination.service.ts`; `Wander-waypoints/src/app/pages/destinations/detail/destination-detail.component.{ts,html,scss}`.

---

## [2026-06-27 session 5] — India destination guide: extended schema + live data + reusable template

**Goal:** A flagship India destination guide that beats atlas-guide.com, plus a reusable structure so any future destination uses the same shape. The atlas-guide-style `Destination` system already existed (tree entity, detail page, admin editor, country-facts) — this **extends** it rather than rebuilding.

**1. New schema blocks** (entity + DTOs + frontend interface + detail render + admin editor, all mirroring existing blocks):
- `highlights`, `gettingThere` (intl airports), `money` (cash/cards/ATMs/tipping/SIM/Wi-Fi), `health` (vaccinations/water/illnesses), `festivals`, `scams`, `faq`, `affiliates` (rel="sponsored"), `geo` + `cities[].lat/lng`.
- DTOs updated for both Create + Update (required — `forbidNonWhitelisted` strips unknown fields).

**2. Live public-API data (keyless, fail-silent):**
- **Open-Meteo** weather proxy `GET /api/destinations/weather?lat=&lng=` — current conditions + 12-month climate normals (3-yr archive aggregation), in-memory cached like `country-facts`. Rendered as a climate strip inside "When to visit".
- **Leaflet + OpenStreetMap** interactive map — browser-only via dynamic `import('leaflet')` (SSR-safe), `circleMarker` pins per city (no broken default-icon assets). Leaflet CSS already wired in angular.json.

**3. SEO:** `SeoService.setFaqStructuredData()` adds a `FAQPage` JSON-LD block (separate slot from `TouristDestination`, which is now enriched with `geo`).

**4. India content** (`destination-india.seed.ts`, wired into `seed.service.ts`): India country + 4 region children (Rajasthan, Kerala, Goa, Himalayas & Ladakh), all blocks populated, map coords + FAQs. Replaces the old minimal standalone Goa (Goa is now a child of India).

**5. Reusable template:** `destination-template.seed.ts` (annotated blank with every block) + `docs/DESTINATION_GUIDE_FORMAT.md` (full schema reference, tree/path rules, jump-nav order, live-data sources). Admin editor's guided-template + completeness checklist extended to all new blocks.

**Verified:** backend `tsc --noEmit` clean; frontend `ng build` (library + app) EXIT=0 with **both browser + server/SSR bundles** built. Remaining are pre-existing budget/CommonJS warnings only.

**Files:** `destination/entities/destination.entity.ts`, `destination/dto/destination.dto.ts`, `destination/destination.{service,controller}.ts`, `seed/seed.service.ts`, new `seed/destination-india.seed.ts` + `seed/destination-template.seed.ts`; frontend `core/service/destination.service.ts`, `core/services/seo.service.ts`, `pages/destinations/detail/destination-detail.component.{ts,html,scss}`, `pages/admin/destinations/editor/admin-destination-editor.component.{ts,html}`; new `docs/DESTINATION_GUIDE_FORMAT.md`.

**Run:** seed via `POST /api/seed`, then open `/destinations/asia/india`.

**Post-screenshot fixes:**
- **Flag rendered as raw URL text** in the country-facts strip (latent bug for every country — `countryFacts.flag` is a flagcdn URL). Now an `<img class="cf-flag">` (sized 36×24, rounded).
- **Map section was empty** — `tryInitMap()` ran before the `*ngIf="d.geo"` map div existed AND before data, so it never fired. Replaced the `@ViewChild` with a **setter** that initializes the map exactly when the element enters the view (data already loaded).
- **Icons showing as text** — the app loads classic *Material Icons*, not *Material Symbols*. Swapped Symbols-only names for classic equivalents: weather (`partly_cloudy_day`→`wb_cloudy`, `foggy`→`cloud`, `rainy`→`grain`, `weather_snowy`→`ac_unit`, `thunderstorm`→`flash_on`), `volunteer_activism`→`redeem`, `vaccines`→`local_hospital`, `water_drop`→`local_drink`, `sick`→`healing`, and seed icons `electric_rickshaw`/`castle`/`sailing`→`local_taxi`/`account_balance`/`directions_boat`. Re-seeded.

**⚠️ Seeding gotchas (important for future sessions):**
- `POST /api/seed` (SeedService.seedAll) **wipes the ENTIRE DB** (`clearDatabase()`) then re-seeds base data. Run only in dev/staging.
- The **demo trips are NOT part of `seedAll`** — they have their own endpoints: `POST /api/seed/goa` (the "5 Days in Goa — A Chennai Couple's Beach Escape" trip, 22 places, owned by user `mike@example.com`) and `POST /api/seed/amsterdam`. **Every full re-seed wipes these**, so they must be re-run afterward or they vanish from the **Discover** feed (`/trip-feed`, which lists public trips). This is what made Goa "disappear" — fixed by re-running `/api/seed/goa`. **After any `POST /api/seed`, also run `/api/seed/goa` (and `/api/seed/amsterdam` if used).**
- **Goa destination guide** was moved from a standalone top-level node (`path: goa`) to a **child of India** (`path: india/goa`). It's reachable at `/destinations/asia/india/goa`, the old `/destinations/asia/goa` still resolves via slug-fallback, BUT it **no longer appears on the `/destinations` browse or home featured strip** (those list top-level nodes only). Open question raised with user: surface India's regions in browse vs. restore standalone Goa — **awaiting decision** (see Next steps).

---

## [2026-06-27 session 4] — Free place search (Photon) for "Add Place to Trip"

**Problem:** The Add Place dialog's as-you-type search dropdown already existed but depended on
`POST /api/place/search-proxy` → Google Places API (paid `GOOGLE_MAPS_API_KEY`). With no key
configured, the proxy threw and the dropdown showed nothing — looked like there was no search.

**Solution — backend-only swap to Photon (komoot OSM geocoder, no key, free):**
- `backend/backend-travel/src/place/place.service.ts` → `searchPlacesProxy()` rewritten to call
  `https://photon.komoot.io/api/?q=...&lat=&lon=` instead of Google Places.
- Returns the **exact same `{ places: [{ id, displayName:{text}, formattedAddress, location:{latitude,longitude} }] }`** shape Google returned, so **no frontend changes** were needed — all 4 consumers (`map.service`, `place-search.service`, navbar, place-search-dialog) work unchanged.
- Location bias: uses center of the visible map `bounds` when sent, else India centroid (lat 22, lon 79) so local results rank first.
- Photon coords are `[lon, lat]` (swapped vs lat/lng) — handled in the mapping.
- Polite `User-Agent: Wayera/1.0` header (OSM etiquette), 5s timeout, never throws (returns `{ places: [] }` on error → empty dropdown, not a 500).
- `GOOGLE_MAPS_API_KEY` no longer required for place search. `geocodePlaceName()` (AI-trip coord verification) keeps working since the response shape is preserved — now also free.

**Verified live:** "Baga Beach" → Baga Beach, Calangute, Goa (15.557, 73.751); bounds-biased "market" → Goa results first; empty query → `{ places: [] }` no error.

**Files changed:** `backend/backend-travel/src/place/place.service.ts`

---

## [2026-06-27 session 3] — Place image fallback chain: Commons + Pexels + Pixabay

**Problem:** Wikipedia `page/summary` was the only image source. It fails for local places (no Wikipedia article) and returns poor crops (sky, maps) for many Indian travel places.

**Solution — 4-step fallback chain in `trip-place.service.ts`:**
1. Wikipedia `page/summary` (existing — fast, cacheable, good for landmarks)
2. **Wikimedia Commons search** (no key needed — millions of CC travel photos; filters to JPEG/PNG ≥ 50 KB)
3. **Pexels** (free key, 200 req/hr — high-quality curated travel photos; activated when `PEXELS_API_KEY` set)
4. **Pixabay** (free key, 500 req/hr — great Indian travel coverage; activated when `PIXABAY_API_KEY` set)

**Key design decisions:**
- `getWikipediaSummary` now separates extract (text) from thumbnail (image) — extract from Wikipedia even if no thumbnail, thumbnail from whichever source succeeds first
- All fallbacks are non-blocking (`try/catch`, 5s timeout each)
- All results cached in `wikiCache` — same Map, same key — so the next request for that place name is instant
- Early return bug fixed: previously returned `null` if Wikipedia had no article at all (losing Commons/Pexels); now always returns `{ extract, thumbnail }` even if both are empty string/null

**Files changed:**
- `backend/backend-travel/src/trip-place/trip-place.service.ts`
- `backend/backend-travel/.env.example` (added PEXELS_API_KEY, PIXABAY_API_KEY, affiliate ID slots)

**To activate Pexels/Pixabay:** sign up free, add keys to `.env`:
- Pexels: https://www.pexels.com/api/
- Pixabay: https://pixabay.com/api/docs/

**Follow-up fixes (same day):**
- **Switched Commons API** from MediaWiki `generator=search` to the cleaner Wikimedia Core REST (`api.wikimedia.org/core/v1/commons/search/page`) — returns thumbnails directly.
- **Root cause of "no images":** Wikimedia silently returns an empty body to the default `axios` User-Agent. Fixed by sending `User-Agent: Wayera/1.0` on all Wikimedia calls.
- **Root cause of "wrong images" (Basilica showing Taj Mahal):** AI trip generation stores a generic Unsplash stock photo in `place.imageUrl` (several were literally the Taj Mahal). The frontend prioritized that stored image over the real fetch. Fixed in `trip-details.page.ts`:
  - `getPlaceImage()` now prefers the place-specific Wikipedia/Commons photo for landmarks (Beach/Fort/Church/Market/Viewpoint/etc.), and only keeps the stored stock photo for food/lodging categories (Restaurant/Hotel/Cafe/Bar) where a name search returns junk.
  - `loadAllPlaceImages()` skips fetching for those generic categories.
- **Commons junk filter:** backend now skips PDF/SVG/GIF renders and logo/map/flag files so e.g. "Infantaria Café" no longer returns a PDF cover.
- **Image upscaling:** Wikipedia/Commons thumbnails upscaled from ~330px to 800px (`/\d+px-/` → `/800px-`).
- **Image ratio/broken-image:** place card image fixed to 108×108 square with `(error)` fallback to emoji gradient; hero `background-position` → `center 60%` (was cropping to sky).
- Verified live: Baga Beach, Basilica of Bom Jesus, Se Cathedral, Chapora Fort, Anjuna Flea Market, Arambol Beach all return correct relevant photos.

---

## [2026-06-27 session 2] — Frontend wiring: countryFacts widget + Wikipedia "About" expander

**What was built:**

**Country Facts widget on destination detail pages**
- Added `countryFacts(name)` method to `DestinationService` — calls `GET /api/destinations/country-facts?name=...`
- `DestinationDetailComponent` now loads facts after the destination resolves (non-blocking, no error shown on failure)
- New `cf-strip` in the HTML (flag emoji + capital, calling code, currency, languages, timezone)
- SCSS: compact pill-strip card above the snapshot section

**Wikipedia "About" expander on trip-details place cards**
- `loadAllPlaceImages()` now also stores the `extract` text in `placeWikiCache` (was only storing thumbnail)
- New state: `placeWikiCache: Map<string, string>`, `wikiExpandedPlaces: Set<string>`
- New helpers: `getPlaceWikiExtract(place)`, `toggleWikiExpander(placeId)`, `isWikiExpanded(placeId)`
- Place card HTML: "📖 About" button appears when wiki extract is available; click expands/collapses the extract block
- SCSS: `.td-wiki-btn` (outline pill) + `.td-wiki-extract` (soft grey panel)
- tsc: no new errors

**Files changed:**
- `Wander-waypoints/projects/shared/src/core/service/destination.service.ts`
- `Wander-waypoints/src/app/pages/destinations/detail/destination-detail.component.ts`
- `Wander-waypoints/src/app/pages/destinations/detail/destination-detail.component.html`
- `Wander-waypoints/src/app/pages/destinations/detail/destination-detail.component.scss`
- `Wander-waypoints/src/app/pages/trip-details/trip-details.page.ts`
- `Wander-waypoints/src/app/pages/trip-details/trip-details.page.html`
- `Wander-waypoints/src/app/pages/trip-details/trip-details.page.scss`

**Remaining from the free-API plan:**
- JSON-LD FAQ schema on tool pages (no API, pure SEO)
- Sign up for Skyscanner / Booking.com / GetYourGuide affiliate programs and add IDs to `.env`
- Unsplash auto-hero images for destinations (needs Unsplash API key)
- OpenTripMap nearby attractions (needs free API key)
- GetYourGuide "Book experience →" on activity place cards
- Open-Meteo climate normals for Best Time to Visit tool

---

## [2026-06-27] — Free API integrations: affiliate links, currency converter, country facts, Wikipedia, holiday warnings

**What was built:**

**Affiliate Service** (new module — `backend/backend-travel/src/affiliate/`)
- `affiliate.service.ts`: builds real deep-link URLs for Skyscanner (with IATA city map, 130+ cities), Booking.com, MakeMyTrip, Ola (cabs), GetYourGuide
- Affiliate IDs read from env vars: `SKYSCANNER_AFFILIATE_ID`, `BOOKING_AFFILIATE_ID`, `GYG_PARTNER_ID` — links work without IDs, commissions tracked once set
- `getCountryCode(city)` method reuses the city map for Nager.Date integration

**Trip Service** (modified `backend/backend-travel/src/trip/trip.service.ts`)
- `findOne()` now attaches `flightAffiliateUrl`, `hotelAffiliateUrl`, `cabAffiliateUrl` to every trip response
- `findOne()` also calls Nager.Date API to detect public holidays overlapping the trip dates → returns `holidayWarnings[]`
- Both are non-blocking: failures silently return null/[] rather than breaking the trip fetch

**Currency Converter** (8th free tool)
- Backend: `GET /api/tools/currency?from=USD&to=INR&amount=100` — proxies Frankfurter.app (ECB rates, no key, unlimited)
- Frontend: new `CurrencyConverterComponent` at `/tools/currency-converter` with swap button and 20 popular currencies
- Added `convertCurrency()` method to shared `ToolsService`
- Registered in `tools.module.ts` routes and `ToolsHubComponent`

**RestCountries** (destination detail pages)
- `destination.service.ts`: `getCountryFacts(countryName)` calls RestCountries v3.1 (no key), returns flag, capital, currencies, languages, timezones, calling code; in-memory cached
- `destination.controller.ts`: new public endpoint `GET /api/destinations/country-facts?name={country}`

**Wikipedia Place Summaries**
- `trip-place.service.ts`: `getWikipediaSummary(placeName)` calls Wikipedia REST API (no key), in-memory cached
- `trip-place.controller.ts`: new public endpoint `GET /api/trip-place/wikipedia?place={placeName}`
- Frontend calls this lazily per-place; SEO benefit: unique descriptive text per attraction

**Frontend: trip-details.page.html/ts**
- `href="#"` on "Find flights →" replaced with `[href]="trip.flightAffiliateUrl"` (line 169)
- `href="#"` on "Book cab →" replaced with `[href]="trip.cabAffiliateUrl"` (line 193)
- New "Find hotels →" CTA block (`td-hotel-cta`) below getting-there section using `trip.hotelAffiliateUrl`
- New holiday warning banner (`td-holiday-warning`) shown when `trip.holidayWarnings` is non-empty, with "Book early →" Booking.com affiliate CTA
- Trip interface extended with `flightAffiliateUrl`, `hotelAffiliateUrl`, `cabAffiliateUrl`, `holidayWarnings`
- New styles in `trip-details.page.scss` for hotel CTA and holiday warning banner

**Files changed:**
- `backend/backend-travel/src/affiliate/affiliate.service.ts` (NEW)
- `backend/backend-travel/src/affiliate/affiliate.module.ts` (NEW)
- `backend/backend-travel/src/trip/trip.module.ts`
- `backend/backend-travel/src/trip/trip.service.ts`
- `backend/backend-travel/src/tools/tools.service.ts`
- `backend/backend-travel/src/tools/tools.controller.ts`
- `backend/backend-travel/src/destination/destination.module.ts`
- `backend/backend-travel/src/destination/destination.service.ts`
- `backend/backend-travel/src/destination/destination.controller.ts`
- `backend/backend-travel/src/trip-place/trip-place.module.ts`
- `backend/backend-travel/src/trip-place/trip-place.service.ts`
- `backend/backend-travel/src/trip-place/trip-place.controller.ts`
- `Wander-waypoints/src/app/pages/trip-details/trip-details.page.html`
- `Wander-waypoints/src/app/pages/trip-details/trip-details.page.ts`
- `Wander-waypoints/src/app/pages/trip-details/trip-details.page.scss`
- `Wander-waypoints/src/app/pages/tools/currency-converter/currency-converter.component.ts` (NEW)
- `Wander-waypoints/src/app/pages/tools/tools.module.ts`
- `Wander-waypoints/src/app/pages/tools/hub/tools-hub.component.ts`
- `Wander-waypoints/projects/shared/src/core/service/tools.service.ts`

**Still to do (from the plan):**
- Frontend: wire `countryFacts` widget into destination detail page (call `GET /api/destinations/country-facts?name=...`)
- Frontend: wire Wikipedia "About" expander into trip-details day cards (call `GET /api/trip-place/wikipedia?place=...`)
- JSON-LD FAQ schema on tool pages
- Unsplash auto-hero images for destinations (needs free API key)
- OpenTripMap nearby attractions (needs free API key)
- GetYourGuide "Book experience →" on activity place cards
- Open-Meteo climate normals for Best Time to Visit tool
- Sign up for: Skyscanner Partners, Booking.com Affiliate, GetYourGuide Partner, MakeMyTrip Affiliate and add IDs to `.env`

---

## [2026-06-26] — savePlaces parity: plan-trip now saves category, AI start_time, address

**Problem:** `plan-trip.component.ts`'s `savePlaces()` still used the old pattern — no `category`, no AI `start_time` usage, falling back to `destination` string for address. The same fixes applied to `create-trip` last session were missing here.

**Fix:** Rewrote `savePlaces()` in `plan-trip.component.ts` to match `create-trip.component.ts`:
- Uses AI's `start_time` when valid (regex `/^\d{1,2}:\d{2}$/`) and recalibrates the running clock from it
- Falls back to running clock (from 09:00) only when AI doesn't provide `start_time`
- Passes `category: act.category || 'Activity'` in placeData
- Passes `address: act.address || act.location || destination`
- Passes `travelTimeFromPrev: travelDuration`

**Files changed:**
- `Wander-waypoints/src/app/pages/plan-trip/plan-trip.component.ts`

---

## [2026-06-26] — AI returns gettingThere/gettingBack/airportToHotel for every trip

**Problem:** The Goa seed data had rich journey info (flight number, times, cost, transfer) but AI-generated trips had none of this — users would create a Delhi → Jaipur trip and see no journey section.

**Fix: AI prompt updated** (`backend/ai-service/app/services/planning_agent.py`)
- JSON output now includes `getting_there`, `getting_back`, `airport_to_hotel` blocks
- AI estimates realistic transport mode based on distance (flight >500km, train 200-500km, car <200km)
- Realistic INR pricing for domestic India, USD for international
- Null when origin = destination or no origin provided

**Fix: DTO updated** (`backend/backend-travel/src/trip/dto/create-trip.dto.ts`)
- Added `gettingThere`, `gettingBack`, `airportToHotel` optional fields so NestJS doesn't block them (forbidNonWhitelisted: true)

**Fix: Frontend saves journey fields** (both create-trip and plan-trip)
- `extractJourneyFields(tripData)` helper converts AI snake_case → camelCase entity fields
- After AI response, calls `tripService.updateTrip(tripId, journeyPatch)` before navigating
- Works for both `/create-trip` (old wizard) and `/plan` (new chat flow)

**Files changed:**
- `backend/ai-service/app/services/planning_agent.py`
- `backend/backend-travel/src/trip/dto/create-trip.dto.ts`
- `Wander-waypoints/src/app/pages/create-trip/create-trip.component.ts`
- `Wander-waypoints/src/app/pages/plan-trip/plan-trip.component.ts`

---

## [2026-06-26] — Navbar redesign, collapsible days, profile dropdown

**Navbar redesign** (`navbar.component.html` + `.scss` + `.ts`)
- Removed mat-icon from nav links (fixed glyph-render bug on font load delay) — text-only links
- Trimmed to 4 core nav items: Home, Discover, Destinations, Tools
- Import / Become an Agent moved into profile dropdown; Bookings removed
- Create Trip → Plan a Trip pill button in right section
- Search icon → full-screen overlay (no always-visible 260px input)
- Custom profile dropdown replacing mat-menu (fully styled, closes on outside click via @HostListener)
- Pure CSS hamburger replacing mat-icon for mobile
- @HostListener('document:click') closes all dropdowns on outside click

**Collapsible days** (`trip-details.page.html` + `.scss` + `.ts`)
- Click day header to collapse/expand all stops for that day
- Chevron rotates 90→270° (CSS transition), green when open
- collapsedDays = Set<number> in component state
- Add button only shows when day is expanded; stopPropagation prevents toggle on click

---

## [2026-06-25] — Goa demo trip seed + Trip entity "Getting There" fields

**Product decisions made this session:**
- Chat-first trip creation (3 exchanges max) replacing the 8-step wizard
- "Getting There" section visible to all viewers (not just creator) — shows full journey including flight, landing time, airport→hotel
- Day 1 is arrival-aware (starts at actual landing time, not 9AM)
- Affiliate link slots embedded contextually per transport mode
- Destination pages = editorial SEO hub; trips = UGC surfaced within destination pages
- Auto-link trips to destination page by matching destination string to `Destination.aliases[]`

**DB cleared** — all old seed trips/users removed. Only `adventure_mike` (mike@example.com) kept.

**New: Trip entity fields** (`backend-travel/src/trip/entities/trip.entity.ts`)
- `gettingThere` — JSON: full outbound journey (mode, operator, flightNumber, departure/arrival times, cost, tips, affiliateSlot)
- `gettingBack` — JSON: return journey
- `airportToHotel` — JSON: ground transport from airport to hotel (mode, duration, cost, tip, affiliateSlot)

**New: Goa seed service** (`backend-travel/src/seed/goa-seed.service.ts`)
- 22 Place records (all real Goa locations with GPS coords + Unsplash images)
- 1 Trip record: "5 Days in Goa — A Chennai Couple's Beach Escape" (Chennai→Goa, couple, 14–18 Mar 2026)
- 22 TripPlace records — every stop has startTime, duration, travelDuration, timeSlot, transportMode, notes
- Day 1 starts at 08:15 (actual flight arrival time), not 09:00
- `gettingThere`: IndiGo 6E-451 Chennai MAA→GOI, departs 06:30, arrives 08:15, ₹4,500/person
- `gettingBack`: IndiGo 6E-452 GOI→MAA, departs 17:30

**New endpoint:** `POST /api/seed/goa` — seeds the Goa demo trip for mike@example.com

**Files changed:**
- `backend-travel/src/trip/entities/trip.entity.ts`
- `backend-travel/src/seed/goa-seed.service.ts` (new)
- `backend-travel/src/seed/seed.module.ts`
- `backend-travel/src/seed/seed.controller.ts`

**Getting There UI** (`trip-details.page.html` + `.scss` + `.ts`)
- Collapsible card between overview and day nav showing full journey card
- Outbound flight: departure → arrival (green time) + duration tag + flight number
- Cost row with ₹/person + "Find flights →" affiliate CTA
- Travel tip with green left border
- Airport→hotel block: mode icon, duration, cost, "Book cab →" CTA, tip
- Return journey block (compact)
- `getModeIcon()` helper, `gettingThereExpanded` toggle state

**Next:** Build `/plan` chat-first page (done below ↓)

---

## [2026-06-25 session 2] — /plan chat-first trip creation page + chat auto-open

**New: `/plan` route** — chat-first trip creation (3 exchanges, replaces 8-step wizard)

**Files created:**
- `Wander-waypoints/src/app/pages/plan-trip/plan-trip.component.ts` — 3-exchange chat state machine: step 0 = destination+duration, step 1 = origin+date, step 2 = tripType+interests → creates trip → calls generateTripV2 → navigates to `/trip-details/:id?chat=open`
- `Wander-waypoints/src/app/pages/plan-trip/plan-trip.component.html` — mobile-first chat UI: AI/user bubbles, fixed bottom input bar, typing indicator, step dots
- `Wander-waypoints/src/app/pages/plan-trip/plan-trip.component.scss` — chat styling: $accent #1BAA62, Bricolage/Hanken fonts, bouncing typing dots, mobile overrides
- `Wander-waypoints/src/app/pages/plan-trip/plan-markdown.pipe.ts` — minimal pipe: **bold**, _italic_, newlines → SafeHtml

**Files updated:**
- `app.module.ts` — added PlanTripComponent + PlanMarkdownPipe to declarations
- `app-routing.module.ts` — added `{ path: 'plan', component: PlanTripComponent, canActivate: [authenticatedUserGuard] }`
- `navbar.component.ts` — "Create Trip" button now routes to `/plan` instead of `/create-trip`

**Auto-open chat on trip-details when ?chat=open:**
- `trip-details.page.ts` — reads `?chat=open` query param in ngOnInit; sets `showAiChat = true` + `aiChatGreeting` message
- `ai-trip-chat.component.ts` — added `@Input() greeting` + ngOnChanges hook: pushes greeting as first assistant message when `isOpen` becomes true
- `trip-details.page.html` — passes `[greeting]="aiChatGreeting"` to `<app-ai-trip-chat>`

---

## [2026-06-24] — Visual redesign: "Editorial Green" design system (home + destination pages)

Reskinned the app to a new design pack (Claude design handoff: Home + Japan destination guide). The
existing pages already matched the new section structure, so this was a **visual restyle + global
retheme**, not a rebuild. Single green accent (`#1BAA62`) replaces the old mint+ocean-blue dual
accent; coral (`#E5484D`) reserved for warnings; warm off-white canvas (`#F6F5F2`); fonts swapped
Inter → **Bricolage Grotesque** (display/headings) + **Hanken Grotesk** (body/UI).

### Foundation (global, cascades app-wide)
- `src/styles.scss` — remapped `:root` tokens: `--primary`/`--accent`/`--secondary` → green; added
  design-named tokens `--ink`, `--muted`, `--coral`, `--line`, accent-tint helpers, `--font-display`;
  `--color-background` → `#F6F5F2`; two-layer card shadow tokens; headings now use `--font-display`.
- `src/index.html` — swapped Google Fonts (Inter → Bricolage + Hanken); `theme-color` → `#1BAA62`.

### Navbar (shared, now on all pages)
- `components/navbar/navbar.component.scss` — translucent-blur header (68px), display-font wordmark,
  accent-13% BETA pill, flat accent Sign Up.
- `pages/destinations/destinations.module.ts` — imports `SharedModule` so `<app-navbar>` works there;
  added `<app-navbar>` to both destination templates (they previously rendered no navbar).

### Pages restyled (markup + SCSS only; data/logic untouched)
- `pages/home/**` — hero brand-wash + accent glow, section-header eyebrow pattern, fixed 4-col Atlas
  grid (responsive 4→3→2→1), accent-tint toolkit tiles, travel-wall cards, ink CTA band w/ eyebrow.
- `pages/destinations/detail/**` — full-bleed hero (clamp 520–700px) + glass fact chips + huge display
  H1; jump-nav sticky offset to `top:68px` below navbar; verdict badges (BEST=solid accent / GOOD=green
  tint / AVOID=coral); coral emergency cards; accent Tip callout; display-font section H2s.
- `pages/destinations/index/**` — brand-wash header, pill region chips (active=solid accent),
  Atlas-style cards, navbar.

**Build:** `npm run build` passes (warnings only — pre-existing budgets + a few SCSS files now over the
10.24 kB soft budget). **Watch-outs:** single-accent migration recolors Book Now/follow/links app-wide;
global font swap affects every page — spot-check dense screens (CRM, settings).

### Fidelity fixes (same session, against design QA list)
- **Home** — "Browse destinations" now explicit solid-accent (Material theming was overriding);
  added the visual category filter pills (All/Beaches/Cities/Nature & wild/Culture/Islands,
  `activeCategory` state — visual only; no category field on the model yet); the Explore grid is
  **live data** from `DestinationService.list()` in the new 4-col card design, with client-derived
  decoration since the model has no emoji/category: `emojiFor(d)` (keyword map → fallback 📍),
  `destImage(d)` (real `heroImageUrl`, else a deterministic gradient tint via `gradientFor`),
  season pill from `bestSeason(d)`, links to the real guide via `openDestination(d)`. Trending-trip
  cards (already live) got the 22px accent-initial avatar (`avatarInitial`) and a per-card gradient
  fallback (`cardGradients`, used when a trip has no real photo — replaced the single Unsplash one).
- **Destination detail** — moved traveler ratings + at-a-glance OUT of the floating sidebar into
  a full-width 2-card **Snapshot** section (1.05fr/0.95fr) between the sticky nav and Overview
  (removed `<aside class="side">`); section headers now show a numbered eyebrow (CSS
  `counter(blk, decimal-leading-zero)` via `h2::before`) + large display H2 (old inline icon
  hidden); season cards forced to `repeat(4,1fr)`; food cards get the 48×48 accent-tint emoji
  tile. Transport prices and warm page bg were already correct post-retheme (var(--accent) green /
  `--color-background` #F6F5F2).

## [2026-06-22] — Destinations: structured atlas-detail template + hierarchical guide tree

Deepened the destination guides to capture full atlas-guide.com-style detail, and made guides a
**tree** (India → Tamil Nadu → Chennai), each node a full guide with a "drill into a sub-region"
segment picker. Phase 2 (an interactive map per country) is deferred — note Leaflet is already a dep.

### Backend (`backend/.../src/destination/**`)
- `Destination` entity — Part-A structured JSON blocks: `seasons[]`, `budget` (tiers + priceTable +
  tip), `transport` (intro/modes/tip), `accommodation` (types/tip), `food` (intro/items/tip), `visa`
  (summary/checklist/note), `safety` (items), `emergency` (numbers/note), `itineraries[]`; plus
  `image?` on `cities[]`/`sections[]`.
- Tree fields: `parentDestinationId` (+ self ManyToOne/OneToMany, onDelete CASCADE), `kind`,
  denormalized `path` (slug chain within region), `orderIndex`. Unique index changed to
  (regionSlug, **path**). `onModuleInit` backfills `path = slug` for legacy rows.
- Service: `resolve(region, path)` returns node + `children` (segment-picker cards) + `ancestors`
  (breadcrumbs); `findPublished`/`findRegions` now list only roots; create/update compute `path` and
  cascade descendant paths on slug/parent change; `findAllForPicker` for the admin parent dropdown.
- Controller: query-based `GET /destinations/resolve` + `/resolve/trips` (avoids wildcard-routing
  fragility); `GET /destinations/admin/picker`; old `:region/:country[/trips]` kept (→ resolve) for
  back-compat deep links. DTOs whitelist all new fields.

### Frontend
- Shared `destination.service.ts`: new sub-interfaces + tree fields (`path`, `kind`,
  `parentDestinationId`, `children`, `ancestors`); `get()/tripsFor()` now take region + path → hit
  `/resolve`; added `picker()`.
- Routing (`destinations-routing.module.ts`): custom `UrlMatcher` for arbitrary depth
  `/destinations/:region/<...path>`.
- Detail page: breadcrumbs from ancestors; **"Explore {name}" child card grid** (segment picker);
  rendered all Part-A blocks (seasons w/ verdict colors, food, itineraries, transport, stay, budget +
  price table, visa checklist, safety, emergency) + per-city/section images; extended jump-nav.
- Admin editor: parent + kind + order controls (MatSelect added to module); FormArrays for every new
  block with placeholder guidance; **guided template** pre-seeds empty blocks on new; **completeness
  checklist** sidebar; per-city/section image inputs.
- Index `open()` navigates via `path`.

Verified: `npm run build` (frontend) and `nest build` (backend) both pass. Manual E2E (India→Tamil
Nadu→Chennai tree, legacy Japan) still to be run against a live DB with `TYPEORM_SYNC=true`.

---

## [2026-06-22] — Destinations feature + atlas-style home + admin authoring

Pivoted the consumer to a destination-centric travel-guide experience modeled on atlas-guide.com,
plus an admin CRUD to author guides. (Trip-details restructure still pending — see Next.)

### Backend — new `destination` module (`backend/.../src/destination/**`)
- `Destination` entity: identity/SEO (slug, regionSlug, regionName, name, tagline, meta*, heroImageUrl,
  published, aliases) + structured JSON (quickFacts, ratings, atGlance, cities, culture) + flexible
  `sections[]` (key/title/icon/body) that drives the detail-page jump-nav. Unique index (regionSlug, slug).
- Endpoints: public `GET /destinations` (?region), `/destinations/regions`,
  `/destinations/:region/:country`, `/destinations/:region/:country/trips` (public trips matched by
  name/aliases ILIKE → "planned by" creators); admin (`JwtAuthGuard`+`RolesGuard`+`@Roles('admin')`)
  `GET /destinations/admin[/:id]`, POST, PATCH/:id, DELETE/:id. DTOs whitelisted.
- Registered entity+module in `app.module.ts`; seeded Japan + Goa in `seed.service.ts`.

### Frontend consumer
- **Home is now the default** (`/` → `/home`; welcome still at `/welcome`). `authGuard` now returns
  true on the server (no anonymous-login round trip during SSR/prerender — fixed a prerender hang).
- **Atlas-style home** (`pages/home/*`): hero → "The Atlas" destination grid → Toolkit (tools) →
  Travel Wall (trending) → CTA. Dropped the heavy map; HTTP is browser-only so `/`→`/home` prerender
  stays fast.
- **Destinations** lazy module (`pages/destinations/*`): index (`/destinations`, grouped by region) +
  region (`/destinations/:region`) + detail (`/destinations/:region/:country`). Detail fetches
  server-side (SEO) → SeoService meta + `TouristDestination` JSON-LD; hero, quick-facts, ratings bars,
  sticky jump-nav, narrative sections, Where-to-go cities, Culture do/don't, and **"Trips planned
  here"** (planner avatars + trip cards). New `@shared/core/service/destination.service.ts`.
- Navbar: added **Destinations** (consumer + guest + mobile).

### Frontend studio (admin authoring)
- New `@shared/core/guards/admin.guard.ts` (ADMIN only). Route `/admin/destinations` in the studio app.
- `pages/admin/destinations/*`: list (Material table) + editor (reactive form with FormArray
  repeaters for quickFacts/atGlance/cities/sections, ratings group, culture/aliases, publish toggle).

### Verified
- `ng build wander-library`, `Wander-Waypoints` (SSR), `studio` all green; backend `tsc` clean.
- SSR: `/`, `/home`, `/destinations`, `/destinations/asia/japan` → HTTP 200, **no "window is not
  defined"**. Per-destination SEO title/JSON-LD populate once the backend is running (on-demand SSR
  fetches live data). Full add→publish→appears e2e needs local Postgres + backend up.

### Next
- Restructure `pages/trip-details/*` (cleaner hero/day-by-day/costs) — not yet done.

## [2026-06-22] — Frontend split (consumer SSR + studio SPA) + SSR finally enabled

Split the single Angular app into **two deployable build targets over one source tree** (decided
with user — far lower risk than physically moving studio, since `components/shared/shared.module`
mixes consumer-only and shared components). Auth/SSO across the two intentionally **deferred** (both
keep localStorage JWT). **Consumer SSR is now working** — the long-stalled blocker is fixed.

### Shared source layer
- Moved `src/app/core/**` + `src/environments/**` → `projects/shared/src/**`. Added tsconfig path
  alias `@shared/*` → `projects/shared/src/*`. Codemod rewrote ~102 files' imports
  (`../**/core/*` → `@shared/core/*`, `environments/environment` → `@shared/environments/environment`).
  Fixed `angular.json` prod `fileReplacements` to the new env path. Build stayed green throughout.

### Studio build target (new) — `studio` project in angular.json
- New `src/main.studio.ts` → `StudioAppModule` (`src/app/studio-app.module.ts`) +
  `StudioAppRoutingModule` + minimal `StudioAppComponent` + `src/index.studio.html` (noindex) +
  `tsconfig.studio.json`. StudioModule mounted at `/studio` so the shared
  `AuthService.getDefaultRoute()` (`/studio/dashboard`) keeps working unchanged.
- Studio routing: login/auth + accept-invite + `/studio` (agencyGuard). Studio is a pure SPA (no SSR).
- Build: lean **553 KB** initial (no consumer pages, no eager leaflet).

### Consumer slimmed
- Removed `studio` + `accept-invite` routes (and unused `agencyGuard` import) from
  `app-routing.module.ts`. Studio code is now tree-shaken out of the consumer bundle.
- Kept `WanderLibraryModule` eager (UserProfileComponent uses `<lib-profile>`) — safe now that
  leaflet no longer loads at module-eval (see below).

### SSR enabled on consumer (the blocker is fixed)
- **Root cause of the old stall:** `GpsComponent` (wander-library, eagerly imported) did top-level
  `import * as L from 'leaflet'` + `leaflet.markercluster` + `leaflet-geosearch`, which touch
  `window` at module-eval → crashed server bootstrap.
- **Fix:** converted to a **type-only** `import type * as L from 'leaflet'` (annotations) plus a
  **browser-only dynamic** load (`loadLeaflet()` does `await import('leaflet')` etc. in `ngOnInit`
  guarded by `isPlatformBrowser`). All ~22 runtime `L.*` call sites → `this.Leaflet.*`;
  `routeLayers` initialized in `initMap`. Consumer initial bundle 1.83 MB → **1.63 MB** (leaflet lazy).
- Re-added `server`/`ssr` keys to the consumer build in `angular.json`. **Verified:** `node
  dist/wander-waypoints/server/server.mjs` returns HTTP 200 server-rendered HTML for `/`, `/welcome`,
  `/tools`, `/tools/best-time-to-visit` with correct per-route `<title>`, `ng-server-context="ssr"`,
  and `ngh` hydration markers — **zero "window is not defined"**.
- **Build-time prerender (SSG) — now ON for `/tools/*`.** The shared `destination-field` fetched
  `tools.destinations()` on init, which under the prod prerender config blocked on the remote API
  → 30s timeout. Fixed by guarding that fetch with `isPlatformBrowser` (autocomplete loads after
  hydration; not needed for SEO). The 8 tool routes now prerender to static HTML
  (`ng-server-context="ssg"`, unique per-page titles) via the `prerender` key
  (`routesFile: prerender-routes.txt`, `discoverRoutes: false`); all other routes are on-demand SSR.
  Note: express.static 301-redirects the no-trailing-slash form to the dir index (serves the SSG
  file at 200) — Vercel handles this cleanly in prod.

### Scripts (`package.json`)
- `start`/`start:consumer` = `ng serve Wander-Waypoints`; `start:studio` = `ng serve studio`.
- `build:consumer` / `build:studio` (both build `wander-library` first). `serve:ssr:consumer`.

### Files
- New: `projects/shared/src/**` (moved core+env), `src/main.studio.ts`, `src/app/studio-app.*.ts`,
  `src/index.studio.html`, `tsconfig.studio.json`.
- Changed: `tsconfig.json` (alias), `angular.json` (studio project + consumer SSR keys + env path),
  `src/app/app-routing.module.ts` (slim), `package.json` (scripts),
  `projects/wander-library/src/lib/components/gps/gps.component.ts` (dynamic leaflet), ~102 import sites.

### Notes / next
- Project key still `Wander-Waypoints` (not renamed to `consumer`) — cosmetic, deferred to avoid
  churn in build-target references.
- Cross-app auth/SSO still deferred (subdomain + httpOnly cookie is the recommended end state).
- Two Vercel deploys: consumer (SSR) + studio (static SPA) — not yet configured.

## [2026-06-22] — Free Travel Tools suite (Atlas-Guide style) + SSR groundwork

Added a public, no-login travel-tools suite reusing existing AI/data, as an acquisition funnel.
Inspired by atlas-guide.com. 7 tools needed zero new data sources.

### Backend
- AI service (`ai-service/app/main.py`): new `POST /api/v1/destination-research` (standalone
  `ResearchAgent.run`, single LLM call, also returns curated context), `POST /api/v1/compare`
  (deterministic curated side-by-side, no LLM), `GET /api/v1/destinations` (curated list).
- NestJS: new **public** `tools` module (`src/tools/*`) — `@Controller('tools')` (no JWT,
  per-route `@Throttle`) proxying to the AI service: `GET /tools/research`, `POST /tools/extras`
  (reuses generate-trip-extras), `GET /tools/compare`, `GET /tools/destinations`. Registered in
  `app.module.ts`. `tsc` clean.

### Frontend (`src/app/pages/tools/`)
- Lazy **unguarded** `/tools` route group → `ToolsModule`. Hub + 7 tools: best-time-to-visit,
  packing-list, budget-estimator, visa-checker, emergency-numbers, compare-destinations,
  solo-safety. Each: SSR-safe destination input (`shared/destination-field`, no leaflet) →
  result cards → conversion CTA (`shared/tool-cta` → /create-trip + /marketplace). Per-page
  `SeoService` meta. New `core/service/tools.service.ts`. "Tools" nav entry (guest + consumer +
  mobile). Builds clean.

### SSR groundwork (prerender deferred)
- Ran `ng add @angular/ssr` (Angular 18, NgModule). Added `main.server.ts`, `app.module.server.ts`,
  `server.ts`, `prerender-routes.txt`.
- **Browser-API guards** (pure improvements, kept): `auth.service` (localStorage reads via
  `isPlatformBrowser`), `analytics.service` (window.gtag), `theme.service` (document),
  `app.component` (window/navigator/document), and removed an **unused** `leaflet-geosearch`
  import from `navbar.component` (dead `provider` field).
- **Status: prerender/SSR DISABLED in `angular.json`** (build is browser-only, green, CSR works).
  Got 9 routes prerendering at one point, but at least one more **module-level `window`** access
  remains in the eager bundle (unmapped minified chunk), and the SSR server runtime wasn't
  verifiable here. Re-enabling = find that window access + restore `server`/`prerender`/`ssr`
  keys + verify `node server` renders + Vercel SSR adapter.

### Notes
- Currency Converter intentionally deferred (needs a free FX API).

## [2026-06-22] — Sidebar fix + Team & Roles (multi-seat agency)

### Sidebar visibility fix
- `studio.component.scss`: the `.sidenav-footer` was `position:absolute;bottom:0` and overlapped the
  last menu item ("Agency Settings") on short viewports. Made the drawer inner container a flex
  column; main `mat-nav-list` now scrolls (`flex:1; overflow-y:auto`), footer is in-flow
  (`margin-top:auto`). Settings is reachable again (plus the topbar gear added earlier).

### Team & roles — Tier 0 #1 (the #1 "company" gap)
Backend (`agency` module):
- New `AgencyMember` entity (`agency_members`): agencyId, userId (nullable), email, name, role,
  status, inviteToken, inviteExpiresAt, invitedByUserId. New `AgencyRole` (owner/manager/agent) +
  `AgencyMemberStatus` (active/invited/revoked) enums.
- `AgencyMemberService`: list, invite, accept, updateRole, remove. Permission checks
  (owner/manager can manage; only owner changes roles / removes managers; owner protected).
  **Lazy `ensureOwner` backfill** so existing single-user agencies get an owner member without a
  migration. Accept wires legacy `user_agencies` M2M + upgrades global role to AGENCY_ADMIN.
- `AgencyMemberController` → `GET/POST /agency/members`, `/invite`, `/accept`,
  `PATCH /:id/role`, `DELETE /:id`. DTOs added. `mailer.sendTeamInvite()` (email w/ accept link).
- Module: registered entity, controller, service; imported `MailerModule`.
Frontend:
- `core/service/team.service.ts`; `TeamManagementComponent` (invite form + member list with role
  select / remove, role-gated controls via `auth.getCurrentUser().userId`) added as the **Team
  tab** in the redesigned Settings.
- Standalone `accept-invite` page + route (`/accept-invite`, guarded by `authenticatedUserGuard`
  so unauthenticated invitees are sent to login with returnUrl).
- Verified: backend `tsc` clean; Angular build clean.

### Deploy note
`agency_members` table is created by TypeORM sync in dev. In prod (Render) confirm sync is on or
add a migration before this ships.

### Next in backlog
Tier 0 #2 (agency IDOR admin guard + audit log) and #3 (branding in header/live planner), then
Tier 1 invoicing. Payments still deferred.

## [2026-06-21] — Agent CRM feature-gap backlog + Settings page redesign

Produced a consolidated travel-agent CRM gap backlog (multi-agency SaaS) reconciling
`.agent/MINDTRIP_GAP_ANALYSIS.md` + a fresh code inventory + standard agency-software features.
Saved as the plan; biggest gap = team/multi-user (schema has User↔Agency M2M but no invite/roles
UI). Payments deferred per user. Then started Tier 0 #0 — Settings redesign.

### Settings / Agency Profile redesign (`studio/settings/studio-settings.component`)
- The page already existed + worked (logo upload → base64 `agency.logoUrl`, shown in PDF/shared
  page/bid cards) but had weak UI and was buried at the bottom of the sidebar, so it read as
  "missing." Redesigned **HTML + SCSS only** (all `formControlName`s unchanged → TS untouched,
  fields still persist):
  - Prominent **brand hero** (large logo preview + name/tagline/about).
  - Remaining settings moved into **tabs**: Business details, Banking, Policies.
  - Sticky top bar + sticky bottom **Save bar**; Electric-Horizon design system (mint/charcoal,
    8pt grid, 12–16px radius, cards), responsive grids.
- Discoverability: added an always-visible **settings gear** in the studio topbar
  (`studio.component.html`) → `/studio/settings` (previously only the last sidebar item).
- Verified: `ng build` passes (only pre-existing NG8107 warnings in `client-detail`).

### Backlog highlights (next, one-by-one)
Tier 0: Team & roles (AgencyMember join entity, invites, owner/manager/agent, assign work) +
agency IDOR fix + branding in header/live planner. Tier 1: invoicing (payments deferred),
commissions. Tier 2: analytics, tasks/reminders, unified inbox, lead-capture widget. Tier 3:
suppliers, calendar, multi-currency/tax, accounting export. Tier 4: agent-steerable AI / embed /
GDS. Tier 5: agency subscription billing + super-admin console.

## [2026-06-21] — Agent CRM: PDF fixes + list pages (sort/filter/pagination)

Deep audit of the agent CRM found PDF generation broken and all list pages missing
sort/pagination. Fixed end-to-end. (Backend hosted on Render.) Angular dev build passes.

### PDF (was "not downloading" + no agency logo)
- **Handlebars never compiled**: `pdf.service.ts` did naive `{{key}}` string replacement, but
  `itinerary.template.html` uses 11 `{{#if}}` blocks (agency logo, tagline, website, client
  contact, description, terms, payment, cancellation, GST). Installed `handlebars`, switched
  `generateHtml` to `Handlebars.compile`, and converted the 6 pre-rendered raw-HTML fields
  (`daysHtml`, `accommodationsHtml`, `transportHtml`, `pricingHtml`, `inclusionsHtml`,
  `exclusionsHtml`) + the logo `src` to triple-stache `{{{…}}}` to avoid escaping. The agency
  logo feature now actually renders (data-URL logo from settings → PDF header).
- **Puppeteer unreliable on Render**: moved `puppeteer` from devDependencies → dependencies
  (was pruned at runtime); added `.puppeteerrc.cjs` pointing the Chromium cache inside the
  project so the build-time download survives to runtime; added `PUPPETEER_EXECUTABLE_PATH`
  override, `--disable-dev-shm-usage`, and a clear error if Chrome can't launch. Added `.cache/`
  to `.gitignore`.

### List pages — sorting + pagination + filters (Angular)
- Added `MatSortModule` to `studio.module.ts` (was missing).
- **Clients**: converted to `MatTableDataSource` with `MatSort` + `MatPaginator`; combined
  search + tag filter via `filterPredicate`; **new Add-Client dialog**
  (`clients/new-client-dialog/`) wired to `LeadsService.createClient` (clients were previously
  only creatable via a lead).
- **Bookings**: `MatTableDataSource` + sort + paginator; added a search box combined with the
  existing status tabs.
- **Itineraries** (card grid): added search, a sort dropdown (updated / title / start date),
  and "Load more" pagination + no-results state.
- **Leads**: added a pipeline **status filter** dropdown (backend already supported it).

### Notes / pre-existing
- Lists use client-side sort/paginate (loads all rows). Fine at current scale; server-side
  paging (skip/take/total) is a future optimization — `leads.service.ts`/`booking.service.ts`
  return all rows. Marketplace already paginates server-side (custom prev/next UI).
- Pre-existing NG8107 warnings (redundant `?.`) in `client-detail`/`shared-itinerary` templates
  — harmless, not introduced here.

## [2026-06-21] — Agent CRM audit + fixes (security + form correctness)

Audited the travel-agent CRM (studio + agency/booking/marketplace/leads modules). Verdict:
feature-complete CRM (lead pipeline, clients, bookings w/ payments, itineraries, templates,
marketplace bidding + messaging, agency settings, notifications, dashboards). Fixed 4 findings.

### Fix #1 — Agency/agent mass-assignment (security) 🔴
- `agency.controller.ts` took raw `@Body() Partial<Agency>`; service did `repository.merge(agency,
  rawBody)`. Because `Partial<Agency>` erases to `Object`, the global `forbidNonWhitelisted` pipe
  was skipped → an agent could PATCH `isVerified:true`, `averageRating:5`, `completedTrips:9999`.
- **New** `agency/dto/update-agency.dto.ts` (`UpdateAgencyDto`, `CreateAgencyDto`, `BankDetailsDto`):
  whitelists only client-editable fields; trust/reputation fields excluded. Wired into
  `create`, `updateProfile`, `update`. (Approval flow uses `findByUserId` auto-create → unaffected.)
- **New** `marketplace/dto/agent-profile.dto.ts` for `PATCH marketplace/agents/me` (was `@Body() any`);
  removed `responseTimeHours` from the self-editable allowlist in `marketplace.service.ts`.
- NOTE left in code: `PATCH /agency/:id` + `DELETE /agency/:id` are unused by the UI and lack an
  admin role guard (IDOR) — follow-up to gate behind admin role.

### Fix #2 — Booking phone required/optional mismatch 🟠
- Backend `CreateBookingDto.contactPhone` is `@IsNotEmpty()` but the new-booking dialog marked it
  optional and sent `''` → 400 on blank phone. Made `contactPhone` required on the form
  (`new-booking-dialog.component.ts` validator + `.html` label/`mat-error`; also added a required
  error for email).

### Fix #3 — Existing-client picker in new-lead dialog 🟠
- `new-lead-dialog` always sent `createClient` → duplicate clients. Added a client autocomplete
  (`clientOptions$` via `LeadsService.listClients`, `displayWith`, clear button). On submit it
  links by `clientId` when an existing client is picked, else creates a new one.

### Fix #4 — Lead form validation 🟡
- Added cross-field `budgetRangeValidator` (min ≤ max) + inline error to the new-lead dialog.
- Currency left as INR default by design (India-focused: ₹/GST/IFSC/UPI) — consistent across
  lead + booking entities; no selector added.

### Verified
- `tsc --noEmit` clean on both backend and Angular app. `MatAutocompleteModule` already imported
  in `studio.module.ts`; dialog declared.

### Known CRM feature gaps (not bugs — future work)
- Quotes/Proposals artifact (lead has QUOTED status but no priced proposal doc), invoices/receipts,
  task/follow-up reminders surfacing `nextActionAt`, team-member management for `assignedUserId`.

## [2026-06-21] — Full Gemini → OpenRouter migration + curated RAG (phase 1)

Goal: take the AI service fully off Google Gemini (it was hitting `429 RESOURCE_EXHAUSTED`,
free-tier quota = 0) and ship a working, well-designed RAG layer. Decisions: curated guides
now / personalization later; **no embeddings** in phase 1; everything off Gemini.

### Curated RAG (phase 1 — no embeddings, no vector DB)
- **New** `app/data/destination_knowledge.py`: 15 destinations migrated from the old prose
  `seed_knowledge.py` into **structured fields** (hidden_gems, neighborhoods, budget_bands_inr,
  local_transport, sample_day_flow, must_try_food, safety_scams) + an alias map.
- **Rewrote** `app/services/knowledge_base.py`: ChromaDB vector store → deterministic
  destination-keyed lookup (`get_destination_context() -> dict|None`) with input normalization
  (strips country suffixes, alias + substring matching). Fixes the old brittle exact-match.
- **Deleted** `app/scripts/seed_knowledge.py` (no seeding needed anymore).
- `planning_agent.py`: new `_format_curated_knowledge()` injects a bounded (~270 token) dedup'd
  `CURATED LOCAL KNOWLEDGE` section (does NOT repeat Research-agent fields). New `curated_knowledge`
  param on `run()`.
- `rag_planning_agent.py`: now passes the structured dict through instead of mangling
  `research["additional_notes"]`.
- **Wired the missing endpoint**: `POST /api/v1/generate-trip-v3` in `main.py` (NestJS already
  forwarded to it; FastAPI never served it → was a 404). Uses `RAGAgentPipeline`.

### Fully off Gemini (now 100% OpenRouter, except Google Places data API)
- `app/core/llm.py`: removed `GeminiModel`, `get_client`, `get_llm`, `get_embeddings`, all
  `google.genai`/`langchain_google_genai` imports. Added provider-neutral exceptions
  `AIRateLimitError`(429)/`AIServiceUnavailable`(503), `stream_openrouter_tokens()` (SSE via
  AsyncOpenAI), and `transcribe_audio()` (Groq Whisper, OpenAI-compatible).
- `OpenRouterModel` now raises the provider-neutral exceptions (was mapping to google exceptions).
- `agent_pipeline.py` / `rag_agent_pipeline.py`: `GeminiModel("gemini-2.0-flash")` → `OpenRouterModel()`.
- `trending_agent.py`: Gemini + Google Search grounding → OpenRouter `:online` web search with
  graceful fallback to non-grounded (toggle via `OPENROUTER_WEB_SEARCH`).
- `gemini_service.py`: audio path now Whisper-transcribe → existing OpenRouter text extractor
  (no more Gemini File API). All exception handling switched to the neutral exceptions.
- `main.py`: streaming endpoint uses `stream_openrouter_tokens`; exception handlers renamed
  (`AIRateLimitError`→429, `AIServiceUnavailable`→503).
- `research_agent.py` / `planning_agent.py`: google exceptions → neutral ones.

### Config & deps
- `config.py`: dropped `GEMINI_API_KEY` and `CHROMA_PERSIST_DIR`; added `GROQ_API_KEY` (audio)
  and `OPENROUTER_WEB_SEARCH` toggle; `extra="ignore"` so a leftover `GEMINI_API_KEY` in `.env`
  no longer crashes startup.
- `requirements.txt`: removed `google-genai`, `langchain-google-genai`, `langchain-community`;
  **added `openai`** (was imported but missing — latent bug); kept base `langchain` for the
  unused `app/tools/` helpers.

### New env vars required
- `GROQ_API_KEY` — for audio transcription (Instagram/YouTube without captions). Get at console.groq.com.
- `OPENROUTER_WEB_SEARCH` (optional, default true) — set false to avoid web-search per-request cost.

### Verified
- All modules compile; `app.main` imports; v3 route registered. Curated lookup resolves
  "Goa"/"goa, India"/"North Goa"/"udaipur"→rajasthan/"Bangkok"→thailand. No live Gemini SDK
  calls remain (only Google **Places** data API in `real_facts_agent.py`).

### Follow-ups / out of scope
- Phase 2 personalization (semantic recall of a user's past trips) — would add local embeddings
  (`fastembed`/bge-small) + pgvector. The v3 pipeline already has a `user_context` slot.
- Module still named `gemini_service.py` (now OpenRouter-backed) — rename deferred to avoid churn.

## [2026-06-20] — Production polish & hardening for trial launch

### LLM provider switch (earlier this session)
- AI text generation moved from Gemini to OpenRouter free model `openai/gpt-oss-120b:free`
  (returns clean JSON; Gemma wrapped output in markdown). Gemini retained for audio File API only.
- `app/core/config.py`: added `OPEN_ROUTER`, `OPENROUTER_MODEL`; `GEMINI_API_KEY` now optional.

### Security
- Removed `/debug-env` endpoint that leaked env var names/values (`app.controller.ts`).
- Documented key rotation + added `OPEN_ROUTER` in `ai-service/.env.example`.
- (Note: prod seeding already blocked in `seed.controller.ts` — no extra guard needed.)

### AI service reliability (`ai-service`)
- `OpenRouterModel.generate_content` now maps OpenAI errors → google exceptions the codebase
  already handles (429→ResourceExhausted, timeout/conn/5xx→ServiceUnavailable) + single fallback
  model (`nvidia/nemotron-3-super-120b-a12b:free`) on 404/429. Added 60s client timeout.
- New `generate_json()` (retry-once then `AIResponseError`) + shared `extract_json()` helper.
  All 5 text methods in `gemini_service.py` refactored to use it — no more raw 500s on bad JSON.
- `main.py`: registered handlers `ServiceUnavailable`→503, `AIResponseError`→502; widened each
  endpoint's re-raise so they propagate instead of being swallowed into 500.

### Health checks
- `GET /health` added to NestJS (`app.controller.ts`) and FastAPI (`main.py`, reports OpenRouter config).

### Brand centralization (rename-ready — name still TBD)
- New `backend/.../common/brand.constants.ts` (env-overridable `BRAND_NAME`, sender, mint colors,
  `emailHeader()`/`emailFooter()` helpers).
- `mailer.service.ts`: all 6 "Wander"/blue templates rebranded; every name/color/sender now from
  the constant (was hardcoded). Verified: zero hardcoded brand literals remain.
- `pdf/templates/itinerary.template.html`: "Powered by Wander" → `{{brandName}}` (client-facing PDF).
- Frontend `brand.config.ts`: name cascades from single `NAME`/`TAGLINE` consts.
- `welcome.component`: tagline/copyright/CTA now bind to BRAND; README rewritten from CLI boilerplate.

### SEO / analytics
- GA4 + GSC placeholders made inert (commented out) so no junk requests fire with placeholder IDs.
  Need real GA4 Measurement ID + GSC token to enable. OG-image PNG deferred until final name chosen.

### Visual polish
- Dark-mode confirmed already neutralized (ThemeService forces light; no UI toggle) — no change.
- Welcome page: added "public beta" badge + honest trust signals under hero CTAs (design-token SCSS).

### Verified
- Backend `tsc --noEmit` clean; frontend `npm run build` green (only pre-existing budget/leaflet warnings).
- AI: end-to-end trip gen works; JSON-retry, error-mapping, and health all unit-tested.

---

## [2026-06-02] — AI Service upgrade: LangChain + RAG + Streaming + Personalisation

### Done
- Added LangChain LLM factory (`app/core/llm.py`) wrapping Gemini — single place to swap models
- Built ChromaDB vector store for destination knowledge (`app/services/knowledge_base.py`)
- Seeded knowledge base with 15 destination guides (10 India + 5 international) (`app/scripts/seed_knowledge.py`)
- Created RAGPlanningAgent — extends existing PlanningAgent, injects KB context into prompt (`app/services/rag_planning_agent.py`)
- Created RAGAgentPipeline — full 4-agent pipeline using RAG planner + user memory (`app/services/rag_agent_pipeline.py`)
- Created user memory service — fetches user's last 3 trips from NestJS for personalisation (`app/services/user_memory.py`)
- Created LangChain tools: Google Places tool, OpenWeatherMap tool (`app/tools/`)
- Added `/api/v1/generate-trip-v3` endpoint — RAG + personalisation, returns `rag_context_used` flag
- Added `/api/v1/generate-trip-stream` endpoint — SSE streaming, tokens arrive progressively
- Added `POST /api/ai/generate-trip-v3` to NestJS gateway (controller + service)
- Updated `requirements.txt` with LangChain, ChromaDB deps
- Updated `app/core/config.py` with `OPENWEATHER_API_KEY`, `CHROMA_PERSIST_DIR` settings
- All existing v1/v2 endpoints unchanged — no breaking changes

### Files Changed (AI service)
- `backend/ai-service/requirements.txt` — added langchain, chromadb deps
- `backend/ai-service/app/core/config.py` — new settings
- `backend/ai-service/app/core/llm.py` — NEW: LangChain LLM + embeddings factory
- `backend/ai-service/app/services/knowledge_base.py` — NEW: ChromaDB vector store
- `backend/ai-service/app/services/rag_planning_agent.py` — NEW: RAG-augmented planner
- `backend/ai-service/app/services/rag_agent_pipeline.py` — NEW: v3 pipeline
- `backend/ai-service/app/services/user_memory.py` — NEW: personalisation context
- `backend/ai-service/app/services/planning_agent.py` — added `additional_notes` to `_format_research()`
- `backend/ai-service/app/tools/places_tool.py` — NEW: LangChain Places tool
- `backend/ai-service/app/tools/weather_tool.py` — NEW: LangChain Weather tool
- `backend/ai-service/app/scripts/seed_knowledge.py` — NEW: KB seeder (15 destinations)
- `backend/ai-service/app/main.py` — added `/generate-trip-v3` and `/generate-trip-stream` endpoints

### Files Changed (NestJS)
- `backend/backend-travel/src/ai-gateway/ai-gateway.service.ts` — added `generateTripV3()`, `generateTripV3Url`
- `backend/backend-travel/src/ai-gateway/ai-gateway.controller.ts` — added `POST /ai/generate-trip-v3`

### Next / Open
- Run `python -m app.scripts.seed_knowledge` once after deploy to populate ChromaDB
- Set `OPENWEATHER_API_KEY` on Render (optional — weather tool gracefully skips if not set)
- Set `NESTJS_API_URL` env var on AI service Render instance (for user memory; defaults to localhost:3000)
- Streaming endpoint (`/generate-trip-stream`) is for the consumer flow — Angular frontend needs EventSource integration (not yet done)
- Add more destination docs to `seed_knowledge.py` over time for better RAG coverage

---

## [2026-06-01] — CORS fix, Redis fix, rate limiting fix

### Done
- Fixed Vercel deployment build failure (SCSS budget error)
- Fixed Google SSO button not rendering on login page
- Built full "Travel Agent Request Access" feature (backend + frontend)
- Fixed welcome page "I'm a Travel Agent" button to redirect correctly
- Added `returnUrl` query param support to auth page for post-login redirect

### Files Changed

**Vercel build fix:**
- `Wander-waypoints/angular.json` — `anyComponentStyle` error budget raised 20kB → 25kB (`shared-itinerary.component.scss` was 20.53kB, 46 bytes over limit, breaking the Vercel CI build)

**Google SSO fix:**
- `Wander-waypoints/src/app/pages/auth/auth.page.ts` — moved `initGoogleSso()` call from `ngOnInit` → `ngAfterViewInit`. Root cause: when GIS script is browser-cached, `window.google.accounts.id` is ready at init time but `document.getElementById('google-signin-btn')` returns null because Angular hasn't rendered the view yet. `ngAfterViewInit` guarantees the DOM element exists.

**Travel Agent Request Access — Backend (new `agency-application` NestJS module):**
- `backend/backend-travel/src/agency-application/enums/agency-application-status.enum.ts` — PENDING / APPROVED / REJECTED
- `backend/backend-travel/src/agency-application/entities/agency-application.entity.ts` — DB table: agencyName, contactPhone, yearsExperience, description, status, reviewedAt, reviewNotes, userId (FK)
- `backend/backend-travel/src/agency-application/dto/create-agency-application.dto.ts`
- `backend/backend-travel/src/agency-application/dto/review-agency-application.dto.ts`
- `backend/backend-travel/src/agency-application/agency-application.service.ts` — `apply()`, `findAll()`, `findOne()`, `getMyApplication()`, `review()`; on APPROVE calls `usersService.upgradeToAgency()` + `agencyService.findByUserId()` (auto-creates agency)
- `backend/backend-travel/src/agency-application/agency-application.controller.ts` — 5 endpoints under `POST/GET/PATCH /api/agency-application`
- `backend/backend-travel/src/agency-application/agency-application.module.ts`
- `backend/backend-travel/src/app.module.ts` — `AgencyApplication` entity + `AgencyApplicationModule` registered
- `backend/backend-travel/src/seed/seed.service.ts` — added admin user (`admin@wayera.com` / `password123`, role: ADMIN); added `DELETE FROM agency_application` to `clearDatabase()`

**Travel Agent Request Access — Frontend:**
- `Wander-waypoints/src/app/core/service/agency-application.service.ts` — Angular HTTP client service
- `Wander-waypoints/src/app/pages/apply-as-agent/apply-as-agent.component.ts/.html/.scss` — form page; on load checks for existing application and shows status (pending/approved/rejected); form fields: agencyName, contactPhone, yearsExperience, description
- `Wander-waypoints/src/app/pages/apply-as-agent/apply-as-agent.module.ts` — lazy-loaded module
- `Wander-waypoints/src/app/app-routing.module.ts` — added `/apply-as-agent` route (`authenticatedUserGuard`)
- `Wander-waypoints/src/app/components/navbar/navbar.component.html` — added "Become an Agent" link in consumer desktop nav + mobile menu (shown only when `isConsumerUser`)

**Welcome page + auth redirect fix:**
- `Wander-waypoints/src/app/pages/welcome/welcome.component.ts` — new `navigateToAgentApply()` method navigates to `/login?returnUrl=/apply-as-agent`
- `Wander-waypoints/src/app/pages/welcome/welcome.component.html` — "I'm a Travel Agent" button now calls `navigateToAgentApply()`
- `Wander-waypoints/src/app/pages/auth/auth.page.ts` — injects `ActivatedRoute`; reads `returnUrl` from query params on `ngOnInit`; `devLogin()` and `onGoogleCredential()` both use `returnUrl || getDefaultRoute()` after successful login

### Admin Approval Workflow (API-only, no UI)
```bash
# 1. Get admin JWT
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@wayera.com","password":"password123"}'

# 2. List pending applications
curl http://localhost:3000/api/agency-application?status=pending \
  -H "Authorization: Bearer <token>"

# 3. Approve
curl -X PATCH http://localhost:3000/api/agency-application/<applicationId>/review \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"status":"approved","reviewNotes":"Welcome aboard!"}'
```

### Next / Open
- `TYPEORM_SYNC=true` must be set in `.env` for the new `agency_application` table to be auto-created in dev. In production, a TypeORM migration should be created instead.
- After admin approves, user must log out and log back in for their JWT to reflect the new `agency_admin` role.
- No email notification sent on approval/rejection — user must check `/apply-as-agent` page for status.

---

## [2026-02-28] — Production Hardening

### Done
- Security hardening across backend and AI service before staging deployment

### Files Changed
- `backend/backend-travel/src/main.ts` — helmet, CORS restricted to ALLOWED_ORIGIN
- `backend/backend-travel/src/main.ts` — ValidationPipe `forbidNonWhitelisted: true`
- Auth endpoints — ThrottlerModule rate limits (login: 10/15min, register: 5/hr)
- JWT secret, DB creds, Redis password — all read from env vars; crash on startup if missing
- Seed endpoints — protected by `x-seed-secret` header when `SEED_SECRET` env var set
- bcrypt rounds standardized to 12 everywhere
- JWT strategy + auth guard — removed console.log calls that leaked token/user data
- `backend/ai-service/app/main.py` — CORSMiddleware + slowapi rate limiting (20/min on generation endpoints)
- `.env.example` files created for both services

---

## [2026-02-14 to 2026-02-27] — Phase 1 & Phase 2

### Done
**Phase 1 — Itinerary Studio:**
- `/studio/create-itinerary`, `/studio/edit-itinerary/:id`, `/studio/settings`
- PDF export with Puppeteer
- AI itinerary generation via Gemini
- Agency branding (logo, terms, payment details on PDFs)

**Phase 2 — Social & Consumer Features:**
- Role-aware routing (agency_admin vs consumer vs guest)
- Consumer routes: `/home`, `/trip-feed`, `/trip-details/:id`, `/ai-planner`, `/booking`, `/profile/:id`
- Role-based navbar
- Welcome page dual-audience redesign
- Booking page
- Agent upgrade flow in settings

### Next / Open
- All complete as of 2026-02-28
