# Design Document

## Overview

Haunted Status is a static, single-file operations dashboard dressed as a Halloween scene. It uses the familiar vocabulary of a status page - fleet summary, per-server cards, a trend chart, an incident feed - and recasts each element in the Costume Contest theme. All data is fake and generated in the browser.

The design has four pillars:

1. **Readable first.** Status, latency, uptime, and load are legible at a glance; the costume lives in color, typography, illustration, and microcopy, never in reduced contrast.
2. **Self-contained.** One HTML file, inline CSS, inline JavaScript, inline SVG. No requests, no build, no dependencies.
3. **Alive but predictable.** A 2-second simulation tick moves the metrics, a 1-second clock, a randomized event feed, and a noisy-but-stable chart. Nothing drifts outside plausible ranges and statuses never flap.
4. **Costume as system.** The six servers are characters and the interface is the stage. The theme is applied consistently from the page background to the load bars.

## Architecture

```
index.html
|-- <style>
|   |-- design tokens (:root custom properties)
|   |-- layout (header, summary, card grid, lower panels, candy panel)
|   |-- component styles (cards, status pills, load bars, events)
|   |-- illustrations (CSS gradients and corner web)
|   `-- responsive and reduced-motion rules
|-- markup
|   |-- header: sigil, title, subtitle, live clock
|   |-- summary: four fleet tiles
|   |-- six server <article> cards with inline SVG costumes
|   |-- chart panel with <canvas>
|   |-- events panel with #eventLog
|   `-- candy panel with #candyCount and #treatButton
`-- <script> (IIFE, strict mode)
    |-- clock loop (1000 ms)
    |-- SERVER_DEFS and per-card state
    |-- simulation loop (2000 ms)
    |-- Canvas 2D chart model and renderer
    |-- haunted event log (seeded, then randomized timer)
    `-- candy counter (in-memory plus localStorage)
```

No module system is used. The script is deliberately written with `var` and function declarations so it runs in old and new browsers without transpilation.

## Page Layout

Desktop (1280 px and above):

```
+------------------------------------------------------------------+
| [sigil] Kiroween kicker                               +--------+ |
|         Haunted Status                                | clock  | |
|         subtitle                                      +--------+ |
+------------------------------------------------------------------+
| [ 6 servers ] [ 5 operational ] [ 1 degraded ] [ avg latency ]  |
+------------------------------------------------------------------+
| The Costumed Fleet                                               |
| +------------+ +------------+ +------------+                     |
| |  pumpkin   | |   ghost    | |   witch    |                     |
| +------------+ +------------+ +------------+                     |
| +------------+ +------------+ +------------+                     |
| |   zombie   | |  vampire   | |   candy    |                     |
| +------------+ +------------+ +------------+                     |
+------------------------------------------------------------------+
| +-----------------------------+  +----------------------------+  |
| | 24-Hour Pulse (canvas)      |  | Haunted Events (scroll)    |  |
| +-----------------------------+  +----------------------------+  |
+------------------------------------------------------------------+
| [candy art] Trick-or-Treat Candy Counter        count [button]   |
+------------------------------------------------------------------+
| footer                                                           |
+------------------------------------------------------------------+
```

- Content is capped at 1180 px and centered.
- The server grid uses `repeat(auto-fill, minmax(300px, 1fr))`; at 1280 px this yields three columns, and at 980 px and below it steps down.
- The lower section is a two-column grid at `1.55fr / 1fr`, collapsing to one column at 980 px.
- The candy panel is a three-column band (art / copy / action) that stacks at 820 px and 640 px.
- Breakpoints: 980 px (lower section), 820 px (header and candy action), 640 px (single-column cards and compact panels), 380 px (small-phone type and art adjustments).

## Visual System

### Palette

| Token | Value | Use |
| --- | --- | --- |
| `--bg` | `#07060b` | Page base, near-black |
| `--panel` | `rgba(20, 16, 29, 0.84)` | Panel and card surface |
| `--line` | `rgba(168, 85, 247, 0.18)` | Default borders |
| `--text` | `#f5effc` | Primary copy |
| `--muted` | `#aa9dba` | Secondary copy, labels |
| `--orange` | `#ff8a3d` | Primary accent, chart line, CTA |
| `--amber` | `#fbbf24` | Degraded status |
| `--purple` | `#a855f7` | Secondary accent, uptime line |
| `--green` | `#4ade80` | Operational status |
| `--red` | `#fb7185` | Vampire accent only |

Each server card also defines local `--accent`, `--accent-soft`, and `--glow` values so its top rule, load bar, and illustration halo take on the character's color.

### Typography

- Display: Georgia / Iowan Old Style / Palatino Linotype / Times New Roman, serif. Used for the H1, card names, and section headings. The serif face carries the storybook tone.
- Body: system UI sans-serif. Used for descriptions, labels, and event copy.
- Numerals: system monospace with `font-variant-numeric: tabular-nums`, so changing metrics do not cause width jitter.
- The H1 uses a three-stop warm-to-purple gradient clipped to the text, with a soft orange drop shadow.

### Atmosphere

- Two large radial gradients (purple top-right, orange top-left) build depth.
- A fixed `body::before` layer drifts two faint fog blobs with a 28-second alternate animation.
- The header sigil is an inline SVG crescent moon, craters, and two bats.
- Each costume panel has a faint hairline cobweb drawn with two CSS gradients in the top-right corner.
- Panels use layered translucent gradients and deep shadows rather than flat fills.

## Component Design

### Header

- Left: sigil, kicker line "Kiroween 2026 / Costume Contest", `<h1>Haunted Status</h1>`, and a two-sentence subtitle.
- Right: clock panel labeled "Local time in the crypt" with a pulsing green live dot, a 24-hour `HH:MM:SS` clock, and a long-form local date.
- The clock is updated every 1000 ms and also exposes a machine-readable `datetime` attribute.
- At 820 px and below the header stacks and the clock becomes full width.

### Fleet Summary

Four tiles: Servers watched (06), Operational (05), Degraded (01), Average latency (`#avgLatency`). The first three are static facts of the scenario; average latency is recomputed on every simulation tick. Tiles collapse to two columns at 640 px.

### Server Card

```
+-----------------------------------+
| Costume: Jack-o'-lantern          |
|            [ SVG art ]            |
+-----------------------------------+
| Pumpkin API          [Operational]|
| REST gateway for the pumpkin patch|
| Latency 124 ms   Uptime 99.98 %   |
| Load 46%                          |
| [=========-------------]          |
+-----------------------------------+
```

- Each card is an `<article>` with `data-server`, `data-latency`, `data-uptime`, and `data-load` attributes. The initial values are real markup, so the page is meaningful before JavaScript executes.
- The `.costume` band is 136 px tall, tinted by the card's `--glow`, and holds the inline SVG.
- A small costume tag names the character in plain English.
- Status: five operational pills use green; Witch DB uses amber and adds `is-degraded` to its card for an amber border and glow.
- Metrics sit in a two-column grid with a hairline divider. Load uses a 7 px track; the fill width and `aria-valuenow` are updated together.
- Cards lift 4 px and brighten their border on hover. All art bobs gently on an 8-second loop with per-card offsets.

### Canvas Chart

- `#uptimeChart` is a responsive `<canvas>` with `role="img"` and a descriptive `aria-label`.
- A 24-point model represents the last 24 hours. Latency is drawn on a 0-600 ms left axis; uptime is drawn on a 99.5-100% right axis.
- Rendering steps: clear, compute device-pixel-ratio-scaled backing store, draw grid and labels, draw latency area fill, draw dashed uptime line, draw orange latency line with glow, then draw the latest point.
- The hour axis labels every 3 hours on wide canvases and every 6 hours below 560 px, always including "now" (hour 23).
- The canvas is resized for the device pixel ratio capped at 2, and redrawn on `resize` through `requestAnimationFrame` and through a `ResizeObserver` when available.
- A legend and a `Latest: ... ms / ...% uptime` caption sit below the canvas. The caption is updated on every tick.

### Haunted Events

- `#eventLog` is a `role="log"` region with `aria-live="polite"` and a 312 px max-height scroll area.
- Each entry is a three-column grid: timestamp (`HH:MM:SS`), severity dot, and text.
- Warning entries (slow query, poltergeist, etc.) get an amber dot, an `is-warn` class, and a small `WARN` flag in the text, so the distinction does not rely on color alone.
- Eight seeded entries appear on load. A randomized timeout of 4200-7400 ms adds one new entry at the top.
- The list is capped at 30 children by removing the last child. `scrollTop` is reset to 0 so the newest entry stays visible.
- New entries animate in with a 360 ms fade-and-drop.

### Candy Counter

- A three-column band with a hand-built SVG candy bowl, copy, a large count, and the "Trick or Treat!" button.
- State: `candyCount` in the closure, mirrored to `localStorage` key `haunted-status-candy-count`.
- On click: increment, update text, persist, re-trigger a 480 ms counter bump, a 420 ms button jolt, and a floating `+1` that removes itself on `animationend` with a timeout fallback.
- The count is read once at boot, validated as a non-negative integer, and restored.
- All storage access is wrapped in `try`/`catch`; a blocked storage API shows a short notice and leaves the in-memory counter working.

## Data Model

The six server definitions live in `SERVER_DEFS` in the script. Each card's initial state is read from its data attributes.

| id | Name | Costume | Status | Base latency | Load band | Uptime band |
| --- | --- | --- | --- | --- | --- | --- |
| pumpkin | Pumpkin API | Jack-o'-lantern | Operational | 124 ms | 30-72% | 99.94-99.99% |
| ghost | Ghost CDN | Sheet ghost | Operational | 39 ms | 12-50% | 99.96-99.99% |
| witch | Witch DB | Witch hat | Degraded | 438 ms | 70-92% | 99.62-99.88% |
| zombie | Zombie Queue | Zombie | Operational | 97 ms | 38-78% | 99.92-99.98% |
| vampire | Vampire Cache | Vampire fangs | Operational | 54 ms | 18-56% | 99.96-99.99% |
| candy | Candy Store | Candy jar | Operational | 208 ms | 44-82% | 99.87-99.97% |

Witch DB is intentionally the outlier: highest latency, highest load, lowest uptime, amber status. The other five are in normal ranges. This makes the single degraded state obvious without making the whole page look broken.

## Simulation Rules

Every 2000 ms:

1. For each server, compute a target latency around its base value plus a uniform jitter, a target load around its base plus jitter, and an uptime target around its configured value.
2. Smooth the current value toward the target: latency `0.66 current + 0.34 target`, load `0.60 current + 0.40 target`, uptime `current + (target - current) * 0.28`.
3. Clamp to each server's configured minimum and maximum, so values never go negative or implausible.
4. Write rounded latency, two-decimal uptime, rounded load, bar width, and `aria-valuenow` to the DOM.
5. Sum the fleet and update the summary average.

The chart model is jittered at the same time: each of the 23 older points moves by up to plus or minus 6 ms, and the final point moves 45% toward the fleet average. Uptime points move by up to 0.006 percentage points. This keeps the curve alive without making it jump.

Statuses are static by design. The scenario says "mostly operational with exactly one degraded", so the simulation animates numbers, not availability.

## Interaction and Motion

- Live clock: 1-second `setInterval`.
- Metrics: 2-second `setInterval`.
- Events: recursive `setTimeout` with a randomized delay.
- Chart: redraw on tick, resize, and observed canvas resize.
- Candy: click handler with class re-trigger through forced reflow; animations remove themselves after their duration.
- Hover: card lift, button lift.
- `prefers-reduced-motion: reduce` sets animation and transition durations to near-zero globally while preserving layout and final states.
- Focus: a 2 px warm-orange outline with an offset on every `:focus-visible` element.

## Accessibility

- Landmarks: `header`, `main`, `section`, `article`, `footer`.
- The document language is `en`.
- Each status has visible text and a dot, not color alone.
- Load bars are `role="progressbar"` with an accessible label, min, max, and live value.
- The canvas has a role and a text alternative; the latest values are repeated in visible text.
- The event log is a polite live region, and entries are plain text nodes.
- The candy count is a polite live region; the floating `+1` is decorative and `aria-hidden`.
- All interactive controls are native buttons with visible focus styles.
- Minimum body text is 12 px, with most supporting text 12-14 px and headings larger; the mobile layout keeps the same sizes rather than shrinking copy further.

## Responsive Design

- 1180 px max content width with 24 px gutters on desktop and 16 px gutters at 640 px and below.
- 4 summary tiles -> 2 x 2 at 640 px.
- 3-column card grid -> 2 columns around 980 px -> 1 column at 640 px.
- Lower chart/events split -> stacked at 980 px.
- Header left/right -> stacked at 820 px.
- Candy art / copy / action -> two rows at 820 px -> one centered column at 640 px.
- Chart height shrinks from 262 px to 224 px, then 210 px at 380 px.
- `min-width: 0` on grid children and `overflow-x: hidden` on the body prevent accidental blowouts from long text or canvas sizing.
- At 390 px the card grid is explicitly one column and every panel fits the 358 px content width.

## Constraints and Compliance

- No `http` or `https` string appears in `index.html`; SVG in HTML does not need a namespace declaration.
- The favicon is a base64 data URI PNG, not a network fetch.
- No emoji is used; illustrations are SVG or CSS.
- No Chinese characters; source and copy are ASCII English.
- No external request is made by the page.
- No build step is required; GitHub Pages can serve the file as-is.

## Failure Handling

| Failure | Behavior |
| --- | --- |
| JavaScript disabled | Six cards, costumes, values, chart fallback text, empty log, candy count 0, and all static UI remain visible |
| `localStorage` blocked | Counter works for the session; a short note is shown; no uncaught error |
| Canvas context unavailable | `drawChart` returns early; the canvas fallback text remains; the rest of the page works |
| Zero-size canvas during layout | Renderer returns early and retries on resize |
| Very narrow viewport | Single-column layout, smaller art, no horizontal scroll |
| Reduced motion | Decorative animation is effectively disabled |

## Verification Plan

1. Serve the directory with `python3 -m http.server 8931`.
2. Capture `screenshot-desktop.png` at 1280x800 and `screenshot-mobile.png` at 390x844 in headless Chromium.
3. Confirm both files exist and are larger than a blank-image threshold.
4. Run a headless `--dump-dom` and assert the presence of the six server names, the chart canvas, the event log, and the candy counter.
5. Capture stderr to `console.log` and search for `Uncaught`, `Failed to load`, and `ERROR`.
6. Grep `index.html` for `http`, `https`, and any non-ASCII byte.
7. Check the mobile DOM for `scrollWidth <= 390`.
8. Stop the server and record file sizes.

## Future Work

- Optional pause/play control for the simulation.
- A theme toggle for a "daylight" version of the dashboard.
- More chart ranges (1 hour, 7 days) driven by the same simulated model.
- A small sound toggle, kept off by default and never autoplaying.

These are out of scope for the submitted build and are intentionally absent from the page.
