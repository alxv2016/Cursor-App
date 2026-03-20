# BiteMatch Development Phases — Detailed Breakdown & Task Checklist

**Version:** 1.0  
**Date:** 2026-03-20  
**Source:** Derived from [03_BiteMatch_Development_Plan.md](./03_BiteMatch_Development_Plan.md)  
**References:** [01_BiteMatch_PRD.md](./01_BiteMatch_PRD.md) · [02_BiteMatch_Business_Process_Flow.md](./02_BiteMatch_Business_Process_Flow.md)

This document expands the development plan into phase-level detail and a single master checklist for tracking mock-first scope. Use it alongside the development plan for execution and demos.

---

## Executive summary

The plan is **mock-first**: React + TypeScript + Vite, CSS variables + CSS Modules (no Tailwind/Shadcn), Storybook, typed domain + repository interfaces with mock/localStorage implementations. Phases **0 → 4** are mostly sequential; **Phase 5** can overlap **Phase 4**.

---

## Phase summary

| Phase | Focus | Business flows | Outcome |
|-------|--------|----------------|---------|
| **0** | Foundation (mock-first) | — | React app scaffold, design tokens, Storybook setup, mock architecture |
| **1** | Session lifecycle (mocked) | BF-01, BF-02 | Create/join session with mock session state |
| **2** | Discovery & deck (mocked) | BF-03 | Filters + local mock restaurant dataset + deck generation |
| **3** | Swipe & match (simulated) | BF-04, BF-05 | Swipe interactions, consensus logic, match reveal |
| **4** | Post-match & home | BF-06 | Outbound actions, history and considerations from local storage |
| **5** | QA polish + backend readiness | — | Stable demo build + clear migration path to backend |

---

## Phase 0: Foundation (mock-first)

**Goal:** Set up a robust frontend architecture that can run end-to-end without backend dependencies.

**Business flows:** None (platform).

### Detail

- **Project:** Vite React+TS app, README/scripts/env example, local runbook.
- **Design system:** Semantic color tokens (dark-mode-friendly names), typography/spacing/radius/shadow/z-index scales, reset/base styles, focus-visible, form control baselines.
- **Storybook:** Config, token showcase stories, primitives (buttons, inputs, cards, chips, loaders, empty/error).
- **App shell:** React Router (or equivalent) for home / session / join / match; app state (Context + reducer or small store).
- **Data:** `src/mocks` fixtures; `src/domain` + `src/data` contracts (`SessionRepo`, `DeckRepo`, `SwipeRepo`, …); mock adapters (in-memory + `localStorage`, simulated async delays).
- **Core types:** `Session`, `SessionMember`, `Restaurant`, `SessionRestaurant`, `Swipe`, `Match`, `Consideration`, `PastMatch` aligned to business flow.

### Storage strategy (from development plan)

- **In-memory state:** active session gameplay data.
- **localStorage:** device identity, recent sessions, past matches, considerations.
- **Fixture JSON:** restaurant catalog and scenario presets.

---

## Phase 1: Session lifecycle — BF-01, BF-02 (mocked)

**Goal:** Validate session creation and join flows in the client using mock session state.

### Detail

- **Create (BF-01):** Home CTA, mock create (id + share code + host), `device_user_id` in `localStorage`, copy link/code UX (`/join/:code`), session context (metadata + role).
- **Join (BF-02):** Join route, invalid-code handling, mock join (unique member per session), lobby (member list + status), optional debug panel to simulate 2–4 local “users.”

---

## Phase 2: Discovery & deck — BF-03 (mocked)

**Goal:** Validate filter UX and deck quality with realistic local restaurant fixtures.

### Detail

- **Location & filters:** Manual location (+ optional geolocation), PRD-aligned filter UI (distance, price, cuisine, dietary, min rating, open now, service type), persist in mock session (host-only rules in UI), mid-session reset clears deck and round swipes + UI notice to others.
- **Data & deck:** 100–300 restaurant JSON fixtures, pure filter function, ranking (distance + rating + diversity), build-deck action (memory + cache), empty/invalid-filter UX.

---

## Phase 3: Swipe & match — BF-04, BF-05 (simulated multiplayer)

**Goal:** Prove the core game loop with swipe interactions and consensus matching.

### Detail

- **UI:** Restaurant card, swipe (like/pass/consideration — gesture + buttons), deck progression per business flow, motion/toasts.
- **Logic:** Swipe store (unique swipe per item), consideration store (`localStorage`), consensus (50/70/100% per PRD), one match per session, lock after match, auto-play for non-host “participants.”

---

## Phase 4: Post-match & home — BF-06

**Goal:** Complete the end-user journey and show value loops using local persistence.

### Detail

- **Post-match:** Directions (maps URL), reservation/delivery CTAs (mock/config URLs), reveal screen hierarchy.
- **Home:** Start + join, considerations list, past matches, optional recent-session shortcuts (local).

---

## Phase 5: QA polish + backend readiness

**Goal:** Stabilize the frontend prototype and make backend integration straightforward later.

### Detail

- **QA:** Mobile pass (iOS Safari + Android Chrome), perf (bundle/images, deck feel), corrupt/missing local data recovery, baseline a11y.
- **Migration:** Per-repo method docs, audit UI→Repository only (no mock leaks), migration checklist (sessions → swipes/match → history), env-driven feature flag mock vs API.

---

## Execution order

```mermaid
flowchart LR
  P0[Phase 0] --> P1[Phase 1]
  P1 --> P2[Phase 2]
  P2 --> P3[Phase 3]
  P3 --> P4[Phase 4]
  P4 --> P5[Phase 5]
  P5 -.->|can overlap| P4
```

- **Phase 0** first: architecture and mock foundation.
- **Phase 1** depends on Phase 0: session and identity simulation.
- **Phase 2** depends on Phase 1: filters and deck require sessions.
- **Phase 3** depends on Phase 2: swiping requires deck.
- **Phase 4** depends on Phase 3: post-match relies on match output.
- **Phase 5** overlaps with Phase 4: QA and migration readiness can run in parallel.

---

## Master checklist (full mock-first MVP scope)

Excluded: Supabase, backend APIs, realtime, Google Places live, auth — per development plan §11.

### Phase 0 — Foundation

- [ ] **0.1** Initialize Vite React + TypeScript app
- [ ] **0.2** Global CSS variables + CSS Modules pattern
- [ ] **0.3** Primitive + semantic color tokens (incl. state/brand; dark-ready naming)
- [ ] **0.4** Typography scale (family, sizes, weights, line-height, letter-spacing)
- [ ] **0.5** Spacing/sizing (4/8-based), radius, shadows, z-index conventions
- [ ] **0.6** Base styles: reset/normalize, body, focus-visible, link/button/input baselines
- [ ] **0.7** Storybook: `npm run storybook` + `build-storybook`
- [ ] **0.8** Token showcase stories (color, type, spacing, elevation/radius)
- [ ] **0.9** Stories for primitives: buttons, inputs, cards, chips, loaders, empty/error
- [ ] **0.10** Routing shell: home / session / join / match
- [ ] **0.11** App state strategy (Context + reducer or lightweight store)
- [ ] **0.12** `src/mocks`: typed fixtures (sessions, members, restaurants, swipes, matches)
- [ ] **0.13** Repository interfaces in `src/domain` + `src/data`
- [ ] **0.14** Mock repo implementations (in-memory + `localStorage`, delayed async)
- [ ] **0.15** README, scripts, `.env.example`
- [ ] **0.16** Local runbook (app + Storybook)
- [ ] **0.17** Domain types: Session, SessionMember, Restaurant, SessionRestaurant, Swipe, Match, Consideration, PastMatch

**Definition of done**

- [ ] App runs locally for development and testing (no deployment required in current phase).
- [ ] CSS variable token system is in place (color, typography, spacing/sizing, radius, elevation).
- [ ] Foundational UI styles are defined (reset/base + accessible interaction states).
- [ ] Storybook runs locally and includes stories for core UI components.
- [ ] Storybook includes token showcase docs (color, type, spacing).
- [ ] Typed domain models and repository interfaces are defined.
- [ ] Mock repositories work without backend dependencies.
- [ ] Seed data loads and can drive UI screens.

### Phase 1 — Session (BF-01, BF-02)

- [ ] **1.1** Home: start session CTA (mobile-first)
- [ ] **1.2** Mock create: session id + share code + host member (deterministic code)
- [ ] **1.3** `device_user_id` in `localStorage`
- [ ] **1.4** Share UX: copy link/code; route `/join/:code`
- [ ] **1.5** Session context: metadata + role
- [ ] **1.6** Join route: parse code, load session, invalid-code state
- [ ] **1.7** Mock join: add participant; unique member per session
- [ ] **1.8** Lobby: host + guest view; member list + status
- [ ] **1.9** Optional multi-user simulation (2–4) for local testing

**Definition of done**

- [ ] User can create session and receive share link/code.
- [ ] User can join via link/code using mocked session store.
- [ ] Lobby state updates in-app from simulated member actions.
- [ ] No backend calls are required.

### Phase 2 — Discovery & deck (BF-03)

- [ ] **2.1** Location: manual entry + optional geolocation; persist in session state
- [ ] **2.2** Filters UI per PRD (distance, price, cuisine, dietary, rating, open now, service type)
- [ ] **2.3** Persist filters in mock session (host-only in UI)
- [ ] **2.4** Mid-session filter change: reset deck + round swipes; notify in UI
- [ ] **2.5** Restaurant fixture pack (100–300), varied cuisines/prices/open-closed
- [ ] **2.6** Deterministic filter engine (testable)
- [ ] **2.7** Ranking utility (distance + rating + diversity)
- [ ] **2.8** Build deck: ordered list; memory + local cache
- [ ] **2.9** Empty / invalid-filter states with guidance

**Definition of done**

- [ ] Host can set filters and build a deck from mocked restaurants.
- [ ] Deck generation is deterministic and testable.
- [ ] Mid-session filter changes reset deck and swipe round.
- [ ] No Google Places integration required yet.

### Phase 3 — Swipe & match (BF-04, BF-05)

- [ ] **3.1** Restaurant card (image, name, rating, price, cuisine, distance)
- [ ] **3.2** Swipe: like / pass / consideration (gesture + button fallback)
- [ ] **3.3** Deck progression per business flow
- [ ] **3.4** Feedback: motion + toasts
- [ ] **3.5** Swipe store: per session/member/place; one swipe per item
- [ ] **3.6** Consideration store (`localStorage`)
- [ ] **3.7** Consensus evaluator (50/70/100 thresholds)
- [ ] **3.8** Match state: single match; lock session after match
- [ ] **3.9** Simulated participants / auto-play for single-device demo

**Definition of done**

- [ ] Swipe loop works smoothly on mobile.
- [ ] Matching logic follows PRD and business rules.
- [ ] Match reveal triggers reliably when threshold is met.
- [ ] Entire flow can be demoed from one machine with simulation.

### Phase 4 — Post-match & home (BF-06)

- [ ] **4.1** Directions CTA (map URL)
- [ ] **4.2** Reservation CTA (mock/config link)
- [ ] **4.3** Delivery CTA (mock/config link)
- [ ] **4.4** Match reveal: full details + clear CTA hierarchy
- [ ] **4.5** Home: start session + join session
- [ ] **4.6** Considerations list from local store
- [ ] **4.7** Past matches list from local storage
- [ ] **4.8** Optional recent session shortcuts (local)

**Definition of done**

- [ ] End-to-end user flow works with mocked data.
- [ ] Home feed surfaces considerations and past matches locally.
- [ ] Outbound actions are clickable and functional.

### Phase 5 — QA & backend readiness

- [ ] **5.1** Mobile QA: critical paths on iOS Safari + Android Chrome
- [ ] **5.2** Performance: bundle/images; deck interaction latency
- [ ] **5.3** Error resilience: bad/missing local data; reset/recovery
- [ ] **5.4** Accessibility: keyboard, labels, contrast baseline
- [ ] **5.5** Document data contracts per repository method
- [ ] **5.6** Audit: no UI coupled to mock internals; repositories only
- [ ] **5.7** Migration checklist: mock repo → API (sessions/swipes first)
- [ ] **5.8** Feature flag: mock vs future API via environment

**Definition of done**

- [ ] Prototype is stable for client testing and demos.
- [ ] Repository contracts are documented and backend-ready.
- [ ] Mock/API provider switch strategy is clear.

---

## Suggested sprint mapping (high level)

| Sprint | Suggested focus |
|--------|-----------------|
| 1 | Phase 0: frontend foundation, mock architecture, styling system |
| 2 | Phase 1: create/join/lobby with mocked sessions |
| 3 | Phase 2: filters, mock restaurant dataset, deck generation |
| 4 | Phase 3: swipe engine, consensus logic, match reveal |
| 5 | Phase 4: post-match actions, home feed, local history |
| 6 | Phase 5: QA polish, performance, backend migration checklist |

Adjust sprint length to team capacity.

---

## Explicitly deferred (not in this checklist)

- Supabase project setup and schema migrations.
- Node.js backend APIs or Edge Functions.
- Realtime infrastructure.
- Google Places live integration.
- Authentication and account migration flow.

---

*Keep [03_BiteMatch_Development_Plan.md](./03_BiteMatch_Development_Plan.md) as the authoritative plan; this file is the operational checklist and narrative expansion.*
