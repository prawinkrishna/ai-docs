# Phase 1: Travel Agent Itinerary Studio

> **Status**: IMPLEMENTED
> **Completed**: 2026-02-28
> **Last Updated**: 2026-02-28

## Vision

Before building the full social travel marketplace, we're building **Phase 1** - a focused SaaS tool for travel agents to create professional, client-ready itineraries in minutes.

**Value Proposition for Agents:**
- Save time creating itineraries
- Improve presentation quality
- Respond faster to client inquiries
- Close bookings more efficiently

---

## Key Decisions

| Decision | Choice |
|----------|--------|
| App Structure | Integrated into Wander app under `/studio` routes |
| MVP Scope | Full editing included (activities, hotels, transport, pricing) |
| Branding Setup | Dedicated settings page at `/studio/settings` |

---

## User Flow

```
Agent Login
    ↓
/studio/create-itinerary
    ↓
Fill Form:
  - Client name, email, phone
  - Destination, dates, travelers
  - Budget level, trip type
  - Interests (multi-select)
    ↓
Click "Generate Itinerary"
    ↓
AI generates day-wise itinerary with:
  - Activities with times
  - Recommended hotels
  - Transport suggestions
  - Budget breakdown
    ↓
/studio/edit-itinerary/:id
    ↓
Edit:
  - Inline edit activities (title, description, time, duration)
  - Add/edit hotels (name, stars, room type, dates, cost)
  - Add/edit transport (type, route, time, operator, cost)
  - Edit pricing table (line items, quantities, rates)
  - Edit inclusions/exclusions
  - Add special notes
    ↓
Click "Export PDF"
    ↓
Professional PDF with:
  - Agency logo & branding
  - Day-wise itinerary
  - Accommodation table
  - Transport table
  - Pricing breakdown
  - Inclusions/Exclusions
  - Terms & Conditions
  - Payment Terms
```

---

## Technical Implementation

### Database Changes

**Agency Entity** - Add fields:
- `logoUrl`, `tagline`, `address`, `gstNumber`
- `termsAndConditions`, `cancellationPolicy`, `paymentTerms` (text)
- `bankDetails` (JSON)

**Trip Entity** - Add fields:
- `clientName`, `clientEmail`, `clientPhone`
- `accommodations` (JSON): hotel name, stars, room type, check-in/out, nights, cost
- `pricingBreakdown` (JSON): item, quantity, unit price, total
- `totalCost`, `taxAmount`, `grandTotal` (decimal)
- `validUntil` (date)
- `customTerms`, `specialNotes` (text)

### Backend Changes

**New PDF Module** (`src/pdf/`):
- Puppeteer-based HTML → PDF conversion
- Handlebars template for itinerary
- Endpoint: `GET /api/pdf/itinerary/:tripId`

**AI Enhancement**:
- New endpoint: `POST /api/ai/generate-agent-trip`
- Modified Gemini prompt for business output (hotels, transport, budget breakdown)

### Frontend Changes

**New Studio Module** (`src/app/pages/studio/`):

| Route | Component | Purpose |
|-------|-----------|---------|
| `/studio/create-itinerary` | CreateItineraryComponent | Structured form + AI generation |
| `/studio/edit-itinerary/:id` | EditItineraryComponent | Full itinerary editor |
| `/studio/settings` | StudioSettingsComponent | Agency branding setup |

**New Service**: `AgentService` for API calls

---

## Files to Create

```
backend/backend-travel/src/
├── pdf/
│   ├── pdf.module.ts
│   ├── pdf.service.ts
│   ├── pdf.controller.ts
│   └── templates/
│       └── itinerary.template.html

Wander-waypoints/src/app/
├── pages/studio/
│   ├── studio.module.ts
│   ├── studio-routing.module.ts
│   ├── create-itinerary/
│   │   ├── create-itinerary.component.ts
│   │   ├── create-itinerary.component.html
│   │   └── create-itinerary.component.scss
│   ├── edit-itinerary/
│   │   ├── edit-itinerary.component.ts
│   │   ├── edit-itinerary.component.html
│   │   └── edit-itinerary.component.scss
│   └── settings/
│       ├── settings.component.ts
│       ├── settings.component.html
│       └── settings.component.scss
├── core/service/
│   └── agent.service.ts
```

## Files to Modify

| File | Change |
|------|--------|
| `backend/backend-travel/src/agency/entities/agency.entity.ts` | Add branding fields |
| `backend/backend-travel/src/trip/entities/trip.entity.ts` | Add accommodations, pricing, client fields |
| `backend/ai-service/app/services/gemini_service.py` | New prompt for business itinerary |
| `backend/ai-service/app/models/schemas.py` | New response schemas |
| `Wander-waypoints/src/app/app-routing.module.ts` | Add studio routes |

---

## PDF Template Structure

```
┌─────────────────────────────────────────┐
│ [Logo]    Agency Name                   │
│           Tagline                       │
│           Phone | Email | Website       │
├─────────────────────────────────────────┤
│ TRIP TITLE                              │
│ Start Date - End Date | X Days/Y Nights │
│ Prepared for: Client Name               │
├─────────────────────────────────────────┤
│ Summary paragraph...                    │
├─────────────────────────────────────────┤
│ DAY 1: Theme                            │
│ ┌─────────────────────────────────────┐ │
│ │ 09:00-12:00 | Activity Title        │ │
│ │ Description text...                 │ │
│ │ 📍 Place Name                       │ │
│ └─────────────────────────────────────┘ │
│ ...more activities                      │
├─────────────────────────────────────────┤
│ ACCOMMODATION                           │
│ ┌────────┬───────┬──────────┬────────┐ │
│ │ Hotel  │ Nights│ Room     │ Dates  │ │
│ ├────────┼───────┼──────────┼────────┤ │
│ │ Name   │ 3     │ Deluxe   │ Feb 1-4│ │
│ └────────┴───────┴──────────┴────────┘ │
├─────────────────────────────────────────┤
│ TRANSPORT                               │
│ ┌──────┬────────────┬──────┬─────────┐ │
│ │ Type │ Route      │ Date │ Time    │ │
│ └──────┴────────────┴──────┴─────────┘ │
├─────────────────────────────────────────┤
│ PRICING                                 │
│ ┌────────────────────┬────┬─────┬────┐ │
│ │ Item               │ Qty│ Rate│ Amt│ │
│ ├────────────────────┼────┼─────┼────┤ │
│ │ Accommodation      │ 3  │ 5000│15K │ │
│ │ Transport          │ 1  │ 8000│ 8K │ │
│ ├────────────────────┴────┴─────┼────┤ │
│ │ Grand Total                   │23K │ │
│ └───────────────────────────────┴────┘ │
├─────────────────────────────────────────┤
│ INCLUSIONS          │ EXCLUSIONS        │
│ ✓ Accommodation     │ ✗ Flights         │
│ ✓ Breakfast         │ ✗ Personal exp    │
│ ✓ Transfers         │ ✗ Tips            │
├─────────────────────────────────────────┤
│ TERMS & CONDITIONS                      │
│ ...                                     │
├─────────────────────────────────────────┤
│ PAYMENT TERMS                           │
│ 50% advance at booking                  │
│ 50% before departure                    │
├─────────────────────────────────────────┤
│ Agency Address | GST: XXXXX             │
│ Quote valid until: Feb 15, 2026         │
└─────────────────────────────────────────┘
```

---

## Verification Checklist

- [ ] Database migrations applied
- [ ] `POST /api/ai/generate-agent-trip` returns structured itinerary
- [ ] `GET /api/pdf/itinerary/:tripId` downloads PDF
- [ ] `/studio/create-itinerary` - Form works, AI generates itinerary
- [ ] `/studio/edit-itinerary/:id` - All editing features work
- [ ] `/studio/settings` - Branding saved and reflected in PDF
- [ ] PDF contains all sections with correct data
- [ ] PDF has agency branding (logo, contact, T&C)

---

## What This Is NOT (Phase 1)

- No social features (follows, likes, comments)
- No public trip discovery
- No booking flow for travelers
- No payment integration
- No mobile app
- No traveler accounts (only agents)

These come in Phase 2+.

---

## Phase 1 Launch: Hidden Features

For Phase 1 launch, the following social marketplace features have been hidden (code preserved for Phase 2):

### Routes Hidden

| Feature | Route(s) |
|---------|----------|
| Home/Discovery | `/home` |
| Trip Feed | `/trip-feed` |
| Trip Details | `/trip-details/:id` |
| Place Details | `/place-details/:id` |
| AI Planner | `/ai-planner` |
| User Profiles | `/profile`, `/profile/:id`, `/profile/edit` |
| Settings | `/settings` |
| Bookings | `/booking` |
| Create Trip | `/create-trip` |
| Agency (old) | `/agency` |

### Routes Kept Active

| Route | Purpose |
|-------|---------|
| `/studio/*` | Itinerary Studio (create, edit, list, settings) |
| `/shared/:token` | Client-facing shared itinerary view |
| `/login`, `/auth` | Authentication |

### Files Modified

| File | Changes |
|------|---------|
| `Wander-waypoints/src/app/app-routing.module.ts` | Default route → `/studio`, Phase 2 routes commented out |
| `Wander-waypoints/src/app/components/navbar/navbar.component.html` | Nav simplified to Studio + Logout only |
| `Wander-waypoints/src/app/components/navbar/navbar.component.ts` | Search and create trip methods commented out |

---

## Rollback Instructions (Restore Phase 2 Features)

When ready to enable Phase 2 features, follow these steps:

### 1. Restore Routes (`app-routing.module.ts`)

**Uncomment the imports at the top:**
```typescript
import { UserProfileComponent } from './pages/user-profile/user-profile.component';
import { EditProfileComponent } from './pages/edit-profile.component';
import { SettingsComponent } from './pages/settings.component';
import { CreateTripComponent } from './pages/create-trip.component';
```

**Uncomment all routes in the "PHASE 2 ROUTES" section.**

**Change default route back:**
```typescript
{ path: '', redirectTo: '/home', pathMatch: 'full' }
```

**Update wildcard redirect:**
```typescript
{ path: '**', redirectTo: '/home' }
```

### 2. Restore Navbar (`navbar.component.html`)

Look for HTML comments marked `<!-- PHASE 2: ... -->` and uncomment:
- Home, Trips, AI Planner nav links
- Create Trip button
- Search bar
- Notifications button
- Profile, Bookings, Settings menu items
- Mobile menu equivalents

### 3. Restore Navbar Logic (`navbar.component.ts`)

Uncomment the sections marked with `// PHASE 2:` comments:
- Search functionality in constructor
- `displayFn()` method
- `onOptionSelected()` method
- `onCreateTrip()` method

---

## Change Log

| Date | Change | Files Modified |
|------|--------|----------------|
| 2026-02-01 | Hid Phase 2 features for Phase 1 launch | app-routing.module.ts, navbar.component.html, navbar.component.ts |
| (future) | Restore Phase 2 features | Same files |
