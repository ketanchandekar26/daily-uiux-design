# Day 040: Recipe & Culinary Kitchen Studio — Mise en Place

> **Daily UI/UX & Frontend Development Challenge**  
> **Challenge Prompt**: Recipe & Culinary Kitchen Interface  
> **Production Code**: [`day-040-recipe/index.html`](./index.html)  
> **Live GitHub Pages Prototype**: [https://ketanchandekar26.github.io/daily-uiux-design/day-040-recipe/](https://ketanchandekar26.github.io/daily-uiux-design/day-040-recipe/)  

---

## 📸 Executive Summary & Design Vision

**Mise en Place Culinary Studio** solves the classic usability failures of bloated recipe blogs (buried ingredients, static yields, broken kitchen math, and scrolling back and forth with messy hands). It treats recipe execution as an interactive **precision kitchen instrument** with real-time fraction scaling, inline step timers, chef substitution swaps, grocery export, and a hands-free **Cook Mode**.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ [MISE EN PLACE DAY 040]  [Saffron Risotto|Miso Cod|Brioche]  [Metric|US] 🔥  │
├────────────────────────────────────────┬─────────────────────────────────────┤
│ SAFFRON & CHARRED SHALLOT RISOTTO      │ PER SERVING: 540 kcal   (Plate SVG) │
│ Prep: 12m · Cook: 26m · Total: 38m     │ P: 16g   C: 62g   F: 21g            │
│ Vegetarian · GF · Score 4.9★ (412)     │ Umami 92% · Aromatics 88%           │
├────────────────────┬───────────────────┴─────────────────────────────────────┤
│ INGREDIENTS [4 svg]│ PREPARATION METHOD                                      │
│ Scale:[½×][1×][2×] │  01  Infuse Saffron & Crisp Sage   [⏱ Steep Saffron 3m] │
│ [✓] 320 g Rice     │      ...scaled step ingredient chips: 0.5 g Saffron     │
│ [ ] 1100 ml Stock  │                                                         │
│     [Swap hint]    │  02  Hard-Sear Maitake Mushrooms   [⏱ Sear 5m]          │
│                    │  ...                                                    │
│ [Copy Unchecked 🛒]│  [Your Kitchen Notes & Tweaks] -> Saved locally ✓       │
└────────────────────┴─────────────────────────────────────────────────────────┘
```

---

## 🧠 Cognitive Psychology & UX Ergonomics

### 1. Context-Aware Progressive Disclosure (Eliminating Back-and-Forth Scrolling)
* **Principle**: Short-term working memory breaks down when users must scroll repeatedly between ingredient weights at the top of a page and step prose further down while cooking under time pressure.
* **Implementation**: Desktop layouts pair a sticky **Mise en Place Ingredient Deck** alongside the **Preparation Method** column, AND every cooking step displays **context-scoped scaled ingredient chips** (e.g. `120 ml Dry white wine`) directly inside the step card and fullscreen Cook Mode.

### 2. Kitchen-Natural Number Formatting (`formatKitchenNumber`)
* **Principle**: Converting `0.33333 cups` or `166.666 g` mentally distracts cooks and leads to measurement mistakes.
* **Implementation**: Toggle instantaneously between **Metric** (rounded sensibly to practical 5 g/ml steps at higher quantities) and **US Imperial Cups/tbsp/oz** snapped cleanly to genuine kitchen fractions (`⅛`, `¼`, `⅓`, `½`, `⅔`, `¾`).

### 3. Fitts's Law & Wet-Hands Kitchen Ergonomics
* **Principle**: During active cooking, precision pointing drops — targets must be large, readable from arm's length, and operable via keyboard or voice.
* **Implementation**: **Fullscreen Cook Mode** enlarges instructions to `24px–30px`, provides oversized `Previous` / `Next Step` hit zones, mirrors live active timers directly inside the modal top-layer (`#cookActiveTimersStrip`), reads steps aloud via the browser **Web Speech API** (`readCurrentStepAloud`), and requests Screen Wake Lock (`navigator.wakeLock`) when supported.

### 4. Concurrent Multi-Timer State & Web Audio Bell
* **Principle**: Real cooking rarely happens serially — simmering broth, searing mushrooms, and steeping aromatics overlap.
* **Implementation**: Clicking any inline step timer chip spawns an independent countdown card inside the **Kitchen Timers Dock** supporting Pause/Resume, `+1m` extension, and synthesized multi-harmonic brass bell chimes (`playKitchenBell('bell')`) on completion.

### 5. Hick's Law Pantry Verification & One-Click Grocery Export
* **Principle**: Users don't buy what they already stock in their pantry.
* **Implementation**: Checking off available items dynamically updates `"X / Y gathered"`, while **`Copy Unchecked Grocery List`** exports only missing scaled items cleanly formatted to clipboard.

---

## 🎨 Design System Tokens

| Element | Specification | Rationale |
| :--- | :--- | :--- |
| **Warm Espresso Backdrop** | `#090807` + amber/orange culinary aura | High contrast while feeling editorial and appetite-friendly. |
| **Editorial Headings** | `Fraunces` Serif + `Plus Jakarta Sans` | Classic cookbook elegance paired with crisp operational readability. |
| **Quantitative Typography** | `JetBrains Mono` (`tabular-nums`) | Stable digital alignment for live countdowns, calories, and scaled weights. |
| **Status Accents** | Saffron `#fbbf24`, Terracotta `#f97316`, Sage Emerald `#34d399` | Warm culinary cues for active heat/scaling vs. calm green completion. |

---

## ♿ WCAG 2.1 AA Compliance Verification

| Criterion | Implementation in Day 040 | Status |
| :--- | :--- | :---: |
| **1.4.3 Contrast (Minimum)** | Warm ivory/amber text over `#090807` espresso glass cards exceeds 10:1 contrast ratio. | ✅ Pass |
| **2.1.1 Keyboard Navigation** | Stepper buttons, checkboxes, swap toggles, and Cook Mode `ArrowLeft`/`ArrowRight`/`Escape` shortcuts operate cleanly without a mouse. | ✅ Pass |
| **2.5.5 Target Size** | Primary controls and Cook Mode navigation buttons meet generous touch target sizing for counter use. | ✅ Pass |
| **4.1.2 Name, Role, Value** | Explicit `aria-pressed` on prep checkboxes, `aria-expanded` on Swap drawers, `role="group"`, and `aria-live="polite"` notifications. | ✅ Pass |

---

## 💻 Frontend Architecture

1. **Zero-Build HTML5 + Tailwind CSS + Lucide Icons + Custom SVG Plate Art**.
2. **Multi-Dish Catalog (`RECIPES`)**: **Saffron & Charred Shallot Mushroom Risotto**, **Miso-Glazed Black Cod & Crispy Ginger Rice**, and **Brown Butter Cardamom Pistachio Knots**, each with tailored macro nutrition, flavor balance bars, wine/drink pairings, and chef substitutions.
3. **Local Persistence (`mise_day040_notes_v1`)**: Automatic per-recipe personal kitchen note saving in `localStorage`.

---

## 🚀 Preview & Live Production URL

```powershell
# Preview locally
Start-Process ".\day-040-recipe\index.html"
```

- **Live Prototype**: [https://ketanchandekar26.github.io/daily-uiux-design/day-040-recipe/](https://ketanchandekar26.github.io/daily-uiux-design/day-040-recipe/)
