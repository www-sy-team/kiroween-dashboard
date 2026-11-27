# Requirements Document

## Introduction

Haunted Status is a single-page, self-contained Halloween server status dashboard for the Kiroween 2026 Costume Contest. It simulates six themed servers, updates their health metrics in the browser, and presents the data through cards, a 24-hour Canvas chart, a rolling event log, and a persistent candy counter. This document defines the behavior the shipped page must satisfy.

## Requirements

### Requirement 1: Self-Contained Static Page

**User Story:** As a hackathon judge, I want to open one file and see the complete dashboard, so that I do not need a build step, a package install, or a network connection.

#### Acceptance Criteria

1. THE SYSTEM SHALL deliver the complete dashboard in a single `index.html` file.
2. THE SYSTEM SHALL inline all CSS and JavaScript in that file.
3. THE SYSTEM SHALL use no external libraries, fonts, images, scripts, or stylesheets.
4. THE SYSTEM SHALL contain no `http` or `https` URL anywhere in `index.html`.
5. THE SYSTEM SHALL make no network request when loaded.
6. THE SYSTEM SHALL use only simulated, in-page demo data.
7. THE SYSTEM SHALL render its primary content even if JavaScript is unavailable; the simulation enhances the page rather than creating it.

### Requirement 2: Halloween Theme and Header

**User Story:** As a visitor, I want the dashboard to feel like Halloween without sacrificing readability, so that the costume supports the data instead of hiding it.

#### Acceptance Criteria

1. THE SYSTEM SHALL use a near-black page background with pumpkin orange and witch purple accents.
2. THE SYSTEM SHALL display the exact title "Haunted Status".
3. THE SYSTEM SHALL display a short English subtitle describing the simulated server fleet.
4. THE SYSTEM SHALL display a live local clock that updates at least once per second.
5. THE SYSTEM SHALL keep body text and metrics at a readable contrast against the dark background.
6. THE SYSTEM SHALL draw all decorative art with CSS or inline SVG and SHALL NOT use emoji.

### Requirement 3: Six Costumed Server Cards

**User Story:** As a visitor, I want to see every server in its costume with a clear health summary, so that I can understand the fleet at a glance.

#### Acceptance Criteria

1. THE SYSTEM SHALL display exactly six server cards named Pumpkin API, Ghost CDN, Witch DB, Zombie Queue, Vampire Cache, and Candy Store.
2. THE SYSTEM SHALL give each card a distinct inline SVG costume: pumpkin face, ghost, witch hat, zombie, vampire fangs, and candy jar.
3. THE SYSTEM SHALL show exactly one degraded server with an amber status light: Witch DB.
4. THE SYSTEM SHALL show the other five servers as operational with green status lights.
5. THE SYSTEM SHALL label each status in words as well as color.
6. THE SYSTEM SHALL show latency in milliseconds, uptime as a percentage, and a load bar for every card.
7. THE SYSTEM SHALL expose each load bar as a `progressbar` with an accessible name and a current value.
8. THE SYSTEM SHALL arrange the cards in a responsive grid that wraps to a single column at 390 pixels wide.

### Requirement 4: Live Data Simulation

**User Story:** As a visitor, I want the numbers to move, so that the dashboard feels like a living system rather than a static mockup.

#### Acceptance Criteria

1. THE SYSTEM SHALL update latency, load, and uptime every 2 seconds.
2. THE SYSTEM SHALL jitter each metric by a small amount while keeping values in plausible ranges.
3. THE SYSTEM SHALL keep Witch DB degraded and the other five operational for the whole session.
4. THE SYSTEM SHALL update the corresponding DOM values and load bar widths on each tick.
5. THE SYSTEM SHALL update the average latency summary on each tick.
6. THE SYSTEM SHALL complete all updates without throwing an uncaught error or logging a console error.
7. THE SYSTEM SHALL keep the layout stable while values change, using tabular numerals and non-wrapping metric values.

### Requirement 5: 24-Hour Canvas Chart

**User Story:** As a visitor, I want a trend view of latency and uptime, so that the dashboard shows history rather than only the current moment.

#### Acceptance Criteria

1. THE SYSTEM SHALL draw a 24-hour line chart on a `canvas` element using the Canvas 2D API.
2. THE SYSTEM SHALL use a dark grid inside the chart.
3. THE SYSTEM SHALL draw latency as an orange line and uptime as a dashed purple line on a right-hand percentage axis.
4. THE SYSTEM SHALL label the chart's hour axis with hour values.
5. THE SYSTEM SHALL label the latency axis in milliseconds and the uptime axis in percent.
6. THE SYSTEM SHALL redraw the chart when the simulated data jitters.
7. THE SYSTEM SHALL size the canvas for the device pixel ratio and redraw it on resize.
8. THE SYSTEM SHALL include a legend and a textual latest-values caption outside the canvas.
9. THE SYSTEM SHALL provide an accessible name and fallback text for the canvas.

### Requirement 6: Haunted Events Log

**User Story:** As a visitor, I want a rolling feed of spooky events, so that the page tells a story and feels active.

#### Acceptance Criteria

1. THE SYSTEM SHALL display a scrolling log titled "Haunted Events".
2. THE SYSTEM SHALL timestamp every entry with local time in hours, minutes, and seconds.
3. THE SYSTEM SHALL display the newest entry first.
4. THE SYSTEM SHALL keep at most 30 entries and discard the oldest entry beyond that limit.
5. THE SYSTEM SHALL include lines such as "Ghost CDN cache purged by a poltergeist", "Witch DB brewed a slow query", and "Zombie Queue rose from the dead".
6. THE SYSTEM SHALL append a new randomized event on a recurring timer of roughly 4 to 7 seconds.
7. THE SYSTEM SHALL auto-scroll the log to the newest entry.
8. THE SYSTEM SHALL mark warning-toned entries distinctly without relying on color alone.
9. THE SYSTEM SHALL announce new entries to assistive technology through a log role and a polite live region.

### Requirement 7: Trick-or-Treat Candy Counter

**User Story:** As a visitor, I want a playful candy counter that remembers my clicks, so that the page has a small interactive treat.

#### Acceptance Criteria

1. THE SYSTEM SHALL display a button labeled exactly "Trick or Treat!".
2. WHEN the button is activated, THE SYSTEM SHALL increment the candy count by one.
3. WHEN the button is activated, THE SYSTEM SHALL play a small CSS animation on the button and the counter.
4. THE SYSTEM SHALL keep the count in a JavaScript variable.
5. THE SYSTEM SHALL persist the count in `localStorage` under a stable key.
6. WHEN the page is refreshed, THE SYSTEM SHALL restore the stored count.
7. IF `localStorage` is unavailable or throws, THEN THE SYSTEM SHALL keep the in-memory count working and SHALL NOT throw an uncaught error.

### Requirement 8: Responsive and Accessible Layout

**User Story:** As a mobile visitor, I want the dashboard to fit my screen and remain usable, so that I can read and interact with it without zooming or horizontal scrolling.

#### Acceptance Criteria

1. WHEN the viewport is 390 pixels wide, THE SYSTEM SHALL render the server cards in a single column.
2. WHEN the viewport is 390 pixels wide, THE SYSTEM SHALL have no horizontal overflow.
3. WHEN the viewport is 1280 pixels wide, THE SYSTEM SHALL use a multi-column card grid and a two-column lower section.
4. THE SYSTEM SHALL provide visible keyboard focus styles for interactive elements.
5. THE SYSTEM SHALL respect `prefers-reduced-motion` by disabling or shortening decorative animation.
6. THE SYSTEM SHALL keep the header, chart, event log, and candy panel readable at mobile width.

### Requirement 9: Kiro Documentation and License

**User Story:** As a reviewer, I want product, technical, and spec documentation that matches the page, so that I can understand both the what and the why.

#### Acceptance Criteria

1. THE SYSTEM SHALL include `.kiro/steering/product.md`, `.kiro/steering/tech.md`, and `.kiro/steering/structure.md`.
2. THE SYSTEM SHALL include `.kiro/specs/halloween-dashboard/requirements.md`, `design.md`, and `tasks.md`.
3. THE SYSTEM SHALL keep the spec documents consistent with the implemented server names, statuses, timers, chart, event limit, and storage behavior.
4. THE SYSTEM SHALL mark every task in `tasks.md` as complete.
5. THE SYSTEM SHALL include an English `README.md` with what the project is, how to run it directly and with `python3 -m http.server`, the Kiroween 2026 Costume Contest note, and the tech stack.
6. THE SYSTEM SHALL include a `LICENSE` file with the full MIT License text and copyright 2026 Nobestirn Wilson.
7. ALL documentation and interface content SHALL be English and SHALL contain no Chinese characters.

### Requirement 10: Verification Evidence

**User Story:** As the submitting team, we want recorded proof that the page works, so that the entry is trustworthy.

#### Acceptance Criteria

1. THE SYSTEM SHALL be served from the project directory on port 8931 for verification.
2. THE SYSTEM SHALL produce `screenshot-desktop.png` at 1280x800 with a non-trivial file size.
3. THE SYSTEM SHALL produce `screenshot-mobile.png` at 390x844 with a non-trivial file size.
4. WHEN the page is loaded headlessly, THE SYSTEM SHALL dump a DOM containing all six server names, the chart canvas, the event log, and the candy counter.
5. WHEN the headless page console is inspected, THE SYSTEM SHALL show no uncaught page error, failed page resource load, or page-level error console message; known host-only container messages SHALL be preserved in a separate raw log so they are not confused with page errors.
6. THE SYSTEM SHALL leave no verification server running after checks complete.
