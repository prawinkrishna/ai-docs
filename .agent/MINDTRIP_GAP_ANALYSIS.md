# Trekio vs Mindtrip — Feature Gap Analysis & Roadmap

> **Purpose:** Competitive feature comparison against [Mindtrip](https://mindtrip.ai), focused on
> the business / travel-agent (paid) side. Use this as the backlog source when planning Phase 3+.
>
> **Created:** 2026-06-20
> **Last researched:** 2026-06-20 (Mindtrip B2B launch Nov 2024; Flights + PayPal/Sabre Q2 2026)

---

## 1. Mindtrip's Paid Tiers (reference)

| Tier | Price | Audience | Headline features |
|------|-------|----------|-------------------|
| Free | $0 | Consumers | AI chat, basic itinerary, group chat up to 5 |
| Creator | $19/mo | Content creators | Monetize guides, advanced analytics, priority support |
| Business | $49/mo | Agencies / brands | Team management, custom branding, **API access** |
| Premium / Enterprise | Custom (sales) | DMOs / large brands | Boss the Bot™, Customer Success Manager, custom integration |

---

## 2. Feature Comparison Matrix

Legend: ✅ have it · ⚠️ partial · ❌ missing

| Mindtrip B2B feature | What it does | Trekio status | Notes |
|----------------------|--------------|---------------|-------|
| Content indexing | Ingests brand website + social + 7–11M POIs into AI knowledge | ❌ | Trekio AI is purely generative; `rag_planning_agent.py` exists but RAG is disabled (chromadb removed) |
| Magic Links | Turn social post/video/ad into itinerary; embeddable | ⚠️ | Have IG/YouTube reel extraction, but not embeddable / brand-deployable |
| Boss the Bot™ | DMO/agency sets AI priorities, geo focus, promoted partners | ❌ | No way for agent to steer/constrain the AI |
| Custom branding / white-label | Agency logo, colors, domain on live experience | ⚠️ | Branding exists in PDF export only, not the live planner |
| API access | Programmatic embed for partners | ❌ | — |
| Embedding / widget | Drop planner into brand's own website | ❌ | — |
| Advanced analytics | Engagement, conversions, what visitors plan | ❌ | `/studio/dashboard` is a shell |
| Real-time collaboration | Multiple people build one itinerary live | ❌ | — |
| On-trip management | Track tickets, confirmations, receipts during trip | ❌ | Booking module doesn't persist post-confirmation |
| Partner booking handoff | Book hotels/restaurants/activities w/ revenue share | ⚠️ | Booking module + 10% commission exist; no live payment |
| Flight booking | Sabre-powered AI flight search/book | ❌ | — |
| Payments | PayPal agentic commerce | ❌ | Razorpay planned (Phase 3+) |
| Team management | Multiple agents per agency, roles | ❌ | No multi-seat agency accounts |
| Customer Success Manager | Human onboarding (enterprise) | N/A | Service, not software |
| Monetize guides | Creators earn from published itineraries | ❌ | — |

---

## 3. What Trekio Already Does Better (defend these)

These are genuine differentiators Mindtrip's business side does **not** have:

1. **PDF itinerary quotations** — branded, printable quotes with hotels, transport, budget
   breakdown, inclusions/exclusions. Mindtrip is digital-only.
   - Code: `backend/backend-travel` PDF module (Puppeteer)
2. **`generate_agent_trip`** — full B2B itinerary with pricing tiers, hotel options, transport
   costs in INR. Mindtrip generates consumer plans, not agency *quotes to sell*.
   - Code: `backend/ai-service/app/services/gemini_service.py`
3. **Agent application & approval flow** — onboarding pipeline (`/apply-as-agent`,
   `agency_application` table, admin review endpoint).
4. **Pre-trip extras** — visa, packing, budget, local tips bundle (`generate_trip_extras`).

> **Strategic wedge:** Mindtrip wins on B2C polish + DMO content tooling. Trekio's edge is the
> **travel-agent quotation workflow** they ignore. Reach parity on basics (payments + RAG), then
> double down on the agent-quote PDF flow.

---

## 4. Prioritized Roadmap

### Tier 1 — Close the revenue loop (highest impact)
- [ ] **Payment gateway (Razorpay)** — single biggest gap; nothing sells without it
- [ ] **On-trip booking persistence** — store confirmations/receipts after booking

### Tier 2 — Make the AI competitive
- [ ] **Content indexing / RAG knowledge base** — re-enable RAG so AI cites real POIs instead of
      hallucinating. Stubs exist: `rag_planning_agent.py`, `knowledge_base.py` (was disabled when
      chromadb removed to avoid starlette conflict). This is the "11M POI" answer.
- [ ] **Boss-the-Bot equivalent** — let agencies pin preferred partners/regions into the prompt.
      Cheap to build (inject agency settings into the prompt), high B2B value.

### Tier 3 — Scale the B2B side
- [ ] **Multi-seat agency accounts + team management** (roles under one agency)
- [ ] **Analytics dashboard** for agents (build out `/studio/dashboard`)
- [ ] **Embeddable widget / Magic Link deployment** — turn reel extraction into something agencies
      embed on their own sites

### Tier 4 — Stretch
- [ ] Real-time collaborative itinerary editing
- [ ] Flight search/booking
- [ ] Creator monetization (publish & earn from itineraries)

---

## 5. Sources

- [Mindtrip Launches B2B Solution for Tourism Industry (PRNewswire, Nov 2024)](https://www.prnewswire.com/news-releases/mindtrip-launches-new-b2b-solution-for-the-tourism-industry-leveraging-advanced-ai-to-turn-travel-inspiration-into-action-302308751.html)
- [MindTrip AI Review 2026: Features & Pricing (AIChief)](https://aichief.com/ai-lifestyle-tools/mindtrip-ai/)
- [Mindtrip Launches Agentic AI Flight Booking w/ Sabre + PayPal (Skift, Feb 2026)](https://skift.com/2026/02/12/sabre-paypal-mindtrip-agentic-ai-travel-booking-announcement/)
- [Mindtrip for Business — Overview](https://mindtrip.ai/business)
