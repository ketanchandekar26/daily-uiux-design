# Day 042: To-Do List & Daily Execution Studio — Cadence Tasks

> **Daily UI/UX & Frontend Development Challenge**  
> **Challenge Prompt**: To-Do List & Task Execution Manager  
> **Production Code**: [`day-042-todo-list/index.html`](./index.html)  
> **Live GitHub Pages Prototype**: [https://ketanchandekar26.github.io/daily-uiux-design/day-042-todo-list/](https://ketanchandekar26.github.io/daily-uiux-design/day-042-todo-list/)  

---

## 📸 Executive Summary & Design Vision

**Cadence Tasks** elevates the classic To-Do interface into an intentional **Daily Execution & Focus Studio**. Engineered around zero-friction task capture (`!p1`, `#design`, `@30m` inline syntax), dual **Focus List** and **Kanban Board** workflows, nested subtasks, circular daily momentum tracking, undoable deletions, and a task-linked **Pomodoro Focus Pod**, Cadence turns fragmented backlogs into structured daily execution.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ [CADENCE DAY 042]        🔍 Search tasks... (/)        [List|Board] [Clear]  │
├──────────────────┬───────────────────────────────────────────────────────────┤
│ DAILY MOMENTUM   │ [+] Capture a task... (!p1, #design, @30m)   [Add Task]   │
│  ╭── 20% ──╮     │ [!P2 High ▾] [#design ▾] [@25m ▾] [Today ▾]   Sort ▾      │
│  1 / 5 Done      ├───────────────────────────────────────────────────────────┤
│  1h 55m left     │ TODAY'S EXECUTION                                 6 tasks │
│                  │  ✓ [x] Ship Task Execution Studio   !P1 #eng  ⏱ 45m [▶]   │
│ SMART LISTS      │  ⋮ [ ] Audit WCAG focus states      !P1 #des  ⏱ 25m [▶]   │
│ 🔥 Today Focus   │       [✓] Check Escape dismissal                          │
│ ⚡ Urgent (!P1)   │       [ ] Verify aria-live output                         │
│ 📥 Backlog       │       [+ Add subtask step...]                             │
│                  │                                                           │
│ FOCUS TIMER      │  (Switch to Board -> Drag cards across Backlog/Today/Done)│
│  [25:00]  [Start]│                                                           │
└──────────────────┴───────────────────────────────────────────────────────────┘
```

---

## 🧠 Cognitive Psychology & Productivity Heuristics

### 1. Zeigarnik Effect & Subtask Micro-Progress
* **Principle**: Incomplete high-level tasks trigger cognitive drag; decomposing large goals into checkable sub-steps lowers initiation friction.
* **Implementation**: Any task expands smoothly to reveal an inline **Subtask Checklist** (`✓ 1/3 steps`) with live step addition, showing immediate progress before the parent milestone is closed.

### 2. Progressive Momentum & Goal-Gradient Feedback
* **Principle**: People accelerate effort as they visually approach 100% completion (Kivetz et al., Goal-Gradient Hypothesis).
* **Implementation**: The sidebar **Daily Momentum Ring** continuously computes `doneCount / totalCount` (`0%` → `100%`) alongside exact **remaining estimated minutes** (`1h 55m left`), culminating in a celebratory `canvas-confetti` reward when the final daily task checks off.

### 3. Keyboard Flow & Inline Natural Token Parsing
* **Principle**: Reaching for multiple dropdowns breaks flow when capturing fleeting ideas.
* **Implementation**: Pressing `N` focuses capture immediately; typing `!p1`, `#engineering` / `#design` / `#growth` / `#personal`, or `@30m` inside the task title parses priority, context tag, and duration estimate automatically upon submission.

### 4. Dual Spatial Lenses (List vs. Kanban Board)
* **Principle**: Linear prioritized lists optimize sequential execution, whereas spatial Kanban columns clarify bottleneck states (`Backlog` vs. `Today Focus` vs. `Completed`).
* **Implementation**: Native HTML5 drag-and-drop works seamlessly inside **both** layouts — dragging vertically reorders priority manually in **List View**, while dragging horizontally across **Board View** columns transitions task completion and status cleanly.

### 5. Single-Task Focus Locking (Monotasking / Pomodoro)
* **Principle**: Context switching costs up to ~20 minutes of cognitive reload; tying a timer directly to one task protects deep attention.
* **Implementation**: Clicking **`Focus`** on any task locks its exact title and estimated duration into the persistent **Focus Timer Pod** (`25m Sprint` / `5m Break` presets + synthesized chime on timer completion).

---

## 🎨 Visual Design System tokens

| Token | Specification | Rationale |
| :--- | :--- | :--- |
| **Midnight Canvas** | `#050711` + subtle sky/violet radial glow | Calm high-contrast nocturnal focus surface. |
| **Action Sky Accent** | `#38bdf8` (Sky-400) | Clear affordance for active views, focus rings, and progress stroke. |
| **Priority Hierarchy** | Rose `!P1`, Amber `!P2`, Sky `!P3` | Instant pre-attentive visual triage of urgency. |
| **Tabular Numerals** | `tabular-nums` (`JetBrains Mono`) | Clean vertical alignment across durations, Pomodoro countdowns, and ratios. |

---

## ♿ WCAG 2.1 AA Compliance Matrix

| Criterion | Implementation in Day 042 | Status |
| :--- | :--- | :---: |
| **1.4.3 Contrast (Minimum)** | Crisp white/slate-200 typography over `#0b1020` glass surfaces meets >= 7:1 contrast. | ✅ Pass |
| **2.1.1 Keyboard Navigation** | `/` jumps to task search; `N` focuses Quick Capture; interactive toggles & forms support full keyboard traversal. | ✅ Pass |
| **3.3.4 Error Recovery (Reversible)** | Task deletions, batch `Clear Done`, `Reset Sample Tasks`, and Kanban drops support 1-click **Undo** via toast. | ✅ Pass |
| **4.1.2 Name, Role, Value** | Semantic `<article>`, `role="tablist"`, `aria-pressed` on task checks & SFX toggle, `aria-expanded` on subtask accordions. | ✅ Pass |

---

## 💻 Frontend Architecture

1. **Zero-Build Stack**: HTML5, Tailwind CSS CDN, Lucide Icons CDN, Canvas Confetti CDN, and pure ES6 modules.
2. **Persistence (`cadence_day042_tasks_v1`)**: Automatic `localStorage` persistence with 1-click **`Restore Sample Tasks`**.
3. **Opt-In Web Audio (`playTone`)**: Soft synthesized UI pops and completion chimes muted cleanly by default (`aria-pressed="false"`).

---

## 🚀 Preview & Live Production URL

```powershell
# Preview locally
Start-Process ".\day-042-todo-list\index.html"
```

- **Live Prototype**: [https://ketanchandekar26.github.io/daily-uiux-design/day-042-todo-list/](https://ketanchandekar26.github.io/daily-uiux-design/day-042-todo-list/)
