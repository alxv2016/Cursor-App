# BiteMatch Development Plan (Mock-First)

**Version:** 1.1  
**Date:** 2026-03-10  
**References:** [01_BiteMatch_PRD.md](./01_BiteMatch_PRD.md) · [02_BiteMatch_Business_Process_Flow.md](./02_BiteMatch_Business_Process_Flow.md)

---

## 1. Overview

This development plan is a **frontend-first, mock-data-first** plan for BiteMatch. It delivers a fully testable client experience before any backend implementation.

At this stage, we are **not implementing Supabase or any backend services**. The goal is to validate UX, flow, and interaction quality quickly using realistic mocked data and deterministic simulation logic.

The plan remains aligned to PRD and business flows (BF-01 to BF-06), but backend persistence and realtime infrastructure are deferred.

- **Current stack:** React + TypeScript (frontend), Storybook (component development/testing), native CSS variables + CSS Modules.
- **Data strategy (current):** Local mocked datasets + browser storage + in-memory simulation.
- **Data strategy (later):** Replace mock adapters with real backend integrations (future phase).

### Frontend conventions

- **Language:** TypeScript for all React components and app code.
- **Styling:** Native CSS only. Use CSS custom properties (variables) and CSS Modules. No Tailwind CSS. No Shadcn.
- **Architecture:** Build against typed interfaces and repositories so mock providers can be swapped for API providers later.

---

## 2. Phase Summary

| Phase | Focus | Business flows | Outcome |
|-------|--------|----------------|---------|
| **0** | Foundation (mock-first) | — | React app scaffold, design tokens, Storybook setup, mock architecture |
| **1** | Session lifecycle (mocked) | BF-01, BF-02 | Create/join session with mock session state |
| **2** | Discovery & deck (mocked) | BF-03 | Filters + local mock restaurant dataset + deck generation |
| **3** | Swipe & match (simulated) | BF-04, BF-05 | Swipe interactions, consensus logic, match reveal |
| **4** | Post-match & home | BF-06 | Outbound actions, history and considerations from local storage |
| **5** | QA polish + backend readiness | — | Stable demo build + clear migration path to backend |

---

## 3. Phase 0: Foundation (Mock-First)

**Goal:** Set up a robust frontend architecture that can run end-to-end without backend dependencies.

### 3.1 Project setup

| # | Task | Deliverable | Notes |
|---|------|-------------|--------|
| 0.1 | Initialize app | React + TypeScript app (Vite) | Single app is enough for this phase |
| 0.2 | Design token foundation | Global CSS variables + CSS Modules | `:root` tokens + component-scoped modules |
| 0.3 | Color token system | Primitive + semantic color tokens | Background/surface/text/border/brand/state tokens; include dark-mode-ready naming |
| 0.4 | Typography scale | Type tokens in CSS variables | Font family, size scale, weight scale, line-height scale, letter spacing |
| 0.5 | Spacing and sizing scale | Layout tokens in CSS variables | 4/8-based spacing scale, radius scale, shadow levels, z-index conventions |
| 0.6 | Foundational UI styles | Base stylesheet and interaction defaults | CSS reset/normalize, body defaults, focus-visible, link/button/input baseline styles |
| 0.7 | Storybook setup | Storybook configured for React + TypeScript | `npm run storybook` and `npm run build-storybook` scripts |
| 0.8 | Token showcase stories | Storybook pages for tokens | Colors, typography, spacing, elevation/radius preview pages |
| 0.9 | Base UI stories | Stories for shared UI primitives | Buttons, inputs, cards, chips, loaders, empty/error states |
| 0.10 | Routing shell | Route structure for home/session/join/match | Use React Router (or equivalent) |
| 0.11 | State setup | App state strategy | Context + reducers or lightweight store |
| 0.12 | Mock data module | `src/mocks` with typed fixtures | Sessions, members, restaurants, swipes, matches |
| 0.13 | Repository interfaces | `src/domain` + `src/data` contracts | `SessionRepo`, `DeckRepo`, `SwipeRepo`, etc. |
| 0.14 | Mock repository impl | Adapter layer using in-memory + localStorage | Simulates async with small delays |
| 0.15 | Dev workflow | README, scripts, env example | `npm run dev`, `npm run build`, Storybook commands |
| 0.16 | Local runbook | Local development and testing instructions | Document how to run app and Storybook entirely on local machine |

### 3.2 Core mock model

Implement TypeScript interfaces mirroring business flow entities:

- `Session`
- `SessionMember`
- `Restaurant`
- `SessionRestaurant`
- `Swipe`
- `Match`
- `Consideration`
- `PastMatch`

Store strategy:

- **In-memory state:** active session gameplay data.
- **localStorage:** device identity, recent sessions, past matches, considerations.
- **Fixture JSON:** restaurant catalog and scenario presets.

### 3.3 Definition of done (Phase 0)

- [ ] App runs locally for development and testing (no deployment required in current phase).
- [ ] CSS variable token system is in place (color, typography, spacing/sizing, radius, elevation).
- [ ] Foundational UI styles are defined (reset/base + accessible interaction states).
- [ ] Storybook runs locally and includes stories for core UI components.
- [ ] Storybook includes token showcase docs (color, type, spacing).
- [ ] Typed domain models and repository interfaces are defined.
- [ ] Mock repositories work without backend dependencies.
- [ ] Seed data loads and can drive UI screens.

---

## 4. Phase 1: Session Lifecycle (BF-01, BF-02) - Mocked

**Goal:** Validate session creation and join flows in the client using mock session state.

### 4.1 Create session (BF-01)

| # | Task | Deliverable | Notes |
|---|------|-------------|--------|
| 1.1 | Start session CTA | Home screen entry | Mobile-first |
| 1.2 | Mock create session action | Generates session id + share code + host member | Deterministic code generator in client |
| 1.3 | Device identity simulation | Create/get `device_user_id` in localStorage | No auth |
| 1.4 | Share link UX | Copy link/code UI | Route format `/join/:code` |
| 1.5 | Session context | Client session state provider | Session metadata + role |

### 4.2 Join session (BF-02)

| # | Task | Deliverable | Notes |
|---|------|-------------|--------|
| 1.6 | Join route | Parse join code and load session | Show invalid code state if not found |
| 1.7 | Mock join action | Add participant to session mock state | Enforce unique member per session |
| 1.8 | Lobby screen | Host and participant waiting view | Show member list + status |
| 1.9 | Multi-user simulation mode | Optional debug panel to simulate 2-4 participants locally | Useful before realtime exists |

### 4.3 Definition of done (Phase 1)

- [ ] User can create session and receive share link/code.
- [ ] User can join via link/code using mocked session store.
- [ ] Lobby state updates in-app from simulated member actions.
- [ ] No backend calls are required.

---

## 5. Phase 2: Discovery & Deck (BF-03) - Mocked

**Goal:** Validate filter UX and deck quality with realistic local restaurant fixtures.

### 5.1 Location and filters

| # | Task | Deliverable | Notes |
|---|------|-------------|--------|
| 2.1 | Location input model | Manual location entry + optional geolocation fallback | Persist in local session state |
| 2.2 | Filters UI | Distance, price, cuisine, dietary, min rating, open now, service type | Match PRD fields |
| 2.3 | Filter persistence | Save filters in mock session repo | Host-only behavior in UI logic |
| 2.4 | Mid-session filter reset | Reset deck + clear round swipes | Notify participants in UI |

### 5.2 Mock restaurant data and deck generation

| # | Task | Deliverable | Notes |
|---|------|-------------|--------|
| 2.5 | Restaurant fixture pack | 100-300 restaurants in JSON | Cover cuisines, price tiers, open/closed states |
| 2.6 | Filter engine | Pure function to filter fixtures | Deterministic output for testing |
| 2.7 | Ranking strategy | Simple scoring/ranking utility | Distance + rating + diversity |
| 2.8 | Build deck action | Produce ordered deck list per session | Store in memory and local cache |
| 2.9 | Empty/error states | No-result and invalid-filter handling | Suggest filter adjustments |

### 5.3 Definition of done (Phase 2)

- [ ] Host can set filters and build a deck from mocked restaurants.
- [ ] Deck generation is deterministic and testable.
- [ ] Mid-session filter changes reset deck and swipe round.
- [ ] No Google Places integration required yet.

---

## 6. Phase 3: Swipe & Match (BF-04, BF-05) - Simulated Multiplayer

**Goal:** Prove the core game loop with swipe interactions and consensus matching.

### 6.1 Swipe deck UI

| # | Task | Deliverable | Notes |
|---|------|-------------|--------|
| 3.1 | Restaurant card component | Image, name, rating, price, cuisine, distance | CSS Modules + variables |
| 3.2 | Swipe interactions | Right=like, left=pass, up=consideration | Gesture or button fallback |
| 3.3 | Deck progression | Advance on like/pass, keep card for consideration | Per business flow |
| 3.4 | UX feedback | Motion/transition + action toasts | Keep interactions fast |

### 6.2 Simulated sync and matching

| # | Task | Deliverable | Notes |
|---|------|-------------|--------|
| 3.5 | Swipe store | Track swipes by session/member/place | Enforce unique swipe per item |
| 3.6 | Consideration store | Save considerations by device user | localStorage-backed |
| 3.7 | Consensus evaluator | Couples and group thresholds (50/70/100) | Trigger match on threshold |
| 3.8 | Match state | Create single match per session | Lock session after match |
| 3.9 | Simulated participants | Auto-play helper for non-host participants | Enables single-device testing |

### 6.3 Definition of done (Phase 3)

- [ ] Swipe loop works smoothly on mobile.
- [ ] Matching logic follows PRD and business rules.
- [ ] Match reveal triggers reliably when threshold is met.
- [ ] Entire flow can be demoed from one machine with simulation.

---

## 7. Phase 4: Post-Match & Home (BF-06)

**Goal:** Complete the end-user journey and show value loops using local persistence.

### 7.1 Post-match actions

| # | Task | Deliverable | Notes |
|---|------|-------------|--------|
| 4.1 | Directions CTA | Open map URL with lat/lng or address | External link |
| 4.2 | Reservation CTA | Mock or configured outbound link | External link |
| 4.3 | Delivery CTA | Mock or configured outbound link | External link |
| 4.4 | Reveal screen polish | Full selected restaurant details | Clear primary CTA hierarchy |

### 7.2 Home feed shell

| # | Task | Deliverable | Notes |
|---|------|-------------|--------|
| 4.5 | Home entry points | Start session + join session | Core navigation |
| 4.6 | Considerations list | Saved items from local store | Revisit flow |
| 4.7 | Past matches list | Stored local match history | Re-engagement signal |
| 4.8 | Session resume | Optional recent session shortcuts | Local only |

### 7.3 Definition of done (Phase 4)

- [ ] End-to-end user flow works with mocked data.
- [ ] Home feed surfaces considerations and past matches locally.
- [ ] Outbound actions are clickable and functional.

---

## 8. Phase 5: QA Polish and Backend Readiness

**Goal:** Stabilize the frontend prototype and make backend integration straightforward later.

### 8.1 QA and performance

| # | Task | Deliverable | Notes |
|---|------|-------------|--------|
| 5.1 | Mobile QA pass | Test critical screens on device sizes | iOS Safari + Android Chrome |
| 5.2 | Performance pass | Optimize bundle/images, interaction latency | Focus on deck interaction speed |
| 5.3 | Error resilience | Graceful handling for missing/invalid local data | Reset and recovery flows |
| 5.4 | Accessibility pass | Keyboard support, labels, contrast checks | Baseline A11y |

### 8.2 Backend migration readiness

| # | Task | Deliverable | Notes |
|---|------|-------------|--------|
| 5.5 | Data contract docs | Interface docs for each repository method | Request/response shapes |
| 5.6 | Adapter boundaries audit | Ensure no UI directly depends on mock internals | Strict repository usage |
| 5.7 | Migration checklist | Step-by-step plan to swap mock repo -> API repo | Start with sessions and swipes |
| 5.8 | Feature flags | Toggle between mock and future API providers | Environment-driven switch |

### 8.3 Definition of done (Phase 5)

- [ ] Prototype is stable for client testing and demos.
- [ ] Repository contracts are documented and backend-ready.
- [ ] Mock/API provider switch strategy is clear.

---

## 9. Dependencies and execution order

- **Phase 0** first: architecture and mock foundation.
- **Phase 1** depends on Phase 0: session and identity simulation.
- **Phase 2** depends on Phase 1: filters and deck require sessions.
- **Phase 3** depends on Phase 2: swiping requires deck.
- **Phase 4** depends on Phase 3: post-match relies on match output.
- **Phase 5** overlaps with Phase 4: QA and migration readiness can run in parallel.

---

## 10. Suggested sprint mapping (high level)

| Sprint | Suggested focus |
|--------|------------------|
| 1 | Phase 0: frontend foundation, mock architecture, styling system |
| 2 | Phase 1: create/join/lobby with mocked sessions |
| 3 | Phase 2: filters, mock restaurant dataset, deck generation |
| 4 | Phase 3: swipe engine, consensus logic, match reveal |
| 5 | Phase 4: post-match actions, home feed, local history |
| 6 | Phase 5: QA polish, performance, backend migration checklist |

Adjust sprint length to team capacity.

---

## 11. Explicitly deferred (for now)

- Supabase project setup and schema migrations.
- Node.js backend APIs or Edge Functions.
- Realtime infrastructure.
- Google Places live integration.
- Authentication and account migration flow.

These are intentionally deferred until after client testing validates core UX and flow.

---

## 12. Future backend integration note

When moving from mock to real infrastructure:

1. Keep UI and domain models unchanged.
2. Replace mock repositories with API repositories incrementally.
3. Start with session create/join, then swipes/match, then history.
4. Add realtime last, after basic API correctness is stable.

This preserves momentum while minimizing rewrite risk.

---

*This plan is intentionally mock-first to maximize speed of validation. Keep [01_BiteMatch_PRD.md](./01_BiteMatch_PRD.md) and [02_BiteMatch_Business_Process_Flow.md](./02_BiteMatch_Business_Process_Flow.md) as product and business-flow references while backend remains deferred.*
