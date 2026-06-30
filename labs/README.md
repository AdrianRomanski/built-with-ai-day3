# Workshop Labs — Modern Angular & Nx

Hands-on workshop material for **Build with AI Wrocław: Architecting the Future
of Products** (GDG Wrocław), Day 3 — "Scaling Frontend Architecture &
AI-Assisted Debugging". The labs support two presenter sessions:

- **Modern Angular Foundations** — Adrian Romański
- **Enterprise Modularization: Introduction to Nx** — Julia Rapczyńska

## Audience

These labs are written for **mixed-skill developers**. Each lab is short and
time-boxed so attendees of different backgrounds can follow along and finish
within the session.

## Running order

Run the labs in order. Each lab builds on the state produced by the previous one.

1. **Lab 1 — Create the workspace** (`lab-1-create-workspace.md`) — create the
   Nx workspace with the Angular preset, run the app, set up the
   `@nx/enforce-module-boundaries` rules in `eslint.base.config.mjs`, and add
   the static data source.
2. **Lab 2 — HTML & CSS warm-up** (`lab-2-html-css.md`) — semantic HTML,
   flexbox, CSS grid, and responsive layout basics.
3. **Lab 3 — Nx library architecture** (`lab-3-nx-architecture.md`) — generate
   `ui`, `util`, `feature`, and `data-access` libraries across the
   `team-members` and `hobbies` domains, apply tags, prove the module
   boundaries, and read the Nx graph.
4. **Lab 4 — Modern Angular features** (`lab-4-modern-angular.md`) — build the
   team-members list page and per-member hobbies page with standalone
   components, signals, the Resource API, Signal Forms, and the new control flow.

| Lab | Topic | Estimated duration |
| --- | --- | --- |
| Lab 1 | Create the Nx workspace & module boundaries | 30 min |
| Lab 2 | HTML & CSS warm-up | 20 min |
| Lab 3 | Nx library architecture & module boundaries | 30 min |
| Lab 4 | Modern Angular features | 30 min |

Theory references:

- **Attendees** — add `CONTEXT.md` to your AI chat as context (e.g. `#CONTEXT.md`) and
  read it for the concepts behind every lab (no presenter reasoning, just the theory).

## Workspace assumptions

- Attendees **create the Nx workspace from scratch in Lab 1** using the Angular
  standalone preset — there is no pre-built repository to clone.
- After Lab 1 the workspace contains only the `myngapp` app and no libraries —
  a clean slate for the Lab 3 library exercise. The `@nx/enforce-module-boundaries`
  rule lives in `eslint.base.config.mjs`.
- Tooling matches the workspace: **Nx 23.0.1**, **Angular ~21.2**, Vitest for
  unit tests, ESLint for linting, Playwright for e2e, CSS for styles, npm scope
  `@myngapp`.

## Authoring new labs

Use `_template.md` as the starting point for any new lab document so every lab
follows the same structure (Estimated duration, Audience, Prerequisites, Tasks
with example prompts, and Done Criteria).
