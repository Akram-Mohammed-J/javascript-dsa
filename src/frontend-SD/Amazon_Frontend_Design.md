# Amazon E-commerce Frontend System Design — RADIO Framework

## Problem statement

Design an Amazon-like e-commerce frontend covering the full shopping journey:
- Browse categories and deals
- Search and filter products
- View product details
- Add items to cart
- Complete checkout
- View orders and tracking

Goal: build a scalable, performant, SEO-friendly frontend with reliable cart and checkout behavior.

---

## Interview roadmap — RADIO

| Section | What to cover | Time |
|---|---|---:|
| R — Requirements | Scope, journeys, functional and non-functional requirements | 5 min |
| A — Architecture | High-level architecture, rendering, state, components | 12 min |
| D — Data Model | Entities, relationships, state ownership | 5 min |
| I — Interface / APIs | API contracts, communication, error handling | 8 min |
| O — Optimizations | Performance, reliability, scalability, trade-offs | 15 min |

### Good opening statement

> I’ll design an Amazon-like e-commerce frontend that supports product discovery, search, filtering, product details, cart management, checkout, and order tracking. I’ll first clarify requirements, then explain architecture, data models, APIs, and finally performance and reliability trade-offs.

---

# R — Requirements

## Functional requirements

| Feature | Requirements |
|---|---|
| Home | Categories, deals, recommendations |
| Search | Search suggestions, keyword search |
| Listing | Filters, sorting, pagination |
| Product | Images, variants, price, reviews |
| Cart | Add, remove, update quantity |
| Checkout | Address, payment, delivery |
| Orders | Confirmation, history, tracking |
| Account | Login, logout, profile, addresses |

## Key assumptions
- Product browsing works for guests.
- Authentication is required for checkout.
- Cart works for both guests and logged-in users.
- Cart synchronizes with the backend.
- Backend validates inventory and price before order placement.

## Non-functional requirements

| Requirement | Design consideration |
|---|---|
| Performance | Fast initial page load |
| Scalability | Handle high traffic and huge catalogs |
| Availability | Graceful API failure handling |
| SEO | Product and category pages should be indexable |
| Accessibility | Keyboard and screen-reader support |
| Responsiveness | Mobile, tablet, desktop |
| Security | Secure authentication and payment |
| Consistency | Accurate cart, inventory, pricing |

### Critical principle

> The frontend must never be the source of truth for product price, discounts, inventory, or payment status.

---

# A — Architecture

## High-level architecture

Use hybrid rendering with a layered frontend architecture.

```mermaid
flowchart LR
    U[User]

    subgraph FRONTEND[Frontend Layers]
      EDGE[CDN / Edge]
      SSR[SSR / App Shell\ncategory + product + search pages]
      V[View Layer\nhome + listing + product + cart + checkout]
      S[State Layer\nURL state + UI state + query cache]
      D[Data Access Layer\nAPI client + cache + mutation manager]
    end

    subgraph SERVICES[Backend Services]
      API[Backend APIs\ncatalog + search + cart + pricing + inventory + orders]
    end

    U -->|request page| EDGE
    EDGE --> SSR
    SSR -->|HTML + initial data| V
    V <--> |render + user events| S
    S <--> |fetch + mutate| D
    D -->|catalog/cart/checkout/order APIs| API
```

## Rendering strategy

| Page | Strategy | Why |
|---|---|---|
| Home | SSR / ISR | SEO and fresh content |
| Search | SSR | Search discoverability and query-based content |
| Product | SSR / ISR | SEO and product discovery |
| Cart | CSR | User-specific interactive state |
| Checkout | CSR / protected SSR | Transactional personalized flow |
| Orders | CSR | Authenticated user data |

## Page architecture

| Page | Key responsibilities |
|---|---|
| Home | Navigation, promotions, categories, recommendations |
| Search | Filters, sorting, pagination |
| Product | Gallery, details, variants, buy box |
| Cart | Items, quantity, subtotal, removal |
| Checkout | Address, delivery, payment, review |
| Orders | Confirmation, history, tracking |

## Example structure

```text
src/
├── app/
├── features/
│   ├── home/
│   ├── search/
│   ├── product/
│   ├── cart/
│   ├── checkout/
│   ├── orders/
│   └── authentication/
├── shared/
├── store/
├── types/
└── constants/
```

## State ownership

| State type | Example | Storage |
|---|---|---|
| Local UI | Modal, dropdown, tab | React state |
| URL state | Search, filters, sort, page | URL params |
| Server state | Products, reviews, cart response | TanStack Query |
| Global client state | Auth, preferences | Context / Zustand |

### Strong architecture line

> I would keep search state in the URL, server data in a query cache, and user/session/UI state in a lighter client store rather than putting everything into one global store.

---

# D — Data Model

## Core entities

```ts
interface User {
  id: string;
  name: string;
  email: string;
}

interface Product {
  id: string;
  title: string;
  price: number;
  currency: string;
  images: string[];
  rating: number;
  available: boolean;
}

interface CartItem {
  productId: string;
  quantity: number;
  variantId?: string;
}

interface Cart {
  id: string;
  userId?: string;
  items: CartItem[];
}

interface Order {
  id: string;
  userId: string;
  status: "PLACED" | "SHIPPED" | "DELIVERED";
  totalAmount: number;
}
```

## Important relationships
- User has one active cart and many orders.
- Product appears in many cart items and order items.
- Order should preserve a snapshot of purchased price/details.

## Important modeling decision

Separate:
- `Product` → live catalog entity
- `CartItem` → user-selected product and quantity
- `OrderItem` → purchased snapshot

This matters because product price and availability can change after cart addition.

---

# I — Interface / APIs

## Core APIs

| Feature | Method | Endpoint |
|---|---|---|
| Search | GET | `/api/products/search` |
| Product details | GET | `/api/products/:id` |
| Reviews | GET | `/api/products/:id/reviews` |
| Add to cart | POST | `/api/cart/items` |
| Update quantity | PATCH | `/api/cart/items/:id` |
| Remove item | DELETE | `/api/cart/items/:id` |
| Get cart | GET | `/api/cart` |
| Validate checkout | POST | `/api/checkout/validate` |
| Place order | POST | `/api/orders` |
| Get orders | GET | `/api/orders` |

## Search request

```http
GET /api/products/search?q=laptop&brand=dell&sort=price_asc&page=1&limit=20
```

## Add-to-cart flow
1. User clicks Add to Cart.
2. UI updates optimistically.
3. Request goes to backend.
4. Backend validates product and inventory.
5. Frontend reconciles with returned cart.
6. Roll back on failure.

## Checkout rule

Treat checkout as a server-authoritative transaction with idempotent order placement.

```http
POST /api/orders
Idempotency-Key: unique-request-id
```

---

# O — Optimizations and Deep Dives

## 1. Search experience
- Debounce search input.
- Keep filters in URL params.
- Use server-side filtering for large catalogs.
- Preserve state when navigating back.

## 2. Product detail performance
- SSR for initial content.
- Responsive images.
- Lazy-load secondary content.
- Validate final price/inventory later in checkout.

## 3. Cart UX
- Optimistic updates.
- Backend reconciliation.
- Persist across sessions/devices.
- Handle price/inventory changes gracefully.

## 4. Checkout correctness
- Validate latest price and inventory.
- Use idempotent order submission.
- Recover from payment uncertainty.
- Never trust stale cart totals.

## 5. Performance
- Code splitting
- CDN caching
- Responsive media
- Pagination / virtualization for large listings

---

# Hero topic — Checkout consistency and order correctness

If I choose one hero topic for Amazon frontend design, I would choose **checkout consistency**.

This is the strongest deep dive because it combines:
- cart correctness
- stale pricing
- stale inventory
- duplicate submission prevention
- payment uncertainty
- backend authority vs frontend responsiveness

### Core problem

A user may:
1. Add an item priced at ₹5,000 to cart.
2. Wait for some time.
3. Proceed to checkout after price changes to ₹5,500 or inventory becomes limited.
4. Click Place Order multiple times because the network is slow.

The frontend must feel responsive, but it cannot finalize the order using stale information.

### Key principle

> The frontend can preview and assist, but the backend must be the final authority for inventory, price, discount eligibility, payment result, and order creation.

### Recommended flow

```text
1. User reviews cart
2. Frontend calls checkout validation
3. Backend recalculates:
   - latest prices
   - discounts
   - delivery fee
   - tax
   - inventory availability
4. Frontend shows final order summary
5. User clicks Place Order
6. Frontend sends order request with idempotency key
7. Backend atomically validates cart and creates order / payment flow
8. Frontend shows success, failure, or processing state from backend result
```

### Frontend responsibilities

#### 1. Treat cart price as provisional
Cart totals shown before checkout are informative, not final.

At checkout, always request authoritative validation from the backend.

#### 2. Handle material changes clearly
If price or inventory changes:
- highlight what changed
- explain why
- ask the user to confirm again

Good UX matters because silent price changes destroy trust.

#### 3. Prevent duplicate orders
The frontend should:
- disable repeated submission while placing the order
- show loading/progress state
- send an idempotency key

```ts
async function placeOrder(payload: unknown) {
  return api.post("/orders", payload, {
    headers: {
      "Idempotency-Key": crypto.randomUUID()
    }
  });
}
```

#### 4. Never treat timeout as failure by default
If payment succeeds but the browser misses the response, the frontend should:
- show a processing state
- query order/payment status
- avoid blindly creating another order

### Suggested checkout state machine

```text
IDLE
  -> VALIDATING_CART
  -> READY_TO_PAY
  -> PLACING_ORDER
  -> PAYMENT_PENDING
  -> CONFIRMED
  -> FAILED
  -> PRICE_CHANGED
  -> OUT_OF_STOCK
```

This is better than several loosely related booleans because it makes transitions explicit.

### Strong interview summary

> The hardest part of Amazon’s frontend is not rendering product cards — it’s ensuring the checkout experience stays fast and trustworthy while price, inventory, and payment remain backend-authoritative. I would validate cart state at checkout, use idempotent order creation, explicitly handle price/inventory changes, and recover from uncertain payment outcomes using backend-confirmed state.

---

# Final trade-off table

| Decision | Choice | Why |
|---|---|---|
| Rendering | Hybrid SSR + CSR | SEO + interactivity |
| Search state | URL params | shareable + persistent |
| Server state | TanStack Query | caching + revalidation |
| Cart persistence | Backend-authoritative | cross-device consistency |
| Checkout | Backend-authoritative | correctness |
| Product media | CDN + responsive assets | performance |
| Architecture | Modular monolith first | lower complexity than microfrontends |

---

# Closing statement

> I would design Amazon’s frontend as a modular, hybrid-rendered application with SEO-friendly catalog pages and highly interactive cart and checkout flows. I would separate URL state, server state, and client UI state clearly, use backend-authoritative validation for cart and checkout, and optimize performance through caching, code splitting, and image optimization. The most important business-critical area is checkout correctness, where I would prioritize trust and consistency over purely optimistic UX.
