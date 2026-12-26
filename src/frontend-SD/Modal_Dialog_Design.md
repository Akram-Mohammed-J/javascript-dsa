# Modal Dialog Component — Frontend System Design (RADIO Framework)

## Problem statement

Design a reusable, accessible, performant **Modal Dialog** component that can be used across applications such as e-commerce apps, social media products, and enterprise dashboards.

Typical use cases:
- Confirmation dialogs
- Login/signup
- Settings dialogs
- Multi-step forms
- Image preview / gallery
- Payment confirmation
- Unsaved changes warning

Goal: build a reusable UI primitive that handles focus, accessibility, stacking, lifecycle, and integration correctly.

---

## Interview roadmap — RADIO

| Section | Topics | Time |
|---|---|---:|
| R — Requirements | Scope and requirements | 5 min |
| A — Architecture | Rendering, composition, lifecycle | 12 min |
| D — Data Model | Config, lifecycle state, stack | 5 min |
| I — Interfaces / APIs | Component props and contracts | 8 min |
| O — Optimizations | Accessibility, edge cases, trade-offs | 15 min |

---

# R — Requirements

## Functional requirements

### P0
- Open and close modal
- Render arbitrary content
- Close with Escape
- Close with close button
- Show backdrop
- Prevent background scrolling
- Restore focus on close
- Support keyboard navigation

### P1
- Optional close on outside click
- Nested modals
- Different sizes
- Header/body/footer slots
- Animations
- Controlled and uncontrolled modes

### P2
- Confirmation dialogs
- Multi-step flows
- Responsive layouts
- Async operations inside modal

## Non-functional requirements

| Requirement | Expected behavior |
|---|---|
| Accessibility | WCAG-compatible keyboard and screen-reader support |
| Performance | Avoid unnecessary app rerenders |
| Reliability | Correct cleanup of listeners and focus |
| Reusability | Reusable across apps |
| Responsiveness | Mobile and desktop support |
| Maintainability | Clear component APIs |
| Security | Avoid unsafe rendering patterns |

---

# A — Architecture

## High-level architecture

```mermaid
flowchart LR
    U[User Action\nclick button / keyboard shortcut]

    subgraph FRONTEND[Modal Layers]
      APP[Application Layer\nfeature workflow]
      CTRL[Modal Controller\nopen/close + stack state]
      ACC[Accessibility Layer\nfocus trap + escape + scroll lock]
      PORTAL[Portal Layer\noutside normal DOM tree]
      VIEW[Dialog View\noverlay + content + actions]
    end

    U --> APP
    APP --> CTRL
    CTRL --> ACC
    CTRL --> PORTAL
    PORTAL --> VIEW
    VIEW -->|close / submit / nested open| CTRL
```

## Main building blocks

| Component | Responsibility |
|---|---|
| ModalProvider | Global modal stack and lifecycle |
| ModalRoot | Controls rendering and active modals |
| ModalPortal | Renders outside normal app DOM hierarchy |
| ModalOverlay | Backdrop |
| ModalContent | Dialog container |
| ModalHeader | Title and close button |
| ModalBody | Arbitrary content |
| ModalFooter | Action buttons |
| FocusManager | Focus trap and restoration |
| KeyboardManager | Escape handling |
| ScrollLockManager | Prevent background scroll |

## Why use a Portal?

Rendering a modal inside arbitrary parent layout containers can cause:
- clipping via `overflow: hidden`
- stacking-context problems
- positioning issues

Portals move the DOM placement while preserving React ownership.

```tsx
function ModalPortal({ children }: { children: React.ReactNode }) {
  return createPortal(children, document.getElementById("modal-root")!);
}
```

## Controlled vs uncontrolled

Support both patterns, but prefer controlled mode for complex workflows.

```tsx
<Modal open={open} onClose={() => setOpen(false)} />
```

---

# D — Data Model

## Modal configuration

```ts
type ModalConfig = {
  id: string;
  open: boolean;
  title?: string;
  size?: "small" | "medium" | "large" | "fullscreen";
  closeOnEscape?: boolean;
  closeOnOverlayClick?: boolean;
  showCloseButton?: boolean;
  isLoading?: boolean;
};
```

## Modal state

```ts
type ModalState = {
  isOpen: boolean;
  isClosing: boolean;
  activeModalId: string | null;
  previousFocusElement: HTMLElement | null;
};
```

## Nested modal stack

```ts
const modalStack = [
  { id: "settings", type: "settings" },
  { id: "change-password", type: "form" }
];
```

Important rule:
- only the topmost modal should own keyboard handling and focus trapping

---

# I — Interfaces / APIs

## Public API

```ts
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

## Composition API

```tsx
<Modal open={open} onClose={handleClose}>
  <Modal.Header>Delete Account</Modal.Header>
  <Modal.Body>Are you sure?</Modal.Body>
  <Modal.Footer>
    <button onClick={handleClose}>Cancel</button>
    <button onClick={handleDelete}>Delete</button>
  </Modal.Footer>
</Modal>
```

## Accessibility semantics

```tsx
<div
  role="dialog"
  aria-modal="true"
  aria-labelledby="modal-title"
  aria-describedby="modal-description"
  tabIndex={-1}
>
```

---

# O — Optimizations and Deep Dives

## 1. Portals and stacking
- Use portals to avoid layout clipping and stacking issues.

## 2. Focus management
- Move focus into dialog
- Trap focus
- Restore focus to trigger on close

## 3. Nested modal management
- Centralized stack
- Only topmost modal is interactive

## 4. Animation lifecycle
- Keep mounted during exit animation
- Unmount after transition completes

## 5. Async operations
- Loading state
- Disable duplicate submission
- Keep error state inside modal

## 6. SSR compatibility
- Access DOM only after mount

## 7. Native `<dialog>` vs custom modal
- Evaluate native first
- choose custom if product requirements need more control

---

# Hero topic — Focus management and focus trapping

If I choose one hero topic for a Modal Dialog interview, I would choose **focus management**.

This is the best hero topic because it separates a basic popup implementation from a true production-quality, accessible dialog system.

### Core problem

When a modal opens, keyboard and assistive-technology users need the application to behave differently:
- focus must move into the modal
- focus must stay inside the active modal
- background content must become inactive
- focus must return somewhere sensible when the modal closes

If this is handled poorly, the dialog may look fine visually but be unusable in practice.

### Key principle

> A modal is not just layered content on the screen — it is a temporary focus context.

### Required behavior

When the modal opens:
1. Save the currently focused element
2. Move focus into the dialog
3. Find the correct initial focus target
4. Trap `Tab` and `Shift+Tab` inside the dialog
5. Prevent focus from moving behind the overlay

When the modal closes:
1. Remove the trap
2. Clean up listeners
3. Restore focus to the original trigger or safe fallback

### Why this matters

Without focus management:
- keyboard users can tab behind the modal
- screen-reader users lose context
- users may not know where they are after close
- nested modals become chaotic

### Implementation idea

```ts
const previousFocus = document.activeElement as HTMLElement | null;
modalRef.current?.focus();
```

Conceptual focus trap:

```ts
function handleKeyDown(event: KeyboardEvent) {
  if (event.key !== "Tab") return;

  const focusable = modalRef.current?.querySelectorAll(
    'button, input, select, textarea, a[href], [tabindex]:not([tabindex="-1"])'
  );

  if (!focusable?.length) {
    event.preventDefault();
    modalRef.current?.focus();
    return;
  }

  const first = focusable[0] as HTMLElement;
  const last = focusable[focusable.length - 1] as HTMLElement;

  if (event.shiftKey && document.activeElement === first) {
    event.preventDefault();
    last.focus();
  }

  if (!event.shiftKey && document.activeElement === last) {
    event.preventDefault();
    first.focus();
  }
}
```

For production, use a well-tested focus management approach rather than relying only on a simple selector.

### Edge cases to mention
- no focusable children
- disabled or hidden controls
- nested modals
- opener element removed from DOM before close
- async content inserted after modal opens

### Nested modal rule

In stacked modals:
- only the topmost modal traps focus
- the lower modal should remain inert until reactivated

### Trade-off statement

Focus management adds complexity, but it is not optional complexity. It is core dialog correctness.

### Strong interview summary

> The most important part of a modal system is focus management. I would treat the modal as a temporary focus scope, move focus into it on open, trap keyboard navigation inside it, make background content inert, and restore focus safely on close. That turns a visual overlay into an actually accessible dialog component.

---

# Final design decisions

| Concern | Choice | Why |
|---|---|---|
| Rendering | Portal | avoid clipping and stacking issues |
| API | Controlled + uncontrolled | flexibility |
| Nested modals | Central stack | correctness |
| Accessibility | Focus trap + semantics | usable dialog behavior |
| Exit animations | Separate mounted vs visible state | smooth lifecycle |
| SSR | DOM access after mount | avoid hydration/runtime errors |

---

# Closing statement

> I would build the Modal Dialog as a reusable, composition-based primitive with a centralized controller, portal rendering, and first-class accessibility behavior. The most important deep dive is focus management, because that is what makes the component truly modal for keyboard and assistive-technology users, not just visually centered on the page.
