# Instagram Frontend System Design — RADIO Framework

## Problem statement

Design Instagram’s frontend for:
- Home feed
- Post creation
- Likes and comments
- Follow/unfollow
- Profiles
- Stories
- Reels
- Search and notifications

Goal: build a scalable, responsive, media-heavy social product with strong interaction performance and reliable upload/playback behavior.

---

## RADIO roadmap

| Section | What to cover | Time |
|---|---|---:|
| R — Requirements | Scope, journeys, requirements | 5 min |
| A — Architecture | Layers, rendering, state, media flow | 12 min |
| D — Data Model | Entities and client state | 5 min |
| I — Interfaces / APIs | Feed, posts, uploads, realtime | 8 min |
| O — Optimizations | Performance, reliability, deep dives | 15 min |

---

# R — Requirements

## Core functional requirements
- Authentication
- Home feed
- Post creation
- Like/comment/share/save
- Follow/unfollow
- Profile pages
- Stories
- Reels
- Search
- Notifications

## Priority framing

### P0
- Home feed
- Post creation
- Likes/comments
- Follow system
- Profiles

### P1
- Stories
- Reels
- Search
- Notifications

### P2
- Messaging
- Live streaming
- Shopping

## Non-functional requirements

| Requirement | Design consideration |
|---|---|
| Performance | Fast feed rendering |
| Scalability | Handle millions of users/posts |
| Responsiveness | Mobile, tablet, desktop |
| Availability | Graceful API failure handling |
| Reliability | Prevent duplicate interactions |
| Accessibility | Keyboard and screen-reader support |
| Security | Auth and safe user content |
| Offline support | Cached feed and queued actions |
| Media performance | CDN, lazy loading, adaptive streaming |

---

# A — Architecture

## High-level architecture

```mermaid
flowchart LR
    U[User]

    subgraph FRONTEND[Frontend Layers]
      SSR[SSR / App Shell\ninitial route + payload]
      V[Presentation Layer\nfeed + profile + reels + stories]
      A[Application Layer\nhooks + controllers + upload orchestration]
      S[State Layer\nquery cache + UI state + drafts]
      D[Data Access Layer\nREST client + WebSocket + upload manager]
    end

    subgraph SERVICES[Platform Services]
      API[Backend APIs\nfeed + posts + comments + users]
      STORE[Object Storage]
      PROC[Media Processing\ntranscode + thumbnails]
      CDN[CDN]
    end

    U -->|open app| SSR
    SSR -->|HTML + boot payload| V
    V <--> |events + render| A
    A <--> |read/write app state| S
    S <--> |fetch/mutate/subscribe| D
    D -->|feed/post/comment APIs| API
    D -->|signed upload + media upload| STORE
    STORE --> PROC --> CDN
    CDN -->|optimized media delivery| V
```

## Rendering strategy

| Page | Strategy | Why |
|---|---|---|
| Home feed | SSR + hydration or CSR after shell | fast initial content |
| Profile | SSR / SSG where useful | discoverability |
| Explore | SSR + CSR | initial content + dynamic interactions |
| Reels | CSR | highly interactive media experience |
| Login | CSR or SSR | simpler route |

## State separation

| State | Examples | Suggested solution |
|---|---|---|
| Server state | Posts, comments, profiles | TanStack Query |
| Global client state | Auth, theme, active user | Zustand / Redux |
| Local UI state | Modal open, carousel index | `useState` |
| Persistent state | Drafts, preferences | IndexedDB / localStorage |

## Media architecture

Use direct upload and CDN delivery.

```text
Client -> Upload URL API -> Object Storage -> Media Processing -> CDN
```

### Why direct upload?
- Avoid routing large video files through app servers
- Better upload scalability
- Easier progress and retry management
- Cleaner separation between app API and media delivery

---

# D — Data Model

## Core entities

```ts
interface User {
  id: string;
  username: string;
  profilePicture: string;
}

interface Post {
  id: string;
  userId: string;
  caption: string;
  media: Array<{ url: string; type: "image" | "video" }>;
  likesCount: number;
  commentsCount: number;
  createdAt: string;
}

interface Comment {
  id: string;
  postId: string;
  userId: string;
  text: string;
  createdAt: string;
}

interface Story {
  id: string;
  userId: string;
  mediaUrl: string;
  expiresAt: string;
}
```

## Important modeling decision

Separate shared post data from viewer-specific state.

```ts
{
  id: "p1",
  likesCount: 120,
  viewerState: {
    isLiked: true,
    isSaved: false
  }
}
```

This matters because the same content is rendered differently for different viewers.

---

# I — Interfaces / APIs

## Core APIs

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
| Upload URL | POST | `/api/media/upload-url` |

## Feed pagination

Prefer cursor-based pagination.

```http
GET /api/feed?limit=10&cursor=xyz
```

Why:
- better for changing feeds
- avoids expensive offsets
- reduces duplicates/skips versus offset pagination

## Realtime channels
- WebSocket for notifications and live activity
- HTTP for feed/profile/post retrieval
- CDN for images/videos

---

# O — Optimizations and Deep Dives

## 1. Infinite scrolling and feed performance
- Cursor pagination
- IntersectionObserver
- Query cache
- Optional virtualization for long feeds

## 2. Optimistic likes/comments
- Update UI immediately
- Roll back on failure
- Reconcile with authoritative server state

## 3. Media optimization
- Lazy-loading
- Responsive images
- AVIF/WebP
- HLS/DASH for video
- Play/pause by visibility

## 4. Upload reliability
- Resumable uploads
- Chunk tracking
- IndexedDB persistence for upload state

## 5. Stories/Reels preload
- Preload next item only
- Small rolling window
- balance smoothness vs bandwidth/battery

---

# Hero topic — Media upload reliability

If I choose one hero topic for Instagram frontend design, I would choose **media upload reliability**.

This is the best hero topic because Instagram is fundamentally a media product, and uploads combine:
- large file handling
- unreliable networks
- retries
- progress UI
- direct-to-storage architecture
- eventual post creation
- mobile constraints

### Core problem

A user selects a large video and starts uploading over unstable mobile internet.

What can go wrong?
- network drops at 90%
- browser tab refreshes
- upload URL expires
- partial chunks succeed but finalization fails
- the same file is uploaded twice

If the upload flow is weak, the product feels broken even if feed rendering is excellent.

### Key principle

> For a media-first product, upload UX is part of the core product, not a background technical detail.

### Recommended flow

```text
1. User selects media
2. Frontend validates file type/size
3. Frontend requests signed upload URL(s)
4. Frontend uploads directly to object storage
5. Frontend tracks progress locally
6. Backend / media pipeline processes file
7. Frontend creates post referencing uploaded media
8. Feed/profile update once processing is complete
```

### Why direct upload matters

Sending large media through the normal application backend creates:
- unnecessary server bandwidth pressure
- slower throughput
- more expensive scaling
- larger failure surface

Direct-to-object-storage uploads reduce backend load and are the standard scalable design.

### Frontend responsibilities

#### 1. Validate early
Check file:
- type
- size
- duration (for video where relevant)
- count/limits

#### 2. Show real progress
Users need:
- progress percentage
- upload state
- retry option
- cancel option

#### 3. Support resumability
For large files, split into chunks and track completed chunks.

```ts
type UploadState = {
  uploadId: string;
  fileName: string;
  uploadedChunks: number[];
  totalChunks: number;
  status: "selected" | "uploading" | "paused" | "processing" | "published" | "failed";
};
```

Persist this state in IndexedDB so refresh or reconnect can recover progress.

#### 4. Separate upload completion from post publication
A file being uploaded is not the same as the post being published.

Typical states:

```text
SELECTED -> UPLOADING -> PROCESSING -> READY_TO_PUBLISH -> PUBLISHED | FAILED
```

This distinction matters because transcoding and thumbnail generation may finish after raw upload is complete.

#### 5. Handle expiration and retry safely
If a signed URL expires:
- request a fresh one
- resume or restart safely
- avoid creating duplicate media records unnecessarily

### Trade-offs to explain

A resumable upload manager is more complex than a simple `POST /upload`, but it is worth it because Instagram’s product quality depends on reliable media publishing under real-world network conditions.

### Strong interview summary

> For Instagram, I would treat uploads as a first-class workflow with its own state machine. I’d use signed URLs for direct upload, resumable chunking for large files, IndexedDB-backed progress persistence, and a separate processing/publish stage. That gives users a much more reliable experience on unstable networks while keeping the backend scalable.

---

# Final design decisions

| Concern | Choice | Why |
|---|---|---|
| Feed loading | Cursor pagination | stable changing feed |
| Likes/comments | Optimistic UI + reconciliation | responsiveness |
| Uploads | Direct signed uploads | scale and reliability |
| Media delivery | CDN + adaptive formats | performance |
| State | Separate server/client/local | maintainability |
| Rendering | Hybrid | balance performance and UX |

---

# Closing statement

> I would design Instagram as a modular, media-first frontend with clear separation between rendering, state, data access, and media infrastructure. I would optimize feed consumption with cursor pagination and efficient caching, and I would optimize media publishing through direct uploads, resumable transfers, and reliable processing states. The strongest deep dive here is upload reliability, because it directly determines whether the core content creation experience feels trustworthy.
