# Day 065 — Notes Widget & Quick Capture Studio

A local-first **Quick Capture & Checklist Notes Workbench** engineered for minimal capture latency, smart Markdown-style bullet extraction, interactive in-card checklist execution, non-destructive deletion recovery, and clean Markdown export.

> **Live Prototype:** [index.html](./index.html)

---

## 🎯 Design Objective & Productivity Problem Solved

Traditional note-taking tools punish spontaneous thought capture with multi-step folder/modal friction, while lightweight sticky-note widgets quickly devolve into unsearchable text dumps without task tracking or undo safety.

This studio resolves both extremes:
1. **Instant Capture (`N` + `Ctrl/Cmd+Enter`)**: Users can capture a thought immediately, omit the title (auto-derived from line 1), and prefix lines with `- ` to spawn interactive checklist items automatically.
2. **Dual-Level Interaction**: Users can check off tasks directly on feed cards without entering edit mode, or click any card to open the synchronized **Active Scratchpad Editor**.
3. **Zero-Anxiety Deletion**: Removing a note surfaces an inline **Undo Delete** recovery banner instead of blocking workflow with repetitive modal confirmations.

---

## 🧠 UX Heuristics & Cognitive Psychology Principles

1. **Speed of Capture (Minimal Cognitive Friction)**
   - Optional title inputs, sticky quick-capture placement, and instant keyboard focus (`N`) capture transient ideas before working memory decays.
2. **Forgiveness & Error Recovery (Nielsen Heuristic #3)**
   - Non-destructive `deleteNoteWithUndo()` preserves both the deleted payload and its exact list index for 6.5 seconds with immediate restoration via `Undo Delete`.
3. **Direct Manipulation & Dual Density (`Grid` vs `List`)**
   - In-card task checkboxes and Pin (`★`) toggles respond immediately in-place, while progress bars provide crisp visual completion ratios.
4. **Progressive Metadata & Automatic Persistence**
   - Live word/character telemetry (`.tabular-nums`) and silent `localStorage` synchronization eliminate explicit "Save" anxiety.

---

## 💾 Frontend Architecture & Data Hygiene

- **Local-First State (`STORAGE_KEY = 'daily_ui_065_notes_v1'`)**:
  - Wrapped safely in `try/catch` blocks so private browsing restrictions gracefully degrade without throwing runtime errors.
- **Cursor-Preserving Live Editing**:
  - Typing inside `#editor-title` or `#editor-body` triggers `renderAll(true)` which syncs card previews, word counts, and storage while never rewriting the actively focused input's DOM `.value`.
- **Clean `.md` Exporting**:
  - `noteToMarkdown()` serializes prose + `[x]`/`[ ]` GFM task syntax cleanly for clipboard copy (`C`) or `Blob` `.md` file download.

---

## ♿ WCAG 2.1 AA Compliance Checklist

- **Keyboard Flows**:
  - `N` focuses `#quick-capture-body`; `Ctrl/Cmd+Enter` submits; `/` focuses `#search-notes`; `C` copies Markdown; `Escape` exits focused capture/search cleanly.
- **Accessible States & Announcements**:
  - Skip link (`#main-content`), sticky `<header>`, `<section>`, `<aside>`, and `<footer>` landmarks.
  - Filter tabs implement `role="tablist"` / `aria-selected`; color dots expose `role="radio"` / `aria-checked`; pins, layout toggles, and checkboxes expose explicit `aria-pressed` states + `aria-live="polite"` feedback.
- **Sanitization & Motion Safety**:
  - All user-entered titles, bodies, tags, and checklist labels pass through `escapeHTML()`; `@media (prefers-reduced-motion: reduce)` collapses transitions and mutes procedural chimes.
