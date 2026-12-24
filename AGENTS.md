# React Frontend Rules (Vite + React SPA)

These project-level rules apply whenever working in this Vite + React SPA repository.

## Core Conventions
- **Match the repo first**: Inspect `package.json`, `vite.config.*`, `tsconfig*.json` (if present), ESLint config, and `src/` layout before adding files or dependencies. Do not introduce a second styling, state, form, or test library without asking.
- **Vite SPA boundaries**: Client-side rendering only (no Server Components or `'use client'` directives). Read public runtime config exclusively via `import.meta.env.VITE_*`.
- **Never leak secrets**: Everything prefixed with `VITE_` is bundled publicly into client JavaScript. Never place private API keys or admin tokens in frontend env vars or source code.

## React & State Architecture
- Derive computed values during render rather than syncing state in `useEffect`.
- Reserve `useEffect` for synchronizing with external systems (subscriptions, DOM APIs, timers, non-library fetches) and include cleanup/cancellation (`AbortController`).
- Keep state as local as possible: UI toggles in local state, shareable filters/pagination/tabs in URL params, remote data in the repo's server-state cache, and low-frequency cross-tree values (theme, locale, session) in Context.
- Handle **loading**, **empty**, **error (with retry)**, and **success** states explicitly for async views.
- Use stable unique keys for lists (never array indexes for dynamic/reorderable lists).

## Styling & Accessibility
- Reuse existing design tokens, theme variables, and UI primitives.
- Use semantic HTML (`button`, `a`, `label`, `main`, `nav`) before ARIA patches.
- Ensure keyboard navigability, visible `:focus-visible` outlines, accessible names (especially on icon-only buttons), and WCAG AA contrast.

## Code Quality & Performance
- Keep TypeScript strict when enabled (no `any` or blind casts).
- Prefer `React.lazy` + `Suspense` for heavy routes/panels when optimizing bundles.
- Diagnose root causes before adding `useMemo` / `useCallback`.

## Testing & Verification
- Write tests around user-visible behavior (role/label queries + `userEvent`), not internal state or brittle snapshots.
- After non-trivial changes, run the checks configured in `package.json`: typecheck (`tsc --noEmit`), lint, relevant unit/component tests, and `npm run build` (report any skipped or failed checks).

## Specialized Skills
Activate the matching skill for deeper workflows:
- `react-component-builder` — scaffolding or refactoring components and custom hooks
- `react-styling-a11y` — styling, responsive layout, tokens, and accessibility audits
- `react-testing-qa` — unit, integration, and E2E tests (Vitest/Jest, RTL, MSW, Playwright)
- `react-code-review-optimizer` — code reviews, bug/closure hunts, re-render & bundle optimization
- `react-state-api-integration` — state placement, API clients, caching, and forms/validation
