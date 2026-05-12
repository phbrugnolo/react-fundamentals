# Copilot Instructions

## Build, lint, and test commands

- Install dependencies: `npm install`
- Start local dev server (HMR): `npm run dev`
- Run lint: `npm run lint`
- Run lint for one file: `npm run lint -- src/App.tsx`
- Build for production: `npm run build`
- Preview production build locally: `npm run preview`
- Automated tests: no test runner or `test` script is currently configured in `package.json`.
- Run a single test: not available in the current setup (do not assume Jest/Vitest commands unless a test runner is added).

## High-level architecture

- This is a Vite + React + TypeScript app. `index.html` loads `/src/main.tsx`, and `src/main.tsx` mounts `<App />` inside `StrictMode`.
- `src/App.tsx` is the current top-level UI composition, split into major sections (`#center`, `#next-steps`, `#spacer`) and a simple local `useState` counter interaction.
- Assets are split by role:
  - Bundled component assets are imported from `src/assets/*` in TSX (`react.svg`, `vite.svg`, `hero.png`).
  - Shared icon symbols live in `public/icons.svg` and are referenced with `<use href="/icons.svg#...">`.
- Styling is layered:
  - `src/index.css` defines global tokens/theme/base typography/layout (including light/dark variables).
  - `src/App.css` handles component/section styling and nested selectors for App-specific structure.
- Build flow is two-stage: `tsc -b` (project references via `tsconfig.app.json` + `tsconfig.node.json`) and then `vite build`.

## Key conventions in this repository

- Keep source code under `src/` and import local media assets via ES module imports so Vite can fingerprint and optimize them.
- Keep global design tokens in `src/index.css` (`--text`, `--accent`, etc.), and consume those variables in component styles instead of introducing duplicate hardcoded values.
- Add reusable icons to `public/icons.svg` and reference them via `<use href="/icons.svg#symbol-id">` rather than duplicating inline SVG markup in components.
- Keep App-scoped styling in `src/App.css` and use the existing nested-selector style already used throughout that file.
- Follow the current TS import style with explicit TS/TSX extensions for local imports where used (for example, `import App from './App.tsx'`), which aligns with `allowImportingTsExtensions`.
- Preserve the current flat ESLint setup in `eslint.config.js` (TS/TSX-focused rules, `dist` ignored).
- Per `README.md`, React Compiler is not enabled in this template unless explicitly introduced.
