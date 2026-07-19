# User Flows

All end-to-end user journeys in Rutera, covering consumers and guests (the primary,
actively-developed audience) plus agents/agencies (Studio — built, currently paused, see
`.agent/CONSUMER_STRATEGY.md`).

---

## Table of Contents

1. [Guest Browsing](#1-guest-browsing)
2. [Registration & Login](#2-registration--login)
3. [Agent: Create Itinerary](#3-agent-create-itinerary)
4. [Agent: Edit & Export PDF](#4-agent-edit--export-pdf)
5. [Agent: Share with Client](#5-agent-share-with-client)
6. [Client: View Shared Itinerary](#6-client-view-shared-itinerary)
7. [Consumer: Discover Trips](#7-consumer-discover-trips)
8. [Consumer: Book a Trip](#8-consumer-book-a-trip)
9. [Consumer: Social (Follow, Like, Comment)](#9-consumer-social-follow-like-comment)
10. [Consumer: AI Trip Planner](#10-consumer-ai-trip-planner)
11. [Consumer: Become an Agent](#11-consumer-become-an-agent)
12. [Password Reset](#12-password-reset)

---

## 1. Guest Browsing

Unauthenticated users can browse the platform with limited functionality.

```
Guest visits /                  Redirect to /welcome
       │
       ▼
   Welcome page                 Sees dual-audience landing
   (For Travelers /             page with features and CTA
    For Agents toggle)
       │
       ├── Clicks "Get Started" ──→ /login?mode=register
       │
       └── Clicks "Login" ─────── → /login
```

If a guest navigates directly to `/home` or `/trip-feed`, the `authGuard` creates an anonymous token, allowing read-only browsing:

```
Guest navigates to /home
       │
       ▼
   authGuard fires              Creates anonymous JWT
       │                        (role: guest, userId: guest)
       ▼
   Home page loads              Can view trips, places
   (read-only)                  Cannot like, comment, book, or follow
       │
       ├── Clicks "Like" ──→ Snackbar: "Please login" + Login button
       └── Clicks "Book" ──→ Snackbar: "Please login" + Login button
```

---

## 2. Registration & Login

### Registration Flow

```
User visits /login?mode=register
       │
       ▼
   Register form                username, email, password, role
       │
       ▼
   POST /api/auth/register      Backend creates user + sends verification email
       │
       ▼
   "Check your email" message   User NOT auto-logged in
       │
       ▼
   User clicks email link       /auth/verify-email?token=xxx
       │
       ▼
   POST /api/auth/verify-email  Returns JWT on success
       │
       ▼
   Auto-login                   Token + user saved to localStorage
       │
       ▼
   Redirect based on role:
   ├── agency_admin ──→ /studio/dashboard
   └── explorer     ──→ /home
```

### Login Flow

```
User visits /login
       │
       ▼
   Login form                   email + password
       │
       ▼
   POST /api/auth/login         Returns JWT + user data
       │
       ▼
   Save to localStorage         wander_token + wander_user
       │
       ▼
   currentUser$ emits           All subscribed components update
       │
       ▼
   Redirect:
   ├── agency_admin ──→ /studio/dashboard
   └── consumer     ──→ /home
```

---

## 3. Agent: Create Itinerary

```
Agent on /studio/dashboard
       │
       ├── Clicks "Create New Itinerary"
       ▼
   /studio/create-itinerary
       │
       ▼
   Fill form:                   - Destination (with geocoding autocomplete)
                                - Duration (days)
                                - Budget category (budget/mid-range/luxury)
                                - Trip type (solo/couple/family/group)
                                - Interests (adventure, culture, food, etc.)
                                - Client name
                                - Number of travelers
                                - Start date
                                - Special requirements
       │
       ▼
   Click "Generate with AI"
       │
       ▼
   Frontend: POST /api/ai/generate-agent-trip
       │                        (JwtAuthGuard)
       ▼
   NestJS AI Gateway            Validates request, forwards to FastAPI
       │
       ▼
   FastAPI: POST /api/v1/generate-agent-trip
       │
       ▼
   OpenRouter                   Structured prompt → JSON response
       │
       ▼
   Response includes:           - Day-wise activities with times
                                - Hotel options (2-3) with pricing
                                - Transport segments
                                - Pricing breakdown (INR)
                                - Inclusions / Exclusions
       │
       ▼
   NestJS saves to DB:          Trip + Itinerary items + Transport
       │
       ▼
   Redirect to /studio/edit-itinerary/:tripId
```

---

## 4. Agent: Edit & Export PDF

```
Agent on /studio/edit-itinerary/:tripId
       │
       ▼
   Full editor view:            - Trip overview (title, client, dates)
                                - Day-wise timeline (drag to reorder)
                                - Each item: time, title, description, location
                                - Hotels section (edit/swap)
                                - Transport section (edit/swap)
                                - Pricing breakdown (editable)
                                - Inclusions/Exclusions (editable)
       │
       ├── Edit any field ──→ PATCH /api/trip/:id (auto-save or manual)
       │
       ├── Add new activity ──→ POST /api/itinerary
       │
       ├── Delete activity ──→ DELETE /api/itinerary/:id
       │
       ├── Reorder places ──→ PATCH /api/trip/:id/reorder
       │
       ├── Click "Export PDF"
       │       │
       │       ▼
       │   GET /api/pdf/itinerary/:tripId
       │       │
       │       ▼
       │   Browser downloads PDF with:
       │   - Agency logo & branding
       │   - Day-wise itinerary
       │   - Hotel details
       │   - Pricing table
       │   - Terms & conditions
       │   - Payment terms
       │
       └── Click "Preview PDF"
               │
               ▼
           GET /api/pdf/itinerary/:tripId/preview
               │
               ▼
           PDF opens inline in browser tab
```

---

## 5. Agent: Share with Client

```
Agent on edit-itinerary page
       │
       ├── Click "Share"
       ▼
   Share Dialog opens:          - Edit mode: View Only / Suggest Edits / Full Edit
                                - Expiry: 7 / 30 / 90 days / Never
       │
       ▼
   POST /api/trip/:id/share     Generates UUID share token
       │
       ▼
   Share URL displayed:          http://localhost:4200/shared/<token>
       │
       ├── Copy to clipboard
       ├── Send via WhatsApp/Email
       │
       ▼
   Agent can later:
   ├── PATCH /api/trip/:id/share          (update settings)
   ├── POST /api/trip/:id/share/regenerate (new token)
   └── DELETE /api/trip/:id/share          (revoke access)
```

---

## 6. Client: View Shared Itinerary

The client (agent's customer) receives a link and views without any login.

```
Client opens: /shared/<token>
       │
       ▼
   No auth required             GET /api/shared/<token>
       │
       ▼
   Shared itinerary view:      - Agency branding (logo, name)
                                - Trip title + dates
                                - Day-wise itinerary
                                - Hotels & transport
                                - Pricing breakdown
                                - Inclusions/Exclusions
       │
       ├── If edit mode = "view_only"
       │       → Read-only view
       │
       ├── If edit mode = "suggest_edits"
       │       → Can add comments/suggestions
       │
       ├── If edit mode = "full_edit"
       │       → Can modify activities
       │
       └── Client actions:
            ├── "Approve" ──→ POST /api/shared/<token>/status
            │                  { status: "approved" }
            │
            └── "Request Changes" ──→ POST /api/shared/<token>/status
                                       { status: "changes_requested",
                                         feedback: "Please add..." }
```

---

## 7. Consumer: Discover Trips

```
Consumer logged in → /home (social feed)
       │
       ├── Browse trending trips on home page
       │
       ├── Navigate to /trip-feed (Discover)
       │       │
       │       ▼
       │   Browse all public trips
       │   Filter by category, destination, price
       │
       ├── Search places (navbar search bar)
       │       │
       │       ▼
       │   Type 3+ characters → debounced search
       │   Select result → navigate to /home with map centered
       │
       └── Click any trip → /trip-details/:id
               │
               ▼
           Full trip view:     - Cover image
                               - Title, description, dates
                               - Day-wise itinerary
                               - Map with places
                               - Price per person
                               - Like / Comment / Share
                               - "Book This Trip" button
```

---

## 8. Consumer: Book a Trip

```
Consumer on /trip-details/:id
       │
       ├── Clicks "Book This Trip"
       ▼
   Book Trip Dialog:            - Travel date picker
                                - Number of travelers
                                - Traveler details (name, age, gender)
                                - Contact info (name, email, phone)
                                - Special requests
                                - Price calculation display
       │
       ▼
   POST /api/bookings           Creates booking (status: pending)
       │
       ▼
   Booking confirmation:        Shows booking ID, total, status
       │
       ▼
   Consumer visits /booking     My Bookings page
       │
       ▼
   Three tabs:
   ├── Upcoming                 status: pending or confirmed
   │   └── Can cancel (if pending): PUT /api/bookings/:id/cancel
   │
   ├── Past                     status: completed
   │   └── View trip details
   │
   └── Cancelled                status: cancelled or refunded
       └── View cancellation reason
```

---

## 9. Consumer: Social (Follow, Like, Comment)

### Follow a User

```
Consumer visits /profile/:id
       │
       ├── Public profile? ──→ POST /api/users/:id/follow
       │                        Follow status: accepted (immediate)
       │
       └── Private profile? ──→ POST /api/users/:id/follow
                                 Follow status: pending
                                 Target user sees request in:
                                 /settings → Follow Requests tab
                                      │
                                      ├── Accept ──→ POST /api/users/requests/:id/accept
                                      └── Reject ──→ POST /api/users/requests/:id/reject
```

### Like & Comment on a Trip

```
Consumer on /trip-details/:id
       │
       ├── Click heart icon ──→ POST /api/trip/:id/like
       │                        { userId: "..." }
       │                        likesCount increments
       │
       └── Type comment + submit
               │
               ▼
           POST /api/trip/:id/comment
           { userId: "...", content: "..." }
           commentsCount increments
```

---

## 10. Consumer: AI Trip Planner

```
Consumer navigates to /ai-planner
       │
       ▼
   AI Planner form:             - Where do you want to go?
                                - How many days?
                                - Budget preference
                                - Interests selection
                                - Travel style
       │
       ▼
   POST /api/ai/generate-trip   Consumer version (simpler output)
       │
       ▼
   Generated trip displayed:    - Day-wise activities
                                - Place suggestions
                                - Tips and recommendations
       │
       ├── Save as trip ──→ POST /api/trip (creates user's trip)
       └── Modify and regenerate
```

---

## 11. Consumer: Become an Agent

A consumer can upgrade their account to become a travel agent.

### Via Studio Dashboard

```
Consumer navigates to /studio
       │
       ▼
   authenticatedUserGuard passes (any logged-in user)
       │
       ▼
   Dashboard detects: isAgencyUser = false
       │
       ▼
   Shows onboarding card:       "Become a Travel Agent"
                                - AI-powered itinerary generation
                                - Professional PDF exports
                                - Custom agency branding
       │
       ├── Click "Become an Agent" ──→ Navigates to /settings
       └── Click "Browse Trips Instead" ──→ /trip-feed
```

### Via Settings Page

```
Consumer on /settings → Account section
       │
       ▼
   "Become a Travel Agent" card shown (isConsumerUser = true)
       │
       ├── Click "Upgrade to Agent Account"
       ▼
   Step 1: PATCH /api/users/:id          { role: "agency_admin" }
       │
       ▼
   Step 2: POST /api/agency              Creates default agency
       │                                  { name: "Username's Travel Agency" }
       ▼
   Step 3: authService.refreshUser()     Updates localStorage + BehaviorSubject
       │
       ▼
   Step 4: Redirect to /studio/dashboard
       │
       ▼
   Navbar updates:                        Shows Studio link, hides Discover
   Dashboard loads:                       Agent dashboard with stats
```

---

## 12. Password Reset

```
User on /login
       │
       ├── Click "Forgot Password?"
       ▼
   /auth/forgot-password
       │
       ▼
   Enter email address
       │
       ▼
   POST /api/auth/forgot-password
       │
       ▼
   Backend sends email with reset link
       │
       ▼
   User clicks link → /auth/reset-password?token=xxx
       │
       ▼
   Enter new password + confirm
       │
       ▼
   POST /api/auth/reset-password
   { token: "xxx", newPassword: "newPass123" }
       │
       ▼
   "Password reset successful"
       │
       ▼
   Redirect to /login
```

---

## Complete End-to-End Journey

This is the full happy path from the plan's verification section:

```
1. Visit /welcome                  → See dual-audience landing page
2. Click "Sign Up Free"            → Register as traveler
3. Verify email                    → Auto-login, land on /home
4. Browse /trip-feed               → See available trips
5. Click a trip                    → View full trip details
6. Like the trip                   → Heart animates, count increases
7. Visit creator's /profile/:id   → See their trips and followers
8. Click "Follow"                  → Follow the user
9. Navigate to /booking            → See "No upcoming bookings"
10. Go back to trip, click "Book"  → Fill booking form, submit
11. Check /booking                 → See pending booking in Upcoming tab
12. Navigate to /studio            → See "Become a Travel Agent" card
13. Click "Become an Agent"        → Goes to /settings
14. Click "Upgrade to Agent"       → Role changes, redirects to Studio
15. Click "Create New Itinerary"   → Fill AI form, generate itinerary
16. Edit the itinerary             → Modify activities, hotels, pricing
17. Click "Share"                  → Get share URL for client
18. Click "Export PDF"             → Download professional PDF
```
