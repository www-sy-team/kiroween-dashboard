# Product Overview

Haunted Status is a single-page, Halloween-themed server status dashboard built for the Kiroween 2026 Costume Contest. It presents six fictional servers as costumed characters and renders a live, simulated view of their health, latency, uptime, and load.

The product is a demo, not a monitoring tool. Every value on the page is generated in the browser; the page makes no network calls and reads no real infrastructure.

## The Idea

Server dashboards are usually beige rectangles full of numbers. Haunted Status keeps the useful shape of an operations dashboard - status lights, latency, uptime, load, a trend chart, an event feed - and dresses every part of it for Halloween. The result should still be readable at a glance, even while it is being playful.

## Target Users

- Kiroween 2026 judges and attendees evaluating Costume Contest entries.
- Developers who enjoy themed UI work and self-contained demos.
- Hackathon visitors who want to open one file and see a finished page.
- Anyone reviewing the repo who needs to understand the implementation quickly.

## Costume Contest Angle

The contest asks for a project in costume. Haunted Status treats the servers themselves as the costume:

- Six named servers each wear a different inline SVG costume: pumpkin, ghost, witch hat, zombie, vampire, and candy jar.
- The interface wears a matching costume: near-black background, pumpkin orange and witch purple accents, drifting fog, a crescent-and-bats sigil, cobweb corner details, and a serif display face.
- The copy stays in character: "The Costumed Fleet", "Local time in the crypt", "Haunted Events", and "Sugar rush protocol".
- The costume never costs usability. Body text stays high contrast, status is labeled in words as well as color, and the page works at mobile width.

## Product Goals

1. Show six servers in a single responsive grid with clear status, latency, uptime, and load.
2. Make the page feel alive through a two-second simulation tick and a live clock.
3. Tell a small story through a rolling event log and a persistent candy counter.
4. Remain a zero-dependency, zero-build, zero-network static page.
5. Stay readable and fully functional at 390 pixels wide.

## Non-Goals

- Real monitoring, alerting, or authentication.
- A backend, database, or API integration.
- User accounts or cross-device persistence.
- Framework, bundler, package manager, or external asset pipeline.
- Emoji-based art; all illustration is CSS or inline SVG so it renders on machines without emoji fonts.

## Success Signals

- All six cards render with distinct costume art and correct statuses.
- Exactly one of the six servers is degraded.
- The clock ticks every second and metrics update every two seconds without a console error.
- The chart, event log, and candy counter all work after a hard refresh.
- The layout is a single column at 390 pixels wide with no horizontal scrolling.
- The HTML file contains no http or https URL and makes no external request.
- A reviewer can read the steering files and specs and find them consistent with the shipped page.
