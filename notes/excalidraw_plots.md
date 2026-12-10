# Excalidraw Diagrams & Plots for Blog Posts

This repo deploys `site/` verbatim to GitHub Pages (`.github/workflows/deploy.yml`). Keep agent notes, build scripts, and scratch installs **outside `site/`** so nothing internal gets published.

## 1. Visual & Editorial Rules (Anti-Slop Checklist)

- **One block diagram per concept:** Never stack a loop diagram and a pipeline diagram back-to-back, and never repeat box labels word-for-word in the adjacent paragraph or `<figcaption>`. Let the diagram show topology/flow; let the prose explain *why*.
- **No card-grid slop:** Omit in-image suptitles/subtitles (`<figcaption>` already does that), drop shadows, and per-box boilerplate (e.g., repeating `3 seeds × 120g` or `30,720 games/seed` inside every branch). Factor shared qualifiers once into a container header or bracket.
- **Cut redundant charts:** Do not add a bar chart right under an HTML table showing the exact same values unless it introduces a new comparison.
- **Fit the `80ch` (~672px) column:** Avoid `>2.3:1` panoramic banners where text shrinks on desktop/mobile; target ~`1.4:1`–`2.2:1` aspect ratios.
- **Consistent palette & canvas:** Use `#FAF9F6` backgrounds (blends with `--body-bg-color: #fafaf9` in `site/styles/latex.css`) and lock one semantic color key across all figures in a post.
- **Dark-mode parity:** For posts whose figures are `#FAF9F6` Excalidraw diagrams/charts (not photos or dark UI screenshots), add a scoped `<style>` in that post's `<head>`:
  ```html
  <style>
    html.latex-dark .post-body img {
      filter: invert(0.94) hue-rotate(180deg);
    }
  </style>
  ```
  This converts the `#FAF9F6` paper into Excalidraw's dark canvas while preserving red/blue/orange/teal/purple hue polarity.
- **Asset hygiene:** Keep only active `.png`s (plus editable `.excalidraw` sources where helpful) under `site/assets/<slug>/`. Do not leave unused `.svg` duplicates sitting next to `.png`s.

---

## 2. Generating Authentic Excalidraw Figures

Do **not** use Matplotlib `plt.xkcd()` (bad fallback fonts on Linux and no real hatching). Instead:
- **Block diagrams** use real `@excalidraw/excalidraw` (`convertToExcalidrawElements` + `exportToSvg`).
- **Data charts** compute exact series in Python (`numpy`/`pandas` → JSON) and render SVGs in headless Chrome using **Rough.js** (`roughjs/bundled/rough.js`, the engine Excalidraw uses) + Excalidraw's bundled `Virgil-Regular.woff2` (labels) and `CascadiaCode-Regular.woff2` (dense numeric tables/grids).

### One-time scratch toolchain (outside repo)
Install into `/tmp/excal-tools` (never commit `node_modules/`):
```bash
mkdir -p /tmp/excal-tools && cd /tmp/excal-tools
npm init -y
npm install --no-audit --no-fund roughjs @excalidraw/excalidraw esbuild react react-dom
```
Run headless Chrome via Playwright (`google-chrome` at `/usr/bin/google-chrome`, `--no-sandbox`) with `deviceScaleFactor: 2` to capture crisp 2× Retina PNGs from `<svg>` elements.

### A. Block diagrams (`@excalidraw/excalidraw`)
1. Bundle a tiny helper (`bundle_entry.js`) with `esbuild`:
   ```js
   import { convertToExcalidrawElements, exportToSvg } from "@excalidraw/excalidraw";
   window.renderExcalidraw = async (skeletons) => {
     const elements = convertToExcalidrawElements(skeletons);
     const svg = await exportToSvg({
       elements,
       appState: { exportBackground: true, viewBackgroundColor: "#faf9f6", exportWithDarkMode: false },
       files: null,
       exportPadding: 24,
     });
     return {
       svgText: new XMLSerializer().serializeToString(svg),
       excalidrawJson: JSON.stringify({
         type: "excalidraw", version: 2, source: "blog",
         elements, appState: { viewBackgroundColor: "#faf9f6", gridSize: null }, files: {},
       }, null, 2),
     };
   };
   ```
2. Build with:
   ```bash
   ./node_modules/.bin/esbuild bundle_entry.js --bundle --format=iife --outfile=excal_helper.js \
     --define:process.env.NODE_ENV='"production"' --loader:.woff2=dataurl --loader:.css=text
   ```
3. Use `convertToExcalidrawElements` skeletons with:
   - `fontFamily: 1` (`Virgil-Regular.woff2` loaded via `@font-face`), `roughness: 1.15`, `roundness: { type: 3 }`.
   - `fillStyle: "hachure"` on pastel semantic tints (or `strokeStyle: "dashed"`, `backgroundColor: "transparent"` on grouping containers).
   - Bound arrows (`start: { id }`, `end: { id }`, `roundness: { type: 2 }` for curved return edges).
   - Save both the 2× PNG screenshot and `.excalidraw` JSON.

### B. Data plots (`Rough.js` + exact JSON data)
1. **Extract data first** from source experiments/CSVs using Python (e.g. `darwins-chess/tools/plot_blog.py --dump-json data.json`). Watch for JS `Math.round(x.5)` half-up vs Python `f"{x.5:.0f}"` half-to-even rounding when matching HTML tables.
2. **Excalidraw palette:**
   - Canvas `#faf9f6`, ink `#1e1e1e`, muted text `#495057`, subtle `#868e96`, gridlines `#e9ecef`.
   - Accent pairs `{ stroke, fill }`: orange `(#e8590c, #ffd8a8)`, blue `(#1971c2, #a5d8ff)`, teal `(#099268, #96f2d7)`, violet `(#7048e8, #d0bfff)`, red `(#e03131, #ffc9c9)`, charcoal `(#495057, #ced4da)`.
3. **Rough.js styling defaults:**
   - **Bars / legend boxes:** `rc.rectangle(x, y, w, h, { fillStyle: "hachure", hachureAngle: -41, hachureGap: 6.5, fillWeight: 1.4, roughness: 1.0, strokeWidth: 1.8 })`. Use `fillStyle: "cross-hatch"` + `strokeLineDash: [6, 4]` for projections.
   - **Axes & error bars:** `rc.line(...)` (`roughness: 0.65–0.9`, gridlines `0.35`).
   - **Curves & bands:** Translucent SVG `<polygon>` for `mean ± SD`, then `rc.linearPath(pts, { roughness: 0.35–0.5, strokeWidth: 2.3 })` so sketchy lines never distort data accuracy.
   - **Markers:** `rc.circle(cx, cy, d, { fillStyle: "solid", roughness: 0.8–0.95 })`.
   - **Text halos:** Always use kebab-case SVG `"paint-order": "stroke"` (never camelCase `paintOrder`, or Chrome strokes over the fill and blanks out the text) with `stroke: "#faf9f6"`, `"stroke-width": 3.5–5`, `"stroke-linejoin": "round"`.
   - **Dense heatmaps (like 8×8 PSTs):** Render colored `<rect>` cells with crisp `CascadiaCode` values, wrapped in a sketchy `rc.rectangle(..., { fill: "none", roughness: 0.75 })` border.

---

## 3. Verification Before Shipping a Post

1. Visually inspect **every generated PNG** for label collisions, legend/errorbar overlap, or clipped text.
2. Serve `site/` locally over HTTP and verify in Playwright:
   - Every `<img>` reports `complete && naturalWidth > 0`.
   - `document.documentElement.scrollWidth <= window.innerWidth` at desktop (`1100px`) and mobile (`390px`).
   - Toggle `[data-theme-toggle]` and inspect both `latex-light` and `latex-dark` screenshots.
3. Keep `site/blogs/index.html` and the post's `blog.md` (if present) synced with the live asset paths.
