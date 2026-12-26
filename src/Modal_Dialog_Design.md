---
title: "Modal Dialog Design"
id: 6b2f869e-88c4-83ee-830c-f7cfac1b5ea8
created_at: 2026-12-26T09:19:26.940830+00:00
updated_at: 2026-12-26T09:20:35.416160+00:00
model: auto
exported_at: 2026-12-26T11:25:09.172074+00:00
---

# Modal Dialog Design

**Model:** `auto` | **Date:** 2026-12-26 09:19:26 UTC

---

### 🧑 User • *09:19:41*

Modal Dialog component Frontend system design with RADIO framework interview style

---

### 🤖 Assistant (`gpt-6-mini`) • *09:19:44*

---

### 🤖 Assistant (`gpt-6-mini`) • *09:19:49*

---

### 🤖 Assistant (`gpt-6-mini`) • *09:19:49*

---

### 🤖 Assistant (`gpt-6-mini`) • *09:19:49*

---

### 🤖 Assistant (`gpt-6-mini`) • *09:19:49*

# Modal Dialog Component – Frontend System Design (RADIO Framework)

<badge color="success">Senior Frontend Interview</badge> <badge color="info">45-minute walkthrough</badge>

The goal is to design a **reusable, accessible, performant Modal Dialog component** that can be used across applications such as Amazon, Instagram, Airbnb, and enterprise dashboards.

Examples:
- Login / Signup modal
- Delete confirmation dialog
- Image preview / gallery
- Multi-step form
- Payment confirmation
- Settings dialog
- Unsaved changes warning

The important thing in this interview is not simply designing a popup. It is demonstrating how to build a reusable UI primitive that handles **focus management, accessibility, stacking, keyboard interactions, state management, animations, and application integration.**

## Interview roadmap

| RADIO section | Topics | Time |
|---|---|---:|
| R – Requirements | Scope, functional and non-functional requirements | 5 min |
| A – Architecture | Component hierarchy, rendering, state, lifecycle | 12 min |
| D – Data Model | State, configuration, modal stack | 5 min |
| I – Interfaces/APIs | Component props, callbacks, usage contracts | 8 min |
| O – Optimizations | Accessibility, performance, edge cases, trade-offs | 15 min |

---

# R – Requirements (5 minutes)

## 1. Clarify the scope

Start the interview by asking:

1. Are we designing a simple modal or a reusable modal framework?
2. Should multiple modals be supported simultaneously?
3. Do we need to support nested modals?
4. Should clicking outside close the modal?
5. Do we need animations?
6. Should it support forms, images, and arbitrary React components?

**Assumption:** We are designing a reusable, application-level Modal Dialog component supporting single and nested dialogs.

## 2. Functional requirements

Prioritize requirements instead of implementing everything immediately.

<box border radius="lg" gap={3} padding={3}>
  **P0 – Core functionality**
  - Open and close modal.
  - Render arbitrary content.
  - Close using Escape.
  - Close using close button.
  - Display backdrop overlay.
  - Prevent background scrolling.
  - Restore focus after closing.
  - Support keyboard navigation.

  <divider color="subtle"/>
  **P1 – Advanced functionality**
  - Click outside to close (configurable).
  - Support nested modals.
  - Support different sizes.
  - Support header, body, and footer.
  - Support animations.
  - Support controlled and uncontrolled modes.

  <divider color="subtle"/>
  **P2 – Additional functionality**
  - Confirmation dialogs.
  - Multi-step dialogs.
  - Responsive layouts.
  - Loading and asynchronous operations.
  - Custom positioning and styling.
</box>

## 3. Non-functional requirements

| Requirement | Expected behavior |
|---|---|
| Accessibility | WCAG-compatible keyboard and screen-reader support |
| Performance | Avoid unnecessary application re-renders |
| Reliability | Correct cleanup of event listeners and focus |
| Reusability | Work across different applications |
| Responsiveness | Adapt to mobile and desktop |
| Maintainability | Independent component with clear APIs |
| Security | Avoid unsafe HTML rendering |

## 4. Main user journeys

**Journey A: Open modal**

1. User clicks Delete.
2. Application sets modal state to open.
3. Modal renders above the application.
4. Background becomes inactive.
5. Focus moves inside the modal.

**Journey B: Close modal**

1. User presses Escape or clicks Close.
2. Modal validates whether closing is allowed.
3. Modal starts closing animation.
4. Modal is removed after the animation.
5. Focus returns to the element that opened it.

**Journey C: Nested modal**

1. User opens Settings.
2. User clicks Change Password.
3. Password dialog opens over Settings.
4. User closes Password dialog.
5. Focus returns to Settings.
6. User closes Settings.
7. Focus returns to the original page.

---

# A – Architecture (12 minutes)

This is the most important section of the interview.

## 1. High-level architecture

We should separate application-level state, modal infrastructure, rendering, and accessibility responsibilities.

<box border radius="lg" padding={3} gap={2}>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} align="center">
    **Application Layer**

    <text color="secondary" size="xs">Delete button · Login button · Settings button</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={3} align="center">
    **Modal Controller / Context**

    <text color="secondary" size="xs">Open · Close · Stack management · Configuration</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <box border radius="md" padding={3} gap={2}>
    **Modal Infrastructure**
    <grid columns={2} gap={2}>
      <grid-item>
        <box background="surface-secondary" padding={2} radius="md" align="center">
          Backdrop
        </box>
      </grid-item>
      <grid-item>
        <box background="surface-secondary" padding={2} radius="md" align="center">
          Dialog Container
        </box>
      </grid-item>
      <grid-item>
        <box background="surface-secondary" padding={2} radius="md" align="center">
          Focus Manager
        </box>
      </grid-item>
      <grid-item>
        <box background="surface-secondary" padding={2} radius="md" align="center">
          Keyboard Manager
        </box>
      </grid-item>
    </grid>
    <box background="rgba(59,130,246,0.08)" radius="md" padding={2} align="center">
      **Portal Rendering Layer**
      <text color="secondary" size="xs">document.body / dedicated modal root</text>
    </box>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <box background="surface-secondary" padding={3} radius="md" align="center">
    **DOM Layer**

    <text color="secondary" size="xs">Overlay · Dialog · Content · Focusable elements</text>
  </box>
</box>

## 2. Component hierarchy

We should build the modal using composition rather than creating one large component that handles everything.

<box border radius="lg" padding={3} gap={2}>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} align="center">
    **ModalProvider**
    <text color="secondary" size="xs">Global modal context and stack management</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box border radius="md" padding={3} gap={2}>
    **ModalRoot**
    <box background="surface-secondary" radius="md" padding={2} align="center">
      ModalPortal
    </box>
    <box background="surface-secondary" radius="md" padding={2} align="center">
      ModalOverlay
    </box>
    <box background="surface-secondary" radius="md" padding={2} gap={2}>
      **ModalContent**
      <box background="surface" border radius="md" padding={2}>
        ModalHeader
      </box>
      <box background="surface" border radius="md" padding={2}>
        ModalBody
      </box>
      <box background="surface" border radius="md" padding={2}>
        ModalFooter
      </box>
    </box>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="rgba(16,185,129,0.10)" padding={2} radius="md" align="center">
    **Accessibility Hooks**

    <text color="secondary" size="xs">useFocusTrap · useEscapeKey · useScrollLock · useRestoreFocus</text>
  </box>
</box>

### Component responsibilities

| Component | Responsibility |
|---|---|
| ModalProvider | Owns global modal stack |
| ModalRoot | Controls modal lifecycle |
| ModalPortal | Renders outside application DOM hierarchy |
| ModalOverlay | Displays backdrop |
| ModalContent | Dialog container |
| ModalHeader | Title and close button |
| ModalBody | Arbitrary content |
| ModalFooter | Action buttons |
| FocusManager | Handles focus movement and trapping |
| KeyboardManager | Handles Escape and keyboard events |

## 3. Why React Portal?

This is a very important interview question.

Imagine this DOM:

```html
<div id="app">
  <div class="dashboard">
    <div class="modal">
      Modal Content
    </div>
  </div>
</div>
```

The modal is inside the dashboard.

Potential problems:

- Parent `overflow: hidden` can clip the modal.
- Parent `transform` can create a new containing block.
- Parent stacking contexts can cause z-index problems.
- Positioning can become difficult.

Instead, render using a React Portal.

```jsx
import { createPortal } from "react-dom";

function ModalPortal({ children }) {
  return createPortal(
    children,
    document.getElementById("modal-root")
  );
}
```

DOM structure:

```html
<body>
  <div id="root">
    Application
  </div>

  <div id="modal-root">
    Modal
  </div>
</body>
```

**Important interview point:** React Portal changes the DOM placement, not the React ownership hierarchy.

Events still propagate through the React component tree.

## 4. Modal rendering lifecycle

<list connector="solid" marker="number" gap={2}>
  <list-item>
    **Trigger event**

    User clicks a button.
  </list-item>
  <list-item>
    **Update state**

    `isOpen = true`.
  </list-item>
  <list-item>
    **Portal rendering**

    Modal gets mounted inside `modal-root`.
  </list-item>
  <list-item>
    **Accessibility initialization**

    Save previously focused element and move focus inside the dialog.
  </list-item>
  <list-item>
    **Background management**

    Lock body scrolling and make background content inert.
  </list-item>
  <list-item>
    **User interaction**

    Support keyboard navigation, Escape, and optional backdrop click.
  </list-item>
  <list-item>
    **Close lifecycle**

    Run close callbacks, play exit animation, unmount, clean up, and restore focus.
  </list-item>
</list>

## 5. State ownership

A common interview question:

**Should modal state live inside the modal component or the parent?**

There are two approaches.

### Approach A: Controlled modal

Parent owns the state.

```jsx
function App() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <>
      <button onClick={() => setIsOpen(true)}>
        Delete
      </button>

      <Modal
        open={isOpen}
        onClose={() => setIsOpen(false)}
      >
        Are you sure?
      </Modal>
    </>
  );
}
```

Advantages:
- Parent controls modal lifecycle.
- Easy to integrate with application workflows.
- State can be shared with other components.
- Predictable behavior.

### Approach B: Uncontrolled modal

Modal owns its own state.

```jsx
function Modal() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <>
      <button onClick={() => setIsOpen(true)}>
        Open
      </button>

      {isOpen && (
        <ModalContent
          onClose={() => setIsOpen(false)}
        />
      )}
    </>
  );
}
```

Advantages:
- Less boilerplate.
- Convenient for simple interactions.
- Self-contained behavior.

**My choice:** Support both controlled and uncontrolled usage, but make controlled usage the primary API for complex application workflows.

## 6. Focus management – critical deep dive

This is one of the strongest areas to discuss in an interview.

When the modal opens:

1. Save the currently focused element.
2. Identify focusable elements inside the modal.
3. Move focus to the appropriate initial element.
4. Keep Tab navigation within the active dialog.
5. Restore focus when the modal closes.

Example:

```javascript
const previousFocus = document.activeElement;

modalRef.current?.focus();
```

Focus trapping:

```javascript
function handleKeyDown(event) {
  if (event.key !== "Tab") return;

  const focusable = modalRef.current
    .querySelectorAll(
      'button, input, select, textarea, a[href], [tabindex]:not([tabindex="-1"])'
    );

  const first = focusable[0];
  const last = focusable[focusable.length - 1];

  if (event.shiftKey &&
      document.activeElement === first) {
    event.preventDefault();
    last.focus();
  }

  if (!event.shiftKey &&
      document.activeElement === last) {
    event.preventDefault();
    first.focus();
  }
}
```

This is illustrative code, not a complete production focus trap. A production implementation must account for disabled, hidden, inert, and dynamically inserted elements, and cases where the dialog has no focusable children.

On close:

```javascript
previousFocus?.focus();
```

**Why do we need this?**

Without focus management:
- Keyboard users can navigate behind the modal.
- Screen reader users may lose context.
- Users may not know where they are after closing.

Use a well-tested focus management implementation rather than relying on a simple selector for production.

## 7. Background scroll locking

When the modal opens, prevent the background page from scrolling.

```javascript
useEffect(() => {
  if (!open) return;

  const previousOverflow =
    document.body.style.overflow;

  document.body.style.overflow = "hidden";

  return () => {
    document.body.style.overflow =
      previousOverflow;
  };
}, [open]);
```

Production considerations:
- Handle multiple open dialogs.
- Preserve existing inline styles.
- Avoid layout shifts caused by scrollbar removal.
- Account for mobile Safari scrolling behavior.
- Restore the original state during cleanup.

Do not let each nested modal independently unlock the body when another modal is still open.

---

# D – Data Model (5 minutes)

A modal is mostly UI state, so we don't need a complex backend data model.

We need to define configuration, lifecycle state, and modal stack state.

## 1. Modal configuration

```typescript
type ModalConfig = {
  id: string;

  open: boolean;

  title?: string;

  size?: "small" | "medium" | "large" | "fullscreen";

  closeOnEscape?: boolean;

  closeOnOverlayClick?: boolean;

  showCloseButton?: boolean;

  closeOnOutsideClick?: boolean;

  isLoading?: boolean;
};
```

## 2. Modal state

```typescript
type ModalState = {
  isOpen: boolean;

  isClosing: boolean;

  activeModalId: string | null;

  previousFocusElement: HTMLElement | null;
};
```

## 3. Modal stack

For nested modals, use a stack.

```javascript
const modalStack = [
  {
    id: "settings",
    type: "settings"
  },
  {
    id: "change-password",
    type: "form"
  }
];
```

<box border radius="lg" padding={3} gap={2}>
  **Modal stack – visual representation**
  <box background="surface-secondary" radius="md" padding={3} gap={2}>
    <text color="secondary" size="xs">BACKGROUND</text>
    <box border radius="md" padding={3} gap={1}>
      **Settings Modal**
      <text color="secondary" size="xs">z-index: 1000</text>
      <box background="rgba(59,130,246,0.10)" radius="md" padding={3} gap={1}>
        <badge color="success">Active modal</badge>
        **Change Password**
        <text color="secondary" size="xs">z-index: 1010</text>
      </box>
    </box>
  </box>
  <text color="secondary" size="xs">Only the topmost modal should receive keyboard interaction.</text>
</box>

When closing the top modal:

```javascript
setModalStack(prev => prev.slice(0, -1));
```

The previous modal becomes active again.

**Important:** Only the topmost modal should own the active focus trap and handle Escape. The lower modal must remain inactive until the top one closes.

---

# I – Interface / APIs (8 minutes)

Now define how application developers will consume the component.

## 1. Public component API

```typescript
interface ModalProps {
  open: boolean;

  onClose: () => void;

  title?: string;

  size?: "small" | "medium" | "large";

  closeOnEscape?: boolean;

  closeOnOverlayClick?: boolean;

  showCloseButton?: boolean;

  children: React.ReactNode;
}
```

## 2. Example usage

```jsx
function DeleteAccount() {
  const [open, setOpen] = useState(false);

  const handleDelete = async () => {
    await deleteAccount();
    setOpen(false);
  };

  return (
    <>
      <button onClick={() => setOpen(true)}>
        Delete Account
      </button>

      <Modal
        open={open}
        onClose={() => setOpen(false)}
        title="Delete Account"
        size="small"
      >
        <p>
          Are you sure you want to delete
          your account?
        </p>

        <button onClick={() => setOpen(false)}>
          Cancel
        </button>

        <button onClick={handleDelete}>
          Confirm
        </button>
      </Modal>
    </>
  );
}
```

## 3. Composition-based API

Instead of forcing every modal to have the same layout, allow composition.

```jsx
<Modal open={open} onClose={handleClose}>
  <Modal.Header>
    Delete Account
  </Modal.Header>

  <Modal.Body>
    Are you sure?
  </Modal.Body>

  <Modal.Footer>
    <button onClick={handleClose}>
      Cancel
    </button>

    <button onClick={handleDelete}>
      Delete
    </button>
  </Modal.Footer>
</Modal>
```

Why composition?

- Flexible layouts.
- Reusable header, body, and footer.
- Different applications can customize their content.
- The modal infrastructure stays independent of business logic.

## 4. Accessibility attributes

The rendered dialog should expose the correct semantics.

```jsx
<div
  role="dialog"
  aria-modal="true"
  aria-labelledby="modal-title"
  aria-describedby="modal-description"
  tabIndex={-1}
>
  <h2 id="modal-title">
    Delete Account
  </h2>

  <p id="modal-description">
    Are you sure?
  </p>
</div>
```

Important attributes:

| Attribute | Purpose |
|---|---|
| `role="dialog"` | Identifies the dialog |
| `aria-modal="true"` | Communicates modal behavior |
| `aria-labelledby` | Associates dialog with title |
| `aria-describedby` | Associates dialog with description |
| `tabIndex="-1"` | Allows programmatic focus |

For urgent confirmations or warnings, consider `role="alertdialog"` with appropriate accessible labeling.

---

# O – Optimizations and Deep Dives (15 minutes)

This is where you demonstrate senior-level frontend engineering.

## 1. Accessibility

The most important requirement is ensuring that modal interactions work without a mouse.

| Interaction | Expected behavior |
|---|---|
| Tab | Move to next focusable element |
| Shift + Tab | Move to previous focusable element |
| Escape | Close active modal if allowed |
| Enter | Activate focused button |
| Space | Activate focused button |
| Screen reader | Announce dialog and its title |
| Modal closes | Restore focus to trigger |

Additional considerations:

- Make background content inert while the modal is active.
- Do not allow focus to escape.
- Give close buttons accessible labels.
- Ensure adequate color contrast.
- Respect reduced-motion preferences.

## 2. Nested modal management

**Problem:** What happens when one modal opens another?

Example:

```text
Application
  └── Settings Modal
        └── Change Password Modal
```

Potential problems:
- Incorrect z-index.
- Multiple Escape listeners.
- Multiple focus traps competing.
- Background scroll unlocking too early.
- Focus restored to the wrong element.

**Solution:** Introduce a centralized Modal Manager.

Responsibilities:

1. Maintain modal stack.
2. Assign stacking order.
3. Activate only the topmost modal.
4. Manage focus ownership.
5. Coordinate scroll locking.
6. Restore focus to the correct previous element.

A stack is more reliable than independent modal instances managing their own global behavior.

## 3. Animation and unmounting

Consider this implementation:

```jsx
{open && <Modal />}
```

When `open` becomes false, React immediately unmounts the modal.

This means an exit animation cannot complete.

Instead, distinguish visibility from mounting.

```javascript
const [isMounted, setIsMounted] = useState(open);
const [isVisible, setIsVisible] = useState(open);
```

Lifecycle:

```text
Open
  ↓
Mount component
  ↓
Start enter animation
  ↓
Display modal
  ↓
User closes
  ↓
Start exit animation
  ↓
Animation completes
  ↓
Unmount component
```

For production, use transition lifecycle callbacks or an animation library rather than depending on arbitrary timeout durations.

## 4. Performance optimization

A modal usually does not need aggressive optimization, but a reusable modal library should avoid unnecessary work.

| Problem | Solution |
|---|---|
| Parent re-renders | Keep modal state isolated |
| Heavy modal content | Lazy load content |
| Expensive child rendering | React.memo where justified |
| Large images | Lazy loading |
| Repeated event listeners | Centralized event management |
| Expensive focus queries | Query when opening or when focusable content changes |
| Unnecessary mounting | Render only when required |

### Lazy loading example

```jsx
const PaymentModal = lazy(
  () => import("./PaymentModal")
);
```

```jsx
<Suspense fallback={<Spinner />}>
  {open && <PaymentModal />}
</Suspense>
```

This prevents loading large modal-specific functionality before it is needed.

## 5. Handling asynchronous operations

Example: Delete account.

What happens when the user clicks Confirm?

```javascript
async function handleDelete() {
  try {
    setLoading(true);

    await deleteAccount();

    setOpen(false);
  } catch (error) {
    setError("Unable to delete account");
  } finally {
    setLoading(false);
  }
}
```

Design considerations:

- Disable duplicate submissions.
- Show loading feedback.
- Display errors inside the dialog.
- Decide whether closing is allowed during submission.
- Handle network timeouts.
- Prevent stale async responses from modifying a newer modal instance.

## 6. SSR and hydration

This is another good senior-level discussion.

React Portal uses browser DOM APIs, so directly accessing `document` during server rendering can cause errors.

Incorrect:

```javascript
const root = document.getElementById("modal-root");
```

This executes during rendering.

Better:

```jsx
function ModalPortal({ children }) {
  const [container, setContainer] =
    useState(null);

  useEffect(() => {
    setContainer(
      document.getElementById("modal-root")
    );
  }, []);

  if (!container) return null;

  return createPortal(children, container);
}
```

This accesses the browser DOM after mounting.

In production, also ensure that the modal root exists and that the initial server/client rendering behavior is consistent.

## 7. Native HTML Dialog vs custom React Modal

A very likely interviewer question.

<grid columns={2} gap={2}>
  <grid-item>
    <box border radius="lg" padding={3} gap={2}>
      **Native Dialog**
      <badge color="success">Built-in features</badge>
      - `showModal()`
      - Escape behavior
      - Top layer
      - Native modal semantics
      - Browser-managed backdrop
    </box>
  </grid-item>
  <grid-item>
    <box border radius="lg" padding={3} gap={2}>
      **Custom React Modal**
      <badge color="info">More flexibility</badge>
      - Custom composition
      - Consistent design system
      - Custom lifecycle
      - Flexible animations
      - Application-level stacking
    </box>
  </grid-item>
</grid>

Example native implementation:

```javascript
const dialogRef = useRef(null);

function openDialog() {
  dialogRef.current?.showModal();
}

function closeDialog() {
  dialogRef.current?.close();
}
```

```jsx
<dialog ref={dialogRef}>
  <h2>Delete Account?</h2>

  <button onClick={closeDialog}>
    Cancel
  </button>
</dialog>
```

**My decision:** For a design-system component, I would evaluate native `<dialog>` first because it provides valuable browser-level modal behavior. I would choose a custom implementation when we need specific cross-browser behavior, complex stacking, custom lifecycle, or design-system requirements that native behavior does not satisfy.

Neither approach eliminates the need to test accessibility and focus behavior.

## 8. Edge cases interviewers expect

| Scenario | How to handle |
|---|---|
| Escape pressed multiple times | Close only the topmost modal |
| Double click Open | Prevent duplicate modal entries |
| Trigger element removed | Use a safe focus restoration fallback |
| No focusable elements | Focus the dialog container |
| Click inside modal | Do not close |
| Click backdrop | Close only when configured |
| Nested dialogs | Centralized stack management |
| Component unmounts | Clean up listeners and global styles |
| Async request fails | Keep modal open and display error |
| Mobile viewport | Use responsive sizing and scrolling |
| Browser Back | Define behavior explicitly if URL-driven modals are supported |
| Reduced motion | Disable or reduce transitions |

---

# Complete architecture recap

Here is the final architecture you should be able to draw on a whiteboard.

<box border radius="lg" padding={3} gap={2}>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} align="center">
    **Application**

    <text color="secondary" size="xs">Trigger · Business logic · API calls</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={3} align="center">
    **Modal Controller**

    <text color="secondary" size="xs">Controlled state · Modal stack · Lifecycle</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box border radius="md" padding={3} gap={2}>
    **Modal Component**
    <grid columns={2} gap={2}>
      {#each ["Portal","Overlay","Dialog","Header","Body","Footer"] as item}
        <grid-item>
          <box background="surface-secondary" padding={2} radius="md" align="center">
            <text weight="medium" size="sm">{item}</text>
          </box>
        </grid-item>
      {/each}
    </grid>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box border radius="md" padding={3} gap={2}>
    **Cross-cutting infrastructure**
    - Focus management
    - Keyboard event management
    - Scroll locking
    - Accessibility
    - Animation lifecycle
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="surface-secondary" radius="md" padding={3} align="center">
    **DOM / Browser**
    <text color="secondary" size="xs">Portal · Top layer or stacking context · User interaction</text>
  </box>
</box>

# Interviewer follow-up questions

These are the questions I would prepare before attending a senior frontend system design interview.

{@body const questions = [{q:"Why do we use React Portal instead of position: fixed?",a:"Portals escape problematic DOM ancestors, including overflow clipping and stacking contexts. Position: fixed alone does not escape every containing-block or stacking-context issue."},{q:"How do you implement focus trapping?",a:"Save the previous active element, move focus into the dialog, constrain Tab and Shift+Tab navigation, handle dynamic focusable content, and restore focus on close."},{q:"How do you support multiple modals?",a:"Use a centralized stack. Only the topmost dialog owns keyboard handling and focus trapping. Coordinate scroll lock and restore focus to the previous dialog."},{q:"Should modal state live in the parent or modal?",a:"Support controlled and uncontrolled APIs. Prefer controlled state for complex workflows and application-level orchestration."},{q:"How do you prevent background scrolling?",a:"Use centralized scroll locking with reference counting or stack ownership. Restore the original styles only after the final modal closes."},{q:"How do you handle exit animations?",a:"Keep the modal mounted while the exit transition runs, then unmount after the transition completes."},{q:"How do you make the modal accessible?",a:"Use dialog semantics, accessible labeling, focus trapping, inert background content, keyboard support, and correct focus restoration."},{q:"How do you prevent multiple Escape handlers?",a:"Centralize keyboard handling in the modal manager and dispatch the close action only to the active topmost modal."},{q:"How would you support URL-driven modals?",a:"Represent modal state in routing or query parameters, support browser Back/Forward, and ensure direct navigation and refresh behave consistently."},{q:"Would you use native dialog or build your own?",a:"Evaluate native dialog first. Choose custom infrastructure when product requirements need more control over composition, lifecycle, stacking, or browser compatibility."}]}
{@body const [expanded,setExpanded] = DIL.useState([])}
<box border radius="lg" padding={2} gap={1}>
  <row align="center" justify="between">
    **10 questions to practice**
    <text color="secondary" size="xs" tabularNums>{expanded.length}/10 explored</text>
  </row>
  {#each questions as item,i}
    <pressable onClick={()=>setExpanded(old=>old.includes(i)?old.filter(x=>x!==i):[...old,i])} padding={2} radius="md" gap={2}>
      <row align="center" gap={2}>
        <badge>{i+1}</badge>
        <box flex="1">
          **{item.q}**
        </box>
        <icon name={expanded.includes(i)?"chevron-up":"chevron-down"} color="secondary"/>
      </row>
      {#if expanded.includes(i)}
        <box background="surface-secondary" padding={3} radius="md">
          {item.a}
        </box>
      {/if}
    </pressable>
    {#if i!==questions.length-1}
      <divider color="subtle"/>
    {/if}
  {/each}
</box>

# How to conclude in the interview

A good 60-second summary:

> I would build the Modal Dialog as a reusable, composition-based component with a centralized controller.
>
> The application owns business state, while the modal infrastructure handles rendering, focus management, keyboard events, scroll locking, and lifecycle.
>
> I would use React Portals to isolate the modal from the application DOM hierarchy. For nested modals, I would maintain a centralized stack and ensure only the topmost modal receives keyboard and focus interactions.
>
> Accessibility is a first-class requirement, particularly focus trapping, screen-reader semantics, keyboard navigation, and focus restoration.
>
> Finally, I would optimize lazy loading, animation lifecycle, cleanup, and SSR compatibility. I would also evaluate native HTML Dialog before committing to a custom implementation.

---

**My interview advice:** For this component, spend the most time on three deep dives: **focus management, nested modal stack management, and portal/lifecycle architecture.** These distinguish a senior frontend design answer from a basic component implementation. <MemoryCite />

---
