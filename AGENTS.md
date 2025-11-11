# Repository Guidelines

## Project Structure & Module Organization
- `src/main.ts` bootstraps the Vue 3 app and mounts global plugins (Pinia, Router, Tailwind).
- Feature code lives under `src/views`, with shared UI in `src/components` and design tokens/assets in `src/assets`.
- State and data orchestration belong in `src/stores`, `src/services`, and `src/hooks`; keep cross-cutting helpers inside `src/utils`.
- Route definitions (`src/router`) and configuration (`src/config`) should mirror the URL hierarchy; co-locate any view-specific store or service files beside their parent view when possible.
- Static files (favicons, manifest) stay in `public/`; Vite, Tailwind, and TypeScript configs sit at the repo root for quick reference.

## Build, Test, and Development Commands
```
npm run dev          # Start Vite dev server with HMR
npm run build        # Type-check then bundle for production
npm run preview      # Serve the dist/ output locally
npm run test:unit    # Run Vitest suite once
npm run lint         # ESLint across Vue/TS sources
npm run format       # Prettier pass over src/
```
Run commands with npm (or `pnpm`/`yarn` equivalents) from the repo root; CI should at minimum execute `npm run build` and `npm run test:unit`.

## Coding Style & Naming Conventions
- Use TypeScript, `<script setup>`, and 2-space indentation in `.vue` files; prefer composition API utilities over options API.
- Components and views follow `PascalCase.vue`; composables and stores use `useThing.ts` (`useAuthStore`, `useUserPreferences`).
- Keep CSS utility-first with Tailwind; limit scoped CSS to overrides. Run `npm run lint && npm run format` before pushing.

## Testing Guidelines
- Vitest with Vue Test Utils powers unit tests; place specs next to the unit under test as `*.spec.ts` (e.g., `src/components/Card.spec.ts`).
- Mock HTTP calls inside `src/services/__mocks__` to keep deterministic runs. Target >80% statement coverage on stores, services, and routing guards; document gaps in the PR.
- Use `npm run test:unit -- --watch` while iterating and add snapshot tests only for stable UI fragments.

## Commit & Pull Request Guidelines
- Follow Conventional Commits (e.g., `feat(router): add workspace guard`) so changelogs stay scriptable; scope names should mirror folder names when possible.
- Each PR should describe motivation, testing evidence (command output or screenshots for UI), and link to any task/issue ID.
- Include before/after UI captures for visual tweaks, list new env vars, and call out migrations or breaking API changes in bold.

## Security & Configuration Tips
- Secrets belong in `.env.*` files ignored by Git; declare their types in `env.d.ts` and access them via `import.meta.env` only inside config or service layers.
- Validate user input at the store/service boundaries and keep third-party keys behind backend endpoints rather than exposing them in the client bundle.
