---
name: react-component-builder
description: Use this skill when creating, scaffolding, or refactoring React components and custom hooks in a Vite + React SPA. Covers inspecting repo conventions, designing prop APIs and composition, managing local state cleanly, and verifying typecheck, lint, tests, and Vite builds.
---
# React Component Builder (Vite + React SPA)

Follow this workflow when building or restructuring React components and custom hooks.

## 1. Inspect Repository Conventions First

Before creating files, inspect:
- `package.json` (React version, TypeScript vs JavaScript, icon library, styling, test runner, scripts).
- `tsconfig.json` / `tsconfig.app.json` (if present) for strictness and path aliases (e.g., `@/`).
- Existing `src/` structure (feature folders vs `components/` + `hooks/`), file naming (`PascalCase.tsx` vs `kebab-case`), export style (named vs default), and barrel `index` patterns.

Match existing conventions rather than introducing new libraries or folder schemes.

## 2. Design Before Coding

- Define the minimal public prop contract; prefer composition (`children`, slot props) over accumulating boolean mode flags.
- Decide controlled vs uncontrolled behavior explicitly for interactive inputs and widgets.
- Keep components focused on rendering and UI coordination; extract stateful or reusable logic into a custom hook (`useX`) when it improves clarity or reuse—not prematurely.
- Keep Vite SPA constraints in mind:
  - Client-side rendering only (no Server Components / `'use client'` directives).
  - Read public env vars via `import.meta.env.VITE_*` only; never expose secrets.
  - Use `React.lazy` + `Suspense` for heavy routes or rarely opened panels when appropriate.

## 3. Implementation Guidelines

- Derive computed values during render instead of syncing them into state with `useEffect`.
- Reserve `useEffect` strictly for synchronizing with external systems (subscriptions, DOM APIs, timers, non-library fetches) and always include cleanup.
- Handle edge states explicitly (empty data, long text/overflow, disabled, loading, error).
- Use stable, unique keys for lists (never array index for dynamic or reorderable lists).
- Avoid circular imports between features and shared components.
- For TypeScript repos, type props explicitly and avoid `any` or unsafe assertions; extend native element props when wrapping DOM elements (`ComponentPropsWithoutRef<'button'>`).
- For JavaScript repos, keep prop defaults clear and concise in destructuring.

## 4. Verification

Run the checks configured in `package.json` (skip only those not present):
1. Type check (e.g., `npx tsc --noEmit`)
2. Lint (e.g., `npm run lint`)
3. Related unit/component tests (e.g., `npx vitest run <path>`)
4. Production build (`npm run build`) when adding routes, dynamic imports, or new dependencies.

Report any check that could not be run or failed.