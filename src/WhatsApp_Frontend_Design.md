---
title: "WhatsApp Frontend Design"
id: 6b2e0780-4f74-83e8-87b5-ff7156371b2a
created_at: 2026-12-25T06:04:49.166190+00:00
updated_at: 2026-12-25T09:21:18.704602+00:00
model: auto
exported_at: 2026-12-26T11:28:09.446464+00:00
---

# WhatsApp Frontend Design

**Model:** `auto` | **Date:** 2026-12-25 06:04:49 UTC

---

### 🧑 User • *06:05:33*

Whatsapp frontend system design  in Radio framework  fully covered

---

### 🤖 Assistant (`gpt-6`) • *06:05:35*

---

### 🤖 Assistant (`gpt-6`) • *06:05:41*

---

### 🤖 Assistant (`gpt-6`) • *06:05:41*

---

### 🤖 Assistant (`gpt-6`) • *06:05:41*

---

### 🤖 Assistant (`gpt-6`) • *06:05:41*

# WhatsApp Frontend System Design — Complete RADIO Framework

This is a complete frontend system design interview walkthrough for building **WhatsApp Web**, following the RADIO framework:

- **R — Requirements**
- **A — Architecture**
- **D — Data Model**
- **I — Interface / APIs**
- **O — Optimizations**

We'll approach this as a real frontend system design interview, covering architecture, component design, state management, real-time communication, offline support, performance, security, and scalability.

<AsyncImageGroup query={["WhatsApp Web desktop interface chat list conversation UI screenshot","WhatsApp Web conversation window message bubbles typing indicator UI","WhatsApp Web group chat interface desktop screenshot"]} aspectRatio="16:9" layout="bento-four"/>

## Interview roadmap

For a 45-minute interview, I'd structure it like this:

| Section | Time | What to cover |
|---|---:|---|
| R — Requirements | 5 min | Scope, features, constraints |
| A — Architecture | 10 min | Components, rendering, state, real-time |
| D — Data Model | 5 min | Entities, normalized state |
| I — Interfaces / APIs | 7 min | REST, WebSocket, contracts |
| O — Optimizations | 13 min | Performance, offline, reliability, security |
| Closing | 5 min | Trade-offs and summary |

---

# R — Requirements

The first step is to clarify what we're building.

**Interviewer:** Design WhatsApp Web.

**You:** I'll focus on the web application experience, particularly one-to-one messaging, group conversations, real-time message delivery, and offline support. I'll assume the backend provides authentication, message persistence, and real-time infrastructure.

## 1. Functional requirements

Separate core requirements from secondary features.

### P0 — Core functionality

| Feature | Description |
|---|---|
| Authentication | Login using phone number and QR-based device linking |
| Chat list | Display recent conversations |
| One-to-one chat | Send and receive messages |
| Group chat | Support multiple participants |
| Message status | Sent, delivered, read |
| Real-time updates | Receive messages without refreshing |
| Message history | Load previous messages |
| Unread count | Display unread messages |
| Typing indicator | Show when someone is typing |
| Presence | Online / last seen |

### P1 — Additional functionality

| Feature | Description |
|---|---|
| Media messages | Images, videos, documents |
| Reply | Reply to a particular message |
| Reactions | React to messages |
| Search | Search messages and conversations |
| Message actions | Delete, forward, copy |
| Notifications | Desktop notifications |
| Voice messages | Record and send audio |
| Group management | Add/remove participants |

### Out of scope initially

- Voice/video calling
- Payments
- Status updates
- Communities
- Multi-device synchronization internals

We can mention these as future extensions.

## 2. Non-functional requirements

This is particularly important in frontend system design.

| Requirement | Expectation |
|---|---|
| Performance | Chat should open quickly |
| Reliability | Messages should not disappear during network failures |
| Real-time | Messages should appear with minimal delay |
| Availability | Application should recover after reconnection |
| Scalability | Support thousands of conversations and large histories |
| Security | Protect messages and authentication |
| Accessibility | Keyboard navigation and screen reader support |
| Responsiveness | Support desktop, tablet and mobile layouts |
| Offline support | Previously loaded messages remain accessible |

## 3. Identify the critical user journeys

I would prioritize three journeys.

<box border radius="lg" gap={3} padding={3}>
  **Journey 1 — Send a message**

  <list connector="solid" marker="number" gap={2}>
    <list-item>Open an existing conversation.</list-item>
    <list-item>Type a message in the composer.</list-item>
    <list-item>Press Send.</list-item>
    <list-item>Message immediately appears in the chat.</list-item>
    <list-item>Server acknowledges and persists the message.</list-item>
    <list-item>Recipient receives the message.</list-item>
    <list-item>Sender sees delivery and read status updates.</list-item>
  </list>
  <divider color="subtle"/>
  **Journey 2 — Receive a message**

  <list connector="solid" marker="number" gap={2}>
    <list-item>WebSocket receives an incoming event.</list-item>
    <list-item>Update the message store.</list-item>
    <list-item>Update the conversation's latest message.</list-item>
    <list-item>Increment unread count if the conversation isn't active.</list-item>
    <list-item>Display a notification if appropriate.</list-item>
  </list>
  <divider color="subtle"/>
  **Journey 3 — Open a conversation**

  <list connector="solid" marker="number" gap={2}>
    <list-item>Select a conversation.</list-item>
    <list-item>Render cached messages immediately.</list-item>
    <list-item>Fetch missing historical messages.</list-item>
    <list-item>Subscribe to conversation updates.</list-item>
    <list-item>Mark eligible messages as read.</list-item>
  </list>
</box>

**Interview tip:** These journeys will determine our architecture and data model. Don't start discussing components before establishing these flows.

---

# A — Architecture

This is the most important section.

We need to design the frontend architecture, component hierarchy, rendering strategy, state management, and communication mechanism.

## 1. High-level architecture

<AsyncImage query="WhatsApp Web application frontend architecture chat list message pane architecture diagram" aspectRatio="16:9" width="100%" fit="contain"/>

The frontend consists of five major layers:

1. Presentation layer
2. State management layer
3. Communication layer
4. Persistence layer
5. Backend services

### Architecture diagram

<CodeBlock language="mermaid" editable>
flowchart TB
    USER[User]

    subgraph FRONTEND[WhatsApp Web Frontend]
        UI[Presentation Layer]
        STORE[State Management]
        SYNC[Sync and Realtime Manager]
        API[API Client]
        DB[(IndexedDB)]
        WS[WebSocket Client]

        UI --> STORE
        STORE --> SYNC
        SYNC --> API
        SYNC --> WS
        STORE <--> DB
    end

    subgraph BACKEND[Backend Services]
        AUTH[Authentication]
        MSG[Message Service]
        CHAT[Chat Service]
        MEDIA[Media Service]
        GATEWAY[Realtime Gateway]
    end

    USER --> UI
    API --> AUTH
    API --> MSG
    API --> CHAT
    API --> MEDIA
    WS <--> GATEWAY
    GATEWAY <--> MSG
</CodeBlock>

Let's understand each layer.

### A. Presentation layer

Responsible for rendering the user interface.

Components:

- Sidebar
- Chat list
- Chat window
- Message list
- Message bubble
- Message composer
- Attachment menu
- Typing indicator
- Online status

It should not directly communicate with the backend.

Instead:

```js
function ChatWindow({ chatId }) {
  const messages = useMessages(chatId);

  return (
    <MessageList messages={messages} />
  );
}
```

The component consumes application state and renders it.

### B. State management layer

Responsible for managing:

- Active conversation
- Messages
- Chat metadata
- Unread counts
- Delivery status
- Typing indicators
- User presence

Possible choices:

- Redux Toolkit
- Zustand
- Context API for limited state

For a large messaging application, I would choose Redux Toolkit or Zustand with a normalized store.

Why?

Because the same message information is needed in multiple places.

For example, an incoming message should update:

1. The active conversation.
2. The chat list's latest message.
3. The unread count.
4. Notification state.

A centralized store avoids inconsistent copies of data.

### C. Communication layer

Responsible for communication with backend services.

Two primary mechanisms:

| Mechanism | Purpose |
|---|---|
| REST API | Fetch chat history, upload media, authenticate |
| WebSocket | Receive messages, typing, presence, status updates |

We will deep-dive into this in the API and optimization sections.

### D. Persistence layer

Use IndexedDB for client-side persistence.

Why IndexedDB?

- Stores large amounts of structured data.
- Supports asynchronous operations.
- Can persist messages and conversations.
- Supports offline access.
- Can be indexed for efficient queries.

Example:

```js
{
  chatId: "chat_101",
  messages: [
    {
      id: "msg_1",
      text: "Hello",
      status: "delivered"
    }
  ]
}
```

Use localStorage for small preferences, not the complete message database.

Examples:

- Theme
- Sidebar preferences
- Small UI settings

### E. Backend layer

The frontend interacts with backend services:

- Authentication service
- Chat service
- Message service
- Media service
- WebSocket gateway
- Notification service

The backend owns authoritative message persistence and delivery.

---

## 2. Component architecture

This is a frequent frontend system design interview question.

<CodeBlock language="mermaid" editable>
flowchart TD
    APP[WhatsAppApp]
    APP --> HEADER[AppHeader]
    APP --> LAYOUT[MainLayout]

    LAYOUT --> SIDEBAR[Sidebar]
    LAYOUT --> CHAT[ChatWindow]

    SIDEBAR --> SEARCH[SearchBar]
    SIDEBAR --> FILTER[ChatFilters]
    SIDEBAR --> LIST[ChatList]

    LIST --> ITEM[ChatListItem]

    CHAT --> CHATHEADER[ChatHeader]
    CHAT --> MESSAGES[MessageList]
    CHAT --> COMPOSER[MessageComposer]

    MESSAGES --> DAY[DateSeparator]
    MESSAGES --> BUBBLE[MessageBubble]

    BUBBLE --> STATUS[MessageStatus]
    BUBBLE --> REACTIONS[MessageReactions]
</CodeBlock>

### Component responsibilities

| Component | Responsibility |
|---|---|
| WhatsAppApp | Application root and providers |
| Sidebar | Conversation navigation |
| ChatList | List of conversations |
| ChatListItem | Contact, preview, timestamp, unread count |
| ChatWindow | Active conversation container |
| ChatHeader | Contact information and actions |
| MessageList | Render messages |
| MessageBubble | Individual message |
| MessageStatus | Sent/delivered/read indicators |
| MessageComposer | Input and send action |
| AttachmentMenu | Media and document selection |

### Important component design decision

Should the entire application re-render whenever a new message arrives?

No.

Suppose a user has 500 conversations and is currently viewing one conversation.

When a new message arrives in another conversation:

- Update only the relevant chat-list item.
- Update its unread count.
- Don't re-render all 500 conversations.
- Don't re-render the active message list unnecessarily.

Use memoization, selector-based subscriptions and stable component props.

Example:

```jsx
const ChatListItem = React.memo(
  function ChatListItem({ chatId }) {
    const chat = useSelector(
      state => state.chats.entities[chatId]
    );

    return (
      <div>
        {chat.name}
        <span>{chat.unreadCount}</span>
      </div>
    );
  }
);
```

---

## 3. Rendering strategy — SPA vs MPA

WhatsApp Web is a good candidate for an SPA.

Why?

The application has highly interactive screens and frequent real-time updates.

| SPA | MPA |
|---|---|
| Single application shell | Multiple HTML documents |
| Client-side navigation | Server navigation |
| Persistent application state | More navigation lifecycle changes |
| No full reload for chat navigation | Typically new document navigation |
| Suitable for interactive messaging | More natural for content-oriented websites |

### Rendering strategy

I would choose:

- Initial application shell: server-delivered HTML.
- Authentication and application initialization: client-side.
- Chat interface: CSR.
- Messages: dynamically rendered from client state.
- Historical messages: loaded on demand.

SSR can improve initial application-shell delivery, but the authenticated, highly interactive chat experience is primarily client-driven.

**Important distinction:**

- SPA vs MPA describes application/navigation architecture.
- CSR vs SSR describes rendering strategy.

They are not mutually exclusive concepts.

---

## 4. State management architecture

This deserves its own deep dive.

I would divide frontend state into four categories.

| State category | Examples | Storage |
|---|---|---|
| Server state | Messages, chats, contacts | Normalized store + IndexedDB |
| UI state | Active chat, open menus | Redux/Zustand |
| Real-time state | Typing, presence | Memory store |
| Persistent preferences | Theme, settings | localStorage / IndexedDB |

### Suggested Redux state structure

```js
const state = {
  auth: {
    userId: "user_1",
    isAuthenticated: true
  },

  chats: {
    ids: ["chat_1", "chat_2"],
    entities: {
      chat_1: {
        id: "chat_1",
        name: "John",
        lastMessageId: "msg_2",
        unreadCount: 2
      }
    }
  },

  messages: {
    idsByChat: {
      chat_1: ["msg_1", "msg_2"]
    },

    entities: {
      msg_1: {
        id: "msg_1",
        chatId: "chat_1",
        text: "Hello",
        status: "read"
      }
    }
  },

  ui: {
    activeChatId: "chat_1",
    searchQuery: ""
  },

  presence: {
    user_2: "online"
  }
};
```

### Why normalized state?

Imagine the same message appears in:

- The conversation window.
- The chat preview.
- Search results.
- Reply previews.

If we duplicate the complete message object in every location, updates become difficult.

Instead, store it once:

```js
messages.entities[msgId]
```

Other entities refer to its ID.

Benefits:

1. Avoid duplicate data.
2. Faster updates.
3. Easier consistency.
4. Better selector performance.

---

## 5. Real-time communication architecture

<badge color="success">Critical deep dive</badge>

This is one of the most important topics in a WhatsApp interview.

**Question: How do we receive a new message without refreshing the page?**

Use WebSockets.

<CodeBlock language="mermaid" editable>
sequenceDiagram
    participant A as User A
    participant FA as Frontend A
    participant S as Backend
    participant FB as Frontend B
    participant B as User B

    A->>FA: Type and send message
    FA->>FA: Optimistic UI update
    FA->>S: Send message over WebSocket
    S->>S: Persist message
    S-->>FA: Message acknowledgement
    S->>FB: New message event
    FB->>FB: Update store
    FB-->>B: Render message
    FB->>S: Send read receipt
    S->>FA: Read status event
    FA->>FA: Update message status
</CodeBlock>

### Why WebSocket instead of polling?

| Polling | WebSocket |
|---|---|
| Repeated HTTP requests | Persistent connection |
| More unnecessary requests | Server pushes events |
| Potential response delay | Low-latency communication |
| Simple implementation | More connection management |

For a messaging application, WebSocket is the better choice.

Other possibilities:

- Server-Sent Events: server-to-client streaming, but a separate mechanism is needed for sending messages.
- Long polling: useful fallback where WebSockets are unavailable.

### WebSocket event architecture

We should create a centralized WebSocket manager.

```js
class SocketManager {
  connect() {}

  disconnect() {}

  subscribe(event, callback) {}

  unsubscribe(event, callback) {}

  emit(event, payload) {}
}
```

Example:

```js
socket.subscribe("message:new", (message) => {
  store.dispatch(
    addMessage(message)
  );
});
```

Why centralized?

Without a centralized manager, individual components might establish separate connections.

That leads to:

- Duplicate events.
- Memory leaks.
- Multiple connections.
- Difficult reconnection management.

One connection manager should distribute events to the relevant application state.

---

# D — Data Model

Now we define how the frontend represents the application data.

We should identify the main entities and their relationships.

## 1. Core entities

<box border radius="lg" padding={3} gap={3}>
  **User**

  ```js
  {
    id: "user_1",
    name: "John",
    phone: "+91XXXXXXXXXX",
    profilePicture: "url",
    lastSeen: 1735100000
  }
  ```
  <divider color="subtle"/>
  **Chat**

  ```js
  {
    id: "chat_1",
    type: "individual",
    participantIds: ["user_1", "user_2"],
    lastMessageId: "msg_10",
    unreadCount: 3,
    updatedAt: 1735100000
  }
  ```
  <divider color="subtle"/>
  **Message**

  ```js
  {
    id: "msg_10",
    chatId: "chat_1",
    senderId: "user_1",
    text: "Hello",
    type: "text",
    createdAt: 1735100000,
    status: "sent",
    clientMessageId: "local_123"
  }
  ```
  <divider color="subtle"/>
  **Message Receipt**

  ```js
  {
    messageId: "msg_10",
    userId: "user_2",
    deliveredAt: null,
    readAt: null
  }
  ```
  <divider color="subtle"/>
  **Attachment**

  ```js
  {
    id: "media_1",
    messageId: "msg_10",
    type: "image",
    url: "media-url",
    mimeType: "image/jpeg",
    size: 102400
  }
  ```
</box>

## 2. Entity relationships

<CodeBlock language="mermaid" editable>
erDiagram
    USER ||--o{ CHAT_MEMBER : joins
    CHAT ||--o{ CHAT_MEMBER : contains
    CHAT ||--o{ MESSAGE : contains
    USER ||--o{ MESSAGE : sends
    MESSAGE ||--o{ MESSAGE_RECEIPT : has
    MESSAGE ||--o{ ATTACHMENT : contains
    MESSAGE ||--o{ MESSAGE_REACTION : receives

    USER {
      string id
      string name
      string profilePicture
    }

    CHAT {
      string id
      string type
      string lastMessageId
    }

    CHAT_MEMBER {
      string chatId
      string userId
      string role
    }

    MESSAGE {
      string id
      string chatId
      string senderId
      string text
      string type
      number createdAt
    }

    MESSAGE_RECEIPT {
      string messageId
      string userId
      string status
    }
</CodeBlock>

## 3. Message status lifecycle

This is an important interview topic.

<row align="center" gap={2}>
  <box flex="1" border radius="md" padding={2} align="center">
    <icon name="check" color="secondary" size="xl"/>
    **Sent**
    <caption>Server accepted</caption>
  </box>
  <icon name="arrow-right" color="secondary"/>
  <box flex="1" border radius="md" padding={2} align="center">
    <icon name="check-check" color="secondary" size="xl"/>
    **Delivered**
    <caption>Recipient device</caption>
  </box>
  <icon name="arrow-right" color="secondary"/>
  <box flex="1" border radius="md" padding={2} align="center">
    <icon name="check-check" color="info" size="xl"/>
    **Read**
    <caption>Recipient viewed</caption>
  </box>
</row>

A message can have these states:

```js
const MessageStatus = {
  PENDING: "pending",
  SENT: "sent",
  DELIVERED: "delivered",
  READ: "read",
  FAILED: "failed"
};
```

Important distinction:

- Pending: optimistic local message, awaiting server acknowledgement.
- Sent: server accepted and persisted the message.
- Delivered: recipient device acknowledged delivery.
- Read: recipient acknowledged reading it.
- Failed: message could not be sent.

For group conversations, receipts are tracked per participant, rather than assuming one delivery status represents everybody.

---

# I — Interfaces / APIs

We need to establish how the frontend communicates with backend services.

Use REST APIs for request-response operations and WebSockets for real-time events.

## 1. REST API contracts

### Authentication

```http
POST /api/auth/verify
```

Request:

```json
{
  "phone": "+91XXXXXXXXXX",
  "otp": "123456"
}
```

Response:

```json
{
  "accessToken": "token",
  "user": {
    "id": "user_1",
    "name": "John"
  }
}
```

For WhatsApp Web-style device linking, QR-based linking is another authentication flow.

### Fetch chat list

```http
GET /api/chats?cursor=abc&limit=30
```

Response:

```json
{
  "chats": [
    {
      "id": "chat_1",
      "name": "John",
      "lastMessage": {
        "id": "msg_1",
        "text": "Hello"
      },
      "unreadCount": 2
    }
  ],
  "nextCursor": "xyz"
}
```

### Fetch messages

```http
GET /api/chats/chat_1/messages?before=msg_100&limit=50
```

Use cursor-based pagination.

Why?

A conversation might contain thousands of messages.

We should not load everything at once.

### Send a message

```http
POST /api/chats/chat_1/messages
```

Request:

```json
{
  "clientMessageId": "local_123",
  "text": "Hello",
  "type": "text"
}
```

Response:

```json
{
  "id": "msg_101",
  "clientMessageId": "local_123",
  "status": "sent",
  "createdAt": 1735100000
}
```

The `clientMessageId` is important for matching optimistic messages with server-confirmed messages.

## 2. WebSocket events

Define a consistent event protocol.

| Event | Direction | Purpose |
|---|---|---|
| message:send | Client → Server | Send message |
| message:new | Server → Client | Incoming message |
| message:ack | Server → Client | Message accepted |
| message:delivered | Server → Client | Delivery confirmation |
| message:read | Server → Client | Read confirmation |
| typing:start | Both | Typing started |
| typing:stop | Both | Typing stopped |
| presence:update | Server → Client | Online status |
| chat:updated | Server → Client | Conversation metadata updated |

Example:

```js
{
  event: "message:new",
  payload: {
    id: "msg_101",
    chatId: "chat_1",
    senderId: "user_2",
    text: "Hey!",
    createdAt: 1735100000
  }
}
```

## 3. Why both REST and WebSocket?

An interviewer may ask:

"Why not use WebSocket for everything?"

My answer:

- REST is straightforward for authentication, initial loading, pagination, and media uploads.
- WebSockets are better for real-time events.
- Large media files can use HTTP uploads with upload progress.
- A hybrid architecture separates historical data retrieval from live updates.

---

# O — Optimizations

This is the largest section and where you can demonstrate senior-level frontend thinking.

We will cover eight deep dives.

## Deep dive 1 — Optimistic UI

<badge color="success">High priority</badge>

**Interviewer:** When a user clicks Send, should they wait for the backend response before seeing their message?

No. We should use optimistic UI.

### Problem

Without optimistic updates:

1. User clicks Send.
2. Frontend waits for the server.
3. Server responds.
4. Message appears.

This creates noticeable latency.

### Solution

Immediately insert the message into the local store with `pending` status.

Then send the API request.

<CodeBlock language="mermaid" editable>
sequenceDiagram
    participant U as User
    participant UI as Frontend
    participant S as Server

    U->>UI: Click Send
    UI->>UI: Insert pending message
    UI-->>U: Display message immediately
    UI->>S: Send request
    alt Success
        S-->>UI: Message acknowledgement
        UI->>UI: Replace local ID with server ID
        UI->>UI: Update status to sent
    else Failure
        S-->>UI: Error
        UI->>UI: Mark message failed
        UI-->>U: Show retry action
    end
</CodeBlock>

### Implementation

```js
async function sendMessage(chatId, text) {
  const clientMessageId = crypto.randomUUID();

  const optimisticMessage = {
    id: clientMessageId,
    clientMessageId,
    chatId,
    text,
    status: "pending",
    createdAt: Date.now()
  };

  store.dispatch(
    addMessage(optimisticMessage)
  );

  try {
    const response = await api.sendMessage({
      chatId,
      clientMessageId,
      text
    });

    store.dispatch(
      confirmMessage({
        clientMessageId,
        serverMessage: response
      })
    );
  } catch (error) {
    store.dispatch(
      markMessageFailed(clientMessageId)
    );
  }
}
```

### Important edge cases

- Request timeout.
- Duplicate server acknowledgement.
- User clicks Send multiple times.
- Network disconnects during sending.
- Server processes the message but acknowledgement is lost.

For these cases, use:

- Unique client-generated message IDs.
- Server-side idempotency.
- Retry with the same client message ID.
- Message reconciliation.

**Interview takeaway:** Optimistic UI improves perceived responsiveness, but requires reliable reconciliation.

---

## Deep dive 2 — Offline support

<badge color="success">High priority</badge>

**Interviewer:** What happens when the user loses internet connectivity?

We need an offline-first experience.

Three main pieces:

1. IndexedDB.
2. Service Worker.
3. Pending message queue.

### Architecture

<CodeBlock language="mermaid" editable>
flowchart TD
    UI[User Interface]
    STORE[Application Store]
    IDB[(IndexedDB)]
    QUEUE[Pending Message Queue]
    NETWORK[Network Status]
    SERVER[Backend]

    UI <--> STORE
    STORE <--> IDB
    STORE --> QUEUE
    NETWORK --> QUEUE
    QUEUE -->|Online| SERVER
    SERVER -->|Acknowledgement| STORE
</CodeBlock>

### How it works

When the user opens a chat:

1. Read messages from IndexedDB.
2. Render cached messages immediately.
3. Fetch missing messages from the backend.
4. Update IndexedDB and application state.

When the user sends a message offline:

1. Generate a client message ID.
2. Insert the message into the local store.
3. Persist it in IndexedDB.
4. Mark it as pending.
5. Queue it for delivery.

When connectivity returns:

1. Re-establish the WebSocket connection.
2. Process pending messages.
3. Retry failed requests with idempotency keys.
4. Reconcile server acknowledgements.
5. Synchronize missed incoming messages.

### Service Worker vs IndexedDB

This is a common interview question.

| Service Worker | IndexedDB |
|---|---|
| Runs separately from page | Browser database |
| Can intercept network requests | Stores structured data |
| Can cache static assets | Stores messages |
| Supports background-related capabilities | Supports offline application data |

A Service Worker is not the message database.

Use IndexedDB for message persistence.

Also, browser background sync is not guaranteed to execute at a particular time, so the application must retry when it becomes active or regains connectivity.

---

## Deep dive 3 — Message synchronization and reconnection

This is closely related to offline support but is a separate reliability problem.

**Scenario:** The user disconnects for two minutes while receiving messages.

How do we ensure no messages are missed?

### Solution: Sequence numbers / cursors

Each conversation can maintain a synchronization cursor.

Example:

```js
{
  chatId: "chat_1",
  lastSyncedSequence: 150
}
```

After reconnecting:

```http
GET /api/chats/chat_1/messages?afterSequence=150
```

Server returns missed messages.

The client:

1. Receives missed messages.
2. Deduplicates by message ID.
3. Updates the store.
4. Persists them in IndexedDB.
5. Advances the synchronization cursor.

### Reconnection strategy

Use exponential backoff.

```js
function reconnectDelay(attempt) {
  const baseDelay = 1000;
  const maxDelay = 30000;

  return Math.min(
    baseDelay * 2 ** attempt,
    maxDelay
  );
}
```

Add jitter to avoid thousands of clients reconnecting simultaneously.

```js
function getRetryDelay(attempt) {
  const delay = Math.min(
    1000 * 2 ** attempt,
    30000
  );

  return delay * (0.5 + Math.random());
}
```

Also:

- Detect browser online/offline events.
- Reconnect when the tab becomes active.
- Refresh authentication when necessary.
- Resume subscriptions.
- Fetch missed events.

**Important:** WebSocket reconnection alone does not guarantee message synchronization. We need a separate recovery mechanism.

---

## Deep dive 4 — Handling thousands of messages

<badge color="success">High priority</badge>

**Interviewer:** What if a user has 100,000 messages in a conversation?

Rendering all messages in the DOM is expensive.

### Solution 1: Pagination

Load the latest 50 messages first.

```http
GET /messages?chatId=chat_1&limit=50
```

When the user scrolls upward:

```http
GET /messages?before=msg_100&limit=50
```

This is cursor-based pagination.

### Solution 2: Virtualization

Instead of rendering 10,000 message elements, render only the visible messages and a small buffer.

Libraries:

- TanStack Virtual
- React Virtuoso

<AsyncImage query="React chat application virtualized message list scrolling UI illustration" aspectRatio="16:9" width="100%" fit="contain"/>

Benefits:

- Fewer DOM nodes.
- Lower memory usage.
- Faster scrolling.
- Reduced rendering work.

### Solution 3: Preserve scroll position

This is a particularly important chat-specific challenge.

Suppose the user is viewing older messages and we prepend 50 historical messages.

Without correction, the viewport jumps.

We need to preserve the visual anchor.

Conceptually:

```js
const previousHeight = container.scrollHeight;

// Prepend older messages.

const addedHeight =
  container.scrollHeight - previousHeight;

container.scrollTop += addedHeight;
```

For virtualized lists, prefer the library's item anchoring and scroll restoration APIs.

### Solution 4: Avoid unnecessary rendering

- Use React.memo.
- Use stable keys.
- Use selector-based subscriptions.
- Keep message objects normalized.
- Avoid passing newly created objects unnecessarily.
- Avoid updating the complete message list for unrelated events.

---

## Deep dive 5 — Media uploads and downloads

WhatsApp supports image, video, audio, and document messages.

We shouldn't send large binary files through the regular messaging API.

### Upload flow

<CodeBlock language="mermaid" editable>
sequenceDiagram
    participant U as User
    participant UI as Frontend
    participant API as Backend
    participant S as Object Storage

    U->>UI: Select image
    UI->>UI: Validate file
    UI->>API: Request upload URL
    API-->>UI: Signed upload URL
    UI->>S: Upload binary file
    S-->>UI: Upload complete
    UI->>API: Create media message
    API-->>UI: Message response
    UI->>UI: Render media bubble
</CodeBlock>

### Why signed URLs?

Instead of sending large files through the application server:

1. Request a temporary upload URL.
2. Upload directly to object storage.
3. Send the resulting media reference to the messaging service.

Advantages:

- Reduced backend load.
- Better upload scalability.
- Upload progress tracking.
- Separation of media and messaging infrastructure.

### Frontend considerations

- Validate file type and size.
- Show upload progress.
- Allow cancellation.
- Generate image previews.
- Lazy-load media.
- Use thumbnail images.
- Retry interrupted uploads.
- Avoid loading large media until needed.

---

## Deep dive 6 — Notifications and browser tabs

**Interviewer:** What happens when the user is in another browser tab?

We need a notification system.

Three pieces:

1. Browser Notification API.
2. Page visibility detection.
3. Notification preferences.

Example:

```js
document.addEventListener(
  "visibilitychange",
  () => {
    if (document.hidden) {
      // Page is in background
    } else {
      // Page is active
    }
  }
);
```

Notification logic:

```js
function handleIncomingMessage(message) {
  store.dispatch(addMessage(message));

  const isActiveChat =
    store.getState().ui.activeChatId === message.chatId;

  if (!isActiveChat) {
    store.dispatch(incrementUnread(message.chatId));
  }

  if (
    document.hidden &&
    Notification.permission === "granted"
  ) {
    new Notification("New message", {
      body: message.text
    });
  }
}
```

Production implementation also needs:

- Notification permission handling.
- User preferences.
- Muted conversation checks.
- Notification deduplication.
- Privacy settings for message previews.
- Avoiding duplicate notifications across tabs.

---

## Deep dive 7 — Multiple tabs and synchronization

**Interviewer:** What if the user opens WhatsApp Web in three tabs?

Potential problems:

- Three WebSocket connections.
- Duplicate notifications.
- Conflicting unread counts.
- Duplicate message processing.

### Solution

Use the BroadcastChannel API to communicate between tabs.

<CodeBlock language="mermaid" editable>
flowchart TD
    A[Browser Tab 1]
    B[Browser Tab 2]
    C[Browser Tab 3]
    BC[BroadcastChannel]

    A <--> BC
    B <--> BC
    C <--> BC

    A --> WS[WebSocket Connection]
</CodeBlock>

One possible architecture:

- Elect a leader tab.
- Leader maintains the WebSocket.
- Other tabs receive events through BroadcastChannel.
- If the leader closes, another tab takes over.

However, this is an optimization, not a strict requirement.

Another valid approach is to allow each tab to maintain its own connection and deduplicate events.

The correct choice depends on backend connection limits, synchronization requirements, and browser support.

---

## Deep dive 8 — Security and privacy

Security is essential for a messaging application.

### Authentication

- Secure device linking.
- Short-lived access tokens.
- Refresh token rotation.
- Secure cookie handling where applicable.
- Session expiration and revocation.

### Message security

WhatsApp uses end-to-end encryption in its actual product.

For an end-to-end encrypted architecture:

- Encrypt messages on the sender's device.
- Transmit ciphertext.
- Decrypt only on authorized recipient devices.
- Manage device keys and identity verification.
- Protect local key material.

The frontend must never assume that ordinary HTTPS alone provides end-to-end encryption.

### Frontend security

| Threat | Mitigation |
|---|---|
| XSS | Sanitize untrusted content, CSP |
| CSRF | SameSite cookies, CSRF tokens |
| Token theft | Secure storage and session handling |
| Malicious attachments | Validate content and avoid unsafe rendering |
| Sensitive browser storage | Minimize retained sensitive data |
| Session hijacking | Secure authentication and device revocation |

Never store sensitive authentication credentials in ordinary localStorage if a more secure session design is available.

---

# Additional frontend deep dives

These are useful when the interviewer asks follow-up questions.

## 1. Search architecture

How would we search thousands of messages?

Use server-side search for the complete history.

```http
GET /api/search?q=hello&chatId=chat_1&cursor=abc
```

Frontend considerations:

- Debounce search input.
- Cancel previous requests.
- Highlight matching text.
- Paginate results.
- Navigate to the original message.
- Preserve the message's context when opening search results.

Example debounce:

```js
useEffect(() => {
  const timer = setTimeout(() => {
    searchMessages(query);
  }, 300);

  return () => clearTimeout(timer);
}, [query]);
```

For larger applications, use request cancellation with `AbortController`.

## 2. Typing indicators

Typing indicators are transient events.

We shouldn't persist every keystroke as a message.

Flow:

1. User starts typing.
2. Emit `typing:start`.
3. Stop typing after an inactivity timeout.
4. Emit `typing:stop`.
5. Receiver updates temporary UI state.

Use throttling or debouncing to prevent excessive events.

## 3. Read receipts

When a user opens a conversation:

1. Determine which incoming messages have been viewed.
2. Send a read acknowledgement.
3. Update the local message status.
4. Server notifies the sender.

For performance, batch acknowledgements rather than sending one request per message.

## 4. Accessibility

Don't overlook this in a frontend interview.

- Keyboard navigation between chats.
- Accessible labels for icon buttons.
- Proper focus management.
- Screen-reader announcements for incoming messages.
- Sufficient color contrast.
- Keyboard-accessible message actions.
- Respect reduced-motion preferences.

---

# Complete system design decision table

This is useful for quickly defending architectural choices.

| Problem | Proposed solution | Why |
|---|---|---|
| Application navigation | SPA | Persistent interactive experience |
| Rendering | CSR after app shell | Dynamic authenticated interface |
| Initial data | REST | Simple request-response |
| Live messages | WebSocket | Server push |
| State management | Normalized Redux/Zustand | Consistent shared data |
| Local persistence | IndexedDB | Large structured storage |
| Small preferences | localStorage | Simple persistence |
| Offline support | IndexedDB + queue | Local availability |
| Message rendering | Virtualization | Large histories |
| History loading | Cursor pagination | Bounded data loading |
| Send message | Optimistic UI | Faster perceived response |
| Retry | Exponential backoff + jitter | Resilient reconnection |
| Media upload | Signed URL | Efficient binary upload |
| Multi-tab sync | BroadcastChannel | Cross-tab coordination |
| Notifications | Notification API | Background awareness |
| Security | E2EE + secure sessions | Privacy and protection |

---

# Interview practice: Important follow-up questions

These are the questions I would expect after presenting the architecture.

{@body const questions = [{q:"Why WebSocket instead of polling?",a:"WebSocket provides a persistent bidirectional connection and allows the server to push incoming messages without repeated requests. Polling is simpler but introduces request overhead and potential latency."},{q:"Why IndexedDB instead of localStorage?",a:"IndexedDB supports large structured datasets, asynchronous reads and writes, and indexes. localStorage is synchronous and intended for small key-value preferences."},{q:"How do you prevent duplicate messages?",a:"Use client-generated unique IDs, server-side idempotency keys, deduplication by message ID, and reconciliation of optimistic messages with server acknowledgements."},{q:"What if the server saves a message but the acknowledgement is lost?",a:"Retry using the same clientMessageId. The server should recognize the idempotency key and return the existing result instead of creating another message."},{q:"How do you handle 100,000 messages?",a:"Cursor pagination, virtualized rendering, IndexedDB caching, and loading older messages on demand."},{q:"How do you maintain scroll position?",a:"Preserve the current visual anchor when prepending messages, or use virtualization libraries with item anchoring support."},{q:"How do you synchronize multiple tabs?",a:"BroadcastChannel can propagate events between tabs. A leader-tab approach can reduce redundant WebSocket connections, with failover when the leader closes."},{q:"What happens after reconnecting?",a:"Reconnect with exponential backoff and jitter, resume subscriptions, fetch missed messages using the last synchronization cursor, deduplicate events, and reconcile pending messages."},{q:"How do you prevent unnecessary React renders?",a:"Normalized state, granular selectors, React.memo, stable props, virtualization, and updating only the affected conversation or message."},{q:"How would you implement end-to-end encryption?",a:"Encryption and decryption happen on authorized devices. The server transports and stores ciphertext, while device identity and key management establish trust. HTTPS alone is not E2EE."}]}
{@body const [opened,setOpened] = DIL.useState(-1)}
<box border radius="lg" gap={0}>
  {#each questions as item,i}
    <pressable padding={3} gap={2} onClick={()=>setOpened(opened===i?-1:i)}>
      <row align="center">
        <box flex="1">
          **{i+1}. {item.q}**
        </box>
        <icon name={opened===i?"chevron-up":"chevron-down"} color="secondary"/>
      </row>
      {#if opened===i}
        <text color="secondary" size="sm">{item.a}</text>
      {/if}
    </pressable>
    {#if i!==questions.length-1}
      <divider color="subtle"/>
    {/if}
  {/each}
</box>

---

# How to present this in an actual interview

Don't explain every optimization upfront. Start with the critical architecture, then let the interviewer guide the deep dives.

Here is a concise opening statement you can use:

<WritingBlock id="73521" variant="standard">I would design WhatsApp Web as a client-heavy SPA with a component-based architecture.

At a high level, I would divide the frontend into five layers: presentation, state management, communication, local persistence, and backend integration.

For initial data retrieval and historical message pagination, I would use REST APIs. For real-time communication, I would establish a centralized WebSocket connection manager.

For state management, I would maintain normalized entities for chats, messages, users, and receipts. This avoids duplicate data and allows granular updates.

For a responsive messaging experience, I would implement optimistic UI when sending messages, using client-generated message IDs and server acknowledgements to reconcile state.

For offline support, I would persist messages in IndexedDB and maintain a pending message queue. When connectivity returns, I would reconnect, synchronize missed messages using cursors, and retry pending messages safely.

For large conversations, I would use cursor-based pagination and virtualized message rendering to avoid creating thousands of DOM elements.

Finally, I would focus on reliability, end-to-end encryption, accessibility, media upload performance, and cross-tab synchronization.</WritingBlock>

## What you should prioritize when answering

<box border radius="lg" padding={3} gap={3}>
  <title size="lg">Priority order</title>
  <list marker="number" gap={2}>
    <list-item>
      **Core architecture**

      SPA, component hierarchy, state management, REST and WebSocket.
    </list-item>
    <list-item>
      **Message lifecycle**

      Optimistic updates, acknowledgement, delivery and read receipts.
    </list-item>
    <list-item>
      **Reliability**

      Offline queue, reconnection, retries, deduplication and synchronization.
    </list-item>
    <list-item>
      **Performance**

      Virtualization, pagination, memoization and IndexedDB.
    </list-item>
    <list-item>
      **Advanced features**

      Media uploads, notifications, multi-tab support, security and accessibility.
    </list-item>
  </list>
</box>

**My recommendation:** Spend most of your interview time explaining the message lifecycle and real-time architecture. Those two areas connect almost every important frontend system design concept: React rendering, state management, API design, optimistic UI, offline storage, synchronization, and performance.

The strongest answer isn't the one that mentions the most technologies. It's the one that explains how a message travels from one user's input to another user's screen, including every failure scenario along the way. <MemoryCite />

---
