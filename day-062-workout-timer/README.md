# Day 062 — Workout of the Day & Split Timer Studio

An interactive **HIIT, Strength & Interval Coaching Workbench** engineered for peripheral glanceability during high-exertion workouts, drift-free timing via `performance.now()`, anticipatory "Up Next" movement previews, audio/visual transition cues, and clickable split logging.

> **Live Prototype:** [index.html](./index.html)

---

## 🎯 Design Objective & Ergonomic Problem Solved

In real gym or home-workout settings, athletes view timers from 1–2 meters away while fatigued or transitioning between equipment. Small tap targets, ambiguous work/rest states, hidden upcoming movements, and naive `setInterval` timer drift make workouts frustrating.

This workbench prioritizes **instant peripheral recognition**:
- Distinct color semantics (`Amber` for Prep, `Lime` for Active Work, `Sky` for Rest, `Emerald` for Session Complete) drive immediate phase awareness even out of the corner of the eye.
- An oversized **SVG Circular Progress Ring** paired with `.tabular-nums` monospace digits (`MM:SS`) ensures zero text jitter on countdown frames.
- **Up-Next Continuity** surfaces the next exercise during active recovery intervals so athletes can set up dumbbells or bands before the bell rings.

---

## 🧠 UX Heuristics & Cognitive Psychology Principles

1. **Fitts's Law (Oversized Fatigue-Friendly Controls)**
   - The primary **Start / Pause** CTA (`col-span-6`, generous vertical padding) dominates the bottom transport bar alongside accessible **Prev** and **Skip** buttons (`col-span-3`), minimizing tap misses mid-set.
2. **Peripheral Affordance & Mental Model Alignment**
   - Radial arc depletion directly mirrors remaining interval proportion, while semantic phase chips (`PREP · GET READY`, `WORK · ACTIVE SET`, `REST · RECOVER`) remove cognitive decoding time.
3. **Eyes-Free Audio Scaffolding**
   - A synthesized Web Audio engine plays distinct low ticks on `3, 2, 1` (`440Hz`) and dual-note upward/downward chimes (`660Hz → 880Hz` for Work, `640Hz → 480Hz` for Rest), allowing eyes-free timing with an instant mute toggle.
4. **Progressive Autonomy (Preset Splits + Custom Cadence)**
   - Athletes can start immediately with **4 curated training blocks** (`HIIT Metabolic Burn`, `Upper Push / Pull Split`, `Tabata Anaerobic Sprint`, `Core & Mobility Flow`) or customize `Work`, `Rest`, `Rounds`, and `5s Prep` toggles dynamically.
5. **Goal-Gradient Completion Tracking**
   - Linear session progress bar, `Set` checkoffs, and post-session summary (elapsed time, logged sets, estimated calorie burn, JSON workout export) reward session completion cleanly.

---

## ⏱️ Frontend Architecture & Timing Integrity

- **Drift-Free Delta Timing**:
  - Uses `requestAnimationFrame` anchored to `performance.now()` (`delta = Math.min(250, nowMs - lastTickMs)`) rather than drifting `setInterval` ticks.
- **Render Performance Optimization**:
  - `updatePlayButtonVisuals()` caches `lastPlayVisualKey` (`icon|label`) so Lucide SVG hydration only fires on discrete state changes rather than on every animation frame.
- **Zero-Dependency Stack**:
  - Standalone HTML5, Tailwind CSS CDN, Lucide Icons CDN, Vanilla ES6, Web Audio API, and `escapeHTML()` sanitization.

---

## ♿ WCAG 2.1 AA Compliance Checklist

- **Keyboard Control & Safe Focus**:
  - `Space` toggles Start/Pause when focus is outside inputs/buttons/links (preventing duplicate button activation).
  - `N` skips to the next interval; `R` resets the current workout timer.
- **Screen Reader Discipline**:
  - `#sr-announcer` (`aria-live="polite"`) announces **only discrete phase transitions and toasts** (never spamming every tick/second).
  - Active split items carry `aria-current="step"`, program options use `role="radio"` / `aria-checked`, and set completion buttons expose descriptive `aria-label` + `aria-pressed` states.
- **Reduced Motion Safeguard**:
  - `@media (prefers-reduced-motion: reduce)` collapses transitions and suppresses Web Audio playback when reduced motion is enabled.
