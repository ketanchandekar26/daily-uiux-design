# Day 058 — Shopping Cart & Side-Drawer Bag Studio

> **Daily UI/UX & Frontend Challenge — Day 058**  
> **Category:** E-Commerce / Conversion  
> **Live Prototype:** [Launch Day 058 Studio](https://ketanchandekar26.github.io/daily-uiux-design/day-058-shopping-cart/)

---

## 🎯 Design Challenge Overview

Friction, hidden shipping charges, and unforgiving remove buttons cause major checkout abandonment in online commerce. **Day 058** demonstrates trustworthy, low-friction bag management across two synchronized surfaces:
- **Hardware Catalog & Instant Finish Swatches**: Choose item finishes (`Obsidian`, `Silver`, `Crimson`, `Charcoal`, `Forest`) right inside product cards and add to bag without full-page reloads.
- **Synchronized Persistent Ledger & Slide-Over Bag Drawer (`B`)**: Inspect both an embedded sticky desktop ledger and an express slide-over `role="dialog"` drawer sharing one reactive source of truth.
- **Free Express Shipping Threshold Progress**: Live `$180.00` goal meter calculates exact remaining dollar targets or celebrates unlocked free shipping automatically (`KIT20` 20% discount or `FREESHIP`).
- **Save for Later & Undoable Removal**: Moving items out of the cart cleanly preserves them inside a *Saved for Later* recovery tray, while quantity `1 -> 0` decrements or removes present a live `Undo` toast.

---

## 🧠 UX Heuristics & Conversion Psychology

### 1. Upfront Pricing & Goal-Gradient Motivation
- **Threshold Clarity**: Displaying exact dollar distance (*"Add $4.00 more to unlock Free Shipping"*) paired with a visual meter motivates thoughtful basket additions while showing taxes (`8%`) and shipping fees transparently up front.

### 2. Error Tolerance & Decision Recovery (Nielsen #3 & #5)
- **Undo Removal + Save for Later**: Accidental zero-quantity clicks or deletions recover effortlessly via an inline `Undo` button toast (`3.2s`) or one-click *Save for Later* persistence.

### 3. Shared Component Rendering Discipline
- **Single Reactive Source**: Both the persistent `#cart-panel` and slide-over `#bag-drawer-body` delegate to unified `renderShippingMeterHTML()`, `renderCartItemsHTML()`, `renderTotalsHTML()`, and `handleCartClick()` helpers so quantities and promos never drift out of sync.

---

## ♿ WCAG 2.1 AA Compliance Checklist

- [x] **Skip Link & Semantic Structure**: `Skip to Shopping Cart`, `<header>`, `<main>`, `<section>`, `<aside>`, `<article>`, and `<footer>` landmarks.
- [x] **Accessible Dialog & Keyboard Shortcuts**:
  - `B` toggles the Slide-Over Bag Drawer.
  - `Esc` closes the drawer and restores focus cleanly to the opener.
- [x] **Explicit Quantity & Alert Semantics**: Steppers carry `aria-label="Decrease quantity"` / `"Increase quantity"`, totals align via `tabular-nums`, and promo code validation errors announce cleanly via `role="alert"`.

---

## 🛠️ Tech Stack & Running Locally

- **Zero-Dependency Stack**: HTML5, Tailwind CSS CDN, Lucide Icons CDN, Google Fonts (`Inter`, `JetBrains Mono`), Vanilla ES6, and opt-in Web Audio cues.
- **Run Locally**: Open `day-058-shopping-cart/index.html` in any modern browser.
