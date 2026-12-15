# Day 051 — Media Page & Interactive Streaming Showcase

> **Daily UI/UX & Frontend Challenge — Day 051**  
> **Category:** Media / Entertainment  
> **Live Prototype:** [Launch Day 051 Showcase](https://ketanchandekar26.github.io/daily-uiux-design/day-051-media-page/)

---

## 🎯 Design Challenge Overview

Streaming media platforms thrive when transport controls, synchronized transcripts, chapter navigation, and discovery queues feel effortless together. **Day 051** delivers an offline-safe, zero-dependency streaming studio featuring:
- **Synchronized Media Stage & Equalizer**: Smooth playback loop supporting `0.75x–2.0x` playback speeds, stream quality presets (`4K HDR`, `1080p HD`, `720p Saver`), `-10s / +10s` scrubbing, and live visual waveform response.
- **Closed Captions (`CC`) & Interactive Transcript**: Toggleable live captions paired with a clickable chapter & transcript panel where clicking any timestamp jumps playback straight to that segment.
- **Theater Focus Mode (`T`)**: Softly dims surrounding metadata and queue chrome (`opacity: 0.35`, brightening smoothly on hover/focus) without trapping keyboard navigation.
- **Up Next Queue & Season Filtering**: Season switcher (`All`, `S1`, `S2`, `Saved`), per-episode progress indicators, Watchlist bookmarking, and an `Auto-Next` switch.

---

## 🧠 UX Heuristics & Cognitive Psychology

### 1. Spatial Focus & Visual Restraint (Theater Mode)
- **Progressive Ambient Dimming**: Surrounding chrome recedes smoothly when `Theater Mode` is engaged while automatically restoring full contrast on hover or keyboard `:focus-within` so interactive controls remain readable on demand.

### 2. Focus-Safe Playback Updates
- **Chapter-Boundary Re-Renders**: While the scrub bar and elapsed `tabular-nums` timestamp update every 500ms during playback, the **Chapters / Interactive Transcript** panel only re-renders when playback crosses an actual chapter boundary (`nextChStart !== prevChStart`), preserving keyboard focus on interactive chapter buttons.

### 3. Media Player Mental Models & Power Shortcuts
- **Industry-Standard Key Bindings**: Mirrors familiar cinema shortcuts (`Space`/`K` Play/Pause, `J`/`L` Rewind/Forward 10s, `M` Mute, `C` Captions, `T` Theater Mode, `/` Search) while guarding input fields from accidental triggers.

---

## ♿ WCAG 2.1 AA Compliance Checklist

- [x] **Skip Link & Semantic Structure**: `Skip to Media Player Stage` skip link plus `<header>`, `<main>`, `<section>`, `<aside>`, and `<footer>` landmarks.
- [x] **Non-Nested Accessible Controls**: Queue cards keep episode playback `<button>` separate from sibling `Watchlist` bookmark `<button>` elements.
- [x] **Accessible Scrub Slider & Captions**: `#seek-slider` dynamically updates `aria-valuetext` (`MM:SS of MM:SS`), while `#caption-overlay` avoids overwhelming screen readers (`aria-live="off"`).
- [x] **Motion Sensitivity**: Respects `@media (prefers-reduced-motion: reduce)` by halting animated equalizer bars cleanly.

---

## 🛠️ Tech Stack & Running Locally

- **Zero-Dependency Stack**: HTML5, Tailwind CSS CDN, Lucide Icons CDN, Google Fonts (`Inter`, `JetBrains Mono`), Vanilla ES6, and opt-in Web Audio API cues.
- **Run Locally**: Open `day-051-media-page/index.html` in any modern browser.
