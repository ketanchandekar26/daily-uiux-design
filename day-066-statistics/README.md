# Day 066 — Statistics & Performance Telemetry Studio

An interactive **Observability & Statistics Workbench** featuring zero-dependency inline vector SVG charts, period-over-period baseline comparisons, keyboard-scrubbable time series points, response class breakdown bars, and sortable endpoint SLA tables.

> **Live Prototype:** [index.html](./index.html)

---

## 🎯 Design Objective & Data-Viz Problem Solved

Analytics dashboards frequently suffer from two UX failures:
1. **Unanchored Metrics**: Isolated numbers (`2.1M requests`, `66 ms`) lack historical context, failing to clarify whether throughput is accelerating or latency violates an SLA budget.
2. **Mouse-Only Chart Tooltips**: Floating hover tooltips disappear on touch screens and completely lock out keyboard and screen-reader users from reading individual series points.

This telemetry workbench anchors every KPI to **trend sparklines + deltas**, toggles a dashed **Prior Period Baseline (`P`)** directly on the chart, and replaces fragile hover-only popups with a persistent **Active Interval Scrubber** navigable by mouse, touch, or `ArrowLeft`/`ArrowRight` keys.

---

## 🧠 UX Heuristics & Data Visualization Principles

1. **Contextual Framing (Tufte Data-Ink Efficiency)**
   - Every KPI card combines the headline metric, period delta badge, micro-sparkline, and SLA threshold note within a balanced, low-noise grid.
2. **Dual Modality Chart Inspection**
   - Moving across chart nodes (`mousemove` / `click`) OR pressing `←` / `→` moves the vertical crosshair guide and updates `#scrub-bar` identically across desktop, mobile, and keyboard workflows.
3. **Comparison Polarity Semantics**
   - Delta badges flip polarity intelligently per metric type: rising throughput (`+12.4%`) displays positive Emerald styling, whereas falling latency (`-18.3%`) is evaluated favorably while latency spikes trigger Amber warnings.
4. **Actionable Drill-Down (`Segment` + `aria-sort`)**
   - Switching environment segments (`All`, `Web Edge`, `API Core`, `Workers`) scales series curves, HTTP breakdown proportions (mathematically summing to `100.00%`), and endpoint metrics uniformly.

---

## 📊 Frontend Architecture

- **Zero-Dependency SVG Chart Pipeline**:
  - Computes dynamic axis scaling (`Math.ceil((max * 1.15) / 10) * 10`), area `<linearGradient>` polygons, crisp series polylines, optional dashed prior-period comparison tracks, and `r="14"` enlarged pointer hit targets.
- **CSV Report Export**:
  - `downloadCsvReport()` generates valid CSV rows matching the selected horizon (`7d`, `30d`, `90d`) and segment via `Blob` download.

---

## ♿ WCAG 2.1 AA Compliance Checklist

- **Keyboard Navigation**:
  - `1–3` switch horizons (`7D`, `30D`, `90D`); `P` toggles Prior Period baseline; `←` / `→` scrub individual chart points.
- **Semantic Tables & Live States**:
  - Skip link (`#main-content`), sticky `<header>`, `<section>`, `<footer>` landmarks, explicit `aria-sort` states (`ascending`, `descending`, `none`) on sortable table headers, `role="tablist"` / `role="radiogroup"`, and `.tabular-nums` alignment across all KPIs, axes, and table columns.
- **Motion & Security**:
  - All dynamic route labels and metrics pass through `escapeHTML()`; `@media (prefers-reduced-motion: reduce)` collapses transitions and silences Web Audio cues.
