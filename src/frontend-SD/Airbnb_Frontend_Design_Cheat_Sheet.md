# Airbnb Frontend System Design — Interview Cheat Sheet

## 1. Problem statement

Design Airbnb’s guest-facing frontend for:
- Search by destination, dates, and guests
- Browse and filter results
- View listing details
- Check availability and pricing
- Book a property
- Manage reservations

Goal: build a scalable, SEO-friendly, responsive, high-performance frontend with correct booking behavior.

---

## 2. RADIO structure

| Section | What to cover | Time |
|---|---|---:|
| R | Requirements | 5 min |
| A | Architecture | 10 min |
| D | Data model | 5 min |
| I | Interfaces / APIs | 7 min |
| O | Optimizations / trade-offs | 13 min |
| Closing | Recap | 5 min |

---

# R — Requirements

## Functional requirements
- Search properties by destination, dates, guests
- Browse listings
- Filter and sort results
- View listing details, photos, reviews, amenities
- Check live availability and pricing
- Book and pay
- View / cancel / manage trips

## Non-functional requirements
- Fast initial load
- Mobile + desktop responsive
- SEO for listings and destination pages
- Accessibility
- Correct pricing and availability
- Graceful error handling
- Scalable for large traffic and inventory

## Out of scope
- Host tools
- Recommendation / ML internals
- Payment gateway backend internals
- Guest-host messaging

### Good opening line
> I’ll focus on the guest-facing web experience, especially the path from search to booking.

---

# A — Architecture

## High-level architecture

```mermaid
flowchart TD
    U[User or Search Engine Crawler]
    SSR[SSR Server\nHTML + initial data]
    B[Browser]
    V[View Layer\nSearch · Listing · Map · Checkout]
    ST[Client State\nfilters · selection · viewport]
    DA[Data Access Layer\nAPI clients · caching · request handling]
    API[Backend APIs\nSearch · Listing · Availability · Booking]
    GEO[Geocoding Provider]
    SEO[Pre-generated SEO Pages]

    U --> SSR
    SSR --> B
    B --> V
    V <--> ST
    ST <--> DA
    DA --> API
    DA --> GEO
    SSR -.-> SEO
```

## Key architecture decisions
- Use **hybrid rendering**: SSR + hydration for SEO-critical pages, CSR for highly dynamic authenticated flows.
- Keep **search state in the URL**.
- Keep **server data in TanStack Query** or equivalent.
- Keep **shared UI state** in Context / Zustand.
- Keep **booking correctness backend-authoritative**.

## Page routing
- `/` → home/search entry
- `/s/:location` → search results
- `/rooms/:id` → listing details
- `/booking/:id` → checkout
- `/trips` → reservation management

## Rendering strategy

| Page | Strategy | Why |
|---|---|---|
| Home | SSR | SEO + fast initial content |
| Search results | SSR + hydration | discoverability + performance |
| Listing detail | SSR + hydration | SEO + fast meaningful paint |
| Checkout | CSR / protected SSR | user-specific dynamic flow |
| Trips | CSR / protected SSR | authenticated data |

## State ownership

| State type | Example | Where it lives |
|---|---|---|
| URL state | destination, dates, filters | URL |
| Server state | listings, reviews, availability | TanStack Query |
| Global client state | auth, currency, preferences | Context / Zustand |
| Local UI state | modals, gallery selection | component state |
| Form state | checkout fields | React Hook Form |

### Strong architecture line
> I would separate URL state, server state, and UI state clearly instead of putting everything into one global store.

## Controlled vs uncontrolled state

This usually means **who owns the state**.

- **Controlled**: the parent owns the state and passes it down with callbacks.
- **Uncontrolled**: the component manages its own internal state.

Example:
- A **controlled modal** gets `open` and `onClose` from the parent.
- An **uncontrolled modal** tracks `open` internally.

### Interview line
> I prefer controlled components when the state must coordinate with routing, global state, or other components. I use uncontrolled components when the behavior is simple and fully local.

---

# D — Data model

## Core entities
- User
- Property
- SearchCriteria
- Reservation
- Review

## Important relationships
- User writes reviews and creates reservations
- Property has many reviews and reservations
- Reservation belongs to a property and a guest

## Important modeling decision
- Do **not** duplicate full property data inside reservations on the frontend.
- Store IDs and fetch authoritative data independently.

## Source of truth
- Search criteria → URL
- Property details → listing service
- Availability → availability service
- Final price → backend quote/pricing system
- Booking status → booking service
- Payment status → payment service/backend

### Strong data-model line
> The frontend can optimistically update UI, but the backend remains the source of truth for availability, pricing, reservations, and payment.

---

# I — Interfaces / APIs

## Core APIs

### Search
```http
GET /api/v1/search?destination=Paris&checkIn=2027-01-10&checkOut=2027-01-15&adults=2&limit=20
```

### Autocomplete
```http
GET /api/v1/locations/autocomplete?q=Par
```

### Listing details
```http
GET /api/v1/properties/:id
```

### Quote / availability
```http
POST /api/v1/properties/:id/quote
```

### Reservation
```http
POST /api/v1/reservations
```

## Frontend API responsibilities
- Debounce autocomplete
- Cancel stale requests
- Cache server responses
- Show loading / empty / error states
- Revalidate availability before booking
- Handle quote expiry
- Handle 409 conflicts
- Use idempotency keys on booking

### Strong API line
> The frontend should display backend-calculated prices instead of trying to compute the final total itself.

---

# O — Optimizations / Deep dives

## 1. URL-driven search state
Why:
- shareable URLs
- refresh persistence
- back/forward works
- deep links

Important trade-off:
- use `replaceState` for transient edits
- use `pushState` for committed searches

## 2. Availability and booking consistency
Problem:
- two users may attempt to book the same listing for the same dates

Approach:
- treat frontend availability as advisory only
- fetch fresh quote before booking
- backend atomically validates inventory
- use idempotency keys
- handle quote expiry and 409 conflict

### Strong line
> I would never let the frontend be the final authority for availability or booking confirmation.

## 3. Map and list synchronization
Approach:
- maintain one shared `selectedPropertyId`
- both card hover and marker click update the same state

Optimizations:
- marker clustering
- card virtualization
- debounce viewport-driven fetches

## 4. Image optimization / Core Web Vitals
Approach:
- responsive images
- CDN transformations
- WebP / AVIF
- lazy-load below the fold
- prioritize the LCP image
- reserve dimensions to avoid CLS

## 5. Large result sets
Approach:
- cursor-based pagination
- `useInfiniteQuery`
- `IntersectionObserver`
- virtualization
- prefetch next page
- preserve scroll position

## 6. Checkout / payment flow
Treat checkout as a state machine:

```text
IDLE -> CREATING_RESERVATION -> PAYMENT_PENDING -> CONFIRMED | FAILED
```

Important rules:
- disable duplicate submits
- recover after refresh
- never rely only on client callback success
- read final status from backend

---

# 6. Senior-level considerations

## Caching
- Images: long-lived CDN caching
- JS/CSS: immutable hashed assets
- Search results: cache by query
- Availability: short-lived / aggressively revalidated

## Accessibility
- keyboard-friendly date picker
- modal focus management
- proper labels and validation
- visible focus styles
- accessible map markers

## Authentication
- secure session cookies
- protect checkout routes
- support login redirect back to flow

## Responsive design
### Desktop
- split list + map
- sidebar filters
- sticky booking panel

### Mobile
- single-column list
- bottom-sheet filters
- full-screen map
- sticky CTA

---

# 7. Final decisions table

| Decision | Choice | Why |
|---|---|---|
| Rendering | Hybrid SSR + CSR | SEO + interactivity |
| Search state | URL params | shareable + persistent |
| Server data | TanStack Query | caching + revalidation |
| Shared UI state | Zustand / Context | lightweight global state |
| Pagination | Cursor-based | better for changing datasets |
| Images | CDN + responsive formats | performance |
| Booking | Backend-authoritative | correctness |
| Forms | React Hook Form | simpler validation |

---

# 8. Best interview narrative

> I would design Airbnb around the guest journey: search, discover, evaluate, and book. I’d use hybrid rendering for SEO and performance, URL-driven search state for shareability, server-state caching for efficient fetching, and backend-authoritative booking validation for correctness. Then I’d optimize the experience with responsive image delivery, virtualization, and efficient map/list synchronization.

---

# 9. Most likely follow-up questions

## Why SSR over CSR?
SEO, faster initial meaningful paint, and better discoverability.

## How do you prevent stale availability?
Short-lived caching, quote refresh, and atomic backend validation on reservation.

## How do you handle 10,000 results?
Cursor pagination, infinite loading, virtualization, and request cancellation.

## Why store filters in the URL?
Deep linking, persistence, browser history, and sharing.

## How do you prevent duplicate bookings?
Disable repeated submission, idempotency keys, and backend enforcement.

## How do you recover from payment/network issues?
Query backend status after refresh/reconnect; don’t trust only the client callback.

---

# 10. 2-minute last-minute revision list

- Requirements clear?
- SSR vs CSR justified?
- URL vs server vs UI state separated?
- Core entities covered?
- Search / quote / reservation APIs explained?
- Double-booking prevention covered?
- Map/list sync covered?
- Image optimization covered?
- Pagination / virtualization covered?
- Strong closing summary ready?
