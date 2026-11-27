# Repository Structure

## Layout

```
kiroween-dashboard/
|-- index.html
|-- README.md
|-- LICENSE
|-- screenshot-desktop.png
|-- screenshot-mobile.png
|-- console.log
|-- console-raw.log
`-- .kiro/
    |-- steering/
    |   |-- product.md
    |   |-- tech.md
    |   `-- structure.md
    `-- specs/
        `-- halloween-dashboard/
            |-- requirements.md
            |-- design.md
            `-- tasks.md
```

## Responsibilities

### `index.html`

The entire product. It contains:

- all page markup, including the six server cards and six inline SVG costumes;
- the complete design system, layout, responsive rules, and animations in one `<style>` block;
- the clock, simulation loop, Canvas 2D chart renderer, haunted event log, and candy counter in one `<script>` block.

There is intentionally no `styles/`, `scripts/`, or `assets/` directory. Keeping one file makes the project trivially portable and proves that the page is self-contained.

### `README.md`

The public entry point: what the project is, its feature list, how to run it locally, the Kiroween 2026 Costume Contest context, the tech stack, repository layout, and a short verification summary.

### `LICENSE`

The full MIT License text, copyright 2026 Nobestirn Wilson.

### `.kiro/steering/`

Persistent project guidance that would apply to any future work on the repo.

- `product.md`: the product idea, audience, Costume Contest angle, goals, and non-goals.
- `tech.md`: the stack, constraints, hosting model, and verification tooling.
- `structure.md`: this file, describing the layout and responsibilities.

### `.kiro/specs/halloween-dashboard/`

The feature specification for the dashboard.

- `requirements.md`: numbered requirements with acceptance criteria in Kiro format.
- `design.md`: the layout, visual system, data model, simulation rules, components, and accessibility approach.
- `tasks.md`: the implementation checklist, with every task marked complete.

### Verification Artifacts

- `screenshot-desktop.png`: 1280x800 headless Chromium capture.
- `screenshot-mobile.png`: 390x844 headless Chromium capture.
- `console.log`: stderr from the headless DOM dump with the single container-only Chromium D-Bus line filtered out, so the file can be grepped for page errors.
- `console-raw.log`: the unfiltered stderr capture, including that host-level D-Bus message.

These are evidence files, not build inputs. They can be deleted without affecting the page.

## Conventions

- Everything user-facing is English and ASCII-safe.
- No file may add an external dependency or remote URL.
- Art is CSS or inline SVG, never emoji or bitmap costume assets.
- The six server identifiers are stable across markup, JavaScript, specs, and docs: `pumpkin`, `ghost`, `witch`, `zombie`, `vampire`, `candy`.
- The one degraded server is always Witch DB; the other five are operational.
- Any change to behavior must be reflected in the README and the spec files in the same change.
