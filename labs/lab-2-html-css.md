# Lab 2 — HTML & CSS Warm-up

## Tasks

You are building a small "Team" page **inside the running Angular app** so you can see it
render. Put the markup in `src/app/app.html` and the styles in `src/app/app.css`. (If the
root component still has the Nx starter template, clear it out first.)

### 1. Render a semantic page in the app component

In `src/app/app.html`, replace the starter content with a valid semantic layout using
landmark elements instead of plain `<div>`s: a `<header>` with the page title and a `<nav>`,
a `<main>` for the team content, and a `<footer>` with a short credit line.

> **Example prompt:** "Clear the Nx starter markup in `src/app/app.html` and replace it with
> semantic landmarks: a `<header>` containing an `<h1>` 'Build with AI Wrocław — Team' and a
> `<nav>` with two placeholder links, a `<main>`, and a `<footer>` with a credit line.
> Confirm it renders at `http://localhost:4200`."

**Verify with the Headings Map extension.** The same
[Headings Map](https://chromewebstore.google.com/detail/headings-map/flbjommegcjonpdmenkdiocclhjacmbi)
extension has a **Landmarks** tab alongside the headings tree. Switch to it and confirm the
panel lists all four landmarks: `banner` (`<header>`), `navigation` (`<nav>`), `main`
(`<main>`), and `contentinfo` (`<footer>`). No landmark should be missing or duplicated.

### 2. Add the team section with semantic cards

Inside `<main>`, add a `<section>` with a heading. Represent each team member as an
`<article>` card with the same structure: an image (with a meaningful `alt`), a name, a
short description, and an optional role label. Create at least three cards.

> **Example prompt:** "Inside `<main>` in `src/app/app.html`, add a `<section>` with an `<h2>`
> 'Speakers'. Add three `<article>` cards, each with an `<img>` (use
> `https://i.pravatar.cc/150?u=m1` and a descriptive `alt`), an `<h3>` name, a `<p>`
> description, and a `<small>` role."

### 3. Lay out a card row with flexbox

In `src/app/app.css`, wrap the cards in a container and make it a flex row: `display: flex`, a
`gap` between cards, and `flex-wrap` plus a `justify-content`/`align-items` choice so the row
stays tidy and wraps gracefully.

> **Example prompt:** "In `src/app/app.css`, style a `.card-row` container with flexbox:
> `display: flex`, `gap: 1rem`, `flex-wrap: wrap`, and `justify-content: center`, and wrap the
> member cards in it."

### 4. Lay out a card grid with CSS grid

Add a second container styled as a CSS grid gallery: `display: grid` with
`grid-template-columns: repeat(auto-fill, minmax(220px, 1fr))` and a `gap` for the gutters.

> **Example prompt:** "In `src/app/app.css`, add a `.card-grid` container holding the same
> cards and style it with CSS grid: `display: grid`,
> `grid-template-columns: repeat(auto-fill, minmax(220px, 1fr))`, and `gap: 1rem`."

### 5. Build a proper heading hierarchy

The page must use all four heading levels — `<h1>` through `<h4>` — without skipping any.
Structure them as follows so the outline makes semantic sense:

- `<h1>` — site title in the `<header>` (e.g. "Build with AI Wrocław — Team")
- `<h2>` — section title in `<main>` (e.g. "Speakers")
- `<h3>` — each member's name inside their `<article>` card
- `<h4>` — a sub-detail inside the card (e.g. "About" or "Role") above the description paragraph

The `<header>` should also include a `<p>` tagline and a `<nav>` with an `<ul>` of links, and
be visually distinct from the rest of the page (background colour, padding, or a bottom border).

> **Example prompt:** "In `src/app/app.html`, ensure the heading hierarchy is: `<h1>` 'Build
> with AI Wrocław — Team' in the `<header>`, `<h2>` 'Speakers' in `<main>`, `<h3>` for each
> member's name inside their `<article>`, and `<h4>` 'About' above each member's description
> paragraph. Add a `<p class="tagline">` subtitle in the header and a `<nav>` with three
> `<li><a>` links. In `src/app/app.css`, style the header with a dark background, light text,
> padding, and a bottom border."

**Verify with the Headings Map extension.** Install the
[Headings Map](https://chromewebstore.google.com/detail/headings-map/flbjommegcjonpdmenkdiocclhjacmbi)
Chrome extension, open the panel on your page, and confirm the tree shows exactly:
`h1 → h2 → h3 → h4` with no gaps or jumps.

> **Example prompt:** "Open the Headings Map panel in Chrome DevTools and paste a screenshot
> or describe the heading tree — it should show h1 at the top, h2 for the section, h3 for
> each member name, and h4 for the 'About' label inside each card."

### 6. Make it responsive

Add one responsive technique that changes the layout based on available width — for example a
media query that drops the grid to a single column on narrow screens. Demonstrating it at a
single viewport width is enough.

> **Example prompt:** "In `src/app/app.css`, add a media query `@media (max-width: 600px)`
> that sets `.card-grid` to `grid-template-columns: 1fr` so the gallery collapses to one
> column on narrow screens."
## Done Criteria

All criteria are verifiable by viewing the running app at `http://localhost:4200`.

- [ ] The app renders the Team page with visible semantic landmarks — a `<header>`, a
      `<main>`, and a `<footer>` are present (not only `<div>`s).
- [ ] The Headings Map extension's Landmarks tab lists all four landmarks: `banner`,
      `navigation`, `main`, and `contentinfo` — none missing or duplicated.
- [ ] The `<header>` has a proper heading hierarchy: an `<h1>` site title, an optional
      tagline, and a `<nav>` with a list of links — no heading levels are skipped.
- [ ] The page uses all four heading levels (`<h1>` → `<h2>` → `<h3>` → `<h4>`) in the
      correct order with no gaps — confirmed with the Headings Map Chrome extension.
- [ ] At least three team-member cards are visible, each showing a picture, a name, and a
      description.
- [ ] The flexbox container shows the cards in a horizontal row that wraps when the window is
      too narrow.
- [ ] The CSS grid container shows the cards in a multi-column gallery with even gutters.
- [ ] Narrowing the browser to a single small width visibly changes the layout (for example
      the grid collapses to one column).
