# Day 068 — Flight Search & Route Comparison Studio

A transparent **Aviation Route Search, Connection Risk & Fare Family Comparison Workbench** crafted to combat common airline booking dark patterns—exposing tight layover transfer windows, Basic Economy baggage exclusions, and multi-passenger true totals upfront.

> **Live Prototype:** [index.html](./index.html)

---

## 🎯 Design Objective & Travel UX Problem Solved

Flight booking engines routinely mislead travelers with artificially low headline fares:
1. **The Basic Economy Baggage Trap**: Advertising a `$568` fare that prohibits overhead carry-on luggage, forcing a surprise `+$65` upsell at seat selection.
2. **Hidden Tight Layovers**: Burying short `48–52 minute` international transfers behind generic `"1 stop"` labels without signaling missed-connection stress.
3. **Opaque Cabin / Party Scaling**: Failing to update carry-on, checked bag, and tax multipliers synchronously across `Economy`, `Premium Eco`, and `Business`.

This workbench brings **upfront clarity** to every itinerary card and fare tier before checkout.

---

## 🧠 UX Heuristics & Cognitive Psychology Principles

1. **Error Prevention & Risk Signaling (Connection Buffers)**
   - Visual leg timelines color-code route nodes cleanly: `Emerald` for Nonstop, `Sky` for comfortable transfers (`85–125m Safe`), and `Amber` (`48–52m Tight!`) so travelers notice risky layovers instantly.
2. **Upfront Disclosure (Anti-Drip Fare Families)**
   - Side-by-side **Fare Family** options (`Basic Lite`, `Standard Main`, `Flex Priority`) pair directly with a live **4-Cell Luggage & Flexibility Matrix** (`Carry-On Bag`, `23kg Checked Bag`, `Advance Seat Pick`, `100% Refundable`).
3. **Effortless Reversibility (`S` Route Swap)**
   - One-click corridor direction swap (`SFO ↔ NRT`, `JFK ↔ LHR`, `SIN ↔ ZRH`) reverses airport codes and adapts flight block duration dynamically.
4. **Ecological & Cost Framing**
   - Subtle `-14% CO₂ vs avg` route badges accompany `.tabular-nums` per-passenger and group fare totals without visual clutter.

---

## ✈️ Frontend Architecture

- **Unified Route & Fare Engine (`computeFlightPricing(flight, fareId)`)**:
  - Calculates cabin multipliers (`1.0x`, `1.55x`, `2.85x`), tier upgrades, per-passenger airport/fuel taxes (`$68/pax`), and native carrier vs fare-unlocked carry-on eligibility (`hasCarryOn`, `hasChecked`, `hasSeat`, `isRefundable`).
- **Zero-Dependency Stack**:
  - Standalone HTML5, Tailwind CSS CDN, Lucide Icons CDN, Vanilla ES6, procedural Web Audio feedback, `escapeHTML()` sanitization, and Itinerary JSON clipboard export.

---

## ♿ WCAG 2.1 AA Compliance Checklist

- **Keyboard Flows & Confirmation Dialog**:
  - `S` reverses corridor direction; `B` toggles `Carry-On Included` filtering; `R` resets route search; `Escape` closes `#boarding-modal` (`role="dialog"`, `aria-modal="true"`) and restores caller focus.
- **Accessible Controls & Live Announcements**:
  - Skip link (`#main-content`), sticky `<header>`, `<section>`, `<aside>`, `<footer>` landmarks, `role="tablist"` / `role="radiogroup"` / `aria-checked` states, `aria-pressed` toggles, and `aria-live="polite"` status feedback.
- **Numeric Stability & Reduced Motion**:
  - `.tabular-nums` prevents horizontal shift on departure times, totals, and passenger steppers; `@media (prefers-reduced-motion: reduce)` collapses transitions and mutes audio feedback.
