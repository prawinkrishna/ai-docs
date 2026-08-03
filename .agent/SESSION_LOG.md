# Session Log & Next-Steps Tracker

**Purpose:** single source of truth for "what we've done recently / what to do next."
Read this + `CHANGELOG.md` (detailed, dated entries) at the start of each session.
The active implementation plan lives at:
`/Users/prawin/.claude/plans/agile-orbiting-lamport.md` (Trip-creation → "travel companion" redesign).

Last updated: **2026-08-02**

---

## ⏭️ NEXT SESSION — start here (2026-08-02: Phase 1 + Phase 2 v1 both done, next slices remain)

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

### 1. Shareable Itinerary Images (priority carry-over)
Build Instagram-style share images for trips (post + carousel) via Puppeteer.
- Scope locked, plan pending — discuss and plan at session start
- Reference: memory file `feature_shareable_itinerary_images.md`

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
