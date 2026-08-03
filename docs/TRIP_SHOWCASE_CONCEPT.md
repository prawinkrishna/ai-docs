# Trip Showcase — Creative Concept Document

> **Status: not built yet.** This is a proposal, tracked as the "Shareable Itinerary Images"
> next-session TODO in project memory — scope locked, plan not yet written. Nothing in this doc
> describes current app behavior.
>
> **"Create journeys worth sharing."** — Wayera tagline
>
> This document defines how Wayera users will turn their trips into shareable visual content that markets the app organically.

---

## The Big Idea

Every trip planned on Wayera becomes a **shareable story**. Before the trip, it's hype. After the trip, it's a boast. Either way, it's beautiful content that makes people ask: *"How did you make that?"* — and the answer is always Wayera.

Three content modes:

| Mode | When | Emotion | Example |
|------|------|---------|---------|
| **Pre-Trip Hype** | Before departure | Excitement, FOMO | "I'M GOING TO BALI IN 14 DAYS" |
| **Live Journey** | During the trip | Adventure, envy | "Day 3: Exploring Ubud temples" |
| **Travel Boast** | After the trip | Pride, nostalgia | "7 days across Japan — here's everything" |

---

## Video/Reel Styles

### Style 1: "The Countdown" (Pre-Trip Hype)

**Vibe:** Energetic, anticipation, FOMO-inducing
**Best for:** Instagram Stories, Reels
**Duration:** 10-15 seconds

#### Storyboard:

```
FRAME 1 (0-2s)
┌─────────────────────┐
│                     │
│   ✈ icon animates   │
│   flying across     │
│                     │
│   "TRIP LOADING..." │
│   (typewriter text) │
│                     │
│                     │
│         wayera      │
└─────────────────────┘
Transition: Quick zoom burst

FRAME 2 (2-5s)
┌─────────────────────┐
│                     │
│  destination photo  │
│  (full bleed,       │
│   slowly zooming)   │
│                     │
│  ┌───────────────┐  │
│  │  BALI         │  │
│  │  INDONESIA    │  │
│  └───────────────┘  │
│                     │
└─────────────────────┘
Transition: Slide up reveal

FRAME 3 (5-8s)
┌─────────────────────┐
│                     │
│                     │
│    IN              │
│    14              │
│    DAYS            │
│    (giant number,   │
│     counting down)  │
│                     │
│  Mar 20 → Apr 3    │
│                     │
└─────────────────────┘
Transition: Scale + fade

FRAME 4 (8-12s)
┌─────────────────────┐
│  ┌──┐ ┌──┐ ┌──┐   │
│  │📍│ │🏨│ │📸│   │
│  │5 │ │3 │ │12│   │
│  │pl.│ │ho.│ │act│  │
│  └──┘ └──┘ └──┘   │
│                     │
│  "7 DAYS OF        │
│   ADVENTURE"       │
│                     │
│  @username          │
└─────────────────────┘
Transition: Fade to final

FRAME 5 (12-15s)
┌─────────────────────┐
│                     │
│  destination photo  │
│  (different angle)  │
│                     │
│  ┌───────────────┐  │
│  │ Plan yours at │  │
│  │  wayera.com   │  │
│  │   [QR CODE]   │  │
│  └───────────────┘  │
│       ── wayera     │
└─────────────────────┘
```

**Audio vibe:** Upbeat electronic, building anticipation (think: travel TikTok trending sounds)

---

### Style 2: "The Travel Boast" (Post-Trip Recap)

**Vibe:** Cinematic, nostalgic, "look what I did"
**Best for:** Instagram Reels, Facebook
**Duration:** 15-30 seconds

This is the signature feature. Users upload their own photos from the trip, and Wayera arranges them into a cinematic recap video that follows their itinerary.

#### Storyboard:

```
FRAME 1 (0-2s)
┌─────────────────────┐
│                     │
│  ✈ ─ ─ ─ ─ ─ ─ ✈  │
│  Mumbai      Bali   │
│                     │
│  "BALI 2026"       │
│  (fade in, elegant) │
│                     │
│  7 days · 5 cities  │
│  · 12 places        │
│         ── wayera   │
└─────────────────────┘
Transition: Page turn / dissolve

FRAME 2 (2-5s) — DAY 1
┌─────────────────────┐
│  DAY 1              │
│  ┌─────────────────┐│
│  │                 ││
│  │  USER'S PHOTO   ││
│  │  (from Kuta     ││
│  │   Beach)        ││
│  │                 ││
│  │  Ken Burns zoom ││
│  └─────────────────┘│
│  📍 Kuta Beach      │
│  "First sunset"     │
└─────────────────────┘
Transition: Smooth slide left

FRAME 3 (5-8s) — DAY 2-3
┌─────────────────────┐
│  DAY 2-3            │
│  ┌────┐  ┌────┐    │
│  │    │  │    │    │
│  │photo│  │photo│   │
│  │ 1  │  │ 2  │    │
│  └────┘  └────┘    │
│     ┌────┐          │
│     │photo│          │
│     │ 3  │          │
│     └────┘          │
│  📍 Ubud · Tegallalang│
└─────────────────────┘
Transition: Cross dissolve

FRAME 3.5 (inserted) — TRANSPORT TRANSITION
┌─────────────────────┐
│                     │
│  Ubud               │
│    ●─ ─ ─ 🚗─ ─ ●  │
│              Nusa   │
│              Penida │
│                     │
│     ── 1h 45m ──    │
│                     │
└─────────────────────┘
Car icon animates along dotted path.
Duration: 1.5-2 seconds.
Transport type auto-detected from
trip.transportSegments or
tripPlace.transportMode.

Icons by transport type:
  ✈  flight (curved arc path)
  🚅 train (straight rail path)
  🚗 car/bus (winding road path)
  ⛴  ferry (wavy path, blue tint)
  🚶 walking (short dotted line)

FRAME 4 (8-11s) — DAY 4-5
┌─────────────────────┐
│  DAY 4-5            │
│  ┌─────────────────┐│
│  │                 ││
│  │  FULL BLEED     ││
│  │  USER PHOTO     ││
│  │  (best shot)    ││
│  │                 ││
│  └─────────────────┘│
│  📍 Nusa Penida     │
│  "The one everyone  │
│   asks about"       │
└─────────────────────┘
Transition: Zoom through

FRAME 5 (11-13s) — MONTAGE
┌─────────────────────┐
│  ┌──┐┌──┐┌──┐┌──┐  │
│  │  ││  ││  ││  │  │
│  │p1││p2││p3││p4│  │
│  │  ││  ││  ││  │  │
│  └──┘└──┘└──┘└──┘  │
│  (rapid photo grid, │
│   0.5s each,        │
│   all trip photos)  │
│                     │
│                     │
└─────────────────────┘
Transition: Fade to black

FRAME 6 (13-15s) — FINALE
┌─────────────────────┐
│                     │
│  "BALI WAS A       │
│   DREAM"           │
│  (or user's custom  │
│   caption)          │
│                     │
│  Planned with       │
│  wayera ✦           │
│  [QR CODE]          │
│                     │
└─────────────────────┘
```

**How photos get in:**
- User uploads photos to each day/place in their itinerary (new feature needed)
- Or: user selects photos from phone gallery, Wayera maps them to places by date/location metadata
- Fallback: if no user photos, use place stock images from the itinerary data (`place.imageUrl`)

**Audio vibe:** Chill lo-fi, cinematic ambient, or trending reel audio

---

### Style 3: "The Itinerary Film" (Informative + Aesthetic)

**Vibe:** Clean, informative, satisfying to watch
**Best for:** Instagram Reels, YouTube Shorts
**Duration:** 15-20 seconds

Shows the actual travel plan as a visual journey — map routes, place cards, timeline.

#### Storyboard:

```
FRAME 1 (0-3s) — MAP OVERVIEW
┌─────────────────────┐
│                     │
│    ╭─── MAP ───╮    │
│    │  route    │    │
│    │  animated │    │
│    │  dotted   │    │
│    │  line     │    │
│    ╰───────────╯    │
│                     │
│  "MY JAPAN TRIP"    │
│  7 Days · Oct 2026  │
└─────────────────────┘
The dotted route line animates from origin
to each destination sequentially.
Transition: Zoom into first pin

FRAME 2 (3-6s) — PLACE CARD STACK
┌─────────────────────┐
│  DAY 1-2 · TOKYO    │
│  ┌─────────────────┐│
│  │  [place photo]  ││
│  │                 ││
│  ├─────────────────┤│
│  │ Shibuya Crossing││
│  │ Tsukiji Market  ││
│  │ TeamLab         ││
│  │ ★ 4.8           ││
│  └─────────────────┘│
│                     │
└─────────────────────┘
Cards stack/fan in from the side.
Transition: Slide to next city

FRAME 3 (6-9s) — PLACE CARD STACK
┌─────────────────────┐
│  DAY 3-4 · KYOTO    │
│  ┌─────────────────┐│
│  │  [place photo]  ││
│  │                 ││
│  ├─────────────────┤│
│  │ Fushimi Inari   ││
│  │ Arashiyama      ││
│  │ Kinkaku-ji      ││
│  │ ★ 4.9           ││
│  └─────────────────┘│
│                     │
└─────────────────────┘
Transition: Slide to next

FRAME 4 (9-12s) — PLACE CARD STACK
┌─────────────────────┐
│  DAY 5-7 · OSAKA    │
│  ┌─────────────────┐│
│  │  [place photo]  ││
│  │                 ││
│  ├─────────────────┤│
│  │ Dotonbori       ││
│  │ Osaka Castle    ││
│  │ Nara Day Trip   ││
│  │ ★ 4.7           ││
│  └─────────────────┘│
│                     │
└─────────────────────┘
Transition: Zoom out to summary

FRAME 5 (12-15s) — TRIP SUMMARY
┌─────────────────────┐
│                     │
│  JAPAN 2026         │
│  ━━━━━━━━━━━━━━━━   │
│  3 Cities           │
│  12 Places          │
│  7 Days             │
│  ━━━━━━━━━━━━━━━━   │
│                     │
│  Plan yours →       │
│  wayera.com [QR]    │
│         ── wayera   │
└─────────────────────┘
```

**Audio vibe:** Satisfying UI sounds / gentle ambient

---

### Style 4: "The Polaroid Drop" (Aesthetic + Personal)

**Vibe:** Casual, authentic, scrapbook-feel
**Best for:** Instagram Stories, casual sharing
**Duration:** 10-12 seconds

```
FRAME 1 (0-2s)
┌─────────────────────┐
│                     │
│    (empty table     │
│     texture bg)     │
│                     │
│    "my trip to..."  │
│    (handwriting     │
│     font, animated  │
│     writing)        │
│                     │
│                     │
└─────────────────────┘

FRAME 2-4 (2-8s) — PHOTOS DROP IN
┌─────────────────────┐
│  ┌────────┐         │
│  │ photo  │ ↗       │
│  │   1    │  rotated│
│  │        │  -5deg  │
│  ├────────┤         │
│  │ Kuta ♡ │ ┌──────┐│
│  └────────┘ │photo ││
│       ┌─────│  2   ││
│       │photo├──────┤│
│       │  3  │Ubud ♡││
│       └─────└──────┘│
└─────────────────────┘
Each polaroid drops in with a satisfying
*thud* sound, slightly rotated, scattered.
User photos or place images inside.

FRAME 5 (8-10s) — ALL PHOTOS + LABEL
┌─────────────────────┐
│  ┌────┐  ┌────┐    │
│  │ p1 │  │ p2 │    │
│  └────┘  └────┘    │
│     ┌────┐  ┌────┐ │
│     │ p3 │  │ p4 │ │
│     └────┘  └────┘ │
│                     │
│  "BALI 2026"       │
│  @username          │
│  made with wayera   │
└─────────────────────┘

FRAME 6 (10-12s) — CTA
┌─────────────────────┐
│                     │
│  (all photos blur)  │
│                     │
│  "Plan your own"    │
│    wayera.com       │
│     [QR CODE]       │
│                     │
│                     │
└─────────────────────┘
```

**Audio vibe:** Polaroid camera shutter sounds + gentle acoustic

---

## The User Journey

### Flow 1: Pre-Trip (Hype Mode)

```
User creates trip on Wayera
         │
         ▼
Trip Details Page → clicks ✨ "Create Showcase" button
         │
         ▼
┌─────────────────────────────────────────┐
│         SHOWCASE CREATOR                │
│                                         │
│  What do you want to share?             │
│  ┌──────┐  ┌──────┐  ┌──────┐         │
│  │ HYPE │  │BOAST │  │FILM  │         │
│  │ pre- │  │ post-│  │ itin-│         │
│  │ trip │  │ trip │  │ erary│         │
│  └──────┘  └──────┘  └──────┘         │
│                                         │
│  Select template → Countdown / Film     │
│  Select format  → Story / Reel / Post   │
│  Customize      → toggle info on/off    │
│  Preview        → see it play           │
│  Download       → save to device        │
│  Share          → open Instagram/FB     │
│                                         │
└─────────────────────────────────────────┘
```

### Flow 2: Post-Trip (Travel Boast)

```
User returns from trip
         │
         ▼
Opens trip on Wayera → clicks ✨ "Create Showcase"
         │
         ▼
Selects "BOAST" mode
         │
         ▼
┌─────────────────────────────────────────┐
│         ADD YOUR PHOTOS                 │
│                                         │
│  Day 1 - Kuta Beach                     │
│  [+ Add photos] → picks from gallery    │
│                                         │
│  Day 2 - Ubud                           │
│  [+ Add photos] → picks from gallery    │
│                                         │
│  Day 3 - Nusa Penida                    │
│  [+ Add photos] → picks from gallery    │
│                                         │
│  ──── or ────                           │
│  [Auto-detect from gallery]             │
│  (matches photos by date/GPS to         │
│   itinerary places)                     │
│                                         │
└─────────────────────────────────────────┘
         │
         ▼
Select template → Travel Boast / Polaroid Drop
         │
         ▼
Add a caption → "Bali was a dream"
         │
         ▼
Preview → Download → Share to Instagram
```

---

## What Makes People Share This

### The Psychology

1. **Identity signaling** — "I'm the kind of person who travels to Bali." The content makes them look adventurous, aspirational, well-planned.

2. **FOMO creation** — Countdown templates make friends jealous. "IN 14 DAYS" is a flex.

3. **Effort-free aesthetic** — Users get Instagram-quality content without design skills. The templates do the heavy lifting.

4. **Nostalgia trigger** — Post-trip boasts are emotional. Seeing your photos arranged beautifully makes you want to share and relive.

5. **Social proof** — "7 days, 12 places, 3 cities" — concrete numbers make trips sound impressive and well-organized.

### Why They Won't Just Screenshot

The video/reel format is key. Static screenshots don't perform on Instagram — reels get 2-3x the reach. By generating actual video content with transitions, music sync, and cinematic framing, we give users something they genuinely can't make themselves in 30 seconds.

### The Wayera Marketing Loop

```
User creates trip
    │
    ▼
Generates showcase video
    │
    ▼
Posts to Instagram/Facebook
    │
    ▼
Friends see beautiful travel content
    │
    ▼
Notice "made with wayera" + QR code
    │
    ▼
Scan QR / visit wayera.com
    │
    ▼
Sign up → Create their own trip → Generate showcase → Post...
    │
    ╰────────── VIRAL LOOP ──────────────╯
```

---

## Example Scenarios

### Scenario 1: Priya's Bali Countdown
Priya just booked a 7-day Bali trip through Wayera. She's excited and wants to post about it.

She opens her trip → taps "Create Showcase" → picks **Countdown** template → Story format. The preview shows a gorgeous reel: plane animation, Bali beach photo zooming in, giant "IN 23 DAYS" text, then her trip stats (5 places, 3 hotels, 7 days), ending with the Wayera QR code.

She downloads it, opens Instagram, posts it as a Story. 47 friends view it. 3 DM her asking "what app is that?" She sends them to wayera.com.

### Scenario 2: Rahul's Japan Recap
Rahul just came back from a 10-day Japan trip. He has 200+ photos on his phone.

He opens his trip on Wayera → taps "Create Showcase" → picks **Travel Boast** mode. Wayera shows his itinerary day by day and asks him to add photos. He picks 2-3 best photos per city. Wayera generates a 20-second cinematic reel: Tokyo → Kyoto → Osaka, with his actual photos, smooth transitions, day labels, and a "Japan was incredible" caption at the end.

He posts it as an Instagram Reel. It gets 500+ views because reels with travel content perform well. The "made with wayera" watermark is visible but tasteful. 12 people scan the QR code.

### Scenario 3: Maya's Quick Story
Maya is on Day 3 of her Kerala trip. She wants to share a quick story.

She opens her trip → "Create Showcase" → picks **Polaroid Drop** → Story format → selects just today's photos. Gets a 10-second polaroid-style animation. Posts it. Quick, easy, aesthetic.

---

## Visual Language & Brand Integration

### How Wayera Appears in Content

The branding is **subtle but scannable**:

```
┌─────────────────────────────────────────┐
│                                         │
│           (main content)                │
│                                         │
│                                         │
│                                         │
│                                         │
│                                         │
│  ─────────────────────────────────────  │
│  wayera ✦              [QR] [QR] [QR]  │
│  Plan your trip →       [QR] [QR] [QR]  │
│  wayera.com             [QR] [QR] [QR]  │
└─────────────────────────────────────────┘

Branding bar: ~10-12% of frame height
Logo: small, clean, bottom-left
QR code: bottom-right, links to the trip or wayera.com
CTA: "Plan your trip at wayera.com"
```

**Rules:**
- Branding never covers the main content
- QR code always present (this is the conversion mechanism)
- Logo uses the Wayera mint green (#48BB78) on dark, white on light
- "made with wayera" can be toggled off by user (but on by default)
- No aggressive watermarks — if it looks spammy, people won't share it

### Color Usage in Templates

| Element | Color | Token |
|---------|-------|-------|
| Accent badges, pills | Mint Green | #48BB78 |
| Text overlays | White on dark bg, Charcoal on light bg | #FFFFFF / #2D3748 |
| CTA buttons/links | Ocean Blue | #4299E1 |
| Day labels | Mint Green pill | #48BB78 bg, white text |
| Photo borders (Polaroid) | White | #FFFFFF |
| QR code | Dark on light, light on dark | auto-contrast |

### Typography in Videos

| Use | Font | Weight | Size (at 1080w) |
|-----|------|--------|-----------------|
| Trip title | Playfair Display | Bold (700) | 56-72px |
| Destination name | Inter | Semibold (600) | 36-48px |
| Countdown number | Bebas Neue | Regular | 120-180px |
| Day labels | Inter | Medium (500) | 24-32px |
| Place names | Inter | Regular (400) | 20-28px |
| Handwriting (Polaroid) | Caveat | Regular | 24-32px |
| Branding | Inter | Medium (500) | 16-20px |

---

## Transport Transitions (Between Destinations)

Every time the video moves from one city/destination to another, we show an **animated transport transition** instead of a plain crossfade. The transport type is pulled from existing trip data (`transportSegments.type` or `tripPlace.transportMode`).

### Transport Icons & Path Styles

| Transport | Icon | Path Style | Animation |
|-----------|------|------------|-----------|
| Flight | ✈ | Curved arc (parabola) | Plane follows arc, dotted trail appears behind |
| Train | 🚅 | Straight line with tick marks | Train slides along rail |
| Car / Bus | 🚗 / 🚌 | Slightly curved / winding | Car drives along road |
| Ferry / Boat | ⛴ | Wavy line over blue tint | Boat bobs along waves |
| Walking | 🚶 | Short dotted line | Footstep dots appear one by one |

### Two Visual Modes

**Mode 1: Map-Based (Cinematic)**
```
┌─────────────────────────────────┐
│                                 │
│      (stylized map bg,          │
│       muted colors,             │
│       no labels except          │
│       origin + destination)     │
│                                 │
│    Mumbai ●                     │
│            ╲  ✈                 │
│             ╲   →               │
│              ╲                  │
│               ● Bali            │
│                                 │
│         4h 30m                  │
│                                 │
└─────────────────────────────────┘
- Uses lat/lng from Place entity to position dots
- Stylized map (not Google Maps — generated SVG
  with landmass outlines, brand colors)
- Used in: Itinerary Film template
```

**Mode 2: Clean Icon-Based (Modern)**
```
┌─────────────────────────────────┐
│                                 │
│                                 │
│   Mumbai  ── ── ✈ ── ──  Bali  │
│                                 │
│            4h 30m               │
│                                 │
│                                 │
└─────────────────────────────────┘
- Flat colored background (charcoal or gradient)
- City names in Inter Semibold
- Icon animates from left to right
- Duration text fades in below
- Used in: Travel Boast, Countdown, Polaroid Drop
```

### Data Source

Already available in the trip model:
- `trip.transportSegments[]` → `{ type: "flight", route: "Mumbai-Bali", date, time }`
- `tripPlace.transportMode` → fallback if no segment exists
- `place.latitude`, `place.longitude` → for map positioning

If no transport data exists for a segment, default to ✈ for international, 🚗 for same-country.

---

## Photo Management (New Capability Needed)

For the "Travel Boast" mode to work, users need a way to attach their own photos to trips. This is a prerequisite feature.

### Option A: Per-Place Photo Upload
- On the trip details page, each place/activity gets an "Add Photos" button
- User uploads 1-5 photos per place
- Photos stored in `/uploads/trip-photos/{tripId}/{placeId}/`
- Simple, maps directly to itinerary structure

### Option B: Bulk Upload + Auto-Sort
- User dumps all trip photos at once
- Wayera reads EXIF date/GPS from each photo
- Matches photos to itinerary places by date + proximity
- User reviews/adjusts the mapping
- More magical UX, but more complex to build

### Recommendation: Start with Option A (explicit upload per place), add Option B later as a "smart" enhancement.

---

## AI Design Agent — Every Template is Unique

Instead of fixed templates that everyone uses (leading to template fatigue), an **AI agent generates a completely unique design** for every showcase. No two videos ever look the same.

### How It Works

```
User clicks "Create Showcase"
        │
        ▼
AI AGENT receives trip context:
┌─────────────────────────────────────────┐
│  Trip Data:                             │
│  - Destination: Bali, Indonesia         │
│  - Season: Summer (June)                │
│  - Duration: 7 days                     │
│  - Places: beaches, temples, rice       │
│    terraces, waterfalls                  │
│  - Transport: flight + car + boat       │
│  - Photos: sunset, temple, beach (if    │
│    uploaded)                            │
│  - Trip type: couple                    │
│  - Mood: (user can optionally pick)     │
│    romantic / adventure / chill / party  │
└─────────────────────────────────────────┘
        │
        ▼
AI ANALYZES DESTINATION DNA
┌─────────────────────────────────────────┐
│  Bali = tropical island                 │
│                                         │
│  Color palette → warm sunset tones:     │
│    coral, golden amber, soft cream,     │
│    palm green                           │
│                                         │
│  Typography → relaxed elegance:         │
│    Playfair Display + Lora              │
│                                         │
│  Decorative elements →                  │
│    palm leaf borders, wave patterns,    │
│    tropical flower accents              │
│                                         │
│  Photo treatment →                      │
│    golden hour color grading,           │
│    soft vignette                        │
│                                         │
│  Transitions →                          │
│    wave wipe, slow dissolve             │
│                                         │
│  Layout →                               │
│    organic, asymmetric, flowing         │
│                                         │
└─────────────────────────────────────────┘
        │
        ▼
AI GENERATES UNIQUE HTML/CSS TEMPLATE
        │
        ▼
Puppeteer renders → unique image/video
```

### Destination DNA — What the AI Understands

The AI has a deep understanding of visual identity for different destinations:

```
BALI / TROPICAL
├── Colors: coral, amber, palm green, cream
├── Fonts: elegant serif + relaxed sans
├── Elements: palm leaves, waves, frangipani flowers
├── Photo style: golden hour, warm filter
├── Vibe: relaxed luxury
└── Transitions: wave wipe, slow dissolve

JAPAN / MINIMAL
├── Colors: white, soft pink, charcoal, red accent
├── Fonts: clean geometric sans + thin serif
├── Elements: cherry blossom petals, torii gate silhouette, zen circles
├── Photo style: clean, high contrast, slightly desaturated
├── Vibe: serene precision
└── Transitions: paper slide, ink wash dissolve

EUROPE / CLASSIC
├── Colors: muted navy, burgundy, gold, cream
├── Fonts: classic serif (Cormorant) + refined sans
├── Elements: vintage stamps, postcard borders, map illustrations
├── Photo style: film grain, vintage color grading
├── Vibe: timeless wanderlust
└── Transitions: page turn, vintage fade

INDIA / VIBRANT
├── Colors: saffron, turquoise, magenta, gold
├── Fonts: bold display + warm geometric
├── Elements: mandala patterns, rangoli borders, chai texture
├── Photo style: vivid saturation, rich contrast
├── Vibe: colorful chaos (controlled)
└── Transitions: kaleidoscope, color burst

NORDIC / MOODY
├── Colors: slate blue, forest green, fog grey, ice white
├── Fonts: strong sans-serif (Montserrat) + minimal
├── Elements: aurora patterns, pine tree silhouettes, snowflake accents
├── Photo style: moody, high contrast, blue tones
├── Vibe: dramatic nature
└── Transitions: fog roll, slow zoom

MIDDLE EAST / LUXE
├── Colors: gold, deep bronze, sand, midnight blue
├── Fonts: geometric modern (Didot) + elegant thin
├── Elements: geometric Islamic patterns, arch frames, desert gradients
├── Photo style: warm golden tones, high clarity
├── Vibe: opulent adventure
└── Transitions: geometric reveal, golden fade

ADVENTURE / MOUNTAINS
├── Colors: earthy brown, pine green, sky blue, rock grey
├── Fonts: rugged slab serif + condensed bold
├── Elements: mountain silhouettes, compass rose, topographic lines
├── Photo style: HDR, dramatic skies, high clarity
├── Vibe: raw adventure
└── Transitions: parallax mountain layers, vertical reveal
```

### AI Generation Architecture

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│              │     │              │     │              │
│  TRIP DATA   │────▶│  AI SERVICE  │────▶│  TEMPLATE    │
│  (NestJS)    │     │  (FastAPI +  │     │  RENDERER    │
│              │     │  OpenRouter) │     │  (Puppeteer) │
│  - places    │     │              │     │              │
│  - dates     │     │  Analyzes    │     │  Renders     │
│  - transport │     │  destination │     │  HTML/CSS    │
│  - photos    │     │  + generates │     │  → PNG/MP4   │
│  - mood      │     │  HTML/CSS    │     │              │
│              │     │              │     │              │
└──────────────┘     └──────────────┘     └──────────────┘
```

**Step 1 — NestJS sends trip context to AI service:**
```json
{
  "destination": "Bali, Indonesia",
  "region": "southeast_asia",
  "season": "summer",
  "tripType": "couple",
  "duration": 7,
  "places": ["Kuta Beach", "Ubud Temple", "Tegallalang", "Nusa Penida"],
  "placeCategories": ["beach", "temple", "nature", "island"],
  "transportModes": ["flight", "car", "boat"],
  "hasUserPhotos": true,
  "photoUrls": ["...", "..."],
  "userMood": "romantic",
  "format": "story",
  "contentMode": "travel_boast"
}
```

**Step 2 — AI service (OpenRouter) generates a unique design:**

The AI receives a system prompt with:
- Design system rules (spacing, sizing constraints for each format)
- Component library (available layout blocks, photo frames, text blocks, decorative elements)
- Typography pairing rules (which fonts work together)
- Color harmony rules (complementary, analogous, triadic palettes)
- The destination DNA database (region → visual identity mapping)
- Accessibility constraints (contrast ratios, text legibility)

The AI outputs structured JSON describing the design:
```json
{
  "palette": {
    "primary": "#E8734A",
    "secondary": "#F5E6D3", 
    "accent": "#2D5F3E",
    "text": "#2D3748",
    "textLight": "#FFFFFF"
  },
  "typography": {
    "heading": "Playfair Display",
    "body": "Lora",
    "accent": "Caveat"
  },
  "frames": [
    {
      "type": "intro",
      "layout": "hero_fullbleed",
      "photoFrame": "soft_vignette",
      "textPosition": "bottom_gradient",
      "decorativeElements": ["palm_leaf_corner_top_right", "wave_border_bottom"],
      "transition": "wave_wipe"
    },
    {
      "type": "day_highlight",
      "layout": "asymmetric_split_60_40",
      "photoFrame": "rounded_organic",
      "decorativeElements": ["frangipani_scatter"],
      "transition": "slow_dissolve"
    },
    {
      "type": "transport",
      "style": "icon_minimal",
      "pathStyle": "wavy",
      "bgGradient": ["#E8734A", "#F5E6D3"]
    },
    {
      "type": "montage",
      "layout": "scattered_polaroid",
      "rotation": "organic_random",
      "decorativeElements": ["tropical_tape"],
      "transition": "zoom_through"
    },
    {
      "type": "finale",
      "layout": "centered_minimal",
      "bgStyle": "blurred_photo_overlay",
      "decorativeElements": ["wave_border_top"],
      "captionFont": "Caveat"
    }
  ],
  "photoTreatment": {
    "filter": "golden_hour",
    "saturation": 1.1,
    "warmth": 1.15,
    "vignette": 0.3
  },
  "animation": {
    "kenBurnsIntensity": "subtle",
    "textEntrance": "fade_up",
    "elementEntrance": "drift_in"
  }
}
```

**Step 3 — Template Renderer builds HTML/CSS from the design spec:**

A renderer takes the AI's design JSON + trip data and constructs the full HTML/CSS. This is NOT the AI writing raw HTML (which would be unreliable) — it's the AI selecting from a **component library** and the renderer assembling them.

```
AI Design JSON  +  Trip Data  +  Component Library
       │                │               │
       ▼                ▼               ▼
    ┌─────────────────────────────────────┐
    │         TEMPLATE ASSEMBLER          │
    │                                     │
    │  Picks layout components            │
    │  Applies AI color palette           │
    │  Loads AI-selected fonts            │
    │  Places photos with AI filters      │
    │  Adds decorative SVG elements       │
    │  Sets animation keyframes           │
    │  Injects trip text data             │
    │                                     │
    │  Outputs: complete HTML/CSS page    │
    └─────────────────────────────────────┘
       │
       ▼
    Puppeteer renders → unique image/video
```

### The Component Library (What AI Picks From)

The AI doesn't generate from nothing — it selects and combines from a curated library:

**Layout Blocks:**
- `hero_fullbleed` — full-screen photo with text overlay
- `asymmetric_split_60_40` — photo left, text right (or flipped)
- `centered_card` — floating card over blurred background
- `grid_mosaic` — 3-4 photos in varied grid
- `scattered_polaroid` — rotated photo frames
- `vertical_stack` — clean stacked sections
- `diagonal_split` — angled photo/text divide

**Photo Frames:**
- `none` (full bleed)
- `rounded_organic` (soft rounded corners)
- `polaroid` (white border + caption space)
- `film_strip` (sprocket hole borders)
- `circle_crop` (circular with border)
- `arch_frame` (arched top)
- `torn_edge` (paper tear effect)

**Decorative Elements (SVG):**
- Tropical: palm leaves, frangipani, waves, monstera
- Asian: cherry blossoms, torii gate, lanterns, bamboo
- European: stamps, postmarks, compass, vintage borders
- Mountain: peaks silhouette, pine trees, compass rose, topo lines
- Desert: geometric patterns, arch shapes, sand dunes
- Urban: skyline silhouette, subway lines, neon accents
- Universal: dotted lines, arrows, stars, dividers

**Photo Filters:**
- `golden_hour` — warm, slightly orange
- `film_grain` — vintage analog look
- `high_contrast` — dramatic, moody
- `pastel_fade` — soft, washed out
- `vivid` — saturated, punchy
- `moody_blue` — cool, desaturated
- `clean` — no filter, natural

**Transitions (for video):**
- `wave_wipe`, `page_turn`, `dissolve`, `slide_left`
- `zoom_through`, `fog_roll`, `ink_wash`
- `geometric_reveal`, `parallax_layers`, `color_burst`

### What Makes This Better Than Fixed Templates

| Fixed Templates | AI-Generated |
|----------------|-------------|
| 5-6 options, everyone uses the same ones | Infinite variations, every video unique |
| Bali video looks same as Japan video | Bali gets tropical vibes, Japan gets minimal zen |
| Template fatigue after a few months | Always fresh — AI evolves with trends |
| One-size-fits-all colors | Colors matched to destination culture |
| Generic decorative elements | Region-specific visual identity |
| Influencers recognize "that's a Wayera template" | Every output looks custom-designed |

### Mood Selection (Optional User Input)

Users can optionally guide the AI's direction:

```
┌─────────────────────────────────────────┐
│  How should your showcase feel?         │
│  (optional — AI picks if you skip)      │
│                                         │
│  ┌────────┐ ┌────────┐ ┌────────┐     │
│  │Cinematic│ │  Fun   │ │Romantic│     │
│  │ 🎬     │ │  🎉    │ │  💕    │     │
│  └────────┘ └────────┘ └────────┘     │
│  ┌────────┐ ┌────────┐ ┌────────┐     │
│  │ Moody  │ │ Luxury │ │  Raw   │     │
│  │  🌙   │ │  ✨    │ │  🏔    │     │
│  └────────┘ └────────┘ └────────┘     │
│                                         │
│  Or describe it:                        │
│  ┌─────────────────────────────────┐   │
│  │ "dark and dramatic, like a      │   │
│  │  movie trailer"                 │   │
│  └─────────────────────────────────┘   │
│                                         │
└─────────────────────────────────────────┘
```

The mood is sent to the AI as part of the context. If the user skips, the AI infers mood from the destination and trip type.

### "Regenerate" — Don't Like It? Get a New One

Since every design is AI-generated, users can hit **"Regenerate"** to get a completely different design for the same trip:

```
┌───────────────────────────────────┐
│                                   │
│  [Preview of generated design]    │
│                                   │
│  ┌──────────┐  ┌──────────────┐  │
│  │ 🔄 Regen │  │ ✓ Use This   │  │
│  └──────────┘  └──────────────┘  │
│                                   │
│  Generation 2 of 5 (free tier)   │
│                                   │
└───────────────────────────────────┘
```

Free users: 3 regenerations per showcase. Influencer/agency tier: unlimited.

### Trending Design Styles

The AI can also follow **current design trends**. The system prompt is updated periodically with what's trending on Instagram:

```
CURRENT TRENDS (updated monthly):
- "Clean girl aesthetic" → minimal, beige/cream, thin serif
- "Aura gradient" → soft colorful gradients, dreamy blur
- "Film dump" → analog film grain, casual layout, handwriting
- "Dark academia" → moody, sepia, classical fonts
- "Dopamine decor" → bold colors, maximalist, fun shapes
```

When an influencer picks a mood or describes a style, the AI maps it to current visual trends — keeping every showcase looking fresh and modern.

### Quality Guardrails

AI-generated designs need guardrails to ensure quality:

| Guardrail | How |
|-----------|-----|
| **Contrast check** | Text must have WCAG AA contrast against background |
| **Layout validation** | Elements can't overlap or overflow frame dimensions |
| **Font limit** | Max 3 fonts per design (heading, body, accent) |
| **Color limit** | Max 5 colors per palette (primary, secondary, accent, text, text-light) |
| **Element density** | Max decorative elements per frame (prevents visual clutter) |
| **Photo visibility** | User photos must occupy at least 40% of relevant frames |
| **Branding space** | Footer/branding area dimensions are fixed (never AI-altered) |
| **Fallback** | If AI output fails validation → fall back to best-matching fixed template |

---

## Content Formats Summary

| Template | Pre-Trip | Post-Trip | Has User Photos | Video Duration | Best Platform |
|----------|----------|-----------|-----------------|----------------|---------------|
| Countdown | Yes | No | No (stock images) | 10-15s | IG Stories, Reels |
| Travel Boast | No | Yes | Yes (required) | 15-30s | IG Reels, Facebook |
| Itinerary Film | Yes | Yes | Optional | 15-20s | IG Reels, YT Shorts |
| Polaroid Drop | Yes | Yes | Optional | 10-12s | IG Stories |

---

## Influencer Features

### "Copy My Trip" — The Killer Feature

Every travel influencer gets the same DM hundreds of times: *"Can you send me your itinerary?"*. Today they either ignore it, paste a list, or sell a PDF guide. All friction-heavy.

**How it works on Wayera:**

```
Influencer shares showcase video on Instagram
        │
        ▼
Follower watches → scans QR code
        │
        ▼
Lands on PUBLIC TRIP PAGE (wayera.com/trip/{id})
        │
        ▼
┌─────────────────────────────────────────┐
│                                         │
│  [Hero destination image]               │
│                                         │
│  BALI — 7 Days / 6 Nights              │
│  by @traveler_priya (Verified Trip ✓)   │
│                                         │
│  Day 1: Kuta Beach, Waterbom Park       │
│  Day 2: Ubud, Tegallalang Rice Terrace  │
│  Day 3: Nusa Penida, Kelingking Beach   │
│  ...                                    │
│                                         │
│  Hotels: ★★★★ Alila Ubud, ...          │
│  Estimated cost: ₹45,000/person         │
│                                         │
│  ┌─────────────────────────────────┐    │
│  │  📋 COPY THIS TRIP             │    │
│  │  Get this exact itinerary in    │    │
│  │  your Wayera account            │    │
│  └─────────────────────────────────┘    │
│                                         │
│  ┌─────────────────────────────────┐    │
│  │  🏨 BOOK THIS TRIP             │    │
│  │  Book the same hotels & flights │    │
│  └─────────────────────────────────┘    │
│                                         │
└─────────────────────────────────────────┘
        │
        ▼
Follower clicks "Copy This Trip"
        │
        ├── New user? → Sign up flow → trip copied to their account
        │
        └── Existing user? → Trip copied directly
        │
        ▼
Follower books hotels/flights through the trip
        │
        ▼
INFLUENCER EARNS AFFILIATE COMMISSION 💰
```

**This changes Wayera from "a tool influencers use" to "a platform influencers earn from."** Canva can't book a hotel. CapCut can't earn you commission. That's the moat.

### Affiliate Commission System

| Component | How It Works |
|-----------|-------------|
| **Tracking** | Each influencer gets a unique referral code embedded in their QR codes |
| **What earns** | Hotel bookings, flight bookings, trip package purchases made by followers |
| **Commission** | % of booking value (e.g., 5-10%) |
| **Dashboard** | Influencer sees: QR scans, trip copies, bookings, revenue earned |
| **Payout** | Monthly payout to influencer's bank/UPI |

### Custom Branding (White-Label Output)

No serious influencer posts content with someone else's logo dominating. For influencer/agency accounts:

| Setting | Options |
|---------|---------|
| **Logo** | Replace Wayera logo with their own logo |
| **Colors** | Override template accent colors with their brand palette |
| **Fonts** | Choose from extended font library |
| **CTA text** | Custom text instead of "Plan your trip at wayera.com" |
| **Branding level** | "Powered by Wayera" (tiny) / "made with wayera" / hidden entirely |

Regular users keep Wayera branding (this is the free marketing channel). Influencer/agency tier unlocks white-labeling.

### Story Series (Multi-Slide Auto-Generation)

Instead of one video, auto-generate an **entire Instagram Story series** — one slide per day:

```
┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐
│Day 1 │→ │Day 2 │→ │Day 3 │→ │Day 4 │→ │Day 5 │
│Kuta  │  │Ubud  │  │Nusa  │  │Uluwatu│  │Seminyak│
│Beach │  │Temple│  │Penida│  │Cliff │  │Sunset│
│      │  │      │  │      │  │      │  │      │
│[photo]│ │[photo]│ │[photo]│ │[photo]│ │[photo]│
│      │  │      │  │      │  │      │  │      │
│1/5   │  │2/5   │  │3/5   │  │4/5   │  │5/5   │
└──────┘  └──────┘  └──────┘  └──────┘  └──────┘

Each slide: same visual style, consistent branding,
swipe indicator, day number badge.
Downloaded as a ZIP of 5 images or 5 short videos.
```

**Why this matters:** One trip = a week of content. Influencers need to post daily. This turns one input into many outputs.

### AI-Generated Captions + Hashtags

When generating a showcase, Wayera also generates a ready-to-paste Instagram caption:

```
Example output:

"7 days in Bali and I'm already planning my return 🌴

Day 1: Touched down and headed straight to Kuta Beach
Day 3: The rice terraces in Tegallalang were unreal
Day 5: Nusa Penida's Kelingking Beach — worth every minute
       of that boat ride

Full itinerary in bio — you can copy it and book the exact
same trip 👆

#Bali #BaliTrip #TravelBali #IndonesiaTravel #TravelReels
#Wanderlust #TravelGram #BaliItinerary #7DaysInBali"
```

Uses the existing AI service (OpenRouter) to generate captions from trip data. Influencer can edit before copying.

### Verified Trip Badge

Proves the influencer actually went on the trip. Trust signal in an era of AI-generated content.

```
How verification works:
- Trip dates are in the past ✓
- User uploaded photos with matching EXIF dates ✓
- (Optional) Booking confirmations linked ✓

Display:
┌─────────────────────┐
│ ✓ Verified Trip     │
│ @priya actually     │
│ traveled this route │
│ Mar 20-27, 2026     │
└─────────────────────┘

Shows on: public trip page, showcase videos,
influencer's Wayera profile
```

### Follower Analytics Dashboard

```
┌─────────────────────────────────────────────────┐
│  📊 SHOWCASE ANALYTICS                          │
│                                                 │
│  Your Bali Trip                                 │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━            │
│  👁 QR Scans:        342                        │
│  📋 Trip Copies:      89                        │
│  🏨 Bookings:         12                        │
│  💰 Commission:    ₹14,400                      │
│                                                 │
│  All Trips (Lifetime)                           │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━            │
│  👁 Total QR Scans:    1,847                    │
│  📋 Total Copies:       423                     │
│  🏨 Total Bookings:      67                     │
│  💰 Total Earned:    ₹78,200                    │
│                                                 │
│  Top Performing Trip: "Japan 10 Days" (₹32,000) │
│                                                 │
│  [Request Payout]                               │
│                                                 │
└─────────────────────────────────────────────────┘
```

### Trending Destinations Data

Show influencers what destinations are trending on Wayera — proprietary data they can't get elsewhere:

```
┌─────────────────────────────────┐
│  🔥 TRENDING ON WAYERA          │
│                                 │
│  1. Albania        ↑ 420%       │
│  2. Vietnam        ↑ 280%       │
│  3. Georgia        ↑ 195%       │
│  4. Sri Lanka      ↑ 150%       │
│  5. Ladakh         ↑ 130%       │
│                                 │
│  Based on trip searches this    │
│  month vs last month            │
│                                 │
│  "Create a trip to Albania →"   │
└─────────────────────────────────┘
```

Helps influencers pick destinations their audience is already interested in.

---

## Travel Agency Flow

Same showcase engine, different user and goal. Agencies use showcase videos to **get direct bookings** instead of relying on cold calls or basic WhatsApp forwards.

### How Agencies Use It

```
Agency creates trip package on Wayera
(e.g., "7 Days Bali — ₹45,000/person")
        │
        ▼
Opens trip → clicks "Create Showcase"
        │
        ▼
Selects AGENCY mode (auto-detected from agency account)
        │
        ▼
┌─────────────────────────────────────────┐
│  Template auto-includes:                │
│  ✓ Agency logo & name                   │
│  ✓ Price per person (prominent)         │
│  ✓ "Book Now" CTA                       │
│  ✓ Agency phone/WhatsApp number         │
│  ✓ Inclusions (flights, hotels, meals)  │
│  ✓ QR code → bookable trip page         │
└─────────────────────────────────────────┘
        │
        ▼
Agency posts video on Instagram / Facebook / WhatsApp Status
        │
        ▼
Customer sees it → scans QR → lands on trip page
        │
        ▼
Books directly through the agency on Wayera
        │
        ▼
Agency gets the customer. Wayera gets a platform fee.
```

### Style 5: "Trip Package" Template (Agency-Specific)

A new template designed for commercial trip packages:

```
FRAME 1 (0-3s) — AGENCY INTRO
┌─────────────────────────────────┐
│                                 │
│  [Agency Logo]                  │
│  "Wanderlust Travels"           │
│  "Your journey, our expertise"  │
│                                 │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━   │
│  presents                       │
│                                 │
└─────────────────────────────────┘
Transition: Fade to destination

FRAME 2 (3-6s) — HERO DESTINATION
┌─────────────────────────────────┐
│                                 │
│  ┌─────────────────────────┐   │
│  │                         │   │
│  │   Destination Photo     │   │
│  │   (full bleed, zoom)    │   │
│  │                         │   │
│  └─────────────────────────┘   │
│                                 │
│  BALI — 7 DAYS / 6 NIGHTS     │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━   │
│                                 │
└─────────────────────────────────┘
Transition: Slide up

FRAME 3 (6-9s) — HIGHLIGHTS
┌─────────────────────────────────┐
│                                 │
│  WHAT'S INCLUDED               │
│                                 │
│  ✈  Return flights              │
│  🏨 4-Star hotels (3 nights    │
│      Ubud + 3 nights Seminyak)  │
│  🚗 Airport transfers           │
│  🍽  Daily breakfast            │
│  🏄 2 guided excursions         │
│                                 │
│                                 │
└─────────────────────────────────┘
Transition: Scale reveal

FRAME 4 (9-12s) — PRICE + CTA
┌─────────────────────────────────┐
│                                 │
│                                 │
│  ₹45,000                       │
│  per person                     │
│  (bold, large, prominent)       │
│                                 │
│  ┌─────────────────────────┐   │
│  │    BOOK NOW →           │   │
│  └─────────────────────────┘   │
│                                 │
│  📞 +91-98765-43210            │
│  💬 WhatsApp for enquiry       │
│                                 │
│  [Agency Logo]  [QR CODE]      │
│  Powered by Wayera              │
└─────────────────────────────────┘
```

### Agency vs Influencer Comparison

| | Influencer | Travel Agency |
|--|-----------|---------------|
| **Goal** | Inspire followers, earn commission | Get direct bookings |
| **Branding** | Their personal brand / white-label | Agency logo, name, GST, contact |
| **Price shown** | Optional / hidden | Always prominent (₹XX,XXX/person) |
| **CTA** | "Copy My Trip" | "Book Now" / "WhatsApp for enquiry" |
| **Trust signal** | Verified Trip badge | Agency rating, reviews, years in business |
| **Video vibe** | Aspirational, cinematic, personal | Professional, informative, deal-focused |
| **Unique templates** | Travel Boast, Countdown, Polaroid | Trip Package |
| **Revenue model** | Affiliate commission on follower bookings | Direct bookings through Wayera |
| **Analytics** | QR scans, trip copies, commission earned | QR scans, enquiries, bookings, revenue |
| **Contact info** | Social handles | Phone, WhatsApp, email, office address |

### Why Agencies Will Love This

Most small/mid travel agencies in India market on **WhatsApp and Instagram with badly designed Canva posts**. Wayera auto-generates professional video content from their trip data — no design skills needed.

```
CURRENT AGENCY MARKETING          VS          WITH WAYERA
┌─────────────────────┐          ┌─────────────────────┐
│  Generic Canva post │          │  Cinematic video     │
│  with stock photo   │          │  with real places    │
│  and Comic Sans     │          │  and smooth          │
│  "BALI TOUR         │          │  transitions,        │
│   CALL NOW"         │          │  pricing, CTA,       │
│                     │          │  bookable QR code    │
│  (looks spammy)     │          │  (looks premium)     │
└─────────────────────┘          └─────────────────────┘
```

---

## Public Trip Landing Page

This is the **most important page for growth**. Every QR code in every showcase video leads here. The video gets people there — this page converts them.

### What the Page Needs

```
┌─────────────────────────────────────────────────┐
│                                                 │
│  [Full-width hero destination image]            │
│                                                 │
│  BALI — 7 Days of Adventure                    │
│  by @priya_travels  ✓ Verified Trip            │
│  Mar 20-27, 2026                                │
│                                                 │
│  ┌──────────────┐  ┌──────────────┐            │
│  │ 📋 Copy This │  │ 🏨 Book This │            │
│  │    Trip      │  │    Trip      │            │
│  └──────────────┘  └──────────────┘            │
│                                                 │
│  ━━━━ DAY-BY-DAY ITINERARY ━━━━               │
│                                                 │
│  DAY 1 — Arrival + Kuta Beach                  │
│  ┌────┐ ┌────┐                                 │
│  │ 📸 │ │ 📸 │  User photos (if uploaded)      │
│  └────┘ └────┘                                 │
│  📍 Kuta Beach · ★ 4.5                         │
│  📍 Waterbom Bali · ★ 4.7                      │
│  🏨 Alila Kuta · ★★★★                          │
│                                                 │
│  ✈ ── ── ── Flight from Mumbai ── ── ──       │
│                                                 │
│  DAY 2 — Ubud                                  │
│  📍 Tegallalang Rice Terrace · ★ 4.8           │
│  📍 Ubud Monkey Forest · ★ 4.6                 │
│  🏨 Alila Ubud · ★★★★★                         │
│                                                 │
│  🚗 ── ── 1h 30m drive ── ──                  │
│                                                 │
│  DAY 3 — Nusa Penida                           │
│  ...                                            │
│                                                 │
│  ━━━━ TRIP SUMMARY ━━━━                        │
│  📍 12 Places · 🏨 3 Hotels · ✈ 2 Flights      │
│  💰 Est. cost: ₹45,000/person                  │
│                                                 │
│  ━━━━ ABOUT THE TRAVELER ━━━━                  │
│  [@priya_travels]  ✓ Verified                  │
│  47 trips shared · 1.2K followers              │
│  "Travel photographer & planner"               │
│                                                 │
│  ┌─────────────────────────────────┐           │
│  │  📋 COPY THIS TRIP              │           │
│  │  Get this exact itinerary in    │           │
│  │  your Wayera account → Sign up  │           │
│  └─────────────────────────────────┘           │
│                                                 │
│  ── wayera · Create journeys worth sharing ──  │
│                                                 │
└─────────────────────────────────────────────────┘
```

**For agency trips**, the page shows agency branding, pricing, inclusions/exclusions, booking form, and WhatsApp contact button instead of the traveler profile.

**Key requirements:**
- Must load fast (< 2 seconds)
- Mobile-first design (most visitors come from Instagram on phone)
- Dynamic OG image so link previews look great when reshared
- No login required to VIEW — login only needed to Copy or Book
- SEO-optimized (destination keywords, structured data)

---

## Revenue Model — Three Streams from One Feature

```
┌─────────────────────────────────────────────────┐
│                                                 │
│               WAYERA REVENUE                    │
│                                                 │
│  ┌─────────────┐  ┌────────────┐  ┌──────────┐ │
│  │ INFLUENCER  │  │  AGENCY    │  │  USER    │ │
│  │ AFFILIATE   │  │  PLATFORM  │  │  GROWTH  │ │
│  │             │  │  FEE       │  │          │ │
│  │ Influencer  │  │ Agency     │  │ Every    │ │
│  │ earns 5-10% │  │ pays per   │  │ shared   │ │
│  │ commission  │  │ booking or │  │ video is │ │
│  │ on follower │  │ monthly    │  │ a free   │ │
│  │ bookings.   │  │ subscription│ │ ad for   │ │
│  │             │  │ for premium│  │ Wayera.  │ │
│  │ Wayera keeps│  │ features.  │  │          │ │
│  │ the rest.   │  │            │  │ QR scans │ │
│  │             │  │            │  │ → signups│ │
│  └─────────────┘  └────────────┘  └──────────┘ │
│                                                 │
└─────────────────────────────────────────────────┘
```

| Stream | Source | Wayera Earns |
|--------|--------|-------------|
| Influencer affiliate | Follower books hotel/flight via copied trip | Wayera takes cut of booking commission |
| Agency platform fee | Agencies use Wayera for marketing + bookings | Monthly subscription or per-booking fee |
| Organic user growth | Every shared video is a free ad with QR code | New user signups → future bookings |

---

## User Tiers

| Feature | Free User | Influencer Tier | Agency Tier |
|---------|-----------|----------------|-------------|
| Showcase videos | 4 templates | 4 templates + more added regularly | 5 templates (incl. Trip Package) |
| Branding | Wayera branding (always shown) | Custom branding / white-label | Agency branding / white-label |
| Formats | Story, Post | Story, Post, Reel + Story Series | Story, Post, Reel + Story Series |
| AI Captions | Basic | Advanced + hashtag research | Advanced + deal-focused copy |
| Copy My Trip | Can copy others' trips | Earns affiliate when others copy theirs | N/A (uses direct booking) |
| Analytics | Basic (QR scans) | Full dashboard (scans, copies, bookings, $$$) | Full dashboard (enquiries, bookings, revenue) |
| Verified Badge | No | Yes (after trip verification) | Agency verification badge |
| Trending Data | No | Yes | Yes |
| Photo uploads | 3 per place | Unlimited | Unlimited |
| Video downloads/month | 3 | Unlimited | Unlimited |

---

## Example Scenarios (Updated)

### Scenario 1: Priya the Influencer (85K followers)

Priya planned a 7-day Bali trip on Wayera. Before leaving, she generates a **Countdown** reel — "IN 14 DAYS" with Bali beach footage and her trip stats. Posts it as an Instagram Reel. Gets 12K views.

After the trip, she uploads her photos to each day, generates a **Travel Boast** reel — cinematic recap of her actual trip, day by day, with transport transitions (plane from Mumbai, car to Ubud, boat to Nusa Penida). Adds her own logo. Posts it. Gets 45K views.

Her caption (AI-generated, edited by her) includes "Full itinerary in bio — copy my exact trip on Wayera 👆"

**Results after 30 days:**
- 847 QR scans
- 203 trip copies
- 28 hotel bookings through her trip
- ₹33,600 affiliate commission earned

She's now a Wayera power user who actively promotes the platform because it makes her money.

### Scenario 2: Wanderlust Travels (Small Agency, Jaipur)

A 5-person travel agency that currently markets on WhatsApp with basic Canva flyers.

They create 3 trip packages on Wayera (Bali, Manali, Kerala). For each, they generate a **Trip Package** video — agency logo intro, destination footage, inclusions list, ₹45,000/person price card, "Book Now" QR code, WhatsApp number.

They post all 3 on Instagram and share on WhatsApp Status every week.

**Results after 60 days:**
- 1,200+ QR scans across 3 packages
- 34 enquiries via WhatsApp
- 8 confirmed bookings (₹3,60,000 total revenue)
- Agency says: "This is better than any marketing we've done"

### Scenario 3: Rahul the Regular User

Rahul is not an influencer. He just went on a Japan trip with friends and wants to share it.

He opens his trip → generates a **Polaroid Drop** Story with his photos. Default Wayera branding. Downloads it, posts to Instagram. 47 friends see it, 3 scan the QR, 1 signs up on Wayera.

Small numbers, but multiplied across thousands of users = massive organic growth.

---

## What Sets This Apart from Competitors

Most travel apps let you share a link or a static image. Nobody generates **video reels** from itinerary data. The closest comparison is Spotify Wrapped — but for travel.

**Why this beats Canva/CapCut:**

Canva and CapCut are **blank canvases**. Users start from scratch every time. Wayera is a **data engine** — it knows the trip, the places, the dates, the transport, the costs. It generates content that would take hours to build manually:

- Animated route maps between actual cities with real transport modes
- Auto-populated dates, city names, ratings
- Real distance/travel time data
- Cost breakdowns from actual booking data
- Multi-format output from a single input
- **Actionable QR codes that link to bookable/copyable itineraries**

Canva can't book a hotel. CapCut can't earn you commission. That's the moat.

**Spotify Wrapped analogy:**
- Spotify Wrapped works because it's personalized, beautiful, and effortless
- Trip Showcase is your "Travel Wrapped" — personalized to YOUR trip, designed beautifully, generated in one tap
- Every December, Spotify dominates social feeds. Every vacation season, Wayera could too

---

## Content Formats Summary (Updated)

| Template | Who Uses It | Pre-Trip | Post-Trip | User Photos | Duration | Best Platform |
|----------|------------|----------|-----------|-------------|----------|---------------|
| Countdown | Everyone | Yes | No | No (stock) | 10-15s | IG Stories, Reels |
| Travel Boast | Everyone | No | Yes | Yes (required) | 15-30s | IG Reels, Facebook |
| Itinerary Film | Everyone | Yes | Yes | Optional | 15-20s | IG Reels, YT Shorts |
| Polaroid Drop | Everyone | Yes | Yes | Optional | 10-12s | IG Stories |
| Trip Package | Agencies only | Yes | No | No (stock) | 12-15s | IG Reels, WhatsApp, FB |
| Budget Reveal | Influencers | No | Yes | No | 10-15s | IG Reels, TikTok |

---

## Success Metrics (Updated)

| Metric | What It Tells Us |
|--------|-----------------|
| Showcases generated / trip | Feature adoption |
| Showcases downloaded / generated | Content quality |
| QR code scans | Viral reach |
| New signups from QR | Conversion |
| Trip copies | Content driving action |
| Bookings from copied trips | Revenue attribution |
| Affiliate commission paid out | Influencer ecosystem health |
| Agency bookings via showcase | Agency value proposition |
| Template popularity | Which styles resonate |
| Influencer retention (monthly active) | Are influencers sticking around? |
| Time from scan to signup | Landing page effectiveness |
