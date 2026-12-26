---
title: "News Feed Design Interview"
id: 6b2f8574-720c-83ee-9f94-77fdf1e0c9c4
created_at: 2026-12-26T09:14:28.847139+00:00
updated_at: 2026-12-26T09:15:35.768834+00:00
model: auto
exported_at: 2026-12-26T11:26:10.917546+00:00
---

# News Feed Design Interview

**Model:** `auto` | **Date:** 2026-12-26 09:14:28 UTC

---

### 🧑 User • *09:14:38*

news feed Frontend system design with RADIO framework interview style

---

### 🤖 Assistant (`gpt-6`) • *09:14:40*

---

### 🤖 Assistant (`gpt-6`) • *09:14:44*

---

### 🤖 Assistant (`gpt-6`) • *09:14:44*

---

### 🤖 Assistant (`gpt-6`) • *09:14:44*

---

### 🤖 Assistant (`gpt-6`) • *09:14:44*

# News Feed – Frontend System Design Using RADIO Framework

<badge color="success">Frontend System Design Interview</badge> <badge color="info">45-minute interview</badge> <badge>Senior Frontend Engineer</badge>

We will design a **Facebook / LinkedIn-style News Feed** where users can view posts from people they follow, like and comment on posts, create posts, and receive real-time updates.

The focus is on frontend architecture, component design, state management, APIs, performance, scalability, and reliability.

<AsyncImageGroup query={["Facebook desktop news feed interface posts sidebar UI","LinkedIn home feed desktop interface posts UI","social media mobile news feed interface post comments likes"]} aspectRatio="5:4" layout="bento-four"/>

## Interview roadmap – RADIO

| Section | Topic | Time |
|---|---|---:|
| R | Requirements | 5 min |
| A | Architecture | 10 min |
| D | Data Model | 5 min |
| I | Interface / APIs | 7 min |
| O | Optimizations | 13 min |
| | Closing | 5 min |

**Opening statement (say this in the interview):**

"I'll first clarify the functional and non-functional requirements, then design the frontend architecture, define the data models and API contracts, and finally discuss performance, reliability, and scalability."

---

# R – Requirements

## 1. Functional requirements

First, identify what the user can do.

| Feature | Description | Priority |
|---|---|---|
| View feed | Display posts from followed users | P0 |
| Create post | Text, images, videos | P0 |
| Like / Unlike | Interact with posts | P0 |
| Comment | Add and view comments | P0 |
| Pagination | Load more posts while scrolling | P0 |
| Infinite scroll | Automatically fetch more posts | P0 |
| Feed refresh | Fetch latest posts | P1 |
| Real-time updates | Notify about new posts | P1 |
| Share post | Share someone else's post | P1 |
| Save post | Bookmark posts | P1 |
| Search | Search users and posts | P2 |

## 2. Non-functional requirements

These are especially important in frontend interviews.

**Performance**
- Initial feed should render quickly.
- Scrolling should remain smooth.
- Images and videos should load progressively.
- Avoid unnecessary component re-renders.

**Reliability**
- Handle API failures.
- Preserve feed state during navigation.
- Prevent duplicate likes and comments.
- Recover from network interruptions.

**Scalability**
- Support thousands of posts.
- Handle large media files.
- Avoid rendering the entire feed simultaneously.

**Accessibility**
- Keyboard navigation.
- Screen reader support.
- Accessible buttons and dialogs.

## 3. Scope and assumptions

For this interview, let's assume:

- The user is authenticated.
- Feed contains posts from followed users and recommended content.
- Backend handles feed ranking and personalization.
- Frontend handles rendering, pagination, interactions, caching, and optimistic updates.
- We support desktop and mobile responsive layouts.

**Critical user journey:**

<box border radius="lg" padding={3} gap={2}>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} align="center">
    **Open News Feed**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} align="center">
    **Fetch Initial Posts**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} align="center">
    **Render Feed**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <grid columns={2} gap={2}>
    <grid-item>
      <box background="rgba(16,185,129,0.10)" radius="md" padding={2} align="center">
        Like / Comment
      </box>
    </grid-item>
    <grid-item>
      <box background="rgba(16,185,129,0.10)" radius="md" padding={2} align="center">
        Scroll / Load More
      </box>
    </grid-item>
  </grid>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} align="center">
    **Update Feed State**
  </box>
</box>

---

# A – Architecture

This is the most important section. Start with the high-level architecture before explaining individual components.

## 1. High-level architecture

<AsyncImage query="frontend system architecture diagram social media news feed browser SSR view layer client state API backend CDN architecture" aspectRatio="16:9" width="100%" fit="contain"/>

The architecture:

```text
                 USER
                   |
                   v
             Browser / App
                   |
          CDN / Static Assets
                   |
                   v
             SSR Server
                   |
                   v
              View Layer
                   |
       +-----------+-----------+
       |                       |
       v                       v
   Feed Page              Post Composer
       |
       v
   Client Store
 (Feed / User State)
       |
       v
  Data Access Layer
 (API Client / Query Cache)
       |
       v
    Backend APIs
       |
   +---+------------------+
   |          |           |
   v          v           v
Feed       Post        Interaction
Service    Service      Service
   |          |           |
   +----------+-----------+
              |
          Database
              |
         Media Storage
              |
             CDN
```

Additional infrastructure:

- WebSocket or Server-Sent Events for new-post notifications.
- CDN for images and videos.
- Backend feed ranking service for personalized feed ordering.

### Explain each layer

**1. Browser / App**

Responsible for:
- Rendering the feed.
- User interactions.
- Scroll handling.
- Responsive layouts.

**2. SSR Server**

Responsible for:
- Rendering initial feed HTML.
- Improving first content visibility.
- SEO for public posts and shareable pages.
- Sending initial data to the browser when available.

Authenticated personalized feeds can also use client-side fetching when SSR is not appropriate.

**3. View Layer**

Contains reusable components:

- FeedContainer
- PostCard
- PostHeader
- PostContent
- PostActions
- CommentSection
- PostComposer

**4. Client Store**

Stores client-side application state:

- Current user.
- Feed pagination state.
- UI state.
- Optimistic interaction state.

**5. Data Access Layer**

Responsible for:

- API requests.
- Query caching.
- Request cancellation.
- Retry mechanisms.
- Response normalization.

**6. Backend APIs**

Responsible for:
- Feed generation.
- Post creation.
- Like and comment persistence.
- Ranking and personalization.
- Authentication and authorization.

**Interview point:** Backend owns the source of truth for posts, likes, comments, and feed ranking. Frontend maintains a responsive local representation.

## 2. Component architecture

This is how I would structure the React application.

```text
App
 |
 +-- Header
 |    +-- Logo
 |    +-- SearchBar
 |    +-- Navigation
 |    +-- NotificationButton
 |
 +-- NewsFeedPage
      |
      +-- LeftSidebar
      |    +-- UserProfile
      |    +-- NavigationLinks
      |
      +-- FeedContainer
      |    |
      |    +-- PostComposer
      |    |
      |    +-- FeedFilter
      |    |
      |    +-- FeedList
      |         |
      |         +-- PostCard
      |              |
      |              +-- PostHeader
      |              +-- PostContent
      |              +-- MediaGallery
      |              +-- PostStatistics
      |              +-- PostActions
      |              +-- CommentSection
      |
      +-- RightSidebar
           +-- SuggestedUsers
           +-- TrendingTopics
```

### Important component responsibilities

| Component | Responsibility |
|---|---|
| FeedContainer | Feed fetching and pagination |
| FeedList | Render post collection |
| PostCard | Display individual post |
| PostActions | Like, comment, share |
| PostComposer | Create new post |
| CommentSection | Display and submit comments |
| MediaGallery | Lazy-load images/videos |

**Component design principle:**

Keep PostCard relatively independent. It should receive post data and callbacks through props or consume a shared query cache.

Avoid putting the entire feed's logic inside one large component.

## 3. State management

A common interview question is:

**What state management approach would you use?**

I would divide state into three categories.

<box border radius="lg" gap={3} padding={3}>
  **Server state**

  <badge color="success">TanStack Query / React Query</badge>

  - Feed posts
  - Comments
  - Like counts
  - User profiles
  - Pagination data

  <divider color="subtle"/>
  **Global client state**

  <badge color="info">Redux / Zustand</badge>

  - Authenticated user
  - User preferences
  - Global notifications
  - Application-level UI state

  <divider color="subtle"/>
  **Local component state**

  <badge>useState / useReducer</badge>

  - Comment input
  - Dropdown visibility
  - Modal visibility
  - Expanded post content
</box>

Why separate these?

Because server state and UI state have different lifecycles.

For example, feed posts need caching, refetching, synchronization, and invalidation. A comment input only needs local component state.

### Example state structure

```javascript
{
  feed: {
    pages: [],
    nextCursor: null,
    hasMore: true,
    isFetching: false
  },

  user: {
    id: "user_123",
    name: "John"
  },

  ui: {
    activeModal: null,
    selectedFilter: "for-you"
  }
}
```

In production, I would keep the actual feed response in a server-state query cache rather than duplicating all of it in Redux.

## 4. Feed loading and pagination

This is one of the most important deep dives.

There are two common approaches:

| Offset pagination | Cursor pagination |
|---|---|
| page=1, page=2 | cursor=abc |
| Can skip or duplicate items when data changes | More stable with changing feeds |
| Suitable for static datasets | Better for continuously changing feeds |

**I would choose cursor-based pagination.**

Example:

```http
GET /api/feed?limit=10
```

Response:

```json
{
  "posts": [
    {
      "id": "p101",
      "content": "Hello world",
      "createdAt": "2026-12-26T10:00:00Z"
    }
  ],
  "nextCursor": "cursor_abc",
  "hasMore": true
}
```

Next request:

```http
GET /api/feed?limit=10&cursor=cursor_abc
```

### How does infinite scrolling work?

Use `IntersectionObserver`.

Instead of listening to scroll events continuously, observe a sentinel element at the bottom of the feed.

<AsyncImage query="infinite scroll intersection observer sentinel element frontend diagram" aspectRatio="16:9" width="100%" fit="contain"/>

```javascript
const observer = new IntersectionObserver(
  (entries) => {
    if (
      entries[0].isIntersecting &&
      hasMore &&
      !isFetching
    ) {
      fetchNextPage();
    }
  },
  {
    root: null,
    rootMargin: "300px",
    threshold: 0
  }
);
```

Why `rootMargin: 300px`?

We start fetching before the user reaches the bottom. This reduces the perception of loading delays.

We also need to:
- Disconnect the observer when the component unmounts.
- Prevent duplicate requests.
- Deduplicate posts using post IDs.
- Stop fetching when `hasMore` is false.

---

# D – Data Model

Define the frontend entities before designing API contracts.

## 1. Post model

```javascript
const post = {
  id: "post_123",

  author: {
    id: "user_1",
    name: "John",
    avatar: "/avatar.jpg"
  },

  content: {
    text: "Learning frontend system design",
    media: [
      {
        id: "media_1",
        type: "image",
        url: "/image.jpg"
      }
    ]
  },

  createdAt: "2026-12-26T10:00:00Z",

  statistics: {
    likes: 120,
    comments: 20,
    shares: 5
  },

  viewerState: {
    isLiked: false,
    isSaved: false
  }
};
```

## 2. Comment model

```javascript
const comment = {
  id: "comment_123",
  postId: "post_123",

  author: {
    id: "user_2",
    name: "Alex"
  },

  content: "Great post!",

  createdAt: "2026-12-26T10:30:00Z",

  likesCount: 2
};
```

## 3. Feed response model

```javascript
const feedResponse = {
  posts: [post1, post2, post3],

  pagination: {
    nextCursor: "cursor_abc",
    hasMore: true
  }
};
```

### Important data modeling decision

Separate post data from viewer-specific information.

For example:

```javascript
{
  id: "post_123",
  content: "Hello",
  statistics: {
    likes: 120
  },
  viewerState: {
    isLiked: true
  }
}
```

Why?

The same post can be displayed to different users, but `isLiked` may differ.

This distinction helps when implementing caching and personalized feeds.

---

# I – Interface / APIs

Now define the contracts between frontend and backend.

## 1. API design

| Operation | Method | Endpoint |
|---|---|---|
| Fetch feed | GET | `/api/feed` |
| Create post | POST | `/api/posts` |
| Get post | GET | `/api/posts/:id` |
| Like post | PUT | `/api/posts/:id/like` |
| Unlike post | DELETE | `/api/posts/:id/like` |
| Fetch comments | GET | `/api/posts/:id/comments` |
| Create comment | POST | `/api/posts/:id/comments` |
| Share post | POST | `/api/posts/:id/share` |
| Save post | PUT | `/api/posts/:id/save` |

## 2. Create post

```http
POST /api/posts
Content-Type: application/json
```

Request:

```json
{
  "content": "My new post",
  "mediaIds": ["media_123"]
}
```

Response:

```json
{
  "id": "post_456",
  "content": "My new post",
  "createdAt": "2026-12-26T10:30:00Z"
}
```

For media uploads, I would use a separate upload flow:

1. Request a signed upload URL.
2. Upload media directly to object storage.
3. Receive the media ID.
4. Create the post referencing that media ID.

This avoids sending large media files through the application backend.

## 3. Like / Unlike API

```http
PUT /api/posts/post_123/like
```

Unlike:

```http
DELETE /api/posts/post_123/like
```

Prefer idempotent operations rather than a generic toggle endpoint.

Why?

If a request is retried due to network issues, we don't want a repeated like operation to accidentally undo the like.

## 4. Comments API

Fetch:

```http
GET /api/posts/post_123/comments?cursor=abc
```

Create:

```http
POST /api/posts/post_123/comments
```

Request:

```json
{
  "content": "Great post!"
}
```

## 5. Real-time updates

For notifications about new posts, we can use WebSockets or Server-Sent Events.

Example event:

```json
{
  "type": "NEW_POST",
  "postId": "post_789",
  "createdAt": "2026-12-26T11:00:00Z"
}
```

When this event arrives:

- Increment a new-post indicator.
- Show a "New posts available" banner.
- Fetch new feed items when the user chooses to refresh.

**Important:** I would not automatically insert new posts at the top while the user is reading. This can shift content and disrupt their scroll position.

---

# O – Optimizations

This section differentiates a mid-level answer from a senior-level frontend system design answer.

## 1. Infinite scrolling and virtualization

Problem:

Suppose the user has scrolled through 500 posts.

Rendering all 500 DOM elements can increase memory consumption and affect scrolling performance.

Solution: Virtualization.

Libraries:
- TanStack Virtual
- react-window

<AsyncImage query="virtualized list rendering viewport visible items frontend diagram" aspectRatio="16:9" width="100%" fit="contain"/>

Instead of rendering all posts, render only:

- Currently visible posts.
- A small buffer above.
- A small buffer below.

Example:

```text
Total posts: 500

DOM:
  Post 1-20       Not rendered
  Post 21-25      Buffer
  Post 26-35      Visible
  Post 36-40      Buffer
  Post 41-500     Not rendered
```

**Trade-off:** Dynamic-height posts, image loading, and preserving scroll position require careful handling.

## 2. Image optimization

News feeds are media-heavy.

Strategies:

- Lazy loading.
- Responsive image sizes.
- WebP / AVIF.
- CDN delivery.
- Image compression.
- Blur placeholders.
- Fixed aspect ratios to avoid layout shifts.

Example:

```jsx
<img
  src={imageUrl}
  loading="lazy"
  decoding="async"
  width="600"
  height="400"
  alt="Post image"
/>
```

For the first visible content, prioritize loading rather than lazily loading everything.

## 3. Optimistic UI updates

This is a particularly important interview deep dive.

Problem:

When a user clicks Like, waiting for the server response before changing the UI creates a slow experience.

Solution: Optimistic updates.

<box border radius="lg" padding={3} gap={2}>
  **Like interaction lifecycle**
  <list connector="solid" marker="number" gap={2}>
    <list-item>
      **User clicks Like**

      Immediately update the UI.
    </list-item>
    <list-item>
      **Update local cache**

      `isLiked = true`, `likesCount = likesCount + 1`.
    </list-item>
    <list-item>
      **Send API request**

      `PUT /api/posts/:id/like`
    </list-item>
    <list-item>
      **API success**

      Keep the optimistic state and reconcile with server data.
    </list-item>
    <list-item>
      **API failure**

      Roll back the previous state and show an error.
    </list-item>
  </list>
</box>

Example:

```javascript
async function likePost(postId) {
  const previous = getPost(postId);

  updatePost(postId, {
    isLiked: true,
    likesCount: previous.likesCount + 1
  });

  try {
    await api.put(`/posts/${postId}/like`);
  } catch (error) {
    updatePost(postId, previous);
  }
}
```

In production, also handle:
- Rapid repeated clicks.
- Multiple mutations on the same post.
- Out-of-order API responses.
- Reconciliation with authoritative server counts.

For a production implementation, use a mutation layer with cancellation, rollback snapshots, and proper concurrency handling.

## 4. Feed caching

Use TanStack Query.

Example:

```javascript
useInfiniteQuery({
  queryKey: ["feed", selectedFilter],

  queryFn: ({ pageParam }) =>
    fetchFeed(pageParam),

  initialPageParam: null,

  getNextPageParam: (lastPage) =>
    lastPage.pagination.nextCursor
});
```

Benefits:
- Cache previously fetched pages.
- Reduce unnecessary API requests.
- Refetch stale data.
- Support background updates.
- Simplify loading and error states.

## 5. Code splitting

Avoid loading every feature on initial page load.

For example:

```javascript
const CommentModal = lazy(
  () => import("./CommentModal")
);

const ShareModal = lazy(
  () => import("./ShareModal")
);
```

Load heavier features only when required.

## 6. Network optimization

- Debounce search requests.
- Abort outdated requests with AbortController.
- Batch requests where appropriate.
- Retry transient failures with exponential backoff.
- Use request deduplication.
- Avoid unnecessary polling.

## 7. Reliability and edge cases

| Scenario | Solution |
|---|---|
| API failure | Error state and retry |
| Empty feed | Empty state with suggestions |
| Duplicate posts | Deduplicate by ID |
| User clicks Like repeatedly | Disable or serialize conflicting mutations |
| Network offline | Preserve cached feed and show offline state |
| New posts arrive | Show refresh banner |
| Image fails | Fallback image |
| Session expires | Redirect to authentication |
| User deletes a post | Remove or invalidate cached entry |
| Infinite scroll fires repeatedly | Guard with `isFetchingNextPage` |

## 8. Accessibility

- Use semantic buttons for actions.
- Provide accessible labels for Like and Comment.
- Support keyboard navigation.
- Manage focus when opening modals.
- Announce newly loaded content appropriately.
- Respect reduced-motion preferences.

## 9. Security

Frontend security considerations:

- Never trust client-side permissions.
- Enforce authorization on the backend.
- Sanitize user-generated content.
- Prevent XSS.
- Use secure authentication cookies where appropriate.
- Validate uploaded media.
- Avoid exposing private post data in public caches.

---

# Important interview deep dives

These are the areas where interviewers are likely to ask follow-up questions.

## Deep dive 1: How do you prevent duplicate posts during pagination?

**Problem:** The feed changes while the user is scrolling. New posts can cause duplicates or missing items.

**Approach:** Cursor-based pagination with stable server-side ordering.

**Implementation:**

- Use a stable cursor based on the feed's ordering.
- Deduplicate posts using unique IDs.
- Append only unseen posts.
- Keep a separate buffer for newly arriving posts.

**Trade-off:** Cursor pagination provides better consistency than offset pagination, but does not automatically guarantee a frozen snapshot. Stronger consistency may require snapshot/version information from the backend.

## Deep dive 2: How do you preserve scroll position?

**Problem:** User opens a post, navigates to its details, and returns. The feed starts from the top.

**Approach:**

Preserve:
- Scroll position.
- Loaded feed pages.
- Selected filter.
- Previously fetched data.

**Implementation:**

1. Cache feed pages in the query cache.
2. Store scroll position when navigating away.
3. Restore the cached feed.
4. Restore scroll position after the DOM is ready.

For virtualized lists, restore using the first visible item's ID and its offset rather than relying exclusively on raw `scrollY`.

## Deep dive 3: How do you handle real-time posts without disrupting the user?

**Problem:** New posts arrive while someone is reading an existing post.

**Approach:**

Don't immediately insert posts into the current feed.

Instead:

1. Receive a WebSocket event.
2. Increment a pending-post counter.
3. Display "5 new posts".
4. When clicked, fetch the latest feed.
5. Merge new posts without duplicating existing posts.
6. Preserve the current reading position.

## Deep dive 4: How do you handle concurrent likes?

**Problem:** User rapidly clicks Like and Unlike, and responses arrive out of order.

**Approach:**

- Maintain the latest desired state.
- Serialize or coordinate mutations per post.
- Use idempotent backend operations.
- Reconcile with the server response.
- Roll back only the failed mutation without overwriting newer user intent.

## Deep dive 5: How would you handle video posts?

- Lazy-load video players.
- Use poster images.
- Use adaptive bitrate streaming.
- Avoid autoplaying multiple videos.
- Pause videos outside the viewport.
- Release resources when cards unmount.

---

# Final architecture decisions

| Concern | Decision |
|---|---|
| Rendering | SSR + CSR |
| UI framework | React |
| Server state | TanStack Query |
| Global state | Zustand / Redux |
| Local state | useState / useReducer |
| Pagination | Cursor-based |
| Infinite scroll | IntersectionObserver |
| Large feeds | Virtualization |
| Optimistic interactions | Query cache mutations |
| Real-time updates | WebSocket / SSE |
| Media | CDN + lazy loading |
| Uploads | Signed URLs |
| Routing | React Router |
| Monitoring | Web Vitals + error tracking |

# 5-minute closing – Interview summary

You can conclude with this:

"My design uses a modular, feature-based React architecture. The initial page can be server-rendered where appropriate, with client-side rendering for interactive feed features.

I separate server state, global client state, and local UI state. TanStack Query manages feed caching and cursor-based pagination, while IntersectionObserver triggers infinite scrolling.

For large feeds, I use virtualization to limit DOM nodes. For interactions such as likes and comments, I use optimistic updates with rollback and server reconciliation.

I use CDN-based media delivery, lazy loading, responsive images, and code splitting to optimize performance.

For real-time updates, I use WebSockets or SSE and show a new-post indicator without disrupting the user's current reading position.

The backend remains the source of truth for feed ranking, authorization, and persistent data, while the frontend focuses on rendering performance, interaction responsiveness, caching, and reliability."

---

## Interview self-assessment

Use this checklist to test whether you can explain the design without memorizing the answer.

{@body const questions = ["Explain the high-level architecture and responsibilities of each layer.","Why choose cursor pagination over offset pagination?","How does IntersectionObserver implement infinite scrolling?","How would you manage server state versus client state?","How does optimistic updating work, including rollback?","How would you render 1,000 posts efficiently?","How would you preserve scroll position during navigation?","How would you handle real-time updates without shifting the feed?","How would you prevent duplicate posts and race conditions?","How would you optimize images and videos?"]}
{@body const [done,setDone] = DIL.useState([])}
<box border radius="lg" padding={3} gap={3}>
  <row align="center" justify="between">
    **Practice questions**
    <badge color={done.length===questions.length?"success":"info"}>{done.length}/{questions.length} completed</badge>
  </row>
  <box background="surface-tertiary" radius="full" height="7px" clip>
    <box background="#16A34A" height="7px" radius="full" width={`${done.length/questions.length*100}%`}/>
  </box>
  {#each questions as q,i}
    <checkbox key={i} checked={done.includes(i)} onChange={v=>setDone(old=>v?[...old,i]:old.filter(x=>x!==i))}>{q}</checkbox>
  {/each}
  <button block color="secondary" variant="outline" size="md" onClick={()=>setDone([])}>Reset practice checklist</button>
</box>

**My recommendation for the interview:** Spend the most time explaining cursor pagination, optimistic updates, virtualization, and scroll-position preservation. These four topics demonstrate strong frontend system design skills beyond simply drawing React components.

---
