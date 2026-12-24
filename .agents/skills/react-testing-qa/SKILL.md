---
name: react-testing-qa
description: Use this skill when writing, fixing, or running unit, component, integration, or end-to-end tests for a Vite + React SPA using Vitest/Jest, React Testing Library, MSW, or Playwright.
---
# React Testing & QA (Vite + React SPA)

Follow this workflow to write maintainable tests that reflect real user behavior.

## 1. Detect the Test Stack

Inspect `package.json`, `vite.config.*`, `vitest.config.*`, `jest.config.*`, and `playwright.config.*` to identify:
- Unit/component runner (`vitest` or `jest`) and setup files (e.g., `src/test/setup.ts`).
- Rendering & interaction packages (`@testing-library/react`, `@testing-library/user-event`, `@testing-library/jest-dom`).
- Network mocking (`msw` vs built-in mocks).
- E2E runner (`playwright`, `cypress`).
- Test helpers/wrappers (custom `render` with router, query client, theme, or auth providers).

Reuse existing test utilities and match file naming (`*.test.tsx`, `*.spec.ts`, co-located vs `tests/`).

## 2. Writing Component & Integration Tests

- Query the way users and assistive tech find elements, in priority order:
  1. `getByRole` (with `{ name }`)
  2. `getByLabelText`
  3. `getByPlaceholderText` / `getByText`
  4. `getByDisplayValue` / `getByAltText`
  5. `getByTestId` (last resort only)
- Prefer `userEvent.setup()` over `fireEvent` for realistic clicks, typing, tabbing, and keyboard interactions.
- Use `findBy*` or `waitFor` for async UI updates; never use fixed `setTimeout` sleeps.
- Assert on visible outcomes, accessible state (`toBeDisabled`, `toHaveAccessibleDescription`, `toHaveAttribute('aria-invalid', 'true')`), and side-effect contracts—not internal component state or hook call counts.
- Mock network requests at the boundary (prefer MSW handlers if installed; otherwise scoped `vi.spyOn(globalThis, 'fetch')` or module mocks with proper `afterEach` cleanup/reset).
- Avoid large brittle snapshots.

## 3. Essential Coverage Checklist

For each feature or fix, cover relevant scenarios:
- Happy path user flow
- Loading, empty, and error/retry states
- Form validation and duplicate-submit prevention
- Boundary inputs (missing optional fields, long strings, zero items)
- Keyboard interaction and accessibility semantics (focus, `Escape` close, error announcements)

## 4. E2E Tests (Playwright / Cypress)

- Keep E2E specs focused on critical end-to-end journeys (auth, navigation, core CRUD, checkout/submission).
- Use role/label locators and web-first assertions (`expect(locator).toBeVisible()`).
- Isolate test data so specs do not depend on execution order.

## 5. Verification

1. Run the targeted test file(s) first (e.g., `npx vitest run <file>`).
2. If shared wrappers, mocks, or config changed, run the full relevant suite.
3. Run typecheck/lint if test files are included in those scripts.
4. Clearly summarize what passed and note any scenarios left untested (e.g., missing E2E environment).