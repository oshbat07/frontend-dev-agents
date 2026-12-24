# frontend-dev-agents

Reusable Antigravity rules and skills tailored for **Vite + React SPA** frontend development.

## What's Inside

- [`AGENTS.md`](./AGENTS.md) — Always-on project rules (SPA/env boundaries, state placement, accessibility, and verification checklist).
- [`.agents/skills/`](./.agents/skills/) — 5 on-demand specialized skills:
  - [`react-component-builder`](./.agents/skills/react-component-builder/SKILL.md) — Scaffolding, composition, prop APIs, and custom hooks
  - [`react-styling-a11y`](./.agents/skills/react-styling-a11y/SKILL.md) — Responsive layouts, design tokens, and WCAG/ARIA accessibility
  - [`react-testing-qa`](./.agents/skills/react-testing-qa/SKILL.md) — Unit, integration, and E2E testing (Vitest/Jest, RTL, MSW, Playwright)
  - [`react-code-review-optimizer`](./.agents/skills/react-code-review-optimizer/SKILL.md) — Bug/closure reviews, re-render checks, and Vite bundle optimization
  - [`react-state-api-integration`](./.agents/skills/react-state-api-integration/SKILL.md) — State placement, API clients, caching, forms, and error/retry UX

## Usage in Any Vite + React Repo

Copy `AGENTS.md` and `.agents/` into the root of your React repository and commit them so Antigravity loads them automatically for your team:

```bash
cp AGENTS.md /path/to/your-react-app/
cp -r .agents /path/to/your-react-app/
```

Each skill inspects the target repository's config (`package.json`, `vite.config.*`, `tsconfig*.json`, styling/test setup) first, so it works with both JavaScript and TypeScript projects.
