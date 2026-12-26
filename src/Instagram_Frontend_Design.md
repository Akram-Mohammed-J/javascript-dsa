---
title: "Instagram Frontend Design
"
id: 6b2f850c-9948-83ee-90fb-466ff22df97b
created_at: 2026-12-26T09:12:45.011554+00:00
updated_at: 2026-12-26T09:14:16.226733+00:00
model: auto
exported_at: 2026-12-26T11:26:37.817324+00:00
---

# Instagram Frontend Design


**Model:** `auto` | **Date:** 2026-12-26 09:12:45 UTC

---

### 🧑 User • *09:12:55*

instagram Frontend system design with RADIO framework interview style

---

### 🤖 Assistant (`gpt-6`) • *09:12:57*

---

### 🤖 Assistant (`gpt-6`) • *09:13:01*

---

### 🤖 Assistant (`gpt-6`) • *09:13:01*

---

### 🤖 Assistant (`gpt-6`) • *09:13:01*

---

### 🤖 Assistant (`gpt-6`) • *09:13:01*

# Instagram Frontend System Design — RADIO Framework

<row align="center" gap={2} wrap="wrap">
  <badge color="success">Interview preparation</badge>
  <badge color="info">45-minute interview</badge>
  <badge color="discovery">Senior frontend level</badge>
</row>

**Problem statement:** Design the frontend architecture of Instagram, a social media platform where users can share photos/videos, view feeds, follow people, interact with posts, watch stories and reels, and communicate with others.

We'll approach this as a frontend system design interview using your RADIO framework:

<box border radius="lg" padding={3} gap={3}>
  <title size="xl">RADIO framework</title>
  <list connector="solid" marker="number" gap={2}>
    <list-item>
      **R — Requirements**

      <text color="secondary" size="sm">5 minutes · Scope, user journeys, functional and non-functional requirements.</text>
    </list-item>
    <list-item>
      **A — Architecture**

      <text color="secondary" size="sm">12 minutes · High-level architecture, components, rendering, state management.</text>
    </list-item>
    <list-item>
      **D — Data Model**

      <text color="secondary" size="sm">5 minutes · Entities, relationships, client-side state.</text>
    </list-item>
    <list-item>
      **I — Interfaces / APIs**

      <text color="secondary" size="sm">8 minutes · API contracts, pagination, uploads, real-time communication.</text>
    </list-item>
    <list-item>
      **O — Optimizations**

      <text color="secondary" size="sm">15 minutes · Performance, scalability, reliability, caching and critical deep dives.</text>
    </list-item>
  </list>
</box>

---

# 1. R — Requirements (5 minutes)

Start the interview by clarifying the scope.

### 1.1 Functional requirements

Rather than designing every Instagram feature, identify the core user journeys.

| Feature | Requirements |
|---|---|
| Authentication | Login, signup, logout |
| Home feed | View posts from followed accounts |
| Post creation | Upload photos/videos, add captions |
| Engagement | Like, unlike, comment, share, save |
| Follow system | Follow/unfollow users |
| Stories | View stories, upload stories |
| Reels | Vertical short-form video playback |
| Profile | View profile, posts, followers |
| Search | Search users, hashtags and content |
| Notifications | Likes, comments, follows |
| Messaging | Basic direct messaging |

### 1.2 Prioritize features

For the interview, divide features into three categories.

**P0 — Must have**
- Authentication
- Home feed
- Post creation
- Like and comment
- Follow/unfollow
- User profiles

**P1 — Important**
- Stories
- Reels
- Search
- Notifications

**P2 — Out of scope initially**
- Direct messaging
- Live streaming
- Shopping
- Advanced content recommendations

Explain to the interviewer:

"I'll focus primarily on the home feed, post creation, engagement, and media consumption. I'll design the architecture so stories, reels and messaging can be added without major architectural changes."

### 1.3 Non-functional requirements

| Requirement | Design consideration |
|---|---|
| Performance | Fast initial feed rendering |
| Scalability | Handle millions of posts and users |
| Responsiveness | Mobile, tablet, desktop |
| Availability | Graceful handling of API failures |
| Reliability | Avoid duplicate likes/comments |
| Accessibility | Keyboard navigation, screen readers |
| Security | Authentication, authorization, XSS protection |
| Offline support | Cached feed and queued interactions |
| Media performance | CDN, lazy loading, adaptive streaming |

### 1.4 Critical user journeys

Identify the flows that drive architectural decisions.

<box border radius="lg" padding={3} gap={2}>
  **Journey 1 — View home feed**
  <list marker="number" gap={1}>
    <list-item>Open Instagram.</list-item>
    <list-item>Fetch initial feed.</list-item>
    <list-item>Render posts and media.</list-item>
    <list-item>Scroll and fetch more posts.</list-item>
    <list-item>Like, comment or share.</list-item>
  </list>
  <divider color="subtle"/>
  **Journey 2 — Create a post**
  <list marker="number" gap={1}>
    <list-item>Select image/video.</list-item>
    <list-item>Preview and edit media.</list-item>
    <list-item>Add caption and tags.</list-item>
    <list-item>Upload media.</list-item>
    <list-item>Publish post.</list-item>
    <list-item>Update profile and feed.</list-item>
  </list>
  <divider color="subtle"/>
  **Journey 3 — Watch stories**
  <list marker="number" gap={1}>
    <list-item>Fetch followed users' stories.</list-item>
    <list-item>Render story tray.</list-item>
    <list-item>Open a story viewer.</list-item>
    <list-item>Preload the next story.</list-item>
    <list-item>Track story views.</list-item>
  </list>
</box>

---

# 2. A — Architecture (12 minutes)

This is the most important section.

We need to explain:

1. High-level frontend architecture.
2. Component architecture.
3. Rendering strategy.
4. State management.
5. Media handling.
6. Data fetching and communication.

## 2.1 High-level architecture

<AsyncImage query="Instagram web desktop home feed UI sidebar stories post cards explore page screenshot" aspectRatio="16:9" width="100%" maxHeight={260} fit="contain"/>

Let's first identify the major frontend layers.

<box border radius="lg" padding={3} gap={3}>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} align="center">
    **Presentation Layer**

    <text size="sm" color="secondary">React components · Pages · Layouts · UI interactions</text>
  </box>
  <box align="center">
    <icon name="arrow-down-up" color="secondary" size="lg"/>
  </box>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={3} align="center">
    **Application Layer**

    <text size="sm" color="secondary">Hooks · Business logic · State management · Controllers</text>
  </box>
  <box align="center">
    <icon name="arrow-down-up" color="secondary" size="lg"/>
  </box>
  <box background="rgba(245,158,11,0.10)" radius="md" padding={3} align="center">
    **Data Access Layer**

    <text size="sm" color="secondary">API client · Query cache · WebSocket · Upload manager</text>
  </box>
  <box align="center">
    <icon name="arrow-down-up" color="secondary" size="lg"/>
  </box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box border radius="md" padding={2} align="center">
        **Backend APIs**

        <text color="secondary" size="xs">Feed, users, posts, comments</text>
      </box>
    </grid-item>
    <grid-item>
      <box border radius="md" padding={2} align="center">
        **Media infrastructure**

        <text color="secondary" size="xs">Object storage, CDN, streaming</text>
      </box>
    </grid-item>
  </grid>
</box>

The architecture separates UI rendering from business logic and data access.

For example, the LikeButton should not know how to construct an HTTP request. It should call a hook such as `useLikePost`, which handles optimistic updates and API communication.

## 2.2 Application component architecture

Break the application into feature-oriented modules.

<box border radius="lg" padding={3} gap={2}>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} align="center">
    **InstagramApp**
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box border radius="md" padding={2}>
        **AppLayout**

        <text color="secondary" size="xs">Navigation · Sidebar · Header</text>
      </box>
    </grid-item>
    <grid-item>
      <box border radius="md" padding={2}>
        **PageRouter**

        <text color="secondary" size="xs">Feed · Explore · Profile · Reels</text>
      </box>
    </grid-item>
  </grid>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box border radius="md" padding={2}>
        **FeedModule**

        <text color="secondary" size="xs">StoriesTray · FeedList · PostCard</text>
      </box>
    </grid-item>
    <grid-item>
      <box border radius="md" padding={2}>
        **ExploreModule**

        <text color="secondary" size="xs">SearchBar · ExploreGrid</text>
      </box>
    </grid-item>
    <grid-item>
      <box border radius="md" padding={2}>
        **ProfileModule**

        <text color="secondary" size="xs">ProfileHeader · PostGrid</text>
      </box>
    </grid-item>
    <grid-item>
      <box border radius="md" padding={2}>
        **ReelsModule**

        <text color="secondary" size="xs">VideoFeed · VideoPlayer</text>
      </box>
    </grid-item>
  </grid>
</box>

### Component hierarchy: Home feed

This is an important component-level deep dive.

<box border radius="lg" padding={3} gap={2}>
  **HomePage**
  <box padding={{left:3}} gap={2}>
    <box border radius="md" padding={2}>
      **NavigationSidebar**

      <text color="secondary" size="xs">Logo · Home · Search · Explore · Reels · Messages · Profile</text>
    </box>
    <box border radius="md" padding={2} gap={2}>
      **FeedContainer**
      <box padding={{left:3}} gap={2}>
        <box border radius="md" padding={2}>
          **StoriesTray**

          <text size="xs" color="secondary">StoryAvatar · StoryRing</text>
        </box>
        <box border radius="md" padding={2} gap={1}>
          **FeedList**
          <box padding={{left:3}} gap={1}>
            <box border radius="md" padding={2}>
              **PostCard**
              <text size="xs" color="secondary">PostHeader · PostMedia · PostActions · Caption · Comments</text>
            </box>
            <box border radius="md" padding={2}>
              **PostCard**
              <text size="xs" color="secondary">PostHeader · PostMedia · PostActions · Caption · Comments</text>
            </box>
          </box>
        </box>
      </box>
    </box>
  </box>
</box>

Example React structure:

```jsx
function HomePage() {
  return (
    <AppLayout>
      <NavigationSidebar />

      <FeedContainer>
        <StoriesTray />
        <FeedList />
      </FeedContainer>

      <SuggestionsSidebar />
    </AppLayout>
  );
}

function FeedList() {
  const { posts, fetchNextPage } = useFeed();

  return posts.map(post => (
    <PostCard key={post.id} post={post} />
  ));
}
```

**Interview explanation:**

"I'll use feature-based component organization. Components remain reusable, while feature-specific business logic lives in hooks and services. This makes the application easier to scale and maintain."

## 2.3 Rendering strategy

A very common frontend interview question:

**Would you use SPA, MPA, SSR or CSR for Instagram?**

My recommendation: Hybrid rendering.

| Page | Rendering strategy | Reason |
|---|---|---|
| Home feed | SSR + hydration or CSR after shell | Fast initial content |
| Profile | SSR/SSG where appropriate | Public discoverability |
| Explore | SSR + CSR | Initial content and dynamic interactions |
| Reels | CSR | Interactive media experience |
| Login | CSR or SSR | Limited dynamic content |

### Why not pure CSR?

With pure CSR:

1. Browser downloads HTML.
2. Browser downloads JavaScript.
3. JavaScript executes.
4. API request is made.
5. Feed is rendered.

This can delay meaningful content.

With SSR:

1. Browser requests page.
2. Server fetches initial data.
3. Server generates HTML.
4. Browser displays initial content.
5. JavaScript hydrates the page.

**Trade-off:** SSR increases server complexity and hydration costs. We should reserve it for routes where initial rendering and discoverability provide value.

Note that Instagram's actual production implementation is more complex than this proposed design.

## 2.4 State management

Instagram has multiple types of state. We should not put everything into Redux or Context.

Separate state into four categories.

| State | Examples | Suggested solution |
|---|---|---|
| Server state | Posts, comments, profiles | TanStack Query |
| Global client state | Auth, theme, active user | Zustand / Redux |
| Local UI state | Modal, carousel index | useState |
| Persistent state | Preferences, drafts | IndexedDB / localStorage |

Example:

```javascript
// Server state
const { data } = useQuery({
  queryKey: ["feed"],
  queryFn: fetchFeed
});

// Local state
const [isOpen, setIsOpen] = useState(false);

// Global state
const user = useAuthStore(
  state => state.user
);
```

### Why separate server state from client state?

Server state:
- Comes from backend.
- Needs caching.
- Needs revalidation.
- Can become stale.
- Can be shared across components.

Client state:
- Exists within the application.
- Controls UI behavior.
- Does not necessarily need server synchronization.

For example, the list of posts belongs in a server-state cache, whereas the currently opened comment modal belongs in local UI state.

## 2.5 Media architecture

Media is one of Instagram's most important architectural challenges.

<AsyncImageGroup query={["Instagram photo carousel post interface","Instagram story full screen viewer interface","Instagram reels vertical video player interface"]} aspectRatio="5:4" layout="bento-three"/>

Images and videos are large. We should avoid sending the original media directly through the application backend for every view.

Proposed media flow:

<box border radius="lg" padding={3} gap={2}>
  **Media upload architecture**
  <box background="rgba(59,130,246,0.10)" radius="md" padding={2} align="center">
    **Browser / Mobile Client**

    <text color="secondary" size="xs">Select image or video</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box border radius="md" padding={2} align="center">
    **Upload API**

    <text color="secondary" size="xs">Request signed upload URL</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box border radius="md" padding={2} align="center">
    **Object Storage**

    <text color="secondary" size="xs">Direct media upload</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box border radius="md" padding={2} align="center">
    **Media Processing**

    <text color="secondary" size="xs">Thumbnail · Compression · Transcoding · Metadata</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={2} align="center">
    **CDN**

    <text color="secondary" size="xs">Optimized media delivery to users</text>
  </box>
</box>

### Why direct upload?

Imagine a user uploads a 100 MB video.

If the browser sends the entire file through our application server:

- Application servers handle large payloads.
- Bandwidth costs increase.
- Server resources are occupied.
- Upload throughput can become a bottleneck.

Instead:

1. Client requests a signed upload URL.
2. Backend validates the request and returns the URL.
3. Client uploads directly to object storage.
4. Backend receives a completion notification.
5. Media processing generates thumbnails and video renditions.
6. Post becomes available once processing is complete.

For large videos, use multipart or resumable uploads.

**Architecture trade-off:** Direct uploads reduce application-server load, but require upload progress management, retry logic, URL expiration handling and cleanup of abandoned uploads.

---

# 3. D — Data Model (5 minutes)

Now identify the entities and relationships.

### 3.1 Core entities

<box border radius="lg" padding={3} gap={2}>
  **User**
  ```javascript
  {
    id: "u1",
    username: "john",
    profilePicture: "...",
    bio: "...",
    followersCount: 1000,
    followingCount: 500
  }
  ```
  <divider color="subtle"/>
  **Post**
  ```javascript
  {
    id: "p1",
    userId: "u1",
    caption: "Beautiful day!",
    media: [],
    likesCount: 100,
    commentsCount: 20,
    createdAt: "..."
  }
  ```
  <divider color="subtle"/>
  **Comment**
  ```javascript
  {
    id: "c1",
    postId: "p1",
    userId: "u2",
    text: "Amazing!",
    createdAt: "..."
  }
  ```
  <divider color="subtle"/>
  **Like**
  ```javascript
  {
    userId: "u2",
    postId: "p1",
    createdAt: "..."
  }
  ```
  <divider color="subtle"/>
  **Follow**
  ```javascript
  {
    followerId: "u1",
    followingId: "u2",
    createdAt: "..."
  }
  ```
  <divider color="subtle"/>
  **Story**
  ```javascript
  {
    id: "s1",
    userId: "u1",
    mediaUrl: "...",
    createdAt: "...",
    expiresAt: "..."
  }
  ```
</box>

### 3.2 Entity relationship

<AsyncImage query="social media database ER diagram users posts comments likes follows stories relationships" aspectRatio="16:9" width="100%" fit="contain"/>

Relationships:

- One user can create many posts.
- One post can have many comments.
- Users can like many posts.
- Users can follow many other users.
- One user can create multiple stories.
- Posts can contain multiple media assets.

### 3.3 Frontend data normalization

Suppose the feed API returns 20 posts. Each post contains author details, likes and comments.

If the same user appears in multiple posts, storing the entire user object repeatedly creates duplication.

Instead, normalize:

```javascript
const state = {
  users: {
    u1: {
      id: "u1",
      username: "john"
    }
  },

  posts: {
    p1: {
      id: "p1",
      userId: "u1",
      caption: "Hello"
    }
  },

  feed: {
    postIds: ["p1"]
  }
};
```

Benefits:

- Avoid duplicate data.
- Easier updates.
- Efficient lookups.
- Better consistency across components.

**Important:** We should not blindly normalize every response. A query cache can also maintain structured API responses. Normalization becomes useful when entities are heavily shared and updated across multiple screens.

---

# 4. I — Interfaces / APIs (8 minutes)

Now define how the frontend communicates with the backend.

## 4.1 API contracts

| Feature | Method | Endpoint |
|---|---|---|
| Get feed | GET | `/api/feed?cursor=abc` |
| Get post | GET | `/api/posts/:id` |
| Create post | POST | `/api/posts` |
| Like post | PUT | `/api/posts/:id/like` |
| Unlike post | DELETE | `/api/posts/:id/like` |
| Get comments | GET | `/api/posts/:id/comments` |
| Add comment | POST | `/api/posts/:id/comments` |
| Follow user | PUT | `/api/users/:id/follow` |
| Unfollow user | DELETE | `/api/users/:id/follow` |
| Get stories | GET | `/api/stories` |
| Upload URL | POST | `/api/media/upload-url` |

These are proposed API contracts, not claims about Instagram's actual internal endpoints.

## 4.2 Feed API

Request:

```http
GET /api/feed?limit=10&cursor=abc
Authorization: Bearer token
```

Response:

```json
{
  "posts": [
    {
      "id": "p1",
      "user": {
        "id": "u1",
        "username": "john"
      },
      "media": [
        {
          "url": "https://cdn.example.com/image.jpg",
          "type": "image"
        }
      ],
      "caption": "Beautiful day!",
      "likesCount": 100,
      "isLiked": false
    }
  ],
  "nextCursor": "xyz"
}
```

### Why cursor-based pagination instead of offset pagination?

Consider a feed with millions of posts.

Offset:

```http
GET /api/feed?offset=100&limit=10
```

Problems:
- Large offsets can be expensive.
- New posts can shift positions.
- Duplicate or skipped items may appear.

Cursor:

```http
GET /api/feed?cursor=xyz&limit=10
```

Advantages:
- Better suited for continuously changing feeds.
- More stable pagination.
- Avoids scanning large offsets.

The backend should use a stable ordering strategy and cursor semantics.

## 4.3 API error handling

Define consistent error handling.

```json
{
  "error": {
    "code": "POST_NOT_FOUND",
    "message": "Post not found"
  }
}
```

Frontend should handle:

| Status | Frontend behavior |
|---|---|
| 400 | Show validation error |
| 401 | Refresh authentication or redirect to login |
| 403 | Show permission error |
| 404 | Show not found |
| 429 | Apply retry/backoff |
| 500 | Show retry option |

For network failures, retry only safe or idempotent operations automatically. Mutations should use idempotency keys or equivalent protection against duplicate submissions.

## 4.4 Real-time communication

Instagram has features that benefit from real-time updates:

- Notifications.
- New messages.
- Live engagement updates.
- Activity indicators.

Possible communication architecture:

| Technology | Use case |
|---|---|
| HTTP / REST | Feed, profiles, posts |
| WebSocket | Real-time messages and notifications |
| SSE | Server-to-client notifications where appropriate |
| CDN | Media delivery |

WebSocket flow:

<box border radius="lg" padding={3} gap={2}>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={2} align="center">
    **User A — Browser**
  </box>
  <box align="center">
    <icon name="arrow-down-up" color="secondary"/>
    <text color="secondary" size="xs">WebSocket connection</text>
  </box>
  <box border radius="md" padding={2} align="center">
    **Real-time Gateway**
  </box>
  <box align="center">
    <icon name="arrow-down-up" color="secondary"/>
  </box>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={2} align="center">
    **Notification / Messaging Service**
  </box>
  <box align="center">
    <icon name="arrow-down-up" color="secondary"/>
  </box>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={2} align="center">
    **User B — Browser**
  </box>
</box>

When a notification arrives, update the notification cache rather than refetching the entire application.

For WebSocket reliability, handle:
- Connection loss.
- Reconnection with exponential backoff.
- Authentication expiration.
- Duplicate events.
- Event ordering.
- Missed events after reconnect.

---

# 5. O — Optimizations (15 minutes)

This is where you demonstrate senior-level frontend engineering.

I would spend most of the remaining interview discussing the following five deep dives.

## 5.1 Deep dive 1 — Infinite scrolling and feed performance

<AsyncImage query="Instagram infinite scroll home feed multiple photo posts mobile UI" aspectRatio="16:9" width="100%" fit="contain"/>

**Problem:**

Instagram's feed can contain hundreds or thousands of posts.

Rendering all posts simultaneously causes:
- High DOM node count.
- Memory consumption.
- Slow rendering.
- Increased layout calculations.
- Poor scrolling performance.

**Approach:**

Use cursor pagination + infinite scrolling + virtualization.

Architecture:

<box border radius="lg" padding={3} gap={2}>
  **FeedContainer**
  <box border radius="md" padding={2} align="center">
    **IntersectionObserver**
    <text color="secondary" size="xs">Detects when the user approaches the bottom</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box border radius="md" padding={2} align="center">
    **Fetch next page**
    <text color="secondary" size="xs">Uses nextCursor</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box border radius="md" padding={2} align="center">
    **Query Cache**
    <text color="secondary" size="xs">Stores fetched pages</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={2} align="center">
    **Virtualized Feed List**
    <text color="secondary" size="xs">Only visible and nearby posts are rendered</text>
  </box>
</box>

Example:

```javascript
const observer = new IntersectionObserver(
  ([entry]) => {
    if (entry.isIntersecting) {
      fetchNextPage();
    }
  },
  {
    rootMargin: "500px"
  }
);
```

Why `rootMargin: 500px`?

We start fetching the next page before the user reaches the bottom. This reduces the chance of seeing a loading gap.

### What is virtualization?

Imagine the feed has 1,000 posts.

Without virtualization:

```text
DOM:
Post 1
Post 2
Post 3
...
Post 1000
```

With virtualization:

```text
DOM:
Post 45
Post 46
Post 47
Post 48
Post 49
```

Only the visible range and a small buffer are rendered.

**Trade-off:** Virtualization complicates dynamic-height posts, scroll restoration, focus management and media playback. Use a virtualization strategy that supports variable-height content.

---

## 5.2 Deep dive 2 — Optimistic UI for likes and comments

**Problem:**

User clicks Like.

If we wait for the API response before updating the UI, the interaction feels slow.

**Approach: Optimistic updates.**

Immediately update the UI, then send the API request.

Flow:

<box border radius="lg" padding={3} gap={2}>
  <box border radius="md" padding={2} align="center">
    **User clicks Like**
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={2} align="center">
    **Update UI immediately**

    <text color="secondary" size="xs">Heart becomes red · Count increments</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box border radius="md" padding={2} align="center">
    **Send API request**
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box background="rgba(16,185,129,0.10)" radius="md" padding={2}>
        **Success**

        <text size="xs" color="secondary">Keep updated UI.</text>
      </box>
    </grid-item>
    <grid-item>
      <box background="rgba(239,68,68,0.10)" radius="md" padding={2}>
        **Failure**

        <text size="xs" color="secondary">Rollback previous state.</text>
      </box>
    </grid-item>
  </grid>
</box>

Example:

```javascript
const mutation = useMutation({
  mutationFn: toggleLike,

  onMutate: async (postId) => {
    await queryClient.cancelQueries({
      queryKey: ["feed"]
    });

    const previous = queryClient.getQueryData(
      ["feed"]
    );

    queryClient.setQueryData(
      ["feed"],
      old => updatePostLike(old, postId)
    );

    return { previous };
  },

  onError: (error, postId, context) => {
    queryClient.setQueryData(
      ["feed"],
      context.previous
    );
  },

  onSettled: () => {
    queryClient.invalidateQueries({
      queryKey: ["feed"]
    });
  }
});
```

### Important edge cases

1. User clicks Like multiple times.
2. API request fails.
3. User navigates away before the response.
4. Same post appears in multiple screens.
5. Two devices update the same post.

**How do we solve duplicate clicks?**

- Track pending mutations.
- Use an idempotent server operation.
- Use a unique idempotency key where needed.
- Prevent stale responses from overwriting newer client state.
- Reconcile with authoritative server state.

One important design decision: A `PUT /like` and `DELETE /like` API is easier to make idempotent than a generic toggle endpoint.

---

## 5.3 Deep dive 3 — Image and video optimization

Instagram is a media-heavy application. Media delivery directly affects performance and user experience.

### Image optimization

<AsyncImageGroup query={["responsive image srcset web development diagram","image lazy loading browser web performance diagram","image CDN thumbnail image optimization diagram"]} aspectRatio="5:4"/>

Techniques:

**1. Lazy loading**

```html
<img
  src="image.webp"
  loading="lazy"
  alt="Post image"
/>
```

**2. Responsive images**

```html
<img
  src="image-800.webp"
  srcset="
    image-400.webp 400w,
    image-800.webp 800w,
    image-1200.webp 1200w
  "
  sizes="(max-width: 600px) 100vw, 600px"
  alt="Post"
/>
```

**3. Modern formats**

Use WebP or AVIF where supported, with suitable fallbacks.

**4. Placeholder images**

Render a low-resolution placeholder while the full-resolution image loads.

**5. CDN caching**

Serve media from geographically distributed CDN locations.

### Video optimization

Reels introduce a different challenge.

We need:
- Adaptive bitrate streaming.
- Video preloading.
- Play/pause based on visibility.
- Avoid simultaneous playback.
- Thumbnail preview.
- Efficient buffering.

Use HLS or DASH where supported.

**Key idea:** Don't preload every video in the feed. Preload the currently visible video and potentially the next video.

### Video player behavior

```javascript
const observer = new IntersectionObserver(
  entries => {
    entries.forEach(entry => {
      const video = entry.target;

      if (entry.isIntersecting) {
        video.play();
      } else {
        video.pause();
      }
    });
  },
  {
    threshold: 0.75
  }
);
```

In production, coordinate players through a shared visibility manager so that only the intended video plays.

---

## 5.4 Deep dive 4 — Upload reliability

**Problem:**

A user uploads a large video over an unstable mobile connection.

What happens if:
- Network disconnects?
- Upload fails at 90%?
- User refreshes?
- Signed URL expires?
- User uploads the same file twice?

**Solution:**

Implement a resumable upload manager.

<box border radius="lg" padding={3} gap={2}>
  **Upload state machine**
  <grid columns={2} gap={2}>
    {#each [{name:"Selected",desc:"File selected"},{name:"Uploading",desc:"Transfer in progress"},{name:"Paused",desc:"Network unavailable"},{name:"Processing",desc:"Server processes media"},{name:"Published",desc:"Post available"},{name:"Failed",desc:"Retry or report error"}] as item}
      <grid-item>
        <box border radius="md" padding={2}>
          **{item.name}**
          <text color="secondary" size="xs">{item.desc}</text>
        </box>
      </grid-item>
    {/each}
  </grid>
</box>

Implementation:

1. Split large media into chunks.
2. Upload chunks independently.
3. Track completed chunks.
4. Retry failed chunks.
5. Persist upload metadata in IndexedDB.
6. Resume after reconnect or refresh.
7. Complete upload after all chunks arrive.

Example client state:

```javascript
{
  uploadId: "upload-123",
  fileName: "video.mp4",
  uploadedChunks: [1, 2, 3],
  totalChunks: 10,
  status: "uploading"
}
```

**Trade-off:** Resumable uploads add complexity, but greatly improve reliability for large media files and unstable networks.

---

## 5.5 Deep dive 5 — Stories and Reels preloading

Stories and Reels need an extremely smooth consumption experience.

### Stories

When a user opens a story, we should:
- Load the current story.
- Preload the next story.
- Pause when the tab becomes inactive.
- Resume or pause on visibility changes.
- Track views.
- Handle expired stories.

### Reels

For Reels:
- Use an IntersectionObserver.
- Play only the active video.
- Preload the next video.
- Pause off-screen videos.
- Adapt video quality based on network conditions.

<AsyncImage query="Instagram stories horizontal tray and full screen story viewer UI screenshot" aspectRatio="16:9" width="100%" fit="contain"/>

**Trade-off:** Preloading improves perceived speed but consumes memory, bandwidth and battery. Use a small rolling preload window.

---

# 6. Additional senior-level considerations

These are topics you can discuss if the interviewer goes deeper.

## 6.1 Caching strategy

Different resources require different caching strategies.

| Resource | Strategy |
|---|---|
| Profile pictures | Long-lived CDN cache |
| Post images | CDN cache |
| Feed API | Query cache with revalidation |
| User profile | Stale-while-revalidate |
| Stories | Short-lived cache |
| Auth token | Secure cookie/session strategy |

For browser caching, use appropriate cache headers, ETags and content hashes.

## 6.2 Offline support

What if the user loses internet connectivity?

We can:
- Show previously cached feed posts.
- Allow users to view already downloaded media.
- Queue supported interactions.
- Display pending states.
- Sync when connectivity returns.

Example:

```javascript
{
  action: "LIKE",
  postId: "p1",
  status: "pending",
  createdAt: Date.now()
}
```

Do not blindly queue every action. For example, a comment or post may become invalid if the underlying resource is deleted or permissions change.

## 6.3 Security

Important frontend security considerations:

- Store session credentials securely; prefer HttpOnly, Secure, SameSite cookies where appropriate.
- Never trust client-side authorization.
- Validate file type and size on both client and server.
- Protect against XSS.
- Implement CSRF protection when using cookie-based authentication.
- Sanitize user-generated content.
- Use signed URLs for private media.
- Apply rate limits on sensitive actions.

## 6.4 Accessibility

Instagram should support:

- Keyboard navigation.
- Screen readers.
- Image alt text.
- Accessible buttons.
- Proper focus management in modals.
- Captions for videos.
- Reduced-motion preferences.

## 6.5 Responsive design

<AsyncImageGroup query={["Instagram mobile home feed UI","Instagram desktop web feed UI","Instagram tablet responsive social media layout"]} aspectRatio="5:4"/>

Use responsive breakpoints.

| Screen | Layout |
|---|---|
| Mobile | Bottom navigation, single feed column |
| Tablet | Collapsible sidebar |
| Desktop | Sidebar + feed + suggestions |

Use CSS Grid and Flexbox rather than maintaining completely separate applications.

## 6.6 Scalability and code organization

For a growing engineering team, organize around features:

```text
src/
 ├── app/
 │   ├── router/
 │   └── providers/
 │
 ├── features/
 │   ├── feed/
 │   ├── posts/
 │   ├── stories/
 │   ├── reels/
 │   ├── profile/
 │   ├── search/
 │   └── notifications/
 │
 ├── components/
 │   ├── common/
 │   └── layout/
 │
 ├── services/
 │   ├── api/
 │   ├── websocket/
 │   └── upload/
 │
 ├── store/
 ├── hooks/
 ├── utils/
 └── styles/
```

Start with a modular monolith frontend rather than immediately introducing microfrontends.

Microfrontends might become useful when multiple independent teams need separate deployment and ownership boundaries, but they add complexity in routing, shared dependencies, authentication and cross-feature communication.

---

# 7. Final High-Level Architecture

This is the diagram I would draw on the interview whiteboard after explaining the components.

<box border radius="lg" padding={3} gap={2}>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} align="center">
    **Instagram Frontend**

    <text size="xs" color="secondary">React · Responsive UI · SSR / CSR</text>
  </box>
  <box align="center">
    <icon name="arrow-down-up" color="secondary"/>
  </box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box border radius="md" padding={2} align="center">
        **Feature Modules**

        <text color="secondary" size="xs">Feed · Stories · Reels · Profile · Explore</text>
      </box>
    </grid-item>
    <grid-item>
      <box border radius="md" padding={2} align="center">
        **State Management**

        <text color="secondary" size="xs">Query Cache · Zustand · Local State</text>
      </box>
    </grid-item>
  </grid>
  <box align="center">
    <icon name="arrow-down-up" color="secondary"/>
  </box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box border radius="md" padding={2} align="center">
        **API Layer**

        <text color="secondary" size="xs">REST · GraphQL where useful</text>
      </box>
    </grid-item>
    <grid-item>
      <box border radius="md" padding={2} align="center">
        **Real-time Layer**

        <text color="secondary" size="xs">WebSocket · Notifications</text>
      </box>
    </grid-item>
  </grid>
  <box align="center">
    <icon name="arrow-down-up" color="secondary"/>
  </box>
  <box background="rgba(245,158,11,0.10)" radius="md" padding={3} align="center">
    **Backend Services**

    <text size="xs" color="secondary">Feed · User · Post · Comment · Notification · Media</text>
  </box>
  <box align="center">
    <icon name="arrow-down-up" color="secondary"/>
  </box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box border radius="md" padding={2} align="center">
        **Database / Cache**

        <text color="secondary" size="xs">Posts · Users · Redis</text>
      </box>
    </grid-item>
    <grid-item>
      <box border radius="md" padding={2} align="center">
        **Object Storage / CDN**

        <text color="secondary" size="xs">Images · Videos · Thumbnails</text>
      </box>
    </grid-item>
  </grid>
</box>

---

# 8. Interviewer follow-up questions

These are the questions I would prepare after presenting the architecture.

| Interviewer question | What you should explain |
|---|---|
| How do you implement infinite scrolling? | Cursor pagination + IntersectionObserver + virtualization |
| How do you avoid duplicate API calls? | Query cache, request deduplication |
| How do you implement optimistic likes? | Cache update + rollback + reconciliation |
| How do you upload large videos? | Signed URLs + multipart/resumable upload |
| How do you optimize the feed? | Lazy loading + virtualization + CDN |
| How do you preload Reels? | Visibility tracking + rolling preload |
| How do you handle offline mode? | IndexedDB + mutation queue |
| How do you synchronize likes across tabs? | Server reconciliation + BroadcastChannel if needed |
| How do you handle millions of users? | CDN + backend pagination + scalable APIs |
| How do you prevent stale feed data? | Cache invalidation + background refetch |
| How do you handle a failed WebSocket? | Reconnection + missed-event synchronization |
| Would you use microfrontends? | Team boundaries versus added complexity |

---

# 9. 45-second interview closing statement

You can use this as your final summary:

"I would design Instagram using a modular, feature-based frontend architecture with React. The application would have independent modules for the feed, stories, reels, profiles, search and notifications.

For rendering, I would use a hybrid approach, leveraging server rendering where initial content and discoverability matter, and client rendering for highly interactive experiences.

For state management, I would separate server state, global client state and local UI state. The feed would use cursor-based pagination, infinite scrolling and virtualization.

For media uploads, I would use signed URLs and direct-to-object-storage uploads, supported by resumable uploads and background media processing. Media delivery would use a CDN.

For user interactions, I would implement optimistic updates with rollback and reconciliation. I would also optimize images and videos through lazy loading, responsive assets, adaptive streaming and preloading.

Finally, I would focus on reliability, accessibility, security, responsive design and performance monitoring to ensure a smooth experience at scale."

---

# 10. What to prioritize in the actual interview

<box border radius="lg" padding={3} gap={3}>
  <title size="lg">Your interview preparation checklist</title>
  {@body const tasks = [{name:"Requirements and user journeys",time:"5 min"},{name:"High-level frontend architecture",time:"4 min"},{name:"Component architecture and rendering",time:"4 min"},{name:"State management",time:"4 min"},{name:"Data model and APIs",time:"13 min"},{name:"Infinite scrolling and feed performance",time:"4 min"},{name:"Optimistic UI and media uploads",time:"5 min"},{name:"Performance, security and closing",time:"6 min"}]}
  {@body const [done,setDone] = DIL.useState([])}
  <row align="center" justify="between">
    **Practice progress**
    <title size="lg" color="success" tabularNums>{done.length}/{tasks.length}</title>
  </row>
  <box background="surface-tertiary" height="7px" radius="full" clip>
    <box background="#16A34A" height="7px" radius="full" width={`${done.length/tasks.length*100}%`}/>
  </box>
  {#each tasks as task,i}
    <row align="center" gap={2}>
      <checkbox checked={done.includes(i)} onChange={v=>setDone(old=>v?[...old,i]:old.filter(x=>x!==i))}/>
      <box flex="1">
        <text weight="medium" lineThrough={done.includes(i)}>{task.name}</text>
      </box>
      <text color="secondary" size="xs" tabularNums>{task.time}</text>
    </row>
  {/each}
</box>

**My recommendation:** In an actual interview, don't spend equal time on every feature. Spend the most time on the feed architecture, state synchronization, infinite scrolling, optimistic updates and media delivery. These are the areas where you can demonstrate real frontend engineering depth.

The next useful exercise is a mock Instagram frontend system design interview: I can act as the interviewer, ask one question at a time, challenge your architectural decisions and evaluate your answers using RADIO.

---
