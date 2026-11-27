# Tech Stack

## Summary

| Layer | Choice |
| --- | --- |
| Markup | HTML5, one self-contained `index.html` |
| Styling | Plain CSS in a single `<style>` block |
| Behavior | Plain JavaScript in a single `<script>` block, no modules, no transpiler |
| Chart | Canvas 2D API, drawn by hand |
| Art | Inline SVG and CSS shapes; no image files |
| Persistence | `localStorage` for the candy count only |
| Build | None |
| Hosting | GitHub Pages, served as a static file |

## Constraints

- No external dependencies, libraries, fonts, images, or scripts.
- No `http` or `https` URL anywhere in `index.html`.
- No network calls of any kind; all data is simulated in the page.
- No emoji in the interface, documentation, or assets. All art is CSS or inline SVG.
- All content in every file is English. No Chinese characters.
- The page must render correctly with JavaScript enabled in current Chromium, Firefox, and Safari.
- The page must be a single column at 390 pixels wide with no horizontal overflow.

## HTML

- Semantic landmarks: `header`, `main`, `section`, `article`, `footer`.
- Six server cards are present in the initial HTML, not rendered only by JavaScript, so content remains visible if scripts fail.
- `lang="en"`, a descriptive `title`, meta description, viewport meta, and `color-scheme: dark`.
- Inline SVG uses no `xmlns` attribute, which is valid in HTML parsing and keeps the file free of URL strings.
- A one-pixel data-URI PNG favicon avoids a favicon network request without adding an external URL.

## CSS

- Custom properties define the palette, fonts, radii, and shadows.
- Layout uses CSS Grid and Flexbox, with breakpoints at 980, 820, 640, and 380 pixels.
- All illustrations are SVG markup or CSS gradients; no image files are referenced.
- Animations are decorative only and are disabled or shortened under `prefers-reduced-motion: reduce`.
- Font stack is system-only: Georgia for display, a system sans-serif for body, and a system monospace for numbers.

## JavaScript

- One IIFE in strict mode, with `var`-based ES5-compatible syntax for maximum browser tolerance.
- No frameworks, imports, or build step.
- Feature checks guard optional APIs: `ResizeObserver`, `matchMedia` is not required, and `localStorage` access is wrapped in `try`/`catch`.
- The simulation runs on `setInterval` at 2000 ms; the clock runs at 1000 ms; events arrive on a randomized 4200-7400 ms timeout.
- Canvas is sized for the device pixel ratio, capped at 2, and redrawn on resize through `requestAnimationFrame`.

## Persistence

- Key: `haunted-status-candy-count`.
- Value: a non-negative integer stored as a string.
- Read once on boot, written on every click.
- If storage is blocked, the counter still works for the session and a short note explains that local saving is unavailable.

## Hosting

The project is intended for GitHub Pages. Because it is a single static HTML file, no build command, workflow, or server configuration is required. Opening `index.html` directly also works, with the caveat that some browsers restrict `localStorage` on `file:` origins; the page handles that case without throwing.

## Verification Tooling

- `python3 -m http.server 8931` serves the project locally.
- Chromium headless captures 1280x800 and 390x844 screenshots.
- A headless `--dump-dom` run confirms the six server names, canvas, event log, and candy counter are present after JavaScript runs.
- A filtered stderr console log is checked for `Uncaught`, `Failed to load`, and `ERROR`. The raw capture is kept separately so known container-only Chromium D-Bus noise is not confused with page errors.

## Browser Support

Current evergreen browsers. The implementation avoids newer syntax that would need transpilation and does not rely on Canvas APIs beyond the widely supported 2D context.
