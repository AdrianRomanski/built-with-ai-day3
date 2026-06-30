# Lab 4 — Modern Angular Features

## Tasks

### 1. Build the shared UI kit (`shared/ui`)

Implement three presentational, OnPush standalone components and export them from
`libs/shared/ui/src/index.ts`:

- **`Avatar`** (`lib-avatar`) — `pictureUrl` and `name` inputs. Render the `<img>` when a
  URL is present and fall back to initials (via `computed()`) when there is no URL or the
  image fails to load; wire the image's `(error)` handler to a private `imageFailed` signal.
- **`Spinner`** (`lib-spinner`) — visual only; a `label` input for an accessible `aria-label`.
- **`ErrorBanner`** (`lib-error-banner`) — a `message` input; renders a `role="alert"` banner
  with `@if (message())` so it shows nothing when empty.

> **Example prompt:** "In `shared/ui`, create three standalone OnPush components — `Avatar`
> (selector `lib-avatar`) with `pictureUrl` and `name` inputs that shows an `<img>` or
> falls back to initials via `computed()` using an `imageFailed` signal on the image
> `(error)` event; `Spinner` (`lib-spinner`) with a `label` input; and `ErrorBanner`
> (`lib-error-banner`) with a `message` input and `role='alert'`. Export all three from the
> library `index.ts`."

### 2. Implement the data-access stores with `httpResource` (`*/data-access`)

In `team-members/data-access`, create `MembersStore` — an `@Injectable({ providedIn: 'root' })`
that owns `httpResource<Member[]>(() => '/data/members.json')`. Mirror it in
`hobbies/data-access` with `HobbiesStore` → `httpResource<Hobby[]>(() => '/data/hobbies.json')`.
Export each store from its library `index.ts`.

> **Example prompt:** "In `team-members/data-access`, create a root-provided `MembersStore`
> exposing `membersResource = httpResource<Member[]>(() => '/data/members.json')`, importing
> `Member` from `@myngapp/shared/util`. Mirror it in `hobbies/data-access` as `HobbiesStore`
> with `httpResource<Hobby[]>(() => '/data/hobbies.json')`. Export both from their
> `index.ts`."

### 3. Build the team-members presentational UI (`team-members/ui`)

Three OnPush standalone components, exported from `libs/team-members/ui/src/index.ts`:

- **`MemberCard`** (`lib-member-card`) — `member = input.required<Member>()` and an output
  named **`selected`** (not `select` — the `no-output-native` lint rule forbids it) that
  emits the member on click. Renders name, optional role, description, and the `Avatar`.
- **`MemberList`** (`lib-member-list`) — `members = input<Member[]>([])`; renders a
  `MemberCard` per member with `@for` (`track member.id`, plus `@empty`) and re-emits the
  cards' `selected` output through its own `selected` output.
- **`MemberSearchForm`** (`lib-member-search-form`) — exposes `term = model('')` for two-way
  binding, backed by a `ReactiveFormsModule` `FormControl` bridged to a signal with
  `toSignal`, kept in sync with `effect()`s.

> **Example prompt:** "In `team-members/ui`, create three standalone OnPush components:
> `MemberCard` (`lib-member-card`) with `member = input.required<Member>()` and an output
> `selected = output<Member>()` emitted on click (named `selected`, not `select`), rendering
> name/role/description plus `lib-avatar`; `MemberList` (`lib-member-list`) with
> `members = input<Member[]>([])` rendering cards with `@for`/`track`/`@empty` and re-emitting
> `selected`; and `MemberSearchForm` (`lib-member-search-form`) with `term = model('')` backed
> by a `FormControl` bridged via `toSignal` and synced with effects. Export all three."

### 4. Build the team-members feature page (`team-members/feature`)

Implement **`TeamMembersPage`** (`lib-team-members-page`), a smart standalone OnPush
component exported from `libs/team-members/feature/src/index.ts`:

- Inject `MembersStore` and `Router`.
- Hold `searchTerm = signal('')` and derive `filteredMembers = computed(...)` from the
  resource value and the search term (filter by name/description).
- Two-way bind the search form: `<lib-member-search-form [(term)]="searchTerm" />`.
- Render the resource lifecycle with `@switch` on `membersStore.membersResource.status()` so
  `loading`/`reloading` show the `Spinner`, `error` shows the `ErrorBanner`, and `resolved`
  shows the `MemberList`.
- On select, navigate with `this.router.navigate(['/team-members', member.id, 'hobbies'])`.

> **Example prompt:** "In `team-members/feature`, create a smart standalone OnPush
> `TeamMembersPage` (`lib-team-members-page`) that injects `MembersStore` and `Router`, holds
> a `searchTerm` signal, derives `filteredMembers` with `computed()`, two-way binds
> `lib-member-search-form`, renders `@switch (membersStore.membersResource.status())` with
> spinner/error/list cases, and navigates to `['/team-members', member.id, 'hobbies']` on
> select. Export it from the library `index.ts`."

### 5. Build the hobbies UI and feature page (`hobbies/ui`, `hobbies/feature`)

In `hobbies/ui`:

- **`HobbyCard`** (`lib-hobby-card`) — `hobby = input.required<Hobby>()`; `@switch` on the
  hobby `icon` with an `@default` fallback.
- **`HobbyList`** (`lib-hobby-list`) — `hobbies = input<Hobby[]>([])`; render with `@for`
  (`track hobby.id`, `@empty`).
- **`AddHobbyForm`** (`lib-add-hobby-form`) — a `FormBuilder` `FormGroup` with its `status`
  mirrored into a signal; exposes `name = model('')`, `add = output<NewHobby>()` emitted on
  valid submit, and a submit disabled while invalid via
  `invalid = computed(() => status() !== 'VALID')`.

In `hobbies/feature`, implement **`HobbiesPage`** (`lib-hobbies-page`), a smart OnPush page
exported from `libs/hobbies/feature/src/index.ts`:

- Read the route param with component input binding: `memberId = input<string>('')`.
- Inject `HobbiesStore` and (cross-domain, allowed) `MembersStore`.
- Derive `member` and `memberHobbies` with `computed()` using the `shared/util` helpers
  `memberById` / `hobbiesForMember`.
- Show `ErrorBanner message="Member not found"` and a link back to `/team-members` when the
  `:memberId` resolves to no member.
- Use `@switch` on `hobbiesStore.hobbiesResource.status()` for loading/error/resolved.
- Wrap a non-critical "Summary" section in `@defer (on viewport)` with an `@placeholder`.

> **Example prompt:** "In `hobbies/ui`, create standalone OnPush `HobbyCard` (`lib-hobby-card`,
> `@switch` on the hobby icon), `HobbyList` (`lib-hobby-list`, `@for`/`track`/`@empty`), and
> `AddHobbyForm` (`lib-add-hobby-form`) with a `FormBuilder` group whose status feeds a signal,
> a `name` model, an `add` output of `NewHobby`, and `invalid = computed(...)`. Then in
> `hobbies/feature` create a smart OnPush `HobbiesPage` (`lib-hobbies-page`) that reads
> `memberId = input<string>('')`, injects `HobbiesStore` and `MembersStore`, derives `member`
> and `memberHobbies` with `computed()` using the `shared/util` helpers, shows a 'Member not
> found' `ErrorBanner` when missing, uses `@switch` on the hobbies resource status, and wraps
> a Summary section in `@defer (on viewport)` with a placeholder."

### 6. Make the member list accessible with Angular Aria

Add **Angular Aria** (`@angular/aria`) — a set of headless, accessible directives that
implement WAI-ARIA patterns (keyboard navigation, ARIA attributes, focus management) while
you keep your own markup and styling. Use it to turn the member list into a keyboard-navigable
**listbox**.

1. Install the package: `npm install @angular/aria`.
2. In `MemberList` (`team-members/ui`), apply the listbox directive to the list container and
   the option directive to each `MemberCard` wrapper, so arrow keys move focus between members
   and Enter/Space selects one. Keep emitting the existing `selected` output.
3. Confirm with the keyboard only: Tab into the list, move with Up/Down arrows, and select
   with Enter — focus and selection should be announced by a screen reader.

> **Example prompt:** "Install `@angular/aria`. In `team-members/ui`'s `MemberList`, use the
> Angular Aria listbox directives to make the list a keyboard-navigable listbox — the
> container is the listbox, each member is an option, arrow keys move focus, and Enter/Space
> selects (still emitting the `selected` output). Verify keyboard navigation works."

### 7. Add an accessible toolbar with Angular Aria

On the hobbies page, add a small actions **toolbar** using Angular Aria's toolbar directives
so a group of buttons (for example "Add hobby" and "Back to team") shares one logical
tab-stop with arrow-key navigation between them.

> **Example prompt:** "In `hobbies/feature`'s `HobbiesPage`, add an Angular Aria toolbar
> grouping an 'Add hobby' button and a 'Back to team' link, so the group is one tab-stop and
> arrow keys move between the controls."

### 8. Wire routing in the app shell

In `src/app/app.routes.ts`, redirect `/` → `/team-members` and lazy-load both feature pages
with `loadComponent`. In `src/app/app.config.ts`, register `provideHttpClient()` and
`provideRouter(appRoutes, withComponentInputBinding())`.

> **Example prompt:** "In `src/app/app.routes.ts`, redirect `''` to `team-members` and add
> two routes lazy-loading `TeamMembersPage` (`team-members`) and `HobbiesPage`
> (`team-members/:memberId/hobbies`) via `loadComponent`. In `src/app/app.config.ts`, add
> `provideHttpClient()` and `provideRouter(appRoutes, withComponentInputBinding())`."

### 9. Run it and verify the failure path

Serve the app and open `/team-members`. Confirm the list renders each member's description
and picture, select a member, and land on `/team-members/:memberId/hobbies`. Force a
data-load failure (temporarily rename `public/data/members.json` or point `MembersStore` at a
missing path) and confirm you see the `ErrorBanner`, not a blank page — then restore it. Run
the tests and lint.

```sh
npx nx test team-members-feature --watch=false
npx nx test hobbies-feature --watch=false
npx nx run-many -t test --watch=false
npx nx run-many -t lint
```

> **Example prompt:** "Serve `myngapp`, walk me through verifying the list page, member
> selection, and the hobbies page. Then break the members data URL to confirm the
> `ErrorBanner` shows instead of a blank page, restore it, and run the unit tests and lint
> across the workspace."

## Done Criteria

- [ ] The team-members list page renders all members from `/data/members.json`, each showing
      at least a description and picture.
- [ ] Selecting a member navigates to the per-member hobbies page
      (`/team-members/:memberId/hobbies`), rendering that member's hobbies from
      `/data/hobbies.json`.
- [ ] All page and presentational components are standalone and set
      `changeDetection: ChangeDetectionStrategy.OnPush` explicitly.
- [ ] Derived state (filtered members, member's hobbies, owning member) uses signals +
      `computed()`; inputs use `input()` / `input.required()`, the member output uses
      `output()` named `selected`, and the forms use `model()` two-way binding.
- [ ] Data is loaded with the Resource API (`httpResource`), and lists/conditionals use
      `@if` / `@for` / `@switch` control flow.
- [ ] At least one form uses a signals-driven reactive form.
- [ ] A data-load failure shows an error state (the `ErrorBanner`), not blank content.
- [ ] At least one section uses `@defer` (the hobbies "Summary" panel `on viewport`).
- [ ] The member list is an accessible **Angular Aria** listbox — arrow keys move focus and
      Enter/Space selects a member using the keyboard alone.
- [ ] The hobbies page has an **Angular Aria** toolbar grouping its actions into one
      arrow-navigable tab-stop.
- [ ] Both pages render in a browser from the data source, and the Vitest unit tests pass
      (`npx nx run-many -t test --watch=false`).
