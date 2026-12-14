# Day 050 — Job Listing & Career Discovery Studio (50/100 Milestone)

> **Daily UI/UX & Frontend Challenge — Day 050 (Half-Century Milestone)**  
> **Category:** Marketplace / Recruiting  
> **Live Prototype:** [Launch Day 050 Studio](https://ketanchandekar26.github.io/daily-uiux-design/day-050-job-listing/)

---

## 🎯 Design Challenge Overview

Job discovery platforms fail candidates when they hide compensation ranges behind vague labels, force full-page reloads for every role preview, or obscure why an algorithm surfaced a role. **Day 050** marks the **50/100 challenge milestone** with a split-pane **Job Listing & Career Discovery Studio**:
- **Master-Detail Split Workspace**: Scan matching roles in the left feed (`J` / `K` keyboard navigation) while the sticky right dossier renders the full compensation band, interview loop expectations, match breakdown, and deliverables without losing scroll context.
- **Transparency First**: Every listing surfaces upfront base compensation ranges, equity estimates, visa/relocation policy, and an explainable *"Why You Match"* skill telemetry breakdown.
- **Low-Friction Quick Apply Modal**: Pre-populates candidate profile details cleanly inside an accessible `role="dialog"` sheet (`Esc` close + focus restoration) with inline `role="alert"` email validation and immediate applied state persistence.

---

## 🧠 UX Heuristics & Cognitive Psychology

### 1. Progressive Disclosure & Context Preservation
- **Master-Detail Pattern**: Splitting dense role specifications into a compact scannable card list alongside a sticky rich dossier eliminates disruptive back-and-forth navigation while comparing compensation and fit across multiple opportunities.

### 2. Explainable Match Scores & Reduced Uncertainty
- **Skill Match Telemetry**: Rather than an opaque `"97% Match"` badge, a 3-pillar breakdown quantifies exact alignment (`Token & CSS Architecture 99%`, `WCAG 2.1 AA Accessibility 98%`, `Web Standards 95%`), paired with explicit interview-loop duration and steps.

### 3. Keyboard Power-User Flow & Non-Nested Semantics
- **Sibling Interactive Controls**: Each card places the primary role-selection `<button>` alongside an independent `Save Role` bookmark `<button>` inside an `<article>`, strictly avoiding invalid nested interactive ARIA elements.
- **Fast Triage Shortcuts**: `/` focuses search, `J`/`K` step smoothly across filtered opportunities, `S` toggles bookmarking, and `Esc` dismisses the Quick Apply dialog.

---

## ♿ WCAG 2.1 AA Compliance Checklist

- [x] **Skip Link & Semantic Landmarks**: `Skip to Job Explorer` skip link plus `<header>`, `<main>`, `<section>`, `<article>`, and `<footer>` landmarks.
- [x] **Non-Nested Accessible Controls**: Semantic `<button>` elements with explicit `aria-pressed` states and descriptive bookmark `aria-label` strings.
- [x] **Dialog Accessibility & Focus Return**: `#apply-modal` sets `role="dialog"`, `aria-modal="true"`, `aria-labelledby`, focuses `#cand-name` on open, validates errors via `role="alert"`, and restores focus on `Esc` or cancel.
- [x] **Tabular Alignment & Motion Guard**: `tabular-nums` stabilizes dynamic salary bands and percentages, and `@media (prefers-reduced-motion: reduce)` disables transitions cleanly.

---

## 🛠️ Tech Stack & Running Locally

- **Zero-Dependency Stack**: HTML5, Tailwind CSS CDN, Lucide Icons CDN, Google Fonts (`Inter`, `JetBrains Mono`), Vanilla ES6, and opt-in Web Audio API cues.
- **Run Locally**: Open `day-050-job-listing/index.html` in any modern browser.
