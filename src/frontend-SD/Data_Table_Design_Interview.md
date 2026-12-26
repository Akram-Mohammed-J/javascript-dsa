# Data Table Component — Frontend System Design (RADIO Framework)

## Problem statement

Design a reusable, scalable, high-performance **Data Table** component for admin panels, dashboards, internal tools, and enterprise apps.

The table should support:
- Dynamic rows and columns
- Sorting
- Filtering and search
- Pagination
- Row selection
- Column customization
- Large datasets

Goal: build a generic component that stays fast, accessible, and maintainable as features grow.

---

## Interview roadmap — RADIO

| Section | Topics | Time |
|---|---|---:|
| R — Requirements | Scope, functional and non-functional requirements | 5 min |
| A — Architecture | Component hierarchy, data flow, rendering | 12 min |
| D — Data Model | Config, row structure, table state | 5 min |
| I — Interfaces / APIs | Component props, contracts, server integration | 8 min |
| O — Optimizations | Virtualization, accessibility, deep dives | 15 min |

---

# R — Requirements

## Functional requirements
- Render rows and columns dynamically
- Support multiple cell types
- Single-column sorting, optionally multi-column sorting
- Global search and column filters
- Pagination and page-size selection
- Row selection and bulk actions
- Column visibility, resize, reorder, pinning

## Non-functional requirements

| Requirement | Design consideration |
|---|---|
| Performance | Virtualization for large datasets |
| Scalability | Server-side processing for huge result sets |
| Reusability | Generic configuration-driven API |
| Accessibility | Keyboard support, ARIA semantics |
| Responsiveness | Horizontal scrolling and adaptive layout |
| Maintainability | Separate state, rendering, data logic |
| Reliability | Loading, empty, error, refreshing states |

## Scope prioritization

### P0
- Dynamic rendering
- Sorting
- Filtering
- Pagination
- Row selection

### P1
- Column resize/visibility
- Server-side operations
- Virtualization

### P2
- Multi-column sorting
- Frozen columns
- Drag-and-drop reorder
- Inline editing
- Export

---

# A — Architecture

## High-level component architecture

```mermaid
flowchart LR
    U[User Interactions\nsearch · sort · filter · select · paginate]

    subgraph FRONTEND[Data Table Layers]
      TB[Toolbar / Controls]
      ST[Table State\nsorting + filters + selection + pagination]
      DP[Data Processing Layer\nclient processing or server query builder]
      VR[View Layer\nheader + rows + cells + pagination UI]
    end

    subgraph DATA[Data Sources]
      API[Server API\npagination + sort + filter]
      LOCAL[Local Dataset]
    end

    U --> TB
    TB --> ST
    ST --> DP
    DP -->|client mode| LOCAL
    DP -->|server mode| API
    DP --> VR
    VR -->|row events| ST
```

## Component responsibilities

| Component | Responsibility |
|---|---|
| DataTable | Coordinates configuration, state, and rendering |
| TableToolbar | Search, filters, actions |
| TableHeader | Labels, sorting, resize handles |
| TableBody | Render visible rows |
| TableRow | Row selection and row rendering |
| TableCell | Render typed/custom cell values |
| Pagination | Page navigation |
| ColumnManager | Column visibility/order/pinning |
| BulkActions | Actions on selected rows |

## Data flow

For client-side processing:
1. Filter dataset
2. Sort filtered dataset
3. Paginate sorted dataset
4. Render current page

For server-side processing:
1. Update table state
2. Send query params to backend
3. Receive current page and metadata
4. Render returned rows

## Example composition

```text
DataTable
├── TableToolbar
├── TableHeader
├── TableBody
│   ├── TableRow
│   │   └── TableCell
├── BulkActions
└── Pagination
```

---

# D — Data Model

## Column configuration

```ts
type Column<T> = {
  key: keyof T | string;
  title: string;
  sortable?: boolean;
  filterable?: boolean;
  width?: number;
  render?: (value: unknown, row: T) => React.ReactNode;
};
```

## Row data

Use stable unique IDs for keys and selection.

```ts
interface UserRow {
  id: string;
  name: string;
  email: string;
  status: string;
  createdAt: string;
}
```

## Table state

```ts
type TableState = {
  sorting: {
    key: string;
    direction: "asc" | "desc";
  } | null;
  filters: Record<string, unknown>;
  search: string;
  pagination: {
    page: number;
    pageSize: number;
    total: number;
  };
  selectedRows: Set<string>;
  columnVisibility: Record<string, boolean>;
};
```

## Important modeling rule

Do not tie the table implementation to one domain model. The table should be **configuration-driven**, not hardcoded for users/products/orders.

---

# I — Interfaces / APIs

## Example component API

```tsx
<DataTable
  data={rows}
  columns={columns}
  rowKey="id"
  loading={false}
  pagination={{ page: 1, pageSize: 10, total: 1500 }}
  onSort={handleSort}
  onFilter={handleFilter}
  onPageChange={handlePageChange}
  onSelectionChange={handleSelection}
/>
```

## Controlled vs uncontrolled

Support both:
- **Uncontrolled mode** for simpler use
- **Controlled mode** when state must sync with URL or backend queries

## Server-side API contract

```http
GET /api/users?page=1&pageSize=20&sortBy=name&sortOrder=asc&status=active&search=john
```

Example response:

```json
{
  "data": [
    {
      "id": "1",
      "name": "John",
      "email": "john@example.com",
      "status": "Active"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "totalRecords": 1500,
    "totalPages": 75
  }
}
```

### Important API decision

For large datasets, send sorting/filter/search/pagination to the backend instead of processing millions of rows in the browser.

---

# O — Optimizations and Deep Dives

## 1. Client-side vs server-side processing
- Small datasets: client-side is simple.
- Large datasets: server-side is scalable.
- Very large datasets: server-side + virtualization.

## 2. Search and filtering
- Debounce server-side search.
- Cancel stale requests.
- Reset page to 1 on filter change.

## 3. Sorting
- Use type-aware comparators.
- Avoid converting every value to string in production.

## 4. Selection
- Use a `Set` for selected IDs.
- Keep selection independent from current page rows.

## 5. Accessibility
- Use semantic table markup where appropriate.
- Use `aria-sort`.
- Support keyboard navigation.
- Provide accessible names for actions.

---

# Hero topic — Virtualization for large datasets

If I choose one hero topic for a Data Table interview, I would choose **virtualization**.

This is the deepest and most differentiating topic because it shows you understand that table performance is usually limited by **DOM rendering**, not just array operations.

### Core problem

Suppose the dataset contains 50,000 rows.

If the browser renders all 50,000 rows at once, we create:
- too many DOM nodes
- high memory usage
- expensive layout and paint work
- slower scrolling and interactions

Even if the backend and JavaScript are fast, the UI still feels slow because the browser has too much to render.

### Key principle

> Do not render everything the user could see eventually. Render only what they can see now, plus a small buffer.

### How virtualization works

Instead of rendering the full dataset, render only:
- visible rows in the viewport
- a few rows above and below as overscan

Example:
- total rows: 50,000
- visible rows: 20
- overscan: 5 above + 5 below
- actual rendered rows: ~30

### Conceptual model

```ts
const startIndex = Math.floor(scrollTop / rowHeight);
const visibleCount = Math.ceil(containerHeight / rowHeight);
const endIndex = startIndex + visibleCount;
const visibleRows = rows.slice(startIndex, endIndex + overscan);
```

The full scroll height is preserved using spacer elements or translated containers.

### Why this matters so much

Virtualization improves:
- time to interactive
- scroll smoothness
- memory consumption
- responsiveness for selection, hover, menus, inline actions

### Important design details

#### 1. Fixed-height rows are easiest
If row height is fixed, calculating positions is straightforward.

#### 2. Dynamic-height rows are harder
If rows can wrap or expand, virtualization becomes more complex.

You may need:
- runtime measurement
- height caching
- reflow correction when measured sizes change

#### 3. Virtualization and accessibility
Virtualization should not break:
- keyboard navigation
- focus restoration
- screen-reader understanding of row context

#### 4. Virtualization and sticky headers/columns
Sticky UI elements must remain visually aligned while the scrollable body virtualizes row content.

### Trade-offs to call out

Virtualization is not free.

It adds complexity around:
- dynamic row heights
- sticky rows/columns
- preserving scroll position
- row measurement
- focus behavior
- testing

So I would not add it prematurely for a 100-row table.

### Strong interview framing

> For a small admin table I would keep the implementation simple. But once row count grows into the thousands, virtualization becomes the most important rendering optimization because the real bottleneck is DOM size and browser layout cost, not just JavaScript filtering or sorting.

### Production recommendation

Use a proven library such as:
- `@tanstack/react-virtual`
- `react-window`
- `react-virtuoso`

### Strong closing summary

> The strongest performance optimization for a large data table is virtualization. I would pair it with server-side sorting/filtering/pagination for large datasets, so the backend limits data volume and the frontend limits DOM volume. That gives us a table that scales both in network cost and rendering cost.

---

# Final design decisions

| Concern | Choice | Why |
|---|---|---|
| Table design | Configuration-driven | Reusable across domains |
| State ownership | Controlled + uncontrolled | Flexible integration |
| Large datasets | Server-side processing | Scalability |
| Rendering | Virtualization when needed | DOM performance |
| Selection | Stable IDs + Set | Correctness |
| URL sync | Controlled mode | Shareable filtered views |

---

# Closing statement

> I would build the DataTable as a reusable, composition-based, configuration-driven component. I would keep table state clearly structured, support both controlled and uncontrolled modes, push sorting/filtering/pagination to the backend for large datasets, and use virtualization when DOM size becomes the bottleneck. The most important deep dive here is virtualization, because it turns a table from a convenient component into one that still performs well at scale.
