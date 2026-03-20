# Agent instructions

When working on this codebase, **use the `/docs` folder for context** before making product, flow, or architecture decisions.

## Docs to reference

| Document | Use for |
|----------|--------|
| **`docs/01_BiteMatch_PRD.md`** | Product vision, scope, user personas, MVP requirements, data model, technical architecture, and out-of-scope boundaries. |
| **`docs/02_BiteMatch_Business_Process_Flow.md`** | Business flows (session create/join, filters, swipe, match, post-match), step-by-step behavior, and **data schemas** for all entities. |
| **`docs/03_BiteMatch_Development_Plan.md`** | Phased development plan, task breakdown, tech stack (React + TypeScript, CSS variables + CSS Modules, no Tailwind/Shadcn), and definition of done per phase. |
| **`docs/04_React_TypeScript_Style_Guide.md`** | React + TypeScript conventions: components, hooks, TS patterns, CSS Modules, performance, accessibility baseline, and repository-aligned structure. |
| **`docs/05_BiteMatch_UX_Writing_Styleguide.md`** | Voice, tone, terminology, UI patterns (buttons, errors, empty states), accessibility baselines for copy, and BiteMatch-specific examples. |
| **`docs/06_Storybook_Style_Guide.md`** | Storybook with React + TypeScript: CSF3, colocation, args/controls, decorators, interaction tests, a11y, CI, and mock/repository boundaries. |

## When to read docs

- **Before implementing a feature:** Check the PRD for scope and the Business Flow for the exact flow and schemas; follow the Development Plan for phase order and conventions.
- **When answering product or flow questions:** Prefer the PRD and Business Flow as the source of truth.
- **When writing or reviewing React/TS code:** Follow the React & TypeScript Style Guide for naming, hooks, types, and styling boundaries.
- **When adding UI or styling:** Follow the frontend conventions in the Development Plan (TypeScript, native CSS variables, CSS Modules; no Tailwind or Shadcn).
- **When writing or reviewing Storybook stories:** Follow the Storybook Style Guide (CSF3, story placement, essential states, decorators, and integration boundaries).
- **When writing or reviewing interface copy:** Follow the UX Writing Styleguide for voice, terminology, and patterns.
- **When designing or changing data:** Align with the schemas and constraints in the Business Flow document (and PRD §16).

Treat these docs as authoritative for BiteMatch product and implementation context.
