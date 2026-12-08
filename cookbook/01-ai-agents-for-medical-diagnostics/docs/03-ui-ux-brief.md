# UI/UX Brief

**Product:** Octochains Medical AI Demo (`Webapp/static/`)  
**Date:** 2026-12-09  

---

## 1. Design Vision & Aesthetic
- **Theme:** Clean, clinical-tech split-screen workspace pairing a visual **pipeline canvas** (left) with an **interactive clinical assistant** (right).
- **Brand Identity:** Header features `logo/logo.png`, purple **Octochains** wordmark, divider, tagline *"AI Agents for Medical Diagnostics"*, and a subtle `Press ESC to Reset` shortcut hint.
- **Trust & Safety:** Persistent bottom-left disclaimer card (`Research demo only. Not intended for clinical use...`).

## 2. Layout Architecture

```
+-------------------------------------------------------------------+
| [Logo] Octochains | AI Agents for Medical Diagnostics   [ESC Reset]|
+---------------------------------+---------------------------------+
| LEFT PANEL (Pipeline Canvas)    | RIGHT PANEL (Dropzone / Chat)   |
|  [ - ] [ + ] Zoom Controls      |                                 |
|                                 |  Initial State:                 |
|  [Medical] --> [Cardiologist]   |  +---------------------------+  |
|  [Report ] --> [Psychologist]   |  | Drag Patient Report Here  |  |
|            --> [Pulmonologist]  |  | (.txt file)               |  |
|            --> [Neurologist]    |  +---------------------------+  |
|                     |           |                                 |
|                     v           |  Active State:                  |
|          [Multidisciplinary Team] |  +---------------------------+  |
|                     |           |  | CLINICAL ASSISTANT  [Log] |  |
|                     v           |  | [Consensus & Chat Bubbles]|  |
|             [Medical Diagnosis] |  | [Ask about diagnosis][Send|  |
|                                 |  +---------------------------+  |
| [!] Disclaimer Card             |                                 |
+---------------------------------+---------------------------------+
```

## 3. Interaction & Motion Flow
1. **Idle State:**
   - `#n-doc` (Medical Report node) pulses to invite input.
   - Right panel displays `#dropzone` (*"Drag Patient Report Here — Drop a .txt file to start clinical synthesis"*).
2. **Upload & Phase 1 (Fan-Out):**
   - Dropping or selecting a `.txt` file hides `#dropzone` and reveals `#log-container` (`CLINICAL ASSISTANT`).
   - Phase 1 SVG `<animateMotion>` dots travel along `#p1-cardio`, `#p1-psych`, `#p1-pulmo`, `#p1-neuro`.
   - Agent nodes enter `.processing` state with loaders; `#working-text` (*"Agents working in parallel..."*) activates.
3. **Streaming Agent Completion:**
   - As each NDJSON `agent_done` event arrives, its corresponding node marks `.done` and caches its report in `dataset.result` (accessible via hover `#tooltip`).
4. **Phase 2 (Synthesis) & Consensus:**
   - Phase 2 SVG dots travel from specialists into `#n-llm` (`Multidisciplinary Team`) and `#n-final` (`Medical Diagnosis`).
   - Consensus text is formatted (`**bold**`, `*italic*`, line breaks) into a chat bubble.
   - `#download-log-btn` (*"Download Trace Log"*) becomes visible.
5. **Follow-Up Chat & Reset:**
   - Users type questions in `#chat-input` and click `#chat-btn` (`Send`) to query `/chat`.
   - Pressing `Escape` reloads the page to reset the workspace.
   - Zoom buttons (`#zoom-in`, `#zoom-out`) adjust `.canvas` scale in `0.1` increments.

## 4. Accessibility & Responsiveness Notes
- Clear emoji + text labels on every node (`Cardiologist`, `Psychologist`, `Pulmonologist`, `Neurologist`).
- Explicit `title` attributes on icon/action buttons (`Zoom In`, `Zoom Out`, `Download EU AI Act Compliance Log`).
- Keyboard shortcut (`Escape`) for rapid demo reset.
