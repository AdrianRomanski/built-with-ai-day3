# Lab 3 — Nx Library Architecture & Module Boundaries

## Tasks

### 1. Create the shared models library

Generate a `util` library `shared/util` with tags `type:util,domain:shared`. This is the
leaf layer that will hold the `Member` and `Hobby` models. The generator adds a
`@myngapp/shared/util` path alias to `tsconfig.base.json` automatically.

> **Example prompt:** "Generate an Nx Angular `util` library at `shared/util` with
> `--tags=type:util,domain:shared`. Add `Member` and `Hobby` interfaces (plus `memberById`
> and `hobbiesForMember` helpers) and export them from the library's `index.ts`."

### 2. Generate the team-members domain libraries

Generate three libraries for the `team-members` domain — `feature`, `ui`, and
`data-access` — each tagged with its type and `domain:team-members`.

> **Example prompt:** "Generate three Nx Angular libraries: `team-members/feature`
> (`--tags=type:feature,domain:team-members`), `team-members/ui`
> (`--tags=type:ui,domain:team-members`), and `team-members/data-access`
> (`--tags=type:data-access,domain:team-members`)."

### 3. Generate the hobbies domain libraries

Generate `feature`, `ui`, and `data-access` libraries for the `hobbies` domain with the
matching type and `domain:hobbies` tags.

> **Example prompt:** "Generate `hobbies/feature`, `hobbies/ui`, and `hobbies/data-access`
> Nx Angular libraries, each tagged with the matching `type:*` and `domain:hobbies`."

### 4. Add the remaining shared libraries

Generate `shared/ui` and `shared/data-access` (you already created `shared/util` in task 1),
tagged with their type and `domain:shared`, so cross-cutting code has a home.

> **Example prompt:** "Generate `shared/ui` (`--tags=type:ui,domain:shared`) and
> `shared/data-access` (`--tags=type:data-access,domain:shared`) Nx Angular libraries."

### 5. Verify the tags drive the boundaries

The `@nx/enforce-module-boundaries` rule was configured in Lab 2 (in
`eslint.base.config.mjs`). Confirm every generated library carries exactly two tags in its
`project.json` — a `type:*` tag and a `domain:*` tag — so the configured directions apply:

- `type:feature` → `feature`, `ui`, `data-access`, `util`
- `type:ui` → `ui`, `util`
- `type:data-access` → `data-access`, `util`
- `type:util` → `util` only (never `feature`)
- each `domain:*` → itself and `domain:shared`; `domain:shared` → `domain:shared` only

> **Example prompt:** "Check the `tags` in every library's `project.json` and confirm each
> has one `type:*` and one `domain:*` tag matching the boundary directions configured in
> `eslint.base.config.mjs`."

### 6. Prove the boundaries work

Add a forbidden import (for example make `shared/util` import from a `feature` library), run
`nx lint`, and confirm ESLint reports the boundary violation. Then remove the import and
confirm every library passes `nx lint`.

> **Example prompt:** "Temporarily add an import from a `feature` library into `shared/util`,
> run `npx nx run-many -t lint`, show me the `@nx/enforce-module-boundaries` error, then
> remove the import and confirm lint passes."

### 7. Read the dependency graph

Open the Nx graph and identify the cross-layer edges (`feature → ui`,
`feature → data-access`, `ui → util`) and at least one cross-domain edge.

> **Example prompt:** "Run `npx nx graph` and explain the cross-layer and cross-domain edges
> shown in the graph."

## Done Criteria

- [ ] Nine libraries exist — `feature`, `ui`, and `data-access` for both `team-members` and
      `hobbies`, plus `shared/util`, `shared/ui`, and `shared/data-access`.
- [ ] Every library carries exactly two tags in its `project.json`: a `type:*` tag and a
      `domain:*` tag.
- [ ] `tsconfig.base.json` has a `@myngapp/*` path alias for each generated library (added
      by the generators).
- [ ] The configured `@nx/enforce-module-boundaries` rule applies to the new libraries via
      their tags.
- [ ] A deliberately forbidden import triggers a boundary violation under `nx lint`, and
      after removing it every library passes `nx lint`.
- [ ] `nx graph` renders the workspace showing cross-layer and at least one cross-domain
      edge.
