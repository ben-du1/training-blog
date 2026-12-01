# Ben's Amazing Blog

A personal blog about the dangers of thermal paper receipts, built with plain HTML and CSS.

**Live site:** [http://projects.benjamindu.com/training-blog/](http://projects.benjamindu.com/training-blog/)
(served by GitHub Pages from `main`)

## Pages

| Page | File |
| --- | --- |
| Home (about, post listing, contact) | `index.html` |
| Receipt Hall of Shame (gallery) | `gallery.html` |
| Why Touching Receipts is Bad | `posts/post1.html` |
| My Personal Experience With Receipts | `posts/post2.html` |

All pages share one stylesheet, `style.css`.

## Design changes and features

### 1. Box model
- A global `*, *::before, *::after { box-sizing: border-box; }` reset makes widths include padding and borders, so elements never overflow their container.
- The page body used to be a fixed `width: 30%`, which was unreadable on phones. Content now sits in a responsive column (`max-width: 48rem`, `1rem` side padding).
- Content sections are `.card`s with explicit padding, border, border-radius and background.
- The footer `<hr>` was replaced with a CSS `border-top`.

### 2. Flexbox
- **Navigation menu**: `.site-header` uses `justify-content: space-between` and `align-items: center` to put the title and nav on one row. `flex-wrap: wrap` drops the nav under the title on small screens. The current page is highlighted with `aria-current`.
- **Blog post listings**: posts are a `.post-list` of cards with `flex: 1 1 15rem`. They sit side by side when there's room and wrap to one per row on phones. Each card is a column flexbox, and `margin-top: auto` pins "Read post" to the bottom.
- **Contact links and footer** are wrapping flex rows.

### 3. CSS Grid
- **Gallery** (`gallery.html`): an explicit 4 × 3 grid on desktop (`grid-template-columns: repeat(4, minmax(0, 1fr))`, `grid-template-rows: repeat(3, 13rem)`, `gap`). The featured photo spans 2 × 2, plus one wide and one tall tile. `grid-auto-flow: dense` fills the holes. On mobile it switches to 2 columns with `grid-auto-rows`.
- Each gallery tile is a **nested grid** (`grid-template-rows: minmax(0, 1fr) auto`) so the caption sizes to its text and the content fills the rest. Receipts are drawn entirely in CSS.
- **Homepage layout**: `grid-template-areas: "about contact" "posts posts"` at widths ≥ 48rem, collapsing to a single column below that.
- Spacing between sections on every page comes from the grid `gap` on `<main>`.

### Responsiveness
Every layout was checked at 1280px and 390px wide with no horizontal scrolling.

## GitHub workflow

Each change was tracked in an issue, built on its own branch, and merged through a reviewed pull request:

| Issue | Branch | Pull request |
| --- | --- | --- |
| #1 Homepage title link points outside the site (bug) | `fix/home-link` | #6 |
| #2 Box model: border-box sizing and card sections | `feature/box-model` | #7 |
| #3 Flexbox nav menu and post listings | `feature/flexbox-layout` | #8 |
| #4 CSS Grid gallery and homepage layout | `feature/grid-gallery` | #9 |
| #5 Document design changes in README | `docs/readme` | #10 |

PRs use `Closes #N` so merging closes the issue automatically. Branches are deleted after merge.

## Running locally

No build step. Open `index.html` in a browser.
