# Day 037: Weather App & Atmospheric Forecast Hub — Aetheris Meteo Studio

> **Daily UI/UX & Frontend Development Challenge**  
> **Challenge Prompt**: Weather App & Atmospheric Forecast Hub  
> **Production Code**: [`day-037-weather/index.html`](./index.html)  
> **Live GitHub Pages Prototype**: [https://ketanchandekar26.github.io/daily-uiux-design/day-037-weather/](https://ketanchandekar26.github.io/daily-uiux-design/day-037-weather/)  

---

## 📸 Executive Summary & Design Vision

**Aetheris Meteo Studio** is a production-grade, atmospheric telemetry and hyper-local weather interface built to transform meteorological forecasting from static tables into an immediate visual, spatial, and tactile experience.

Rather than locking users behind static cards, Aetheris unifies **ambient physics** (a procedural HTML5 Canvas engine rendering wind-angled rain, storm sheet lightning, sinusoidal snowfall, auroral night ribbons, golden sun motes, and drifting coastal mist), **scrubbable SVG data visualizations**, and **live global Open-Meteo API integration** with instant curated climate stations.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  [AETHERIS DAY 037]   🔍 Search Global City / GPS   [°C|°F] [Live] [Audio]  │
│  Stations: [Tokyo 14°] [Reykjavik -3°] [Zurich -1°] [Dubai 34°] [SF] [SEA]  │
│  Simulate Sky FX: [Rain] [Storm] [Snow] [Aurora] [Solar] [Mist]             │
├─────────────────────────────────────────────────────────────────────────────┤
│  ⚠️ Advisory Banner (Live Storm / UV / Aurora KP-6 Alerts)                  │
├───────────────────────────────────────┬─────────────────────────────────────┤
│  HERO TELEMETRY STAGE                 │  24-HOUR SCRUBBABLE SPLINE          │
│  Tokyo, Japan · Live IANA Local Time  │  [Temp] [Rain %] [Wind]             │
│  🌧️  14°C    Feels: 12°C | 10° / 17°  │  ╭── Bezier Curve + Scrub HUD ───╮  │
├───────────────────────────────────────┼─────────────────────────────────────┤
│  7-DAY COMPARATIVE RANGE              │  ATMOSPHERIC BENTO TELEMETRY        │
│  Today [███●███]  Wed [█████] ...     │  • US AQI + PM2.5 / PM10 / O₃       │
│  (Accordion expand for UV & gusts)    │  • 360° Wind Vector Compass         │
│                                       │  • Solar Horizon Trajectory & UV    │
│                                       │  • Moisture, Barometer & Visibility │
└───────────────────────────────────────┴─────────────────────────────────────┘
```

---

## 🧠 Cognitive Psychology & UX Heuristics

### 1. Tufte's Data-Ink Ratio & Comparative Thermal Encoding
* **Principle**: Every pixel in a data interface should communicate meaningful relative variance rather than decorative clutter.
* **Implementation**: In the **7-Day Thermal Range** panel, daily min/max temperature bars are NOT normalized independently from `0%` to `100%` of each row. Instead, each bar is positioned and scaled relative to the **week's global minimum and maximum bounds** (`[weekMin, weekMax]`). Users immediately grasp warming or cooling trajectories down the column at a single glance without performing mental subtraction.

### 2. Miller's Law & Progressive Disclosure
* **Principle**: Working memory holds $7 \pm 2$ chunks comfortably; secondary telemetry should remain accessible on demand without polluting the primary scan path.
* **Implementation**: Primary hero typography prioritizes temperature, condition, feels-like, and daily bounds. Detailed breakdowns (weekly UV peaks, max wind gusts, daily meteorological prose summaries) remain cleanly collapsed inside interactive 7-day **accordion rows**, while hourly breakdowns surface interactively via the **pointer/keyboard chart scrubber**.

### 3. Direct Manipulation & Tactile Feedback
* **Principle**: Dragging or scrubbing across continuous timelines maps spatial gestures directly to temporal progression.
* **Implementation**: Users can scrub directly across the 24-hour cubic Bezier spline SVG using mouse pointer, touch drag, or Left/Right keyboard arrows to inspect temperature, precipitation probability, and wind velocity hour by hour.

### 4. Hick's Law & Rapid Station Switching
* **Principle**: Decision time increases logarithmically with navigation friction.
* **Implementation**: A persistent quick-switch horizontal station rail highlights 6 starkly contrasting climate archetypes (**Tokyo · Rain**, **Reykjavik · Aurora**, **Zurich · Snow**, **Dubai · Solar Clear**, **San Francisco · Fog**, **Seattle · Storm**), paired with instant global Open-Meteo autocomplete search and 1-click browser GPS detection.

### 5. Dual Coding & Atmospheric Congruence
* **Principle**: Pairing visual ambient context with symbolic and numerical indicators improves situational recognition speed.
* **Implementation**: Temperature readouts, sky gradient illumination, procedural Canvas particles, iconography, and optional Web Audio pink-noise soundscapes harmonize across all 6 weather states so users *feel* the climate within 200ms of switching cities.

---

## 🎨 Visual Design System & Ergonomics

| Design Token | Specification | Purpose |
| :--- | :--- | :--- |
| **Deep Sky Obsidian** | `#040711` base + dynamic climate radial glow | Preserves nocturnal readability while highlighting weather hues. |
| **Frosted Glass Panels** | `rgba(10, 15, 29, 0.72)` + `blur(20px)` + `1px` hairline | High contrast separation over animated background particles. |
| **Tabular Numerals** | `font-variant-numeric: tabular-nums` (`JetBrains Mono`) | Prevents horizontal layout jitter during live seconds tick & scrubbing. |
| **Thermal Gradient Scale** | Sky `#38bdf8` → Cyan `#22d3ee` → Amber `#fbbf24` | Intuitively maps cold-to-warm spectrum across weekly bars & solar arc. |

---

## ♿ WCAG 2.1 AA Accessibility Verification

| Criterion | Standard | Implementation in Day 037 | Status |
| :--- | :--- | :--- | :---: |
| **1.4.3 Contrast (Minimum)** | >= 4.5:1 text contrast | Translucent dark glass backing ensures > 10:1 primary text contrast even over golden solar backdrops. | ✅ Pass |
| **2.1.1 Keyboard Navigation** | Full keyboard operability | Tab focus across station rail, chart metric tabs, accordion rows, and `ArrowLeft`/`ArrowRight` chart scrubbing. | ✅ Pass |
| **2.3.3 Animation from Interactions** | Respects `prefers-reduced-motion` | Media query + JS check halts rain/snow/aurora motion when reduced motion is enabled in OS settings. | ✅ Pass |
| **4.1.2 Name, Role, Value** | Explicit semantic ARIA states | `role="tablist"`, `aria-expanded` on forecast accordions, `aria-pressed` on audio toggle, `aria-live="polite"` on city stage & advisories. | ✅ Pass |
| **1.4.2 Audio Control** | User-initiated sound only | Procedural Web Audio pink-noise weather soundscape starts strictly muted (`OFF`) until explicitly toggled. | ✅ Pass |

---

## 💻 Frontend Architecture & Zero-Build Stack

1. **HTML5 Canvas Atmospheric Physics Engine**:
   - Dynamically spawns wind-angled velocity rain droplets, multi-depth snowflakes, twinkling night stars + aurora borealis waves, volumetric dust motes, and drifting coastal mist layers.
2. **Custom SVG Vector Charts & Dials**:
   - **Cubic Bezier Hourly Spline**: Smooth curve interpolation with overlaid precipitation bars, pointer/touch coordinate inversion, and glowing indicator tracking.
   - **360° Wind Compass Rose**: Rotating vector arrow bound to meteorological degrees + compass cardinal text (`ENE`, `WNW`, etc.).
   - **Solar Horizon Trajectory**: Quadratic Bezier arc (`Q 120 -10`) tracking real-time solar elevation `t ∈ [0, 1]` between sunrise and sunset alongside computed daylight length.
3. **Open-Meteo REST Integration (API-Keyless)**:
   - Integrates `geocoding-api.open-meteo.com`, `api.open-meteo.com/v1/forecast`, and `air-quality-api.open-meteo.com` with full unit conversion (`°C`/`°F`, `km/h`/`mph`, `km`/`mi`) and resilient local fallback.
4. **Web Audio API Noise Synthesizer**:
   - Generates real-time Voss-McCartney filtered pink noise sculpted with Biquad low-pass filters tuned dynamically to rain, thunder, wind, or calm night clarity.

---

## 🚀 Local Preview & Live URL

```powershell
# Preview locally
Start-Process ".\day-037-weather\index.html"
```

- **Live Prototype**: [https://ketanchandekar26.github.io/daily-uiux-design/day-037-weather/](https://ketanchandekar26.github.io/daily-uiux-design/day-037-weather/)
