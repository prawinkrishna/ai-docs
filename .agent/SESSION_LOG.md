# Session Log & Next-Steps Tracker

**Purpose:** single source of truth for "what we've done recently / what to do next."
Read this + `CHANGELOG.md` (detailed, dated entries) at the start of each session.

**Two active plans right now:**
- `/Users/prawin/.claude/plans/so-now-how-we-nifty-torvalds.md` — **itinerary engine rebuild**
  (current focus, see NEXT SESSION section immediately below).
- `/Users/prawin/.claude/plans/agile-orbiting-lamport.md` — Trip-creation → "travel companion"
  redesign (Phase 1 + Phase 2 v1 done, next slices paused — see the 2026-08-02 section further down).

Last updated: **2026-08-04**

---

## ⏭️ NEXT SESSION — start here (2026-08-04: itinerary engine rebuild — ALL 8 PHASES DONE)

**Read `~/.claude/plans/so-now-how-we-nifty-torvalds.md` in full before doing anything else.** It has
the full 8-phase roadmap, all 15 catalogued bugs (B1–B15) with file:line references, and every
locked design decision (input UX, async-generation pattern, cost model) — every phase in that plan
is now code-complete. This section is a pointer to that file, not a replacement for reading it.
**Full per-phase detail lives in `CHANGELOG.md`'s [2026-08-04...] entries (base + 7 "continued"
entries, one per phase) — this section is a compact status pointer, not a replacement for that
either.**

**Status:** Phases 0-8 (all of them) are code-complete — but **still completely uncommitted**, all
on branch `engine-phase1-data-loss` in all three repos (`backend/backend-travel`,
`Wander-waypoints`, `backend/ai-service`). Run `git status` in each to see the full diff. User
previously said "leave it uncommitted" — confirm before committing. **This is the natural point to
ask the user whether to commit, push, and/or open PRs** — there's no more plan work queued behind
it.

**Live verification happened this session, after all** — user ran `backend-travel` against real
local Postgres+Redis and it immediately caught a real bug none of Phases 2-6's typecheck/build/
unit-test passes had: `RedisCacheService` (Phase 4) failed to resolve at Nest bootstrap due to a
circular import between `redis.module.ts` and `redis-cache.service.ts` (both importing from each
other). Fixed by extracting the `REDIS_CLIENT` token into its own `redis-client.token.ts`. This class
of bug is invisible to `tsc`/`nest build`/Jest (they don't do a real DI resolution pass) — only a
live bootstrap catches it. After the fix: registered a throwaway test account, clicked through
`/create-trip` with `ai-service` deliberately down. **Confirmed working end-to-end, zero console
errors**: free-text blur → regex fallback correctly parses trip-type/budget/interests from typed
text into chips; chips don't get re-clobbered by a second blur (the "first extraction seeds it, then
it's yours" design holds); manual chip toggling and the conditional street-food group both work;
full submit → `POST /trip` (201) → `POST /trip/:id/generate` (202) → polling → backend's 120s
ai-service timeout → `generationStatus: 'failed'` → frontend **redirects gracefully** to
trip-details instead of hanging, exactly as designed. **Still not verified**: the actual AI
generation logic (Phases 2/3/5's scheduler/catalog/scoring) — needs `ai-service` running, which
needs `GOOGLE_PLACES_API_KEY`/`OPEN_ROUTER` keys nobody has supplied yet. Ask the user about this
before assuming Phase 7 work can trust that layer beyond its unit tests.

Phase 5 also ships **off by default** (`SCORING_V2=false`), so it carries zero live-behavior risk
until someone deliberately flips it.

**Phase 0/1** (prior session): transactional itinerary persistence, async `POST /trip/:id/generate`,
destination-key normalization (fixed tripled Google Places spend), dry-run preload script,
event capture, data-confidence indicator.

**Phase 2** (`backend/ai-service`, pure Python): real Google-hours parser (`opening_hours.py`,
B6/B7); date-aware `build_skeleton()` (a Monday-closed museum is never scheduled on a Monday);
k-means day clustering; overflow-and-reinsert instead of drop (B8); deterministic `weather_sensitive`
in 3 places (scheduler + full-LLM fallback + `gemini_service.py`'s chat-edit path — a Phase-1 gap
found along the way); new `budget.py` deterministic cost engine (B5). 12 pytest tests.

**Phase 3** (`backend/backend-travel`, knowledge layer): `Place` promoted with `googlePlaceId`
(partial-unique-indexed), `geoDestinationId`, `subCategory`, `reviewCount`, `priceLevel`,
`businessStatus`, `openingHoursJson`, `fieldFetchedAt`, `source`; B9 fixed (stopped stripping
`place_id` before write, now upserts the catalog, deduped by id); new `PlaceFreshnessCron`
(per-field TTLs, narrow Details field-mask); B11 fixed (`geocodePlaceName()` was Photon-uncached
despite its docstring, now catalog → Redis → Photon); new idempotent backfill endpoint for old
cache blobs. `priceLevel` column added but deliberately left unpopulated (SKU-tier cost risk,
flagged not guessed). 15 test cases.

**Phase 4** (`backend/backend-travel`, drive Google spend to ~0): new `RedisCacheService`
(`getOrSet<T>`, generic fail-open, in the `@Global()` RedisModule); new route-leg cache
(`route_leg_cache` table + Redis 90d TTL) — `calculateDayRoute()` now returns **zero Directions
calls** when every leg of a day is already known, only calling Google when ≥1 leg misses, then
backfilling; B12 fixed (autocomplete session tokens) **but found `PlaceSearchService`'s Google
autocomplete methods have zero live callers today** — fix is correct and ready for whenever that UI
gets built, isn't saving money yet; fixed the destination-weather **memory leak** in both
`destination.service.ts` and `weather.service.ts` (unbounded process-lifetime Maps → Redis) —
**correcting the plan itself**, which assumed these were duplicate implementations; they're not
(different data shapes, different callers, both live), so nothing was deleted/merged, just the leak.
**Phase 4.5 (paid LLM + structured-output mode) deliberately left untouched** — real billing
decision + response_format isn't guaranteed to work on the current free model; flagged for the user
like `priceLevel` was, not guessed at. 7 test cases.

**Phase 5** (real scoring, mostly `backend/ai-service`): new `app/services/place_scoring.py` —
bayesian rating (20-vote prior toward pool mean, kills the 5.0★/3-review trap) + interest match +
budget fit + `open_on_any_trip_day()` hard gate + greedy MMR selection with per-category caps.
Wired behind `use_scoring_v2` / env var `SCORING_V2` (default `False`) — the old flat-popularity
path is untouched and still the default, per the plan's own risk mitigation (this is the only phase
with subjective-quality regression risk). Also closed a real gap: `INTEREST_TO_CATEGORIES` was
missing `nightlife` and `mountains & scenic viewpoints` even though both exist as selectable interest
chips — `mountains` now maps to existing categories (`viewpoint`, `park`); `nightlife` needed a real
new 10th `CATEGORY_QUERIES` sub-query (`bar`) in `places-cache.service.ts`, a small bounded cost
increase (+$0.035/new destination) the plan itself already priced, unlike the open-ended paid-LLM/
priceLevel decisions deferred earlier — so this one shipped. 9 new pytest tests (21 total in
`ai-service` now).

**Phase 6** (input layer, mostly `Wander-waypoints`): `/create-trip`'s existing free-text box now
extracts editable trip-type/budget/pace/interests/diet/street-food chips on blur (1 cheap LLM call,
`extractTripIntent` — already built and live, previously unreachable outside the dead plan-trip
page), with a 3-parser regex fallback (ported from plan-trip) on timeout/error. New
`create-trip-chips.config.ts` — deliberately **not** moved to `projects/shared/` per the plan's
literal instruction, since Studio is paused and nothing else needs it (would've been speculative
reuse). `trip_type` threaded end-to-end (`AgentPipelineRequest` → `agent_pipeline.py` →
`planning_agent.py`, one prompt line) — the one real "extracted but dropped" bug; **`party_size`
doesn't exist anywhere in any of the 3 repos** (confirmed via research), so the plan's other claim
was stale and nothing was invented to match it. Deleted `pages/plan-trip/` (~950 lines) after
confirming zero references. Build/typecheck clean; **found local Postgres+Redis are actually
running** (see the ⚠️ note above) but didn't provision a `.env`/test account without asking first —
only a backend-less `ng serve` smoke test was done (app boots clean, route guard intact, new chip UI
not yet visually seen).

**Phase 7** (evaluation gate, mostly `backend/ai-service`): new
`tests/test_scheduler_golden.py` — 20 destination fixtures × 3 paces × 2 budgets (125 parametrized
cases) asserting the scheduler's core invariants. **Found and fixed 2 real bugs no prior unit test
caught**: (1) `clock` kept the travel-time advance toward a place even after rejecting it as closed,
corrupting the rest of that day's schedule — fixed by only committing the advance once a place is
accepted; (2) a busy "packed" day could fill every minute with sightseeing and leave no room for
dinner — fixed by reserving dinner's slot proactively while packing, not reacting after the fact.
Also fixed a day-end overrun (a force-inserted dinner could end past `DAY_END_MIN`) and the
positional-merge fragility the plan named (`dec_activities[i]` → a stable `activity_id` the LLM
echoes back). **Flight-number hallucination liability fixed across all 3 repos** — prompts no
longer ask for a specific flight/train number, `sanitize_journey_leg()` strips one if the model
emits one anyway and stamps `is_estimate: true`, and the frontend shows an explicit "⚠️ Estimated —
verify before you book" caveat instead of the old fabricated flight tag. 146 total ai-service tests
passing (up from 21).

**Phase 8** (adapt, `backend/backend-travel`): the daily-brief weather nudge upgraded from generic
"might not be ideal" text to a concrete suggestion — new `PlaceService.findIndoorSwap()` finds the
nearest open indoor catalog place matching the traveler's saved interests, zero LLM/Google calls.
New `POST /trip/:id/reflow-day` applies that same swap logic to every weather-sensitive stop on a
given day in one deterministic call. Both needed `GeoDestinationModule` added to `TripModule`'s and
`DailyBriefModule`'s imports (`GeoDestinationService` isn't `@Global()`).

**Live-verified this pass too** (after the RedisCacheService lesson): booted `backend-travel` myself
against a throwaway local Postgres DB + generated secrets (never touched the real `.env`) purely to
confirm the new Phase 7/8 DI wiring resolves — `"Nest application successfully started"`, clean.
Database/secrets discarded immediately after.

**Start here next:** the plan itself is done, so next steps are about *using* what's built, not
building more. In order of likely priority: (1) resolve the live-AI-verification question — Phases
2/3/5's actual scheduler/catalog/scoring logic has never run against real Google Places/OpenRouter
responses, only unit tests; (2) decide on committing/pushing/PRs now that nothing's queued behind
this work; (3) revisit Phase 4.5 (paid-LLM switch) with the user directly once there's a live
OpenRouter session to test `response_format` safely; (4) decide whether to flip `SCORING_V2` on
after validating it against the golden-file suite with real data.

**Also fix next session (small, unrelated to the engine work — found in a quick SEO check right
before pausing):** `wayera.in` is live but every canonical URL, `og:url`/`og:image`,
`twitter:image`, every `sitemap.xml` `<loc>`, and `robots.txt`'s `Sitemap:` directive still point
at the old `wander-waypoints-u8ct.vercel.app` domain — confirmed via `curl https://wayera.in/`.
This actively hurts indexing (canonical tags pointing off-domain tell Google the "real" page lives
elsewhere) and breaks social-share previews. Root cause is the same one flagged earlier in the
[2026-08-03] rebrand entry: `domain`/`url` in `Wander-waypoints/projects/shared/src/core/brand.config.ts:30-31`
never got updated to `wayera.in`. Fix = update those two lines, then regenerate
`Wander-waypoints/src/robots.txt` and `src/sitemap.xml`'s hardcoded `<loc>`/`Sitemap:` values to
match (both files have their own "update when custom domain is purchased" comments already).
Secondary, lower-priority gap: `sitemap.xml` only lists 9 static routes, no dynamic
`trip-details/:id` or destination-guide pages — fine to defer per its own in-file comment.

---

## 2026-08-02: Trip-companion redesign — Phase 1 + Phase 2 v1 both done, next slices remain

**Phase 1 (narrated reveal) — done + browser-verified.** See `CHANGELOG.md` [2026-08-02] "Narrated
day-by-day reveal" for detail (tested via `/trip-details/:id?reveal=1`, all 22 stops, day
transitions, map fly-to, skip/finish, zero console errors).

**Phase 2 v1 (Daily Brief + weather-adapt "Reflow my day") — done + browser-verified.** See
`CHANGELOG.md` [2026-08-02] "Phase 2 v1" for full detail. New `daily-brief` module (cron job),
`notification.data` field, navbar "Reflow my day" action, `ai-trip-chat`'s new `autoSendMessage`
input. **Caught and fixed a real timezone bug** (UTC-vs-local "today" in the cron — silently wrong
for the first ~5.5 hours of every IST morning) and **a real ViewChild/setTimeout race** (auto-send
silently no-op'd; fixed by moving the auto-send into the child component's own `ngOnChanges`).
Verified end-to-end with Playwright, using a mocked adverse forecast (real Goa weather today was
partly-cloudy) — disclosed in the changelog. All test scaffolding removed, demo trip data restored.

**Not yet tested:** a live weather-adapt with a *real* adverse forecast (only mocked so far); the
actual AI response to a reflow request always fails locally — same pre-existing `OPEN_ROUTER`-key
gap as generation, not a bug in this feature.

**Start here:** the plan's "next slices after v1" — booking/ticket reminders ahead of time-sensitive
stops, and proximity nudges. Same pattern as Daily Brief (event-triggered, reuses existing data).

---

## 🗄️ 2026-07-28: Trip-companion redesign (Phase 1 foundation)

**Big picture:** we're mid-way through the approved plan at
`~/.claude/plans/agile-orbiting-lamport.md` — reframing trip creation from an "itinerary
generator" into a **"travel companion that knows your trip."** North star = a **proactive in-trip
companion** (weather-triggered "it's raining, swap this outdoor stop" adapt). See `CHANGELOG.md`
[2026-07-28] for full detail, and memory `feature_trip_companion_redesign.md`.

### ✅ Done this session (Phase 1 — in the working tree, NOT committed)
- Auth error-alert redesign (`auth.page.scss`) — left-accent-bar style, verified in browser.
- **`weatherSensitive` stop tagging** end-to-end (ai-service both prompt paths + `schemas.py`;
  `TripPlace` entity/DTO/service; migration `1785200000000`; frontend `saveItineraryPlaces` map).
- **Natural-language comprehension**: free-text box → `special_requests` → single generation call
  (no regex, no extra AI call). Chain was already wired; completed the UI link.
- **One-line entry redesign**: `create-trip.component.*` fully rewritten — "Where to?" screen,
  `tripTiming` getter infers past/ongoing/future from dates (no mode toggle), toggles, import link.
  Deleted `create-trip/config|models|animations`. Removed `plan-trip` route + `PlanTripComponent`/
  `PlanMarkdownPipe` from `app-routing.module.ts` + `app.module.ts`. **tsc-clean, browser-verified.**

### ⏭️ Resume here — remaining plan work
1. ✅ **Task #4 — narrated day-by-day reveal** — done and browser-verified 2026-08-02, see that
   entry above. Phase 1 is complete.
2. **Phase 2 — the proactive companion** (the north star, now unblocked): Daily Brief + weather
   adapt. Reuse the existing weather integration (destination guides), the notification feed, and
   the `modify-trip` endpoint (scoped to one day + weather context for "Reflow my day").

### ⚠️ Must-know caveats for next session
- **Nothing is committed.** All work sits in the working tree across the **3 nested repos**
  (`Wander-waypoints`, `backend/backend-travel`, `backend/ai-service`), each on `develop`, each
  with *other* pre-existing uncommitted WIP (ai-service pipeline consolidation, ai-gateway V2/V3
  removal, `/for-business` page). Reconcile carefully.
- **`src/app/pages/plan-trip/` still on disk** — it's now unreachable dead code (route + module
  declarations already removed) but was left because it had pre-existing WIP. Delete it once that
  WIP is reconciled. `extract-trip-intent` endpoint left as a one-release rollback net.
- **Dev/verify tips:** `/create-trip` is auth-guarded → use the login page's **"Consumer (Mike)"**
  quick-login button. `timeout` binary is absent on this Mac; `npx tsc` fails (127) — typecheck via
  `node node_modules/typescript/bin/tsc --noEmit -p tsconfig.app.json` from `Wander-waypoints/`.
- **Handy discovery:** `special_requests` is already plumbed end-to-end (ai.service → gateway →
  `AgentPipelineRequest` → planning-agent, both prompt paths) — don't rebuild it.

---

## 🗄️ Older next-steps (from 2026-07-09 — historical, lower priority)

### 1. ✅ RESOLVED — Shareable Itinerary Images (2026-08-07)
Built: "Download for Instagram" button on trip-details generates a 1080x1080 cover card + per-day
carousel (Puppeteer, reusing pdf.service.ts's pipeline) with owner/non-owner attribution. Also fixed
a pre-existing gap where `nest-cli.json` never copied `.html` templates to `dist/` (affected the PDF
feature too). **Not yet browser-click-tested this session** — see `.agent/CHANGELOG.md` [2026-08-07]
for the full verification checklist to run next session. Plan: `~/.claude/plans/rippling-plotting-muffin.md`.

### 2. Merge PRs then verify in browser
Three PRs raised this session, all targeting `develop`:
- Frontend: https://github.com/prawinkrishna/Wander-waypoints/pull/26
- Backend: https://github.com/prawinkrishna/backend-travel/pull/24
- AI Service: https://github.com/prawinkrishna/ai-service/pull/6

After merging: restart dev server (`ng build wander-library` first, then `npm run start`) and verify:
- New profile design at `/profile`
- Add Activity dialog (Quick Stop mode + Full Details)
- Trip details nav tabs scroll correctly

### 3. Professional email via Resend
OTPs generate but don't send in dev (MAIL_USER/MAIL_PASSWORD empty in `.env`).
Blocked on wayera.com DNS setup — do this once domain is configured.

### 4. `useAI` not sent from create-trip wizard (minor)
Added to entity + DTO but `create-trip.component.ts` `generateWithAI()` and `logPastTrip()` don't pass `useAI` in the payload yet. Fix: add `useAI: true` in AI mode call, `useAI: false` in manual/log mode call.

---

## ✅ Completed in recent sessions (newest first)

### Profile redesign + Add Activity dialog + bug fixes — DONE (2026-07-09)
- **lib-profile full redesign** — cover banner, 4-stat row, interest chips (from travelPreferences), style pills (companions/pace/diet/budget) with ✏️ inline editor that calls UserService.updateProfile, AI vs Logged trip card grid, Trips/Map/Saved tabs with empty states
- **UserProfileComponent** — merges homeCity + travelPreferences from localStorage for own profile; handles stylePrefsChanged + addInterestClicked
- **Dead `pages/profile/`** — deleted (no route ever pointed to it; route uses UserProfileComponent → lib-profile)
- **Add Activity dialog redesign** — Quick Stop mode (default): emoji type chip + place + time presets (🕓 Now/04:00/05:00/07:00/08:00/09:00/Custom). Full Details: start+end time (auto-calculates duration), hotel date pickers, travel time quick-pick chips. Dropdown bug fixed (`{emitEvent:false}`)
- **Trip details nav tabs** — Overview/Journey/Day N/Comments were redirecting home. Fixed: `<a href="#...">` → `<button (click)="scrollToSection()">`
- **SSR auth fix** — `initGoogleSso()` guarded by `isPlatformBrowser` — no more `window is not defined` in Node.js
- **PRs raised** — all on `develop` branches, test checklists in each PR description
- **wander-library rebuilt** — `ng build wander-library` run successfully after profile changes

### Personalized trip planning — DONE (2026-07-04)
- **Skippable 5-screen post-signup onboarding** (`/onboarding`, chips/cards, "Skip for now" always
  visible; skip still sets `onboardingCompleted` so users are never nagged twice). Screens: home city
  → interests → pace+budget → diet+street food → companions. Editable via Settings → Travel
  Preferences (`/onboarding?edit=1`).
- **Preference model:** `homeCity` = first-class User column (queryable later for weather/airports/
  weekend trips); rest in `travelPreferences` simple-json — `interests` as stable IDs
  (`["FOOD","BEACH"]`, catalog in `pages/onboarding/interests.config.ts`), `pace?`, `budgetLevel?`,
  `diet?`, `streetFoodPreference?` (love/sometimes/avoid), `usualCompanions?`.
- **Server-side AI personalization (key design):** `ai-gateway.service.ts` `enrichWithUserPrefs()`
  runs before EVERY AI forward (v1/v2/v3/modify-trip) — maps interest IDs→prompt phrases, fills
  budget/style if missing (explicit wizard choice always wins), injects `dietary_preference` /
  `street_food_preference` / `home_city`. Fail-open; logs `[personalize]`.
- FastAPI: schemas + pipelines thread the fields; `planning_agent.py` gets a personalization block
  + strict DIETARY rule; modify-trip chat respects diet too. Wizard prefills origin/tripType/budget/
  style from profile (defaults only, never overwrites).
- New consumer signups (OTP verify or brand-new Google account, via `isNewUser` flag) route to
  `/onboarding`; existing users unaffected. Verified: builds clean, live API round-trip on :3001,
  gateway `[personalize]` log proven. **Not yet done: browser click-through of onboarding + a live
  LLM generation (no OPEN_ROUTER key locally).**

### Unified trip creation + past-trip transport — DONE (2026-06-30)
- **One creation flow:** navbar "Plan a Trip" + profile "New Trip" now → `/create-trip`; `/plan`
  (chat planner) retired to a redirect; mode screen = 3 cards (Plan with AI / Log a Past Trip /
  Import from a link). `PlanTripComponent` + `CreateTripDialogComponent` left dormant.
- **Past-trip transport:** transport step shows in manual mode too ("How did you travel?", past-tense
  copy, no "AI Decides" card); saved via `gettingThere`/`gettingBack` + NEW `localTransport`
  simple-json column on Trip; trip-details Journey section shows "Getting around" chips.

### Log a Past Trip + email/password auth + OTP verify — DONE (2026-06-29)
- **Log a Past Trip:** create-trip wizard got an AI/manual mode picker; manual mode skips
  budget/style steps, allows past dates, "Log Trip" submit; AddPlaceDialog got a "Type Manually"
  entry mode (name/address/notes + duration) alongside map search.
- **Auth:** login page now has email+password login/register forms (Google SSO kept); email
  verification switched from 24h link to **6-digit OTP** (Redis `email-otp:{userId}`, 10-min TTL,
  3-attempt lockout, 60s resend cooldown) with auto-login on success.
- ⚠️ Local `.env` has empty `MAIL_USER`/`MAIL_PASSWORD` — OTPs generate but emails don't send in
  dev (fish the OTP out of Redis or logs). Professional sending = pending Resend task.

### Goa discoverability + Goa demo trip in seedAll — DONE (2026-06-28)
- **Resolved the open Goa-discoverability decision** → chose option 1 (surface India's regions in
  browse). `findPublished(region?, includeChildren=false)` + `GET /destinations?includeChildren=true`;
  browse page calls `list(region, true)` so Goa/Kerala/Rajasthan/Himalayas appear as cards (with a
  `kindLabel` State/Region badge) and route via `d.path` to `/destinations/asia/india/goa`. Home left
  top-level (India featured). **Folded the Goa demo trip into `seedAll()`** (injected `GoaSeedService`,
  call `seedGoaTrip()` at the end) so it survives a full re-seed. Verified live on `:3000` + builds
  green. Files: `destination.{service,controller}.ts`, `seed/seed.service.ts`, shared
  `destination.service.ts`, `destinations/index/*`.

### Featured traveler itineraries on destination pages — DONE (2026-06-28)
- The detail page's `#sec-trips` already matched public trips to a destination by name+aliases (`findTripsForDestination`). Enhanced it: **top 5**, recent order (ranking seam left for a future likes sort), `stopCount` via `loadRelationCountAndMap`, and a compact **horizontal snap carousel** (`.itin-rail`) with cover image (gradient fallback) + days + author + stops, linking to `/trip-details/:id`. Generic to every destination. Removed dead sidebar CSS to stay under the SCSS error budget. Files: `destination.service.ts`, `destination-detail.component.{ts,html,scss}`.

### India destination guide — extended schema + live data + reusable template — DONE (2026-06-28)
- **Extended the `Destination` schema** with 9 new blocks (entity + DTOs + frontend interface + detail render + admin editor): `highlights`, `gettingThere`, `money`, `health`, `festivals`, `scams`, `faq`, `affiliates`, `geo` (+ `cities[].lat/lng`). DTOs MUST list new fields (`forbidNonWhitelisted` strips unknown ones).
- **Live data (keyless, fail-silent):** Open-Meteo weather proxy `GET /api/destinations/weather?lat&lng` (current + 12-month climate, cached like country-facts); Leaflet+OSM interactive map (browser-only dynamic `import('leaflet')`, ViewChild **setter** inits it when the `*ngIf` map div appears — NOT ngAfterViewInit/subscribe, those run too early).
- **SEO:** `SeoService.setFaqStructuredData()` adds FAQPage JSON-LD; TouristDestination enriched with `geo`.
- **Content:** `seed/destination-india.seed.ts` — India country + children Rajasthan / Kerala / Goa / Himalayas & Ladakh, all blocks. Wired into `seed.service.ts` `seedDestinations()`.
- **Reusable template:** `seed/destination-template.seed.ts` (annotated blank) + `docs/DESTINATION_GUIDE_FORMAT.md` (full schema ref). To add a destination: copy template, fill, register in seed.service — OR use admin `/admin/destinations/new`.
- **Caveats learned this session:**
  - App loads classic **Material Icons** (`index.html` `family=Material+Icons`), NOT Material Symbols → only use classic icon ligature names or they render as raw text.
  - Country-facts `flag` is a **flagcdn URL** → must render as `<img>` (was a latent `<span>{{url}}</span>` bug, now fixed in detail page).
  - `POST /api/seed` wipes the whole DB; **demo trips (Goa/Amsterdam) are separate endpoints** (`/api/seed/goa`, `/api/seed/amsterdam`) and must be re-run after every full seed, else they vanish from the Discover feed.
- Backend `tsc` clean; frontend `ng build` green (browser + SSR). Verified live against `:3000`.

### Destinations feature + atlas-style home + admin authoring — DONE (trip-details pending)
- New backend `destination` module (entity + public/admin endpoints + trips-by-destination + seed
  Japan/Goa). Consumer: **home is now default** (`/`→`/home`), atlas-style home (Atlas grid +
  Toolkit + Travel Wall), and a `destinations` module (index/region/detail with quick-facts,
  ratings, jump-nav, cities, culture, **"Trips planned here"**, SEO + `TouristDestination` JSON-LD).
  Studio: ADMIN-only `/admin/destinations` CRUD (`adminGuard`). `authGuard` now SSR-safe.
- **Remaining from this pass:** restructure `pages/trip-details/*` (not yet done).
- Consumer + studio + backend all build green; SSR verified (no window errors). Per-destination SEO
  needs the backend running (on-demand SSR fetches live data).

### Frontend split (consumer SSR + studio SPA) — DONE; SSR now working
- One source tree, **two build targets** in `angular.json`: `Wander-Waypoints` (consumer, **SSR ON**)
  and `studio` (agent CRM, SPA). Chosen over physically moving studio because `shared.module` mixes
  consumer + shared components (lower risk). Auth/SSO across the two **deferred** (both localStorage).
- Shared layer extracted to `projects/shared/src/**` (core + environments), alias `@shared/*`.
- Studio target: `src/main.studio.ts` + `StudioAppModule`/routing + `index.studio.html` (noindex);
  StudioModule stays at `/studio` so shared `getDefaultRoute()` works. Lean 553 KB bundle.
- **SSR blocker fixed:** `GpsComponent` no longer imports leaflet at module-eval — type-only import +
  browser-only `await import('leaflet')`. Consumer initial bundle 1.83→1.63 MB. `node server` renders
  `/`, `/welcome`, `/tools/*` (HTTP 200, hydration markers, no `window` errors).
- Scripts: `start:consumer`/`start:studio`, `build:consumer`/`build:studio`, `serve:ssr:consumer`.
- **Deferred:** build-time prerender of `/tools/*` (their on-init HTTP times out without a backend —
  guard with `isPlatformBrowser`+TransferState later); rename project key to `consumer`; cross-app SSO.

### Travel Tools suite (Atlas-Guide style) — DONE (CSR), SSR deferred
- Public, no-login `/tools` hub + 7 tools: best-time-to-visit, packing-list, budget-estimator,
  visa-checker, emergency-numbers, compare-destinations, solo-safety.
- Backend: AI endpoints `POST /api/v1/destination-research`, `POST /api/v1/compare`,
  `GET /api/v1/destinations`; public NestJS `tools` module (`src/tools/*`, no JWT, throttled)
  proxying them + reusing `generate-trip-extras`.
- Frontend: `ToolsModule` (lazy, unguarded), `core/service/tools.service.ts`, SSR-safe
  destination input, conversion CTAs → `/create-trip` + `/marketplace`, SEO meta per page,
  "Tools" nav entry. Build green.

### Team & Roles (multi-seat agency) — DONE
- `AgencyMember` entity + `AgencyRole` (owner/manager/agent) + status; service with
  invite/accept/role/remove + permission checks + lazy owner backfill; public-ish controller
  `/api/agency/members`; `mailer.sendTeamInvite`. Frontend: `team.service`, Team tab in Settings,
  standalone `/accept-invite` page (guarded). Build + tsc green.

### Settings redesign + nav fixes — DONE
- Redesigned `studio/settings` (brand hero + tabs: Team/Business/Banking/Policies, sticky save).
- Fixed sidebar so "Agency Settings" is reachable (footer was absolute-overlapping; now flex
  column + scroll). Added always-visible settings gear in studio topbar.

### Agent CRM list pages — DONE
- Sort + pagination + filters on Clients (+ Add-Client dialog), Bookings (search), Itineraries
  (search + sort + load-more), Leads (status filter). Added `MatSortModule`.

### Agent CRM correctness/security fixes — DONE
- Agency mass-assignment closed via `UpdateAgencyDto`/`CreateAgencyDto` + marketplace agent-profile
  DTO (trust fields no longer client-settable). Booking phone required mismatch fixed.
  Lead budget min≤max validation. Existing-client picker on new-lead.

### PDF generation — DONE
- Handlebars now actually compiles the itinerary template (logo + all `{{#if}}` conditionals work;
  raw-HTML fields use `{{{ }}}`). Puppeteer made Render-reliable: moved to `dependencies`,
  `.puppeteerrc.cjs` in-project cache, `postinstall: puppeteer browsers install chrome`,
  `PUPPETEER_EXECUTABLE_PATH` override. Local 500 was the empty project cache — fixed by the
  install. End-to-end render verified locally (105KB PDF, 0 leftover handlebars tokens).

### Full Gemini → OpenRouter migration + curated RAG (phase 1) — DONE
- Service fully off Gemini (only Google **Places** data API remains). `OpenRouterModel`, streaming,
  Groq Whisper audio, trending `:online`. Curated RAG = deterministic destination-keyed lookup over
  15 destinations (`ai-service/app/data/destination_knowledge.py`); `generate-trip-v3` wired.

---

## ⏭️ NEXT STEPS (priority order)

- **Verify onboarding in the browser** (from 2026-07-04 session): register fresh account → OTP →
  `/onboarding` 5 screens → finish/skip → wizard prefill; also one live AI generation with a
  vegetarian profile once an `OPEN_ROUTER` key is available (check restaurant picks respect diet).
- **Professional email (Resend)**: wire Resend so OTPs send from `noreply@wayera.com` —
  blocked on owning wayera.com + DNS (SPF/DKIM/DMARC). Then remove the empty-MAIL-creds dev caveat.
- **Shareable Itinerary Images** (carried over): Instagram-style share images (post + carousel)
  via Puppeteer. Scope locked, plan pending.
- **Future idea logged**: trending places from social (YouTube-first MVP) — see memory
  `feature_trending_places_social`.
- ✅ **RESOLVED — Goa discoverability** (2026-06-28): chose option (a) surface India's regions in
  browse (`?includeChildren=true`); Goa demo trip folded into `seedAll()`. See Completed section.
  Future seam: real trip likes to power a popularity-based "top" sort (in `findTripsForDestination`).
0. ✅ **DONE — frontend split + consumer SSR + `/tools/*` prerender (SSG)** (see Completed section).
   Follow-ups that remain:
   - **Two Vercel deploys**: consumer (SSR — Angular SSR/Vercel output) + studio (static SPA);
     wire domains. Then revisit **cross-app SSO** (subdomain + httpOnly cookie is the recommended
     end state; today both apps use per-origin localStorage).
   - Optional: rename project key `Wander-Waypoints` → `consumer` (cosmetic).
1. ✅ **DONE — Currency Converter** (8th tool) — built at `/tools/currency-converter` (Frankfurter.app
   ECB rates). See CHANGELOG [2026-06-27].
3. **CRM backlog Tier 0 leftovers**: ✅ agency `PATCH/DELETE /agency/:id` IDOR → now gated behind
   `RolesGuard` + `@Roles('admin')` (2026-06-28). Remaining: audit log; surface agency logo in studio
   header / live planner (white-label).
4. **CRM Tier 1+**: Invoicing & receipts (reuse pdf.service + Handlebars); commission tracking.
   (Payments/Razorpay explicitly **deferred** by user.)
5. **CRM Tier 2+**: analytics dashboard (currently a shell), tasks/follow-up reminders
   (`Lead.nextActionAt` + `@nestjs/schedule`), unified inbox/WhatsApp, lead-capture widget.
6. Later: suppliers/vendors, calendar, multi-currency/tax, accounting export; agency subscription
   billing + super-admin console (multi-agency SaaS layer).

---

## ⚠️ Known issues / must-verify before/at deploy
- **SSR is ON for the consumer** (`Wander-Waypoints` target) — verified rendering locally via
  `node dist/wander-waypoints/server/server.mjs`. The 8 `/tools/*` routes are **prerendered (SSG)**;
  everything else is on-demand SSR. Studio (`studio` target) is a static SPA.
- **`agency_members` table**: created by TypeORM sync in dev. Confirm sync ON in prod (Render) or
  add a migration before Team & Roles ships.
- **New columns from June/July sessions** (same sync/migration caveat as above):
  `user.homeCity`, `user.travelPreferences`, `trip.localTransport`.
- **New env vars**: `GROQ_API_KEY` (audio transcription), `FRONTEND_URL` + `MAIL_*` (team invite +
  other emails). `OPEN_ROUTER` required. Gemini key no longer needed.
- **Render PDF**: needs the Puppeteer postinstall to download Chrome at build; or set
  `PUPPETEER_EXECUTABLE_PATH`.
- Pre-existing harmless NG8107 template warnings in `client-detail`/`shared-itinerary`/`itinerary-timeline`.

---

## Key reference docs
- `docs/RUN_AND_BUILD.md` — how to run/build everything (two frontend apps + SSR, backend, AI).
- `CHANGELOG.md` — detailed dated entries (this session has ~6 entries).
- `.agent/MINDTRIP_GAP_ANALYSIS.md` — competitor/feature gap matrix (some rows now stale).
- `.agent/PROJECT_CONTEXT.md` — overall project status/roadmap.
- Plan file (above) — the prioritized CRM + Tools + SSR plan.
