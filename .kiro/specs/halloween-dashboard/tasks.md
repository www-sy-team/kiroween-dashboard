# Implementation Tasks

## 1. Project Setup

- [x] 1.1 Create the project directory `kiroween-dashboard` and work only inside it.
- [x] 1.2 Confirm Chromium and Python 3 are available for local verification.
- [x] 1.3 Decide the single-file architecture: one `index.html` with inline CSS, inline JavaScript, and inline SVG.

## 2. Page Shell and Theme

- [x] 2.1 Add the HTML5 document shell, viewport meta, dark color scheme, description, and title.
- [x] 2.2 Define the design tokens: near-black background, pumpkin orange, witch purple, amber, green, and text colors.
- [x] 2.3 Build the ambient background with radial gradients and a drifting fog layer.
- [x] 2.4 Add the header with the "Haunted Status" title, subtitle, Kiroween kicker, inline crescent-and-bats sigil, and clock panel.
- [x] 2.5 Implement the live local clock with seconds, updated every 1000 ms.
- [x] 2.6 Add the four-tile fleet summary with a live average latency value.

## 3. Server Cards and Costumes

- [x] 3.1 Build the responsive server grid with six `<article>` cards.
- [x] 3.2 Add the Pumpkin API card with an inline SVG jack-o'-lantern.
- [x] 3.3 Add the Ghost CDN card with an inline SVG sheet ghost.
- [x] 3.4 Add the Witch DB card with an inline SVG witch hat and degraded styling.
- [x] 3.5 Add the Zombie Queue card with an inline SVG zombie.
- [x] 3.6 Add the Vampire Cache card with an inline SVG vampire face and fangs.
- [x] 3.7 Add the Candy Store card with an inline SVG candy jar.
- [x] 3.8 Add per-card costume tags, status pills, roles, latency, uptime, and load bars.
- [x] 3.9 Ensure exactly one server (Witch DB) is degraded in amber and the other five are operational in green.
- [x] 3.10 Add `progressbar` semantics and accessible names to all load bars.

## 4. Data Simulation

- [x] 4.1 Define `SERVER_DEFS` with plausible latency, load, and uptime ranges for every server.
- [x] 4.2 Read initial card state from data attributes.
- [x] 4.3 Implement smoothing and clamping for latency, load, and uptime.
- [x] 4.4 Run the simulation on a 2000 ms interval and update the DOM.
- [x] 4.5 Update each load bar width and `aria-valuenow` together.
- [x] 4.6 Recompute and display the fleet average latency.
- [x] 4.7 Keep statuses stable across ticks so exactly one server stays degraded.

## 5. Canvas Chart

- [x] 5.1 Add the chart panel with a responsive `<canvas>`, legend, and latest-values caption.
- [x] 5.2 Generate a 24-point latency series and a 24-point uptime series.
- [x] 5.3 Draw the dark grid, left millisecond axis, right percentage axis, and hour labels.
- [x] 5.4 Draw the orange latency area and line with a glow, plus the dashed purple uptime line.
- [x] 5.5 Draw the highlighted latest point.
- [x] 5.6 Size the canvas for the device pixel ratio and redraw on resize with `requestAnimationFrame`.
- [x] 5.7 Observe canvas resizes with `ResizeObserver` when available.
- [x] 5.8 Jitter the series on every simulation tick and refresh the caption.
- [x] 5.9 Reduce hour-label density on narrow canvases.

## 6. Haunted Events

- [x] 6.1 Add the scrolling "Haunted Events" panel with a log role and polite live region.
- [x] 6.2 Seed eight timestamped spooky entries, including the three reference lines.
- [x] 6.3 Insert new entries at the top with `HH:MM:SS` timestamps.
- [x] 6.4 Cap the log at 30 entries and remove the oldest.
- [x] 6.5 Auto-scroll to the newest entry after every insert.
- [x] 6.6 Add randomized new events on a 4200-7400 ms timeout.
- [x] 6.7 Style info and warning entries with distinct dots and readable text.

## 7. Candy Counter

- [x] 7.1 Add the candy panel with an inline SVG candy bowl, copy, count, and "Trick or Treat!" button.
- [x] 7.2 Implement the click handler and in-memory `candyCount` variable.
- [x] 7.3 Persist and restore the count with `localStorage` key `haunted-status-candy-count`.
- [x] 7.4 Add the counter bump, button jolt, and floating `+1` CSS animations.
- [x] 7.5 Wrap storage access in `try`/`catch` and degrade gracefully.
- [x] 7.6 Remove temporary animation nodes and classes after their duration.

## 8. Responsive and Accessibility Polish

- [x] 8.1 Add breakpoints at 980, 820, 640, and 380 px.
- [x] 8.2 Force a single-column card grid at 640 px and below.
- [x] 8.3 Confirm no horizontal overflow at 390 px.
- [x] 8.4 Add visible `:focus-visible` outlines for buttons and links.
- [x] 8.5 Add `prefers-reduced-motion` handling.
- [x] 8.6 Keep tabular numerals and non-wrapping metric values to prevent layout jitter.
- [x] 8.7 Verify text contrast and status labels that do not rely on color alone.

## 9. Self-Contained Compliance

- [x] 9.1 Remove every external URL and dependency from `index.html`.
- [x] 9.2 Add a data-URI favicon to avoid a favicon network request.
- [x] 9.3 Use inline SVG without a namespace URL so the file contains no `http` string.
- [x] 9.4 Use no emoji and no image files; all art is CSS or SVG.
- [x] 9.5 Keep all page copy English and ASCII.

## 10. Documentation and Specs

- [x] 10.1 Write `.kiro/steering/product.md`.
- [x] 10.2 Write `.kiro/steering/tech.md`.
- [x] 10.3 Write `.kiro/steering/structure.md`.
- [x] 10.4 Write the numbered requirements with acceptance criteria.
- [x] 10.5 Write the design document covering layout, theme, data simulation, and components.
- [x] 10.6 Write this task list and mark every implementation task complete.
- [x] 10.7 Write `README.md` with run instructions, contest note, and stack.
- [x] 10.8 Add the full MIT License with copyright 2026 Nobestirn Wilson.

## 11. Verification

- [x] 11.1 Serve the project with `python3 -m http.server 8931`.
- [x] 11.2 Capture `screenshot-desktop.png` at 1280x800.
- [x] 11.3 Capture `screenshot-mobile.png` at 390x844.
- [x] 11.4 Check both screenshots exist with non-trivial file sizes.
- [x] 11.5 Dump the DOM headlessly and confirm all six server names, the canvas, the event log, and the candy counter.
- [x] 11.6 Capture stderr, preserve the raw host log, filter the one container-only Chromium D-Bus line, and check `console.log` for `Uncaught`, `Failed to load`, and `ERROR`.
- [x] 11.7 Check `index.html` for `http`/`https` strings and non-ASCII characters.
- [x] 11.8 Check mobile scroll width for horizontal overflow.
- [x] 11.9 Fix any issue found and re-run the relevant checks.
- [x] 11.10 Stop the local HTTP server when verification is complete.
