# News Feed — Frontend System Design Using RADIO Framework

## Problem statement

Design a Facebook/LinkedIn-style news feed frontend where users can:
- View posts from followed users
- Create posts
- Like and comment
- Scroll through a long feed
- Receive real-time updates

Goal: build a frontend that is responsive, scalable, and reliable while preserving a smooth reading experience.

---

## Interview roadmap — RADIO

| Section | Topic | Time |
|---|---|---:|
| R | Requirements | 5 min |
| A | Architecture | 10 min |
| D | Data Model | 5 min |
| I | Interfaces / APIs | 7 min |
| O | Optimizations | 13 min |
| Closing | Recap | 5 min |

---

# R — Requirements

## Functional requirements
- View feed
- Create posts
- Like/unlike
- Comment
- Infinite scroll / load more
- Feed refresh
- Real-time new-post notifications
- Share/save (optional)

## Non-functional requirements
- Fast initial feed rendering
- Smooth scrolling
- Graceful failure handling
- Prevent duplicate likes/comments
- Support large feeds and media
- Accessible interactions

## Scope assumptions
- User is authenticated
- Backend handles ranking/personalization
- Frontend handles rendering, caching, optimistic interactions, and pagination

---

# A — Architecture

## High-level architecture

```mermaid
flowchart LR
    U[User]

    subgraph FRONTEND[Frontend Layers]
      SSR[SSR / App Shell\ninitial feed payload]
      V[View Layer\nfeed + composer + post cards]
      S[State Layer\nfeed cache + UI state + optimistic state]
      D[Data Access Layer\nAPI client + pagination manager]
      R[Realtime Layer\nWebSocket / SSE]
    end

    subgraph SERVICES[Backend Services]
      API[Backend APIs\nfeed + post + comment + interactions]
      PUSH[Realtime Events]
      CDN[CDN / Media]
    end

    U -->|open feed| SSR
    SSR -->|HTML + initial posts| V
    V <--> |render + interactions| S
    S <--> |fetch next page / mutate| D
    D --> API
    R -->|new post / activity signal| S
    API --> CDN
    CDN -->|media delivery| V
    PUSH --> R
```

## Core components

```text
App
├── Header
├── NewsFeedPage
│   ├── LeftSidebar
│   ├── FeedContainer
│   │   ├── PostComposer
│   │   ├── FeedFilter
│   │   └── FeedList
│   │       └── PostCard
│   │           ├── PostHeader
│   │           ├── PostContent
│   │           ├── MediaGallery
│   │           ├── PostActions
│   │           └── CommentSection
│   └── RightSidebar
```

## State separation

| State type | Tool |
|---|---|
| Server state | TanStack Query |
| Global client state | Zustand / Redux |
| Local UI state | `useState` / `useReducer` |

## Pagination choice

Choose **cursor-based pagination** for changing feeds.

Why:
- more stable than offset for live content
- reduces skip/duplicate problems
- better fit for continuous scrolling

---

# D — Data Model

## Post model

```ts
interface Post {
  id: string;
  author: {
    id: string;
    name: string;
    avatar: string;
  };
  content: {
    text: string;
    media: Array<{ id: string; type: "image" | "video"; url: string }>;
  };
  createdAt: string;
  statistics: {
    likes: number;
    comments: number;
    shares: number;
  };
  viewerState: {
    isLiked: boolean;
    isSaved: boolean;
  };
}
```

## Comment model

```ts
interface Comment {
  id: string;
  postId: string;
  content: string;
  createdAt: string;
}
```

## Important modeling decision

Separate shared post content from viewer-specific state like `isLiked`.

---

# I — Interfaces / APIs

## Core APIs

| Operation | Method | Endpoint |
|---|---|---|
| Fetch feed | GET | `/api/feed` |
| Create post | POST | `/api/posts` |
| Get post | GET | `/api/posts/:id` |
| Like post | PUT | `/api/posts/:id/like` |
| Unlike post | DELETE | `/api/posts/:id/like` |
| Fetch comments | GET | `/api/posts/:id/comments` |
| Create comment | POST | `/api/posts/:id/comments` |

## Feed request

```http
GET /api/feed?limit=10&cursor=abc
```

## Realtime event idea

```json
{
  "type": "NEW_POST",
  "postId": "post_789",
  "createdAt": "2026-12-26T11:00:00Z"
}
```

Important rule:
- do not automatically inject new posts at the top while the user is reading
- show a “New posts available” banner instead

---

# O — Optimizations and Deep Dives

## 1. Infinite scrolling
- IntersectionObserver with bottom sentinel
- guard against duplicate fetches
- prefetch next page slightly early

## 2. Feed rendering
- optional virtualization for large feeds
- lazy-load heavy media
- avoid rerendering unrelated posts

## 3. Optimistic interactions
- optimistic like/comment UI
- rollback on error
- reconcile with server state

## 4. Caching
- cache feed pages in query cache
- preserve feed when navigating away and back

## 5. Media performance
- responsive images
- CDN delivery
- avoid autoplaying too much video

---

# Hero topic — Scroll-position preservation

If I choose one hero topic for a News Feed interview, I would choose **scroll-position preservation**.

This is one of the most realistic and senior-level feed topics because users constantly navigate between:
- feed and post detail
- feed and profile
- feed and modals
- older content and new incoming content

If scroll restoration is poor, the feed feels unstable and frustrating even if the API and UI are otherwise correct.

### Core problem

A user scrolls deep into the feed, opens a post, then navigates back.

Bad outcome:
- the feed reloads from the top
- previously loaded pages are lost
- the user must scroll again

This destroys continuity and makes the app feel low quality.

### Key principle

> In a feed product, preserving reading context is often more important than forcing the newest content immediately.

### What needs to be preserved

- loaded feed pages
- active filter/tab
- scroll position
- if virtualized: visual anchor item and offset

### Recommended approach

#### 1. Keep feed pages cached
Use a query cache so going back does not mean refetching from scratch.

#### 2. Save position on navigation away
Store either:
- raw `scrollY` for simple non-virtualized feeds, or
- visible anchor post ID + offset for virtualized feeds

#### 3. Restore after layout is ready
Do not restore too early before the DOM or virtualized list has enough content.

#### 4. Preserve new posts separately
If new posts arrive while the user is away or deep in the feed:
- buffer them
- show “N new posts”
- let the user choose when to refresh

### Example strategy

```ts
type FeedViewState = {
  filter: string;
  scrollY?: number;
  anchorPostId?: string;
  anchorOffset?: number;
};
```

### Virtualized feed note

In virtualized feeds, raw pixel scroll alone may not be enough.

A better approach is restoring based on:
- first visible post ID
- offset relative to that post

This is more stable when content heights vary.

### Failure scenarios to mention
- images load late and shift content
- new posts arrive above current reading position
- feed items are deleted/hidden
- filter changes make previous position invalid

### Trade-off framing

Strictly auto-refreshing the feed with new content is tempting, but it can disrupt the user’s reading position. I would prioritize context preservation and user-controlled refresh.

### Strong interview summary

> For a news feed, preserving user context is a core UX requirement. I would cache feed pages, store scroll or anchor state when navigating away, restore it after layout is ready, and separate newly arriving content from the current reading position. That lets the feed feel stable even while content is changing underneath it.

---

# Final architecture decisions

| Concern | Decision |
|---|---|
| Rendering | SSR + CSR |
| Server state | TanStack Query |
| Pagination | Cursor-based |
| Infinite scroll | IntersectionObserver |
| Large feeds | Virtualization if needed |
| Realtime | Banner-driven refresh |
| Interactions | Optimistic with rollback |

---

# Closing statement

> I would design the news feed as a modular React application with cursor-based pagination, efficient caching, optimistic interactions, and optional virtualization for long feeds. The most important deep dive is scroll-position preservation, because feed products are fundamentally reading experiences, and preserving reading context is what makes the interface feel trustworthy and polished.
