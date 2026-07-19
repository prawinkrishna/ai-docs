# Frontend Split Plan — Consumer app + Agent-CRM app (Angular monorepo)

**Status:** ✅ EXECUTED 2026-06-22 — but via a lower-risk variant than below. Instead of two
physically-separate `projects/`, the split is **two build targets over one `src/` tree**
(`Wander-Waypoints` = consumer/SSR, `studio` = SPA), because `components/shared/shared.module`
entangles consumer-only and shared components, making a physical move risky. Shared core/env DID
move to `projects/shared` (`@shared/*` alias). Consumer SSR is working (leaflet made browser-only).
Auth/SSO across apps deferred. See `CHANGELOG.md` [2026-06-22] for details. The plan below is kept
for historical context.

**Original status:** PLANNED (execute after a milestone — per decision 2026-06-22). Backend stays ONE shared API.
**Why:** Two products are entangled in one Angular app (B2C social/AI travel app + B2B agent CRM).
They have different users, goals, bundles, and **SSR needs** — the consumer side needs SSR for SEO,
the CRM must never be server-rendered. This entanglement is exactly why the SSR attempt stalled
(the CRM/leaflet shell got pulled into consumer prerender). Splitting fixes that cleanly.

## Decision (locked)
- **Approach:** Angular **multi-application workspace** (one repo): two apps + one shared library.
  NOT two repos. Backend unchanged (one API; `/api/tools/*`, `/api/agency/*` already separate).
- **SSR:** consumer app only. Studio = pure authenticated SPA.

## Target structure
```
Wander-waypoints/                  (Angular workspace)
  projects/
    consumer/   B2C + public + SEO  → SSR/prerender ON
    studio/     B2B agent CRM        → SPA, no SSR
    shared/     Angular library (shared code, no duplication)
  angular.json  (3 projects)
```

### What goes where
- **consumer/**: welcome, home, trip-feed (Discover), create-trip (AI planner), trip-details,
  place-details, marketplace (traveler view), profile, consumer settings, import, **tools/** (the
  new suite), shared-itinerary (public), pax-form (public), legal. Lean SSR-safe shell + consumer navbar.
- **studio/**: everything under `pages/studio/**` (dashboard, leads, clients, bookings, itineraries,
  templates, marketplace bids, settings, **team**), apply-as-agent, studio sidenav shell. No SSR.
- **shared/ (library)**: `core/service/*` + interceptors (auth, ai, agency, tools, leads, marketplace,
  booking, map, notification, theme, seo, analytics), models/interfaces, guards, design system
  (`styles.scss` tokens, `_breakpoints`), truly-shared UI (confirm-dialog, empty-state, avatar,
  document-uploader). Imported via path alias (e.g. `@shared/*`) — no npm publish needed.

## ⚠️ Hardest problem: auth/session across two apps
Both apps use the same JWT. Today the token is in **localStorage**, which is **per-origin** — a user
logged into the consumer app would NOT be logged into the studio app if they're on different origins.
Options (decide at execution):
- **Subdomains** (`rutera.com` + `studio.rutera.com`): switch auth from localStorage token to an
  **httpOnly cookie scoped to `.rutera.com`** → seamless SSO + better security. **Recommended.**
- **Path-based** (`rutera.com` + `rutera.com/studio`): needs a reverse-proxy/Vercel rewrite to route
  the path to the second app; cookie/localStorage shared since same origin.
- **Token hand-off** on cross-app navigation (least clean).
Recommendation: subdomains + httpOnly cookie auth (also lets SSR read auth on the server later).

## Migration steps (incremental, keep build green at each step)
1. Convert to multi-project workspace; keep current app as `consumer` (rename default project),
   `ng generate library shared`, `ng generate application studio`.
2. **Extract shared code into `shared` lib while still in the single app** (update imports to
   `@shared/*`). This is the biggest mechanical change (many import paths) — do it first so the app
   stays green before forking.
3. Build the `studio` app shell; move `pages/studio/**` + apply-as-agent + accept-invite into it;
   wire its routing + `agencyGuard`; import `shared`.
4. Remove studio code from `consumer`; consumer keeps public + B2C only.
5. Solve auth/session sharing (subdomain + httpOnly cookie — backend change: set/read cookie; CORS
   `credentials`).
6. **Enable SSR on `consumer` only** — resume the deferred SSR work (now without CRM/leaflet weight;
   the browser-API guards already added carry over). Find the remaining module-level `window` in the
   leaner consumer shell, prerender `/tools/*` + marketing routes.
7. Two Vercel deployments (consumer = SSR, studio = static SPA) + domains/subdomains + backend
   CORS/cookie config.
8. QA both apps end-to-end incl. cross-links ("Become an agent", "Go to Studio", email invite → login → studio).

## Effort / risk
- **Medium.** Main risks: (a) auth/session across origins, (b) the shared-lib import refactor (wide
  but mechanical). Mitigate by doing the shared-lib extraction inside the single app first.
- This **supersedes/absorbs** the standalone "finish SSR" task — SSR should be done as part of
  standing up the consumer app, not on the combined app.

## Execution-time decisions still open
- Subdomain vs path-based hosting (drives the auth strategy).
- Cookie-based auth migration scope (backend + all frontend auth calls).
