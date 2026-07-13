# Frontend Guide

**Framework:** Angular 18.2.0
**UI:** Angular Material 18 + Ionic 7
**Styling:** SCSS with Electric Horizon design system
**Maps:** Leaflet + OpenStreetMap
**Port:** 4200

---

## Project Structure

```
Wander-waypoints/src/app/
├── app.module.ts                 # Root module
├── app-routing.module.ts         # All route definitions
├── app.component.ts              # Root component
│
├── core/                         # Singleton services, guards, interceptors
│   ├── service/                  # All injectable services
│   │   ├── auth.service.ts       # JWT auth, role checks, user state
│   │   ├── agent.service.ts      # Agent itinerary operations
│   │   ├── trip.service.ts       # Trip CRUD
│   │   ├── ai.service.ts         # AI trip generation
│   │   ├── agency.service.ts     # Agency management
│   │   ├── booking.service.ts    # Booking operations
│   │   ├── social.service.ts     # Social features (follow, like)
│   │   ├── user.service.ts       # User CRUD
│   │   ├── place.service.ts      # Place data
│   │   ├── place-search.service  # Place search with Leaflet
│   │   ├── map.service.ts        # Leaflet map integration
│   │   ├── itinerary.service.ts  # Itinerary item CRUD
│   │   ├── transport.service.ts  # Transport CRUD
│   │   ├── review.service.ts     # Reviews
│   │   ├── planner-state.service # AI planner state management
│   │   └── mock-data.service.ts  # Mock data for dev
│   │
│   └── guards/
│       ├── auth.guard.ts              # Allows all (guests get anonymous token)
│       ├── authenticated-user.guard.ts # Logged-in users only (no guests)
│       └── guest-only.guard.ts        # Unauthenticated only (login, register)
│
├── components/                   # Shared / global components
│   ├── navbar/                   # Main navigation bar (role-based)
│   ├── shared/                   # SharedModule (exports NavbarComponent)
│   ├── itinerary-timeline/       # Timeline view component
│   ├── add-place-dialog/         # Dialog to add a place
│   ├── ask-ai-dialog/            # Dialog for AI suggestions
│   ├── book-trip-dialog/         # Booking dialog
│   ├── create-trip-dialog/       # Trip creation dialog
│   ├── place-search-dialog/      # Place search dialog
│   ├── share-itinerary-dialog/   # Share itinerary dialog
│   └── places-list/              # Places list display
│
├── pages/                        # Route-level page components
│   ├── welcome/                  # Landing page (dual-audience)
│   ├── auth/                     # Login, register, verify email, reset password
│   ├── home/                     # Main social feed
│   ├── trip-feed/                # Browse/discover trips
│   ├── trip-details/             # Single trip view
│   ├── place-details/            # Single place view
│   ├── user-profile/             # User profile page
│   ├── edit-profile.component    # Edit profile page
│   ├── settings.component        # User settings (+ agent upgrade)
│   ├── booking/                  # My bookings (tabs: upcoming/past/cancelled)
│   ├── agency/                   # Agency detail page
│   ├── shared-itinerary/         # Public shared itinerary view (no auth)
│   ├── create-trip.component     # Create a new trip
│   │
│   └── studio/                   # Agent workspace (Phase 1)
│       ├── studio.module.ts      # Studio feature module
│       ├── dashboard/            # Agent dashboard (stats, recent itineraries)
│       ├── create-itinerary/     # Form + AI generation
│       ├── edit-itinerary/       # Full itinerary editor
│       ├── itinerary-list/       # All itineraries list
│       └── settings/             # Agency branding settings
│
├── features/                     # Feature modules
│   └── ai-planner/               # AI trip planning feature
│
└── environments/
    ├── environment.ts            # Dev config (apiUrl: localhost:3000/api)
    └── environment.prod.ts       # Production config
```

---

## Routing

All routes are defined in `app-routing.module.ts`. Routes use lazy loading via `loadChildren` for code splitting.

### Route Table

| Path | Component/Module | Guard | Description |
|------|-----------------|-------|-------------|
| `/` | redirect → `/welcome` | — | Default redirect |
| `/welcome` | WelcomeModule | guestOnly | Landing page |
| `/login` | AuthModule | guestOnly | Login / Register |
| `/auth` | redirect → `/login` | — | Legacy redirect |
| `/shared` | SharedItineraryModule | none | Public itinerary view |
| `/studio` | StudioModule | authenticatedUser | Agent workspace |
| `/studio/dashboard` | DashboardComponent | authenticatedUser | Agent dashboard |
| `/studio/create-itinerary` | CreateItineraryComponent | authenticatedUser | Form + AI |
| `/studio/edit-itinerary/:id` | EditItineraryComponent | authenticatedUser | Editor |
| `/studio/settings` | StudioSettingsComponent | authenticatedUser | Agency branding |
| `/home` | HomeModule | auth | Social feed |
| `/trip-feed` | TripFeedModule | auth | Browse trips |
| `/trip-details/:id` | TripDetailsModule | auth | Trip detail |
| `/place-details/:id` | PlaceDetailsModule | auth | Place detail |
| `/ai-planner` | AiPlannerModule | auth | AI trip planner |
| `/profile/edit` | EditProfileComponent | authenticatedUser | Edit profile |
| `/profile/:id` | UserProfileComponent | auth | User profile |
| `/profile` | UserProfileComponent | authenticatedUser | Own profile |
| `/settings` | SettingsComponent | authenticatedUser | User settings |
| `/agency` | AgencyModule | authenticatedUser | Agency page |
| `/booking` | BookingModule | authenticatedUser | My bookings |
| `/create-trip` | CreateTripComponent | authenticatedUser | Create trip |
| `**` | redirect → `/welcome` | — | Wildcard |

**Important:** `/profile/edit` is placed BEFORE `/profile/:id` to prevent "edit" from matching the `:id` parameter.

---

## Guards

### authGuard
- Allows **everyone** through (authenticated users and guests)
- If no token exists, creates an anonymous guest token automatically
- Used on public-facing pages where guests can browse

### authenticatedUserGuard
- Only allows real authenticated users (no guests)
- Redirects guests to `/login`
- Used on Studio, settings, booking, profile edit

### guestOnlyGuard
- Only allows unauthenticated users
- Redirects authenticated users to their default route:
  - `agency_admin` / `admin` → `/studio/dashboard`
  - `explorer` / `traveler` / `influencer` → `/home`
- Used on login, register, welcome page

---

## Key Services

### AuthService (`core/service/auth.service.ts`)

Central authentication service managing JWT tokens and user state.

```typescript
// State
currentUser$: Observable<any>          // BehaviorSubject stream

// Auth methods
login(credentials): Observable<any>
register(data): Observable<any>
anonymousLogin(): Observable<any>
logout(): void
verifyEmail(token): Observable<any>

// Token & user
getToken(): string | null
isAuthenticated(): boolean
getCurrentUser(): any
isAuthenticatedUser(): boolean          // True if logged in (not guest)

// Role helpers
getUserRole(): string                   // 'explorer', 'agency_admin', etc.
isAgencyUser(): boolean                 // agency_admin or admin
isConsumerUser(): boolean               // explorer, traveler, influencer
getDefaultRoute(): string               // /studio/dashboard or /home

// User refresh (for role upgrade)
refreshUser(userData): void             // Updates localStorage + BehaviorSubject
```

### AgentService (`core/service/agent.service.ts`)

Handles agent-specific itinerary operations.

```typescript
generateTrip(preferences): Observable<any>    // AI generation
getMyItineraries(): Observable<any[]>          // List agent's itineraries
getItinerary(tripId): Observable<any>          // Single itinerary
updateItinerary(tripId, data): Observable<any> // Update
deleteItinerary(tripId): Observable<any>       // Delete
```

### BookingService (`core/service/booking.service.ts`)

```typescript
createBooking(data): Observable<Booking>
getMyBookings(): Observable<Booking[]>
getBooking(id): Observable<Booking>
cancelBooking(id, reason?): Observable<Booking>
confirmPayment(id, paymentId, orderId, sig?): Observable<Booking>
```

---

## Navbar (Role-Based)

The navbar adapts its links based on the user's role:

| Element | Guest | Consumer | Agent |
|---------|-------|----------|-------|
| Logo link | `/home` | `/home` | `/studio/dashboard` |
| Home | shown | shown | shown |
| Discover (trip-feed) | shown | shown | — |
| AI Planner | — | shown | — |
| Studio | — | — | shown |
| Create Trip | — | shown | shown |
| Search bar | shown | shown | shown |
| Notifications | — | shown | shown |
| Profile menu | — | shown | shown |
| Login/Sign Up | shown | — | — |

**Profile menu items:**
- Profile, Bookings, Settings (all authenticated users)
- Agency Settings (agents only)
- Studio link (consumers only — discover the agent tool)

---

## SharedModule

`components/shared/shared.module.ts` exports commonly needed components and Material modules:

**Exports:**
- `NavbarComponent` — used by most pages
- `ItineraryTimelineComponent` — timeline display
- `MatProgressSpinnerModule`, `MatIconModule`, `MatDividerModule`, `DragDropModule`

**Must be imported by any lazy-loaded module that uses `<app-navbar>`.**

---

## Design System Tokens

Defined in `design-system-electric-horizon.md`, used as SCSS variables:

```scss
// Colors
$primary: #1E90FF;
$primary-hover: #0F7BEF;
$secondary: #FF4757;
$success: #48BB78;
$warning: #ED8936;
$error: #F56565;
$bg-light: #F7F9FA;
$surface-light: #FFFFFF;
$text-primary: #1A202C;
$text-secondary: #4A5568;
$text-tertiary: #A0AEC0;
$border-light: #E2E8F0;
```

Also available as CSS custom properties in settings/about pages:
```css
var(--primary), var(--primary-hover), var(--color-error), etc.
```

---

## Key Patterns

### Lazy Loading
Every page module uses `loadChildren` for code splitting:
```typescript
{
  path: 'home',
  loadChildren: () => import('./pages/home/home.module').then(m => m.HomeModule)
}
```

### RxJS State
Services use `BehaviorSubject` for reactive state:
```typescript
private currentUserSubject = new BehaviorSubject<any>(initialValue);
public currentUser$ = this.currentUserSubject.asObservable();
```

### JWT in localStorage
Token and user data stored under:
- `wander_token` — JWT string
- `wander_user` — JSON stringified user object

### Role-Based UI
Components use getter properties that delegate to AuthService:
```typescript
get isAgencyUser(): boolean {
  return this.authService.isAgencyUser();
}
```

Templates use `*ngIf` to show/hide role-specific UI.
