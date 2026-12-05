# Context

Knowledge about this project that isn't obvious from reading one file. Keep it current; delete what goes stale.

## What the app is
- **"What Can They See?"**: a single-page educational site showing some of the data any website can collect about a visitor (mouse, keys, permissions, devices, IP, visits, browser info).
- Live at https://nhhor.github.io/wcts/ (GitHub Pages, `gh-pages` branch). Vite `base` is `/wcts/`.

## Stack
- Vue 3 + TypeScript + Vite, Vuetify 4 (all components registered globally in `src/main.ts`), VueUse 14, Material Design Icons.
- Scripts: `dev`, `build` (= `type-check` + `build-only`), `type-check` (`vue-tsc --build`), `lint` (oxlint + eslint, both `--fix`), `format` (prettier `--write`), `deploy` (`deploy.sh`).
- **No test suite.** Verification is manual in `npm run dev`, plus type-check and build.

## Structure
- `src/App.vue` → `HeaderComp`, `BodyComp`, `FooterComp`.
- `src/components/BodyComp.vue` arranges every data card in a circle and rotates them every 199,999 ms. Item 0 (`TheAllSeeingEye`) stays in the centre.
- Each data card takes `index`, `title`, `tooltip` props and follows the same pattern: icon (red = exposed, green = not), title, a tooltip, and an ℹ menu with details.
- `IPAddress.vue` calls the external `https://ipinfo.io/json` API. `Visits.vue` stores visit times in `localStorage` under `visitData`.

## Repo quirks
- `node_modules/` and `dist/` are tracked in git (about 7,000 files) even though `.gitignore` lists `node_modules`. Expect noisy diffs; don't "clean this up" unasked.
- `deploy.sh` runs `git init` inside `dist/` and force-pushes it to `gh-pages`.

## Current work
- `BUGFIX_PLAN.md`: 10 planned bug fixes. Task 1 (cards keyed by position in `BodyComp.vue`, so every card is rebuilt on each rotation) causes tasks 2–4.
- Open decisions in that plan: what counts as a visit (task 2); icon colour for IP loading/error (task 5); permissions threshold base (task 6).
