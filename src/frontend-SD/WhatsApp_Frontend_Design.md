# WhatsApp Frontend System Design — Complete RADIO Framework

## Problem statement

Design the frontend for WhatsApp Web, focusing on:
- One-to-one chat
- Group chat
- Real-time messaging
- Message status
- Chat history
- Offline support
- Media messages
- Search and notifications

Goal: build a highly interactive, reliable messaging frontend that works well under reconnects, large histories, and offline conditions.

---

## Interview roadmap — RADIO

| Section | Time | What to cover |
|---|---:|---|
| R — Requirements | 5 min | Scope, features, constraints |
| A — Architecture | 10 min | Components, rendering, state, realtime |
| D — Data Model | 5 min | Entities, normalized state |
| I — Interfaces / APIs | 7 min | REST, WebSocket, contracts |
| O — Optimizations | 13 min | Performance, offline, reliability |
| Closing | 5 min | Trade-offs and summary |

---

# R — Requirements

## Functional requirements
- Authentication / device linking
- Chat list
- One-to-one chat
- Group chat
- Send and receive messages
- Typing indicator
- Presence
- Message delivery/read states
- Message history
- Unread counts

## Additional requirements
- Media messages
- Search
- Reactions
- Notifications
- Voice messages

## Non-functional requirements

| Requirement | Expectation |
|---|---|
| Performance | Chats open quickly |
| Reliability | Messages do not disappear on failures |
| Real-time | Low-latency delivery |
| Availability | Good reconnection behavior |
| Scalability | Large histories, many conversations |
| Security | Protected authentication and content |
| Accessibility | Keyboard and screen-reader support |
| Responsiveness | Desktop, tablet, mobile layouts |
| Offline support | Previously loaded chats still accessible |

---

# A — Architecture

## High-level architecture

```mermaid
flowchart LR
    U[User]

    subgraph FRONTEND[Frontend Layers]
      V[Presentation Layer\nchat list + chat window + composer]
      S[State Layer\nnormalized chats/messages + UI state]
      SYNC[Sync Manager\nack/retry/reconcile]
      API[REST Client\nhistory + media + auth]
      WS[WebSocket Client\nlive messages + typing + receipts]
      DB[(IndexedDB\nlocal persistence + queue)]
    end

    subgraph SERVICES[Backend Services]
      BACK[Auth + Chat + Message + Media + Realtime Services]
    end

    U -->|type / open / read| V
    V <--> S
    S <--> SYNC
    SYNC --> API
    SYNC <--> WS
    S <--> DB
    API --> BACK
    WS <--> BACK
```

## Major layers
- Presentation layer for chat list, message list, composer, status indicators
- State layer for chats, messages, receipts, presence, UI state
- Communication layer with REST + WebSocket
- Persistence layer using IndexedDB
- Backend services for auth, chats, messages, media, realtime gateway

## Component hierarchy

```text
WhatsAppApp
├── Sidebar
│   ├── SearchBar
│   ├── ChatFilters
│   └── ChatList
│       └── ChatListItem
└── ChatWindow
    ├── ChatHeader
    ├── MessageList
    │   └── MessageBubble
    └── MessageComposer
```

## Rendering choice

WhatsApp Web is primarily a **client-heavy SPA**.

Why:
- persistent app shell
- real-time interactions
- client-managed conversation switching
- no benefit from full document reloads for chat navigation

---

# D — Data Model

## Core entities

```ts
interface Chat {
  id: string;
  type: "individual" | "group";
  participantIds: string[];
  lastMessageId?: string;
  unreadCount: number;
}

interface Message {
  id: string;
  chatId: string;
  senderId: string;
  text: string;
  type: "text" | "image" | "video" | "audio" | "file";
  createdAt: number;
  status: "pending" | "sent" | "delivered" | "read" | "failed";
  clientMessageId?: string;
}

interface MessageReceipt {
  messageId: string;
  userId: string;
  deliveredAt?: number;
  readAt?: number;
}
```

## Normalized state idea

```ts
const state = {
  chats: {
    ids: [],
    entities: {}
  },
  messages: {
    idsByChat: {},
    entities: {}
  },
  ui: {
    activeChatId: null
  },
  presence: {}
};
```

Why normalize?
- avoid duplicated message data
- easier updates across chat list and chat window
- more efficient selectors and rerenders

---

# I — Interfaces / APIs

## REST API examples

### Fetch chat list
```http
GET /api/chats?cursor=abc&limit=30
```

### Fetch messages
```http
GET /api/chats/chat_1/messages?before=msg_100&limit=50
```

### Send message
```http
POST /api/chats/chat_1/messages
```

```json
{
  "clientMessageId": "local_123",
  "text": "Hello",
  "type": "text"
}
```

## WebSocket event examples

| Event | Direction | Purpose |
|---|---|---|
| `message:send` | Client → Server | Send message |
| `message:new` | Server → Client | Incoming message |
| `message:ack` | Server → Client | Message accepted |
| `message:delivered` | Server → Client | Delivery confirmation |
| `message:read` | Server → Client | Read confirmation |
| `typing:start` | Both | Typing started |
| `typing:stop` | Both | Typing stopped |
| `presence:update` | Server → Client | Presence update |

## Important interface decision

Use both REST and WebSocket:
- REST for history, auth, media, pagination
- WebSocket for live events

---

# O — Optimizations and Deep Dives

## 1. Optimistic send
- show pending message immediately
- reconcile on ack
- mark failed on error

## 2. Offline support
- cache messages in IndexedDB
- queue outgoing messages
- retry on reconnect

## 3. Reconnection handling
- exponential backoff + jitter
- fetch missed messages with cursor/sequence
- resume subscriptions

## 4. Large message histories
- cursor-based pagination
- message-list virtualization
- anchor-preserving prepend behavior

## 5. Media messages
- signed uploads
- progress UI
- lazy media loading

## 6. Multi-tab behavior
- BroadcastChannel for coordination where useful

---

# Hero topic — Offline support and pending message queue

If I choose one hero topic for WhatsApp frontend design, I would choose **offline support**.

This is the strongest hero topic because messaging products are judged heavily by whether they continue to feel trustworthy when the network is unstable.

It combines:
- local persistence
- optimistic UI
- retry behavior
- deduplication
- reconnection
- eventual consistency

### Core problem

A user may:
- open old chats while offline
- send a message with no connectivity
- refresh the page before reconnecting
- reconnect after several incoming and outgoing events were missed

The UI should not lose messages or become confusing.

### Key principle

> In a chat product, temporary disconnection is normal, so the frontend must treat offline and reconnect states as first-class flows, not edge cases.

### Required building blocks

1. **IndexedDB** for local persistence
2. **Pending message queue** for outgoing unsent messages
3. **Optimistic local rendering** so messages appear immediately
4. **Synchronization cursor / sequence** to fetch missed messages after reconnect
5. **Idempotent retry** so re-sending does not create duplicates

### Recommended flow for sending offline

```text
1. User types message and clicks Send
2. Frontend generates clientMessageId
3. Frontend inserts optimistic local message with status = pending
4. Frontend persists message in IndexedDB
5. Frontend pushes message into pending queue
6. When connectivity returns, queue retries send using same clientMessageId
7. Backend acknowledges persisted message
8. Frontend reconciles optimistic message with server-confirmed message
```

### Why `clientMessageId` matters

If the app retries after reconnect, the same logical message may be sent again.

Using a stable client-generated ID allows:
- safe retry
- backend idempotency
- correct reconciliation
- no duplicate messages in UI

### Example local model

```ts
type PendingMessage = {
  clientMessageId: string;
  chatId: string;
  text: string;
  createdAt: number;
  status: "pending" | "retrying" | "failed";
};
```

### Reconnect flow

```text
1. Browser regains connectivity
2. Re-establish WebSocket with backoff/jitter if needed
3. Resume subscriptions
4. Fetch missed messages using last sync cursor
5. Deduplicate against local optimistic/persisted messages
6. Flush pending outgoing queue
7. Update message states from pending -> sent/delivered/read
```

### Important distinction

Reconnecting the socket is not enough.

You must also recover missed events and reconcile local pending state.

### User experience rules
- Pending messages should remain visible
- Failed messages should allow retry
- Older cached messages should remain readable offline
- The UI should clearly indicate offline/reconnecting state

### Trade-off framing

Offline-first architecture adds complexity in storage, reconciliation, and retry semantics, but it is worth it because reliability is a core product expectation in messaging apps.

### Strong interview summary

> For WhatsApp Web, I would treat offline support as a primary workflow. I’d persist local chat state in IndexedDB, queue outgoing messages with stable client-generated IDs, render optimistic messages immediately, and reconcile everything on reconnect using both idempotent retries and missed-message synchronization. That gives users a much more trustworthy messaging experience under real network conditions.

---

# Final design decisions

| Problem | Proposed solution | Why |
|---|---|---|
| App architecture | SPA | persistent interactive experience |
| Live updates | WebSocket | server push |
| History loading | REST + cursor pagination | efficient history retrieval |
| State | Normalized store | consistent updates |
| Offline persistence | IndexedDB | large structured local data |
| Sending | Optimistic UI + queue | fast perceived response |
| Retry | Backoff + idempotent retry | reliability |
| Large chats | Virtualized message list | performance |

---

# Closing statement

> I would design WhatsApp Web as a client-heavy, stateful messaging frontend with a normalized store, WebSocket-driven realtime updates, REST for history retrieval, and IndexedDB for offline persistence. The strongest deep dive is offline support, because that is where optimistic UI, retry safety, reconciliation, local persistence, and reliability all come together in one system.
