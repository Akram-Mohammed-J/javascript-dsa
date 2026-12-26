# Airbnb Frontend System Design — RADIO Framework

## Problem statement

Design Airbnb’s frontend application for the guest journey, where users can:

1. Search for accommodations by destination, dates, and guests.
2. Browse available properties.
3. Filter and sort results.
4. View property details, photos, amenities, and reviews.
5. Check availability and pricing.
6. Book a property and complete payment.
7. Manage existing reservations.

Goal: build a scalable, performant, responsive frontend that provides a smooth booking experience.

---

## Interview approach — RADIO

RADIO stands for:

| Section | What to cover | Time |
|---|---|---:|
| R — Requirements | Functional and non-functional requirements | 5 min |
| A — Architecture | High-level architecture and component design | 10 min |
| D — Data Model | Entities, state management, relationships | 5 min |
| I — Interface / APIs | API contracts and frontend integration | 7 min |
| O — Optimizations | Performance, scalability, trade-offs, deep dives | 13 min |
| Closing | Recap and trade-offs | 5 min |
| **Total** |  | **45 min** |

---

# R — Requirements

## Functional requirements

Organize the system around the main guest journeys.

### 1. Search properties
- Enter destination.
- Select check-in and check-out dates.
- Select number of adults, children, and infants.
- Submit search.
- Display available properties.

### 2. Browse search results
- Show property cards.
- Filter by price, property type, amenities, bedrooms, and more.
- Sort by relevance, price, rating, etc.
- Switch between list and map views.
- Support pagination or infinite scroll.

### 3. View property details
- Show photos.
- Show descriptions and amenities.
- Read reviews.
- Show location on a map.
- Select dates and guests.
- Check availability and total price.

### 4. Booking
- Review reservation details.
- Confirm guest information.
- Apply discounts if available.
- Complete payment.
- Display booking confirmation.

### 5. Manage reservations
- View upcoming and past trips.
- View reservation details.
- Cancel or modify reservations, subject to policy.
- View booking status.

## Non-functional requirements

| Requirement | Expected behavior |
|---|---|
| Performance | Fast initial page load and navigation |
| Responsiveness | Works well on desktop, tablet, and mobile |
| Availability | Graceful handling of API failures |
| Scalability | Supports millions of listings and users |
| SEO | Property and destination pages are discoverable |
| Accessibility | Keyboard navigation and screen-reader support |
| Consistency | Accurate price and availability display |
| Security | Protect sessions and payment flows |

## Out of scope

To keep the interview focused, exclude:

- Host property creation and management.
- Internal recommendation / ML model implementation.
- Payment gateway backend implementation.
- Messaging between guests and hosts.
- Customer support tooling.

### Good interviewer framing

> I’ll focus on the guest-facing Airbnb web experience, especially the critical path from search to booking.

---

# A — Architecture

## High-level architecture

Use a hybrid frontend architecture with server-side rendering for SEO-critical pages and rich client-side interactivity after hydration.

```mermaid
flowchart LR
    U[User]
    C[Search Engine Crawler]

    subgraph FRONTEND[Frontend Layers]
      SSR[SSR / App Shell\nroute match + initial data]
      V[View Layer\npages + components]
      S[State Layer\nURL state + UI state + server cache]
      D[Data Access Layer\nAPI client + cache + request manager]
    end

    subgraph PLATFORM[Platform Services]
      API[Backend APIs\nsearch + listing + availability + booking]
      GEO[Geocoding Service]
      SEO[SEO Landing Pages]
    end

    U -->|request page| SSR
    C -->|crawl SEO routes| SSR
    SSR -->|HTML + initial payload| V
    V <--> |user events + render updates| S
    S <--> |queries + mutations| D
    D -->|search/listing/quote/reserve| API
    D -->|location lookup| GEO
    SSR -.->|pre-render popular pages| SEO
```

## Explain each layer

| Layer | Responsibility |
|---|---|
| User / Crawler | Browser users and search engine crawlers |
| SSR Server | Generates initial HTML and fetches initial data |
| Browser | Renders HTML and hydrates the app |
| View Layer | Search, listing, map, checkout, and trips UI |
| Client State | Shared interactive UI state |
| Data Access Layer | Centralizes API calls, caching, and request handling |
| Backend APIs | Search, listing, availability, quote, reservation |
| Geocoding | Converts text locations into geographic coordinates |
| SEO Pages | Pre-generated pages for popular destinations |

## Request lifecycle

### Initial page load
1. User requests a page.
2. SSR server receives the request.
3. Server fetches initial data.
4. Server returns HTML with embedded initial data.
5. Browser renders meaningful content immediately.
6. Client hydrates for interactivity.

### User interaction
1. User changes filters or dates.
2. View layer updates shared state and/or URL state.
3. Data access layer calls the appropriate backend APIs.
4. Responses update the cache and UI.
5. Components re-render with fresh data.

## Page-level architecture

| Page | Route | Purpose |
|---|---|---|
| Home | `/` | Search entry point |
| Search | `/s/:location` | Browse results |
| Listing | `/rooms/:id` | Property details |
| Checkout | `/booking/:id` | Reservation flow |
| Trips | `/trips` | Manage reservations |

## Routing strategy

Use URL-based navigation so search is shareable and resilient.

Example:

```text
/s/Paris?checkin=2027-01-10&checkout=2027-01-15&adults=2&children=1
```

Why this matters:
- Search is shareable.
- Back/forward navigation works naturally.
- Refresh preserves state.
- Pages are bookmarkable.
- SEO-friendly routes are possible.

## Component hierarchy

A reasonable page structure:

```text
App
└── AppLayout
    ├── Header
    ├── SearchBar
    ├── Footer
    ├── ModalHost
    ├── SearchPage
    │   ├── FilterPanel
    │   ├── ResultsHeader
    │   ├── PropertyList
    │   │   └── PropertyCard × N
    │   └── MapView
    ├── ListingPage
    │   ├── PhotoGallery
    │   ├── ListingInformation
    │   ├── Amenities
    │   ├── Reviews
    │   └── BookingWidget
    ├── CheckoutPage
    │   ├── ReservationSummary
    │   ├── GuestInformation
    │   ├── PaymentForm
    │   └── PriceBreakdown
    └── TripsPage
        ├── TripTabs
        ├── ReservationCard
        └── CancellationDialog
```

## Example folder structure

```text
src/
├── app/
│   ├── App.tsx
│   ├── router.tsx
│   └── providers.tsx
├── components/
│   ├── SearchBar/
│   ├── DatePicker/
│   ├── GuestSelector/
│   ├── PropertyCard/
│   ├── PhotoGallery/
│   ├── FilterPanel/
│   └── MapView/
├── features/
│   ├── search/
│   ├── listing/
│   ├── booking/
│   ├── checkout/
│   └── trips/
├── services/
│   ├── searchApi.ts
│   ├── listingApi.ts
│   ├── availabilityApi.ts
│   └── bookingApi.ts
├── hooks/
├── store/
├── utils/
└── types/
```

## Rendering strategy

Use **hybrid rendering**.

| Page | Rendering strategy | Reason |
|---|---|---|
| Homepage | SSR | SEO and fast initial content |
| Search results | SSR + hydration | Good first paint and discoverability |
| Property details | SSR + hydration | SEO and fast meaningful content |
| Checkout | CSR or protected SSR | User-specific dynamic data |
| Trips | CSR or protected SSR | Authenticated user data |
| Static assets | CDN | Fast delivery |

### Why SSR for listings and details?

With CSR only:
1. Browser downloads JavaScript.
2. App bootstraps.
3. API calls run.
4. UI renders.

With SSR:
1. Server fetches data.
2. Server returns HTML.
3. Browser shows meaningful content quickly.
4. Client hydrates for later interactions.

Streaming SSR and selective hydration can improve perceived performance further.

## State management

Do not put everything into one global store. Separate state by ownership and lifetime.

| State | Example | Storage |
|---|---|---|
| URL state | Destination, dates, guests, filters | URL |
| Server state | Listings, reviews, availability | TanStack Query / React Query |
| Global client state | Auth, currency, preferences | Context / Zustand |
| Local UI state | Modals, gallery index, accordion state | `useState` |
| Form state | Checkout form | React Hook Form |

Key principle:
- Search filters belong in the URL because they should survive refresh and be shareable.
- API responses belong in server-state caching because they need revalidation and synchronization.

---

# D — Data Model

## Core entities

```ts
interface User {
  id: string;
  name: string;
  email: string;
  avatar: string;
}

interface Property {
  id: string;
  hostId: string;
  title: string;
  description: string;
  location: {
    city: string;
    country: string;
    latitude: number;
    longitude: number;
  };
  pricePerNight: number;
  currency: string;
  images: string[];
  amenities: string[];
  rating: number;
  reviewCount: number;
  maxGuests: number;
}

interface SearchCriteria {
  destination: string;
  checkIn: string;
  checkOut: string;
  adults: number;
  children: number;
  infants: number;
  minPrice?: number;
  maxPrice?: number;
  amenities?: string[];
  propertyType?: string[];
}

interface Reservation {
  id: string;
  propertyId: string;
  guestId: string;
  checkIn: string;
  checkOut: string;
  guests: number;
  totalPrice: number;
  status: "pending" | "confirmed" | "cancelled";
}

interface Review {
  id: string;
  propertyId: string;
  userId: string;
  rating: number;
  comment: string;
  createdAt: string;
}
```

## Entity relationships

```text
User
 ├── owns many Properties (host)
 ├── creates many Reservations (guest)
 └── writes many Reviews

Property
 ├── belongs to a Host
 ├── has many Reviews
 └── has many Reservations

Reservation
 ├── belongs to a Property
 └── belongs to a Guest
```

## Important modeling decision

Do not embed full property details inside a reservation record on the frontend. Use IDs and fetch authoritative data independently.

Why:
- Property details can change.
- Reviews change.
- Availability changes.
- Reservation lifecycle is independent.

## Data ownership

| Data | Source of truth |
|---|---|
| Search criteria | URL |
| Search result cache | Client query cache |
| Property information | Listing backend |
| Availability | Availability backend |
| Final price | Backend pricing system |
| Booking status | Booking backend |
| Payment status | Payment backend |

### Good interviewer framing

> The frontend can optimistically update UI state, but the backend remains the source of truth for availability, pricing, reservations, and payment.

---

# I — Interface / APIs

## 1. Search properties

```http
GET /api/v1/search?destination=Paris&checkIn=2027-01-10&checkOut=2027-01-15&adults=2&page=1&limit=20
```

Example response:

```json
{
  "results": [
    {
      "id": "property_101",
      "title": "Beautiful Paris Apartment",
      "pricePerNight": 150,
      "currency": "EUR",
      "rating": 4.9,
      "images": ["image1.jpg"],
      "location": {
        "latitude": 48.8566,
        "longitude": 2.3522
      }
    }
  ],
  "total": 120,
  "nextCursor": "cursor_abc"
}
```

Frontend responsibilities:
- Trigger search on submission.
- Debounce autocomplete.
- Show skeleton loading states.
- Handle empty results.
- Support pagination or cursor-based loading.
- Cache responses by search criteria.

## 2. Destination autocomplete

```http
GET /api/v1/locations/autocomplete?q=Par
```

Behavior:
- Debounce input by ~250–300 ms.
- Cancel stale requests with `AbortController`.
- Support keyboard navigation.
- Handle empty suggestion states.

## 3. Get property details

```http
GET /api/v1/properties/property_101
```

## 4. Check availability and pricing

```http
POST /api/v1/properties/property_101/quote
```

Request:

```json
{
  "checkIn": "2027-01-10",
  "checkOut": "2027-01-15",
  "guests": 2
}
```

Response:

```json
{
  "available": true,
  "quoteId": "quote_123",
  "priceBreakdown": {
    "nights": 5,
    "nightlyTotal": 750,
    "cleaningFee": 50,
    "serviceFee": 80,
    "taxes": 70,
    "total": 950,
    "currency": "EUR"
  },
  "expiresAt": "2027-01-01T12:00:00Z"
}
```

Why use a quote API?
- Final price depends on many backend-controlled rules.
- The frontend should display backend-calculated totals, not compute them independently.

## 5. Create reservation

```http
POST /api/v1/reservations
```

Request:

```json
{
  "propertyId": "property_101",
  "quoteId": "quote_123",
  "checkIn": "2027-01-10",
  "checkOut": "2027-01-15",
  "guests": 2,
  "paymentMethodId": "pm_123"
}
```

Important considerations:
- Use idempotency keys to prevent duplicate reservations.
- Revalidate availability server-side.
- Revalidate price server-side.
- Handle payment failures.
- Poll or subscribe for reservation/payment status where needed.

## 6. Standard API UI states

| State | UI behavior |
|---|---|
| Idle | Initial UI |
| Loading | Skeleton or spinner |
| Success | Render data |
| Empty | Show no-results state |
| Error | Show retry option |
| Stale | Show cached data with refresh |

Example:

```ts
const { data, isLoading, isError, refetch } = useQuery({
  queryKey: ["search", searchCriteria],
  queryFn: () => searchProperties(searchCriteria)
});
```

---

# O — Optimizations and Deep Dives

This is where senior-level judgment shows up. Focus on the trade-offs, not just component names.

## 1. Search experience and URL synchronization

**Problem:** Users apply filters, open a listing, then return. Their state should be preserved.

**Approach:** Use the URL as the canonical form of shareable search state.

Example:

```text
/s/Paris?checkin=2027-01-10&checkout=2027-01-15&adults=2&minPrice=100&maxPrice=300
```

Key points:
- Preserve state across refresh and share links.
- Support back/forward navigation.
- Use `replaceState` for transient edits and `pushState` for committed actions.

Edge cases:
- Invalid dates.
- Check-out before check-in.
- Zero adults.
- Invalid price range.
- Direct URL entry.

## 2. Availability and booking consistency

**Problem:** Two users try to book the same property for the same dates.

**Approach:** Never treat cached frontend availability as final truth.

Flow:
1. User selects dates.
2. Frontend requests availability and quote.
3. Backend validates dates and calculates pricing.
4. User confirms booking.
5. Backend atomically validates inventory and creates a reservation or hold.
6. Frontend handles success or conflict.

Frontend responsibilities:
- Fetch availability when dates change.
- Show fresh quotes.
- Disable duplicate submits.
- Send an idempotency key.
- Handle expired quotes.
- Handle HTTP 409 conflict.
- Refresh availability on failure.

Example:

```ts
async function createReservation(payload: unknown) {
  try {
    return await api.post("/reservations", payload, {
      headers: {
        "Idempotency-Key": crypto.randomUUID()
      }
    });
  } catch (error: any) {
    if (error.response?.status === 409) {
      throw new Error("Property is no longer available");
    }
    throw error;
  }
}
```

## Hero topic — Availability and booking consistency

If I had to choose one topic to go deep on in the interview, I would choose **booking consistency**.

This is the most business-critical part of Airbnb’s frontend because the UI must feel fast and trustworthy, while the system still prevents double booking, stale pricing, and duplicate payments.

### Why this is the best hero topic

It lets you demonstrate multiple senior-level concerns at once:
- frontend state management
- backend coordination
- optimistic vs authoritative state
- concurrency handling
- idempotency
- payment flow reliability
- error recovery
- UX under failure

In other words, this one topic shows much more engineering judgment than simply discussing component structure.

### The core problem

Imagine two users are viewing the same property for the same dates.

1. Both see the listing as available.
2. Both receive a quote.
3. Both click **Reserve** within seconds.
4. Only one booking should ultimately succeed.

The challenge is that the frontend is always working with data that may already be stale by the time the user submits.

### Key principle

> The frontend can help the user make decisions, but it can never be the final authority for availability, final price, or reservation confirmation.

The backend must remain authoritative for:
- inventory availability
- final pricing
- reservation creation
- payment confirmation

### Recommended flow

```text
1. User selects dates and guests
2. Frontend requests quote + availability
3. Backend validates dates and returns:
   - available / unavailable
   - quoteId
   - price breakdown
   - expiry time
4. User reviews details and clicks Reserve
5. Frontend submits reservation request with quoteId + idempotency key
6. Backend atomically checks inventory and quote validity
7. Backend either:
   - creates reservation / payment flow, or
   - returns conflict / quote expired / validation error
8. Frontend updates UI based on authoritative backend result
```

### Frontend responsibilities in this flow

#### 1. Always treat quotes as time-bound
A quote should have an expiry timestamp.

The frontend should:
- display the current quote
- monitor whether it has expired
- refresh it when needed
- block submission if the quote is stale

Why this matters:
- pricing may change
- taxes/fees may change
- availability may change

#### 2. Prevent duplicate submissions
The user may click the booking button multiple times due to slow network or uncertainty.

The frontend should:
- disable the CTA while submission is in progress
- show a loading/progress state
- send an idempotency key with the request

Example:

```ts
async function createReservation(payload: unknown) {
  return api.post("/reservations", payload, {
    headers: {
      "Idempotency-Key": crypto.randomUUID()
    }
  });
}
```

This ensures retries do not create duplicate reservations.

#### 3. Handle conflict responses explicitly
If another user books first, the backend should reject the request, often with `409 Conflict`.

The frontend should then:
- stop the loading state
- show a clear message
- refresh availability
- invite the user to choose different dates or another property

Good UX matters here because this is a high-friction moment.

#### 4. Never show fake success
The frontend should not optimistically mark a reservation as confirmed before the backend confirms it.

Safe optimistic UI examples:
- disable button
- show spinner
- show “processing payment” state

Unsafe optimistic UI:
- showing a confirmation page before the reservation actually exists
- showing “booked” before the backend confirms availability and payment state

### Suggested frontend state machine

A small state machine makes the checkout flow easier to reason about.

```text
IDLE
  -> FETCHING_QUOTE
  -> READY_TO_BOOK
  -> SUBMITTING_RESERVATION
  -> PAYMENT_PENDING
  -> CONFIRMED
  -> FAILED
  -> CONFLICT
  -> QUOTE_EXPIRED
```

This is better than loosely coupled booleans because it makes legal transitions explicit.

### Failure scenarios you should call out

#### Quote expired before submission
The backend rejects the request because the quote is no longer valid.

Frontend response:
- show “Price/availability changed”
- refetch quote
- update totals
- ask for confirmation again

#### Double-click / network retry
The same reservation request is sent more than once.

Frontend response:
- disable repeated submission
- reuse or send an idempotency key
- display a single in-flight state

#### Payment succeeds but client disconnects
The user may pay successfully but never receive the browser response.

Frontend response:
- recover by fetching authoritative reservation/payment status after refresh
- never rely only on the client callback

#### Session expires during checkout
The user is redirected to login mid-flow.

Frontend response:
- preserve safe pre-checkout state
- restore the flow after authentication
- revalidate quote if needed

### What to say about trade-offs

You can frame the trade-off like this:

> In most product areas I’m happy to use optimistic UI aggressively, but in checkout I prioritize correctness over perceived speed. I still keep the UI responsive, but confirmation must come from the backend.

This is a strong senior-level answer because it shows you understand where optimism is safe and where it is dangerous.

### Strong interview summary for this hero topic

> The hardest part of Airbnb’s frontend is not rendering cards or forms — it’s ensuring the booking experience stays fast and intuitive while the backend remains authoritative for inventory, pricing, and payment. I would model booking as a state machine, use expiring quotes, enforce idempotency, handle conflicts explicitly, and always recover from failure through backend-confirmed state.

## 3. Search results and map synchronization

**Problem:** Hovering a card should highlight a map marker, and clicking a marker should highlight the card.

**Approach:** Keep one shared selected property ID in page state.

```tsx
const [selectedPropertyId, setSelectedPropertyId] = useState<string | null>(null);
```

Use it from both list and map.

Key principles:
- One source of truth.
- No duplicate selection state in different components.
- Debounce viewport changes.
- Cluster markers.
- Virtualize cards.

## 4. Image optimization and Core Web Vitals

Airbnb is image-heavy, so image strategy matters a lot.

**Approach:**
1. Use CDN image transformations.
2. Generate multiple image sizes.
3. Serve WebP/AVIF where supported.
4. Lazy-load below-the-fold images.
5. Prioritize the hero/LCP image.
6. Reserve dimensions to avoid layout shift.
7. Use responsive `srcset`.

Example:

```tsx
<img
  src={property.thumbnail}
  srcSet={`
    ${property.image400} 400w,
    ${property.image800} 800w
  `}
  sizes="(max-width: 768px) 100vw, 33vw"
  loading="lazy"
  decoding="async"
  alt={property.title}
/>
```

For the LCP image, prefer eager loading and explicit priority instead of lazy loading.

### Core Web Vitals focus

| Metric | Meaning | Main optimization |
|---|---|---|
| LCP | Loading | Optimize hero image and initial render |
| INP | Interactivity | Reduce long JS tasks |
| CLS | Visual stability | Reserve image dimensions |

## 5. Infinite scrolling and pagination

**Problem:** Search may return thousands of results.

**Approach:** Use cursor-based pagination and render incrementally.

```http
GET /api/v1/search?limit=20
```

```json
{
  "results": [],
  "nextCursor": "cursor_123"
}
```

Frontend techniques:
- `useInfiniteQuery`
- `IntersectionObserver`
- Virtualized lists
- Prefetch next page
- Preserve scroll position
- Cancel stale requests when criteria change

Trade-off:
- Infinite scroll feels smooth, but explicit pagination can be better for footer access and navigation clarity.

## 6. Checkout and payment flow

**Problem:** Payment is asynchronous and failure-prone.

Users may:
- Refresh the page.
- Click Pay multiple times.
- Lose connectivity.
- Complete payment but miss the response.
- Return from an external payment provider.

**Approach:** Model checkout as an explicit state machine.

```text
IDLE
  -> CREATING_RESERVATION
  -> PAYMENT_PENDING
  -> CONFIRMED | FAILED
```

Implementation considerations:
- Disable duplicate submissions.
- Use idempotency keys.
- Display clear status.
- Recover status after refresh.
- Never store sensitive payment credentials in local storage.
- Rely on backend-confirmed payment status, not client assumptions.

---

# Additional senior-level considerations

## Caching strategy

| Data | Caching approach |
|---|---|
| Images | Long-lived CDN caching with versioned URLs |
| JS/CSS | Immutable content-hashed assets |
| Property details | Client cache with revalidation |
| Search results | Cache keyed by search criteria |
| Availability | Short-lived cache with aggressive revalidation |
| Booking status | Always fetch authoritative status |

## Authentication

Use secure, server-managed sessions with `HttpOnly`, `Secure`, and `SameSite` cookies.

Consider:
- Protected checkout routes.
- Session expiration.
- Login redirects.
- Returning users to the original flow after auth.
- Server-side authorization checks.

## Accessibility

- Keyboard-operable date picker.
- Accessible modal focus management.
- Screen-reader labels for map markers.
- Proper labels and validation messaging.
- Visible focus indicators.
- Meaningful image alt text.

## Error handling and resilience

| Failure | Frontend behavior |
|---|---|
| Search API fails | Retry and show error state |
| Image fails | Show fallback image |
| Quote expires | Request fresh quote |
| Booking conflict | Refresh availability and explain issue |
| Payment fails | Preserve safe checkout state |
| Network disconnects | Show connection status |
| Session expires | Re-authenticate and recover flow |

## Responsive design

### Desktop
- Split map and list.
- Sidebar filters.
- Sticky booking widget.

### Mobile
- Single-column cards.
- Bottom-sheet filters.
- Full-screen map.
- Sticky booking CTA.

Use CSS Grid/Flexbox, responsive breakpoints, and touch-friendly controls.

---

# Final architecture decisions and trade-offs

| Decision | Choice | Reason |
|---|---|---|
| Rendering | Hybrid SSR + CSR | SEO plus rich interactivity |
| Search state | URL parameters | Shareable and persistent |
| Server state | TanStack Query | Caching and revalidation |
| Client state | Zustand / Context | Shared UI and auth state |
| Pagination | Cursor-based | Better for changing datasets |
| Images | CDN + responsive image delivery | Lower bandwidth and better performance |
| Booking | Server-authoritative | Prevent double booking |
| Map | Viewport-based loading | Reduce rendering cost |
| Forms | React Hook Form | Simpler validation and submission |
| Routing | Client router + SSR | Navigation plus SEO |

---

# How to present this in an interview

Don’t spend equal time on every section. Drive the conversation toward the hardest decisions.

## Recommended 45-minute flow

1. **0–5 min: Requirements**  
   Clarify guest journey, scope, and non-functional requirements.

2. **5–15 min: Architecture**  
   Explain frontend/backend architecture, rendering strategy, state ownership, and major pages.

3. **15–20 min: Data model**  
   Cover `User`, `Property`, `Reservation`, and ownership boundaries.

4. **20–27 min: APIs**  
   Explain search, listing, quote, and reservation APIs.

5. **27–40 min: Deep dives**  
   Focus on:
   - URL-driven search state
   - Booking consistency
   - Map/list synchronization
   - Performance and image optimization

6. **40–45 min: Closing**  
   Summarize trade-offs, bottlenecks, failure scenarios, and scalability.

---

# Common follow-up questions

## Why choose SSR over CSR for Airbnb?
SEO, faster initial meaningful content, and better link previews. Use CSR where the experience is highly interactive and personalized.

## How do you prevent stale availability information?
Use short-lived caching, revalidate before checkout, and perform atomic backend validation during reservation creation.

## How do you handle 10,000 search results?
Use cursor-based pagination, infinite loading, virtualization, request cancellation, and deduplication.

## Why store search filters in the URL?
For deep linking, browser history, refresh persistence, and shareable results.

## How do you prevent duplicate booking submissions?
Disable duplicate submits in the UI, send idempotency keys, and enforce idempotency on the backend.

## How do you optimize property images?
Use CDN transformations, responsive `srcset`, AVIF/WebP, lazy loading below the fold, and priority loading for the LCP image.

## How do you synchronize the map and listing cards?
Keep a shared `selectedPropertyId` that both views use.

## What if payment succeeds but the browser loses connection?
On refresh or reconnection, fetch the authoritative reservation/payment state from the backend. Never trust only the browser response.

## How do you preserve scroll position when returning from a listing?
Retain search cache, preserve route state, and restore scroll position on return.

## What if a property becomes unavailable during checkout?
Return a conflict response, refresh availability, explain the issue clearly, and let the user choose new dates or another listing.

---

# What makes this a senior-level answer?

| Mid-level answer | Senior-level answer |
|---|---|
| Build a search component | Design URL-synced search state with caching |
| Fetch property data | Design loading, caching, cancellation, and revalidation |
| Display availability | Handle stale inventory and booking conflicts |
| Show property images | Optimize LCP and delivery strategy |
| Implement a booking button | Design an idempotent reservation flow |
| Render a map | Synchronize map/list state efficiently |
| Use global state | Define clear state ownership |

## Strong closing narrative

> I would design Airbnb around the guest’s critical journey: search, discover, evaluate, and book. I would use hybrid rendering for SEO and performance, URL-driven search state for shareability, server-state caching for efficient data fetching, and backend-authoritative availability and booking validation to guarantee correctness. Then I would optimize the experience through image delivery, virtualization, and map/list synchronization.

---

# Final revision checklist

- Clarify functional and non-functional requirements.
- Draw the high-level architecture.
- Explain the component hierarchy.
- Justify SSR vs CSR decisions.
- Separate URL, server, global, and local state.
- Define core entities and relationships.
- Design search and property APIs.
- Design quote and reservation APIs.
- Explain URL synchronization.
- Explain double-booking prevention.
- Explain map/list synchronization.
- Explain image optimization and Core Web Vitals.
- Explain pagination and virtualization.
- Explain checkout failure handling.
- Discuss caching, accessibility, and responsiveness.

## Practice recommendation

Practice this design twice:
1. Once as a complete 45-minute walkthrough.
2. Once focusing only on the three hardest areas:
   - Search-state management
   - Availability / booking consistency
   - Performance optimization

Those deep dives are where senior frontend judgment shows most clearly.
