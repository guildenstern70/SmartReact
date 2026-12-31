# AGENTS.md

Instructions and repository context for AI coding agents working in **SmartReact**.

## Project Overview

SmartReact is a small template/demo web application built with:

- **React** (`^19.3.1`) and **React DOM** (`^19.3.1`)
- **TypeScript** (`~6.0.3`, strict mode)
- **Vite** (`^8.4.6`) with `@vitejs/plugin-react`
- **React Bootstrap** (`^2.10.10`) + **Bootstrap** (`^5.3.9`)
- **React Router DOM** (`^7.18.8`)
- **Vitest** (`^5.1.2`) + **Testing Library** (`@testing-library/react`, `@testing-library/jest-dom`) + `jsdom`
- **ESLint** (flat config in `eslint.config.js`) and **Prettier** (`.prettierrc.js`)

The package uses ESM (`"type": "module"` in `package.json`).

## Common Commands

```bash
npm run dev        # Start Vite development server
npm run build      # Type-check with `tsc -b` and build with `vite build`
npm run preview    # Preview the production build locally
npm run lint       # Run ESLint across the repository (`eslint .`)
npm test           # Run Vitest (watch mode by default)
npx vitest run     # Run Vitest once (non-interactive; preferred for agents/CI)
```

After making code changes, verify with `npm run lint`, `npm run build`, and `npx vitest run`. If any check fails due to a pre-existing issue, report it rather than silently ignoring it or rewriting unrelated code.

## Project Structure

```text
index.html                    # Vite HTML entry point (loads /src/index.tsx)
public/                       # Static assets (img/, favicon.ico, manifest.json, robots.txt)
src/
  index.tsx                   # App bootstrap: ReactDOM root, StrictMode, BrowserRouter, Bootstrap CSS
  App.tsx                     # Route definitions using react-router-dom <Routes>
  App.test.tsx                # Unit/render test for App
  App.css / index.css         # Global styles
  setupTests.ts               # Vitest setup (@testing-library/jest-dom + cleanup afterEach)
  reportWebVitals.ts          # Legacy CRA web-vitals wrapper
  react-app-env.d.ts          # Legacy CRA ambient types
  pages/
    Index.tsx                 # Home page (class component) with toggles for MagicBox and StatefulBox
    Other.tsx                 # Secondary page (functional component)
  components/
    Navigation.tsx            # Layout route with React Bootstrap Navbar and <Outlet />
    Displayable.tsx           # Visibility wrapper (class component) + Displayable.css
    MagicBox.tsx              # Stateless card component wrapped in Displayable
    StatefulBox.tsx           # Stateful clock card component (class component) with interval
```

## Architecture & Routing

- `src/index.tsx` mounts `<App />` inside `<React.StrictMode>` and `<BrowserRouter>`, and imports `bootstrap/dist/css/bootstrap.min.css`.
- `src/App.tsx` defines nested routes under `<Route path="/" element={<Navigation />}>`:
  - `index` → `src/pages/Index.tsx`
  - `other` → `src/pages/Other.tsx`
- `src/components/Navigation.tsx` renders the top navbar and `<Outlet />` for child routes, using `useLocation()` for active link styling.
- When adding a new page, place it in `src/pages/`, register it in `src/App.tsx`, and add a link in `src/components/Navigation.tsx`.

## Code Style & Conventions

- **TypeScript**: `tsconfig.json` enforces `strict: true`, `allowJs: false`, `isolatedModules: true`, `noEmit: true`, and `jsx: "react-jsx"`. Avoid introducing `.js`/`.jsx` source files under `src/`.
- **Formatting** (`.prettierrc.js`):
  - 4-space indentation (`tabWidth: 4`)
  - Single quotes (`singleQuote: true`)
  - Semicolons (`semi: true`)
  - Trailing commas (`trailingComma: 'all'`)
  - Line width 120 (`printWidth: 120`)
- **ESLint** (`eslint.config.js`):
  - Applies to `**/*.{ts,tsx}` (ignores `dist`).
  - Extends `@eslint/js` recommended and `typescript-eslint` recommended.
  - Enforces `eslint-plugin-react-hooks` recommended rules.
  - Warns on `react-refresh/only-export-components` (`allowConstantExport: true`).
- **File header**: New source files under `src/` typically start with:
  ```ts
  /*
   * Copyright (c) Alessio Saltarin 2019-2025
   * Project SmartReact TS
   * MIT License - see LICENSE
   */
  ```
- **Imports**: Import React Bootstrap components individually by subpath (e.g., `import Card from 'react-bootstrap/Card';`). Note `src/pages/Other.tsx` currently imports `Row` from `react-bootstrap/esm/Row`; prefer the standard `react-bootstrap/Row` path for new code.
- **Components**: Existing code mixes functional components (`App`, `Navigation`, `Other`, `MagicBox`) with class components (`Index`, `Displayable`, `StatefulBox`). Prefer typed functional components with hooks for new code, but do not convert existing class components unless asked.

## Testing Guidelines

- Vitest config is in `vitest.config.ts` (`globals: true`, `environment: 'jsdom'`, `setupFiles: ['./src/setupTests.ts']`).
- `src/setupTests.ts` registers `@testing-library/jest-dom` matchers and runs `cleanup()` after each test.
- Co-locate test files next to the code they test using `*.test.tsx` / `*.test.ts`.
- Wrap components that rely on React Router (`App`, `Navigation`, etc.) in `<BrowserRouter>` or `<MemoryRouter>` when rendering in tests.

## Known Quirks

- **`web-vitals` mismatch**: `package.json` specifies `web-vitals` `^6.2.3`, while `src/reportWebVitals.ts` still uses the legacy API (`ReportHandler`, `getCLS`, `getFID`, `getFCP`, `getLCP`, `getTTFB`).
- **Navigation links**: `src/components/Navigation.tsx` uses plain `href` props (`Nav.Link href="/"`, `Nav.Link href="/other"`, `Navbar.Brand href="/index"`), which trigger full-page reloads. Also note `/index` is not a registered route in `src/App.tsx`.
- **Legacy patterns in existing components**:
  - `src/components/StatefulBox.tsx` has a `// @ts-ignore` on `interval: NodeJS.Timer | undefined` and an unused `componentStyle` field.
  - `src/components/Displayable.tsx` mutates `this.componentStyle` during `render()` and relies on `static defaultProps`.
- **Docs drift**: `README.md` may list older library versions than `package.json`. Always treat `package.json` as the source of truth for versions and scripts.

## Agent Workflow Guidelines

- Make minimal, focused edits that directly satisfy the user's request.
- Do not upgrade dependencies, migrate class components, or clean up unrelated legacy files unless explicitly asked.
- Keep `AGENTS.md` updated if project scripts, structure, or conventions change significantly.
- Respect the MIT license (`LICENSE`). Do not commit build artifacts (`dist/`) or `node_modules/`.
