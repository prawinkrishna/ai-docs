# Database Schema

**Database:** PostgreSQL 14 (Docker)
**ORM:** TypeORM
**Connection:** `postgresql://<DB_USERNAME>:<DB_PASSWORD>@localhost:5432/traveldb`
(Credentials are set via environment variables in `.env`)

---

## Entity Relationship Overview

```
                    ┌──────────┐
                    │   User   │
                    └────┬─────┘
          ┌──────────┬───┴────┬───────────┬──────────┐
          ▼          ▼        ▼           ▼          ▼
      ┌───────┐ ┌───────┐ ┌───────┐ ┌────────┐ ┌────────┐
      │ Trip  │ │ Post  │ │Follow │ │Booking │ │Creator │
      └───┬───┘ └───┬───┘ └───────┘ └────────┘ │Profile │
    ┌─────┼─────┐   │                           └────────┘
    ▼     ▼     ▼   ▼
┌───────┐│  ┌────────┐
│TripPl.││  │Comment │
└───┬───┘│  └────────┘
    ▼    ▼       ▼
┌──────┐┌────────┐┌──────┐
│Place ││Itin.   ││ Like │
└──────┘│Transp. │└──────┘
        │Activity│
        │Rest.   │
        └────────┘

  ┌────────┐     ┌───────────┐     ┌────────┐
  │ Agency │     │ Influencer│     │ Review │
  └────────┘     └───────────┘     └────────┘
```

---

## Entities

### User

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| userId | UUID | PK, auto-generated | Unique user identifier |
| username | varchar | unique | Display name |
| email | varchar | unique | Login email |
| passwordHash | varchar | | Bcrypt hashed password (12 rounds) |
| bio | text | nullable | User bio |
| location | varchar | nullable | Location string |
| profileImage | varchar | nullable | Avatar URL |
| coverImage | varchar | nullable | Profile cover image URL |
| role | enum | default: EXPLORER | EXPLORER, TRAVELER, INFLUENCER, AGENCY_ADMIN, ADMIN |
| isPublicProfile | boolean | default: true | Whether profile is public |
| isEmailVerified | boolean | default: false | Email verification status |
| resetPasswordToken | varchar | nullable | Password reset token |
| resetPasswordExpires | timestamp | nullable | Reset token expiry |
| emailVerificationToken | varchar | nullable | Email verification token |
| emailVerificationExpires | timestamp | nullable | Verification token expiry |
| createdAt | timestamp | auto | Account creation date |
| updatedAt | timestamp | auto | Last update |

**Relations:**
- One-to-Many: Trip, Post, Like, Comment, Booking
- Many-to-Many: Agency (through join table)
- One-to-One: CreatorProfile

---

### Trip

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| tripId | UUID | PK, auto-generated | Trip identifier |
| userId | UUID | FK → User | Creator of the trip |
| agencyId | UUID | FK → Agency, nullable | Agency that created it |
| title | varchar | | Trip title |
| description | text | nullable | Trip description |
| startDate | date | nullable | Trip start date |
| endDate | date | nullable | Trip end date |
| isPublic | boolean | default: true | Public visibility |
| coverImage | varchar | nullable | Cover image URL |
| tripType | varchar | nullable | solo, couple, family, group |
| isBookable | boolean | default: false | Whether trip accepts bookings |
| pricePerPerson | decimal | nullable | Price per person |
| currency | varchar | default: INR | Currency code |
| totalSlots | int | nullable | Max booking slots |
| bookedSlots | int | default: 0 | Currently booked slots |
| accommodations | jsonb | nullable | Hotel/accommodation data |
| pricingBreakdown | jsonb | nullable | Detailed cost breakdown |
| transportSegments | jsonb | nullable | Transport data |
| totalCost | decimal | nullable | Total trip cost |
| clientName | varchar | nullable | Client name (agent trips) |
| clientEmail | varchar | nullable | Client email |
| clientPhone | varchar | nullable | Client phone |
| clientStatus | varchar | nullable | pending, approved, changes_requested |
| clientFeedback | text | nullable | Client feedback |
| shareToken | UUID | unique, nullable | Token for public sharing |
| isShared | boolean | default: false | Whether sharing is active |
| shareEditMode | varchar | nullable | view_only, suggest_edits, full_edit |
| shareExpiresAt | timestamp | nullable | Share link expiry |
| itineraryStatus | varchar | nullable | draft, finalized, approved |
| inclusions | text | nullable | What's included |
| exclusions | text | nullable | What's not included |
| likesCount | int | default: 0 | Number of likes |
| commentsCount | int | default: 0 | Number of comments |
| createdAt | timestamp | auto | Creation date |
| updatedAt | timestamp | auto | Last update |

**Relations:**
- Many-to-One: User, Agency
- One-to-Many: TripPlace, Activity, Restaurant, Itinerary, Post, Booking

---

### Place

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| placeId | UUID | PK, auto-generated | Place identifier |
| name | varchar | | Place name |
| address | varchar | nullable | Full address |
| latitude | decimal | | GPS latitude |
| longitude | decimal | | GPS longitude |
| category | varchar | nullable | restaurant, monument, beach, etc. |
| visitedBy | varchar[] | nullable | Array of user IDs who visited |
| rating | decimal | nullable | Average rating |
| description | text | nullable | Place description |
| image | varchar | nullable | Image URL |
| imageUrl | varchar | nullable | Alternate image URL |
| country | varchar | nullable | Country name |
| bookingUrl | varchar | nullable | External booking link |
| createdAt | timestamp | auto | Creation date |

**Relations:**
- One-to-Many: TripPlace, Post

---

### TripPlace (Junction)

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| tripPlaceId | UUID | PK, auto-generated | Junction identifier |
| tripId | UUID | FK → Trip | Trip reference |
| placeId | UUID | FK → Place | Place reference |
| order | int | nullable | Order within the trip |
| dayNumber | int | nullable | Which day (1, 2, 3...) |
| arrivalDate | date | nullable | Arrival at place |
| departureDate | date | nullable | Departure from place |
| startTime | varchar | nullable | Time slot start (HH:MM) |
| duration | int | nullable | Duration in minutes |
| transportMode | varchar | nullable | How to get here |
| travelDuration | int | nullable | Travel time in minutes |
| distanceFromPrev | decimal | nullable | Distance from previous stop (km) |
| travelTimeFromPrev | int | nullable | Travel time from prev (minutes) |

**Relations:**
- Many-to-One: Trip, Place

---

### Booking

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| bookingId | UUID | PK, auto-generated | Booking identifier |
| userId | UUID | FK → User | Booking user |
| tripId | UUID | FK → Trip | Booked trip |
| agencyId | UUID | FK → Agency, nullable | Agency owning the trip |
| travelDate | date | | Travel date |
| numberOfTravelers | int | | Number of travelers |
| travelerDetails | jsonb | nullable | Array of traveler info |
| contactName | varchar | | Primary contact name |
| contactEmail | varchar | | Contact email |
| contactPhone | varchar | | Contact phone |
| specialRequests | text | nullable | Special requirements |
| pricePerPerson | decimal | | Price per person |
| totalAmount | decimal | | Total booking amount |
| platformCommission | decimal | nullable | Platform fee (10%) |
| currency | varchar | default: INR | Currency code |
| status | enum | default: PENDING | PENDING, CONFIRMED, CANCELLED, COMPLETED, REFUNDED |
| paymentId | varchar | nullable | Payment gateway ID |
| paymentOrderId | varchar | nullable | Payment order ID |
| paymentStatus | varchar | nullable | Payment status |
| paidAt | timestamp | nullable | Payment timestamp |
| cancelledAt | timestamp | nullable | Cancellation timestamp |
| cancellationReason | text | nullable | Reason for cancellation |
| createdAt | timestamp | auto | Booking creation |
| updatedAt | timestamp | auto | Last update |

**Relations:**
- Many-to-One: User, Trip, Agency

---

### Agency

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| agencyId | UUID | PK, auto-generated | Agency identifier |
| name | varchar | | Agency name |
| description | text | nullable | Agency description |
| contactEmail | varchar | nullable | Business email |
| contactPhone | varchar | nullable | Business phone |
| websiteUrl | varchar | nullable | Website |
| logoUrl | varchar | nullable | Logo image URL |
| tagline | varchar | nullable | Short tagline |
| isVerified | boolean | default: false | Verified agency |
| gstNumber | varchar | nullable | GST registration number |
| termsAndConditions | text | nullable | Full T&C text |
| cancellationPolicy | text | nullable | Cancellation policy |
| paymentTerms | text | nullable | Payment terms text |
| bankDetails | jsonb | nullable | Bank account info |
| createdAt | timestamp | auto | Creation date |
| updatedAt | timestamp | auto | Last update |

**Relations:**
- Many-to-Many: User
- One-to-Many: Trip, Booking

---

### Itinerary

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | PK, auto-generated | Itinerary item ID |
| tripId | UUID | FK → Trip | Parent trip |
| time | varchar | nullable | Time slot (HH:MM) |
| title | varchar | | Activity title |
| description | text | nullable | Description |
| location | varchar | nullable | Location name |
| type | varchar | nullable | activity, food, stay |
| createdAt | timestamp | auto | Creation date |

---

### Transport

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| transportId | UUID | PK, auto-generated | Transport identifier |
| tripId | UUID | FK → Trip | Parent trip |
| type | varchar | | cab, bus, train, flight |
| driverId | varchar | nullable | Driver identifier |
| vehicleDetails | jsonb | nullable | Vehicle info (model, capacity) |
| transportCompany | varchar | nullable | Company name |

---

### Post

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| postId | UUID | PK, auto-generated | Post identifier |
| userId | UUID | FK → User | Author |
| influencerId | UUID | FK → Influencer, nullable | Linked influencer |
| placeId | UUID | FK → Place, nullable | Tagged place |
| tripId | UUID | FK → Trip, nullable | Tagged trip |
| instagramPostId | varchar | unique, nullable | Source Instagram post ID |
| caption | text | nullable | Post caption |
| mediaUrl | varchar | nullable | Image/video URL |
| instagramUrl | varchar | nullable | Original Instagram URL |
| likesCount | int | default: 0 | Number of likes |
| commentsCount | int | default: 0 | Number of comments |
| videoViewCount | int | default: 0 | Video view count |
| createdAt | timestamp | auto | Creation date |

---

### Comment

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| commentId | UUID | PK, auto-generated | Comment identifier |
| userId | UUID | FK → User | Author |
| postId | UUID | FK → Post | Parent post |
| content | text | | Comment text |
| likesCount | int | default: 0 | Number of likes |
| parentCommentId | UUID | FK → Comment, nullable | Parent comment (for nesting) |
| createdAt | timestamp | auto | Creation date |

---

### Like

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| likeId | UUID | PK, auto-generated | Like identifier |
| userId | UUID | FK → User | Who liked |
| postId | UUID | FK → Post, nullable | Liked post |
| commentId | UUID | FK → Comment, nullable | Liked comment |
| createdAt | timestamp | auto | When liked |

---

### Follow

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | PK, auto-generated | Follow identifier |
| followerId | UUID | FK → User | The follower |
| followingId | UUID | FK → User | The followed user |
| status | enum | default: PENDING | PENDING, ACCEPTED |
| createdAt | timestamp | auto | When followed |

---

### Review

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | PK, auto-generated | Review identifier |
| userId | UUID | FK → User | Reviewer |
| reviewedEntityId | UUID | | ID of reviewed entity |
| reviewedType | varchar | | trip, place, driver |
| rating | decimal | | 1-5 star rating |
| comment | text | nullable | Review text |
| createdAt | timestamp | auto | Creation date |

---

### Influencer

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| influencerId | UUID | PK, auto-generated | Influencer identifier |
| instagramId | varchar | unique | Instagram user ID |
| username | varchar | unique | Instagram username |
| fullName | varchar | nullable | Display name |
| biography | text | nullable | Bio |
| profilePicUrl | varchar | nullable | Profile picture |
| followersCount | int | default: 0 | Follower count |
| followingCount | int | default: 0 | Following count |
| externalUrl | varchar | nullable | External link |

---

### CreatorProfile

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | PK, auto-generated | Profile identifier |
| userId | UUID | FK → User, unique | Linked user (One-to-One) |
| commissionRate | decimal | default: 10 | Commission percentage |
| totalEarnings | decimal | default: 0 | Lifetime earnings |
| isVerifiedCreator | boolean | default: false | Verified creator badge |
| socialLinks | jsonb | nullable | `{ instagram, tiktok, youtube }` |

---

### Activity

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| activityId | UUID | PK, auto-generated | Activity identifier |
| tripId | UUID | FK → Trip | Parent trip |
| name | varchar | | Activity name |
| description | text | nullable | Description |
| startTime | timestamp | nullable | Start time |
| endTime | timestamp | nullable | End time |
| location | varchar | nullable | Location |
| bookingReference | varchar | nullable | Booking ref number |
| cost | decimal | nullable | Cost |
| activityType | varchar | nullable | Type of activity |

---

### Restaurant

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| restaurantId | UUID | PK, auto-generated | Restaurant identifier |
| tripId | UUID | FK → Trip | Parent trip |
| name | varchar | | Restaurant name |
| description | text | nullable | Description |
| reservationTime | timestamp | nullable | Reservation time |
| location | varchar | nullable | Location |
| cuisine | varchar | nullable | Cuisine type |
| bookingReference | varchar | nullable | Booking ref |
| cost | decimal | nullable | Estimated cost |
| rating | decimal | nullable | Rating |

---

### TripJam

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| jamId | UUID | PK, auto-generated | Jam session ID |
| tripId | UUID | FK → Trip | Trip being planned |
| hostUserId | UUID | FK → User | Session host |
| activeUserIds | UUID[] | | Users in session |
| votes | jsonb | | `{ placeId: voteCount }` |
| isActive | boolean | default: true | Whether session is live |
