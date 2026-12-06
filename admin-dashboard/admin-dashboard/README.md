# PulseAdmin — Responsive Admin Dashboard (HTML & CSS)

A modern, responsive admin dashboard built strictly with **HTML5 and CSS3** (zero JavaScript), demonstrating practical mastery of Flexbox, CSS Grid, advanced responsive layouts, transitions, transforms, and keyframe animations.

## Implemented Features

- **Layout & Structure**: CSS Grid shell (`grid-template-areas`) with sticky sidebar, sticky header, main analytics workspace, and responsive footer.
- **Flexbox**: Used for header alignment, sidebar navigation stacks, KPI card internals, activity feed items, customer table cells, and footer layout.
- **Advanced CSS Grid**: Uses `repeat(auto-fit, minmax(230px, 1fr))` for summary KPI cards, `repeat(auto-fill, minmax(140px, 1fr))` for metric pills, and responsive asymmetric `minmax(0, ...)` splits for analytics and tables.
- **Pure CSS Interactivity (No JS)**:
  - Collapsible off-canvas mobile sidebar drawer (`#sidebar-toggle` checkbox + backdrop overlay)
  - Light / Dark theme switch (`#theme-toggle`)
  - Monthly / Quarterly statistics bar chart switcher (`#chart-monthly` / `#chart-quarterly`)
  - Transaction status filter pills (`All`, `Completed`, `Processing`, `Pending`)
- **Transitions, Transforms & Animations**:
  - `@keyframes fadeInUp` staggered card entrances
  - `@keyframes growBar` animated chart columns with hover tooltips
  - `@keyframes fillProgress` animated channel & storage progress bars
  - `@keyframes pulseDot` live notification pulse indicator
  - Hover elevation (`translateY`), nav link shift (`translateX`), icon scale/rotate, and donut chart micro-transforms.

## Running Locally

Open `index.html` directly in any modern browser—no build tools or dependencies required.
