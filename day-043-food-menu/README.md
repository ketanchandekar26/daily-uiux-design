# Day 043: Food & Craft Beverage Menu Studio — Osteria Nocturne

> **Daily UI/UX & Frontend Development Challenge**  
> **Challenge Prompt**: Food & Drink Menu Interface  
> **Production Code**: [`day-043-food-menu/index.html`](./index.html)  
> **Live GitHub Pages Prototype**: [https://ketanchandekar26.github.io/daily-uiux-design/day-043-food-menu/](https://ketanchandekar26.github.io/daily-uiux-design/day-043-food-menu/)  

---

## 📸 Executive Summary & Design Vision

**Osteria Nocturne** elevates digital hospitality menus beyond flat PDFs into a warm, sensory, interactive **Tasting Menu & Table Ordering Studio**. Tailored for open-hearth dining and craft mixology, it unifies multi-course discovery, transparent allergen safety filtering, curated beverage pairings, custom modifier modals, live gratuity & equal split-bill math, and kitchen ticket dispatch.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ [OSTERIA NOCTURNE 043]   🔍 Search truffle, yuzu... (/)  [$|€|£] [Order 2 🛍] │
│ [All Courses] [Small Plates] [Wood-Fired] [Cocktails] [Zero-Proof] [Dessert] │
├──────────────────────────────────────────────────────────────────────────────┤
│ WINTER 2026 CHEF'S TASTING EXPERIENCE                   $115.00 / guest      │
│ Fire, Koji & Coastal Nocturne Menu     [▶ Inspect 5-Course] [+ 2-Guest Flight]│
├──────────────────────────────────────────────────────────────────────────────┤
│ [Plant-Based (V)] [Gluten-Free (GF)] [Nut-Free] [Chef's Signature]  12 items │
│                                                                              │
│ ┌──────────────────────┐ ┌──────────────────────┐ ┌──────────────────────┐   │
│ │ 🍽 Yuzu Hamachi  $22 │ │ 🍽 Maitake      $19  │ │ 🥃 Yuzu Old Fash $19 │   │
│ │ GF · CHEF · 🌶       │ │ V · GF · Top-8 Free  │ │ Smoked Cherrywood    │   │
│ │ [+ Quick Add]        │ │ [+ Quick Add]        │ │ [+ Quick Add]        │   │
│ └──────────────────────┘ └──────────────────────┘ └──────────────────────┘   │
│                                                                              │
│ [Slide-Out Order Drawer] ⇄ [Gratuity 15%|18%|22%] ⇄ [Split N Guests] -> Fire!│
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 🧠 Cognitive Psychology & Hospitality UX Heuristics

### 1. Progressive Disclosure & Dietary Transparency
* **Principle**: Diners with allergies or preferences suffer high cognitive strain when forced to read every dish ingredient paragraph. Filtering first reduces friction, while fine customizations belong inside focused detail views.
* **Implementation**: Top-level pill toggles (**Plant-Based V**, **Gluten-Free GF**, **Nut-Free**, **Chef's Signature**) immediately pare the grid, while explicit `allergens` disclaimers (`Contains Fish, Soy`, `Allergen-Free (Top 8 Free)`) remain visible on every card and modal.

### 2. Pairing Anchors & Cross-Course Discovery
* **Principle**: Contextual recommendations remove paralysis by offering curated pairings at the point of interest.
* **Implementation**: Every dish highlights a tailored **Sommelier Pairing** (e.g., *Pairs with Bergamot Jasmine Spritz* or *Smoked Cherrywood Old Fashioned*), seamlessly linking culinary plates with zero-proof botanicals and cellar pours.

### 3. Split-Bill & Gratuity Friction Reduction
* **Principle**: Mental division of tax + tip across dining companions breaks hospitality comfort at the end of a meal.
* **Implementation**: The slide-out **Table #07 Order Drawer** updates **Subtotal**, **8% Hospitality Tax**, **Tip Presets (`15%`, `18%`, `22%`, `None`)**, **Grand Total**, and exact **Per Guest Share** (`$XX.XX / guest`) in real time (`tabular-nums`).

### 4. Choice Architecture & Decoy Tasting Flight
* **Principle**: Framing a flagship tasting flight alongside individual a-la-carte options establishes value transparency.
* **Implementation**: An expandable **5-Course Sommelier Progression** roadmap (`01 Crudo` → `05 Sweet`) offers a 1-click **Add 2-Guest Flight** action directly in the editorial hero.

---

## 🎨 Visual Design System & Ergonomics

| Token | Specification | Purpose |
| :--- | :--- | :--- |
| **Candlelit Obsidian** | `#090807` + amber/burgundy radial glow | Preserves dining ambiance without blinding bright white screens. |
| **Editorial Typography** | `Cormorant Garamond` + `Plus Jakarta Sans` | Michelin menu elegance combined with sharp legibility for modifier notes. |
| **Champagne Gold Primary** | `#eab308` / `#fde047` | Warm metallic focus state for prices, totals, and primary CTAs. |
| **Tabular Prices** | `JetBrains Mono` (`tabular-nums`) | Aligns `$ / € / £` totals cleanly across currency toggles & drawer lists. |

---

## ♿ WCAG 2.1 AA Compliance Verification

| Criterion | Implementation in Day 043 | Status |
| :--- | :--- | :---: |
| **1.4.3 Contrast (Minimum)** | Ivory/white text and amber accents over `#14110e` cards maintain strong readability. | ✅ Pass |
| **2.1.1 Keyboard Access** | Dish cards support `Tab` + `Enter`/`Space`; `/` jumps to menu search; `Escape` / backdrop clicks close modal & drawer cleanly. | ✅ Pass |
| **4.1.2 Name, Role, Value** | Explicit `role="tablist"`, `aria-selected`, `aria-pressed` on dietary chips, `aria-expanded` on tasting progression, and `aria-modal="true"` drawer. | ✅ Pass |
| **1.4.2 Audio Control** | Muted-by-default Web Audio cues (`sfxBtn`) activate only upon user toggle. | ✅ Pass |

---

## 💻 Frontend Architecture

1. **Zero-Build Stack**: HTML5, Tailwind CSS CDN, Lucide Icons CDN, Canvas Confetti CDN, and pure ES6 modules.
2. **Dynamic Currency Converter (`setCurrency`)**: Real-time USD `$` ↔ EUR `€` ↔ GBP `£` recalculation across grid cards, modal upgrades, and bill splits.
3. **Interactive Modifiers & Custom Notes (`confirmDishToOrder`)**: Supports style radios, add-on checkboxes (`+ Shaved Black Truffle`), per-dish kitchen allergy instructions, and live unit pricing.

---

## 🚀 Preview & Live Production URL

```powershell
# Preview locally
Start-Process ".\day-043-food-menu\index.html"
```

- **Live Prototype**: [https://ketanchandekar26.github.io/daily-uiux-design/day-043-food-menu/](https://ketanchandekar26.github.io/daily-uiux-design/day-043-food-menu/)
