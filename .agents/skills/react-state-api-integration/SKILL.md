---
name: react-state-api-integration
description: Use this skill when designing React state management, integrating REST/GraphQL APIs, configuring data fetching/caching, handling forms and validation, or managing loading/error/retry UX in a Vite + React SPA.
---
# React State & API Integration (Vite + React SPA)

Follow this workflow when wiring state, backend APIs, and forms into a Vite + React SPA.

## 1. Inspect Existing Stack

Check `package.json`, `vite.config.*`, and `src/` for:
- Server-state libraries (`@tanstack/react-query`, `swr`, RTK Query, Apollo)
- Client-state libraries (`zustand`, `@reduxjs/toolkit`, Jotai, React Context)
- HTTP clients (`axios`, `ky`, custom `fetch` wrapper)
- Form & schema validation (`react-hook-form`, `formik`, `zod`, `yup`, `valibot`)
- Router (`react-router-dom`, `@tanstack/react-router`)
- Dev proxy (`server.proxy` in `vite.config.*`) and `import.meta.env.VITE_*` config.

Follow the repository's existing libraries instead of mixing patterns.

## 2. State Placement Rules

Place each piece of state in the narrowest appropriate home:
- **Local `useState` / `useReducer`**: UI-only toggles, drafts, modals, local selections.
- **URL search params / route state**: filters, sort order, pagination, active tab—anything worth sharing or surviving refresh.
- **Server-state cache** (TanStack Query/SWR/etc.): remote API data. Do not duplicate server responses into Redux/Zustand stores unless there is an explicit offline/sync requirement.
- **Context / lightweight global store**: low-frequency cross-tree client state (theme, locale, session metadata, toast queue).

## 3. API Client & Async Lifecycle

- Centralize base URL (`import.meta.env.VITE_API_BASE_URL`), auth headers, JSON parsing, timeout/abort handling, and typed error normalization in one API module.
- Never put private API keys or admin secrets in `VITE_*` variables—they are exposed in the public client bundle. Proxy authenticated secret calls through a backend.
- Handle all four UI states explicitly:
  - **Loading** (skeleton/spinner without layout jump)
  - **Empty** (clear guidance / next action)
  - **Error** (actionable message + retry option)
  - **Success**
- Prevent race conditions: pass `AbortSignal` (`AbortController`) to `fetch` or rely on query-library cancellation and keyed requests.
- For mutations: guard against duplicate submits, explicitly invalidate/update affected cached queries, and roll back optimistic updates on failure.
- Validate/parse untrusted API payloads at the boundary when schemas are used.

## 4. Forms & Validation

- Reuse the repo's form and schema libraries.
- Validate with clear, specific field-level messages wired via `aria-invalid` and `aria-describedby`.
- Distinguish field-level validation errors from form-level/network errors.
- Preserve user input on failed submissions and handle dirty/unsaved state cleanly where important.

## 5. Verification

1. Test or verify: happy path, loading state, empty payload, 4xx/5xx/network failure with retry, rapid parameter change (no stale response override), and invalid form submission.
2. Run typecheck (if TS), lint, targeted unit/integration tests, and `npm run build`.