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

### 5. Make it responsive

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
- [ ] At least three team-member cards are visible, each showing a picture, a name, and a
      description.
- [ ] The flexbox container shows the cards in a horizontal row that wraps when the window is
      too narrow.
- [ ] The CSS grid container shows the cards in a multi-column gallery with even gutters.
- [ ] Narrowing the browser to a single small width visibly changes the layout (for example
      the grid collapses to one column).
