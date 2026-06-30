# Workshop Context — Modern Angular & Nx

Reference context for **Build with AI Wrocław: Architecting the Future of Products**
(GDG Wrocław), Day 3 — "Scaling Frontend Architecture & AI-Assisted Debugging".

This is the attendee handout. It collects the concepts behind each lab so you can read
ahead, follow along, or review afterwards. **Tip:** add this file to your AI chat as
context (e.g. `#CONTEXT.md`) so the assistant knows the workshop conventions while you
work through the labs. Each section maps 1:1 to a lab:

| Section | Lab |
| --- | --- |
| 1 | Lab 1 — Create the Nx workspace & module boundaries |
| 2 | Lab 2 — HTML & CSS warm-up |
| 3 | Lab 3 — Nx library architecture & module boundaries |
| 4 | Lab 4 — Modern Angular features |

---

## 1. Create the Nx Workspace & Module Boundaries

### What you're building

- A single **Nx workspace** named `myngapp` with one Angular app at the root.
- Tooling fixed from the first command: **Vitest** (unit), **Playwright** (e2e),
  **ESLint**, **CSS**, **esbuild**, npm scope `@myngapp`.
- A clean slate: the app, the boundary rules, and a static data source — **no libraries
  yet**. Libraries arrive in Lab 3.

### Nx workspace presets

`create-nx-workspace` scaffolds a workspace from a **preset** — a starting shape. We use
**`angular-standalone`**: a single standalone Angular app at the repo root.

```sh
npx create-nx-workspace@23.0.1 myngapp \
  --preset=angular-standalone \
  --style=css \
  --unitTestRunner=vitest \
  --e2eTestRunner=playwright \
  --bundler=esbuild \
  --nxCloud=skip
```

This generates the three files that define the workspace:

- **`nx.json`** — workspace config: task defaults, generators, caching.
- **`tsconfig.base.json`** — the TypeScript base; holds the `@myngapp/*` path aliases.
- **`eslint.config.mjs`** — the root ESLint flat config.

### Verify: serve and graph

- `npx nx serve myngapp` → the default app renders at `http://localhost:4200`.
- `npx nx graph` → opens the **project graph** in the browser.
- Right now the graph shows **one node** (`myngapp`) and no edges — the empty slate you
  grow library by library in Lab 3.

### Tags: labelling projects

- Every Nx project can carry **tags** in its `project.json`.
- The app gets one tag now: `"tags": ["type:app"]`.
- Tags are **just labels** until a rule reads them. That rule is the module-boundary rule.

### Splitting the ESLint config

The flat config is split into two files:

- **`eslint.base.config.mjs`** — shared Nx rules, including
  `@nx/enforce-module-boundaries`. This is the one place boundaries live.
- **`eslint.config.mjs`** — imports and spreads the base, then adds Angular-specific rules.

```js
// eslint.config.mjs
import baseConfig from './eslint.base.config.mjs';
export default [
  ...baseConfig,
  // …Angular-specific rules below
];
```

Every project's ESLint config extends the **same base**, so the boundary rules are defined
once and inherited everywhere.

### Module boundaries: depConstraints

`@nx/enforce-module-boundaries` maps a **`sourceTag`** to the tags it may
`onlyDependOnLibsWithTags`. Configured now, enforced as soon as libraries exist.

**Type (layer) directions:**

- `type:app` → `type:feature` only
- `type:feature` → `feature`, `ui`, `data-access`, `util`
- `type:ui` → `ui`, `util`
- `type:data-access` → `data-access`, `util`
- `type:util` → `util` only (**leaf — never `feature`**)

**Domain (scope) directions:**

- `domain:team-members` → `domain:team-members`, `domain:shared`
- `domain:hobbies` → `domain:hobbies`, `domain:shared`, `domain:team-members`
- `domain:shared` → `domain:shared` only

### The static data source

- Files under **`public/`** are served as **static assets** at the web root.
- Two JSON files the Lab 4 pages will fetch:
  - `public/data/members.json` — members (`id`, `name`, `description`, `pictureUrl`,
    optional `role`).
  - `public/data/hobbies.json` — hobbies (`id`, `memberId`, `name`, optional `icon`,
    `description`).
- They load over HTTP at `/data/members.json` and `/data/hobbies.json` — exactly what
  `httpResource` reads in Lab 4.

### Clean baseline

`npx nx run-many -t lint` passes. The boundary rules are **configured but dormant** —
there are no libraries to constrain yet. That clean, rule-armed slate is what Lab 3 builds
on.

---

## 2. HTML & CSS Warm-up

### What you're building

A small **"Team" page** built **inside the running Angular app**: a header, a section of
speaker cards, a footer. Markup goes in `src/app/app.html`, styles in `src/app/app.css` —
plain HTML & CSS, no components yet. It's a preview of the team-members domain you'll
rebuild with components in Lab 4.

### Semantic HTML: structure carries meaning

- Prefer **landmark elements** over generic `<div>`s: `<header>`, `<nav>`,
  `<main>` (one per page), `<section>`, `<article>`, `<footer>`.
- `<article>` = a self-contained, independently-distributable unit → **one member card**.
- `<section>` = a thematic grouping → the **"Speakers" list**.
- Why it matters:
  - **Accessibility** — screen readers navigate by landmark.
  - **SEO / document outline** — meaningful structure.
  - **Cleaner styling hooks** — fewer class-name crutches.
- Maps 1:1 to component decomposition in Lab 4: a semantic `<article>` card → `MemberCard`.

### Flexbox: one-dimensional layout

- `display: flex` lays children along a **single axis**:
  - **main axis** — default `row`, set with `flex-direction`.
  - **cross axis** — perpendicular to the main axis.
- Key controls:
  - `justify-content` — distribute along the main axis.
  - `align-items` — align on the cross axis.
  - `gap` — spacing between items.
  - `flex-wrap` — let items wrap to new lines.
  - `flex: 1` (shorthand) — per-item grow/shrink to fill space.
- Use it for the **card row**: a horizontal strip of member cards that wraps gracefully.

### CSS Grid: two-dimensional layout

- `display: grid` places items in **rows and columns at once** — ideal for a card gallery.
- The responsive workhorse (no media query needed):
  ```css
  .card-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
    gap: 1rem;
  }
  ```
  - track count adapts to width automatically; `1fr` shares leftover space evenly.
- **Flexbox vs Grid rule of thumb:**
  - content flows along **one axis** (toolbar, row of cards) → **flexbox**.
  - placing items into a **two-dimensional** structure (gallery) → **grid**.

### Responsive basics

- **Fluid units** over fixed pixels: `%`, `fr`, `minmax()`, `clamp()`, `min()`/`max()`,
  viewport units (`vw`/`vh`).
- **Media queries** adapt to the **viewport**:
  ```css
  @media (max-width: 600px) {
    .card-grid { grid-template-columns: 1fr; }
  }
  ```
- **Container queries** (`@container`) adapt to the **parent's** size — modern,
  component-friendly, pairs well with reusable cards.
- For this warm-up, demonstrating the technique at a **single viewport width is enough**.

### Tie-back: this is the team-members domain

- Semantic `<article>` card → **`MemberCard`** (`team-members/ui`), driven by the `Member`
  model (`id`, `name`, `description`, `pictureUrl`, optional `role`).
- Flex row / CSS grid of cards → **`MemberList`**, rendered with Angular `@for`.
- The whole "Speakers" section → **`TeamMembersPage`** (`team-members/feature`), which
  loads members from a data source and navigates to a member's hobbies.

---

## 3. Nx Library Architecture & Module Boundaries

### The one idea

A pile of folders has **implicit, unenforced** relationships. Nx makes them an **explicit
graph of projects** with **rules the linter guards**. Starting point: the clean slate from
Lab 1 — only the `myngapp` app, an empty graph, boundary rules already configured.

### Why monorepos & Nx

- One repository, **one dependency graph** — relationships are explicit, not hidden behind
  package publishing.
- Nx reads that graph for three superpowers:
  - **Enforced boundaries** — libraries import only what their tags allow.
  - **`affected` commands** — build/test/lint only what changed.
  - **Computation caching** — never redo unchanged work.

### Library types: feature / ui / data-access / util

- **`feature`** — *smart* libraries: a routable page or flow that orchestrates data + UI
  (e.g. `team-members/feature`). Knows routing, injects stores.
  - May depend on `ui`, `data-access`, `util`.
- **`ui`** — *presentational*: dumb, reusable components driven by inputs/outputs, no data
  fetching (`MemberCard`, `MemberList`).
  - May depend on `util` only.
- **`data-access`** — state + server interaction: services, stores, `httpResource` /
  `resource()` calls.
  - May depend on `util` only.
- **`util`** — framework-light pure helpers and **models** (`Member` / `Hobby`).
  - A **leaf**: depends on **nothing** in-workspace — and **never on `feature`**.
- Payoff: each library has **one reason to change**.

### Domains & shared scope

- Group by **business capability (domain)**, not by technical layer alone.
- In scope: **`team-members`** and **`hobbies`**.
- Cross-cutting code → a **`shared`** scope:
  - `shared/util` — the `Member`/`Hobby` models both domains use, plus helpers
    (`memberById`, `hobbiesForMember`).
  - `shared/ui` — avatar, spinner, error banner.
  - `shared/data-access` — optional shared HTTP plumbing.
- Rule of thumb: a domain may depend on **its own** libs and on **`shared`** — not on
  another domain's internals without a deliberate, documented reason (here, the one allowed
  `hobbies → team-members` edge).

### Tags: type:* and domain:*

- Every library carries exactly **two tags** in `project.json`:
  - a **type tag**: `type:feature` | `type:ui` | `type:data-access` | `type:util`
  - a **scope tag**: `domain:team-members` | `domain:hobbies` | `domain:shared`
- Tags are seeded at generation time:
  ```sh
  npx nx g @nx/angular:library team-members-ui \
    --directory=libs/team-members/ui \
    --tags="type:ui,domain:team-members" \
    --unitTestRunner=vitest --linter=eslint --style=css --standalone
  ```
- The generator also adds a `@myngapp/*` path alias to `tsconfig.base.json` automatically.
- Tags are just labels **until a rule reads them** — that's the boundary rule from Lab 1.

### Module boundaries: @nx/enforce-module-boundaries

The rule lives in **`eslint.base.config.mjs`** (configured in Lab 1) and turns tags into
enforced architecture via `depConstraints` mapping a `sourceTag` to the tags it
`onlyDependOnLibsWithTags`.

**Allowed layer (type) directions:**

- `feature` → `feature`, `ui`, `data-access`, `util`
- `ui` → `ui`, `util`
- `data-access` → `data-access`, `util`
- `util` → `util` only (**leaf — never `feature`**)

**Allowed domain (scope) directions:**

- a domain → itself + `shared`
- `shared` → `shared` only
- the one deliberate cross-domain edge `hobbies → team-members` is allowed

**Try it:** make `shared/util` import from a `feature` lib → run `npx nx lint shared-util`
→ ESLint reports the violation → remove the import and lint passes.

### The Nx graph: reading the edges

- `nx graph` renders the graph in the browser; `nx graph --file=graph.json` exports it.
- Each **node** is a project; each **edge** is an import the boundary rule permitted.
- **cross-layer edges** — `feature → ui`, `feature → data-access`, `ui → util` — show the
  layering working.
- **at least one cross-domain edge** — `hobbies/feature → team-members/data-access` — plus
  both domains → `shared`, show domain organization working.

### Tie-back: containers Lab 4 fills in

- `team-members/feature` → the list page.
- `*/ui` → the presentational components.
- `*/data-access` → the `httpResource` stores.
- `shared/util` → already holds the `Member`/`Hobby` models everything imports.

---

## 4. Modern Angular Features

### What you're building

- **Team-members list page** — all members with description + picture; click to drill in.
- **Per-member hobbies page** — the selected member's hobbies, reached from the list.
- Built with standalone components, signals, the Resource API, control flow, OnPush,
  `@defer`, a signals-driven form, **Angular Aria** accessibility, and lazy routing.

### Standalone components

- **No NgModules.** Components declare their own `imports`.
- Every page and presentational component in this lab is `standalone: true`.
- A component is a self-contained unit with its template, styles, and dependencies in one
  place.

### Signals & computed()

- `signal()` — a reactive value container; read it like a function `count()`.
- `computed()` — **derived** state that recomputes only when its dependencies change.
- In this lab: `TeamMembersPage` holds a `searchTerm` signal; `filteredMembers` derives the
  visible list.
  ```ts
  readonly searchTerm = signal('');
  readonly filteredMembers = computed(() =>
    this.members().filter(m => m.name.toLowerCase().includes(this.searchTerm().toLowerCase()))
  );
  ```

### Signal inputs / outputs / model

- `input()` / `input.required()` — signal-based component inputs.
  - `member = input.required<Member>()`, `members = input<Member[]>([])`
- `output()` — event emitters.
  - `selected = output<Member>()` → page navigates on emit (name it `selected`, **not**
    `select` — the `no-output-native` lint rule forbids native event names).
- `model()` — **two-way** bindable signal.
  - `term = model('')` on `MemberSearchForm` for `[(term)]` binding.

### Resource API

- `resource()` and `httpResource` — reactive async data loading with **status signals**.
- Primary path in this lab: `httpResource` over HTTP.
  ```ts
  readonly membersResource = httpResource<Member[]>(() => '/data/members.json');
  // .value() / .status() / .error() are all signals
  ```
- Each store is `@Injectable({ providedIn: 'root' })` and owns one resource —
  `MembersStore` reads `/data/members.json`, `HobbiesStore` reads `/data/hobbies.json`.
- Alternative: `resource()` over a promise / in-memory source.
- **Caveat (see Version decision):** available on 21.2, **stabilized in Angular 22**. Works
  as shown; import paths/signatures may shift.

### Control flow: @if / @for / @switch

Built-in template syntax replacing `*ngIf` / `*ngFor` / `*ngSwitch`.

```html
@switch (membersStore.membersResource.status()) {
  @case ('loading')  { <lib-spinner /> }
  @case ('error')    { <lib-error-banner [message]="'Failed to load'" /> }
  @case ('resolved') { <lib-member-list [members]="filteredMembers()" /> }
}

@for (hobby of hobbies(); track hobby.id) {
  <lib-hobby-card [hobby]="hobby" />
} @empty {
  <p>No hobbies yet.</p>
}
```

- `@for` **requires `track`** for stable DOM identity and performance.
- `@empty` handles the zero-items case; `@if` handles simple conditionals (e.g. the
  `ErrorBanner` only renders `@if (message())`).
- Pairs naturally with resource status signals for loading / error / resolved rendering.

### OnPush & zoneless

- `changeDetection: ChangeDetectionStrategy.OnPush` — the component re-renders only when
  its inputs change or a signal it reads updates.
- Signals + OnPush are a natural pair: signal reads are tracked, so updates are precise.
- **Zoneless** — `provideZonelessChangeDetection()` removes Zone.js; Angular relies on
  signals/events to know when to check.
- **Caveat:** on 21.2 OnPush is **not** the default → set it **explicitly** on every
  component. Zoneless is opt-in.

### @defer: deferred loading

`@defer` lazy-loads a section's components + dependencies on a **trigger**.

```html
@defer (on viewport) {
  <lib-member-extra-details [member]="member()" />
} @placeholder {
  <p>Scroll to load details…</p>
} @loading {
  <lib-spinner />
}
```

- Triggers: `on viewport`, `on interaction`, `on idle`, `on timer`, …
- In this lab: the hobbies-page **"Summary"** section is deferred `on viewport` with a
  placeholder.

### Signal Forms (and the stable substitution)

- **The vision:** `@angular/forms/signals` — `form()` + field schemas, fully signal-based.
- **Status on 21.2: experimental.** Reached **stable only in Angular 22**.
- **Recommended stable path on 21.2 — signals-driven reactive form:**
  - `ReactiveFormsModule` + `FormGroup`/`FormControl`, value exposed via `model()`/`signal()`,
    validation derived with `computed()`.
  - Used for `MemberSearchForm` (`term = model('')` bridged to a `FormControl` via
    `toSignal`) and `AddHobbyForm` (`FormBuilder` group whose `status` feeds a signal,
    submit disabled while `invalid = computed(() => status() !== 'VALID')`).
  ```ts
  protected readonly form = new FormGroup({
    name: new FormControl('', { nonNullable: true, validators: [Validators.required] }),
  });
  private readonly status = toSignal(this.form.statusChanges, { initialValue: this.form.status });
  protected readonly valid = computed(() => this.status() === 'VALID');
  ```
- **Optional experimental track:** import from `@angular/forms/signals` as a forward-looking
  preview. ⚠️ **Not for production; subject to change.**

### Angular Aria: accessible behavior, your markup

- **`@angular/aria`** — a set of **headless, accessible directives** that implement
  WAI-ARIA patterns (keyboard navigation, ARIA attributes, focus management) while you keep
  your **own markup and styling**. Install with `npm install @angular/aria`.
- **Listbox** (member list): the container becomes a `listbox`, each `MemberCard` wrapper an
  `option`. Arrow keys move focus, Enter/Space selects — still emitting the existing
  `selected` output. Screen readers announce focus and selection.
- **Toolbar** (hobbies page): groups a set of controls ("Add hobby", "Back to team") into
  **one logical tab-stop**; arrow keys move between the controls inside it.
- You get correct keyboard + ARIA behavior **without** giving up your HTML structure or CSS.

### Version decision recap

- **Decision: stay on Angular 21.2** — the version compatible with **Nx 23.0.1**.
- Workspace today: **Angular `~21.2.0`** + **Nx `23.0.1`**. **No upgrade required.**
- Angular 22 (stable June 3, 2026) is **out of scope**. Features that stabilized only in 22:

  | Feature | Status on 21.2 | Approach on 21.2 |
  | --- | --- | --- |
  | Signal Forms | experimental | **Substitute:** signals-driven reactive form (stable). Experimental track optional, not for production. |
  | Resource API (`resource()`/`httpResource`) | available, stabilized in 22 | **Caveat only:** works on 21.2; pin usage, note experimental status. No substitution. |
  | OnPush-by-default / zoneless | not the default on 21.2 | **Caveat:** set `OnPush` explicitly per component; `provideZonelessChangeDetection()` is opt-in. |

### Wiring the app shell (routing)

**Routes** (`src/app/app.routes.ts`):

- redirect `''` → `team-members`.
- **lazy-load** both pages with `loadComponent`: `team-members` → `TeamMembersPage`,
  `team-members/:memberId/hobbies` → `HobbiesPage`.

```ts
export const appRoutes: Routes = [
  { path: '', pathMatch: 'full', redirectTo: 'team-members' },
  { path: 'team-members', loadComponent: () => import('@myngapp/team-members/feature').then(m => m.TeamMembersPage) },
  { path: 'team-members/:memberId/hobbies', loadComponent: () => import('@myngapp/hobbies/feature').then(m => m.HobbiesPage) },
];
```

**Providers** (`src/app/app.config.ts`):

- `provideHttpClient()` — so `httpResource` can fetch.
- `provideRouter(appRoutes, withComponentInputBinding())` — binds route params straight to
  component inputs, so `HobbiesPage` reads `memberId = input<string>('')` with no manual
  `ActivatedRoute` plumbing.

### Putting it together

- **`TeamMembersPage`** (smart): `httpResource` members → `searchTerm` signal →
  `filteredMembers` computed → `@switch` on status → `MemberList` (an accessible Aria
  listbox) → navigate to `/team-members/:id/hobbies` on `selected`.
- **`HobbiesPage`** (smart): read `:memberId` via component-input binding → `httpResource`
  hobbies + **cross-domain** `MembersStore` for the owning member → `computed()` member &
  hobbies via the `shared/util` helpers → Aria toolbar of actions → `@defer` Summary section
  → `ErrorBanner` on "member not found".
- **`shared/ui`**: `Avatar` (initials fallback on image error), `Spinner`, `ErrorBanner`
  reused across both pages.
