# Lab 1 — Create the Nx Workspace & Module Boundaries

## Tasks

### 1. Create the Nx workspace with the Angular preset

Generate a new Nx workspace using the Angular standalone preset. Name the workspace
`team-presentation-app`, choose the standalone application layout, CSS for styles, Vitest as the unit-test
runner, and Playwright for e2e. This scaffolds the `team-presentation-app` app at the repository root with
`nx.json`, `tsconfig.base.json`, and an ESLint config.

> **Example prompt:** "Create a new Nx workspace with
> `npx create-nx-workspace@23.0.1 team-presentation-app --preset=angular-standalone --style=css
> --unitTestRunner=vitest --e2eTestRunner=playwright --bundler=esbuild --nxCloud=skip`,
> using `@team-presentation-app` as the npm scope."

### 2. Run the app and the graph

Start the dev server and confirm the default app renders at `http://localhost:4200`. Then
open the Nx graph and confirm it shows a single project, `team-presentation-app`, with no libraries yet.

> **Example prompt:** "Run `npx nx serve team-presentation-app` and confirm it serves on port 4200, then
> run `npx nx graph` and confirm the graph shows only the `team-presentation-app` app."

### 3. Tag the app

In the app's `project.json`, add the tag `type:app` so the boundary rules can target it.

> **Example prompt:** "In the `team-presentation-app` app's `project.json`, add `\"tags\": [\"type:app\"]`."

### 4. Confirm a clean baseline

Run lint across the workspace and confirm the app passes. No libraries exist yet — that is
the clean slate Lab 3 builds on.

> **Example prompt:** "Run `npx nx run-many -t lint` and confirm the `team-presentation-app` app passes."

## Done Criteria

- [ ] An Nx workspace named `team-presentation-app` exists with the `team-presentation-app` Angular app at the root and
      `nx serve team-presentation-app` renders the default page.
- [ ] `nx.json` defaults libraries to ESLint + Vitest and the app to Playwright e2e, npm
      scope is `@team-presentation-app`.
- [ ] The app's `project.json` carries the `type:app` tag.
- [ ] `nx run-many -t lint` passes for the app with no libraries generated yet.
