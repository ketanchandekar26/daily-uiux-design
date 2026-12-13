# Day 049 — Notifications & Alert Preference Studio

> **Daily UI/UX & Frontend Challenge — Day 049**  
> **Category:** System / Engagement  
> **Live Prototype:** [Launch Day 049 Studio](https://ketanchandekar26.github.io/daily-uiux-design/day-049-notifications/)

---

## 🎯 Design Challenge Overview

Poorly designed notification centers induce alert fatigue by treating critical security warnings identically to low-stakes system logs. **Day 049** models a calm, user-respecting notification ecosystem combining a **Triage Inbox**, **Hover/Focus-Paused Actionable Toast Stack**, and a live **Channel Routing Matrix & Quiet Hours Console**.

---

## 🧠 UX Heuristics & Cognitive Psychology

### 1. Calm Interruptibility & User Control (Nielsen #3)
- **Focus / Do Not Disturb Deferral**: Enabling Focus Mode silently batches incoming non-urgent events into the inbox badge without hijacking focus with floating popups, while **Critical Security Break-Through** allows high-severity alerts to surface when permitted.
- **Undoable Destructive Triage**: Archiving an item triggers an actionable toast containing a live `Undo` action restoring the notification in its exact prior index.

### 2. Timing Adjustable Notifications (WCAG 2.2.1)
- **Hover & Focus-Paused Toast Timer**: Floating toast countdown bars (`4.5s`) automatically pause on `mouseenter` or `focusin` and resume gracefully when the pointer/focus leaves — ensuring keyboard and screen-reader users never miss inline CTAs or Undo buttons.

### 3. Signal Separation & Hick's Law
- **Contextual One-Click Resolution**: Each alert exposes its primary resolution inline (`Verify Session`, `Approve Review`, `Inspect Log`) alongside secondary `Snooze 1h` and `Archive` triage actions.
- **Granular Channel Matrix**: Four alert categories map cleanly onto four channels (`In-App`, `Email`, `Slack`, `Push`) via accessible `role="switch"` controls that directly govern live simulator delivery behavior.

---

## ♿ WCAG 2.1 AA Compliance Checklist

- [x] **Skip Link & Semantic Structure**: `Skip to Notifications Inbox` link plus `<header>`, `<main>`, `<section>`, and `<aside>` landmarks.
- [x] **Dynamic ARIA Live & Alert Semantics**: Urgent security popups announce with `role="alert"`, informational toasts use `role="status"` inside an `aria-live="polite"` region, and switches expose explicit `aria-label` + `aria-checked`.
- [x] **Keyboard Shortcuts**:
  - `/` focuses the live alert filter search input.
  - `D` toggles Focus / Do Not Disturb mode.
  - `A` marks all active notifications as read.
- [x] **Motion Sensitivity**: Respects `@media (prefers-reduced-motion: reduce)` for bell ring animations and status dots.

---

## 🛠️ Tech Stack & Running Locally

- **Zero-Dependency Stack**: HTML5, Tailwind CSS CDN, Lucide Icons CDN, Google Fonts (`Inter`, `JetBrains Mono`), Vanilla ES6, and opt-in Web Audio API cues.
- **Run Locally**: Open `day-049-notifications/index.html` in any modern browser.
