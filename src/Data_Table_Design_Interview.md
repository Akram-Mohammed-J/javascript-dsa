---
title: "Data Table Design Interview"
id: 6b2f85f9-a8cc-83e8-af71-3c6beaf1ef64
created_at: 2026-12-26T09:16:42.266629+00:00
updated_at: 2026-12-26T09:19:09.636976+00:00
model: auto
exported_at: 2026-12-26T11:25:47.739400+00:00
---

# Data Table Design Interview

**Model:** `auto` | **Date:** 2026-12-26 09:16:42 UTC

---

### 🧑 User • *09:18:21*

Data table component  Frontend system design with RADIO framework interview style

---

### 🤖 Assistant (`gpt-6-mini`) • *09:19:07*

---

### 🤖 Assistant (`gpt-6-mini`) • *09:18:22*

# Data Table Component – Frontend System Design (RADIO Framework)

<badge color="success">Frontend System Design Interview</badge> <badge color="info">Component Design</badge> <badge>Advanced</badge>

A Data Table is a common frontend system design interview problem. You'll encounter it in products like Salesforce, Amazon Seller Central, Google Sheets, analytics dashboards, admin panels, and financial applications.

The goal is to design a **reusable, scalable, high-performance Data Table component** that supports sorting, filtering, pagination, row selection, column customization, and large datasets.

We'll approach it using the RADIO framework, in an interview-answer style.

## R – Requirements

Start by clarifying the functional and non-functional requirements.

### 1. Functional requirements

<box border radius="lg" gap={3} padding={3}>
  **Core features**

  <row align="center" gap={2}>
    <icon name="table" color="success" size="lg"/>
    **Data rendering**
  </row>
  - Render rows and columns dynamically.
  - Support different cell types: text, number, date, status, image, action buttons.
  - Support custom cell rendering.

  <divider color="subtle"/>
  <row align="center" gap={2}>
    <icon name="arrow-up-down" color="success" size="lg"/>
    **Sorting**
  </row>
  - Sort ascending and descending.
  - Support single-column sorting.
  - Optionally support multi-column sorting.

  <divider color="subtle"/>
  <row align="center" gap={2}>
    <icon name="list-filter" color="success" size="lg"/>
    **Filtering and searching**
  </row>
  - Global search.
  - Column-specific filters.
  - Multiple filter conditions.
  - Debounced search.

  <divider color="subtle"/>
  <row align="center" gap={2}>
    <icon name="list" color="success" size="lg"/>
    **Pagination**
  </row>
  - Page navigation.
  - Page-size selection.
  - Total record count.
  - Server-side pagination.

  <divider color="subtle"/>
  <row align="center" gap={2}>
    <icon name="check-square" color="success" size="lg"/>
    **Row selection**
  </row>
  - Select individual rows.
  - Select all rows on current page.
  - Bulk actions.

  <divider color="subtle"/>
  <row align="center" gap={2}>
    <icon name="settings-2" color="success" size="lg"/>
    **Column customization**
  </row>
  - Show/hide columns.
  - Resize columns.
  - Reorder columns.
  - Freeze/pin columns.
</box>

### 2. Non-functional requirements

| Requirement | Design consideration |
|---|---|
| Performance | Virtualization for large datasets |
| Scalability | Handle thousands or millions of records through server-side processing |
| Reusability | Generic table component |
| Accessibility | Keyboard navigation, ARIA roles |
| Responsiveness | Horizontal scrolling, adaptive layout |
| Maintainability | Separate state, rendering and data logic |
| Reliability | Handle loading, empty and error states |

### 3. Scope prioritization

In an interview, don't implement everything immediately.

**P0 – Must have**
- Dynamic rendering
- Sorting
- Filtering
- Pagination
- Row selection

**P1 – Important**
- Column resizing
- Column visibility
- Server-side operations
- Virtualization

**P2 – Advanced**
- Multi-column sorting
- Frozen columns
- Drag-and-drop column ordering
- Inline editing
- Export CSV/Excel

---

## A – Architecture

We should first identify the major building blocks and how they interact.

### 1. High-level component architecture

<box border radius="lg" padding={3} gap={2}>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} align="center">
    **DataTable (Container)**

    <text color="secondary" size="xs">Coordinates configuration, data and state</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <grid columns={2} gap={2}>
    {#each [{name:"TableToolbar",desc:"Search, filters, actions",ic:"search"},{name:"ColumnManager",desc:"Visibility, resize, reorder",ic:"columns-3"},{name:"TableHeader",desc:"Labels, sorting",ic:"arrow-up-down"},{name:"TableBody",desc:"Rows and cells",ic:"table"},{name:"Pagination",desc:"Page and page size",ic:"list"},{name:"BulkActions",desc:"Selected-row actions",ic:"check-square"}] as item}
      <grid-item>
        <box border radius="md" padding={2} gap={1}>
          <row align="center" gap={1}>
            <icon name={item.ic} size="sm"/>
            **{item.name}**
          </row>
          <text color="secondary" size="xs">{item.desc}</text>
        </box>
      </grid-item>
    {/each}
  </grid>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={3} align="center">
    **Data Layer**

    <text color="secondary" size="xs">Local data / API / caching / transformation</text>
  </box>
</box>

### 2. Component responsibility

| Component | Responsibility |
|---|---|
| DataTable | State coordination |
| TableToolbar | Search and filter controls |
| TableHeader | Column labels and sorting |
| TableBody | Render visible rows |
| TableRow | Individual row |
| TableCell | Render cell value |
| Pagination | Page navigation |
| ColumnManager | Column configuration |
| BulkActions | Operations on selected rows |

**Interview explanation:**

"I would build the DataTable as a composition-based component. The parent DataTable owns the table state and coordinates the child components. Each child has a focused responsibility, which makes the implementation reusable and maintainable."

### 3. Data flow

<box border radius="lg" padding={3} gap={2} align="center">
  <box background="rgba(59,130,246,0.10)" radius="md" padding={2} width="100%" align="center">
    **User interaction**

    <text color="secondary" size="xs">Search / Sort / Filter / Pagination</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={2} width="100%" align="center">
    **Table state update**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={2} width="100%" align="center">
    **Data processing**

    <text color="secondary" size="xs">Filter → Sort → Paginate</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={2} width="100%" align="center">
    **Render table**
  </box>
</box>

For client-side operations, the order is:

1. Filter the complete dataset.
2. Sort the filtered dataset.
3. Paginate the sorted dataset.
4. Render the current page.

For server-side operations, the server performs these transformations and returns the requested page.

---

## D – Data Model and API Design

This is an important section because a generic DataTable should not be tightly coupled to a particular dataset.

### 1. Column configuration

Instead of hardcoding table columns, accept a configuration array.

```javascript
const columns = [
  {
    key: "name",
    title: "Name",
    sortable: true,
    filterable: true,
    width: 200
  },
  {
    key: "email",
    title: "Email",
    sortable: true
  },
  {
    key: "status",
    title: "Status",
    sortable: true,
    render: (value) => <StatusBadge value={value} />
  },
  {
    key: "createdAt",
    title: "Created At",
    type: "date"
  }
];
```

Why this approach?

- The table becomes reusable across different applications.
- Consumers can define their own columns.
- Custom rendering is supported.
- Column behavior is configurable.

### 2. Row data structure

Example dataset:

```javascript
const users = [
  {
    id: 1,
    name: "John",
    email: "john@example.com",
    status: "Active",
    createdAt: "2026-01-10"
  },
  {
    id: 2,
    name: "Sarah",
    email: "sarah@example.com",
    status: "Inactive",
    createdAt: "2026-02-15"
  }
];
```

Always use a stable unique identifier such as `id` as the React key. Don't use array indexes because sorting and pagination change row positions.

### 3. Table state model

The parent component manages the shared table state.

```javascript
const tableState = {
  sorting: {
    key: "name",
    direction: "asc"
  },

  filters: {
    status: "Active"
  },

  search: "",

  pagination: {
    page: 1,
    pageSize: 10,
    total: 100
  },

  selectedRows: new Set(),

  columnVisibility: {
    name: true,
    email: true,
    status: true
  }
};
```

For a real React implementation, I would separate these into individual state variables or use `useReducer` when transitions become complex.

### 4. API contract

For large datasets, I would prefer server-side pagination, filtering and sorting.

**Request:**

```http
GET /api/users?page=1&pageSize=20&sortBy=name&sortOrder=asc&status=Active&search=john
```

**Response:**

```json
{
  "data": [
    {
      "id": 1,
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

**Important design decision:**

The frontend should send query parameters instead of fetching all records and processing millions of rows in the browser.

### 5. Client-side vs server-side processing

| Operation | Client-side | Server-side |
|---|---|---|
| Sorting | JavaScript sort | Database query |
| Filtering | Array filter | Database query |
| Search | Local search | API search |
| Pagination | Array slice | API pagination |
| Total count | Array length | API metadata |

**When to choose what?**

- Small datasets: client-side processing is simpler.
- Large datasets: server-side processing is more scalable.
- Very large datasets: combine server-side pagination with virtualization.

---

## I – Interface Design

Now let's design the actual UI and the interactions between the components.

### 1. Visual representation

Here's the table we want to build:

<box border radius="lg" padding={3} gap={3}>
  <row align="center" justify="between">
    **Users**
    <badge color="success">1,500 records</badge>
  </row>
  <row align="center">
    <box flex="1">
      <row border radius="md" padding={2} align="center" gap={2}>
        <icon name="search" color="secondary"/>
        <text color="secondary" size="sm">Search users...</text>
      </row>
    </box>
    <box border radius="md" padding={2}>
      <icon name="list-filter"/>
    </box>
    <box border radius="md" padding={2}>
      <icon name="settings-2"/>
    </box>
  </row>
  <table>
    <table-row>
      <table-cell width="30px">
        <icon name="square" color="secondary"/>
      </table-cell>
      <table-cell>
        **Name** <icon name="arrow-up-down" size="xs"/>
      </table-cell>
      <table-cell>
        **Email**
      </table-cell>
      <table-cell>
        **Status**
      </table-cell>
      <table-cell>
        **Action**
      </table-cell>
    </table-row>
    {#each [{name:"John",email:"john@example.com",status:"Active"},{name:"Sarah",email:"sarah@example.com",status:"Inactive"},{name:"David",email:"david@example.com",status:"Active"},{name:"Emma",email:"emma@example.com",status:"Active"}] as user}
      <table-row>
        <table-cell><icon name="square" color="secondary"/></table-cell>
        <table-cell>{user.name}</table-cell>
        <table-cell><text size="xs">{user.email}</text></table-cell>
        <table-cell><badge color={user.status === "Active" ? "success" : "secondary"}>{user.status}</badge></table-cell>
        <table-cell><icon name="ellipsis" size="sm"/></table-cell>
      </table-row>
    {/each}
  </table>
  <row align="center" justify="between">
    <text color="secondary" size="xs">Showing 1–10 of 1,500</text>
    <row align="center" gap={2}>
      <icon name="chevron-left" color="secondary"/>
      <badge color="info">1</badge>
      <text color="secondary" size="xs">2</text>
      <text color="secondary" size="xs">3</text>
      <icon name="chevron-right" color="secondary"/>
    </row>
  </row>
</box>

### 2. Sorting implementation

When a user clicks a column header:

1. Identify the column key.
2. Determine the next sort direction.
3. Update sorting state.
4. Recalculate the displayed rows.
5. Render the sorted data.

Example:

```javascript
function handleSort(key) {
  setSorting((prev) => ({
    key,
    direction:
      prev.key === key && prev.direction === "asc"
        ? "desc"
        : "asc"
  }));
}
```

Sorting data:

```javascript
const sortedData = [...filteredData].sort((a, b) => {
  const { key, direction } = sorting;

  const result =
    String(a[key]).localeCompare(String(b[key]), undefined, {
      numeric: true,
      sensitivity: "base"
    });

  return direction === "asc" ? result : -result;
});
```

For production, use type-aware comparators for numbers, dates and nullable values rather than converting everything to strings.

### 3. Filtering implementation

For column-specific filters:

```javascript
const filteredData = data.filter((row) => {
  return Object.entries(filters).every(([key, value]) => {
    if (!value) return true;

    return String(row[key])
      .toLowerCase()
      .includes(String(value).toLowerCase());
  });
});
```

For global search:

```javascript
const searchedData = filteredData.filter((row) =>
  columns.some((column) =>
    String(row[column.key] ?? "")
      .toLowerCase()
      .includes(search.toLowerCase())
  )
);
```

In production, combine the filter and search predicates into a single processing pipeline.

### 4. Pagination implementation

```javascript
const startIndex = (page - 1) * pageSize;

const paginatedData = sortedData.slice(
  startIndex,
  startIndex + pageSize
);
```

Total pages:

```javascript
const totalPages = Math.ceil(
  sortedData.length / pageSize
);
```

When filters or search change, reset the page to 1 to avoid displaying an empty page that no longer exists.

### 5. Row selection

Use a `Set` for selected row IDs.

```javascript
const [selectedRows, setSelectedRows] = useState(
  new Set()
);

function toggleRow(id) {
  setSelectedRows((prev) => {
    const next = new Set(prev);

    if (next.has(id)) {
      next.delete(id);
    } else {
      next.add(id);
    }

    return next;
  });
}
```

Why use `Set`?

- Fast membership checks.
- Prevents duplicate IDs.
- Easy insertion and deletion.

**Important interview discussion:**

What does "Select All" mean?

There are two different behaviors:

- Select all rows on the current page.
- Select every matching record across all pages.

For the second behavior with server-side pagination, don't download every ID. Use a selection model such as:

```javascript
{
  mode: "allMatching",
  excludedIds: [2, 5, 8],
  filterSnapshot: {
    status: "Active"
  }
}
```

This makes bulk selection scalable.

### 6. Complete React component composition

A simplified component API might look like this:

```jsx
<DataTable
  data={users}
  columns={columns}
  rowKey="id"
  loading={false}
  pagination={{
    page: 1,
    pageSize: 10,
    total: 1500
  }}
  onSort={handleSort}
  onFilter={handleFilter}
  onPageChange={handlePageChange}
  onSelectionChange={handleSelection}
/>
```

The important architectural decision is whether the table owns its state or the consumer owns it.

I would support both:

- **Uncontrolled mode:** DataTable internally manages sorting, pagination and selection.
- **Controlled mode:** Parent passes state and callbacks.

Controlled mode is particularly useful when the table needs to synchronize with URL query parameters, external filters or application state.

---

## O – Optimization and Deep Dives

This is where you demonstrate senior-level frontend system design knowledge.

### 1. Virtualization for large datasets

**Problem:**

Suppose the API returns 50,000 records.

Rendering all 50,000 rows creates:
- Thousands of DOM nodes.
- Increased memory consumption.
- Expensive layout and paint operations.
- Slower scrolling and interaction.

**Solution: Row virtualization**

Instead of rendering every row, render only the rows visible in the viewport, plus a small buffer.

<AsyncImage query="frontend data table row virtualization visible viewport spacer rows technical illustration" aspectRatio="16:9" width="100%" fit="contain"/>

Example:

- Total rows: 50,000.
- Visible rows: 20.
- Overscan rows: 5 above and below.
- Actual rendered rows: approximately 30.

Conceptually:

```javascript
const startIndex = Math.floor(scrollTop / rowHeight);

const visibleCount = Math.ceil(
  containerHeight / rowHeight
);

const endIndex = startIndex + visibleCount;

const visibleRows = data.slice(
  startIndex,
  endIndex
);
```

We also need top and bottom spacer elements to preserve the overall scroll height.

For production, use a virtualization library such as `@tanstack/react-virtual`.

**Interview question:** What if row heights are dynamic?

Answer:
- Fixed-height virtualization is simpler and faster.
- For dynamic heights, measure rendered rows.
- Maintain a height cache.
- Recalculate positions when measurements change.

### 2. Debouncing search

**Problem:** Every keystroke triggers an API request.

For example, searching `john` could generate four API requests.

**Solution:** Debounce the search.

```javascript
useEffect(() => {
  const timer = setTimeout(() => {
    fetchUsers(search);
  }, 300);

  return () => clearTimeout(timer);
}, [search]);
```

Only execute the search after the user stops typing for 300ms.

For server-side search, also consider aborting outdated requests using `AbortController`.

### 3. API race conditions

**Problem:**

The user searches:
1. `j`
2. `jo`
3. `john`

The `john` response arrives first, but the `j` response arrives last.

The older response might overwrite the latest results.

**Solution:** Use `AbortController` or request identifiers.

```javascript
useEffect(() => {
  const controller = new AbortController();

  async function loadData() {
    try {
      const response = await fetch(
        `/api/users?search=${encodeURIComponent(search)}`,
        { signal: controller.signal }
      );

      const result = await response.json();
      setData(result.data);
    } catch (error) {
      if (error.name !== "AbortError") {
        setError(error);
      }
    }
  }

  loadData();

  return () => controller.abort();
}, [search]);
```

### 4. Memoization and rendering optimization

**Problem:** Changing pagination state might cause every row to rerender unnecessarily.

**Solutions:**

- Use `React.memo` for row components when profiling shows unnecessary rerenders.
- Use `useMemo` for expensive transformations.
- Use stable callbacks where useful.
- Avoid creating unnecessary objects and functions in frequently rendered cells.
- Keep selection state updates immutable.

Example:

```javascript
const processedData = useMemo(() => {
  return paginate(
    sortData(
      filterData(data, filters),
      sorting
    ),
    page,
    pageSize
  );
}, [data, filters, sorting, page, pageSize]);
```

Remember: memoization has overhead. Use it where it provides measurable benefits.

### 5. Column resizing and sticky columns

For enterprise tables:

- Store column widths in state.
- Use pointer events to calculate resizing.
- Enforce minimum and maximum widths.
- Persist user preferences if required.

For sticky columns:

```css
.table-container {
  overflow: auto;
}

.sticky-column {
  position: sticky;
  left: 0;
  z-index: 2;
  background: white;
}
```

For multiple pinned columns, calculate the `left` offset cumulatively.

### 6. Accessibility

A data table must be accessible.

Important considerations:

- Use semantic `table`, `thead`, `tbody`, `th`, and `td` elements.
- Use `aria-sort` for sortable columns.
- Provide accessible names for checkboxes and action buttons.
- Support keyboard navigation.
- Maintain visible focus indicators.
- Announce sorting and pagination changes where appropriate.

For complex interactive grids with spreadsheet-like keyboard behavior, consider the ARIA grid pattern instead of a standard semantic table.

---

# Important interview deep dives

These are the questions I would expect after presenting the architecture.

## 1. How would you handle 1 million records?

**Answer:**

"I wouldn't fetch one million records into the browser. I would implement server-side pagination, sorting and filtering. The backend would query the database and return only the requested records. On the frontend, I would use virtualization to minimize DOM rendering."

Architecture:

<box border radius="lg" padding={3} align="center" gap={2}>
  <box background="rgba(59,130,246,0.10)" padding={3} radius="md" width="100%" align="center">
    **Frontend DataTable**
  </box>
  <icon name="arrow-down-up" color="secondary"/>
  <box background="rgba(59,130,246,0.10)" padding={3} radius="md" width="100%" align="center">
    **API / Backend**

    <text color="secondary" size="xs">Pagination, filtering, sorting</text>
  </box>
  <icon name="arrow-down-up" color="secondary"/>
  <box background="rgba(16,185,129,0.10)" padding={3} radius="md" width="100%" align="center">
    **Database**

    <text color="secondary" size="xs">Indexed queries and efficient retrieval</text>
  </box>
</box>

## 2. Offset pagination vs cursor pagination?

| Offset pagination | Cursor pagination |
|---|---|
| Uses page and limit | Uses cursor and limit |
| Easy to navigate to page 10 | Better for sequential navigation |
| Can become expensive at large offsets | Efficient with indexed cursor fields |
| Can produce inconsistencies during concurrent inserts | More stable for changing datasets |

Example offset:

```http
GET /users?page=100&pageSize=20
```

Example cursor:

```http
GET /users?cursor=user_200&limit=20
```

For an admin dashboard requiring arbitrary page navigation, offset pagination may be appropriate. For huge, frequently changing datasets, cursor pagination is often preferable.

## 3. How do you maintain selection across pagination?

Maintain selected IDs outside the current page's row data.

```javascript
const selectedIds = new Set([1, 5, 10]);
```

When navigating between pages, don't reset the selection.

For server-side select-all, use the all-matching selection model described earlier.

## 4. How do you synchronize table state with the URL?

Example:

```text
/users?page=2&pageSize=20&sort=name&order=asc&status=active
```

Benefits:

- Shareable table views.
- Browser back/forward support.
- Refresh persistence.
- Deep linking.

Use `URLSearchParams` and synchronize it with the table state. Avoid putting sensitive filter values into URLs.

## 5. What happens when the API fails?

I would design the following states:

| State | UI behavior |
|---|---|
| Loading | Skeleton rows |
| Success | Display records |
| Empty | No records found |
| Error | Error message and retry |
| Refreshing | Preserve existing data while fetching |
| Partial failure | Show available data and relevant errors |

## 6. How would you support inline editing?

- Maintain temporary edit state.
- Render an input inside the selected cell.
- Validate values before submission.
- Save changes through an API.
- Optimistically update the UI when appropriate.
- Roll back on failure.
- Handle concurrent updates using versioning or optimistic concurrency control.

---

# End-to-end architecture

<AsyncImage query="enterprise frontend data grid architecture diagram client server API database pagination sorting filtering virtualization" aspectRatio="16:9" width="100%" fit="contain"/>

Here is the architecture I would summarize to the interviewer:

```text
                 DataTable
                     |
          +----------+----------+
          |          |          |
        Toolbar    Header      Body
          |          |          |
        Search     Sorting    Rows/Cells
        Filters    Columns    Selection
          |          |          |
          +----------+----------+
                     |
                Table State
                     |
             Data Processing
                     |
           +---------+---------+
           |                   |
      Client-side          Server-side
       Processing           Processing
           |                   |
      Filter/Sort          API Requests
      Pagination           Query Params
           |                   |
           +---------+---------+
                     |
                 Render
                     |
                Virtual DOM
                     |
               DOM Virtualization
```

# Interview execution plan

For a 45-minute frontend system design interview, I would allocate time as follows:

| Time | Discussion |
|---|---|
| 0–5 min | Requirements and scope |
| 5–12 min | Component architecture |
| 12–18 min | Data model and API contract |
| 18–28 min | UI interactions and state management |
| 28–38 min | Performance and scalability |
| 38–45 min | Deep dives and trade-offs |

# What to emphasize to the interviewer

<box border radius="lg" padding={3} gap={3}>
  **Senior-level design decisions**

  <list marker="number" gap={2}>
    <list-item>**Generic configuration-driven design**

      Table should work with different datasets without rewriting components.
    </list-item>
    <list-item>**Controlled and uncontrolled modes**

      Support both internal state and externally managed state.
    </list-item>
    <list-item>**Client-side vs server-side processing**

      Choose based on dataset size and backend capabilities.
    </list-item>
    <list-item>**Virtualization**

      Reduce DOM nodes for large datasets.
    </list-item>
    <list-item>**Stable row identity**

      Use unique IDs for selection and React keys.
    </list-item>
    <list-item>**Asynchronous request management**

      Debouncing, cancellation, race-condition handling and caching.
    </list-item>
    <list-item>**Accessibility and extensibility**

      Semantic HTML, keyboard navigation and custom cell renderers.
    </list-item>
  </list>
</box>

## Practice: Interviewer follow-up questions

{@body const questions = [{q:"How would you design a table that supports 10 million records?",a:"Server-side filtering, sorting and cursor/offset pagination depending on navigation needs. Fetch only the current result window and use virtualization for rendering."},{q:"How would you implement multi-column sorting?",a:"Maintain an ordered array of sort descriptors. Compare records using each descriptor in priority order until a non-zero comparison result is found."},{q:"How would you prevent unnecessary rerenders?",a:"Profile first, then isolate row state, use stable keys, memoize expensive calculations and use React.memo selectively."},{q:"How would you implement select all across pages?",a:"Use an all-matching selection model with excluded IDs rather than storing every matching row ID in the browser."},{q:"How would you handle simultaneous edits by multiple users?",a:"Use record versioning or ETags with conditional updates, detect conflicts and provide a conflict resolution experience."},{q:"Would you use Redux for this component?",a:"Not necessarily. Local state or useReducer is sufficient for an isolated table. Use a global store when multiple parts of the application need synchronized table state."}]}
{@body const [expanded,setExpanded] = DIL.useState(-1)}
<box border radius="lg" gap={0}>
  {#each questions as item,i}
    <pressable padding={3} onClick={()=>setExpanded(expanded===i?-1:i)} gap={2}>
      <row align="center">
        <box flex="1">
          **{i+1}. {item.q}**
        </box>
        <icon name={expanded===i?"chevron-up":"chevron-down"} color="secondary"/>
      </row>
      {#if expanded===i}
        <box background="surface-secondary" radius="md" padding={3}>
          {item.a}
        </box>
      {/if}
    </pressable>
    {#if i!==questions.length-1}
      <divider color="subtle"/>
    {/if}
  {/each}
</box>

**My recommendation:** In the interview, spend more time on state ownership, server-side vs client-side processing, pagination, selection semantics and virtualization. Those decisions demonstrate stronger system design ability than simply explaining how to render rows and columns.

---

### 🤖 Assistant (`gpt-6-mini`) • *09:19:07*

---

## O – Optimization and Deep Dives

This is where you demonstrate senior-level frontend system design knowledge.

### 1. Virtualization for large datasets

**Problem:**

Suppose the API returns 50,000 records.

Rendering all 50,000 rows creates:
- Thousands of DOM nodes.
- Increased memory consumption.
- Expensive layout and paint operations.
- Slower scrolling and interaction.

**Solution: Row virtualization**

Instead of rendering every row, render only the rows visible in the viewport, plus a small buffer.

<AsyncImage query="frontend data table row virtualization visible viewport spacer rows technical illustration" aspectRatio="16:9" width="100%" fit="contain"/>

Example:

- Total rows: 50,000.
- Visible rows: 20.
- Overscan rows: 5 above and below.
- Actual rendered rows: approximately 30.

Conceptually:

```javascript
const startIndex = Math.floor(scrollTop / rowHeight);

const visibleCount = Math.ceil(
  containerHeight / rowHeight
);

const endIndex = startIndex + visibleCount;

const visibleRows = data.slice(
  startIndex,
  endIndex
);
```

We also need top and bottom spacer elements to preserve the overall scroll height.

For production, use a virtualization library such as `@tanstack/react-virtual`.

**Interview question:** What if row heights are dynamic?

Answer:
- Fixed-height virtualization is simpler and faster.
- For dynamic heights, measure rendered rows.
- Maintain a height cache.
- Recalculate positions when measurements change.

### 2. Debouncing search

**Problem:** Every keystroke triggers an API request.

For example, searching `john` could generate four API requests.

**Solution:** Debounce the search.

```javascript
useEffect(() => {
  const timer = setTimeout(() => {
    fetchUsers(search);
  }, 300);

  return () => clearTimeout(timer);
}, [search]);
```

Only execute the search after the user stops typing for 300ms.

For server-side search, also consider aborting outdated requests using `AbortController`.

### 3. API race conditions

**Problem:**

The user searches:
1. `j`
2. `jo`
3. `john`

The `john` response arrives first, but the `j` response arrives last.

The older response might overwrite the latest results.

**Solution:** Use `AbortController` or request identifiers.

```javascript
useEffect(() => {
  const controller = new AbortController();

  async function loadData() {
    try {
      const response = await fetch(
        `/api/users?search=${encodeURIComponent(search)}`,
        { signal: controller.signal }
      );

      const result = await response.json();
      setData(result.data);
    } catch (error) {
      if (error.name !== "AbortError") {
        setError(error);
      }
    }
  }

  loadData();

  return () => controller.abort();
}, [search]);
```

### 4. Memoization and rendering optimization

**Problem:** Changing pagination state might cause every row to rerender unnecessarily.

**Solutions:**

- Use `React.memo` for row components when profiling shows unnecessary rerenders.
- Use `useMemo` for expensive transformations.
- Use stable callbacks where useful.
- Avoid creating unnecessary objects and functions in frequently rendered cells.
- Keep selection state updates immutable.

Example:

```javascript
const processedData = useMemo(() => {
  return paginate(
    sortData(
      filterData(data, filters),
      sorting
    ),
    page,
    pageSize
  );
}, [data, filters, sorting, page, pageSize]);
```

Remember: memoization has overhead. Use it where it provides measurable benefits.

### 5. Column resizing and sticky columns

For enterprise tables:

- Store column widths in state.
- Use pointer events to calculate resizing.
- Enforce minimum and maximum widths.
- Persist user preferences if required.

For sticky columns:

```css
.table-container {
  overflow: auto;
}

.sticky-column {
  position: sticky;
  left: 0;
  z-index: 2;
  background: white;
}
```

For multiple pinned columns, calculate the `left` offset cumulatively.

### 6. Accessibility

A data table must be accessible.

Important considerations:

- Use semantic `table`, `thead`, `tbody`, `th`, and `td` elements.
- Use `aria-sort` for sortable columns.
- Provide accessible names for checkboxes and action buttons.
- Support keyboard navigation.
- Maintain visible focus indicators.
- Announce sorting and pagination changes where appropriate.

For complex interactive grids with spreadsheet-like keyboard behavior, consider the ARIA grid pattern instead of a standard semantic table.

---

# Important interview deep dives

These are the questions I would expect after presenting the architecture.

## 1. How would you handle 1 million records?

**Answer:**

"I wouldn't fetch one million records into the browser. I would implement server-side pagination, sorting and filtering. The backend would query the database and return only the requested records. On the frontend, I would use virtualization to minimize DOM rendering."

Architecture:

<box border radius="lg" padding={3} align="center" gap={2}>
  <box background="rgba(59,130,246,0.10)" padding={3} radius="md" width="100%" align="center">
    **Frontend DataTable**
  </box>
  <icon name="arrow-down-up" color="secondary"/>
  <box background="rgba(59,130,246,0.10)" padding={3} radius="md" width="100%" align="center">
    **API / Backend**

    <text color="secondary" size="xs">Pagination, filtering, sorting</text>
  </box>
  <icon name="arrow-down-up" color="secondary"/>
  <box background="rgba(16,185,129,0.10)" padding={3} radius="md" width="100%" align="center">
    **Database**

    <text color="secondary" size="xs">Indexed queries and efficient retrieval</text>
  </box>
</box>

## 2. Offset pagination vs cursor pagination?

| Offset pagination | Cursor pagination |
|---|---|
| Uses page and limit | Uses cursor and limit |
| Easy to navigate to page 10 | Better for sequential navigation |
| Can become expensive at large offsets | Efficient with indexed cursor fields |
| Can produce inconsistencies during concurrent inserts | More stable for changing datasets |

Example offset:

```http
GET /users?page=100&pageSize=20
```

Example cursor:

```http
GET /users?cursor=user_200&limit=20
```

For an admin dashboard requiring arbitrary page navigation, offset pagination may be appropriate. For huge, frequently changing datasets, cursor pagination is often preferable.

## 3. How do you maintain selection across pagination?

Maintain selected IDs outside the current page's row data.

```javascript
const selectedIds = new Set([1, 5, 10]);
```

When navigating between pages, don't reset the selection.

For server-side select-all, use the all-matching selection model described earlier.

## 4. How do you synchronize table state with the URL?

Example:

```text
/users?page=2&pageSize=20&sort=name&order=asc&status=active
```

Benefits:

- Shareable table views.
- Browser back/forward support.
- Refresh persistence.
- Deep linking.

Use `URLSearchParams` and synchronize it with the table state. Avoid putting sensitive filter values into URLs.

## 5. What happens when the API fails?

I would design the following states:

| State | UI behavior |
|---|---|
| Loading | Skeleton rows |
| Success | Display records |
| Empty | No records found |
| Error | Error message and retry |
| Refreshing | Preserve existing data while fetching |
| Partial failure | Show available data and relevant errors |

## 6. How would you support inline editing?

- Maintain temporary edit state.
- Render an input inside the selected cell.
- Validate values before submission.
- Save changes through an API.
- Optimistically update the UI when appropriate.
- Roll back on failure.
- Handle concurrent updates using versioning or optimistic concurrency control.

---

# End-to-end architecture

<AsyncImage query="enterprise frontend data grid architecture diagram client server API database pagination sorting filtering virtualization" aspectRatio="16:9" width="100%" fit="contain"/>

Here is the architecture I would summarize to the interviewer:

```text
                 DataTable
                     |
          +----------+----------+
          |          |          |
        Toolbar    Header      Body
          |          |          |
        Search     Sorting    Rows/Cells
        Filters    Columns    Selection
          |          |          |
          +----------+----------+
                     |
                Table State
                     |
             Data Processing
                     |
           +---------+---------+
           |                   |
      Client-side          Server-side
       Processing           Processing
           |                   |
      Filter/Sort          API Requests
      Pagination           Query Params
           |                   |
           +---------+---------+
                     |
                 Render
                     |
                Virtual DOM
                     |
               DOM Virtualization
```

# Interview execution plan

For a 45-minute frontend system design interview, I would allocate time as follows:

| Time | Discussion |
|---|---|
| 0–5 min | Requirements and scope |
| 5–12 min | Component architecture |
| 12–18 min | Data model and API contract |
| 18–28 min | UI interactions and state management |
| 28–38 min | Performance and scalability |
| 38–45 min | Deep dives and trade-offs |

# What to emphasize to the interviewer

<box border radius="lg" padding={3} gap={3}>
  **Senior-level design decisions**

  <list marker="number" gap={2}>
    <list-item>**Generic configuration-driven design**

      Table should work with different datasets without rewriting components.
    </list-item>
    <list-item>**Controlled and uncontrolled modes**

      Support both internal state and externally managed state.
    </list-item>
    <list-item>**Client-side vs server-side processing**

      Choose based on dataset size and backend capabilities.
    </list-item>
    <list-item>**Virtualization**

      Reduce DOM nodes for large datasets.
    </list-item>
    <list-item>**Stable row identity**

      Use unique IDs for selection and React keys.
    </list-item>
    <list-item>**Asynchronous request management**

      Debouncing, cancellation, race-condition handling and caching.
    </list-item>
    <list-item>**Accessibility and extensibility**

      Semantic HTML, keyboard navigation and custom cell renderers.
    </list-item>
  </list>
</box>

## Practice: Interviewer follow-up questions

{@body const questions = [{q:"How would you design a table that supports 10 million records?",a:"Server-side filtering, sorting and cursor/offset pagination depending on navigation needs. Fetch only the current result window and use virtualization for rendering."},{q:"How would you implement multi-column sorting?",a:"Maintain an ordered array of sort descriptors. Compare records using each descriptor in priority order until a non-zero comparison result is found."},{q:"How would you prevent unnecessary rerenders?",a:"Profile first, then isolate row state, use stable keys, memoize expensive calculations and use React.memo selectively."},{q:"How would you implement select all across pages?",a:"Use an all-matching selection model with excluded IDs rather than storing every matching row ID in the browser."},{q:"How would you handle simultaneous edits by multiple users?",a:"Use record versioning or ETags with conditional updates, detect conflicts and provide a conflict resolution experience."},{q:"Would you use Redux for this component?",a:"Not necessarily. Local state or useReducer is sufficient for an isolated table. Use a global store when multiple parts of the application need synchronized table state."}]}
{@body const [expanded,setExpanded] = DIL.useState(-1)}
<box border radius="lg" gap={0}>
  {#each questions as item,i}
    <pressable padding={3} onClick={()=>setExpanded(expanded===i?-1:i)} gap={2}>
      <row align="center">
        <box flex="1">
          **{i+1}. {item.q}**
        </box>
        <icon name={expanded===i?"chevron-up":"chevron-down"} color="secondary"/>
      </row>
      {#if expanded===i}
        <box background="surface-secondary" radius="md" padding={3}>
          {item.a}
        </box>
      {/if}
    </pressable>
    {#if i!==questions.length-1}
      <divider color="subtle"/>
    {/if}
  {/each}
</box>

**My recommendation:** In the interview, spend more time on state ownership, server-side vs client-side processing, pagination, selection semantics and virtualization. Those decisions demonstrate stronger system design ability than simply explaining how to render rows and columns.

---
