# Meridian Motors - Operations Console

A single-file, zero-dependency operational dashboard for an automotive company. Built with pure HTML, CSS, and vanilla JavaScript. No frameworks, no build steps, no external libraries.

## Features

- **Real-time KPIs**: Animated counters with trend deltas and sparklines.
- **Interactive Charts**: Custom SVG line chart with hover tooltips (Sales vs. Production).
- **Operational Views**: Production pipeline status, inventory levels, and regional breakdowns.
- **Data Tables**: Sortable, filterable orders table with pagination UI.
- **Modern UI**: Dark mode, editorial typography, responsive grid layout.

## How to Run

1. Save the code as `dashboard.html`.
2. Double-click the file or open it in any modern web browser.
3. That's it. No `npm install` or server required.

## Customization

All mock data is stored in plain JavaScript arrays at the bottom of the file inside the `<script>` tag. 

To connect this to a real backend, replace the static arrays with `fetch()` calls:

```javascript
// Example: Replacing static inventory data
async function loadInventory() {
  const res = await fetch('/api/inventory');
  const invData = await res.json();
  // ... render logic
}
```

## Tech Stack

- **HTML5** (Semantic structure)
- **CSS3** (CSS Variables, Grid, Flexbox, Animations)
- **Vanilla JS** (DOM manipulation, SVG rendering, Event listeners)
- **Fonts**: Inter, JetBrains Mono, Instrument Serif (via Google Fonts)
