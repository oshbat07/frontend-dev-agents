---
name: react-code-review-optimizer
description: Use this skill when reviewing React code or git diffs, hunting bugs or stale closures, optimizing re-renders or Vite SPA bundle size, or running a pre-merge quality audit on a React project.
---
# React Code Review & Optimizer (Vite + React SPA)

Perform high-signal reviews focused on real bugs, regressions, performance bottlenecks, security issues, and Vite bundle health—not stylistic bikeshedding.

## 1. Establish Scope & Baseline

- Inspect the diff (`git diff`) or target files along with `package.json`, `vite.config.*`, ESLint config, and `tsconfig.json` (if present).
- Check whether the user wants **review findings only** or **findings + applied fixes**. Do not refactor unrelated files without asking.

## 2. Review Checklist (In Priority Order)

### A. Correctness & React Hooks
- Missing, unstable, or incorrect `useEffect` / `useCallback` / `useMemo` dependencies and stale closures.
- Infinite effect loops or derived state unnecessarily mirrored with `useEffect`.
- Async race conditions (unmounted updates, stale fetch overwriting newer state, missing cancellation).
- Hooks called conditionally or inside loops.
- Mutable updates to state/props or missing/index `key` props on dynamic lists.

### B. Security & Env Safety (Vite SPA)
- Secrets or private tokens placed in `VITE_*` env vars (all `VITE_*` variables are bundled publicly into client JS).
- Unsafe HTML/URL handling (`dangerouslySetInnerHTML`, unvalidated `href="javascript:..."`, open redirects).
- Sensitive data stored carelessly in `localStorage` without noting XSS trade-offs.

### C. Performance & Vite Bundle Size
- Large route views or optional heavy widgets imported eagerly instead of `React.lazy` + `Suspense`.
- Heavy dependencies or barrel imports inflating chunks; check `vite build` output sizes (and `manualChunks` only when justified).
- Wasted re-renders: diagnose root causes first—push state down, split wide Context values, or stabilize props only for genuinely expensive subtrees or memoized children. Do not add blanket `useMemo`/`useCallback`.
- Unoptimized images/assets or layout thrashing in loops/scroll handlers.

### D. Type Safety, Maintainability & Accessibility
- Unsafe `any` / non-null assertions hiding nullability bugs.
- Missing loading/empty/error states or swallowed promise rejections.
- Regressions in semantic HTML, accessible labels, keyboard support, or focus handling.

## 3. Output Format

Group findings by severity: **Blocker**, **High**, **Medium**, **Low**.
For each finding include:
- Exact file path and line range
- Concrete bug or performance impact (why it matters)
- Minimal recommended fix (or patch applied)

Skip trivial formatting opinions already handled by Prettier/ESLint.

## 4. Verification (When Applying Fixes)

1. Run lint, typecheck (if TS), and relevant tests.
2. Run `npm run build` and compare Vite chunk sizes when optimizing bundles.