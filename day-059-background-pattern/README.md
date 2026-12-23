# Day 059 — Background Pattern & Generative Canvas Studio

An interactive **Background Pattern & Generative Canvas Workbench** engineered to design mathematically seamless SVG repeating tiles, stress-test foreground UI legibility via real-time figure-ground contrast calculations, and export clean CSS `data:image/svg+xml` backgrounds or raw vector `.svg` tiles with zero external HTTP requests.

> **Live Prototype:** [index.html](./index.html)

---

## 🎯 Design Objective & UX Problem Solved

Decorative background textures frequently fail in production interfaces because designers sample patterns in isolation without evaluating them beneath real typography, translucent cards, or light/dark surface tokens. High-opacity patterns create visual vibration, compete with headings, and reduce reading speed.

This workbench bridges **generative visual craft** and **accessibility telemetry** by placing a live UI legibility specimen directly over the generated repeating pattern canvas—measuring effective worst-case contrast and signaling when ink opacity crosses subtle ground hygiene thresholds (`> 18%`).

---

## 🧠 UX Heuristics & Cognitive Psychology Principles

1. **Gestalt Figure–Ground Separation**
   - Foreground surfaces (`#specimen-card`) sit at elevated translucent contrast with subtle backdrop blur and border crispness so users instantaneously perceive the card as **figure** and the tessellated grid as **ground**.
   - An interactive **Vignette Mask (`M`)** applies a matching radial edge fade toward canvas boundaries, reducing peripheral visual clutter around focal content.
2. **Hick's Law & Progressive Disclosure**
   - Rather than overwhelming users with raw SVG coordinate inputs, controls are structured into 3 progressive visual clusters: **1. Tile Geometry (6 presets)**, **2. Scale & Restraint (sliders + seed)**, and **3. Ink & Surface Ground**.
3. **Miller's Law (Chunked Choice Architecture)**
   - Presets are intentionally constrained to **6 distinct geometric primitives**, **7 curated ink swatches**, and **3 calibrated ground surfaces** (`Obsidian`, `Midnight`, `Crisp Light`) paired with live thumbnail previews.
4. **Fitts's Law & Direct Manipulation**
   - Frequently triggered studio actions (`Randomize (R)`, `Page Backdrop (F)`, `Copy Code (C)`, `Download .SVG`) are anchored cleanly in the top sticky header and export toolbar for rapid pointer and keyboard access.
5. **Visual Noise Hygiene Feedback**
   - Real-time status indicators classify ink opacity into three ergonomic zones:
     - `5%–18%` → **Optimal / Subtle Ground** (recommended for production UI surfaces)
     - `19%–28%` → **Elevated Ink** (use cautiously behind low-density hero sections)
     - `> 28%` → **High Noise** (risks competing with body copy and thin icons)

---

## 📐 Seamless Vector & Frontend Architecture

- **Edge-Periodic SVG Geometry (`0..W`, `0..H`)**:
  - **Architectural Dot**: Center primary dot paired with periodic corner micro-nodes wrapped symmetrically across tile boundaries.
  - **Blueprint Grid**: Orthogonal hairline coordinates (`M s 0 L 0 0 0 s`) with optional dashed subdivision grid lines and vertex nodes.
  - **Isometric Cube**: Uses an exact axonometric `1 : 1.732` (`sqrt(3)`) bounding-box ratio so 30° diagonal strokes tile seamlessly across both horizontal and vertical seams.
  - **Diagonal Hatch**: Extends stroke endpoints slightly past `[0, s]` (`-2..s+2`) at `45°` along $x + y = s$, $x + y = 0$, and $x + y = 2s$ to prevent rounded/butt cap clipping at tile borders.
  - **Topographic Wave**: Smooth quadratic/symmetric harmonic splines anchored at midpoint height with matching `x=0` and `x=s` tangents.
  - **Circuit Plus**: Centered fiducial crosses plus periodic corner quarter-crosses that recombine cleanly across adjacent tile repeats.
- **Zero-HTTP UTF-8 Data-URI Encoding**:
  - Converts generated SVG markup into minimal percent-encoded CSS (`url("data:image/svg+xml,...")`), avoiding Base64's ~33% size inflation while keeping tile sizes cleanly inspectable in bytes.
- **Worst-Case Alpha-Blended Contrast Engine**:
  - Computes real WCAG 2.1 relative luminance and calculates the contrast ratio of primary specimen text against both pure ground color and alpha-blended ink intersections (`blendColors(groundHex, inkHex, alpha)`).
- **Zero-Dependency Stack**:
  - Pure HTML5, Tailwind CSS CDN, Lucide Icons CDN, and encapsulated Vanilla ES6 (`escapeHTML()`, procedural Web Audio tactile clicks, `Blob` `.svg` download, clipboard fallback).

---

## ♿ WCAG 2.1 AA Accessibility Checklist

- **Skip Navigation & Landmarks**: Includes `#main-content` skip link, sticky `<header>`, `<aside aria-label="Pattern configuration controls">`, `<section aria-label="Live pattern canvas and code export">`, and `<footer>`.
- **Keyboard Operability**:
  - `1`–`6`: Switch tile geometry presets
  - `R`: Generate contrast-safe random seed
  - `F`: Toggle full-page pattern backdrop behind the workbench shell
  - `S`: Toggle cyan tile-seam boundary overlay
  - `M`: Toggle radial vignette focal mask
  - `C`: Copy active export snippet (`CSS Data-URI`, `Tileable SVG`, or `CSS Tokens`)
- **ARIA Semantics & Live Regions**:
  - Explicit `role="radiogroup"` / `role="radio"` with `aria-checked`, `role="tablist"` / `role="tab"` with `aria-selected`, toggle buttons with `aria-pressed`, associated `<label for="...">` sliders, and an `aria-live="polite"` screen-reader announcer (`#sr-announcer`).
- **Reduced Motion Compliance**:
  - CSS `@media (prefers-reduced-motion: reduce)` collapses transitions and JavaScript guards suppress Web Audio chimes when reduced motion is enabled.
- **Numeric Stability**:
  - Applied `.tabular-nums` on dynamic pixel dimensions, opacity percentages, WCAG ratios, and byte readouts to prevent layout jitter during slider adjustments.
