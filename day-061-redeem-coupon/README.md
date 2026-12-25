# Day 061 — Redeem Coupon & Promo Code Studio

An e-commerce **Coupon Redemption & Offer Stacking Studio** engineered to eliminate promo-hunting checkout abandonment through in-context offer discovery, transparent rule diagnostics, real-time threshold progress indicators, and automated savings optimization.

> **Live Prototype:** [index.html](./index.html)

---

## 🎯 Design Objective & Conversion Problem Solved

Unassisted promo code boxes notoriously trigger checkout abandonment: shoppers leave the page to search external coupon aggregators, hit cryptic `"Invalid code"` messages, or miss stackable perks like free shipping.

This prototype transforms coupon redemption into an **assisted, zero-guesswork financial flow**:
1. Exposes eligible and near-threshold offers directly in an **Offer Vault** (`All`, `Unlocked`, `Needs Spend`).
2. Replaces generic error banners with **diagnostic recovery messages** (e.g., exact minimum-spend shortfall with a 1-click **Top Up Bag** helper, missing category explanations, or one-click replacement suggestions for expired codes).
3. Continuously evaluates valid combinations and surfaces a **Smart Savings Optimizer** (`B`) showing extra savings available if the shopper upgrades their active promo stack.

---

## 🧠 UX Heuristics & Cognitive Psychology Principles

1. **Recognition Over Recall (Nielsen Heuristic #6)**
   - Users do not need to memorize codes; perforated Offer Vault cards surface verified codes (`WELCOME10`, `PRO25`, `DEV50`, `FREESHIP`, plus the `LEGACY15` expired edge-case test) with one-click `Copy` and `Apply` controls.
2. **Goal-Gradient Effect (Threshold Progress Bars)**
   - Locked minimum-spend offers visualize progress (`91% · $24.00 away from $280.00 threshold`), motivating small cart top-ups rather than frustration.
3. **Constructive Error Prevention & Recovery (Heuristic #9)**
   - Reducing cart quantities automatically re-evaluates eligibility (`pruneIneligibleApplied()`) and clearly explains why an active promo detached instead of silently failing at payment submission.
4. **Progressive Disclosure (Store Credit Drawer)**
   - Secondary payment tenders (`GIFT-20` / `GIFT-40`) sit collapsed under an expandable `aria-expanded` toggle so everyday shoppers aren't cluttered by dual code fields.
5. **Financial Trust via Ledger Clarity**
   - Strictly separates **Merchandise Subtotal**, **Order Promo Savings**, **Express Shipping Waiver (`FREESHIP`)**, **Post-Promo Estimated Tax (8.25%)**, and **Post-Tax Gift Credit Tender** using `.tabular-nums`.

---

## 🧩 Frontend Architecture & Business Logic

- **Deterministic Stack Engine**:
  - Evaluates single exclusive order-level promos (`WELCOME10`, `PRO25`, `DEV50`) alongside stackable shipping perks (`FREESHIP`) and payment-tender credits (`GIFT-20`, `GIFT-40`).
  - `findBestValidCombination()` calculates exact net savings across every eligible permutation on the live bag and reports any delta (`+ $XX.XX extra savings`).
- **Accessible Confirmation Receipt**:
  - Completing checkout renders an accessible modal receipt (`role="dialog"`, `aria-modal="true"`) with complete itemized breakdown, JSON ledger export, focus restoration on close (`Escape`), and procedural Web Audio chimes guarded by `prefers-reduced-motion`.

---

## ♿ WCAG 2.1 AA Compliance Checklist

- **Keyboard Navigation & Shortcuts**:
  - `/` focuses `#coupon-input` from anywhere outside inputs.
  - `B` applies the mathematically optimal promo stack; `R` resets the checkout bag and offers; `Escape` closes the receipt dialog and restores focus.
- **ARIA & Live Announcements**:
  - Skip-to-content anchor (`#main-content`), semantic `<header>`, `<section>`, `<aside>`, and `<footer>` landmarks.
  - Validation banner (`#coupon-feedback-box`), toast notifications, and `#sr-announcer` use `aria-live="polite"`; Offer Vault filters use `role="tablist"` / `aria-selected`; applied promo chips use `role="list"` / `role="listitem"`.
- **Visual & Motion Safety**:
  - `.tabular-nums` stabilizes all currency and percentage metrics during quantity edits.
  - `@media (prefers-reduced-motion: reduce)` suppresses animations, shake keyframes, and procedural Web Audio playback.
