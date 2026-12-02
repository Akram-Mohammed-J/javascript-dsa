---
title: "Explain React hooks"
id: 6b0f70f8-501c-83ec-a5be-01f0e7d8ef8c
created_at: 2026-12-02T01:14:32.772597+00:00
updated_at: 2026-12-02T01:33:05.766436+00:00
model: auto
exported_at: 2026-12-02T01:51:08.951933+00:00
---

# Explain React hooks

**Model:** `auto` | **Date:** 2026-12-02 01:14:32 UTC

---

### 🧑 User • *01:14:48*

Explain all react hooks with solid examples

---

### 🤖 Assistant (`gpt-6`) • *01:15:50*

---

### 🤖 Assistant (`gpt-6`) • *01:14:49*

# Complete React Hooks Guide – From Fundamentals to Advanced

React Hooks are functions that let functional components use React features such as **state, lifecycle management, context, references, performance optimization, and reusable logic**.

If you're preparing for a Senior Frontend Engineer interview, you should understand not just what each hook does, but also:

- Why the hook exists.
- When to use it.
- What happens internally during rendering.
- Common mistakes and performance implications.
- How to explain it in an interview.
- Real-world scenarios where it is useful.

I'll use **JavaScript** in the examples and progress from fundamentals to advanced hooks.

# 1. Complete React Hooks overview

React provides these built-in hooks.

| Category | Hooks | Purpose |
|---|---|---|
| State | `useState` | Manage component state |
| State | `useReducer` | Manage complex state transitions |
| Context | `useContext` | Consume context values |
| References | `useRef` | Store mutable values without rendering |
| References | `useImperativeHandle` | Customize exposed ref methods |
| Effects | `useEffect` | Synchronize with external systems |
| Effects | `useLayoutEffect` | Run effects before browser repaint |
| Effects | `useInsertionEffect` | Insert styles before layout effects |
| Performance | `useMemo` | Cache calculated values |
| Performance | `useCallback` | Cache function references |
| Performance | `memo` | Skip unnecessary component renders |
| Advanced | `useTransition` | Mark updates as non-urgent |
| Advanced | `useDeferredValue` | Defer updating a value |
| Advanced | `useId` | Generate stable IDs |
| Advanced | `useSyncExternalStore` | Subscribe to external stores |
| Advanced | `useDebugValue` | Display custom hook debug information |
| React 19 | `use` | Read resources such as promises and context |
| React 19 | `useActionState` | Manage Action state |
| React 19 | `useOptimistic` | Optimistically update UI |
| React 19 | `useFormStatus` | Read parent form submission status |

There are also React DOM form-related hooks such as `useFormStatus`.

Let's understand them one by one.

---

# 2. useState – Managing component state

<badge color="success">Fundamental – Must know</badge>

`useState` allows a functional component to store and update data.

### Example: Counter

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  function increment() {
    setCount(count + 1);
  }

  return (
    <div>
      <h2>Count: {count}</h2>
      <button onClick={increment}>
        Increment
      </button>
    </div>
  );
}
```

### Understand the syntax

```js
const [count, setCount] = useState(0);
```

- `count`: Current state value.
- `setCount`: Function to update the state.
- `0`: Initial state.

Whenever you update the state, React schedules a re-render.

### Important: Functional state updates

Consider this:

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  function increment() {
    setCount(count + 1);
    setCount(count + 1);
    setCount(count + 1);
  }

  return (
    <button onClick={increment}>
      {count}
    </button>
  );
}
```

What do you expect?

You might expect `3`, but the result is `1`.

Why?

All three calls use the same `count` value from the current render.

**Correct implementation:**

```js
function increment() {
  setCount(prev => prev + 1);
  setCount(prev => prev + 1);
  setCount(prev => prev + 1);
}
```

Now React processes the updates sequentially:

1. 0 → 1
2. 1 → 2
3. 2 → 3

<badge color="success">Interview concept</badge> Understand state snapshots, batching, and functional updates.

### Real-world example: Search input

```jsx
function Search() {
  const [search, setSearch] = useState("");

  return (
    <>
      <input
        value={search}
        onChange={(e) => setSearch(e.target.value)}
        placeholder="Search products"
      />

      <p>Searching for: {search}</p>
    </>
  );
}
```

**When to use:** Counters, forms, toggles, dropdowns, tabs, filters, and UI state.

---

# 3. useEffect – Synchronizing with external systems

<badge color="success">Fundamental – Very important</badge>

`useEffect` allows you to synchronize a component with external systems.

Examples:
- API requests.
- Event listeners.
- Timers.
- WebSocket connections.
- Browser APIs.

### Basic syntax

```jsx
useEffect(() => {
  // Effect logic

  return () => {
    // Cleanup logic
  };
}, [dependencies]);
```

There are three common dependency configurations.

### Case 1: No dependency array

```jsx
useEffect(() => {
  console.log("Effect executed");
});
```

Runs after every committed render.

### Case 2: Empty dependency array

```jsx
useEffect(() => {
  console.log("Component mounted");
}, []);
```

Runs after the initial mount.

In development Strict Mode, React may run an additional setup and cleanup cycle to help detect bugs.

### Case 3: Dependency array

```jsx
useEffect(() => {
  console.log("User ID changed");
}, [userId]);
```

Runs after the initial mount and when `userId` changes.

## Real-world example: Fetch API

```jsx
import { useEffect, useState } from "react";

function Users() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const controller = new AbortController();

    async function fetchUsers() {
      try {
        const response = await fetch(
          "https://jsonplaceholder.typicode.com/users",
          { signal: controller.signal }
        );

        if (!response.ok) {
          throw new Error("Request failed");
        }

        const data = await response.json();
        setUsers(data);
      } catch (error) {
        if (error.name !== "AbortError") {
          console.error(error);
        }
      } finally {
        if (!controller.signal.aborted) {
          setLoading(false);
        }
      }
    }

    fetchUsers();

    return () => controller.abort();
  }, []);

  if (loading) return <p>Loading...</p>;

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

### What is cleanup?

When the component unmounts, React runs the cleanup function.

It is also run before an effect is re-executed because its dependencies changed.

Common cleanup scenarios:

```jsx
useEffect(() => {
  const interval = setInterval(() => {
    console.log("Running...");
  }, 1000);

  return () => clearInterval(interval);
}, []);
```

Without cleanup, you could have timers or subscriptions continuing after the component no longer needs them.

### Important interview question

**What's the difference between useEffect and event handlers?**

- Event handlers respond to specific user interactions.
- Effects synchronize with external systems after rendering.

Don't use `useEffect` just to calculate something that can be calculated during rendering.

---

# 4. useContext – Sharing data across components

<badge color="success">Fundamental – Very important</badge>

`useContext` allows components to access shared data without passing props through every intermediate component.

This solves a problem called **prop drilling**.

### Without Context

Imagine this component structure:

```text
App
 └── Dashboard
      └── Profile
           └── UserDetails
```

You need to pass user information through every component.

### With Context

```jsx
import {
  createContext,
  useContext
} from "react";

const UserContext = createContext(null);

function App() {
  const user = {
    name: "Akram",
    role: "Software Engineer"
  };

  return (
    <UserContext.Provider value={user}>
      <Dashboard />
    </UserContext.Provider>
  );
}

function Dashboard() {
  return <Profile />;
}

function Profile() {
  return <UserDetails />;
}

function UserDetails() {
  const user = useContext(UserContext);

  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.role}</p>
    </div>
  );
}
```

### Real-world use cases

- Authentication information.
- Theme management.
- Language preferences.
- Application-wide configuration.

**Important interview point:** When a context value changes, components consuming that context are updated. Context is not automatically a replacement for a dedicated state management library.

---

# 5. useRef – Accessing DOM elements and storing mutable values

<badge color="success">Fundamental – Very important</badge>

`useRef` returns a mutable object with a `current` property.

Unlike state, changing `ref.current` does not trigger a re-render.

It has two major use cases.

### Use case 1: Access DOM elements

```jsx
import { useRef } from "react";

function SearchInput() {
  const inputRef = useRef(null);

  function handleFocus() {
    inputRef.current.focus();
  }

  return (
    <>
      <input ref={inputRef} />

      <button onClick={handleFocus}>
        Focus Input
      </button>
    </>
  );
}
```

Here:

1. `useRef(null)` creates a reference.
2. React assigns the actual DOM input to `inputRef.current`.
3. You can call DOM methods such as `.focus()`.

### Use case 2: Store values without rendering

```jsx
function Timer() {
  const intervalRef = useRef(null);

  function startTimer() {
    intervalRef.current = setInterval(() => {
      console.log("Timer running");
    }, 1000);
  }

  function stopTimer() {
    clearInterval(intervalRef.current);
  }

  return (
    <>
      <button onClick={startTimer}>Start</button>
      <button onClick={stopTimer}>Stop</button>
    </>
  );
}
```

### useState vs useRef

| Feature | useState | useRef |
|---|---|---|
| Stores value | Yes | Yes |
| Triggers re-render | Yes, when value changes | No |
| Mutable directly | No, use setter | Yes |
| Typical use | UI data | DOM and mutable values |

**Interview question:** Why shouldn't you use `useRef` for data that needs to appear in the UI?

Because updating `ref.current` does not trigger React to render again.

---

# 6. useMemo – Memoizing expensive calculations

<badge color="warning">Performance optimization</badge>

`useMemo` caches the result of a calculation between renders.

It recalculates only when its dependencies change.

### Example: Expensive calculation

```jsx
import { useMemo, useState } from "react";

function ProductList({ products }) {
  const [search, setSearch] = useState("");
  const [count, setCount] = useState(0);

  const filteredProducts = useMemo(() => {
    console.log("Filtering products");

    return products.filter(product =>
      product.name
        .toLowerCase()
        .includes(search.toLowerCase())
    );
  }, [products, search]);

  return (
    <>
      <input
        value={search}
        onChange={e => setSearch(e.target.value)}
      />

      <button onClick={() => setCount(c => c + 1)}>
        Count: {count}
      </button>

      {filteredProducts.map(product => (
        <p key={product.id}>{product.name}</p>
      ))}
    </>
  );
}
```

When `count` changes, React renders again, but it can reuse the cached filtered list because `products` and `search` haven't changed.

### Without useMemo

```js
const filteredProducts = products.filter(...);
```

The filtering calculation runs on every render.

### When should you use it?

- Expensive calculations.
- Large list filtering.
- Complex transformations.
- Maintaining stable object references for memoized children.

**Important:** Don't use `useMemo` everywhere. It introduces complexity and is not necessary for inexpensive calculations.

---

# 7. useCallback – Memoizing function references

<badge color="warning">Performance optimization</badge>

`useCallback` caches a function definition between renders until its dependencies change.

### Example

```jsx
import {
  useState,
  useCallback,
  memo
} from "react";

const Child = memo(function Child({ onClick }) {
  console.log("Child rendered");

  return (
    <button onClick={onClick}>
      Click Child
    </button>
  );
});

function Parent() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState("");

  const handleClick = useCallback(() => {
    console.log("Button clicked");
  }, []);

  return (
    <>
      <button onClick={() => setCount(c => c + 1)}>
        Count: {count}
      </button>

      <input
        value={name}
        onChange={e => setName(e.target.value)}
      />

      <Child onClick={handleClick} />
    </>
  );
}
```

### Why useCallback?

Normally, every render creates a new function:

```js
const handleClick = () => {
  console.log("Clicked");
};
```

Even if the function's logic is unchanged, its reference is different.

This can cause a memoized child to render again because its function prop changed.

With `useCallback`, React can reuse the same function reference.

### useMemo vs useCallback

| useMemo | useCallback |
|---|---|
| Caches a calculated value | Caches a function reference |
| Returns calculation result | Returns function |
| `useMemo(() => value, deps)` | `useCallback(() => {}, deps)` |

Conceptually:

```js
useCallback(fn, deps)
```

is similar to:

```js
useMemo(() => fn, deps)
```

### Senior-level interview point

`useCallback` is most useful when function identity matters, such as:

- Passing callbacks to memoized children.
- Using callbacks as dependencies of other hooks.
- Maintaining stable references for certain integrations.

It doesn't automatically make the function execute faster.

---

# 8. useReducer – Managing complex state

<badge color="success">Important for senior interviews</badge>

`useReducer` is an alternative to `useState`.

It is particularly useful when state transitions are complex or multiple actions modify the same state.

### Example: Shopping cart

```jsx
import { useReducer } from "react";

const initialState = {
  cart: [],
  total: 0
};

function reducer(state, action) {
  switch (action.type) {
    case "ADD_ITEM": {
      const cart = [...state.cart, action.payload];

      return {
        ...state,
        cart,
        total: cart.reduce(
          (sum, item) => sum + item.price,
          0
        )
      };
    }

    case "REMOVE_ITEM": {
      const cart = state.cart.filter(
        item => item.id !== action.payload
      );

      return {
        ...state,
        cart,
        total: cart.reduce(
          (sum, item) => sum + item.price,
          0
        )
      };
    }

    default:
      return state;
  }
}

function ShoppingCart() {
  const [state, dispatch] = useReducer(
    reducer,
    initialState
  );

  const product = {
    id: 1,
    name: "Laptop",
    price: 50000
  };

  return (
    <>
      <button
        onClick={() =>
          dispatch({
            type: "ADD_ITEM",
            payload: product
          })
        }
      >
        Add Product
      </button>

      <h3>Total: ₹{state.total}</h3>

      {state.cart.map(item => (
        <div key={item.id}>
          {item.name}

          <button
            onClick={() =>
              dispatch({
                type: "REMOVE_ITEM",
                payload: item.id
              })
            }
          >
            Remove
          </button>
        </div>
      ))}
    </>
  );
}
```

### Understand the flow

<box border radius="lg" padding={3} gap={2}>
  <box background="rgba(59,130,246,0.10)" padding={3} radius="md" align="center">
    **User interaction**

    <text color="secondary" size="xs">Click Add Product</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <box background="rgba(16,185,129,0.10)" padding={3} radius="md" align="center">
    **dispatch(action)**

    <text color="secondary" size="xs">ADD_ITEM + product payload</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <box background="rgba(168,85,247,0.10)" padding={3} radius="md" align="center">
    **Reducer function**

    <text color="secondary" size="xs">Calculates the next state</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <box background="rgba(245,158,11,0.10)" padding={3} radius="md" align="center">
    **New state**

    <text color="secondary" size="xs">React renders updated UI</text>
  </box>
</box>

### useState vs useReducer

Use `useState` when:
- State is simple.
- Updates are straightforward.
- Few independent values exist.

Use `useReducer` when:
- Multiple actions update related state.
- State transitions have complex rules.
- You want centralized, testable update logic.

---

# 9. useLayoutEffect – Measuring DOM before repaint

`useLayoutEffect` is similar to `useEffect`, but its code runs after React commits DOM changes and before the browser repaints.

### Example: Measuring an element

```jsx
import {
  useRef,
  useState,
  useLayoutEffect
} from "react";

function Tooltip() {
  const tooltipRef = useRef(null);
  const [height, setHeight] = useState(0);

  useLayoutEffect(() => {
    const rect =
      tooltipRef.current.getBoundingClientRect();

    setHeight(rect.height);
  }, []);

  return (
    <div ref={tooltipRef}>
      Tooltip height: {height}px
    </div>
  );
}
```

### Difference

| useEffect | useLayoutEffect |
|---|---|
| Runs after commit, generally after paint | Runs after commit, before paint |
| Doesn't block browser painting in normal cases | Blocks painting until it finishes |
| Preferred for most effects | Preferred for layout measurements and synchronous visual corrections |

**Interview example:** You need to measure a tooltip and position it before the user sees it. `useLayoutEffect` can prevent visible positioning flicker.

---

# 10. useImperativeHandle – Exposing custom methods through refs

This hook lets a child component control which methods or values are exposed to its parent through a ref.

### Example

```jsx
import {
  useRef,
  useImperativeHandle,
  forwardRef
} from "react";

const CustomInput = forwardRef(function CustomInput(
  props,
  ref
) {
  const inputRef = useRef(null);

  useImperativeHandle(ref, () => ({
    focus() {
      inputRef.current.focus();
    },

    clear() {
      inputRef.current.value = "";
    }
  }), []);

  return <input ref={inputRef} />;
});

function App() {
  const inputRef = useRef(null);

  return (
    <>
      <CustomInput ref={inputRef} />

      <button onClick={() => inputRef.current.focus()}>
        Focus
      </button>

      <button onClick={() => inputRef.current.clear()}>
        Clear
      </button>
    </>
  );
}
```

The parent can call `focus()` and `clear()` without accessing the actual input DOM node.

**React 19 note:** A component can receive `ref` as a prop, so `forwardRef` is no longer necessary for new React 19 components. You will still encounter `forwardRef` in existing codebases.

Use this hook sparingly. React generally favors declarative props over imperative APIs.

---

# 11. useId – Generating unique IDs

Useful for accessibility and associating form labels with inputs.

```jsx
import { useId } from "react";

function PasswordInput() {
  const id = useId();

  return (
    <>
      <label htmlFor={id}>
        Password
      </label>

      <input id={id} type="password" />
    </>
  );
}
```

React generates an ID that remains stable across renders and supports server/client rendering.

**Use cases:**
- Form accessibility.
- Label-input relationships.
- ARIA attributes.

Don't use `useId` to generate list keys. Use stable data IDs instead.

---

# 12. useTransition – Non-urgent state updates

<badge color="warning">Advanced</badge>

React can prioritize urgent updates over non-urgent updates.

For example:
- Urgent: Typing into a search input.
- Non-urgent: Rendering thousands of filtered results.

### Example

```jsx
import {
  useState,
  useTransition
} from "react";

function Search({ items }) {
  const [input, setInput] = useState("");
  const [query, setQuery] = useState("");

  const [isPending, startTransition] =
    useTransition();

  function handleChange(e) {
    const value = e.target.value;

    setInput(value);

    startTransition(() => {
      setQuery(value);
    });
  }

  const filtered = items.filter(item =>
    item.toLowerCase().includes(query.toLowerCase())
  );

  return (
    <>
      <input
        value={input}
        onChange={handleChange}
      />

      {isPending && <p>Updating results...</p>}

      {filtered.map(item => (
        <p key={item}>{item}</p>
      ))}
    </>
  );
}
```

### Understand the concept

`startTransition` tells React that the update is non-urgent.

React can prioritize more urgent work, such as typing, while preparing the transition update.

Important:
- It does not make the underlying calculation faster.
- It does not move work to another thread.
- `isPending` indicates whether the transition is pending.

---

# 13. useDeferredValue – Deferring expensive UI updates

Similar goal to `useTransition`, but the API is different.

`useDeferredValue` lets a value lag behind its latest value when rendering is expensive.

### Example

```jsx
import {
  useState,
  useDeferredValue,
  memo
} from "react";

const ProductList = memo(function ProductList({
  query,
  products
}) {
  const filtered = products.filter(product =>
    product.name.toLowerCase().includes(
      query.toLowerCase()
    )
  );

  return filtered.map(product => (
    <p key={product.id}>{product.name}</p>
  ));
});

function Search({ products }) {
  const [query, setQuery] = useState("");

  const deferredQuery = useDeferredValue(query);

  return (
    <>
      <input
        value={query}
        onChange={e => setQuery(e.target.value)}
      />

      <ProductList
        query={deferredQuery}
        products={products}
      />
    </>
  );
}
```

### useTransition vs useDeferredValue

| useTransition | useDeferredValue |
|---|---|
| Marks state updates as transitions | Defers a value |
| You control the state update | You provide a value that can lag |
| Gives `isPending` | Doesn't directly provide `isPending` |

Use them when rendering expensive UI should not interfere with urgent interactions.

---

# 14. useDebugValue – Debugging custom hooks

This hook adds a descriptive label to a custom hook in React Developer Tools.

```jsx
import {
  useState,
  useDebugValue
} from "react";

function useOnlineStatus() {
  const [online, setOnline] = useState(true);

  useDebugValue(
    online ? "Online" : "Offline"
  );

  return online;
}
```

It is mainly useful when building reusable custom hooks for a team or library.

It does not affect the UI.

---

# 15. useSyncExternalStore – Subscribing to external stores

<badge color="warning">Advanced – Senior-level concept</badge>

This hook is used when your React component needs to subscribe to state managed outside React.

Examples:
- Browser APIs.
- External state stores.
- Custom event-based stores.
- Third-party libraries.

### Example: Browser online status

```jsx
import { useSyncExternalStore } from "react";

function subscribe(callback) {
  window.addEventListener("online", callback);
  window.addEventListener("offline", callback);

  return () => {
    window.removeEventListener("online", callback);
    window.removeEventListener("offline", callback);
  };
}

function getSnapshot() {
  return navigator.onLine;
}

function getServerSnapshot() {
  return true;
}

function OnlineStatus() {
  const isOnline = useSyncExternalStore(
    subscribe,
    getSnapshot,
    getServerSnapshot
  );

  return (
    <h2>
      {isOnline ? "Online" : "Offline"}
    </h2>
  );
}
```

### How does it work?

1. `subscribe` registers a listener.
2. `getSnapshot` returns the current store value.
3. React checks the snapshot for changes.
4. React updates the component when the store changes.

This hook helps React read external stores consistently, including with concurrent rendering.

---

# 16. useInsertionEffect – Inserting styles

This is a specialized hook primarily intended for CSS-in-JS library authors.

It runs before layout effects, allowing style insertion at the appropriate time.

```jsx
useInsertionEffect(() => {
  const style = document.createElement("style");

  style.textContent = `
    .dynamic-class {
      color: red;
    }
  `;

  document.head.appendChild(style);

  return () => {
    style.remove();
  };
}, []);
```

You generally should not use this in application components.

For normal DOM measurement, use `useLayoutEffect`; for most other synchronization, use `useEffect`.

---

# 17. React 19 Hooks

React 19 introduced additional hooks that are particularly useful for modern application development.

## 17.1 use – Reading promises and context

`use` lets a component read a resource, such as a Promise or Context.

Unlike most hooks, `use` can be called inside conditions and loops.

### Example: Reading a Promise

```jsx
import { use, Suspense } from "react";

function UserDetails({ userPromise }) {
  const user = use(userPromise);

  return <h2>{user.name}</h2>;
}

function App({ userPromise }) {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <UserDetails userPromise={userPromise} />
    </Suspense>
  );
}
```

When the Promise is pending, React suspends rendering and displays the Suspense fallback.

When it resolves, React renders the user details.

When it rejects, an Error Boundary can handle the error.

Important: The Promise should be created outside the component or cached appropriately. Creating a new Promise during every render can cause repeated suspension.

### Reading Context using use

```jsx
import { use } from "react";

function UserProfile({ UserContext }) {
  const user = use(UserContext);

  return <h2>{user.name}</h2>;
}
```

You can use `useContext` for the same ordinary context-reading scenario. `use` provides additional flexibility when conditional reading is needed.

## 17.2 useActionState – Managing form actions

This hook manages the result and pending state of an Action.

It is useful for forms that submit data to a server.

### Example

```jsx
import { useActionState } from "react";

async function submitForm(previousState, formData) {
  const name = formData.get("name");

  if (!name) {
    return {
      success: false,
      message: "Name is required"
    };
  }

  // Imagine a server request here.

  return {
    success: true,
    message: `Welcome ${name}`
  };
}

function RegistrationForm() {
  const [state, formAction, isPending] =
    useActionState(submitForm, {
      success: false,
      message: ""
    });

  return (
    <form action={formAction}>
      <input name="name" placeholder="Your name" />

      <button disabled={isPending}>
        {isPending ? "Submitting..." : "Submit"}
      </button>

      <p>{state.message}</p>
    </form>
  );
}
```

### Return values

```js
const [state, formAction, isPending] =
  useActionState(action, initialState);
```

- `state`: Latest action result.
- `formAction`: Function to attach to a form.
- `isPending`: Whether the action is pending.

## 17.3 useOptimistic – Optimistic UI updates

Imagine a user posts a comment.

Normally:

1. User clicks Submit.
2. Request goes to the server.
3. Server responds.
4. Comment appears.

This can feel slow.

Optimistic UI updates the interface immediately while the request is still running.

### Example: Like button

```jsx
import {
  useState,
  useOptimistic,
  startTransition
} from "react";

function LikeButton() {
  const [likes, setLikes] = useState(10);

  const [optimisticLikes, addOptimisticLike] =
    useOptimistic(
      likes,
      (currentLikes, increment) =>
        currentLikes + increment
    );

  async function handleLike() {
    startTransition(async () => {
      addOptimisticLike(1);

      try {
        await new Promise(resolve =>
          setTimeout(resolve, 1000)
        );

        setLikes(current => current + 1);
      } catch (error) {
        console.error(error);
      }
    });
  }

  return (
    <button onClick={handleLike}>
      ❤️ {optimisticLikes}
    </button>
  );
}
```

### What happens?

- Initial server-confirmed likes: 10.
- User clicks Like.
- UI immediately displays 11.
- Server operation completes.
- Actual state becomes 11.
- Optimistic state settles to the confirmed state.

If the action fails without updating the actual state, React reverts to the confirmed value.

**Real-world applications:**
- Social media likes.
- Comments.
- Shopping cart updates.
- Following/unfollowing.
- Messaging interfaces.

## 17.4 useFormStatus – Tracking form submission

This is a React DOM hook, imported from `react-dom`.

It allows a component inside a form to access its parent's submission status.

### Example

```jsx
import { useFormStatus } from "react-dom";

function SubmitButton() {
  const { pending } = useFormStatus();

  return (
    <button disabled={pending}>
      {pending ? "Saving..." : "Save"}
    </button>
  );
}

function ProfileForm() {
  async function saveProfile(formData) {
    await new Promise(resolve =>
      setTimeout(resolve, 2000)
    );

    console.log(formData.get("name"));
  }

  return (
    <form action={saveProfile}>
      <input name="name" />

      <SubmitButton />
    </form>
  );
}
```

Important: `SubmitButton` must be a descendant of the form whose status it reads. Calling `useFormStatus` in the component that renders the form itself will not read that form's submission status.

---

# 18. Custom Hooks – Building reusable logic

<badge color="success">Extremely important for senior engineers</badge>

A custom hook is a JavaScript function that starts with `use` and can use other React hooks.

It allows you to reuse stateful logic across components.

### Example: useDebounce

Imagine a search API that gets called every time the user types.

You don't want to call it for every keystroke.

You can create a reusable debounce hook.

```jsx
import {
  useState,
  useEffect
} from "react";

function useDebounce(value, delay = 500) {
  const [debouncedValue, setDebouncedValue] =
    useState(value);

  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}
```

Use it in a component:

```jsx
function Search() {
  const [search, setSearch] = useState("");

  const debouncedSearch =
    useDebounce(search, 500);

  useEffect(() => {
    if (!debouncedSearch) return;

    console.log("API call:", debouncedSearch);
  }, [debouncedSearch]);

  return (
    <input
      value={search}
      onChange={e => setSearch(e.target.value)}
      placeholder="Search..."
    />
  );
}
```

### More useful custom hooks to build

| Custom hook | Purpose |
|---|---|
| `useDebounce` | Delay updates |
| `useThrottle` | Limit execution frequency |
| `useLocalStorage` | Persist state in browser storage |
| `useFetch` | Reusable data fetching |
| `usePrevious` | Access previous committed value |
| `useWindowSize` | Track viewport dimensions |
| `useOnlineStatus` | Track connectivity |
| `useClickOutside` | Detect outside clicks |
| `useMediaQuery` | Responsive behavior |
| `useIntersectionObserver` | Detect visibility in viewport |

One important distinction: custom hooks share logic, not automatically the same state instance. Each component calling a custom hook gets its own hook state unless that hook connects to a shared store or context.

---

# 19. Rules of Hooks

<badge color="danger">Critical interview topic</badge>

React has two important rules.

### Rule 1: Only call hooks at the top level

Incorrect:

```jsx
function App({ isLoggedIn }) {
  if (isLoggedIn) {
    const [user, setUser] = useState(null);
  }
}
```

Correct:

```jsx
function App({ isLoggedIn }) {
  const [user, setUser] = useState(null);

  if (!isLoggedIn) {
    return <p>Please login</p>;
  }

  return <p>{user?.name}</p>;
}
```

Why?

React relies on the order of hook calls to associate hook state with the correct component.

If you conditionally call hooks, that order can change between renders.

### Rule 2: Only call hooks from React functions

Allowed:
- Functional components.
- Custom hooks.

Not allowed:
- Ordinary JavaScript utility functions.
- Class components.
- Event handlers.
- Conditions, loops, or nested functions for ordinary hooks.

The special React `use` API is an exception to the top-level restriction: it can be called conditionally and in loops, but still only inside a component or custom hook.

---

# 20. useMemo vs useCallback vs React.memo

This is one of the most frequently asked Senior Frontend interview topics.

Let's understand them together.

Imagine:

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  const user = {
    name: "Akram"
  };

  const handleClick = () => {
    console.log("Clicked");
  };

  return (
    <Child
      user={user}
      onClick={handleClick}
    />
  );
}
```

Every time the parent renders:

- A new `user` object is created.
- A new `handleClick` function is created.
- A normal child can render again.

We can optimize this:

```jsx
const Child = memo(function Child({ user, onClick }) {
  console.log("Child rendered");

  return (
    <button onClick={onClick}>
      {user.name}
    </button>
  );
});

function Parent() {
  const [count, setCount] = useState(0);

  const user = useMemo(() => ({
    name: "Akram"
  }), []);

  const handleClick = useCallback(() => {
    console.log("Clicked");
  }, []);

  return (
    <>
      <button onClick={() => setCount(c => c + 1)}>
        {count}
      </button>

      <Child
        user={user}
        onClick={handleClick}
      />
    </>
  );
}
```

| Feature | What it optimizes |
|---|---|
| `useMemo` | Calculated values |
| `useCallback` | Function references |
| `memo` | Component rendering when props are unchanged |

`memo` is a component-level API, not a hook.

**Senior-level note:** React Compiler can automatically optimize many values, functions, and components. Therefore, manual memoization should be based on actual needs rather than applied everywhere.

---

# 21. useEffectEvent – Separating event logic from effect dependencies

This is an important newer React API.

`useEffectEvent` lets you extract non-reactive event logic from an Effect.

It is useful when you want an Effect to respond to certain dependencies, but access the latest values of other props or state without re-running the Effect because of them.

### Example: Chat room notifications

```jsx
import {
  useEffect,
  useEffectEvent
} from "react";

function ChatRoom({ roomId, theme }) {
  const onConnected = useEffectEvent(() => {
    console.log(
      `Connected to ${roomId} using ${theme} theme`
    );
  });

  useEffect(() => {
    const connection = createConnection(roomId);

    connection.connect();

    connection.on("connected", () => {
      onConnected();
    });

    return () => connection.disconnect();
  }, [roomId]);

  return <h2>Room: {roomId}</h2>;
}
```

Here:

- Changing `roomId` reconnects to the new room.
- Changing `theme` does not reconnect.
- The event callback can read the latest theme.

Important:
- Effect Events are intended to be called from Effects or other Effect Events.
- They should not be used as ordinary event handlers.
- They should not be used to hide genuine dependencies.

---

# 22. Complete React Hooks cheat sheet

Here is a consolidated reference you can use while preparing for interviews.

| Hook | Main purpose | Priority |
|---|---|---|
| `useState` | Component state | <badge color="success">Must know</badge> |
| `useEffect` | External synchronization | <badge color="success">Must know</badge> |
| `useContext` | Shared context | <badge color="success">Must know</badge> |
| `useRef` | DOM and mutable references | <badge color="success">Must know</badge> |
| `useMemo` | Cache calculations | <badge color="success">Must know</badge> |
| `useCallback` | Cache functions | <badge color="success">Must know</badge> |
| `useReducer` | Complex state | <badge color="success">Must know</badge> |
| `useLayoutEffect` | Pre-paint DOM work | <badge color="warning">Advanced</badge> |
| `useImperativeHandle` | Expose imperative methods | <badge color="warning">Advanced</badge> |
| `useId` | Stable accessibility IDs | Medium |
| `useTransition` | Non-urgent updates | <badge color="warning">Advanced</badge> |
| `useDeferredValue` | Defer expensive UI | <badge color="warning">Advanced</badge> |
| `useSyncExternalStore` | External store subscriptions | <badge color="warning">Advanced</badge> |
| `useDebugValue` | Custom hook debugging | Low |
| `useInsertionEffect` | CSS-in-JS style insertion | Low |
| `useEffectEvent` | Non-reactive Effect logic | <badge color="warning">Advanced</badge> |
| `use` | Read resources and context | React 19+ |
| `useActionState` | Manage Action state | React 19+ |
| `useOptimistic` | Optimistic UI | React 19+ |
| `useFormStatus` | Form submission status | React DOM 19+ |

# 23. How to prepare for Senior Frontend interviews

Knowing the definitions is not enough. You should be able to explain the underlying behavior and implement these hooks in practical scenarios.

I recommend the following learning order.

<box border radius="lg" padding={3} gap={3}>
  **Phase 1 – Core hooks**

  <text color="secondary" size="xs">Foundation</text>
  {@body const tasks = [{name:"useState and state batching",day:"Day 1"},{name:"useEffect and cleanup",day:"Day 1"},{name:"useContext and useReducer",day:"Day 2"},{name:"useRef and DOM manipulation",day:"Day 2"}]}
  {@body const [done,setDone] = DIL.useState([])}
  {#each tasks as task,i}
    <row align="center">
      <checkbox checked={done.includes(i)} onChange={v=>setDone(old=>v?[...old,i]:old.filter(x=>x!==i))}/>
      <box flex="1">
        **{task.name}**
        <text color="secondary" size="xs">{task.day}</text>
      </box>
    </row>
  {/each}
  <divider color="subtle"/>
  **Phase 2 – Performance**

  - useMemo and useCallback
  - React.memo and referential equality
  - React rendering and reconciliation
  - Avoiding unnecessary renders

  <divider color="subtle"/>
  **Phase 3 – Advanced React**

  - useLayoutEffect and useImperativeHandle
  - useTransition and useDeferredValue
  - useSyncExternalStore
  - Custom hooks and useEffectEvent

  <divider color="subtle"/>
  **Phase 4 – React 19**

  - use and Suspense
  - useActionState
  - useOptimistic
  - useFormStatus
</box>

# 24. Senior React interview questions

These are the questions I would prioritize for your preparation.

{@body const questions = [{q:"Why does useState sometimes return an unexpected value when called multiple times?",a:"Because state is a snapshot for the current render. Use functional updates when the next value depends on the previous value."},{q:"Why can useEffect cause an infinite loop?",a:"An Effect updates state, triggering another render, and its dependencies change again or are missing."},{q:"What is a stale closure in React?",a:"A callback captures values from the render in which it was created. It can continue using outdated values if dependencies or callback design are incorrect."},{q:"Why does React Strict Mode run an Effect twice in development?",a:"React performs an extra setup-cleanup-setup cycle to expose missing cleanup and unsafe synchronization logic."},{q:"What is the difference between useMemo and useCallback?",a:"useMemo caches a calculation result; useCallback caches a function reference."},{q:"Why does React.memo not always prevent re-renders?",a:"It performs shallow prop comparison by default. New object and function references can make props appear changed. Context changes and local state updates can also trigger renders."},{q:"Can you call useEffect conditionally?",a:"No. Ordinary hooks must be called at the top level to preserve hook call order."},{q:"What is the difference between useEffect and useLayoutEffect?",a:"useEffect runs after commit, generally after paint; useLayoutEffect runs after commit but before repaint."},{q:"When would you use useReducer instead of useState?",a:"When multiple related state transitions have complex logic and benefit from a centralized reducer."},{q:"How would you optimize a search interface with 50,000 records?",a:"Debounce input, defer non-urgent rendering, memoize genuinely expensive calculations, virtualize the list, and consider server-side search."}]}
{@body const [revealed,setRevealed] = DIL.useState([])}
<box border radius="lg" padding={3} gap={3}>
  <row align="center" justify="between">
    **Interview practice**
    <badge color="info">{revealed.length}/{questions.length} explored</badge>
  </row>
  {#each questions as item,i}
    <box gap={2}>
      **{i+1}. {item.q}**
      {#if revealed.includes(i)}
        <box background="surface-secondary" radius="md" padding={3}>
          <text color="success" weight="semibold" size="xs">ANSWER</text>
          {item.a}
        </box>
        <button size="sm" color="secondary" variant="ghost" onClick={()=>setRevealed(old=>old.filter(x=>x!==i))}>Hide answer</button>
      {:else}
        <button size="sm" color="secondary" variant="outline" block onClick={()=>setRevealed(old=>[...old,i])}>Reveal answer</button>
      {/if}
    </box>
    {#if i!==questions.length-1}
      <divider color="subtle"/>
    {/if}
  {/each}
</box>

## My recommendation

For a Senior Frontend Engineer interview, spend the most time on these five areas:

1. `useState` – State snapshots, batching, closures.
2. `useEffect` – Dependency management, cleanup, stale closures.
3. `useRef` – Mutable references and DOM access.
4. `useMemo` / `useCallback` / `React.memo` – Rendering and performance.
5. Custom hooks – Designing reusable, testable logic.

**The next important topic to master is React's rendering lifecycle:** how a state update triggers rendering, reconciliation, commit, and browser painting. Once you understand that, most hooks become much easier to reason about.

---

### 🧑 User • *01:30:18*

what are the hooks are not coverd ?

---

### 🤖 Assistant (`gpt-6`) • *01:30:19*

The previous guide covered most commonly used React hooks, but a few details and specialized hooks/APIs deserve clarification.

As of React 19, here's the coverage audit.

## 1. Hooks and APIs not fully covered

| Hook / API | Status | What was missing |
|---|---|---|
| `useEffectEvent` | Partially covered | Advanced dependency behavior and limitations |
| `use` | Partially covered | Conditional usage, Promise caching, error handling |
| `useActionState` | Partially covered | Server Actions, async errors, previous state |
| `useOptimistic` | Partially covered | Optimistic updates with real server requests |
| `useFormStatus` | Covered | Additional form status properties |
| `useSyncExternalStore` | Covered | Subscription consistency and external store implementation |
| `useInsertionEffect` | Covered | CSS-in-JS integration details |
| `useDebugValue` | Covered | Formatting functions and debugging custom hooks |
| `useImperativeHandle` | Covered | React 19 ref-as-prop migration |

## 2. Important details missing from the previous guide

These aren't separate built-in hooks, but they are essential React concepts:

1. Lazy initialization with `useState`.
2. Lazy initialization with `useReducer`.
3. `useReducer` initializer function.
4. State preservation and resetting using component keys.
5. Effect dependency comparison using `Object.is`.
6. Effect cleanup and race-condition handling.
7. Stale closures and functional updates.
8. `useRef` callback refs and React 19 callback-ref cleanup.
9. `useMemo` and `useCallback` dependency behavior.
10. Suspense and Error Boundaries.
11. React Compiler and automatic memoization.
12. Rules of Hooks and the special exception for `use`.

## 3. Other React-related APIs worth learning

These are not hooks, but frequently appear in advanced React interviews.

| API | Purpose |
|---|---|
| `memo` | Component memoization |
| `forwardRef` | Forward refs (legacy pattern in React 19) |
| `lazy` | Lazy-load components |
| `Suspense` | Handle suspended rendering |
| `createContext` | Create context |
| `startTransition` | Mark updates as non-urgent |
| `useTransition` | Hook for transition state |
| `flushSync` | Force synchronous DOM updates |
| `createPortal` | Render outside parent DOM hierarchy |
| `createRoot` | Create a React root |
| `hydrateRoot` | Hydrate server-rendered HTML |

## 4. Let's complete your React hooks preparation

I recommend covering these remaining topics in this order:

<box border radius="lg" padding={3} gap={3}>
  <title size="lg">React Hooks – Remaining syllabus</title>
  {@body const groups=[{title:"Advanced state management",items:["Lazy initialization in useState","Advanced useReducer patterns","State preservation and component keys"]},{title:"Effects and references",items:["Stale closures and dependency arrays","Effect race conditions","Callback refs in React 19","Effect cleanup patterns"]},{title:"Performance",items:["React Compiler","Referential equality and Object.is","Advanced memoization patterns"]},{title:"React 19",items:["Advanced use() and Suspense","useActionState with server actions","useOptimistic with API requests","useFormStatus properties","useEffectEvent practical patterns"]},{title:"Architecture",items:["Custom hook design patterns","External store implementation","Suspense and Error Boundaries"]}]}
  {@body const [completed,setCompleted]=DIL.useState([])}
  <row align="center" justify="between">
    <text color="secondary" size="xs">Your learning progress</text>
    <badge color="info">{completed.length}/{groups.reduce((s,g)=>s+g.items.length,0)}</badge>
  </row>
  <box background="surface-tertiary" height="6px" radius="full" clip>
    <box background="#16A34A" height="6px" radius="full" width={`${completed.length/groups.reduce((s,g)=>s+g.items.length,0)*100}%`}/>
  </box>
  {#each groups as group}
    **{group.title}**
    {#each group.items as item}
      <checkbox checked={completed.includes(item)} onChange={v=>setCompleted(old=>v?[...old,item]:old.filter(x=>x!==item))}>{item}</checkbox>
    {/each}
    <divider color="subtle"/>
  {/each}
</box>

**My suggestion:** Don't just memorize hook definitions. For your Senior Frontend Engineer preparation, understand the React rendering model, closures, scheduling, reconciliation, and effects deeply. Those concepts are what distinguish senior-level understanding from basic React knowledge.

I can take you through the remaining syllabus with detailed JavaScript examples, internal explanations, practical coding exercises, and senior-level interview questions, one topic at a time.

---

### 🧑 User • *01:32:05*

complete the remaining syllabus

---

### 🤖 Assistant (`gpt-6`) • *01:32:53*

---

### 🤖 Assistant (`gpt-6`) • *01:32:07*

# React Advanced Hooks – Complete Remaining Syllabus

Let's complete the remaining topics from the previous guide. This will take us from intermediate React knowledge to the level expected of a Senior Frontend Engineer.

We'll use JavaScript, practical application scenarios, code examples, common mistakes, and interview questions.

The syllabus covers five areas:

1. Advanced state management.
2. Effects and references.
3. React performance and rendering.
4. React 19 features.
5. Custom hooks and React architecture.

---

# Part 1: Advanced state management

## 1. Lazy initialization in useState

First, understand the difference between these two implementations.

**Normal initialization:**

```jsx
function App() {
  const [users, setUsers] = useState(
    JSON.parse(localStorage.getItem("users") || "[]")
  );

  return <div>{users.length}</div>;
}
```

The initialization expression is evaluated whenever the component function renders, even though React only uses its result for the initial state.

**Lazy initialization:**

```jsx
function App() {
  const [users, setUsers] = useState(() => {
    console.log("Initializing state");

    return JSON.parse(
      localStorage.getItem("users") || "[]"
    );
  });

  return <div>{users.length}</div>;
}
```

React invokes the initializer to obtain the initial state rather than using a value calculated on every render.

### Why is this useful?

Imagine parsing a large JSON object from local storage.

You don't want to repeat that expensive parsing unnecessarily.

### Interview question

What is the difference between:

```js
useState(expensiveCalculation())
```

and:

```js
useState(() => expensiveCalculation())
```

**Answer:** The first evaluates the expression on every component render. The second supplies an initializer function that React uses to calculate the initial state.

Note: React Strict Mode can call initializer functions twice in development to detect accidental impurities.

---

## 2. Advanced useReducer patterns

Let's implement a more realistic state-management example.

Imagine an authentication form with these states:

- Idle
- Loading
- Success
- Error

Instead of managing four separate state variables, use a reducer.

```jsx
import { useReducer } from "react";

const initialState = {
  status: "idle",
  user: null,
  error: null
};

function authReducer(state, action) {
  switch (action.type) {
    case "LOGIN_START":
      return {
        status: "loading",
        user: null,
        error: null
      };

    case "LOGIN_SUCCESS":
      return {
        status: "success",
        user: action.payload,
        error: null
      };

    case "LOGIN_ERROR":
      return {
        status: "error",
        user: null,
        error: action.payload
      };

    case "LOGOUT":
      return initialState;

    default:
      throw new Error(
        `Unknown action: ${action.type}`
      );
  }
}

function Login() {
  const [state, dispatch] = useReducer(
    authReducer,
    initialState
  );

  async function login() {
    dispatch({ type: "LOGIN_START" });

    try {
      const response = await fetch("/api/login");

      if (!response.ok) {
        throw new Error("Login failed");
      }

      const user = await response.json();

      dispatch({
        type: "LOGIN_SUCCESS",
        payload: user
      });
    } catch (error) {
      dispatch({
        type: "LOGIN_ERROR",
        payload: error.message
      });
    }
  }

  return (
    <div>
      <button onClick={login}>Login</button>

      {state.status === "loading" && <p>Loading...</p>}
      {state.status === "success" && (
        <p>Welcome {state.user.name}</p>
      )}
      {state.status === "error" && (
        <p>{state.error}</p>
      )}
    </div>
  );
}
```

### Why is this better?

It makes state transitions explicit.

For example, your application cannot accidentally have a loading state and a previous error simultaneously if you design the reducer correctly.

### Advanced concept: Lazy initialization in useReducer

```jsx
function createInitialState(userId) {
  return {
    userId,
    permissions: [],
    loading: true
  };
}

function reducer(state, action) {
  switch (action.type) {
    case "LOAD_SUCCESS":
      return {
        ...state,
        permissions: action.payload,
        loading: false
      };

    default:
      return state;
  }
}

function App({ userId }) {
  const [state, dispatch] = useReducer(
    reducer,
    userId,
    createInitialState
  );

  return <div>{state.userId}</div>;
}
```

The third argument is an initializer function.

```js
useReducer(reducer, initialArg, init)
```

React calls `init(initialArg)` to create the initial state.

Important: Changing `userId` later does not automatically reinitialize the reducer.

---

## 3. State preservation and resetting using component keys

This is an important React rendering concept.

Consider:

```jsx
function Profile({ userId }) {
  const [name, setName] = useState("");

  return (
    <input
      value={name}
      onChange={e => setName(e.target.value)}
    />
  );
}
```

Suppose you switch from user 1 to user 2.

React can preserve the component state because the component occupies the same position in the tree with the same component type.

But perhaps you want a fresh input whenever the user changes.

### Solution: Use a key

```jsx
function App({ userId }) {
  return (
    <Profile key={userId} userId={userId} />
  );
}
```

Now when `userId` changes, React treats it as a different component identity and resets its state.

**Interview question:** How do you reset a form when switching between two users?

A component key based on user identity is often a clean solution.

---

# Part 2: Effects and references

## 4. Stale closures in React

<badge color="danger">Very important interview topic</badge>

A closure is a function that remembers variables from the scope in which it was created.

React functions are recreated on each render. Each render has its own state snapshot.

Consider this example:

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      console.log(count);
    }, 1000);

    return () => clearInterval(interval);
  }, []);

  return (
    <button onClick={() => setCount(c => c + 1)}>
      {count}
    </button>
  );
}
```

What happens?

1. Initial render: `count = 0`.
2. Effect creates an interval.
3. User clicks the button.
4. React updates count to 1.
5. Interval still logs 0.

Why?

The interval callback captured the `count` value from the initial render.

### Solution 1: Include the dependency

```jsx
useEffect(() => {
  const interval = setInterval(() => {
    console.log(count);
  }, 1000);

  return () => clearInterval(interval);
}, [count]);
```

Now React cleans up and recreates the interval when `count` changes.

### Solution 2: Use a functional state updater

If your goal is to increment state, rather than read its value:

```jsx
useEffect(() => {
  const interval = setInterval(() => {
    setCount(prev => prev + 1);
  }, 1000);

  return () => clearInterval(interval);
}, []);
```

This avoids depending on the captured state value.

### Solution 3: useEffectEvent (React 19.2+)

If you need to read the latest value without restarting the external subscription:

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  const logLatestCount = useEffectEvent(() => {
    console.log(count);
  });

  useEffect(() => {
    const interval = setInterval(() => {
      logLatestCount();
    }, 1000);

    return () => clearInterval(interval);
  }, []);

  return (
    <button onClick={() => setCount(c => c + 1)}>
      {count}
    </button>
  );
}
```

Use Effect Events only for logic originating from an Effect, not as a general way to avoid dependencies.

---

## 5. Effect dependencies and Object.is

React compares dependency values using `Object.is`.

Consider:

```jsx
function App() {
  const [count, setCount] = useState(0);

  const options = {
    roomId: "123"
  };

  useEffect(() => {
    console.log("Effect executed");
  }, [options]);

  return (
    <button onClick={() => setCount(c => c + 1)}>
      {count}
    </button>
  );
}
```

Why does the Effect execute on every render?

Because every render creates a new object.

```js
Object.is(
  { roomId: "123" },
  { roomId: "123" }
); // false
```

The objects have the same contents but different references.

### Better solution

Move the object inside the Effect:

```jsx
useEffect(() => {
  const options = {
    roomId: "123"
  };

  console.log(options);
}, []);
```

Or use a stable primitive dependency:

```jsx
useEffect(() => {
  const options = { roomId };

  connect(options);
}, [roomId]);
```

**Senior interview point:** Understand referential equality. Many unnecessary Effects and re-renders originate from unstable object and function references.

---

## 6. Effect race conditions

Consider a search interface.

The user searches for:

- React
- JavaScript

The React request takes 2 seconds.

The JavaScript request takes 500 milliseconds.

The JavaScript response arrives first, then the older React response arrives and overwrites the results.

This is a race condition.

### Solution: AbortController

```jsx
function Search({ query }) {
  const [results, setResults] = useState([]);

  useEffect(() => {
    const controller = new AbortController();

    async function search() {
      try {
        const response = await fetch(
          `/api/search?q=${encodeURIComponent(query)}`,
          { signal: controller.signal }
        );

        if (!response.ok) {
          throw new Error("Search failed");
        }

        const data = await response.json();

        setResults(data);
      } catch (error) {
        if (error.name !== "AbortError") {
          console.error(error);
        }
      }
    }

    search();

    return () => controller.abort();
  }, [query]);

  return (
    <ul>
      {results.map(item => (
        <li key={item.id}>{item.name}</li>
      ))}
    </ul>
  );
}
```

When the query changes, React runs cleanup for the previous Effect and aborts the previous request.

This prevents an obsolete request from updating the UI.

---

## 7. Callback refs in React 19

You already learned that `useRef` can access DOM elements.

But React also supports callback refs.

### Example

```jsx
function App() {
  const inputRef = useRef(null);

  const setInputRef = node => {
    if (node) {
      inputRef.current = node;
      console.log("Input mounted");
    }
  };

  return <input ref={setInputRef} />;
}
```

React calls the callback when the DOM node is attached and calls it with `null` when detached.

### React 19 cleanup support

```jsx
function App() {
  const setRef = node => {
    if (!node) return;

    console.log("Attached");

    return () => {
      console.log("Detached");
    };
  };

  return <input ref={setRef} />;
}
```

React 19 supports returning a cleanup function from callback refs.

This is useful for integrating with third-party libraries and managing DOM-related subscriptions.

---

## 8. Advanced useRef patterns

There are three important patterns beyond basic DOM access.

### A. Store previous values

```jsx
function usePrevious(value) {
  const ref = useRef();

  useEffect(() => {
    ref.current = value;
  }, [value]);

  return ref.current;
}

function Counter() {
  const [count, setCount] = useState(0);

  const previousCount = usePrevious(count);

  return (
    <>
      <p>Current: {count}</p>
      <p>Previous: {previousCount}</p>

      <button onClick={() => setCount(c => c + 1)}>
        Increment
      </button>
    </>
  );
}
```

Why does this work?

- First render: ref is undefined.
- After the Effect: ref stores the current value.
- Next render: the hook returns the previously stored value.

### B. Store a timer ID

```jsx
function Timer() {
  const timerRef = useRef(null);

  function start() {
    timerRef.current = setTimeout(() => {
      console.log("Completed");
    }, 3000);
  }

  function stop() {
    clearTimeout(timerRef.current);
  }

  return (
    <>
      <button onClick={start}>Start</button>
      <button onClick={stop}>Cancel</button>
    </>
  );
}
```

### C. Store an external instance

```jsx
function MapComponent() {
  const mapRef = useRef(null);
  const containerRef = useRef(null);

  useEffect(() => {
    mapRef.current = createMap(containerRef.current);

    return () => {
      mapRef.current?.destroy();
      mapRef.current = null;
    };
  }, []);

  return <div ref={containerRef} />;
}
```

This pattern is useful when integrating chart libraries, maps, editors, and other imperative JavaScript libraries.

---

# Part 3: React performance and rendering

## 9. Referential equality and Object.is

This is a fundamental concept behind `useMemo`, `useCallback`, and `React.memo`.

JavaScript compares primitive values by value and objects/functions by identity.

```js
console.log(Object.is(10, 10));
// true

console.log(Object.is("React", "React"));
// true

console.log(Object.is({}, {}));
// false

const first = { name: "Akram" };
const second = first;

console.log(Object.is(first, second));
// true
```

### Why does this matter in React?

Consider:

```jsx
const Child = memo(function Child({ user }) {
  console.log("Child rendered");

  return <p>{user.name}</p>;
});

function Parent() {
  const [count, setCount] = useState(0);

  const user = {
    name: "Akram"
  };

  return (
    <>
      <button onClick={() => setCount(c => c + 1)}>
        {count}
      </button>

      <Child user={user} />
    </>
  );
}
```

Although the user data hasn't changed, the object reference changes every time.

Therefore, `memo` sees changed props.

Fix:

```jsx
const user = useMemo(() => ({
  name: "Akram"
}), []);
```

Now the reference remains stable across renders.

---

## 10. React Compiler and automatic memoization

<badge color="info">Modern React</badge>

Historically, developers manually used:

- `useMemo`
- `useCallback`
- `memo`

to avoid unnecessary calculations and renders.

React Compiler can automatically optimize many of these cases.

For example:

```jsx
function ProductList({ products, search }) {
  const filtered = products.filter(product =>
    product.name.includes(search)
  );

  return filtered.map(product => (
    <p key={product.id}>{product.name}</p>
  ));
}
```

With React Compiler enabled and the component eligible for optimization, the compiler can automatically memoize calculations and values.

### Does that mean useMemo and useCallback are obsolete?

No.

You should still understand them because:

1. Many existing applications do not use React Compiler.
2. Some integrations require stable references.
3. Manual memoization remains useful for specific cases.
4. Compiler optimizations have limitations.

**Senior interview question:** Should we use `useCallback` on every function?

No. First understand the performance problem, then decide whether memoization is useful.

---

## 11. Advanced memoization patterns

### Pattern A: Memoizing expensive computations

```jsx
const sortedProducts = useMemo(() => {
  return [...products].sort(
    (a, b) => a.price - b.price
  );
}, [products]);
```

Notice the use of `[...products]`.

We avoid mutating the original array with `.sort()`.

### Pattern B: Memoizing child components

```jsx
const Product = memo(function Product({ product }) {
  return <div>{product.name}</div>;
});
```

This helps when the component's props remain unchanged.

### Pattern C: Stable callback dependencies

```jsx
const handleSearch = useCallback((value) => {
  setSearch(value);
}, []);
```

This can be useful when passing callbacks to memoized child components.

### Pattern D: Avoid derived state

Bad:

```jsx
const [total, setTotal] = useState(0);

useEffect(() => {
  setTotal(price * quantity);
}, [price, quantity]);
```

Better:

```jsx
const total = price * quantity;
```

If the calculation is genuinely expensive:

```jsx
const total = useMemo(
  () => calculateTotal(items),
  [items]
);
```

Derived data generally shouldn't be stored in separate state unless there's a specific reason.

---

# Part 4: React 19 advanced features

## 12. Advanced use() and Suspense

You already saw how `use()` reads a Promise.

Now let's understand the full architecture.

React Suspense allows a component to indicate that it cannot finish rendering until a resource is available.

### Example

```jsx
import { Suspense, use } from "react";

function User({ userPromise }) {
  const user = use(userPromise);

  return <h2>{user.name}</h2>;
}

function App({ userPromise }) {
  return (
    <Suspense fallback={<p>Loading user...</p>}>
      <User userPromise={userPromise} />
    </Suspense>
  );
}
```

### What happens internally?

<box border radius="lg" padding={3} gap={2}>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} align="center">
    **React starts rendering**
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="rgba(168,85,247,0.10)" radius="md" padding={3} align="center">
    **use(userPromise)**

    <text color="secondary" size="xs">Promise is still pending</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="rgba(245,158,11,0.10)" radius="md" padding={3} align="center">
    **Suspense fallback**

    <text color="secondary" size="xs">Loading user...</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={3} align="center">
    **Promise resolves**

    <text color="secondary" size="xs">React retries rendering</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={3} align="center">
    **User component appears**
  </box>
</box>

### Important distinction

Suspense handles pending resources, not rejected resources.

Use an Error Boundary to handle rendering errors and rejected Promises read through `use()`.

### Example Error Boundary

```jsx
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);

    this.state = {
      hasError: false
    };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true };
  }

  render() {
    if (this.state.hasError) {
      return <h2>Something went wrong.</h2>;
    }

    return this.props.children;
  }
}
```

Usage:

```jsx
<ErrorBoundary>
  <Suspense fallback={<p>Loading...</p>}>
    <User userPromise={userPromise} />
  </Suspense>
</ErrorBoundary>
```

---

## 13. useActionState with real API requests

Let's build a form with validation and server submission.

```jsx
import { useActionState } from "react";

async function register(previousState, formData) {
  const email = formData.get("email");
  const password = formData.get("password");

  if (!email || !password) {
    return {
      success: false,
      message: "All fields are required"
    };
  }

  try {
    const response = await fetch("/api/register", {
      method: "POST",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify({
        email,
        password
      })
    });

    const data = await response.json();

    if (!response.ok) {
      return {
        success: false,
        message: data.message || "Registration failed"
      };
    }

    return {
      success: true,
      message: "Registration successful"
    };
  } catch {
    return {
      success: false,
      message: "Network error"
    };
  }
}

function Registration() {
  const [state, formAction, pending] =
    useActionState(register, {
      success: false,
      message: ""
    });

  return (
    <form action={formAction}>
      <input name="email" type="email" />

      <input name="password" type="password" />

      <button disabled={pending}>
        {pending ? "Registering..." : "Register"}
      </button>

      {state.message && (
        <p>{state.message}</p>
      )}
    </form>
  );
}
```

### Important concepts

- The Action receives previous state and form data.
- React tracks its pending state.
- Returned values become the next action state.
- Errors can be returned as ordinary state or thrown for Error Boundary handling.

For production applications, also implement server-side validation, authentication, authorization, and secure error handling.

---

## 14. useOptimistic with real API requests

Let's build a comments section.

```jsx
import {
  useOptimistic,
  useState,
  startTransition
} from "react";

function Comments() {
  const [comments, setComments] = useState([]);

  const [optimisticComments, addOptimisticComment] =
    useOptimistic(
      comments,
      (currentComments, newComment) => [
        ...currentComments,
        newComment
      ]
    );

  async function handleSubmit(formData) {
    const message = formData.get("message");

    if (!message?.trim()) return;

    startTransition(async () => {
      const temporaryComment = {
        id: crypto.randomUUID(),
        message,
        pending: true
      };

      addOptimisticComment(temporaryComment);

      try {
        const response = await fetch("/api/comments", {
          method: "POST",
          headers: {
            "Content-Type": "application/json"
          },
          body: JSON.stringify({ message })
        });

        if (!response.ok) {
          throw new Error("Failed to submit");
        }

        const savedComment = await response.json();

        setComments(current => [
          ...current,
          savedComment
        ]);
      } catch (error) {
        console.error(error);
      }
    });
  }

  return (
    <>
      <form action={handleSubmit}>
        <input name="message" />

        <button>Post comment</button>
      </form>

      {optimisticComments.map(comment => (
        <p key={comment.id}>
          {comment.message}
          {comment.pending && " (Sending...)"}
        </p>
      ))}
    </>
  );
}
```

### What should happen?

1. User submits a comment.
2. Optimistic comment appears immediately.
3. Server request executes.
4. Server returns the saved comment.
5. Actual state updates.
6. Optimistic UI settles onto actual state.

If the request fails, the optimistic comment disappears because the confirmed state wasn't updated.

For a production implementation, handle duplicate submissions, pending indicators, retry behavior, and server validation.

---

## 15. Advanced useFormStatus

`useFormStatus` returns more than just `pending`.

```jsx
const {
  pending,
  data,
  method,
  action
} = useFormStatus();
```

| Property | Meaning |
|---|---|
| `pending` | Form submission is pending |
| `data` | FormData being submitted |
| `method` | HTTP method |
| `action` | Current form action |

Example:

```jsx
import { useFormStatus } from "react-dom";

function SubmitButton() {
  const {
    pending,
    data,
    method
  } = useFormStatus();

  return (
    <button disabled={pending}>
      {pending
        ? `Submitting ${data?.get("email")}...`
        : `Submit (${method})`}
    </button>
  );
}
```

This must be rendered inside the relevant form.

---

## 16. Advanced useEffectEvent patterns

Let's revisit this hook.

Imagine a chat connection.

You want to reconnect when the room changes, but not when the theme changes.

```jsx
function ChatRoom({ roomId, theme }) {
  const showNotification = useEffectEvent(() => {
    showToast(`Connected using ${theme} theme`);
  });

  useEffect(() => {
    const connection = createConnection(roomId);

    connection.connect();

    connection.on("connected", showNotification);

    return () => {
      connection.disconnect();
    };
  }, [roomId]);

  return <div>Connected to {roomId}</div>;
}
```

### What is the important distinction?

Without `useEffectEvent`, you might include `theme` in the Effect dependencies and unnecessarily recreate the connection when the theme changes.

With `useEffectEvent`, the connection depends on `roomId`, while the notification reads the latest `theme`.

Remember: this API is available in React 19.2 and later, not in the original React 19.0 release.

---

# Part 5: Custom hooks and React architecture

## 17. Building a production-quality useFetch hook

A common interview exercise is building a reusable data-fetching hook.

Let's implement one that supports:

- Loading state.
- Error handling.
- Data.
- Request cancellation.
- Refetching.

```jsx
import {
  useState,
  useEffect,
  useCallback
} from "react";

function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  const fetchData = useCallback(async (signal) => {
    setLoading(true);
    setError(null);

    try {
      const response = await fetch(url, { signal });

      if (!response.ok) {
        throw new Error("Request failed");
      }

      const result = await response.json();

      setData(result);
    } catch (err) {
      if (err.name !== "AbortError") {
        setError(err.message);
      }
    } finally {
      if (!signal.aborted) {
        setLoading(false);
      }
    }
  }, [url]);

  useEffect(() => {
    const controller = new AbortController();

    fetchData(controller.signal);

    return () => controller.abort();
  }, [fetchData]);

  return {
    data,
    loading,
    error
  };
}
```

Usage:

```jsx
function Users() {
  const {
    data,
    loading,
    error
  } = useFetch("/api/users");

  if (loading) return <p>Loading...</p>;

  if (error) return <p>{error}</p>;

  return (
    <ul>
      {data?.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

This is a teaching implementation. A production data-fetching layer should also consider caching, request deduplication, retries, invalidation, and race handling.

Libraries such as TanStack Query solve many of these problems.

---

## 18. useLocalStorage – Persisting state

This is another frequently asked custom hook interview question.

```jsx
import {
  useState,
  useEffect
} from "react";

function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    try {
      const stored = localStorage.getItem(key);

      return stored !== null
        ? JSON.parse(stored)
        : initialValue;
    } catch {
      return initialValue;
    }
  });

  useEffect(() => {
    try {
      localStorage.setItem(
        key,
        JSON.stringify(value)
      );
    } catch (error) {
      console.error("Storage failed", error);
    }
  }, [key, value]);

  return [value, setValue];
}
```

Usage:

```jsx
function ThemeSwitcher() {
  const [theme, setTheme] = useLocalStorage(
    "theme",
    "light"
  );

  return (
    <button
      onClick={() =>
        setTheme(theme === "light" ? "dark" : "light")
      }
    >
      Current theme: {theme}
    </button>
  );
}
```

**Senior-level consideration:** This simple hook doesn't synchronize changes between multiple browser tabs or handle changing storage keys without additional logic. It also needs a server-rendering-safe initializer when used in SSR applications.

---

## 19. useThrottle – Limiting function execution

Debounce and throttle are common frontend interview questions.

**Debounce:** Execute after the user stops triggering an event for a specified period.

**Throttle:** Execute at most once during a specified time interval.

### Custom throttle hook

```jsx
import {
  useState,
  useEffect
} from "react";

function useThrottle(value, delay = 500) {
  const [throttledValue, setThrottledValue] =
    useState(value);

  useEffect(() => {
    const timer = setTimeout(() => {
      setThrottledValue(value);
    }, delay);

    return () => clearTimeout(timer);
  }, [value, delay]);

  return throttledValue;
}
```

This example is actually a delayed-value implementation, not a strict leading/trailing throttle.

A proper throttle function needs to track the last execution time or a scheduled trailing execution.

Here is a real throttle implementation:

```js
function throttle(callback, delay) {
  let lastCall = 0;

  return function (...args) {
    const now = Date.now();

    if (now - lastCall >= delay) {
      lastCall = now;
      callback.apply(this, args);
    }
  };
}
```

Usage:

```jsx
useEffect(() => {
  const handleScroll = throttle(() => {
    console.log(window.scrollY);
  }, 500);

  window.addEventListener("scroll", handleScroll);

  return () => {
    window.removeEventListener("scroll", handleScroll);
  };
}, []);
```

Use throttle for scroll events, resize events, and frequent pointer movements.

---

## 20. useIntersectionObserver

Useful for:

- Infinite scrolling.
- Lazy loading images.
- Detecting when an element becomes visible.
- Analytics impression tracking.

### Custom hook

```jsx
function useIntersectionObserver(options = {}) {
  const [element, setElement] = useState(null);
  const [isVisible, setIsVisible] = useState(false);

  useEffect(() => {
    if (!element) return;

    const observer = new IntersectionObserver(
      ([entry]) => {
        setIsVisible(entry.isIntersecting);
      },
      options
    );

    observer.observe(element);

    return () => observer.disconnect();
  }, [element, options]);

  return {
    ref: setElement,
    isVisible
  };
}
```

Usage:

```jsx
function LazySection() {
  const { ref, isVisible } =
    useIntersectionObserver({
      threshold: 0.5
    });

  return (
    <div ref={ref}>
      {isVisible
        ? "Section is visible"
        : "Waiting to enter viewport"}
    </div>
  );
}
```

Note: In production, ensure `options` has a stable reference or use the relevant primitive dependencies. Otherwise, a new options object can recreate the observer on every render.

---

## 21. useSyncExternalStore – Building your own external store

This is one of the most valuable advanced topics for senior frontend interviews.

Let's create a tiny external store without Redux or Zustand.

### Step 1: Create the store

```js
let state = {
  count: 0
};

const listeners = new Set();

function getSnapshot() {
  return state;
}

function subscribe(listener) {
  listeners.add(listener);

  return () => {
    listeners.delete(listener);
  };
}

function increment() {
  state = {
    ...state,
    count: state.count + 1
  };

  listeners.forEach(listener => listener());
}
```

### Step 2: Connect React to the store

```jsx
import { useSyncExternalStore } from "react";

function Counter() {
  const currentState = useSyncExternalStore(
    subscribe,
    getSnapshot
  );

  return (
    <>
      <h2>{currentState.count}</h2>

      <button onClick={increment}>
        Increment
      </button>
    </>
  );
}
```

### Step 3: Understand the architecture

<box border radius="lg" padding={3} gap={2}>
  <box background="rgba(59,130,246,0.10)" padding={3} radius="md" align="center">
    **External store**

    <text color="secondary" size="xs">State and listeners</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="rgba(168,85,247,0.10)" padding={3} radius="md" align="center">
    **subscribe()**

    <text color="secondary" size="xs">React registers a listener</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="rgba(245,158,11,0.10)" padding={3} radius="md" align="center">
    **getSnapshot()**

    <text color="secondary" size="xs">React reads current state</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="rgba(16,185,129,0.10)" padding={3} radius="md" align="center">
    **React component**

    <text color="secondary" size="xs">Re-renders when snapshot changes</text>
  </box>
</box>

Important: `getSnapshot` must return a cached/stable snapshot while the store hasn't changed. Returning a newly created object on every call can cause repeated rendering or React warnings.

For server rendering, provide a third `getServerSnapshot` argument.

---

## 22. useDebugValue – Advanced debugging

You already saw the basic example.

You can also provide a formatting function.

```jsx
function useUserStatus(user) {
  useDebugValue(user, user =>
    user ? `User: ${user.name}` : "Guest"
  );

  return user;
}
```

React Developer Tools can display the formatted value when inspecting the custom hook.

This is useful when building reusable hook libraries, but it is rarely necessary for ordinary application hooks.

---

## 23. useInsertionEffect – Advanced CSS-in-JS usage

This hook exists primarily for CSS-in-JS library developers.

Imagine a library dynamically generates CSS classes.

It needs to insert the styles before layout effects measure the DOM.

Conceptually:

```jsx
function useDynamicStyle(css) {
  useInsertionEffect(() => {
    const style = document.createElement("style");

    style.textContent = css;

    document.head.appendChild(style);

    return () => {
      style.remove();
    };
  }, [css]);
}
```

Important distinctions:

- `useInsertionEffect` runs before layout Effects.
- It should not be used for normal application logic.
- You cannot update state or schedule updates from it.
- Refs are not generally available at this stage.

Most application developers won't need to write this hook directly.

---

## 24. React component lifecycle vs hooks

One common senior interview question is:

"How do hooks relate to the old class component lifecycle methods?"

| Class lifecycle | Functional component equivalent |
|---|---|
| `componentDidMount` | Often `useEffect(..., [])` |
| `componentDidUpdate` | Often `useEffect` with dependencies |
| `componentWillUnmount` | Effect cleanup |
| `shouldComponentUpdate` | Often `memo` |
| `getSnapshotBeforeUpdate` | Sometimes `useLayoutEffect` with previous-value tracking |
| `componentDidCatch` | Error Boundary class methods |

These are conceptual mappings, not exact equivalents.

For example, `useEffect` is not simply a replacement for `componentDidMount`. Effects represent synchronization with external systems, and they can start and stop multiple times.

---

# Part 6: Additional React APIs you should know

These are not hooks, but they are important to completing your React knowledge.

| API | What it does | Practical scenario |
|---|---|---|
| `React.memo` | Memoizes components | Large lists |
| `React.lazy` | Loads components on demand | Route-based code splitting |
| `Suspense` | Handles suspended rendering | Lazy loading and async resources |
| `createPortal` | Renders outside parent DOM | Modals and tooltips |
| `createContext` | Creates context | Global configuration |
| `forwardRef` | Forwards refs | Older component libraries |
| `startTransition` | Marks updates as non-urgent | Expensive UI updates |
| `flushSync` | Forces synchronous DOM updates | Specialized DOM integrations |
| `createRoot` | Creates React application root | Application entry point |
| `hydrateRoot` | Hydrates server-rendered HTML | Next.js and SSR architecture |
| `StrictMode` | Detects development-time problems | Development debugging |
| Error Boundaries | Handle rendering errors | Application resilience |

### Example: React.lazy and Suspense

```jsx
import { lazy, Suspense } from "react";

const Dashboard = lazy(
  () => import("./Dashboard")
);

function App() {
  return (
    <Suspense fallback={<p>Loading dashboard...</p>}>
      <Dashboard />
    </Suspense>
  );
}
```

This downloads the Dashboard component when React needs to render it, rather than including it in the initial application bundle.

---

# Part 7: Practical coding assignments

To ensure you can actually implement the concepts, here are 10 exercises.

{@body const exercises=[{name:"Build a custom useDebounce hook",level:"Easy",topic:"Custom hooks"},{name:"Build a usePrevious hook",level:"Easy",topic:"useRef"},{name:"Implement a shopping cart using useReducer",level:"Medium",topic:"State management"},{name:"Build a search interface with 10,000 records",level:"Medium",topic:"Performance"},{name:"Fix an infinite useEffect loop",level:"Medium",topic:"Effects"},{name:"Fix an API request race condition",level:"Hard",topic:"Effects and cleanup"},{name:"Build an external store using useSyncExternalStore",level:"Hard",topic:"External state"},{name:"Build optimistic comments with useOptimistic",level:"Hard",topic:"React 19"},{name:"Implement infinite scrolling with IntersectionObserver",level:"Hard",topic:"Custom hooks"},{name:"Build a reusable form system with useActionState",level:"Hard",topic:"React 19"}]}
{@body const [solved,setSolved]=DIL.useState([])}
<box border radius="lg" padding={3} gap={3}>
  <row align="center" justify="between">
    **Your coding challenge tracker**
    <badge color="success">{solved.length}/10 completed</badge>
  </row>
  <box background="surface-tertiary" height="8px" radius="full" clip>
    <box height="8px" background="#16A34A" radius="full" width={`${solved.length*10}%`}/>
  </box>
  {#each exercises as exercise,i}
    <row align="center">
      <checkbox checked={solved.includes(i)} onChange={v=>setSolved(old=>v?[...old,i]:old.filter(x=>x!==i))}/>
      <box flex="1" gap={1}>
        **{i+1}. {exercise.name}**
        <text color="secondary" size="xs">{exercise.topic}</text>
      </box>
      <badge color={exercise.level==="Easy"?"success":exercise.level==="Medium"?"warning":"danger"}>{exercise.level}</badge>
    </row>
  {/each}
</box>

# Part 8: Final knowledge checklist

After this syllabus, your React preparation should cover the following:

- [x] All major built-in React hooks.
- [x] React 19 hooks and APIs.
- [x] Custom hooks.
- [x] Lazy state initialization.
- [x] Reducer patterns.
- [x] Stale closures.
- [x] Effect dependencies and cleanup.
- [x] API race conditions.
- [x] Callback refs.
- [x] Referential equality.
- [x] React Compiler.
- [x] Suspense and Error Boundaries.
- [x] Optimistic UI.
- [x] External stores.
- [x] Custom hook architecture.
- [x] React lifecycle mapping.
- [x] Additional React APIs.

## One important distinction

The guide now covers the built-in hooks and major APIs through React 19. However, React's ecosystem also includes framework-specific hooks, third-party library hooks, and experimental APIs. Those are separate from the stable built-in React hook catalogue.

## What I recommend learning next

For your Senior Frontend Engineer interviews, I would move to these topics in order:

1. **React rendering internals:** Render phase, commit phase, reconciliation, Fiber architecture.
2. **React performance:** Re-render analysis, profiling, virtualization, memoization.
3. **React architecture:** Component composition, compound components, controlled/uncontrolled components.
4. **React internals:** Scheduling, concurrent rendering, transitions, Suspense.
5. **Production architecture:** State management, API caching, error handling, testing.

These topics will help you move beyond knowing hooks and toward designing and debugging large React applications independently.

---

### 🤖 Assistant (`gpt-6`) • *01:32:53*

# Part 6: Additional React APIs you should know

These are not hooks, but they are important to completing your React knowledge.

| API | What it does | Practical scenario |
|---|---|---|
| `React.memo` | Memoizes components | Large lists |
| `React.lazy` | Loads components on demand | Route-based code splitting |
| `Suspense` | Handles suspended rendering | Lazy loading and async resources |
| `createPortal` | Renders outside parent DOM | Modals and tooltips |
| `createContext` | Creates context | Global configuration |
| `forwardRef` | Forwards refs | Older component libraries |
| `startTransition` | Marks updates as non-urgent | Expensive UI updates |
| `flushSync` | Forces synchronous DOM updates | Specialized DOM integrations |
| `createRoot` | Creates React application root | Application entry point |
| `hydrateRoot` | Hydrates server-rendered HTML | Next.js and SSR architecture |
| `StrictMode` | Detects development-time problems | Development debugging |
| Error Boundaries | Handle rendering errors | Application resilience |

### Example: React.lazy and Suspense

```jsx
import { lazy, Suspense } from "react";

const Dashboard = lazy(
  () => import("./Dashboard")
);

function App() {
  return (
    <Suspense fallback={<p>Loading dashboard...</p>}>
      <Dashboard />
    </Suspense>
  );
}
```

This downloads the Dashboard component when React needs to render it, rather than including it in the initial application bundle.

---

# Part 7: Practical coding assignments

To ensure you can actually implement the concepts, here are 10 exercises.

{@body const exercises=[{name:"Build a custom useDebounce hook",level:"Easy",topic:"Custom hooks"},{name:"Build a usePrevious hook",level:"Easy",topic:"useRef"},{name:"Implement a shopping cart using useReducer",level:"Medium",topic:"State management"},{name:"Build a search interface with 10,000 records",level:"Medium",topic:"Performance"},{name:"Fix an infinite useEffect loop",level:"Medium",topic:"Effects"},{name:"Fix an API request race condition",level:"Hard",topic:"Effects and cleanup"},{name:"Build an external store using useSyncExternalStore",level:"Hard",topic:"External state"},{name:"Build optimistic comments with useOptimistic",level:"Hard",topic:"React 19"},{name:"Implement infinite scrolling with IntersectionObserver",level:"Hard",topic:"Custom hooks"},{name:"Build a reusable form system with useActionState",level:"Hard",topic:"React 19"}]}
{@body const [solved,setSolved]=DIL.useState([])}
<box border radius="lg" padding={3} gap={3}>
  <row align="center" justify="between">
    **Your coding challenge tracker**
    <badge color="success">{solved.length}/10 completed</badge>
  </row>
  <box background="surface-tertiary" height="8px" radius="full" clip>
    <box height="8px" background="#16A34A" radius="full" width={`${solved.length*10}%`}/>
  </box>
  {#each exercises as exercise,i}
    <row align="center">
      <checkbox checked={solved.includes(i)} onChange={v=>setSolved(old=>v?[...old,i]:old.filter(x=>x!==i))}/>
      <box flex="1" gap={1}>
        **{i+1}. {exercise.name}**
        <text color="secondary" size="xs">{exercise.topic}</text>
      </box>
      <badge color={exercise.level==="Easy"?"success":exercise.level==="Medium"?"warning":"danger"}>{exercise.level}</badge>
    </row>
  {/each}
</box>

# Part 8: Final knowledge checklist

After this syllabus, your React preparation should cover the following:

- [x] All major built-in React hooks.
- [x] React 19 hooks and APIs.
- [x] Custom hooks.
- [x] Lazy state initialization.
- [x] Reducer patterns.
- [x] Stale closures.
- [x] Effect dependencies and cleanup.
- [x] API race conditions.
- [x] Callback refs.
- [x] Referential equality.
- [x] React Compiler.
- [x] Suspense and Error Boundaries.
- [x] Optimistic UI.
- [x] External stores.
- [x] Custom hook architecture.
- [x] React lifecycle mapping.
- [x] Additional React APIs.

## One important distinction

The guide now covers the built-in hooks and major APIs through React 19. However, React's ecosystem also includes framework-specific hooks, third-party library hooks, and experimental APIs. Those are separate from the stable built-in React hook catalogue.

## What I recommend learning next

For your Senior Frontend Engineer interviews, I would move to these topics in order:

1. **React rendering internals:** Render phase, commit phase, reconciliation, Fiber architecture.
2. **React performance:** Re-render analysis, profiling, virtualization, memoization.
3. **React architecture:** Component composition, compound components, controlled/uncontrolled components.
4. **React internals:** Scheduling, concurrent rendering, transitions, Suspense.
5. **Production architecture:** State management, API caching, error handling, testing.

These topics will help you move beyond knowing hooks and toward designing and debugging large React applications independently.

---
