# React & TypeScript Coding Style Guide

**Version:** 1.0  
**Date:** 2026-03-20  
**Context:** Complements [03_BiteMatch_Development_Plan.md](./03_BiteMatch_Development_Plan.md) (React + TypeScript, CSS variables + CSS Modules, mock-first architecture).

This document defines conventions for writing maintainable, predictable React code with TypeScript. Treat it as the default for new work; existing code may diverge until refactored intentionally.

---

## 1. Principles

1. **Types first** — Prefer compile-time guarantees over runtime checks for shape and contracts.
2. **Colocate by feature when it scales** — Shared UI stays generic; feature-specific code lives near the feature.
3. **Explicit over clever** — Readable flow beats dense one-liners.
4. **Stable boundaries** — UI components should not depend on mock details; depend on interfaces and adapters (repositories).

---

## 2. Project & file organization

### 2.1 Suggested structure (align with development plan)

| Area | Purpose |
|------|---------|
| `src/components/` | Reusable, presentational UI (buttons, inputs, layout shells) |
| `src/features/<feature>/` | Route-level or domain slice: screens, feature hooks, local types |
| `src/domain/` | Entity types and pure business rules (no React) |
| `src/data/` | Repository interfaces and implementations (mock now, API later) |
| `src/mocks/` | Fixtures and mock adapters |
| `src/hooks/` | Cross-cutting hooks reused by multiple features |
| `src/styles/` | Global tokens, resets, and non-module global rules |

Adjust names to match the scaffold you adopt; keep **domain and data boundaries** clear.

### 2.2 File naming

- **Components:** `PascalCase.tsx` (e.g. `SessionCard.tsx`).
- **Hooks:** `useThing.ts` or `useThing.tsx` if JSX is required.
- **Utilities / non-component modules:** `camelCase.ts`.
- **CSS Modules:** `ComponentName.module.css` beside the component.
- **Tests:** Co-locate as `ComponentName.test.tsx` or under `__tests__/` per team preference—pick one and stay consistent.

### 2.3 One component per file (default)

Export a single primary component from `ComponentName.tsx`. Small, tightly coupled helpers may live in the same file if they are not reused elsewhere; otherwise extract.

---

## 3. TypeScript

### 3.1 Strictness

- Enable `strict` mode in `tsconfig.json`.
- Avoid `any`. Use `unknown` when the shape is truly unknown, then narrow.
- Prefer `interface` for object shapes that may be extended; use `type` for unions, intersections, and utility compositions.

### 3.2 Props and component typing

- Define props with an explicit type or interface; avoid inline-only huge prop lists in the function signature.

```tsx
type SessionCardProps = {
  title: string;
  memberCount: number;
  onOpen: () => void;
};

export function SessionCard({ title, memberCount, onOpen }: SessionCardProps) {
  // ...
}
```

- Use `React.ReactNode` for `children` when needed; prefer narrowing (`string`, specific element types) when you rely on structure.
- For components that forward DOM props, use intersection types with care:

```tsx
type ButtonProps = React.ComponentProps<'button'> & {
  variant?: 'primary' | 'secondary';
};
```

### 3.3 Derive types from data, not duplicates

- Infer from constants with `as const` and `typeof` / `satisfies` where it reduces drift.
- For API-like objects, define **source-of-truth types** in `domain` and map DTOs explicitly if shapes differ.

### 3.4 Functions

- Prefer explicit return types for **public** exports and non-trivial functions (domain logic, hooks returning large objects).
- For simple React components returning `JSX`, implicit JSX return is acceptable.

### 3.5 Nullability

- Prefer **optional properties** (`prop?: string`) when absence is meaningful; use unions (`T | null`) when you must distinguish “loaded empty” vs “not loaded”.
- Narrow with early returns or type guards before use.

---

## 4. React components

### 4.1 Function components only

Use function components. Do not add new class components.

### 4.2 Ordering inside a component (recommended)

1. Hooks at the top (see §5).
2. Derived values (`const fullName = ...`).
3. Event handlers (`const handleSubmit = useCallback(...)` when needed).
4. Effects.
5. Early returns for loading/error/not authorized.
6. Main render JSX.

### 4.3 Props and decomposition

- Destructure props in the parameter list for clarity.
- Avoid spreading unknown objects onto DOM elements unless intentional and typed (`ComponentProps` pattern).

### 4.4 Conditional rendering

- Prefer `&&` only when the left-hand side is always boolean-safe; for numbers/strings use ternaries or explicit comparisons to avoid rendering `0`.
- Extract non-trivial conditionals into well-named booleans.

### 4.5 Lists and keys

- Use **stable, unique IDs** from data as `key`. Avoid array index as `key` when list order/items change.
- Do not use random keys per render.

### 4.6 Composition

- Prefer composition (children, slots, small subcomponents) over prop explosion (`header`, `footer`, `sidebar`, … as fifteen booleans).

---

## 5. Hooks

### 5.1 Rules of Hooks

Follow React’s rules: only call hooks at the top level of React functions, not inside loops, conditions, or nested non-component functions.

### 5.2 `useState`

- Keep state minimal; derive values with `useMemo` only when computation is expensive or referential stability matters.
- Prefer **reducers** (`useReducer`) when multiple state fields update together or transitions are event-driven and complex.

### 5.3 `useEffect`

- Effects are for **synchronizing with external systems** (subscriptions, timers, imperative APIs) and post-render tasks that truly depend on the render cycle.
- Prefer **event handlers** for user-triggered logic that does not need to re-run on arbitrary dependency changes.
- Always specify correct dependency arrays; suppressing `eslint-plugin-react-hooks` warnings requires a **documented** reason.
- Clean up subscriptions and listeners in the effect return function.

### 5.4 `useCallback` / `useMemo`

- Use to preserve referential equality when passing callbacks or objects to **memoized children** or as effect dependencies—not by default on every function.
- Do not wrap every handler in `useCallback` “just in case”.

### 5.5 `useRef`

- Use for mutable values that should not trigger re-renders, DOM references, or storing previous props/state when necessary.

### 5.6 Custom hooks

- Prefix with `use`. Return stable shapes: tuples for small APIs; objects for larger ones.
- Keep hooks focused; compose smaller hooks rather than one giant hook per page.

---

## 6. State & data fetching (mock-first)

- UI reads through **repository interfaces**; mock implementations live in `data` / `mocks`.
- Represent async state explicitly: e.g. `idle | loading | success | error` (discriminated unions improve safety).
- Avoid duplicating server-shaped state in many places; lift shared session state to a provider when multiple routes consume it (as in the development plan).

---

## 7. Styling (CSS Modules + variables)

Per project conventions:

- **No Tailwind / Shadcn** for this codebase.
- Use **CSS custom properties** for design tokens (color, spacing, type scale).
- Use **CSS Modules** for component-scoped class names.
- Prefer class composition over inline styles except for truly dynamic values (e.g. progress width)—even then, prefer CSS variables set on `style` when practical.
- Use `:global(...)` sparingly in modules; document why when used.

Naming classes in modules: **`camelCase` or `kebab-case`**—pick one project-wide; `camelCase` often pairs well with `styles.container` imports.

---

## 8. Performance

- **Measure before optimizing.** Use React DevTools Profiler when unsure.
- Use `React.memo` for components that re-render often with stable props and non-trivial subtree cost.
- Split large bundles with `React.lazy` + `Suspense` for route-level code splitting when the app grows.
- Debounce or throttle **expensive** handlers driven by high-frequency events (resize, scroll, rapid input)—not every `onChange`.

---

## 9. Accessibility (baseline)

- Use semantic HTML (`button` for actions, `a` for navigation, headings in order).
- Ensure keyboard operability and visible `:focus-visible` styles (see global base styles in the development plan).
- Associate labels with inputs (`htmlFor` / `id` or `aria-label` when a visible label is impossible).
- Announce important dynamic updates with live regions when appropriate.
- For deeper audits, use the project accessibility skill / WCAG 2.2 references as needed.

---

## 10. Error handling & UX

- Handle **expected** failures (network, validation) with typed error states and user-facing copy.
- Let **unexpected** errors bubble to an error boundary at route or app level where applicable.
- Do not swallow errors silently; log or report in a way appropriate to the environment.

---

## 11. Imports

- Order: external packages → absolute or aliased internal → relative. Separate groups with a blank line if your formatter does not already.
- Prefer **named exports** for components and utilities to improve refactoring and tree-shaking clarity; default exports are acceptable for route `lazy` boundaries if you standardize that pattern.
- Avoid barrel files (`index.ts`) that re-export very large graphs unless you manage bundle impact and circular dependency risk.

---

## 12. Testing & Storybook

- Storybook: define stories for shared components and critical states (loading, empty, error). For file layout, CSF3 patterns, controls, decorators, and mock boundaries, use [06_Storybook_Style_Guide.md](./06_Storybook_Style_Guide.md).
- Tests: favor testing behavior users care about; use React Testing Library patterns (query by role/label) rather than implementation details.
- Keep **deterministic** tests: avoid real timers and network; inject repositories or mock fetch.

---

## 13. Comments & documentation

- Comment **why**, not what—the code shows what.
- Document non-obvious domain rules and invariants near `domain` logic.
- Avoid JSDoc on every trivial prop; use it for public APIs and tricky hooks.

---

## 14. Git & review hygiene

- Keep commits and PRs scoped; pair refactors with behavior-preserving tests when possible.
- Prefer small PRs over “everything” PRs.

---

## 15. Quick checklist (before opening a PR)

- [ ] Types are strict; no unjustified `any`.
- [ ] Hooks follow rules and dependency arrays are intentional.
- [ ] Lists have stable keys; conditional rendering is null-safe.
- [ ] Styles use modules + tokens; no new utility-CSS framework creep.
- [ ] Accessible names and keyboard paths for interactive UI.
- [ ] Mock/data access goes through the agreed repository abstraction.

---

*End of guide.*
