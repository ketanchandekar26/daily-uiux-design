# Day 046 — Invoice & Billing Receipt Studio

> **Daily UI/UX & Frontend Challenge — Day 046**  
> **Category:** Fintech / Billing  
> **Live Prototype:** [Launch Day 046 Studio](https://ketanchandekar26.github.io/daily-uiux-design/day-046-invoice/)

---

## 🎯 Design Challenge Overview

Financial documents require absolute **trust, precision, and zero ambiguity**. Whether an accounts payable team is auditing a B2B retainer or a developer is archiving a metered API receipt, cognitive friction around taxes, discounts, or settlement status erodes confidence immediately.

**Day 046** delivers a dual-surface **Invoice & Billing Receipt Studio**:
- **Interactive Workbench (Dark Obsidian Workspace)**: Live line-item ledger editor with per-item taxable toggles, `%` / fixed discount switching, multi-currency localization (`USD`, `EUR`, `INR`, `GBP`, `JPY`), and brand ink customization.
- **Crisp Paper & Digital Receipt Preview**: Instant layout toggling (`M` key or header switch) between a formal **A4 B2B Invoice** and a compact **Digital POS/API Receipt**, backed by `@media print` isolation for clean PDF export.
- **Instant Settlement Flow & Audit Trail**: Interactive payment authorization modal (`role="dialog"`) that reconciles the open balance, updates status stamps, logs a timestamped event, and supports `.TXT` / `.JSON` downloads.

---

## 🧠 UX Heuristics & Cognitive Psychology

### 1. Cognitive Precision & Tabular Alignment
- **Tabular Numerals (`font-variant-numeric: tabular-nums`)**: Every quantity, unit rate, line subtotal, tax, and balance uses fixed-width numeric glyphs so decimal columns align vertically like an accounting ledger and never jitter during live typing.
- **High-Contrast Document Metaphor (Figure-Ground)**: The workbench recedes into low-luminance `#060911` slate while the crisp `#ffffff` paper document creates unmistakable focal authority for auditing numbers.

### 2. Miller's Law & Progressive Disclosure
- **Chunked Editor Cards**: Rather than one overwhelming billing form, editing is grouped into four clean mental chunks: `Billing Metadata`, `Issuer & Recipient`, `Line Items`, and `Taxes & Adjustments`.
- **Scenario Presets**: Four one-click real-world templates (`SaaS Retainer`, `Design Sprint`, `Cloud Advisory Overdue`, `API Usage Receipt`) let reviewers inspect paid, partial-deposit, overdue, and receipt states in a single click.

### 3. Error Prevention & Financial Guardrails
- **Proportional Discount Tax Base**: Changing a discount proportionally scales the taxable subtotal only across taxable line items while excluding items flagged `Tax-Exempt`.
- **Non-Negative Numeric Clamping**: Inputs clamp quantities, rates, tax percentages, discounts, and credits at `0` so negative totals cannot occur accidentally.
- **XSS-Safe Rendering**: All editable metadata and line descriptions pass through `escapeHTML()` before rendering into the paper document or toast region.

### 4. Status Redundancy & Fitts's Law
- **WCAG 1.4.1 Semantic Pairing**: Invoice states (`Paid`, `Due`, `Overdue`, `Draft`) combine hue, stamped status label badges, relative due countdown copy, and icon cues.
- **Clear Primary Action Hierarchy**: When an unpaid balance exists, the single high-contrast `Pay Now` trigger sits directly above the document header, separated cleanly from secondary `.TXT`/`.JSON`/Copy utilities.

---

## ♿ WCAG 2.1 AA Compliance Checklist

- [x] **Skip Link & Semantic Landmarks**: Includes `Skip to Live Invoice Document`, plus `<header>`, `<main>`, `<section>`, `<article>`, and `<footer>` landmarks.
- [x] **Accessible Form Labeling**: Every workbench field binds explicitly via `<label for>` or descriptive dynamic `aria-label` on repeated line-item rows.
- [x] **Keyboard Shortcuts & Focus Management**:
  - `M` toggles between **Formal Invoice** and **Digital Receipt** layout modes (when not typing inside an input).
  - `P` triggers Print / Save PDF preview (`@media print` hides non-document chrome).
  - `Esc` closes the Payment Settlement modal and restores focus to the opener.
- [x] **Live Updates & State Feedback**: Paper ledger uses `aria-live="polite"` along with toast notifications for exports, copies, and settlements.
- [x] **Motion Sensitivity**: Respects `@media (prefers-reduced-motion: reduce)` across transitions and overdue pulse dots.

---

## 🛠️ Tech Stack & Architecture

- **Zero-Build Stack**: Pure HTML5, Tailwind CSS CDN, Lucide Icons CDN, Google Fonts (`Inter`, `JetBrains Mono`), `Intl.NumberFormat`, Client-Side `Blob` downloads, CSS `@media print`, and opt-in Web Audio API feedback.
- **Run Locally**: Open `day-046-invoice/index.html` in any modern browser.
