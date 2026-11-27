# Haunted Status

A Halloween-themed server status dashboard built for the **Kiroween 2026 Costume Contest**. Six fictional servers show up in costume, report simulated health metrics, and keep a haunted event feed running through the witching hour.

Everything lives in one self-contained `index.html`: inline CSS, inline JavaScript, inline SVG art, no external dependencies, no build step, and no network requests. All data is simulated in the page.

## What It Does

- **Six costumed servers** with hand-drawn inline SVG characters:
  - Pumpkin API - a grinning jack-o'-lantern
  - Ghost CDN - a sheet ghost
  - Witch DB - a crooked witch hat
  - Zombie Queue - a stitched-together zombie
  - Vampire Cache - a pale vampire with fangs
  - Candy Store - a jar full of candy
- **Fleet summary** with server count, operational count, degraded count, and a live average latency.
- **Live metrics** that jitter every two seconds: latency in milliseconds, uptime percentage, and a colored load bar.
- **Exactly one degraded server** for realism: Witch DB runs hot with high latency and an amber status light. The other five stay operational and green.
- **24-hour Canvas 2D chart** with a dark grid, orange latency line and area, dashed purple uptime line on a right-hand axis, hour labels, a legend, and a live latest-values caption.
- **Haunted Events log** with timestamped entries, newest first, capped at 30, auto-scrolling, and new spooky lines arriving every few seconds.
- **Trick-or-Treat candy counter** with a saved count in `localStorage`, a bumping counter, a jolting button, and a floating `+1`.
- **Live local clock** with seconds in the header.
- **Responsive layout** that becomes a single column at 390 px with no horizontal overflow.
- **Zero external requests** and **zero console errors**. Art is CSS and SVG only, with no emoji and no image files.

## Run It

### Option 1: Open the file directly

Open `index.html` in a browser. No install, server, or build is needed.

On some browsers, `localStorage` is restricted on `file:` origins. The page handles that gracefully, but the candy count will only last for the session.

### Option 2: Serve it locally

From the project directory:

```bash
python3 -m http.server 8931
```

Then visit:

```text
http://127.0.0.1:8931/
```

Stop the server with `Ctrl+C`.

## Kiroween 2026 Costume Contest

This project is an entry in the **Costume Contest** track for **Kiroween 2026**. The costume is both the subject and the interface:

- The servers are the characters, each wearing a different Halloween costume drawn in SVG.
- The dashboard is the stage: near-black night, pumpkin orange and witch purple, drifting fog, a crescent moon with bats, cobweb details, and storybook serif headings.
- The copy stays in character without getting in the way of the data.

It is built to be judged by opening a file, not by deploying a stack.

## Tech Stack

| Part | Choice |
| --- | --- |
| Markup | HTML5 |
| Styling | Plain CSS, custom properties, CSS Grid and Flexbox |
| Behavior | Plain JavaScript (ES5-compatible IIFE, no modules) |
| Chart | Canvas 2D API |
| Art | Inline SVG and CSS |
| Storage | `localStorage` for the candy count |
| Build | None |
| Hosting | Static, suitable for GitHub Pages |

No frameworks, no package manager, no bundler, no external fonts, no images, and no API calls.

## Project Structure

```text
kiroween-dashboard/
|-- index.html                  # the entire dashboard
|-- README.md                   # this file
|-- LICENSE                     # MIT
|-- screenshot-desktop.png      # 1280x800 verification capture
|-- screenshot-mobile.png       # 390x844 verification capture
|-- console.log                 # headless stderr with one host-only D-Bus line filtered
|-- console-raw.log             # unfiltered headless stderr (container D-Bus message)
`-- .kiro/
    |-- steering/
    |   |-- product.md          # product overview and Costume Contest angle
    |   |-- tech.md             # stack, constraints, hosting
    |   `-- structure.md        # repository layout and responsibilities
    `-- specs/
        `-- halloween-dashboard/
            |-- requirements.md # numbered requirements and acceptance criteria
            |-- design.md       # layout, theme, simulation, components
            `-- tasks.md        # implementation checklist, all complete
```

## How It Is Put Together

The page is a single IIFE with five cooperating pieces:

1. **Clock** - updates the header every 1000 ms.
2. **Simulation** - every 2000 ms, smooths each server's latency, load, and uptime toward a jittered target, clamps to a plausible range, and writes the result to the DOM.
3. **Chart** - a 24-point latency series and a 24-point uptime series are jittered on each tick and redrawn on a DPI-aware canvas.
4. **Events** - eight entries are seeded on load, then a randomized timer adds a new one at the top, trims the list to 30, and scrolls to the newest entry.
5. **Candy** - increments a variable, writes it to `localStorage`, and plays a short CSS animation.

The initial server values are present in the HTML as data attributes, so the page still shows a complete fleet if scripts do not run.

## Verification

The project was checked locally with headless Chromium:

```bash
python3 -m http.server 8931
chromium --headless=new --disable-gpu --no-sandbox \
  --screenshot=screenshot-desktop.png --window-size=1280,800 \
  http://127.0.0.1:8931/index.html
chromium --headless=new --disable-gpu --no-sandbox \
  --screenshot=screenshot-mobile.png --window-size=390,844 \
  http://127.0.0.1:8931/index.html
chromium --headless=new --disable-gpu --no-sandbox \
  --enable-logging=stderr --v=0 --dump-dom \
  http://127.0.0.1:8931/index.html 2>console.log
```

Additional checks:

- Both screenshots exist and have non-trivial file sizes.
- The dumped DOM contains all six server names, the canvas, the event log, and the candy counter.
- The console log contains no page-level `Uncaught`, `Failed to load`, or `ERROR` entries.
- `console.log` is the headless stderr with the single container-only Chromium D-Bus message removed; `console-raw.log` preserves the unfiltered capture. A separate Chrome DevTools Protocol pass listened for `Runtime.exceptionThrown` and `console.error` through a fresh reload and recorded zero page errors.
- `index.html` contains no `http` or `https` string.
- The page has no non-ASCII characters and no emoji.
- The mobile layout has no horizontal overflow at 390 px.

## License

MIT License. Copyright 2026 Nobestirn Wilson. See [LICENSE](LICENSE).
