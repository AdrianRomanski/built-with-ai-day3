# Lab 1 — Create the Nx Workspace & Module Boundaries

## Tasks

### 1. Create the Nx workspace with the Angular preset

Generate a new Nx workspace using the Angular standalone preset. Name the workspace
`myngapp`, choose the standalone application layout, CSS for styles, Vitest as the unit-test
runner, and Playwright for e2e. This scaffolds the `myngapp` app at the repository root with
`nx.json`, `tsconfig.base.json`, and an ESLint config.

> **Example prompt:** "Create a new Nx workspace with
> `npx create-nx-workspace@23.0.1 myngapp --preset=angular-standalone --style=css
> --unitTestRunner=vitest --e2eTestRunner=playwright --bundler=esbuild --nxCloud=skip`,
> using `@myngapp` as the npm scope."

### 2. Run the app and the graph

Start the dev server and confirm the default app renders at `http://localhost:4200`. Then
open the Nx graph and confirm it shows a single project, `myngapp`, with no libraries yet.

> **Example prompt:** "Run `npx nx serve myngapp` and confirm it serves on port 4200, then
> run `npx nx graph` and confirm the graph shows only the `myngapp` app."

### 3. Tag the app

In the app's `project.json`, add the tag `type:app` so the boundary rules can target it.

> **Example prompt:** "In the `myngapp` app's `project.json`, add `\"tags\": [\"type:app\"]`."

### 4. Split the ESLint config

Create a root `eslint.base.config.mjs` that holds the shared Nx rules (including
`@nx/enforce-module-boundaries`), and change the root `eslint.config.mjs` to import and
spread it before the Angular-specific rules. This keeps the boundary rules in one base file
that every project's config extends.

> **Example prompt:** "Create `eslint.base.config.mjs` at the workspace root containing the
> Nx flat base/typescript/javascript configs and the `@nx/enforce-module-boundaries` rule,
> then update `eslint.config.mjs` to `import baseConfig from './eslint.base.config.mjs'` and
> spread `...baseConfig` before the Angular configs."

### 5. Configure the module boundaries

In `eslint.base.config.mjs`, configure `@nx/enforce-module-boundaries` with `depConstraints`
for the allowed directions:

- `type:app` → `feature` only
- `type:feature` → `feature`, `ui`, `data-access`, `util`
- `type:ui` → `ui`, `util`
- `type:data-access` → `data-access`, `util`
- `type:util` → `util` only (never `feature`)
- `domain:team-members` → `domain:team-members`, `domain:shared`
- `domain:hobbies` → `domain:hobbies`, `domain:shared`, `domain:team-members`
- `domain:shared` → `domain:shared` only

> **Example prompt:** "In `eslint.base.config.mjs`, set the `@nx/enforce-module-boundaries`
> rule's `depConstraints` so `type:app` may only depend on `type:feature`, the type layers
> follow feature → ui/data-access/util, ui → ui/util, data-access → data-access/util, util →
> util only, and the domains may depend on themselves plus `domain:shared` (with `hobbies`
> also allowed to depend on `team-members`)."

### 6. Add the static data source

Create `public/data/members.json` and `public/data/hobbies.json` with sample data. These are
served as static assets and are loaded by the feature pages in Lab 4.

> **Example prompt:** "Create `public/data/members.json` with three members (fields `id`,
> `name`, `description`, `pictureUrl`, optional `role`) and `public/data/hobbies.json` with a
> few hobbies (fields `id`, `memberId`, `name`, optional `icon` and `description`), using
> `https://i.pravatar.cc/150?u=m1` style picture URLs."

### 7. Confirm a clean baseline

Run lint across the workspace and confirm the app passes. The boundary rules are configured
but no libraries exist yet — that is the clean slate Lab 3 builds on.

> **Example prompt:** "Run `npx nx run-many -t lint` and confirm the `myngapp` app passes
> with the new boundary configuration in place."

## Done Criteria

- [ ] An Nx workspace named `myngapp` exists with the `myngapp` Angular app at the root and
      `nx serve myngapp` renders the default page.
- [ ] `nx.json` defaults libraries to ESLint + Vitest and the app to Playwright e2e, npm
      scope is `@myngapp`.
- [ ] The app's `project.json` carries the `type:app` tag.
- [ ] `eslint.base.config.mjs` exists and is imported by the root `eslint.config.mjs`.
- [ ] `@nx/enforce-module-boundaries` is configured with the type and domain directions
      above (including `type:util` never depending on `feature`).
- [ ] `public/data/members.json` and `public/data/hobbies.json` exist with sample data.
- [ ] `nx run-many -t lint` passes for the app with no libraries generated yet.
