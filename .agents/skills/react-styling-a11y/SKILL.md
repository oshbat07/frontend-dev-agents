---
name: react-styling-a11y
description: Use this skill when styling React components, building responsive layouts, working with design tokens/themes, or auditing and fixing accessibility (ARIA, keyboard navigation, focus management, contrast) in a Vite + React SPA.
---
# React Styling & Accessibility (Vite + React SPA)

Follow this workflow for UI styling, responsive layout work, and accessibility reviews/fixes.

## 1. Detect Existing Styling System

Check `package.json` and `src/` before writing styles:
- Tailwind CSS (check `vite.config.*` / `tailwind.config.*` / CSS `@import "tailwindcss"` or `@tailwind` directives)
- CSS Modules (`*.module.css`)
- CSS-in-JS (styled-components, Emotion)
- Plain CSS / SCSS with custom properties
- UI primitives (shadcn/ui, Radix UI, Headless UI, MUI, Chakra, etc.)

Reuse existing design tokens, CSS variables, breakpoints, and primitive components. Do not introduce a second styling system.

## 2. Responsive Layout & Visual Craft

- Design mobile-first using CSS Grid and Flexbox; avoid brittle fixed widths/heights that cause clipping or horizontal overflow.
- Check key viewports conceptually (narrow mobile ~360px, tablet ~768px, desktop ~1280px+).
- Use semantic spacing, color, typography, and border-radius tokens; preserve light/dark theme variables if the app defines them.
- Keep interactive state feedback distinct across default, hover, active, disabled, and `:focus-visible`.

## 3. Accessibility Checklist

Apply these before finishing any UI change:
- **Semantics first**: Use native HTML elements (`button`, `a`, `nav`, `main`, `header`, `fieldset`, `legend`, `label`) instead of clickable `div`/`span` elements with ARIA patches.
- **Accessible names**: Pair every form control with a visible `<label htmlFor=...>` (or `aria-label` only when a visible label is inappropriate). Give icon-only buttons a concise `aria-label` and mark decorative SVGs `aria-hidden="true"`.
- **Keyboard support**: Ensure all interactive elements are reachable by `Tab`, operable with `Enter`/`Space`, and follow expected patterns (`Escape` closes dialogs/popovers, arrow keys move within menus/tabs/radiogroups).
- **Focus management**: Preserve visible `:focus-visible` outlines (never remove outlines without a clear replacement). Trap focus inside modal dialogs and return focus to the trigger on close.
- **Dynamic announcements**: Use `role="alert"` or `aria-live="polite"` for async status updates, toast messages, and form submission errors. Link field errors with `aria-invalid` and `aria-describedby`.
- **Contrast & motion**: Target WCAG AA contrast (>= 4.5:1 normal text, >= 3:1 large text and UI icons) and honor `@media (prefers-reduced-motion: reduce)` for animations/transitions.

## 4. Verification

1. Run lint checks (especially `eslint-plugin-jsx-a11y` if installed).
2. Run `npm run build` to verify CSS/Tailwind/asset bundling in Vite.
3. When a local preview is available, test keyboard-only navigation, focus visibility, overflow at mobile width, and theme states.