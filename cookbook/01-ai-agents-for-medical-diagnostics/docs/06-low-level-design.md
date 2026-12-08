# Low-Level Design (LLD)

**Project:** Octochains — Multidisciplinary Medical Diagnostics AI  
**Date:** 2026-12-09  

---

## 1. Module Breakdown

### 1.1 `octochains` Core Package (`octochains/src/octochains/`)
- **`engine.py` (`Engine`):**
  - Orchestrates `agents: List[Agent]` using `concurrent.futures.ThreadPoolExecutor`.
  - Captures per-agent exceptions, records execution timings, and raises `NoValidReportsError` if all agents fail.
  - Passes collected valid reports to `aggregator.execute(valid_reports)`.
- **`agents/` & `aggregators/`:**
  - Base `Agent` and `Aggregator` abstractions; `Synthesizer` merges specialist outputs into a structured verdict.
- **`skills/`:** Markdown-based domain knowledge packs parsed using Python stdlib.

### 1.2 Webapp Backend (`cookbook/01-ai-agents-for-medical-diagnostics/Webapp/main.py`)
- **Configuration Loading:**
  - `load_dotenv()` loads `OPENAI_API_KEY`, `OPENAI_API_BASE`, and `OPENAI_MODEL` (default `"gpt-4o"`).
  - `DEFAULT_MODEL` and `DEFAULT_BASE_URL` are passed to every `ChatOpenAI(...)` instance.
- **Agent & Aggregator Classes:**
  - `Cardiologist(Agent)`: `prompts.CARDIOLOGIST_PROMPT`
  - `Psychologist(Agent)`: `prompts.PSYCHOLOGIST_PROMPT`
  - `Pulmonologist(Agent)`: `prompts.PULMONOLOGIST_PROMPT`
  - `Neurologist(Agent)`: `prompts.NEUROLOGIST_PROMPT`
  - `MultidisciplinaryTeam(Aggregator)`: `prompts.AGGREGATOR_PROMPT`
- **Streaming Endpoint (`analyze_report`):**
  1. Reads uploaded `UploadFile` and decodes UTF-8 `patient_data`.
  2. Generates `session_id = str(uuid.uuid4())`.
  3. Inside `generate_stream()`, schedules 4 `asyncio.create_task(run_agent(a))` coroutines using `loop.run_in_executor(None, agent.execute, patient_data)`.
  4. Iterates `asyncio.as_completed(tasks)` and yields `{"type": "agent_done", "role": role, "result": res}\n`.
  5. Runs `MultidisciplinaryTeam().execute(agent_reports)` in executor.
  6. Stores `original_data`, `traces`, and `consensus` in `session_store[session_id]`.
  7. Yields `{"type": "consensus", "session_id": session_id, "consensus": consensus}\n`.
- **Follow-Up Chat (`chat_with_team`):**
  - Looks up `session_store.get(session_id)`; returns `404` if missing.
  - Formats `prompts.CHAT_PROMPT` with `traces`, `consensus`, and `message`, invokes `ChatOpenAI(temperature=0.3, ...)`, and returns `{"reply": response.content}`.
- **Audit Export (`download_log`):**
  - Formats `OCTOCHAINS AI - EU AI ACT COMPLIANCE TRACE LOG` with `Session ID`, `Timestamp`, `original_data`, `traces`, and `consensus`, returning `PlainTextResponse` with `Content-Disposition` attachment header.

### 1.3 Webapp Frontend (`Webapp/static/app.js`)
- **Canvas Scale:** `getCanvasScale()` reads computed CSS `matrix(...)`; `zoomInBtn` / `zoomOutBtn` adjust `currentScale` by `±0.1`.
- **NDJSON Stream Reader:** `handleFile(file)` posts `FormData` to `/analyze`, reads `res.body.getReader()` chunks with `TextDecoder`, splits on `\n` using a `buffer`, and dispatches UI updates for `agent_done` and `consensus` events.
- **Markdown-Lite Bubble Formatter:** `addBubble(text, type)` converts `**bold**`, `*italic*`, and `\n` into HTML inside `.bubble` elements and auto-scrolls `#chat-container`.
- **Reset Handler:** `window.addEventListener('keydown', ...)` triggers `location.reload()` on `Escape`.

### 1.4 CLI Demo (`cookbook/01-ai-agents-for-medical-diagnostics/run_demo.py`)
- Reads sample report `Medical Report - David Wilson - Alzheimer’s Disease.txt`.
- Uses `Engine` with `Cardiologist`, `Psychologist`, `Pulmonologist`, and `Synthesizer` (`show_log=True`).
- Writes formatted Markdown output to `cookbook/01-ai-agents-for-medical-diagnostics/results/Diagnostic_Report.md`.
