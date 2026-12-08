# Backend Schema & API Specification

**Service:** FastAPI Backend (`Webapp/main.py`) + `octochains` Core Models  
**Date:** 2026-12-09  

---

## 1. Environment & Configuration Schema (`.env`)
| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `OPENAI_API_KEY` | Yes | `"your-key-here"` | API key for OpenAI or OpenAI-compatible provider (e.g., Groq `gsk_...`). |
| `OPENAI_API_BASE` | No | `None` | Custom base URL (e.g., `https://api.groq.com/openai/v1`). |
| `OPENAI_MODEL` | No | `"gpt-4o"` | Model identifier (e.g., `openai/gpt-oss-120b`). |

---

## 2. In-Memory Session Store Schema
`session_store: dict[str, dict[str, str]]` in `Webapp/main.py`:

```json
{
  "<uuid4-session-id>": {
    "original_data": "Raw UTF-8 text of the uploaded patient medical report",
    "traces": "--- Cardiologist ---\n...\n\n--- Psychologist ---\n...",
    "consensus": "Synthesized multidisciplinary diagnostic summary"
  }
}
```

---

## 3. REST & Streaming API Endpoints

### 3.1 `POST /analyze`
Runs all 4 specialist agents in parallel, streams completions as NDJSON, then runs `MultidisciplinaryTeam` synthesis.
- **Request:** `multipart/form-data` with field `file` (`UploadFile`, UTF-8 `.txt`).
- **Response:** `200 OK`, `Content-Type: application/x-ndjson` (streamed line by line):
  - **Event 1..N (`agent_done`):**
    ```json
    {"type": "agent_done", "role": "Cardiologist", "result": "<specialist assessment>"}
    ```
  - **Final Event (`consensus`):**
    ```json
    {"type": "consensus", "session_id": "<uuid4>", "consensus": "<synthesized diagnosis>"}
    ```

### 3.2 `POST /chat`
Answers a follow-up question grounded in the session's specialist traces and consensus.
- **Request:** `application/x-www-form-urlencoded` or `multipart/form-data`
  - `session_id: str` (required)
  - `message: str` (required)
- **Response (`200 OK`):**
  ```json
  {"reply": "<LLM response grounded in traces and consensus>"}
  ```
- **Error (`404 Not Found`):**
  ```json
  {"error": "Session not found"}
  ```

### 3.3 `GET /download_log/{session_id}`
Generates and downloads an EU AI Act compliance trace log.
- **Path Parameter:** `session_id: str`
- **Response (`200 OK`):** `text/plain` with header `Content-Disposition: attachment; filename=octochains_trace_{session_id}.txt`.
- **Error (`404 Not Found`):**
  ```json
  {"error": "Session not found"}
  ```

### 3.4 `GET /static/*`
Serves static frontend assets (`index.html`, `app.js`, `style.css`, `logo/logo.png`).

---

## 4. Core `octochains` Pydantic Models (`src/octochains/models.py`)
For core `Engine` / CLI workflows (`run_demo.py`):
- **`AgentReport`:** `agent_role: str`, `content: str`, `success: bool`, `error: Optional[str]`, `execution_time_ms: float`
- **`ConsensusReport`:** `final_output: Any`, `agent_reports: List[AgentReport]`, `total_execution_time_ms: float`, `metadata: Dict[str, Any]`
