# API Reference

**Base URL:** `http://localhost:3000/api`

All endpoints are prefixed with `/api`. Authentication uses Bearer JWT tokens in the `Authorization` header.

**Rate Limiting:** All endpoints share a global limit of **60 requests/minute**. Auth endpoints have stricter limits — see section 1.

---

## Table of Contents

1. [Authentication](#1-authentication)
2. [Users & Social](#2-users--social)
3. [Trips](#3-trips)
4. [Shared Itineraries](#4-shared-itineraries-public)
5. [Places](#5-places)
6. [Itinerary Items](#6-itinerary-items)
7. [Transport](#7-transport)
8. [Bookings](#8-bookings)
9. [Agency](#9-agency)
10. [AI Generation](#10-ai-generation)
11. [PDF Export](#11-pdf-export)
12. [Posts & Social](#12-posts--social)
13. [Geocoding](#13-geocoding)
14. [Reviews](#14-reviews)
15. [Influencers](#15-influencers)
16. [Seed & Scraping](#16-seed--scraping)
17. [AI Service (FastAPI)](#17-ai-service-fastapi-direct)

---

## 1. Authentication

### POST `/api/auth/register`
Register a new user. Does not auto-login — user must verify email first.

**Rate limit:** 5 requests / 1 hour

**Body:**
```json
{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "securePass123",
  "role": "explorer"
}
```

**Response (201):**
```json
{
  "message": "Registration successful. Please check your email to verify your account.",
  "email": "john@example.com",
  "requiresVerification": true
}
```

### POST `/api/auth/login`
Login with email and password.

**Rate limit:** 10 requests / 15 minutes

**Body:**
```json
{
  "email": "john@example.com",
  "password": "securePass123"
}
```

**Response (200):**
```json
{
  "access_token": "eyJhbGciOi...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "user": {
    "userId": "uuid",
    "username": "john_doe",
    "email": "john@example.com",
    "role": "explorer",
    "isEmailVerified": true,
    "agencies": [],
    "hasAgency": false
  }
}
```

**Error (429):** Too many login attempts — try again after 15 minutes.

### POST `/api/auth/anonymous`
Get a guest token for unauthenticated browsing.

**Body:** (empty)

**Response (200):**
```json
{
  "access_token": "eyJhbGciOi...",
  "token_type": "Bearer",
  "expires_in": 1800,
  "user": {
    "userId": "guest",
    "username": "Guest",
    "role": "guest"
  }
}
```

### POST `/api/auth/forgot-password`
Request a password reset email.

**Rate limit:** 5 requests / 1 hour

**Body:**
```json
{
  "email": "john@example.com"
}
```

**Response (200):** Always returns success to prevent email enumeration:
```json
{
  "message": "If an account with that email exists, we have sent a password reset link."
}
```

### POST `/api/auth/reset-password`
Set new password using the reset token from email.

**Body:**
```json
{
  "token": "reset-token-from-email",
  "newPassword": "newSecurePass456"
}
```

### POST `/api/auth/verify-email`
Verify email address. Returns JWT on success (auto-login).

**Body:**
```json
{
  "token": "verification-token-from-email"
}
```

**Response (200):**
```json
{
  "message": "Email verified successfully!",
  "access_token": "eyJhbGciOi...",
  "user": { ... }
}
```

### POST `/api/auth/resend-verification`
Resend the verification email (60-second cooldown enforced).

**Body:**
```json
{
  "email": "john@example.com"
}
```

### POST `/api/auth/refresh` `Auth Required`
Refresh the current JWT token.

### POST `/api/auth/logout` `Auth Required`
Invalidate the current token in Redis.

---

## 2. Users & Social

### GET `/api/users`
Get all users (returns safe fields only — no password hash).

### GET `/api/users/profile` `Auth Required`
Get the authenticated user's full profile.

### GET `/api/users/:id`
Get user by ID.

### GET `/api/users/:id/public-profile`
Get public profile of a user (followers count, trips, etc.).

### PATCH `/api/users/:id`
Update user profile.

**Body:**
```json
{
  "username": "new_name",
  "bio": "Travel enthusiast",
  "location": "Mumbai, India",
  "profileImage": "https://...",
  "coverImage": "https://...",
  "isPublicProfile": true,
  "role": "agency_admin"
}
```

All fields are optional.

### DELETE `/api/users/:id`
Delete a user.

### POST `/api/users/:id/follow` `Auth Required`
Follow a user. Creates a pending request if the target has a private profile.

### DELETE `/api/users/:id/follow` `Auth Required`
Unfollow a user.

### GET `/api/users/:id/follow-status` `Auth Required`
Check follow relationship between authenticated user and target.

**Response:**
```json
{
  "isFollowing": true,
  "isPending": false,
  "isFollowedBy": false
}
```

### GET `/api/users/me/pending-requests` `Auth Required`
Get pending follow requests for the authenticated user.

### POST `/api/users/requests/:requestId/accept` `Auth Required`
Accept a follow request.

### POST `/api/users/requests/:requestId/reject` `Auth Required`
Reject a follow request.

---

## 3. Trips

### POST `/api/trip`
Create a new trip.

**Body:**
```json
{
  "title": "Goa Beach Getaway",
  "description": "5-day trip to Goa",
  "userId": "user-uuid",
  "startDate": "2026-03-15",
  "endDate": "2026-03-20",
  "isPublic": true,
  "tripType": "couple",
  "pricePerPerson": 15000,
  "currency": "INR",
  "accommodations": [],
  "pricingBreakdown": {}
}
```

### GET `/api/trip`
Get all trips. Optional query param `?userId=xxx` to filter by user.

### GET `/api/trip/trending`
Get trending/popular trips.

### GET `/api/trip/:id`
Get a single trip with all related data.

### PATCH `/api/trip/:id`
Update trip fields.

### DELETE `/api/trip/:id`
Delete a trip.

### PATCH `/api/trip/:id/reorder`
Reorder places within a trip.

**Body:**
```json
{
  "orderedIds": ["place-uuid-1", "place-uuid-2", "place-uuid-3"]
}
```

### DELETE `/api/trip/place/:id`
Remove a place from a trip.

### POST `/api/trip/:id/like`
Like a trip.

**Body:**
```json
{
  "userId": "user-uuid"
}
```

### POST `/api/trip/:id/comment`
Comment on a trip.

**Body:**
```json
{
  "userId": "user-uuid",
  "content": "This itinerary looks amazing!"
}
```

### POST `/api/trip/:id/share`
Enable sharing and generate a share token.

**Headers:** `x-user-id: user-uuid`

**Body:**
```json
{
  "editMode": "view_only",
  "expiresInDays": 30
}
```

**Response:**
```json
{
  "shareToken": "abc123-uuid",
  "shareUrl": "http://localhost:4200/shared/abc123-uuid"
}
```

### GET `/api/trip/:id/share`
Get sharing status for a trip. **Headers:** `x-user-id`

### PATCH `/api/trip/:id/share`
Update share settings. **Headers:** `x-user-id`

### DELETE `/api/trip/:id/share`
Disable sharing. **Headers:** `x-user-id`

### POST `/api/trip/:id/share/regenerate`
Regenerate the share token. **Headers:** `x-user-id`

### POST `/api/trip/:id/finalize`
Finalize itinerary (locks it for PDF generation). **Headers:** `x-user-id`

---

## 4. Shared Itineraries (Public)

These endpoints require no authentication. They use the share token.

### GET `/api/shared/:token`
Get a shared itinerary by token.

**Response:** Full trip object with agency branding.

### PATCH `/api/shared/:token`
Update a shared itinerary (only if edit mode allows).

### POST `/api/shared/:token/status`
Client updates status (approve or request changes).

**Body:**
```json
{
  "status": "approved",
  "feedback": "Looks great, let's book it!"
}
```

---

## 5. Places

### POST `/api/place`
Create a new place.

**Body:**
```json
{
  "name": "Taj Mahal",
  "address": "Agra, Uttar Pradesh, India",
  "latitude": 27.1751,
  "longitude": 78.0421,
  "category": "monument",
  "description": "Iconic marble mausoleum",
  "image": "https://...",
  "country": "India"
}
```

### GET `/api/place`
Get all places.

### GET `/api/place/:id`
Get place by ID.

### PATCH `/api/place/:id`
Update place.

### DELETE `/api/place/:id`
Delete place.

### POST `/api/place/search-proxy`
Search for places using bounds.

**Body:**
```json
{
  "query": "restaurants near Colva Beach",
  "bounds": { "north": 15.3, "south": 15.2, "east": 73.9, "west": 73.8 }
}
```

---

## 6. Itinerary Items

### POST `/api/itinerary`
Create an itinerary item (activity, food, or stay).

**Body:**
```json
{
  "tripId": "trip-uuid",
  "title": "Visit Basilica of Bom Jesus",
  "description": "UNESCO World Heritage Site",
  "time": "09:00",
  "location": "Old Goa",
  "type": "activity"
}
```

### GET `/api/itinerary/:tripId`
Get all itinerary items for a trip.

### PATCH `/api/itinerary/:id`
Update an itinerary item.

### DELETE `/api/itinerary/:id`
Delete an itinerary item.

---

## 7. Transport

### POST `/api/transport`
Create a transport segment.

**Body:**
```json
{
  "tripId": "trip-uuid",
  "type": "cab",
  "transportCompany": "Ola",
  "vehicleDetails": {
    "model": "Innova Crysta",
    "capacity": 6
  }
}
```

### GET `/api/transport/:tripId`
Get all transport segments for a trip.

### PATCH `/api/transport/:id`
Update a transport segment.

---

## 8. Bookings

### POST `/api/bookings` `Auth Required`
Create a new booking.

**Body:**
```json
{
  "tripId": "trip-uuid",
  "travelDate": "2026-04-01",
  "numberOfTravelers": 2,
  "travelerDetails": [
    { "name": "John Doe", "age": 30, "gender": "male" },
    { "name": "Jane Doe", "age": 28, "gender": "female" }
  ],
  "contactName": "John Doe",
  "contactEmail": "john@example.com",
  "contactPhone": "+91-9876543210",
  "specialRequests": "Vegetarian meals preferred"
}
```

**Response (201):**
```json
{
  "bookingId": "booking-uuid",
  "status": "pending",
  "totalAmount": 30000,
  "pricePerPerson": 15000,
  "currency": "INR"
}
```

### GET `/api/bookings/my-bookings` `Auth Required`
Get all bookings for the authenticated user.

### GET `/api/bookings/:id`
Get a single booking by ID.

### GET `/api/bookings/trip/:tripId`
Get all bookings for a specific trip.

### GET `/api/bookings/agency/:agencyId`
Get all bookings for an agency.

### GET `/api/bookings/agency/:agencyId/stats`
Get booking statistics for an agency.

### PATCH `/api/bookings/:id` `Auth Required`
Update booking details.

### PUT `/api/bookings/:id/cancel` `Auth Required`
Cancel a booking.

**Body:**
```json
{
  "cancellationReason": "Change of plans"
}
```

### POST `/api/bookings/:id/confirm-payment`
Confirm payment for a booking.

**Body:**
```json
{
  "paymentId": "pay_xxx",
  "paymentOrderId": "order_xxx",
  "signature": "sig_xxx"
}
```

---

## 9. Agency

### POST `/api/agency`
Create a new agency.

**Body:**
```json
{
  "name": "Wanderlust Travels",
  "userId": "user-uuid",
  "description": "Premium travel agency",
  "contactEmail": "info@wanderlust.com",
  "contactPhone": "+91-9876543210"
}
```

### GET `/api/agency`
Get all agencies.

### GET `/api/agency/profile` `Auth Required`
Get the authenticated user's agency profile.

### PATCH `/api/agency/profile` `Auth Required`
Update agency profile (logo, terms, payment details, etc.).

**Body:**
```json
{
  "logoUrl": "https://...",
  "tagline": "Your journey, our expertise",
  "gstNumber": "29XXXXX1234Z5",
  "termsAndConditions": "Full T&C text...",
  "cancellationPolicy": "Free cancellation up to 7 days...",
  "paymentTerms": "50% advance, 50% before travel...",
  "bankDetails": {
    "accountName": "Wanderlust Travels",
    "accountNumber": "1234567890",
    "ifscCode": "HDFC0001234",
    "bankName": "HDFC Bank"
  }
}
```

### GET `/api/agency/stats`
Get agency dashboard statistics.

### GET `/api/agency/activity`
Get recent agency activity feed.

### GET `/api/agency/:id`
Get agency by ID.

### PATCH `/api/agency/:id`
Update agency by ID.

### DELETE `/api/agency/:id`
Delete an agency.

---

## 10. AI Generation

### POST `/api/ai/generate-trip`
Generate a consumer trip (generic).

**Body:**
```json
{
  "destination": "Bali",
  "duration": 5,
  "budget": "mid-range",
  "interests": ["beaches", "culture", "food"]
}
```

### POST `/api/ai/generate-agent-trip` `Auth Required`
Generate a professional agent itinerary with hotels, transport, and pricing.

**Body:**
```json
{
  "destination": "Manali",
  "duration": 5,
  "budgetCategory": "mid-range",
  "tripType": "family",
  "interests": ["adventure", "nature", "sightseeing"],
  "clientName": "Sharma Family",
  "travelers": 4,
  "startDate": "2026-04-15",
  "specialRequirements": "One elderly person, prefer ground floor rooms"
}
```

**Response:** Creates a Trip entity and returns the full trip with:
- Day-wise itinerary items
- Hotel recommendations (2-3 options with pricing)
- Transport segments with costs
- Complete pricing breakdown in INR

---

## 11. PDF Export

### GET `/api/pdf/itinerary/:tripId` `Auth Required`
Download the itinerary as a PDF file.

**Response:** PDF file (Content-Disposition: attachment)

### GET `/api/pdf/itinerary/:tripId/preview` `Auth Required`
Preview the itinerary PDF inline in the browser.

**Response:** PDF file (Content-Disposition: inline)

---

## 12. Posts & Social

### POST `/api/post`
Create a social post.

**Body:**
```json
{
  "userId": "user-uuid",
  "caption": "Amazing sunset at Goa!",
  "mediaUrl": "https://...",
  "tripId": "trip-uuid",
  "placeId": "place-uuid"
}
```

### GET `/api/post`
Get all posts.

### GET `/api/post/:id`
Get a single post.

### PATCH `/api/post/:id`
Update a post.

### DELETE `/api/post/:id`
Delete a post.

### POST `/api/post/:id/like`
Like a post. Body: `{ "userId": "..." }`

### POST `/api/post/:id/comment`
Comment on a post. Body: `{ "userId": "...", "content": "..." }`

---

## 13. Geocoding

### GET `/api/geocoding/search?q=Mumbai`
Search for a location by address string.

### GET `/api/geocoding/autocomplete?q=Mum`
Get autocomplete suggestions as user types.

### GET `/api/geocoding/place-details?placeId=xxx`
Get detailed information about a place.

### POST `/api/geocoding/parse-maps-url`
Extract location data from a Google Maps URL.

**Body:**
```json
{
  "url": "https://maps.google.com/..."
}
```

---

## 14. Reviews

### POST `/api/reviews`
Create a review for a trip, place, or driver.

**Body:**
```json
{
  "userId": "user-uuid",
  "reviewedEntityId": "trip-uuid",
  "reviewedType": "trip",
  "rating": 4.5,
  "comment": "Great itinerary, well planned!"
}
```

### GET `/api/reviews/:entityId`
Get all reviews for an entity.

### PATCH `/api/reviews/:id`
Update a review.

### DELETE `/api/reviews/:id`
Delete a review.

---

## 15. Influencers

### POST `/api/influencer`
Create an influencer profile.

### GET `/api/influencer`
Get all influencers.

### GET `/api/influencer/:id`
Get influencer by ID.

### PATCH `/api/influencer/:id`
Update influencer profile.

### DELETE `/api/influencer/:id`
Delete influencer.

---

## 16. Seed & Scraping

> **Note:** `SEED_SECRET` is always required — every `/api/seed*` route fails closed
> (`403 Forbidden`) without a matching `x-seed-secret` header, regardless of environment. `/seed`,
> `/seed/amsterdam`, and `/seed/goa` additionally refuse to run at all when `NODE_ENV=production`.

### POST `/api/seed`
Seed the database with sample trip data.

```bash
curl -X POST http://localhost:3000/api/seed \
  -H "x-seed-secret: your-seed-secret"
```

### POST `/api/seed/amsterdam`
Seed Amsterdam trip data specifically. Same `x-seed-secret` rule applies.

### POST `/api/seed/youtube`
Seed a trip from a YouTube video URL. Body: `{ "url": "..." }`. Same `x-seed-secret` rule applies.

### POST `/api/scraper`
Scrape and save data from a URL. Body: `{ "url": "..." }`

### GET `/api/instagram-scraper/:username`
Scrape an Instagram profile.

### POST `/api/youtube-scraper`
Scrape a YouTube channel. Body: `{ "identifier": "..." }`

---

## 17. AI Service (FastAPI Direct)

**Base URL:** `http://localhost:8000`

These endpoints are normally called via the NestJS AI Gateway, but can be accessed directly.

**CORS:** Only requests from `ALLOWED_ORIGIN` (default: `http://localhost:3000`) are accepted.
**Rate limit:** 20 requests/minute per IP on generation endpoints.

### POST `/api/v1/generate-trip`

**Body:**
```json
{
  "destination": "Bali",
  "duration_days": 5,
  "budget": "mid-range",
  "interests": ["beaches", "culture"],
  "travel_style": "relaxed"
}
```

### POST `/api/v1/generate-agent-trip`

**Body:**
```json
{
  "destination": "Manali",
  "duration": 5,
  "budget_category": "mid-range",
  "trip_type": "family",
  "interests": ["adventure", "nature"],
  "travelers": 4,
  "client_name": "Sharma Family",
  "start_date": "2026-04-15",
  "special_requirements": "Elderly-friendly"
}
```

### POST `/api/v1/extract`

**Body:**
```json
{
  "url": "https://www.youtube.com/watch?v=xxx"
}
```

---

## Error Responses

All endpoints return standard HTTP error codes:

```json
{
  "statusCode": 400,
  "message": "Validation failed",
  "error": "Bad Request"
}
```

| Code | Meaning |
|------|---------|
| 400 | Bad Request — invalid body or params (unknown fields rejected by `forbidNonWhitelisted`) |
| 401 | Unauthorized — missing or invalid JWT |
| 403 | Forbidden — insufficient role or invalid seed secret |
| 404 | Not Found — resource doesn't exist |
| 429 | Too Many Requests — rate limit exceeded |
| 500 | Internal Server Error |
