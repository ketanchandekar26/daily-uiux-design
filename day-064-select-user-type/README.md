# Day 064 — Select User Type & Role Onboarding Studio

An interactive **Persona Selection & Adaptive Workspace Provisioning Workbench** demonstrating how modern SaaS and developer platforms turn generic `"Who are you?"` onboarding gates into transparent, outcome-driven role configuration flows.

> **Live Prototype:** [index.html](./index.html)

---

## 🎯 Design Objective & Onboarding Problem Solved

Most SaaS persona screens create onboarding friction and skepticism for two reasons:
1. **No Visible Cause-and-Effect**: Users pick *"Designer"* vs *"Engineer"* without seeing any proof that their workspace will actually adapt.
2. **Fear of Irreversible Access Locks**: Enterprise buyers hesitate to pick a role when seat pricing or permission restrictions are hidden behind the `Continue` button.

This studio proves immediate product adaptation **before** confirmation:
- Selecting any persona (**Solo Creator**, **Product Designer**, **Frontend Engineer**, **Workspace Admin**) immediately updates a **Live Adaptive Workspace Preview** (welcome hero, primary CTA, pinned sidebar modules, and custom launchpad checklist) alongside a transparent **Included Capability Scope** matrix and a **"Non-destructive: switch roles anytime"** reassurance badge.

---

## 🧠 UX Heuristics & Cognitive Psychology Principles

1. **Immediate System Feedback (Visibility of System Status)**
   - Users observe direct, real-time correlation between role/intent toggles on the left and the adapted workspace preview + JSON payload on the right.
2. **Hick's Law & Outcome-Framed Cards**
   - Persona choices are limited to **4 distinct mental models**, each framed around concrete primary outcomes, seat structure, and default modules rather than vague marketing adjectives.
3. **Psychological Safety & Reversibility**
   - Explicit RBAC scoping (`Full Owner`, `Edit & Publish`, `Push & Merge`, `Restricted`) plus clear switching reassurance prevents decision paralysis during account setup.
4. **IKEA Effect & Progressive Tailoring**
   - Toggling optional **Workflow Priorities** dynamically adds or removes specific setup items from the user's starter checklist (tracked cleanly by stable task label keys rather than volatile indices).

---

## ⚙️ Frontend Architecture

- **Persona-Driven Provisioning Engine**:
  - `buildManifest()` compiles live configuration JSON capturing `role`, `seatTier`, `focusWorkflows`, `defaultModules`, `onboardingChecklist`, and `roleSwitchable: true`.
- **Zero-Dependency Stack**:
  - Pure HTML5, Tailwind CSS CDN, Lucide Icons CDN + crisp inline persona SVGs, Vanilla ES6, procedural Web Audio feedback, and `escapeHTML()` sanitization.

---

## ♿ WCAG 2.1 AA Compliance Checklist

- **Accessible Radiogroup & Arrow-Key Roving**:
  - `#persona-grid` exposes `role="radiogroup"` and `role="radio"` with `aria-checked`, supporting both `Arrow` key directional navigation inside the grid and global `1–4` hotkeys.
- **Accessible Confirmation Modal**:
  - Clicking **Continue as [Role]** opens `#provision-modal` (`role="dialog"`, `aria-modal="true"`, `aria-labelledby="provision-modal-title"`) and restores focus back to the caller button on `Escape` or close.
- **Motion, Live Announcements & Stability**:
  - Skip link (`#main-content`), semantic landmarks (`<header>`, `<section>`, `<aside>`, `<footer>`), `aria-live="polite"` status toast/announcer, `.tabular-nums`, and `@media (prefers-reduced-motion: reduce)` handling.
