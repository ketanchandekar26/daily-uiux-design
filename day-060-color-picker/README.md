# Day 060 — Color Picker & Contrast Token Studio

An interactive **Design Systems Color Picker & Accessibility Workbench** engineered for precision HSVA selection, bidirectional multi-space conversion (**HEX**, **RGB**, **HSL**, and **OKLCH**), automated **WCAG 2.1 AA/AAA** contrast remediation, perceptual **50–950** tonal scale synthesis, Color Vision Deficiency (**CVD**) simulation, and copy-ready design token export.

> **Live Prototype:** [index.html](./index.html)

---

## 🎯 Design Objective & UX Problem Solved

Conventional color pickers expose isolated hex codes without revealing whether a chosen shade passes real contrast thresholds on production surfaces, how it distributes into usable light/dark design-system steps, or how states collapse under color-blindness.

This studio unifies **color creation**, **accessibility enforcement**, and **design-token packaging** into one closed-loop workflow—allowing designers and engineers to verify ink/fill legibility and repair failing contrast ratios in OKLCH perceptual lightness without sacrificing brand hue.

---

## 🧠 UX Heuristics & Cognitive Psychology Principles

1. **Direct Manipulation & Spatial Mapping (`SV` Plane)**
   - The 2D Saturation/Value canvas supports smooth pointer capture (`setPointerCapture`) alongside full arrow-key micro-stepping (`1%` normal, `5%` with `Shift`), keeping HSV state independent from sRGB black/white hue collapse.
2. **Feedback & Automated Error Recovery (WCAG Auto-Fix)**
   - Instead of merely flagging a failing ratio with a red warning badge, **Auto-Fix AA (`4.5:1`)** and **Auto-Fix AAA (`7:1`)** binary-search perceptual OKLCH lightness (`L`) upward and downward to lock onto the nearest accessible shade preserving original Hue and Chroma.
3. **Chunked Cognitive Architecture (Miller's Law)**
   - Controls are grouped into four predictable clusters: **1. 2D Plane & Color Spaces**, **2. Harmonies & Pinned Token Tray**, **3. Dual Role Contrast Matrix (Ink vs. Fill)**, and **4. 50–950 Ramp + Export Code**.
4. **Perceptual Uniformity Over Legacy HSL**
   - Ramps use OKLCH (`oklch(L C h)`) via D65 linear sRGB/LMS matrices rather than HSL lightness steps, preventing bright yellow/cyan perceptual spikes and muddy darks across steps `50–950`.
5. **Preventive Color-Blindness Auditing**
   - Designers can switch live between **Normal Trichromacy**, **Deuteranopia**, **Protanopia**, **Tritanopia**, and **Achromatopsia**, testing both the full tonal ramp and tokenized UI buttons/badges simultaneously.

---

## 🧪 Frontend Architecture & Accessibility Features

- **Zero-Dependency Color Engine**:
  - Full client-side color pipeline (`hsvToRgb`, `rgbToHsv`, `rgbToHsl`, `rgbToOklch`, `oklchToRgb`, `blendOverGround`, and linear sRGB `simulateCvd` matrix transforms).
  - Supports 3-, 4-, 6-, and 8-digit HEX parsing (`#RGB`, `#RRGGBB`, `#RRGGBBAA`) plus optional Chromium `window.EyeDropper` integration via progressive feature detection.
- **WCAG 2.1 Dual-Role Contrast Auditing**:
  - Evaluates **Active as Ink** (alpha-blended over selectable `Obsidian`, `Slate`, `White`, or `Paper` grounds) and **Active as Surface Fill** (automatically recommending high-contrast `#070A12` vs `#FFFFFF` foreground text).
- **W3C, CSS & Tailwind Export**:
  - Outputs ready-to-paste **CSS Custom Properties**, **Tailwind Config `theme.extend.colors`**, and **W3C Design Tokens JSON** with one-click clipboard copy (`C`) and `.json` file download.

---

## ♿ WCAG 2.1 AA Compliance Checklist

- **Keyboard Navigation & Spatial Stepping**:
  - `#sv-plane` exposes `role="application"` + `aria-roledescription="2D color slider"` with live `aria-valuetext` and `Arrow` / `Shift+Arrow` control.
  - Global shortcuts (`1`–`4` copy HEX/RGB/HSL/OKLCH, `P` pin swatch, `R` random color, `C` copy token bundle) are safely guarded against active form inputs.
- **Landmarks & Skip Navigation**:
  - Skip-to-content link (`#main-content`), sticky `<header>`, `<section>` landmarks, explicit `aria-checked`/`aria-selected`/`aria-pressed` attributes, and an `aria-live="polite"` announcer.
- **Visual & Motion Safety**:
  - `.tabular-nums` eliminates numerical layout jitter during slider drags.
  - `@media (prefers-reduced-motion: reduce)` suppresses CSS transitions and mutes procedural Web Audio clicks.
