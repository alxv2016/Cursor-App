# Storybook Style Guide (React + TypeScript)

**Version:** 1.0  
**Date:** 2026-03-20  
**Context:** Complements [03_BiteMatch_Development_Plan.md](./03_BiteMatch_Development_Plan.md) (Storybook in Phase 0) and [04_React_TypeScript_Style_Guide.md](./04_React_TypeScript_Style_Guide.md) (components, types, CSS Modules). For copy inside stories and docs blocks, align with [05_BiteMatch_UX_Writing_Styleguide.md](./05_BiteMatch_UX_Writing_Styleguide.md).

This document defines **how** we use Storybook: story shape, file placement, controls, decorators, and boundaries with app data. Treat it as the default for new stories; migrate older CSF2-style stories when touching them.

---

## 1. Goals

| Goal | What Storybook is for |
|------|------------------------|
| **Isolation** | Develop and review UI without full app wiring. |
| **Documentation** | Living catalog of variants, states, and usage notes. |
| **Regression signal** | Visual + interaction checks in CI when you adopt them. |
| **Design ↔ engineering** | Shared language for tokens, components, and states. |

Storybook is **not** a substitute for unit/integration tests of business logic, and **not** the place to pin unstable mock implementation details for primitives.

---

## 2. Principles

1. **Stories target presentational components first.** If a screen needs repositories or routers, wrap it in decorators with fake providers or small story-only fixtures—not deep imports from production mock singletons unless that is an intentional “integration story.”
2. **Prefer Component Story Format 3 (CSF3).** Use `Meta` and `StoryObj` (or `satisfies Meta<typeof Component>`) for typed, discoverable stories.
3. **Colocate stories** beside the component they describe unless you have a strong reason for a dedicated `stories/` package (monorepos).
4. **Name stories for user-observable state**, not implementation (`Loading` not `WhenQueryIsPending`).
5. **Deterministic visuals.** Fixed dates, stable IDs, and seeded data in args—avoid `Date.now()` or random values in default stories.
6. **Global styles in preview only.** Import app-wide tokens, resets, and fonts in `.storybook/preview` so every story matches production chromatically.

---

## 3. Setup expectations

- **Framework:** `@storybook/react-vite` (or the React framework matching your bundler). Keep Storybook on the same major as the team standard; upgrade intentionally.
- **Scripts (from the development plan):** `npm run storybook` and `npm run build-storybook` (or pnpm/yarn equivalents).
- **TypeScript:** Reuse the app `tsconfig` paths/aliases so story imports match app code.
- **Recommended addons (baseline):**
  - `@storybook/addon-a11y` — catch obvious accessibility issues in the sidebar.
  - `@storybook/addon-interactions` + `@storybook/test` (or Testing Library inside `play`) — encode critical interactions.
  - `@storybook/addon-themes` or a small custom decorator if you maintain light/dark tokens.

Document any **required** env vars for stories in the repo README so CI and new contributors are not blocked.

---

## 4. File naming and placement

| Convention | Rule |
|------------|------|
| **Co-located file** | `ComponentName.stories.tsx` next to `ComponentName.tsx`. |
| **Title segments** | Use `/` in `title` for sidebar hierarchy: `UI/Button`, `Features/Session/SessionCard`. |
| **Feature scope** | Shared primitives under `UI/` (or `Foundation/`); feature widgets under `Features/<Feature>/`. |

Avoid a flat list of dozens of components at the root of the sidebar; **group by domain or layer**.

---

## 5. Story module shape (CSF3)

Prefer **typed** meta and explicit `Story` exports so controls and args stay accurate.

```tsx
import type { Meta, StoryObj } from '@storybook/react';
import { SessionCard } from './SessionCard';

const meta = {
  title: 'Features/Session/SessionCard',
  component: SessionCard,
  tags: ['autodocs'],
  parameters: {
    layout: 'centered',
  },
  args: {
    title: 'Friday dinner',
    memberCount: 3,
  },
} satisfies Meta<typeof SessionCard>;

export default meta;
type Story = StoryObj<typeof meta>;

export const Default: Story = {};

export const SingleMember: Story = {
  args: { memberCount: 1 },
};

export const LongTitle: Story = {
  args: {
    title: 'Very long session name that should truncate or wrap gracefully',
  },
};
```

### 5.1 `tags`

- Use `autodocs` on components that should generate **Docs** pages when using Storybook’s docgen pipeline.
- Reserve `dev-only` or custom tags for stories you want to filter in CI (if you configure tag filters).

### 5.2 `args` vs explicit JSX

- **`args`** — Prefer when the story is “same component, different props.” Keeps controls wired automatically.
- **Render function** — Use when you need layout scaffolding, multiple instances, or slot-like children that are awkward as flat args.

```tsx
export const InStack: Story = {
  render: (args) => (
    <div style={{ display: 'grid', gap: 16 }}>
      <SessionCard {...args} memberCount={2} />
      <SessionCard {...args} memberCount={5} />
    </div>
  ),
};
```

---

## 6. Arg types and controls

- **`argTypes`** — Document enums, fine-tune control types (`'select'`, `'boolean'`), and hide irrelevant props.
- **Action args** — Use `fn()` from `@storybook/test` (or legacy `action` addon patterns) for callbacks so interactions appear in the **Actions** panel without leaking console noise in every snapshot.

```tsx
import { fn } from '@storybook/test';

const meta = {
  // ...
  args: {
    onOpen: fn(),
  },
} satisfies Meta<typeof SessionCard>;
```

- **Do not** rely on controls for **structurally complex** props (nested graphs). Prefer small fixtures + `parameters.docs.description` or separate typed wrapper components.

---

## 7. Decorators

Use decorators for **cross-cutting story context**, not for one-off hacks.

| Use case | Pattern |
|----------|---------|
| **Router** | `MemoryRouter` with initial entries matching the story. |
| **i18n** | Wrap with the same `I18nextProvider` (or stub) as the app. |
| **Theme / tokens** | CSS class on `document.body` or a theme provider; keep token CSS imported in preview. |
| **React Query / context** | Provide a **test client** or minimal provider with static data. |

Order matters: **outer** decorators should mirror app order (theme → router → data).

```tsx
// .storybook/preview.tsx — illustrative
export const decorators = [
  (Story) => (
    <MemoryRouter>
      <Story />
    </MemoryRouter>
  ),
];
```

---

## 8. Essential states

Every shared component worth shipping should expose stories (or docs blocks) for:

| State | Why |
|-------|-----|
| **Default / happy path** | Baseline for design review. |
| **Loading** | Skeletons and spinners; avoid layout shift. |
| **Empty** | Zero-data UX; copy per UX styleguide. |
| **Error / invalid** | Inline errors, banners; keyboard and screen reader labels. |
| **Disabled / read-only** | Visual and interaction parity. |
| **Responsive / constrained width** | Use `parameters.viewport` or layout decorators. |

You do not need every permutation—**cover representative edge cases** that broke you before.

---

## 9. Styling (CSS Modules + tokens)

- Stories import the same **`*.module.css`** as components; do not duplicate token values in story-only CSS except for layout scaffolds (`display: grid`, flex gaps).
- **Token showcase** stories (Phase 0) live as dedicated MDX or React pages under something like `Design System/ Tokens`—they document **variables**, not product screens.
- When mocking **images**, use stable local assets or SVG placeholders so visual tests do not flake on remote URLs.

---

## 10. Interaction tests (`play`)

Use `play` for short, **critical** user flows (open a dialog, submit a form, keyboard navigate). Keep plays **fast** and **idempotent**.

```tsx
import { expect, userEvent, within } from '@storybook/test';

export const OpensOnClick: Story = {
  play: async ({ canvasElement, step }) => {
    const canvas = within(canvasElement);
    await step('Click primary action', async () => {
      await userEvent.click(canvas.getByRole('button', { name: /continue/i }));
    });
    await expect(canvas.getByRole('dialog')).toBeVisible();
  },
};
```

- Prefer **role/name** queries—aligned with React Testing Library and [04 accessibility baseline](./04_React_TypeScript_Style_Guide.md#9-accessibility-baseline).
- Avoid **arbitrary timeouts**; use `waitFor`-style utilities from your test stack when async.

---

## 11. MDX and documentation pages

- Use **MDX** (or autodocs) for **usage guidelines**: when to use a component, accessibility notes, and props tables.
- Keep **marketing or product narrative** in Notion/PRD; Storybook docs should stay **close to code** and update with the component.
- For design tokens, show **copy-pastable CSS variable names** (e.g. `var(--color-text-primary)`).

---

## 12. Accessibility

- Run the **a11y addon** locally before merging substantial UI changes; fix violations or document accepted exceptions.
- Stories should use **realistic labels** and headings—not `lorem` without `aria-*` where it would mislead assistive tech.
- For **focus traps** (modals), include at least one story demonstrating keyboard **open/close** in `play`.

---

## 13. Performance and hygiene

- Do not import **entire** app shells or large charts unless the story needs them; **lazy-load** heavy demos when possible.
- Split **huge** fixtures into `*.fixtures.ts` beside the story file.
- **Delete** obsolete stories when components are removed—Storybook clutter confuses reviewers.

---

## 14. CI and publishing

- **`build-storybook`** output should be reproducible; pin Node and lockfile in CI.
- If you use **visual regression** (Chromatic or similar), define which stories are **included/excluded** via tags or config so snapshots stay meaningful.
- Fail builds on **a11y** or **interaction** failures only when noise is low enough to be actionable; otherwise run as warnings first.

---

## 15. Boundaries with mocks and repositories

Aligned with the mock-first plan:

| Layer | Story approach |
|-------|----------------|
| **Presentational** (`components/`) | Pass data via args; no repository imports. |
| **Feature containers** | Optional “wired” story with **in-memory** fake or small fixture; label the story title or description as `Integration`. |
| **Domain logic** | Test in unit tests; story only if visualization helps (rare). |

This keeps primitives **stable** when mock adapters change.

---

## 16. Checklist (before merging UI)

- [ ] Story file colocated; sidebar `title` uses consistent grouping.
- [ ] CSF3 with typed `Meta` / `StoryObj` (or `satisfies`).
- [ ] Default + loading/empty/error (as applicable) covered.
- [ ] Callbacks use `fn()` (or equivalent) for Actions panel clarity.
- [ ] No flaky time/random in default args.
- [ ] Global styles/tokens load via preview; story matches app chrome.
- [ ] a11y addon run on new interactive components.
- [ ] Critical interaction covered with `play` when bugs have regressed before.

---

*End of guide.*
