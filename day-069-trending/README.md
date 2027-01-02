# Day 069 — Trending & Momentum Pulse Studio

A velocity-aware **Discovery & Trending Analytics Workbench** highlighting why topics surge—combining multi-horizon re-ranking (`6h Breakout`, `24h Momentum`, `7d Sustained`), directional rank movement badges, inline SVG acceleration sparklines, catalyst signal breakdowns, and curated digest export.

> **Live Prototype:** [index.html](./index.html)

---

## 🎯 Design Objective & Discovery UX Problem Solved

Most "Trending" feeds suffer from **cumulative popularity inertia** and **black-box opacity**:
- Sorting strictly by lifetime likes locks older mega-threads at `#1` for weeks, burying fast-rising breakouts.
- Displaying a bare headline with `"🔥 Trending"` gives engineers no evidence of whether the surge comes from an actual spec release, a GitHub repo spike, or transient noise.

This workbench surfaces **acceleration velocity** alongside **transparent catalyst attribution**:
- Switching horizons (`6h`, `24h`, `7d` via `1–3`) dynamically shifts composite momentum scores and reveals exact positional movement vs the 7-day baseline (`▲ +3`, `▼ -1`, `• Steady`).
- Selecting any card opens a **Why It Is Trending** breakdown across `Discussion Velocity`, `Repo / Kit Commits`, `Design Community Shares`, and `Spec & Article Citations` paired with 2–3 concise **Practitioner Takeaways**.

---

## 🧠 UX Heuristics & Cognitive Psychology Principles

1. **Explainable Ranking (Algorithmic Trust)**
   - Exposing catalyst tags (`Spec Baseline`, `Release Drop`, `Architecture Paper`, `Viral Guide`) and multi-channel bars builds reader confidence in *why* an item ranks `#1`.
2. **Focus-Safe Live Telemetry (`L`)**
   - When `Live Pulse` runs, live mention counts update targeted `[data-mentions-id]` text nodes directly in place rather than rebuilding `#trend-feed.innerHTML`, preserving active keyboard focus and scroll position cleanly.
3. **Scannable Sparklines & Tag Filtering**
   - Micro SVG polylines reveal shape-of-growth (hockey-stick breakout vs steady climb) at a glance, while clickable `#tags` jump search straight to related items.
4. **Curation Over Endless Scrolling (`Saved Digest Queue`)**
   - Readers bookmark promising signals into a **Saved Digest** and export formatted Markdown (`C` clipboard or `.md` `Blob` download) cleanly.

---

## 🏗️ Frontend Architecture

- **Horizon & Baseline Delta Scorer**:
  - `getRankedTopics()` recalculates horizon scores, boosts, and rank deltas (`baseline7dRank - rank`) cleanly while honoring `/` search and category chip filters.
- **Zero-Dependency Stack**:
  - Standalone HTML5, Tailwind CSS CDN, Lucide Icons CDN, Vanilla ES6, procedural Web Audio feedback, and `escapeHTML()` sanitization.

---

## ♿ WCAG 2.1 AA Compliance Checklist

- **Motion-First Defaults & Live Stream Control**:
  - Automatically pauses `liveStream` initial state and disables `animate-pulse` when `@media (prefers-reduced-motion: reduce)` matches, with manual `L` toggle support.
- **Keyboard & Focus Discipline**:
  - `1–3` switch horizons; `/` focuses `#search-topics`; `L` toggles live pulse; `C` copies Markdown digest; `R` resets filters; `Escape` exits active search focus.
- **Semantic Landmarks & Number Stability**:
  - Skip link (`#main-content`), sticky `<header>`, `<section>`, `<aside>`, `<footer>`, `role="tablist"` / `aria-selected`, `aria-pressed`, `aria-live="polite"` notifications, and `.tabular-nums`.
