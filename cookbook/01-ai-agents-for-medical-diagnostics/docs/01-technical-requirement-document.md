# Technical Requirement Document (TRD)

**Project:** Octochains — Multidisciplinary Medical Diagnostics AI  
**Version:** 0.7.0  
**Date:** 2026-12-09  

---

## 1. Purpose & Scope
This document defines the technical requirements for the **Octochains Medical Diagnostics AI** application, built on the `octochains` (`0.7.0`) parallel multi-agent orchestration framework and exposed via a FastAPI web backend and browser-based interactive DAG visualizer.

## 2. System Environment & Runtime Requirements
| Component | Requirement | Verified Configuration |
| :--- | :--- | :--- |
| **Language** | Python >= 3.9 | Python 3.15.3 (Windows) |
| **Core Framework** | `octochains` (`>=0.7.0`, `pydantic>=2.0.0`) | Editable install from `octochains/src` |
| **Web Server** | `fastapi`, `uvicorn`, `python-multipart` | `uvicorn main:app --host 127.0.0.1 --port 8000` |
| **LLM Integration** | `langchain_openai`, `openai>=1.0.0` | OpenAI-compatible ChatCompletions API (Groq / OpenAI) |
| **Config Management** | `python-dotenv` | Root `.env` (`OPENAI_API_KEY`, `OPENAI_API_BASE`, `OPENAI_MODEL`) |
| **Browser Frontend** | Vanilla HTML5, CSS3, ES6+ JavaScript, SVG | Served statically via FastAPI `/static` |

## 3. Functional Technical Requirements

### 3.1 Parallel Isolated Agent Execution
- **TR-01:** Specialist agents (`Cardiologist`, `Psychologist`, `Pulmonologist`, `Neurologist`) MUST execute in parallel without shared conversation history or cross-agent awareness.
- **TR-02:** In `Webapp/main.py`, synchronous `ChatOpenAI.invoke()` calls MUST be offloaded to thread executors via `asyncio.get_event_loop().run_in_executor(None, ...)` and awaited with `asyncio.as_completed(...)`.
- **TR-03:** In `octochains.engine.Engine`, parallel execution MUST use `ThreadPoolExecutor` with thread-level exception isolation so partial or total failures are captured cleanly.

### 3.2 Real-Time Streaming Protocol
- **TR-04:** `POST /analyze` MUST return `StreamingResponse` with `media_type="application/x-ndjson"`.
- **TR-05:** Each completed specialist agent MUST immediately emit a newline-delimited JSON event (`{"type": "agent_done", "role": ..., "result": ...}`) before all agents finish.
- **TR-06:** After all specialist reports are collected, `MultidisciplinaryTeam` MUST synthesize the consensus and emit `{"type": "consensus", "session_id": ..., "consensus": ...}`.

### 3.3 Session State & Audit Compliance
- **TR-07:** Each `/analyze` request MUST generate a UUID v4 `session_id` and store `original_data`, `traces`, and `consensus` in `session_store`.
- **TR-08:** `GET /download_log/{session_id}` MUST return a downloadable `.txt` compliance trace log (`Content-Disposition: attachment; filename=octochains_trace_{session_id}.txt`) containing input data, specialist traces, and final consensus.
- **TR-09:** `POST /chat` MUST answer follow-up questions grounded strictly in the stored `traces` and `consensus` for the given `session_id`.

### 3.4 Model-Agnostic Configuration
- **TR-10:** LLM clients MUST read `OPENAI_API_KEY`, `OPENAI_API_BASE` (optional), and `OPENAI_MODEL` (default `gpt-4o`) from environment variables so any OpenAI-compatible provider (e.g., Groq `https://api.groq.com/openai/v1` with `openai/gpt-oss-120b`) works without code changes.

## 4. Non-Functional Requirements
- **Latency & Concurrency:** Specialist wall-clock latency equals `max(agent_latencies)` rather than `sum(agent_latencies)`.
- **Error Handling:** Missing `session_id` on `/download_log/{session_id}` or `/chat` MUST return HTTP `404` JSON `{"error": "Session not found"}`.
- **Safety:** All UI and CLI outputs MUST display a non-clinical research disclaimer.
- **Testability:** Core `octochains` engine, presets, skills, conflict checker, and weighted synthesizer MUST pass `pytest` (`199 passed`).
