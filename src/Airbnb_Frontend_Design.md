---
title: "Airbnb Frontend Design"
id: 6b2f83b9-846c-83ee-a698-45bfbe5d8049
created_at: 2026-12-26T09:07:06.486580+00:00
updated_at: 2026-12-26T09:10:31.480089+00:00
model: auto
exported_at: 2026-12-26T11:27:03.547718+00:00
---

# Airbnb Frontend Design

**Model:** `auto` | **Date:** 2026-12-26 09:07:06 UTC

---

### 🧑 User • *09:07:25*

Airbnb  Frontend system design with RADIO framework interview style

---

### 🤖 Assistant (`gpt-6`) • *09:07:27*

---

### 🤖 Assistant (`gpt-6`) • *09:07:33*

---

### 🤖 Assistant (`gpt-6`) • *09:08:42*

---

### 🤖 Assistant (`gpt-6`) • *09:08:42*

---

### 🤖 Assistant (`gpt-6`) • *09:07:32*

# Airbnb Frontend System Design — RADIO Framework

<row align="center" wrap="wrap" gap={2}>
  <badge color="success">Frontend System Design</badge>
  <badge color="info">45-minute interview</badge>
  <badge color="secondary">Senior Frontend Engineer</badge>
</row>

<AsyncImageGroup query={["Airbnb homepage desktop search destination guests date picker UI","Airbnb search results listing cards map interface desktop","Airbnb property detail page photos amenities booking sidebar interface","Airbnb booking checkout reservation confirmation interface"]} aspectRatio="5:4" layout="bento-four"/>

## 1. Problem statement

**Design Airbnb's frontend application**, where users can:

1. Search for accommodations based on destination, dates, and guests.
2. Browse available properties.
3. Filter and sort search results.
4. View property details, photos, amenities, and reviews.
5. Check availability and pricing.
6. Book a property and complete payment.
7. Manage existing reservations.

Our goal is to design a scalable, performant, responsive frontend that provides a seamless booking experience.

### Interview approach — RADIO

RADIO stands for:

| Section | What we cover | Time |
|---|---|---:|
| R — Requirements | Functional and non-functional requirements | 5 min |
| A — Architecture | High-level architecture and component design | 10 min |
| D — Data Model | Entities, state management, relationships | 5 min |
| I — Interface/API | API contracts and frontend integration | 7 min |
| O — Optimizations | Deep dives, performance, scalability, trade-offs | 13 min |
| Closing | Recap and trade-offs | 5 min |
| **Total** | | **45 min** |

---

# R — Requirements (5 minutes)

The first thing you should do in an interview is clarify the scope.

Don't immediately start drawing components.

## 1.1 Functional requirements

Divide the application into user journeys.

<box border radius="lg" gap={3} padding={3}>
  **Journey 1: Search properties**

  <AsyncImage query="Airbnb destination where when who search bar date picker guest selector interface" aspectRatio="16:5" width="100%"/>
  - Enter destination (city, country, location).
  - Select check-in and check-out dates.
  - Select number of adults, children, and infants.
  - Submit search.
  - Display available properties.

  <divider color="subtle"/>
  **Journey 2: Browse search results**

  <AsyncImage query="Airbnb search results cards filters map split view interface" aspectRatio="16:5" width="100%"/>
  - Display property cards.
  - Filter by price, property type, amenities, bedrooms, etc.
  - Sort by relevance or price.
  - Switch between map and list views.
  - Navigate through pagination or infinite scrolling.

  <divider color="subtle"/>
  **Journey 3: Property details**

  <AsyncImage query="Airbnb property detail page gallery amenities reviews host booking panel" aspectRatio="16:5" width="100%"/>
  - View property photos.
  - View descriptions and amenities.
  - Read reviews.
  - View location on a map.
  - Select dates and guests.
  - Check availability and total price.

  <divider color="subtle"/>
  **Journey 4: Booking**

  <AsyncImage query="Airbnb reservation checkout booking price breakdown payment confirmation" aspectRatio="16:5" width="100%"/>
  - Review reservation details.
  - Confirm guest information.
  - Apply discounts if available.
  - Complete payment.
  - Display booking confirmation.

  <divider color="subtle"/>
  **Journey 5: Manage reservations**

  - View upcoming and past trips.
  - View reservation details.
  - Cancel or modify reservations, subject to policy.
  - View booking status.
</box>

## 1.2 Non-functional requirements

| Requirement | Expected behavior |
|---|---|
| Performance | Fast initial page load and navigation |
| Responsiveness | Desktop, tablet, mobile |
| Availability | Graceful handling of API failures |
| Scalability | Handle millions of listings and users |
| SEO | Search engine discoverable property pages |
| Accessibility | Keyboard navigation, screen readers |
| Consistency | Accurate price and availability |
| Security | Protect user sessions and payment flows |

## 1.3 Out of scope

For this interview, we can exclude:

- Host property creation and management.
- Internal recommendation/ML model implementation.
- Payment gateway backend implementation.
- Messaging between guests and hosts.
- Customer support tooling.

**Interviewer communication:**

"I'll focus on the guest-facing Airbnb web experience, especially the critical journey from searching for a property to completing a reservation."

---

# A — Architecture (10 minutes)

This is one of the most important sections.

You should explain:

1. High-level frontend architecture.
2. Page structure.
3. Component hierarchy.
4. Rendering strategy.
5. State management.
6. Data flow.

## 2.1 High-level architecture

<AsyncImage query="modern frontend system architecture diagram server side rendering CDN API gateway search service booking service frontend browser" aspectRatio="16:9" width="100%" fit="contain"/>

Our architecture:

<box border radius="lg" padding={3} gap={2}>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} align="center">
    **Browser / Airbnb Web Application**

    <text color="secondary" size="xs">React + TypeScript</text>
  </box>
  <box align="center">
    <icon name="arrow-down-up" color="secondary" size="lg"/>
  </box>
  <box border radius="md" padding={3} align="center">
    **CDN + Edge Layer**

    <text color="secondary" size="xs">Static assets, image optimization, caching, routing</text>
  </box>
  <box align="center">
    <icon name="arrow-down-up" color="secondary" size="lg"/>
  </box>
  <box background="rgba(16,185,129,0.09)" radius="md" padding={3} align="center">
    **SSR / BFF Layer**

    <text color="secondary" size="xs">Initial HTML, data aggregation, hydration</text>
  </box>
  <box align="center">
    <icon name="arrow-down-up" color="secondary" size="lg"/>
  </box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box border radius="md" padding={2} align="center">
        **Search Service**

        <text color="secondary" size="xs">Listings, filters, sorting</text>
      </box>
    </grid-item>
    <grid-item>
      <box border radius="md" padding={2} align="center">
        **Listing Service**

        <text color="secondary" size="xs">Details, amenities, reviews</text>
      </box>
    </grid-item>
    <grid-item>
      <box border radius="md" padding={2} align="center">
        **Availability Service**

        <text color="secondary" size="xs">Calendar, inventory, pricing</text>
      </box>
    </grid-item>
    <grid-item>
      <box border radius="md" padding={2} align="center">
        **Booking Service**

        <text color="secondary" size="xs">Reservations, checkout</text>
      </box>
    </grid-item>
  </grid>
  <box align="center">
    <icon name="arrow-down-up" color="secondary" size="lg"/>
  </box>
  <box border radius="md" padding={3} align="center">
    **External / Supporting Services**

    <text color="secondary" size="xs">Authentication · Payment · Maps · Reviews</text>
  </box>
</box>

### Explain the architecture

**Browser:**
- Renders the UI.
- Manages user interactions.
- Maintains temporary UI state.
- Handles navigation and client-side caching.

**CDN:**
- Serves JavaScript, CSS, fonts, and images.
- Caches static resources close to users.
- Supports responsive image delivery.

**SSR / BFF:**
- Generates initial HTML for important pages.
- Fetches and aggregates data from backend services.
- Reduces unnecessary browser-to-service requests.

**Backend services:**
- Search handles property discovery.
- Listing handles property information.
- Availability handles dates and inventory.
- Booking handles reservations.

Important interview point: The frontend never owns the final authority for booking availability or payment confirmation.

## 2.2 Page-level architecture

We can organize the application into five main pages.

| Page | Route | Purpose |
|---|---|---|
| Home | `/` | Search destinations |
| Search | `/s/Paris` | Browse properties |
| Listing | `/rooms/:id` | Property details |
| Checkout | `/booking/:id` | Reservation |
| Trips | `/trips` | Manage reservations |

### Routing strategy

Use URL-based navigation.

Example:

```text
/s/Paris?
checkin=2027-01-10&
checkout=2027-01-15&
adults=2&
children=1
```

Why?

- Search can be shared.
- Browser back/forward works.
- Refresh preserves search state.
- Search pages are bookmarkable.
- Important pages can be indexed.

## 2.3 Component hierarchy

This is where you demonstrate actual frontend engineering knowledge.

<box border radius="lg" padding={3} gap={2}>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={2} align="center">
    **App**
  </box>
  <box align="center"><icon name="arrow-down" color="secondary"/></box>
  <box border radius="md" padding={2} align="center">
    **AppLayout**

    <text color="secondary" size="xs">Header · SearchBar · Footer · ModalHost</text>
  </box>
  <box align="center"><icon name="arrow-down" color="secondary"/></box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box border radius="md" padding={2} gap={2}>
        **SearchPage**
        <box background="surface-secondary" radius="md" padding={2}>
          FilterPanel
        </box>
        <box background="surface-secondary" radius="md" padding={2}>
          ResultsHeader
        </box>
        <box background="surface-secondary" radius="md" padding={2}>
          PropertyList
          <text color="secondary" size="xs">PropertyCard × N</text>
        </box>
        <box background="surface-secondary" radius="md" padding={2}>
          MapView
        </box>
      </box>
    </grid-item>
    <grid-item>
      <box border radius="md" padding={2} gap={2}>
        **ListingPage**
        <box background="surface-secondary" radius="md" padding={2}>
          PhotoGallery
        </box>
        <box background="surface-secondary" radius="md" padding={2}>
          ListingInformation
        </box>
        <box background="surface-secondary" radius="md" padding={2}>
          Amenities
        </box>
        <box background="surface-secondary" radius="md" padding={2}>
          Reviews
        </box>
        <box background="surface-secondary" radius="md" padding={2}>
          BookingWidget
        </box>
      </box>
    </grid-item>
    <grid-item>
      <box border radius="md" padding={2} gap={2}>
        **CheckoutPage**
        <box background="surface-secondary" radius="md" padding={2}>ReservationSummary</box>
        <box background="surface-secondary" radius="md" padding={2}>GuestInformation</box>
        <box background="surface-secondary" radius="md" padding={2}>PaymentForm</box>
        <box background="surface-secondary" radius="md" padding={2}>PriceBreakdown</box>
      </box>
    </grid-item>
    <grid-item>
      <box border radius="md" padding={2} gap={2}>
        **TripsPage**
        <box background="surface-secondary" radius="md" padding={2}>TripTabs</box>
        <box background="surface-secondary" radius="md" padding={2}>ReservationCard</box>
        <box background="surface-secondary" radius="md" padding={2}>CancellationDialog</box>
      </box>
    </grid-item>
  </grid>
</box>

### Example folder structure

```text
src/
├── app/
│   ├── App.tsx
│   ├── router.tsx
│   └── providers.tsx
│
├── components/
│   ├── SearchBar/
│   ├── DatePicker/
│   ├── GuestSelector/
│   ├── PropertyCard/
│   ├── PhotoGallery/
│   ├── FilterPanel/
│   └── MapView/
│
├── features/
│   ├── search/
│   ├── listing/
│   ├── booking/
│   ├── checkout/
│   └── trips/
│
├── services/
│   ├── searchApi.ts
│   ├── listingApi.ts
│   ├── availabilityApi.ts
│   └── bookingApi.ts
│
├── hooks/
├── store/
├── utils/
└── types/
```

## 2.4 Rendering strategy

This is an important discussion for Airbnb.

Would you choose CSR, SSR, or SSG?

My answer: **Hybrid rendering.**

| Page | Rendering | Reason |
|---|---|---|
| Homepage | SSR | SEO and fast initial content |
| Search results | SSR + hydration | SEO and initial property data |
| Property details | SSR + hydration | Search engine discoverability |
| Checkout | CSR / protected SSR | User-specific dynamic data |
| Trips | CSR / protected SSR | Authenticated user-specific data |
| Static assets | CDN | Fast delivery |

### Why SSR for property details?

Suppose someone shares an Airbnb property URL.

If the page is CSR-only:

1. Browser downloads JavaScript.
2. JavaScript executes.
3. API fetches property information.
4. Browser renders the property.

This can delay meaningful content and impact SEO.

With SSR:

1. Server fetches property data.
2. Server generates HTML.
3. Browser immediately receives meaningful content.
4. React hydrates the page.
5. Subsequent interactions happen client-side.

We can also use streaming SSR and selective hydration to improve perceived performance.

## 2.5 State management

We should not put everything into a single global store.

Separate state based on ownership and lifetime.

| State | Example | Storage |
|---|---|---|
| URL state | Destination, dates, guests, filters | URL |
| Server state | Listings, reviews, availability | React Query / TanStack Query |
| Global client state | Auth, currency, preferences | Context / Zustand |
| Local UI state | Modal, accordion, gallery index | useState |
| Form state | Checkout information | React Hook Form |

**Important distinction:**

Search filters belong in URL state because they must survive refresh and be shareable.

API responses belong in server state because they need caching, revalidation, and synchronization.

---

# D — Data Model (5 minutes)

Now explain the data structures required by the frontend.

We need to identify the important entities and their relationships.

## 3.1 Core entities

<box border radius="lg" padding={3} gap={3}>
  **User**
  ```typescript
  interface User {
    id: string;
    name: string;
    email: string;
    avatar: string;
  }
  ```
  <divider color="subtle"/>
  **Property**
  ```typescript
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
  ```
  <divider color="subtle"/>
  **SearchCriteria**
  ```typescript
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
  ```
  <divider color="subtle"/>
  **Reservation**
  ```typescript
  interface Reservation {
    id: string;
    propertyId: string;
    guestId: string;
    checkIn: string;
    checkOut: string;
    guests: number;
    totalPrice: number;
    status:
      | "pending"
      | "confirmed"
      | "cancelled";
  }
  ```
  <divider color="subtle"/>
  **Review**
  ```typescript
  interface Review {
    id: string;
    propertyId: string;
    userId: string;
    rating: number;
    comment: string;
    createdAt: string;
  }
  ```
</box>

## 3.2 Entity relationship

<AsyncImage query="Airbnb booking database ER diagram User Property Reservation Review relationship" aspectRatio="16:9" width="100%" fit="contain"/>

Conceptually:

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

### Important data modeling decision

Do not store all property information inside the reservation object.

Store IDs and fetch the required information independently.

Why?

- Property data changes.
- Reviews change.
- Availability changes.
- Reservations need an independent lifecycle.

The frontend can normalize frequently reused entities by ID.

## 3.3 Data ownership

One important distinction to mention:

| Data | Source of truth |
|---|---|
| Search criteria | URL |
| Search result cache | Client query cache |
| Property information | Listing backend |
| Availability | Availability backend |
| Final price | Backend pricing system |
| Booking status | Booking backend |
| Payment status | Payment backend |

**Interview statement:**

"The frontend can optimistically update UI state, but the backend remains the source of truth for availability, pricing, reservations, and payment."

---

# I — Interface / APIs (7 minutes)

Now explain how the frontend communicates with backend services.

Don't just list APIs. Explain the contract and when each API is called.

## 4.1 Search properties

```http
GET /api/v1/search?
  destination=Paris&
  checkIn=2027-01-10&
  checkOut=2027-01-15&
  adults=2&
  page=1&
  limit=20
```

Response:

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
- Debounce autocomplete requests.
- Show skeleton loaders.
- Handle empty results.
- Support pagination or cursor-based loading.
- Cache responses by search criteria.

## 4.2 Destination autocomplete

```http
GET /api/v1/locations/autocomplete?q=Par
```

Response:

```json
{
  "suggestions": [
    {
      "id": "loc_1",
      "name": "Paris",
      "type": "CITY",
      "country": "France"
    }
  ]
}
```

Frontend behavior:

- Debounce input by approximately 250–300 ms.
- Cancel outdated requests using AbortController.
- Display suggestions.
- Support keyboard navigation.
- Handle no suggestions.

## 4.3 Get property details

```http
GET /api/v1/properties/property_101
```

Response:

```json
{
  "id": "property_101",
  "title": "Beautiful Paris Apartment",
  "description": "Apartment near the city center",
  "pricePerNight": 150,
  "currency": "EUR",
  "images": [],
  "amenities": ["WiFi", "Kitchen"],
  "rating": 4.9,
  "maxGuests": 4
}
```

## 4.4 Check availability and pricing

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

Why quote API?

Because the final price might include:

- Number of nights.
- Seasonal pricing.
- Cleaning fees.
- Service fees.
- Taxes.
- Discounts.

The frontend should display the backend-calculated price rather than independently calculating the final amount.

## 4.5 Create reservation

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

Response:

```json
{
  "reservationId": "res_123",
  "status": "confirmed"
}
```

In reality, reservation and payment may involve separate operations or a payment-intent workflow.

Important considerations:

- Idempotency key to prevent duplicate reservations.
- Server-side availability validation.
- Server-side price validation.
- Payment failure handling.
- Reservation status polling or updates.

## 4.6 API loading and error states

Every API integration should support:

| State | UI behavior |
|---|---|
| Idle | Initial UI |
| Loading | Skeleton / spinner |
| Success | Render data |
| Empty | No results message |
| Error | Retry option |
| Stale | Show cached data with refresh |

Example:

```typescript
const {
  data,
  isLoading,
  isError,
  refetch
} = useQuery({
  queryKey: ["search", searchCriteria],
  queryFn: () => searchProperties(searchCriteria)
});
```

---

# O — Optimizations and Deep Dives (13 minutes)

This is where you demonstrate senior-level frontend thinking.

Don't spend all your time explaining component names. Interviewers want to understand your decisions and trade-offs.

I would prioritize these six deep dives.

## Deep Dive 1: Search experience and URL synchronization

<badge color="success">High priority</badge>

**Problem**

A user searches for:

```text
Destination: Paris
Check-in: Jan 10
Check-out: Jan 15
Guests: 2
```

They apply a price filter, open a property, then press the browser back button.

We should preserve their original search state.

**Approach**

Use the URL as the canonical representation of shareable search state.

Example:

```text
/s/Paris?
checkin=2027-01-10&
checkout=2027-01-15&
adults=2&
minPrice=100&
maxPrice=300
```

Data flow:

<box border radius="lg" padding={3} gap={2}>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={2} align="center">
    User changes filters
  </box>
  <box align="center"><icon name="arrow-down" color="secondary"/></box>
  <box border radius="md" padding={2} align="center">
    Update URL query parameters
  </box>
  <box align="center"><icon name="arrow-down" color="secondary"/></box>
  <box border radius="md" padding={2} align="center">
    Parse search criteria
  </box>
  <box align="center"><icon name="arrow-down" color="secondary"/></box>
  <box border radius="md" padding={2} align="center">
    Fetch properties using query key
  </box>
  <box align="center"><icon name="arrow-down" color="secondary"/></box>
  <box background="rgba(16,185,129,0.09)" radius="md" padding={2} align="center">
    Update results and cache
  </box>
</box>

Example:

```javascript
const params = new URLSearchParams(
  window.location.search
);

params.set("adults", "2");
params.set("maxPrice", "300");

history.pushState(
  {},
  "",
  `?${params.toString()}`
);
```

In a real application, use the router's navigation APIs so route state and browser history remain synchronized.

**Edge cases**

- Invalid dates.
- Check-out before check-in.
- Zero adults.
- Invalid price range.
- Browser back/forward.
- Direct URL access.
- Refresh.

**Trade-off**

Updating the URL on every keystroke can create too many browser history entries. Use `replaceState` for intermediate edits and `pushState` for meaningful search submissions or committed changes.

---

## Deep Dive 2: Availability and booking consistency

<badge color="success">Very high priority</badge>

This is probably the most important business-critical deep dive.

**Problem**

Two users are viewing the same property for the same dates.

Both users see it as available.

Both click Book.

Only one reservation should succeed if inventory is limited to one booking for that date range.

How do we prevent double booking?

**Approach**

Never trust the frontend's cached availability as the final authority.

Flow:

<box border radius="lg" padding={3} gap={2}>
  <box background="rgba(59,130,246,0.10)" padding={2} radius="md" align="center">
    User selects property and dates
  </box>
  <box align="center"><icon name="arrow-down" color="secondary"/></box>
  <box border radius="md" padding={2} align="center">
    Frontend requests availability and price quote
  </box>
  <box align="center"><icon name="arrow-down" color="secondary"/></box>
  <box border radius="md" padding={2} align="center">
    Backend validates dates and calculates price
  </box>
  <box align="center"><icon name="arrow-down" color="secondary"/></box>
  <box background="rgba(16,185,129,0.09)" padding={2} radius="md" align="center">
    User confirms booking
  </box>
  <box align="center"><icon name="arrow-down" color="secondary"/></box>
  <box border radius="md" padding={2} align="center">
    Backend atomically validates inventory and creates reservation / hold
  </box>
  <box align="center"><icon name="arrow-down" color="secondary"/></box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box background="rgba(16,185,129,0.10)" radius="md" padding={2} align="center">
        **Success**

        <text size="xs" color="secondary">Payment and confirmation flow</text>
      </box>
    </grid-item>
    <grid-item>
      <box background="rgba(239,68,68,0.10)" radius="md" padding={2} align="center">
        **Conflict**

        <text size="xs" color="secondary">Show unavailable dates and retry</text>
      </box>
    </grid-item>
  </grid>
</box>

Frontend responsibilities:

1. Fetch availability when dates change.
2. Display an updated price quote.
3. Disable the booking action during submission.
4. Send an idempotency key.
5. Handle expired quotes.
6. Handle HTTP 409 conflict.
7. Show updated availability if booking fails.

Example:

```javascript
async function createReservation(payload) {
  try {
    return await api.post(
      "/reservations",
      payload,
      {
        headers: {
          "Idempotency-Key": crypto.randomUUID()
        }
      }
    );
  } catch (error) {
    if (error.response?.status === 409) {
      throw new Error(
        "Property is no longer available"
      );
    }

    throw error;
  }
}
```

**Trade-off**

We can optimistically update UI interactions, but we must never optimistically declare a reservation confirmed.

---

## Deep Dive 3: Search results and map synchronization

<badge color="success">High priority</badge>

Airbnb has a list view and a map view.

How do we keep them synchronized?

<AsyncImage query="Airbnb split screen map and search property cards desktop UI" aspectRatio="16:9" width="100%"/>

**Problem**

When a user hovers over a property card, the corresponding map marker should highlight.

When a user clicks a marker, the corresponding property card should highlight.

**Approach**

Maintain the selected property ID in shared page state.

```javascript
const [selectedPropertyId, setSelectedPropertyId] =
  useState(null);
```

Property card:

```jsx
<PropertyCard
  property={property}
  selected={
    selectedPropertyId === property.id
  }
  onMouseEnter={() =>
    setSelectedPropertyId(property.id)
  }
/>
```

Map marker:

```jsx
<MapMarker
  property={property}
  selected={
    selectedPropertyId === property.id
  }
  onClick={() =>
    setSelectedPropertyId(property.id)
  }
/>
```

**Architecture decision**

Use one source of truth for selection.

Do not maintain independent selected IDs in the map and property list.

**Additional considerations**

- Debounce map viewport changes.
- Fetch new listings when the map moves.
- Cluster markers when many properties exist.
- Virtualize property cards.
- Avoid unnecessary marker and card re-renders.

**Trade-off**

Rendering every map marker and every property card simultaneously becomes expensive. Use clustering, virtualization, and viewport-based loading.

---

## Deep Dive 4: Image optimization and Core Web Vitals

<badge color="success">High priority</badge>

Airbnb is an image-heavy application.

Property images can significantly affect page performance.

**Problem**

A search result page might contain dozens of property cards, each with multiple high-resolution images.

Downloading all images immediately wastes bandwidth.

**Approach**

1. Use CDN image transformations.
2. Generate multiple image sizes.
3. Serve modern formats like WebP or AVIF where supported.
4. Lazy-load images below the fold.
5. Prioritize the hero image.
6. Reserve image dimensions to prevent layout shifts.
7. Use responsive image sources.

Example:

```jsx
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

For the LCP image, use eager loading and appropriate fetch priority instead of lazy loading.

### Core Web Vitals

| Metric | What it measures | Optimization |
|---|---|---|
| LCP | Loading | Optimize hero image |
| INP | Interactivity | Reduce long JS tasks |
| CLS | Visual stability | Reserve image dimensions |

**Interview example:**

"If the property card images are causing poor LCP, I would first identify the LCP element, optimize its image delivery, prioritize its request, and defer below-the-fold images."

---

## Deep Dive 5: Infinite scrolling and pagination

**Problem**

Suppose the search returns 10,000 properties.

We should not render all 10,000 cards.

**Approach**

Use cursor-based pagination.

```http
GET /api/v1/search?limit=20
```

Response:

```json
{
  "results": [],
  "nextCursor": "cursor_123"
}
```

Next request:

```http
GET /api/v1/search?
  limit=20&
  cursor=cursor_123
```

Frontend implementation:

```javascript
const {
  data,
  fetchNextPage,
  hasNextPage,
  isFetchingNextPage
} = useInfiniteQuery({
  queryKey: ["properties", searchCriteria],
  queryFn: ({ pageParam }) =>
    searchProperties({
      ...searchCriteria,
      cursor: pageParam
    }),
  initialPageParam: null,
  getNextPageParam: (lastPage) =>
    lastPage.nextCursor
});
```

Use IntersectionObserver to detect when the user reaches the end of the list.

**Additional optimizations**

- Virtualize long lists.
- Prefetch the next page.
- Preserve scroll position when navigating back.
- Deduplicate records.
- Cancel requests when search criteria change.

**Trade-off**

Infinite scrolling can make reaching the footer and navigating back harder. For some experiences, explicit pagination may be preferable.

---

## Deep Dive 6: Checkout and payment flow

**Problem**

Payment is asynchronous and can fail.

The user might:

- Refresh the page.
- Click Pay multiple times.
- Lose network connectivity.
- Complete payment but fail to receive the response.
- Return from an external payment provider.

**Approach**

Use an explicit booking state machine.

<box border radius="lg" padding={3} gap={2}>
  <box background="rgba(59,130,246,0.10)" padding={2} radius="md" align="center">
    **IDLE**
  </box>
  <box align="center"><icon name="arrow-down" color="secondary"/></box>
  <box border radius="md" padding={2} align="center">
    **CREATING_RESERVATION**
  </box>
  <box align="center"><icon name="arrow-down" color="secondary"/></box>
  <box border radius="md" padding={2} align="center">
    **PAYMENT_PENDING**
  </box>
  <box align="center"><icon name="arrow-down" color="secondary"/></box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box background="rgba(16,185,129,0.10)" padding={2} radius="md" align="center">
        **CONFIRMED**
      </box>
    </grid-item>
    <grid-item>
      <box background="rgba(239,68,68,0.10)" padding={2} radius="md" align="center">
        **FAILED**
      </box>
    </grid-item>
  </grid>
</box>

Frontend implementation considerations:

- Disable duplicate submissions.
- Use idempotency keys.
- Display clear payment status.
- Retrieve reservation status after refresh.
- Do not store sensitive payment credentials in local storage.
- Never assume a successful client-side callback means payment is complete.
- Use server-confirmed status and payment-provider webhooks through the backend.

**Trade-off**

We should prioritize correctness over optimistic UX in checkout.

---

## 5. Additional senior-level considerations

These are useful if the interviewer wants to go deeper.

### 5.1 Caching strategy

| Data | Caching approach |
|---|---|
| Images | Long-lived CDN caching with versioned URLs |
| JS/CSS | Immutable content-hashed assets |
| Property details | Client cache with revalidation |
| Search results | Cache keyed by search criteria |
| Availability | Short-lived cache / revalidation |
| Booking status | Fetch authoritative status |

Availability needs more frequent validation than static property descriptions.

### 5.2 Authentication

Use secure, server-managed sessions, preferably with HttpOnly, Secure, SameSite cookies.

Consider:

- Protected checkout routes.
- Session expiration.
- Login redirects.
- Return to the original checkout after authentication.
- Authorization checks on the server.

### 5.3 Accessibility

- Keyboard-operable date picker.
- Accessible modal focus management.
- Screen-reader labels for map markers.
- Proper form labels and validation messages.
- Visible focus indicators.
- Accessible image descriptions.

### 5.4 Error handling and resilience

| Failure | Frontend behavior |
|---|---|
| Search API fails | Retry and show error |
| Image fails | Display fallback image |
| Availability expires | Request fresh quote |
| Booking conflict | Refresh availability |
| Payment fails | Preserve safe checkout state |
| Network disconnects | Show connection status |
| Session expires | Re-authenticate |

### 5.5 Responsive design

<grid columns={2} gap={3}>
  <grid-item>
    <AsyncImage query="Airbnb desktop search results split map and property cards" aspectRatio="5:4" width="100%"/>
    **Desktop**
    - Split map and list.
    - Sidebar filters.
    - Sticky booking widget.
  </grid-item>
  <grid-item>
    <AsyncImage query="Airbnb mobile search results app property cards interface" aspectRatio="5:4" width="100%"/>
    **Mobile**
    - Single-column cards.
    - Bottom-sheet filters.
    - Full-screen map.
    - Sticky booking CTA.
  </grid-item>
</grid>

Use CSS Grid/Flexbox, responsive breakpoints, and touch-friendly controls.

---

# 6. Final architecture decisions and trade-offs

Interviewers often ask: "Why did you choose this approach instead of another?"

Prepare these answers.

| Decision | Choice | Reason |
|---|---|---|
| Rendering | Hybrid SSR + CSR | SEO and interactivity |
| Search state | URL parameters | Shareable and persistent |
| Server state | TanStack Query | Caching and revalidation |
| Client state | Zustand / Context | Shared UI and auth state |
| Pagination | Cursor-based | Better for changing datasets |
| Images | CDN + responsive images | Reduce bandwidth |
| Booking | Server-authoritative | Prevent double booking |
| Map | Viewport-based loading | Reduce rendering cost |
| Forms | React Hook Form | Manage checkout validation |
| Routing | Client-side router + SSR | Navigation and SEO |

# 7. How to present this in a real interview

Don't explain every section with equal depth. Drive the conversation.

Here is the order I recommend:

<box border radius="lg" padding={3} gap={3}>
  <title size="lg">45-minute interview execution plan</title>
  <list connector="solid" marker="number" gap={3}>
    <list-item>
      **0–5 min: Requirements**

      Clarify guest journey, scope, and non-functional requirements.
    </list-item>
    <list-item>
      **5–15 min: Architecture**

      Draw frontend/backend architecture, component hierarchy, SSR strategy, and state ownership.
    </list-item>
    <list-item>
      **15–20 min: Data model**

      Explain User, Property, Reservation, Review, and data ownership.
    </list-item>
    <list-item>
      **20–27 min: APIs**

      Explain search, listing, availability, pricing, and reservation APIs.
    </list-item>
    <list-item>
      **27–40 min: Deep dives**

      Spend most of your time on:
      1. Search and URL synchronization.
      2. Booking consistency.
      3. Map/list synchronization.
      4. Performance and image optimization.
    </list-item>
    <list-item>
      **40–45 min: Closing**

      Discuss trade-offs, bottlenecks, failure scenarios, and scalability.
    </list-item>
  </list>
</box>

# 8. Interviewer follow-up questions

These are the questions I would expect in a senior frontend system design interview.

{@body const questions = [{q:"Why would you choose SSR over CSR for Airbnb?",a:"SEO, faster initial meaningful content, and better link previews. Use CSR for highly interactive, authenticated experiences where SEO is less important."},{q:"How would you prevent stale availability information?",a:"Use short-lived caching, revalidate before checkout, and perform atomic availability validation on the backend during reservation creation."},{q:"How would you handle 10,000 search results?",a:"Cursor-based pagination, infinite loading, list virtualization, request cancellation, and deduplication."},{q:"Why store search filters in the URL?",a:"Deep linking, browser history, refresh persistence, and shareable search results."},{q:"How do you prevent duplicate booking submissions?",a:"Disable repeated submission in the UI, use idempotency keys, and enforce idempotency on the backend."},{q:"How would you optimize Airbnb's property images?",a:"CDN transformations, responsive srcset, AVIF/WebP, lazy loading below the fold, and prioritizing the LCP image."},{q:"How would you synchronize the map and listing cards?",a:"Maintain a shared selectedPropertyId and use it to highlight both the marker and card."},{q:"What happens if payment succeeds but the browser loses connection?",a:"Retrieve the reservation/payment status from the backend after reconnection or page refresh. Never rely solely on the browser response."},{q:"How would you preserve search scroll position when returning from a listing?",a:"Preserve route state and scroll position, retain the search cache, and restore the position when returning to the results page."},{q:"How would you handle a property becoming unavailable during checkout?",a:"Return a conflict response, refresh availability, explain the issue, and ask the user to select alternative dates or another property."}]}
{@body const [expanded,setExpanded] = DIL.useState(-1)}
<box border radius="lg" padding={2} gap={1}>
  {#each questions as item,i}
    <pressable padding={3} radius="md" background={expanded===i?"surface-secondary":"surface"} onClick={()=>setExpanded(expanded===i?-1:i)}>
      <row align="center" gap={2}>
        <box flex="1">
          **{i+1}. {item.q}**
        </box>
        <icon name={expanded===i?"chevron-up":"chevron-down"} color="secondary"/>
      </row>
      {#if expanded===i}
        <text color="secondary" size="sm">{item.a}</text>
      {/if}
    </pressable>
    {#if i!==questions.length-1}
      <divider color="subtle"/>
    {/if}
  {/each}
</box>

# 9. What makes this a senior-level answer?

The difference between a mid-level and senior-level frontend design answer is the depth of reasoning.

| Mid-level answer | Senior-level answer |
|---|---|
| Build a search component | Synchronize search state with URL and cache |
| Fetch property data | Design loading, caching, cancellation and revalidation |
| Display availability | Handle stale inventory and booking conflicts |
| Show property images | Optimize LCP and image delivery |
| Implement a booking button | Design an idempotent reservation flow |
| Render a map | Synchronize map and list state efficiently |
| Use global state | Define clear state ownership |

**Your strongest interview narrative should be:**

> "I would design Airbnb around the guest's critical journey: search, discover, evaluate, and book. I would use hybrid rendering for SEO and performance, URL-driven search state for shareability, server-state caching for efficient data fetching, and backend-authoritative availability and booking validation to guarantee correctness. Then I would optimize the experience through image delivery, virtualization, and map/list synchronization."

---

## 10. Final revision checklist

{@body const checks = ["Clarify functional and non-functional requirements","Draw high-level frontend architecture","Explain component hierarchy","Explain SSR vs CSR decisions","Separate URL, server, global and local state","Define core entities and relationships","Design search and property APIs","Design availability, quote and reservation APIs","Explain URL synchronization","Explain double-booking prevention","Explain map/list synchronization","Explain image optimization and Core Web Vitals","Explain pagination and virtualization","Explain checkout failure handling","Discuss caching, accessibility and responsiveness"]}
{@body const [done,setDone] = DIL.useState([])}
<box border radius="lg" padding={3} gap={3}>
  <row align="center" justify="between">
    **Airbnb interview preparation**
    <badge color={done.length===checks.length?"success":"info"}>{done.length}/{checks.length} completed</badge>
  </row>
  <box background="surface-tertiary" radius="full" height="7px" clip>
    <box background="#16A34A" height="7px" radius="full" width={`${done.length/checks.length*100}%`}/>
  </box>
  {#each checks as item,i}
    <checkbox key={i} checked={done.includes(i)} onChange={v=>setDone(old=>v?[...old,i]:old.filter(x=>x!==i))}>{item}</checkbox>
  {/each}
  <button block color="secondary" variant="outline" size="sm" onClick={()=>setDone([])}>Reset checklist</button>
</box>

**My recommendation:** Practice the Airbnb design twice. First, explain the complete architecture in 45 minutes. Second, spend the entire session on the three hardest areas: search-state management, availability/booking consistency, and performance.

Those three deep dives are where you can demonstrate genuine senior frontend engineering judgment. <MemoryCite />

---

### 🧑 User • *09:10:19*

Add this as high level architecture

---

### ⚙️ Tool (`gpt-6`) • *09:10:20*

---

### ⚙️ Tool (`gpt-6`) • *09:10:20*

[L1] <svg id="mmd-_r_2u1_-dialog" width="100%" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" class="flowchart" style="overflow: hidden; max-width: none; font-family: &quot;Inter var&quot;, ui-sans-serif, system-ui, sans-serif; width: 100%; height: 100%;" role="graphics-document document" aria-roledescription="flowchart-v2" xmlns:ev="http://www.w3.org/2001/xml-events"><defs><filter id="mmd-_r_2u1_-dialog-drop-shadow" height="130%" width="130%"><feDropShadow dx="4" dy="4" stdDeviation="0" flood-opacity="0.06" flood-color="#FFFFFF"></feDropShadow></filter></defs><defs><filter id="mmd-_r_2u1_-dialog-drop-shadow-small" height="150%" width="150%"><feDropShadow dx="2" dy="2" stdDeviation="0" flood-opacity="0.06" flood-color="#FFFFFF"></feDropShadow></filter></defs><g id="viewport-20261226090916949" class="svg-pan-zoom_viewport" transform="matrix(0.7031602708803611,0,0,0.7031602708803611,19.921531311276283,0)" style="transform: matrix(0.70316, 0, 0, 0.70316, 19.9215, 0);"><style>#mmd-_r_2u1_-dialog{font-family:'Inter var',ui-sans-serif,system-ui,sans-serif;font-size:16px;fill:#ccc;}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#mmd-_r_2u1_-dialog .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#mmd-_r_2u1_-dialog .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#mmd-_r_2u1_-dialog .error-icon{fill:#a44141;}#mmd-_r_2u1_-dialog .error-text{fill:#ddd;stroke:#ddd;}#mmd-_r_2u1_-dialog .edge-thickness-normal{stroke-width:1px;}#mmd-_r_2u1_-dialog .edge-thickness-thick{stroke-width:3.5px;}#mmd-_r_2u1_-dialog .edge-pattern-solid{stroke-dasharray:0;}#mmd-_r_2u1_-dialog .edge-thickness-invisible{stroke-width:0;fill:none;}#mmd-_r_2u1_-dialog .edge-pattern-dashed{stroke-dasharray:3;}#mmd-_r_2u1_-dialog .edge-pattern-dotted{stroke-dasharray:2;}#mmd-_r_2u1_-dialog .marker{fill:lightgrey;stroke:lightgrey;}#mmd-_r_2u1_-dialog .marker.cross{stroke:lightgrey;}#mmd-_r_2u1_-dialog svg{font-family:'Inter var',ui-sans-serif,system-ui,sans-serif;font-size:16px;}#mmd-_r_2u1_-dialog p{margin:0;}#mmd-_r_2u1_-dialog .label{font-family:'Inter var',ui-sans-serif,system-ui,sans-serif;color:#ccc;}#mmd-_r_2u1_-dialog .cluster-label text{fill:#F9FFFE;}#mmd-_r_2u1_-dialog .cluster-label span{color:#F9FFFE;}#mmd-_r_2u1_-dialog .cluster-label span p{background-color:transparent;}#mmd-_r_2u1_-dialog .label text,#mmd-_r_2u1_-dialog span{fill:#ccc;color:#ccc;}#mmd-_r_2u1_-dialog .node rect,#mmd-_r_2u1_-dialog .node circle,#mmd-_r_2u1_-dialog .node ellipse,#mmd-_r_2u1_-dialog .node polygon,#mmd-_r_2u1_-dialog .node path{fill:#1f2020;stroke:#ccc;stroke-width:1px;}#mmd-_r_2u1_-dialog .rough-node .label text,#mmd-_r_2u1_-dialog .node .label text,#mmd-_r_2u1_-dialog .image-shape .label,#mmd-_r_2u1_-dialog .icon-shape .label{text-anchor:middle;}#mmd-_r_2u1_-dialog .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#mmd-_r_2u1_-dialog .rough-node .label,#mmd-_r_2u1_-dialog .node .label,#mmd-_r_2u1_-dialog .image-shape .label,#mmd-_r_2u1_-dialog .icon-shape .label{text-align:center;}#mmd-_r_2u1_-dialog .node.clickable{cursor:pointer;}#mmd-_r_2u1_-dialog .root .anchor path{fill:lightgrey!important;stroke-width:0;stroke:lightgrey;}#mmd-_r_2u1_-dialog .arrowheadPath{fill:lightgrey;}#mmd-_r_2u1_-dialog .edgePath .path{stroke:lightgrey;stroke-width:1px;}#mmd-_r_2u1_-dialog .flowchart-link{stroke:lightgrey;fill:none;}#mmd-_r_2u1_-dialog .edgeLabel{background-color:hsl(0, 0%, 34.4117647059%);text-align:center;}#mmd-_r_2u1_-dialog .edgeLabel p{background-color:hsl(0, 0%, 34.4117647059%);}#mmd-_r_2u1_-dialog .edgeLabel rect{opacity:0.5;background-color:hsl(0, 0%, 34.4117647059%);fill:hsl(0, 0%, 34.4117647059%);}#mmd-_r_2u1_-dialog .labelBkg{background-color:rgba(87.75, 87.75, 87.75, 0.5);}#mmd-_r_2u1_-dialog .cluster rect{fill:hsl(180, 1.5873015873%, 28.3529411765%);stroke:rgba(255, 255, 255, 0.25);stroke-width:1px;}#mmd-_r_2u1_-dialog .cluster text{fill:#F9FFFE;}#mmd-_r_2u1_-dialog .cluster span{color:#F9FFFE;}#mmd-_r_2u1_-dialog div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:'Inter var',ui-sans-serif,system-ui,sans-serif;font-size:12px;background:hsl(20, 1.5873015873%, 12.3529411765%);border:1px solid rgba(255, 255, 255, 0.25);border-radius:2px;pointer-events:none;z-index:100;}#mmd-_r_2u1_-dialog .flowchartTitleText{text-anchor:middle;font-size:18px;fill:#ccc;}#mmd-_r_2u1_-dialog rect.text{fill:none;stroke-width:0;}#mmd-_r_2u1_-dialog .icon-shape,#mmd-_r_2u1_-dialog .image-shape{background-color:hsl(0, 0%, 34.4117647059%);text-align:center;}#mmd-_r_2u1_-dialog .icon-shape p,#mmd-_r_2u1_-dialog .image-shape p{background-color:hsl(0, 0%, 34.4117647059%);padding:2px;}#mmd-_r_2u1_-dialog .icon-shape .label rect,#mmd-_r_2u1_-dialog .image-shape .label rect{opacity:0.5;background-color:hsl(0, 0%, 34.4117647059%);fill:hsl(0, 0%, 34.4117647059%);}#mmd-_r_2u1_-dialog .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#mmd-_r_2u1_-dialog .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#mmd-_r_2u1_-dialog .node .neo-node{stroke:#ccc;}#mmd-_r_2u1_-dialog [data-look="neo"].node rect,#mmd-_r_2u1_-dialog [data-look="neo"].cluster rect,#mmd-_r_2u1_-dialog [data-look="neo"].node polygon{stroke:url(#mmd-_r_2u1_-dialog-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#mmd-_r_2u1_-dialog [data-look="neo"].node path{stroke:url(#mmd-_r_2u1_-dialog-gradient);stroke-width:1px;}#mmd-_r_2u1_-dialog [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#mmd-_r_2u1_-dialog [data-look="neo"].node .neo-line path{stroke:#ccc;filter:none;}#mmd-_r_2u1_-dialog [data-look="neo"].node circle{stroke:url(#mmd-_r_2u1_-dialog-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#mmd-_r_2u1_-dialog [data-look="neo"].node circle .state-start{fill:#000000;}#mmd-_r_2u1_-dialog [data-look="neo"].icon-shape .icon{fill:url(#mmd-_r_2u1_-dialog-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#mmd-_r_2u1_-dialog [data-look="neo"].icon-shape .icon-neo path{stroke:url(#mmd-_r_2u1_-dialog-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#mmd-_r_2u1_-dialog :root{--mermaid-font-family:'Inter var',ui-sans-serif,system-ui,sans-serif;}</style><g><marker id="mmd-_r_2u1_-dialog_flowchart-v2-pointEnd" class="marker flowchart-v2" viewBox="0 0 10 10" refX="5" refY="5" markerUnits="userSpaceOnUse" markerWidth="8" markerHeight="8" orient="auto"><path d="M 0 0 L 10 5 L 0 10 z" class="arrowMarkerPath" style="stroke-width: 1; stroke-dasharray: 1, 0;"></path></marker><marker id="mmd-_r_2u1_-dialog_flowchart-v2-pointStart" class="marker flowchart-v2" viewBox="0 0 10 10" refX="4.5" refY="5" markerUnits="userSpaceOnUse" markerWidth="8" markerHeight="8" orient="auto"><path d="M 0 5 L 10 10 L 10 0 z" class="arrowMarkerPath" style="stroke-width: 1; stroke-dasharray: 1, 0;"></path></marker><marker id="mmd-_r_2u1_-dialog_flowchart-v2-pointEnd-margin" class="marker flowchart-v2" viewBox="0 0 11.5 14" refX="11.5" refY="7" markerUnits="userSpaceOnUse" markerWidth="10.5" markerHeight="14" orient="auto"><path d="M 0 0 L 11.5 7 L 0 14 z" class="arrowMarkerPath" style="stroke-width: 0; stroke-dasharray: 1, 0;"></path></marker><marker id="mmd-_r_2u1_-dialog_flowchart-v2-pointStart-margin" class="marker flowchart-v2" viewBox="0 0 11.5 14" refX="1" refY="7" markerUnits="userSpaceOnUse" markerWidth="11.5" markerHeight="14" orient="auto"><polygon points="0,7 11.5,14 11.5,0" class="arrowMarkerPath" style="stroke-width: 0; stroke-dasharray: 1, 0;"></polygon></marker><marker id="mmd-_r_2u1_-dialog_flowchart-v2-circleEnd" class="marker flowchart-v2" viewBox="0 0 10 10" refX="11" refY="5" markerUnits="userSpaceOnUse" markerWidth="11" markerHeight="11" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width: 1; stroke-dasharray: 1, 0;"></circle></marker><marker id="mmd-_r_2u1_-dialog_flowchart-v2-circleStart" class="marker flowchart-v2" viewBox="0 0 10 10" refX="-1" refY="5" markerUnits="userSpaceOnUse" markerWidth="11" markerHeight="11" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width: 1; stroke-dasharray: 1, 0;"></circle></marker><marker id="mmd-_r_2u1_-dialog_flowchart-v2-circleEnd-margin" class="marker flowchart-v2" viewBox="0 0 10 10" refY="5" refX="12.25" markerUnits="userSpaceOnUse" markerWidth="14" markerHeight="14" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width: 0; stroke-dasharray: 1, 0;"></circle></marker><marker id="mmd-_r_2u1_-dialog_flowchart-v2-circleStart-margin" class="marker flowchart-v2" viewBox="0 0 10 10" refX="-2" refY="5" markerUnits="userSpaceOnUse" markerWidth="14" markerHeight="14" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width: 0; stroke-dasharray: 1, 0;"></circle></marker><marker id="mmd-_r_2u1_-dialog_flowchart-v2-crossEnd" class="marker cross flowchart-v2" viewBox="0 0 11 11" refX="12" refY="5.2" markerUnits="userSpaceOnUse" markerWidth="11" markerHeight="11" orient="auto"><path d="M 1,1 l 9,9 M 10,1 l -9,9" class="arrowMarkerPath" style="stroke-width: 2; stroke-dasharray: 1, 0;"></path></marker><marker id="mmd-_r_2u1_-dialog_flowchart-v2-crossStart" class="marker cross flowchart-v2" viewBox="0 0 11 11" refX="-1" refY="5.2" markerUnits="userSpaceOnUse" markerWidth="11" markerHeight="11" orient="auto"><path d="M 1,1 l 9,9 M 10,1 l -9,9" class="arrowMarkerPath" style="stroke-width: 2; stroke-dasharray: 1, 0;"></path></marker><marker id="mmd-_r_2u1_-dialog_flowchart-v2-crossEnd-margin" class="marker cross flowchart-v2" viewBox="0 0 15 15" refX="17.7" refY="7.5" markerUnits="userSpaceOnUse" markerWidth="12" markerHeight="12" orient="auto"><path d="M 1,1 L 14,14 M 1,14 L 14,1" class="arrowMarkerPath" style="stroke-width: 2.5;"></path></marker><marker id="mmd-_r_2u1_-dialog_flowchart-v2-crossStart-margin" class="marker cross flowchart-v2" viewBox="0 0 15 15" refX="-3.5" refY="7.5" markerUnits="userSpaceOnUse" markerWidth="12" markerHeight="12" orient="auto"><path d="M 1,1 L 14,14 M 1,14 L 14,1" class="arrowMarkerPath" style="stroke-width: 2.5; stroke-dasharray: 1, 0;"></path></marker><g class="root"><g class="clusters"></g><g class="edgePaths"><path d="M418.958,62L418.958,68.167C418.958,74.333,418.958,86.667,418.958,98.333C418.958,110,418.958,121,418.958,126.5L418.958,132" id="mmd-_r_2u1_-dialog-L_U_S_0" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" style=";" data-edge="true" data-et="edge" data-id="L_U_S_0" data-points="W3sieCI6NDE4Ljk1ODMzNzc4MzgxMzUsInkiOjYyfSx7IngiOjQxOC45NTgzMzc3ODM4MTM1LCJ5Ijo5OX0seyJ4Ijo0MTguOTU4MzM3NzgzODEzNSwieSI6MTM2fV0=" data-look="classic" marker-end="url(#mmd-_r_2u1_-dialog_flowchart-v2-pointEnd)"></path><path d="M368.124,190L356.514,196.167C344.903,202.333,321.682,214.667,310.072,230.333C298.462,246,298.462,265,298.462,274.5L298.462,284" id="mmd-_r_2u1_-dialog-L_S_B_0" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" style=";" data-edge="true" data-et="edge" data-id="L_S_B_0" data-points="W3sieCI6MzY4LjEyMzg2NDc2OTkzNTYsInkiOjE5MH0seyJ4IjoyOTguNDYxODA5MTU4MzI1MiwieSI6MjI3fSx7IngiOjI5OC40NjE4MDkxNTgzMjUyLCJ5IjoyODh9XQ==" data-look="classic" marker-end="url(#mmd-_r_2u1_-dialog_flowchart-v2-pointEnd)"></path><path d="M298.462,342L298.462,350.167C298.462,358.333,298.462,374.667,298.462,386.333C298.462,398,298.462,405,298.462,408.5L298.462,412" id="mmd-_r_2u1_-dialog-L_B_V_0" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" style=";" data-edge="true" data-et="edge" data-id="L_B_V_0" data-points="W3sieCI6Mjk4LjQ2MTgwOTE1ODMyNTIsInkiOjM0Mn0seyJ4IjoyOTguNDYxODA5MTU4MzI1MiwieSI6MzkxfSx7IngiOjI5OC40NjE4MDkxNTgzMjUyLCJ5Ijo0MTZ9XQ==" data-look="classic" marker-end="url(#mmd-_r_2u1_-dialog_flowchart-v2-pointEnd)"></path><path d="M298.462,522L298.462,525.5C298.462,529,298.462,536,298.462,543C298.462,550,298.462,557,298.462,560.5L298.462,564" id="mmd-_r_2u1_-dialog-L_V_ST_0" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" style=";" data-edge="true" data-et="edge" data-id="L_V_ST_0" data-points="W3sieCI6Mjk4LjQ2MTgwOTE1ODMyNTIsInkiOjUxOH0seyJ4IjoyOTguNDYxODA5MTU4MzI1MiwieSI6NTQzfSx7IngiOjI5OC40NjE4MDkxNTgzMjUyLCJ5Ijo1Njh9XQ==" data-look="classic" marker-start="url(#mmd-_r_2u1_-dialog_flowchart-v2-pointStart)" marker-end="url(#mmd-_r_2u1_-dialog_flowchart-v2-pointEnd)"></path><path d="M298.462,650L298.462,653.5C298.462,657,298.462,664,298.462,671C298.462,678,298.462,685,298.462,688.5L298.462,692" id="mmd-_r_2u1_-dialog-L_ST_DA_0" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" style=";" data-edge="true" data-et="edge" data-id="L_ST_DA_0" data-points="W3sieCI6Mjk4LjQ2MTgwOTE1ODMyNTIsInkiOjY0Nn0seyJ4IjoyOTguNDYxODA5MTU4MzI1MiwieSI6NjcxfSx7IngiOjI5OC40NjE4MDkxNTgzMjUyLCJ5Ijo2OTZ9XQ==" data-look="classic" marker-start="url(#mmd-_r_2u1_-dialog_flowchart-v2-pointStart)" marker-end="url(#mmd-_r_2u1_-dialog_flowchart-v2-pointEnd)"></path><path d="M201.622,748.39L177.077,754.825C152.532,761.26,103.443,774.13,90.606,786.433C77.769,798.736,101.184,810.472,112.892,816.34L124.6,822.208" id="mmd-_r_2u1_-dialog-L_DA_API_0" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" style=";" data-edge="true" data-et="edge" data-id="L_DA_API_0" data-points="W3sieCI6MjAxLjYyMTUzMDUzMjgzNjksInkiOjc0OC4zODk1MjgxNjQ5MjYyfSx7IngiOjU0LjM1NDE2NzkzODIzMjQyLCJ5Ijo3ODd9LHsieCI6MTI4LjE3NTUxMjk2OTQ5Mzg3LCJ5Ijo4MjR9XQ==" data-look="classic" marker-end="url(#mmd-_r_2u1_-dialog_flowchart-v2-pointEnd)"></path><path d="M262.929,750L254.814,756.167C246.698,762.333,230.467,774.667,219.549,786.404C208.632,798.142,203.027,809.284,200.225,814.855L197.423,820.427" id="mmd-_r_2u1_-dialog-L_DA_API_2" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" style=";" data-edge="true" data-et="edge" data-id="L_DA_API_2" data-points="W3sieCI6MjYyLjkyOTA5NDIyNTE2ODIsInkiOjc1MH0seyJ4IjoyMTQuMjM2MTE0NTAxOTUzMTIsInkiOjc4N30seyJ4IjoxOTUuNjI1NzA5MTc2MDYzNTQsInkiOjgyNH1d" data-look="classic" marker-end="url(#mmd-_r_2u1_-dialog_flowchart-v2-pointEnd)"></path><path d="M333.995,750L342.11,756.167C350.226,762.333,366.457,774.667,355.382,786.954C344.308,799.242,305.929,811.484,286.74,817.605L267.55,823.726" id="mmd-_r_2u1_-dialog-L_DA_API_3" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" style=";" data-edge="true" data-et="edge" data-id="L_DA_API_3" data-points="W3sieCI6MzMzLjk5NDUyNDA5MTQ4MjE2LCJ5Ijo3NTB9LHsieCI6MzgyLjY4NzUwMzgxNDY5NzI3LCJ5Ijo3ODd9LHsieCI6MjYzLjczOTU4NTg3NjQ2NDg0LCJ5Ijo4MjQuOTQxNDczMTg2Mjc3Mn1d" data-look="classic" marker-end="url(#mmd-_r_2u1_-dialog_flowchart-v2-pointEnd)"></path><path d="M395.302,745.529L425.013,752.441C454.723,759.353,514.145,773.176,543.855,785.588C573.566,798,573.566,809,573.566,814.5L573.566,820" id="mmd-_r_2u1_-dialog-L_DA_GEO_0" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" style=";" data-edge="true" data-et="edge" data-id="L_DA_GEO_0" data-points="W3sieCI6Mzk1LjMwMjA4Nzc4MzgxMzUsInkiOjc0NS41Mjg4NDA0OTEyOTl9LHsieCI6NTczLjU2NTk3MzI4MTg2MDQsInkiOjc4N30seyJ4Ijo1NzMuNTY1OTczMjgxODYwNCwieSI6ODI0fV0=" data-look="classic" marker-end="url(#mmd-_r_2u1_-dialog_flowchart-v2-pointEnd)"></path><path d="M469.793,190L481.403,196.167C493.013,202.333,516.234,214.667,527.845,226.333C539.455,238,539.455,249,539.455,254.5L539.455,260" id="mmd-_r_2u1_-dialog-L_S_SEO_0" class="edge-thickness-normal edge-pattern-dotted edge-thickness-normal edge-pattern-solid flowchart-link" style=";" data-edge="true" data-et="edge" data-id="L_S_SEO_0" data-points="W3sieCI6NDY5Ljc5MjgxMDc5NzY5MTM1LCJ5IjoxOTB9LHsieCI6NTM5LjQ1NDg2NjQwOTMwMTgsInkiOjIyN30seyJ4Ijo1MzkuNDU0ODY2NDA5MzAxOCwieSI6MjY0fV0=" data-look="classic" marker-end="url(#mmd-_r_2u1_-dialog_flowc

---

### ⚙️ Tool (`gpt-6`) • *09:10:20*

---

### 🤖 Assistant (`gpt-6`) • *09:10:20*

---

### 🤖 Assistant (`gpt-6`) • *09:10:20*

Got it. We should replace the existing Airbnb high-level architecture with the architecture from your uploaded diagram. It adds an important distinction: **SSR server → Browser → View layer → Client store → Data access layer → Backend APIs**, with geocoding and SEO landing pages as supporting paths.

## A — High-Level Architecture (updated)

<badge color="success">Use this as your interview architecture diagram</badge>

<CodeBlock language="mermaid" editable>
flowchart TD
    U["User or Search Engine Crawler"]
    SSR["SSR Server<br/>HTML + initial data"]
    B["Browser"]
    V["View Layer<br/>Search · Listing · Map · Checkout"]
    ST["Client Store<br/>Filters · Results · Map Viewport"]
    DA["Data Access Layer<br/>API clients · caching · request handling"]
    API["Backend APIs<br/>Search · Accommodation · Reservation"]
    GEO["Geocoding Provider"]
    SEO["Pre-generated SEO Landing Pages<br/>Popular destinations"]

    U -->|"HTTP request"| SSR
    SSR -->|"Initial HTML + data"| B
    B --> V
    V <--> ST
    ST <--> DA
    DA -->|"GET /search"| API
    DA -->|"GET /accommodation/:id"| API
    DA -->|"POST /reserve"| API
    DA -->|"Proxied geocoding"| GEO
    SSR -.-> SEO
</CodeBlock>

### 1. Explain each layer

| Layer | Responsibility |
|---|---|
| User / Crawler | Browser users and search engine bots |
| SSR Server | Generates initial HTML and fetches initial data |
| Browser | Receives HTML, renders page and hydrates React |
| View Layer | Search, listing, map and checkout components |
| Client Store | Maintains filters, results and map viewport |
| Data Access Layer | Centralizes API calls, caching and request handling |
| Backend APIs | Search, accommodation and reservation operations |
| Geocoding | Converts location queries into geographic coordinates |
| SEO Pages | Pre-generated popular destination landing pages |

### 2. Explain the request lifecycle

**Initial page load:**

1. User requests an Airbnb URL.
2. SSR server receives the HTTP request.
3. Server fetches required initial data.
4. Server returns HTML with initial data.
5. Browser renders the HTML.
6. React hydrates the page.
7. Subsequent interactions are handled on the client.

**User interaction:**

1. User changes search filters.
2. View layer updates the client store.
3. Data access layer receives the updated criteria.
4. Backend search API is called.
5. Results are returned.
6. Store updates.
7. React re-renders the affected components.

### 3. Important architecture decisions

- **SSR:** Search landing pages and property detail pages benefit from SEO and initial server-rendered content.
- **Client store:** Maintains shared interactive state such as filters, results and map viewport.
- **Data access layer:** Prevents components from directly managing API details.
- **Geocoding:** Location autocomplete and map coordinates are handled through a dedicated provider.
- **Pre-generated pages:** Popular destination pages can be generated ahead of time and served efficiently.

### 4. How this connects to the remaining RADIO sections

| RADIO section | Architecture component |
|---|---|
| R — Requirements | User journeys |
| A — Architecture | SSR, browser, view, store, data access |
| D — Data Model | Property, User, Reservation |
| I — Interface/API | Backend APIs and geocoding |
| O — Optimizations | SSR, SEO pages, caching, lazy loading, virtualization |

**One important refinement:** In a production implementation, I would keep server-state caching (e.g. TanStack Query) distinct from the client UI store (e.g. Zustand). The diagram's client store is a conceptual state layer, not necessarily one store containing every kind of data.

This should now be the primary high-level architecture diagram in your Airbnb interview answer.

---
