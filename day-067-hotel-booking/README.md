# Day 067 — Hotel Booking & Stay Comparison Studio

A transparent **Hospitality Search, Room Configuration & Folio Comparison Workbench** designed to eliminate "drip pricing" checkout surprises through upfront All-In Total toggles, smart amenity awareness, explicit cancellation deadlines, and side-by-side stay comparisons.

> **Live Prototype:** [index.html](./index.html)

---

## 🎯 Design Objective & Conversion Problem Solved

Online travel agencies routinely erode traveler trust with **drip pricing**: advertising a `$199/night` base rate in search cards before injecting mandatory resort levies, occupancy taxes, and extra-guest charges on the final payment step.

This prototype puts **financial honesty and confident comparison** first:
- **All-In Total Default (`T` Shortcut)**: Displays complete taxes and municipal hospitality levies (`12%` occupancy tax + per-night city levy) upfront alongside the base nightly rate.
- **No Double-Charge Logic**: Properties that include breakfast natively (`Kamo River Ryokan Suites`, `Alfama Limestone Terraces`) disable the `+$24/nt` dining add-on and display **`Included ✓`** so shoppers never pay twice.
- **Cancellation Clarity**: Every card and folio highlights exact refund windows (`Free Cancellation` vs `Flexible Credit Rate`) directly above the primary reservation CTA.

---

## 🧠 UX Heuristics & Cognitive Psychology Principles

1. **Trust & Cost Transparency (Anti-Dark-Pattern Design)**
   - Itemized `<dl>` folio breakdowns pair room nights, extra guest allowance (`>$25/nt` past 2 guests), occupancy tax, and city levies cleanly using `.tabular-nums`.
2. **Decision Confidence via Side-by-Side Comparison**
   - Travelers can compare up to 2 shortlisted properties (`Compare`) across **All-In Stay Total**, **Guest Score**, **Walkability**, **Cancellation Terms**, and **Breakfast Status** with green highlights on favorable metrics.
3. **Flexible Exploration Without Losing Context**
   - Adjusting stay duration (`1–14 nights`) or party size (`1–4 guests`) synchronously recalculates every stay card, comparison cell, room upgrade fee, and checkout button label in real time.

---

## 🏨 Frontend Architecture

- **Unified Pricing Engine (`computePricing(hotel, roomId, addBreakfast)`)**:
  - Guarantees search card totals, side-by-side comparison columns, right-hand folio breakdowns, and modal confirmation itineraries consume one single deterministic pricing function.
- **Zero-Dependency Stack**:
  - Standalone HTML5, Tailwind CSS CDN, Lucide Icons CDN, Vanilla ES6, procedural Web Audio feedback, `escapeHTML()` sanitization, and JSON itinerary clipboard copy.

---

## ♿ WCAG 2.1 AA Compliance Checklist

- **Keyboard Flows & Focus Restoration**:
  - `/` focuses `#search-stays`; `T` toggles `All-In Total` vs `Per Night`; `Escape` dismisses active search focus or closes `#booking-modal` (`role="dialog"`, `aria-modal="true"`) while restoring focus to the triggering element.
- **Semantic Controls & Live Regions**:
  - Skip link (`#main-content`), sticky `<header>`, `<section>`, `<aside>`, `<footer>` landmarks, `role="radiogroup"` / `aria-checked` on room tiers, explicit `aria-pressed` on toggles, and `aria-live="polite"` notifications.
- **Visual & Motion Discipline**:
  - `.tabular-nums` eliminates horizontal jumps during night/guest steppers; `@media (prefers-reduced-motion: reduce)` collapses transitions and mutes audio cues.
