# Day 045 — Info Card & Interactive Bento Matrix Studio

> **Daily UI/UX & Frontend Challenge — Day 045**  
> **Category:** UI Systems / Modular Cards  
> **Live Prototype:** [Launch Day 045 Studio](https://ketanchandekar26.github.io/daily-uiux-design/day-045-info-card/)

---

## 🎯 Design Challenge Overview

Modern SaaS dashboards, developer consoles, and editorial products rely heavily on **Info Cards** to communicate heterogeneous metrics, technical specs, credentials, cost allocations, and service advisories simultaneously without inducing cognitive overload.

**Day 045** showcases six modular info card archetypes inside a responsive **Bento Matrix Studio**, paired with:
- **Live Design Token Controls** (Accent Palette, Density, Corner Radius, Surface Style, and 3D Tilt Physics)
- **X-Ray Anatomy Mode** (`X` key or header toggle) projecting UX structural zones directly over every card
- **Slide-Over Card Inspector & Code Exporter** generating clean Tailwind HTML matching the active studio tokens

---

## 🧠 UX Heuristics & Cognitive Psychology

### 1. Gestalt Principles (Figure-Ground, Proximity & Similarity)
- **Figure-Ground Separation**: Translucent elevated cards (`rgba(15, 23, 42, 0.68)` + `1px` border) float cleanly over a low-luminance `#060911` canvas grid.
- **Proximity**: Tight internal component spacing (`12px–20px` controlled dynamically via `--card-gap`) binds titles, subtitles, and metric groups, while outer Bento grid gutters clearly separate unrelated card contexts.
- **Similarity**: Cost allocation bars in the Infrastructure Spend Card synchronize color encoding with the breakdown legend chips below them for immediate visual parsing.

### 2. Miller's Law & Progressive Disclosure
- **4-Zone Card Anatomy**: Every card restricts top-level visual structure to four predictable zones:
  1. **Zone 1 — Context Header**: Icon badge, category tag, crisp heading, and pin affordance.
  2. **Zone 2 — Primary Signal / Control**: Region switcher, spec tab bar, masked credential box, spend headline, or status badge.
  3. **Zone 3 — Supporting Chunk**: 4-item KPI grid + SVG sparkline, key-value matrix, scoped chip list, stacked bar, or reverse-chronological timeline.
  4. **Zone 4 — Action Footer**: Consistent `Inspect & Code` secondary trigger paired with one primary task CTA.
- **Tab Chunking**: Hardware specifications are partitioned into three 4-row views (`Overview`, `Thermal`, `Ports`) rather than dumping a 12-row scroll wall.
- **On-Demand Code Inspection**: Technical heuristics and live Tailwind snippets open inside a slide-over `role="dialog"` drawer so primary scannability stays effortless.

### 3. Hick's Law & Fitts's Law
- **Bounded Choices**: Category tabs filter across five focused buckets, and every card action footer exposes exactly one high-contrast primary action.
- **Reliable Target Geometry**: Segmented toggles, swatches, and footer buttons preserve comfortable target padding and spacing across mobile and desktop viewports.

### 4. Error Prevention & Semantic Safety
- **Credential Masking**: Production API keys remain masked (`••••`) by default behind an explicit `aria-pressed` eye toggle.
- **Status Redundancy (WCAG 1.4.1)**: Incident advisory states pair semantic hues (`emerald` / `amber`) with explicit status text and iconography rather than relying on color alone.

---

## 🎨 Design Tokens & Architecture

The studio drives styling through reactive CSS custom properties updated via Vanilla ES6:

| Token | Controlled Dimension | Supported Presets |
| :--- | :--- | :--- |
| `--accent`, `--accent-soft`, `--accent-border` | Brand & interactive focus highlights | Indigo, Emerald, Amber, Rose, Cyan |
| `--card-pad`, `--card-gap` | Spatial density rhythm | Compact (`16px`/`12px`), Balanced (`22px`/`16px`), Spacious (`28px`/`20px`) |
| `--card-radius` | Geometric personality | Sharp (`8px`), Rounded (`18px`), Pillowy (`26px`) |
| `--card-bg`, `--card-border`, `--card-blur` | Elevation & material physics | Glass (translucent blur), Solid (matte slate), Outline (wireframe) |

---

## ♿ WCAG 2.1 AA Compliance Checklist

- [x] **Skip Link & Landmarks**: Includes `Skip to Info Card Matrix` link and semantic `<header>`, `<main>`, `<section>`, `<article>`, `<aside>`, and `<footer>` structure.
- [x] **Keyboard Shortcuts & Focus Management**:
  - `/` focuses the live card filter input.
  - `X` toggles X-Ray UX Anatomy overlay globally.
  - `Esc` closes the Slide-Over Inspector Drawer and restores focus to the triggering element.
- [x] **Dynamic ARIA State Synchronization**: `aria-selected` on category/spec tabs, `aria-pressed` on toggle buttons and swatches, `aria-checked` on the 3D tilt switch, and `aria-live="polite"` notifications for clipboard and status actions.
- [x] **Motion Sensitivity Guard**: Pointer-driven 3D tilt and pulse indicators respect `@media (prefers-reduced-motion: reduce)`.
- [x] **High Contrast Typography**: High-legibility slate-on-obsidian contrast (`>= 7:1` for primary headings and tabular monospace metrics).

---

## 🛠️ Tech Stack & Running Locally

- **Zero-Build Frontend**: Pure HTML5, Tailwind CSS CDN, Lucide Icons CDN, Google Fonts (`Inter`, `JetBrains Mono`), and Vanilla ES6.
- **Run Locally**: Open `day-045-info-card/index.html` directly in any modern browser or serve via any static HTTP server.
