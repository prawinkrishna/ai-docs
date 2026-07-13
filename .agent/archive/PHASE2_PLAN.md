# Phase 2: Enable Social & Consumer Features

> **Status**: IMPLEMENTED
> **Completed**: 2026-02-28
> **Last Updated**: 2026-02-28

## Vision

Phase 1 (Itinerary Studio for travel agents) is complete. Now we're enabling the **consumer side** — making Wander a dual-experience platform where travelers can discover trips, follow influencers/agencies, plan with AI, and book through real travel agents.

**The big picture:** Wander = Roamy (consumer trip planning) + Social marketplace + B2B agent tools, all in one platform.

```
Discover (social feed, follow influencers & agencies)
    → Plan (AI itinerary, save spots, share trips)
        → Execute (travel agent arranges & books it)
```

**Key insight:** Even without agents, users can browse other people's trips, follow travelers, and plan their own — the social layer has standalone value.

---

## What's Already Built (Just Disabled)

Most social features exist in the codebase but routes are commented out. The backend endpoints are **all live**.

### Frontend Pages (built, routes disabled):
| Page | Route | Status |
|------|-------|--------|
| Home / Discovery | `/home` | Fully built, calls trending trips + friend footprints |
| Trip Feed | `/trip-feed` | Fully built, search + sorting |
| Trip Details | `/trip-details/:id` | Fully built, likes + comments + booking dialog |
| Place Details | `/place-details/:id` | Fully built |
| AI Planner | `/ai-planner` | Fully built, lazy-loaded module |
| User Profile | `/profile/:id` | Fully built, follow/unfollow |
| Edit Profile | `/profile/edit` | Built |
| Settings | `/settings` | Built, follow request management |
| Agency Dashboard | `/agency` | Built |
| Create Trip | `/create-trip` | Built |
| Booking | `/booking` | **Skeleton only — needs implementation** |

### Backend Endpoints (all live):
- `GET /api/trip/trending` — Trending public trips
- `POST /api/trip/:id/like` — Like a trip
- `POST /api/trip/:id/comment` — Comment on trip
- `POST /api/users/follow/:id` — Follow user
- `DELETE /api/users/unfollow/:id` — Unfollow user
- `GET /api/users/:id/profile` — Public profile with trips
- `GET /api/users/:id/follow-status` — Follow status
- `GET /api/users/:id/pending-requests` — Pending follow requests
- `POST /api/users/accept-follow/:id` — Accept follow
- `GET /api/bookings/my-bookings` — User's bookings
- `PUT /api/bookings/:id/cancel` — Cancel booking
- All CRUD for posts, likes, comments

### Frontend Services (all built):
- `SocialService` — Follow, unfollow, likes, comments, trending, friend footprints
- `BookingService` — Create, cancel, get bookings (with `getMyBookings()`)
- `TripService` — CRUD, like, comment, reorder
- `PlaceService` — CRUD, search

---

## What Needs to Be Done

### Wave 1: Role-Aware Routing Infrastructure
**Why first:** Everything depends on knowing agent vs. consumer for routing and UI.

#### 1A. Add Role Helpers to AuthService
**File:** `Wander-waypoints/src/app/core/service/auth.service.ts`

Add after `getUserRole()` method (line 91):
```typescript
isAgencyUser(): boolean {
    const role = this.getUserRole();
    return role === 'agency_admin' || role === 'admin';
}

isConsumerUser(): boolean {
    const role = this.getUserRole();
    return ['explorer', 'traveler', 'influencer'].includes(role);
}

getDefaultRoute(): string {
    return this.isAgencyUser() ? '/studio/dashboard' : '/home';
}

refreshUser(userData: any): void {
    const updatedUser = {
        ...this.getCurrentUser(),
        ...userData,
        isAnonymous: false
    };
    localStorage.setItem(this.userKey, JSON.stringify(updatedUser));
    this.currentUserSubject.next(updatedUser);
}
```

#### 1B. Fix Guest-Only Guard
**File:** `Wander-waypoints/src/app/core/guards/guest-only.guard.ts`

Replace hardcoded redirect:
```typescript
// BEFORE
return router.createUrlTree(['/studio/dashboard']);

// AFTER
return router.createUrlTree([authService.getDefaultRoute()]);
```

---

### Wave 2: Route Restoration
**File:** `Wander-waypoints/src/app/app-routing.module.ts`

1. **Uncomment imports** (lines 6-10):
   ```typescript
   import { UserProfileComponent } from './pages/user-profile/user-profile.component';
   import { EditProfileComponent } from './pages/edit-profile.component';
   import { SettingsComponent } from './pages/settings.component';
   import { CreateTripComponent } from './pages/create-trip.component';
   ```

2. **Uncomment ALL Phase 2 routes** (lines 52-115)

3. **Fix profile route ordering** — `profile/edit` must come BEFORE `profile/:id`:
   ```typescript
   { path: 'profile/edit', component: EditProfileComponent, canActivate: [authenticatedUserGuard] },
   { path: 'profile/:id', component: UserProfileComponent, canActivate: [authGuard] },
   { path: 'profile', component: UserProfileComponent, canActivate: [authenticatedUserGuard] },
   ```

---

### Wave 3: Role-Based Navbar
**File:** `Wander-waypoints/src/app/components/navbar/navbar.component.ts`

1. Uncomment search pipe in constructor (lines 28-43)
2. Uncomment `displayFn()`, `onOptionSelected()`, `onCreateTrip()` (lines 67-100)
3. Add role getters:
   ```typescript
   get isAgencyUser(): boolean {
       return this.authService.isAgencyUser();
   }
   get isConsumerUser(): boolean {
       return this.authService.isConsumerUser();
   }
   ```

**File:** `Wander-waypoints/src/app/components/navbar/navbar.component.html`

**Desktop Navbar Center** — Replace static Studio link with role-based nav:
```
Consumers see: Home | Discover | AI Planner | [Create Trip]
Agents see:    Studio | Home | [Create Trip]
```

**Desktop Navbar Right:**
- Uncomment search bar
- Uncomment notifications button
- Uncomment Profile, Bookings, Settings in user menu
- Make "Agency Settings" conditional: `*ngIf="isAgencyUser"`
- Add "Studio" to menu for consumers: `*ngIf="isConsumerUser"`

**Logo link:** Dynamic based on role:
```html
<a [routerLink]="isGuest ? '/welcome' : (isAgencyUser ? '/studio' : '/home')">
```

**Mobile Menu:** Same role-based logic:
- Uncomment mobile search, nav links, user links
- Wrap consumer links with `*ngIf="isConsumerUser"`
- Wrap Studio link with `*ngIf="isAgencyUser"`
- Make consumer links also accessible to agents via menu

---

### Wave 4: Welcome Page — Dual Audience
**Files:** `Wander-waypoints/src/app/pages/welcome/welcome.component.*`

**Current state:** Agent-focused ("Professional Itineraries in Minutes")

**New design:**
- **Hero:** "Your Next Adventure Starts Here" — covers both audiences
- **For Travelers section:**
  - Discover Trips from real travelers
  - AI Trip Planner builds your itinerary
  - Social Travel — follow, share, connect
  - Steps: Discover → Plan → Book
- **For Travel Agents section:**
  - AI-Powered Generation
  - Professional PDF Export
  - Your Branding
  - Steps: Enter Details → AI Generates → Edit & Export
- **CTA:** "Get Started Free" for both audiences
- **Footer:** Updated tagline: "Travel Planning & Discovery Platform"

---

### Wave 5: Build Booking Page
The only social page that's a skeleton. Service already has all methods.

**File:** `Wander-waypoints/src/app/pages/booking/booking.page.ts`
```typescript
// Key structure:
- Inject BookingService, Router
- On init: bookingService.getMyBookings()
- Tabs: Upcoming (pending/confirmed) | Past (completed) | Cancelled (cancelled/refunded)
- Methods: cancelBooking(id), viewTrip(tripId), getStatusColor(status)
```

**File:** `Wander-waypoints/src/app/pages/booking/booking.page.html`
```
Tab Group: Upcoming | Past | Cancelled
    └── Booking Card
        ├── Trip title + destination
        ├── Travel date + travelers count
        ├── Status chip (color-coded)
        ├── Amount (₹)
        └── Actions: View Trip | Cancel (if pending)
Empty state per tab with CTA to browse trips
```

**File:** `Wander-waypoints/src/app/pages/booking/booking.page.scss`
- Card-based layout
- Status colors: pending=#ED8936, confirmed=#48BB78, cancelled=#F56565, completed=#1E90FF

---

### Wave 6: Edge Cases & Role Transitions

#### Studio Access for Consumers
**Files:** `Wander-waypoints/src/app/pages/studio/dashboard/dashboard.component.*`

- If user is NOT `agency_admin`, show an onboarding card instead of empty dashboard:
  ```
  "Become a Travel Agent"
  Create professional itineraries, export PDFs, and manage clients.
  [Get Started] button
  ```

#### Traveler → Agent Upgrade
**Files:** `Wander-waypoints/src/app/pages/settings.component.*`

- For consumer users, add "Become a Travel Agent" section in settings
- On click:
  1. `PATCH /api/users/:id` with `{ role: 'agency_admin' }`
  2. `POST /api/agency` to create default agency
  3. `authService.refreshUser(updatedUser)` to update local state
  4. Redirect to `/studio/dashboard`

#### Backend Verification
**File:** `backend/backend-travel/src/users/dto/update-user.dto.ts`
- Verify `role` field is included in the update DTO

---

## User Role Experience Summary

| Role | Default Landing | Navbar | Key Features |
|------|----------------|--------|-------------|
| **Explorer** | `/home` | Home, Discover, AI Planner, Create Trip | Browse trips, follow users, plan trips |
| **Traveler** | `/home` | Home, Discover, AI Planner, Create Trip | Same + book through agents |
| **Influencer** | `/home` | Home, Discover, AI Planner, Create Trip | Same + creator features (future) |
| **Agency Admin** | `/studio/dashboard` | Studio, Home, Create Trip | Itinerary studio + browse social |
| **Admin** | `/studio/dashboard` | Studio, Home, Create Trip | Full access |
| **Guest** | `/welcome` | Login, Sign Up | View welcome page only |

All authenticated roles can access all routes. The navbar just prioritizes relevant navigation.

---

## Files to Modify

| Wave | File | Action |
|------|------|--------|
| 1 | `Wander-waypoints/src/app/core/service/auth.service.ts` | Add 4 methods |
| 1 | `Wander-waypoints/src/app/core/guards/guest-only.guard.ts` | Role-based redirect |
| 2 | `Wander-waypoints/src/app/app-routing.module.ts` | Uncomment routes + fix ordering |
| 3 | `Wander-waypoints/src/app/components/navbar/navbar.component.ts` | Uncomment + add role getters |
| 3 | `Wander-waypoints/src/app/components/navbar/navbar.component.html` | Role-based nav (desktop + mobile) |
| 4 | `Wander-waypoints/src/app/pages/welcome/welcome.component.ts` | Dual-audience features |
| 4 | `Wander-waypoints/src/app/pages/welcome/welcome.component.html` | Redesign hero + sections |
| 4 | `Wander-waypoints/src/app/pages/welcome/welcome.component.scss` | Style new sections |
| 5 | `Wander-waypoints/src/app/pages/booking/booking.page.ts` | Full implementation |
| 5 | `Wander-waypoints/src/app/pages/booking/booking.page.html` | Full implementation |
| 5 | `Wander-waypoints/src/app/pages/booking/booking.page.scss` | Full implementation |
| 6 | `Wander-waypoints/src/app/pages/studio/dashboard/dashboard.component.ts` | Non-agent fallback |
| 6 | `Wander-waypoints/src/app/pages/studio/dashboard/dashboard.component.html` | Onboarding card |
| 6 | `Wander-waypoints/src/app/pages/settings.component.ts` | Agent upgrade flow |
| 6 | `backend/backend-travel/src/users/dto/update-user.dto.ts` | Verify role in DTO |

**Backend changes:** Minimal — only DTO verification in Wave 6. All endpoints already exist.

---

## What This Is NOT (Phase 2)

Not included in this phase:
- Roamy-like features (save spots from Instagram/TikTok)
- In-app chat (user ↔ agent)
- Agent marketplace / bidding system
- Real-time collaboration (WebSockets)
- Push notifications
- Payment gateway integration (Razorpay)
- Influencer referral commissions
- TripJam collaborative planning (entity exists, no controller)
- Mobile app (Capacitor)

These come in Phase 3+.

---

## Verification Checklist

### Wave 1-2 (Routing)
- [ ] Unauthenticated user sees welcome page at `/`
- [ ] Explorer logging in → redirects to `/home`
- [ ] Agency admin logging in → redirects to `/studio/dashboard`
- [ ] All Phase 2 routes accessible: `/home`, `/trip-feed`, `/trip-details/:id`, `/profile/:id`, `/ai-planner`, `/booking`, `/settings`
- [ ] `/profile/edit` works (doesn't match as `:id`)
- [ ] 404 routes redirect to `/welcome`

### Wave 3 (Navbar)
- [ ] Consumer sees: Home, Discover, AI Planner, Create Trip, Search, Profile menu
- [ ] Agent sees: Studio, Home, Create Trip, Search, Profile menu with Agency Settings
- [ ] Guest sees: Login, Sign Up buttons
- [ ] Mobile menu correct per role
- [ ] Search autocomplete works
- [ ] Logo links to correct default page per role

### Wave 4 (Welcome)
- [ ] Welcome page shows dual-audience messaging (travelers + agents)
- [ ] CTA buttons lead to registration
- [ ] Authenticated users redirected away from welcome

### Wave 5 (Booking)
- [ ] `/booking` shows user's bookings with tabs
- [ ] Booking cards show status, date, amount
- [ ] Cancel booking works for pending bookings
- [ ] Empty state shown when no bookings

### Wave 6 (Edge Cases)
- [ ] Consumer visiting `/studio` sees onboarding prompt
- [ ] "Become an Agent" flow works in settings
- [ ] Role change persists across page refresh
- [ ] Navbar updates after role change

### End-to-End Test
- [ ] Register as traveler → browse trips → like a trip → follow a user → book a trip → view booking → visit studio → become agent → create itinerary → export PDF

---

## Phase 3+ Roadmap (Future)

After Phase 2 social features are live:

| Priority | Feature | Description |
|----------|---------|-------------|
| High | Agent Marketplace | Users post trip requests → agents bid → user picks |
| High | In-App Chat | WhatsApp-style messaging between users and agents |
| High | Roamy Features | Save spots from Instagram/TikTok, import from screenshots |
| Medium | Payment Gateway | Razorpay integration for real payments |
| Medium | Influencer Referrals | Commission tracking for influencer-driven bookings |
| Medium | TripJam | Collaborative group trip planning (entity exists) |
| Medium | Notifications | Push + in-app notification system |
| Low | Smart Agent Matching | Auto-suggest agents by destination expertise + ratings |
| Low | Trip Cost Comparison | DIY estimate vs. agent quote |
| Low | Mobile App | Capacitor build for iOS + Android |

---

*Last Updated: 2026-02-26*
