# Octochains — AI Agents for Medical Diagnostics

You upload a patient's medical report (`.txt`), and a team of isolated specialist AI agents analyzes it in parallel and synthesizes a unified clinical consensus. You can watch each specialist finish live, ask follow-up questions in chat, and download an EU AI Act compliance trace log.

## What it is for

- Running parallel, isolated multidisciplinary medical report analysis (Cardiologist, Psychologist, Pulmonologist, Neurologist)
- Streaming real-time specialist progress and synthesized consensus to an interactive DAG UI
- Asking follow-up questions grounded strictly in the specialist traces and final consensus
- Exporting an auditable compliance trace log (`.txt`) per session

It is **not** a clinical diagnostic device and must not be used as a substitute for professional medical advice.

## Why it is built this way

| Choice | Reason |
|---|---|
| Parallel isolated agents | Specialists never see each other's outputs during analysis, preventing groupthink and confirmation bias |
| Centralized aggregator (`MultidisciplinaryTeam` / `Synthesizer`) | Reconciles independent specialist reports into one unified consensus |
| `asyncio.run_in_executor` + `as_completed` | Runs synchronous LLM calls concurrently across threads and streams each result the moment it finishes |
| NDJSON streaming (`application/x-ndjson`) | Updates the browser pipeline UI in real time without WebSocket overhead |
| In-memory `session_store` | Keeps patient report traces and consensus isolated per UUID `session_id` without disk persistence |
| OpenAI-compatible `ChatOpenAI` config | Reads `OPENAI_API_KEY`, `OPENAI_API_BASE`, and `OPENAI_MODEL` from `.env` so Groq or OpenAI works without code changes |

## High-level design (HLD)

```mermaid
flowchart LR
    U[Browser] -->|NDJSON| F[FastAPI :8000<br/>/analyze, /chat]
    F --> C[Cardiologist]
    F --> P[Psychologist]
    F --> Pu[Pulmonologist]
    F --> N[Neurologist]
    C & P & Pu & N --> Agg[Multidisciplinary Team]
    C & P & Pu & N & Agg --> L[LLM: Groq / OpenAI]
    F --> DB[(session_store)]
    F -.-> Log[EU AI Act Trace Log]
```

Agent loop:

```mermaid
flowchart LR
    A[Upload .txt Report] --> M[4 Parallel Agents]
    M -- stream agent_done --> S[Synthesize Consensus]
    S -- save session_id --> Done[Diagnosis, Chat & Trace Log]
```

## Low-level design (LLD)

### Backend (`cookbook/01-ai-agents-for-medical-diagnostics/`)

| File | Responsibility |
|---|---|
| `Webapp/main.py` | FastAPI app setup, specialist/aggregator classes, `/analyze`, `/chat`, `/download_log/{session_id}` |
| `Webapp/prompts.py` | Prompt templates for Cardiologist, Psychologist, Pulmonologist, Neurologist, Aggregator, and Chat |
| `run_demo.py` | CLI entry point using `octochains.engine.Engine` and `Synthesizer`; writes `results/Diagnostic_Report.md` |
| `src/octochains/engine.py` | Core `Engine` with `ThreadPoolExecutor` isolation and `NoValidReportsError` handling |
| `src/octochains/models.py` | Pydantic models (`AgentReport`, `ConsensusReport`) |

### Specialist agents

| Agent | Focus |
|---|---|
| Cardiologist | ECG, blood tests, Holter monitor, echocardiogram, arrhythmias, or structural heart issues |
| Psychologist | Mental health factors and counseling/therapy recommendations |
| Pulmonologist | Respiratory issues, pulmonary function tests, and imaging studies |
| Neurologist | Cognitive decline, nerve damage, migraines, and MRI/CT recommendations |

All 4 specialists run in parallel with zero peer awareness before `MultidisciplinaryTeam` synthesizes the final verdict.

### API

| Method and path | Purpose |
|---|---|
| `POST /analyze` | Upload `.txt` report, run 4 agents in parallel, stream completions + consensus as NDJSON |
| `POST /chat` | Ask follow-up questions using `session_id` and `message` (form data) |
| `GET /download_log/{session_id}` | Download the EU AI Act compliance trace log as `.txt` |
| `GET /static/index.html` | Serve the browser UI |

Stream events (`POST /analyze`):

| `type` | Fields |
|---|---|
| `agent_done` | `role`, `result` |
| `consensus` | `session_id`, `consensus` |

Chat response (`POST /chat`):

```json
{ "reply": "..." }
```

### Data model (`session_store`)

In-memory dictionary keyed by UUID v4 `session_id`:

`original_data` (raw report text), `traces` (formatted specialist outputs), `consensus` (synthesized diagnosis)

### Frontend (`Webapp/static/`)

| Path | Responsibility |
|---|---|
| `index.html` | Split-screen layout: SVG pipeline DAG canvas (left) and dropzone/chat panel (right) |
| `app.js` | Drag-and-drop upload, NDJSON stream reader, SVG phase animations, zoom (`+`/`-`), `ESC` reset, chat, log download |
| `style.css` | Theme styling, node states (`.pulse`, `.processing`, `.done`), tooltips, and responsive layout |

## Setup

### Requirements

- Python 3.9+
- An OpenAI or [Groq](https://console.groq.com) API key

### 1. Install

```powershell
cd "d:\health assistant AI\octochains"
python -m pip install -e ".[openai,dev]"
python -m pip install -r cookbook/01-ai-agents-for-medical-diagnostics/requirements.txt
```

Create `.env` in the project root:

```env
OPENAI_API_KEY=
# Optional: use Groq or any OpenAI-compatible endpoint
OPENAI_API_BASE=https://api.groq.com/openai/v1
OPENAI_MODEL=openai/gpt-oss-120b
```

### 2. Run the Web App

```powershell
cd "d:\health assistant AI\octochains\cookbook\01-ai-agents-for-medical-diagnostics\Webapp"
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

Open `http://127.0.0.1:8000/static/index.html` and drop a sample report from `cookbook/01-ai-agents-for-medical-diagnostics/medical_reports/`.

### 3. Run the CLI Demo

```powershell
cd "d:\health assistant AI\octochains"
python cookbook/01-ai-agents-for-medical-diagnostics/run_demo.py
```

### Checks

```powershell
cd "d:\health assistant AI\octochains"
python -m pytest
```

## Troubleshooting

| Problem | Fix |
|---|---|
| `429 - You have no credits remaining` | Check API billing/quota or switch `.env` to a Groq key with `OPENAI_API_BASE` |
| `404 - model does not exist` | Set `OPENAI_MODEL` in `.env` to a model enabled on your key (e.g., `openai/gpt-oss-120b`) |
| `FileNotFoundError` in `run_demo.py` | Run `run_demo.py` from the `octochains/` root directory, not inside `cookbook/` |
| `404 {"detail":"Not Found"}` at `/` | Open `/static/index.html` instead of `/` |
| `[Errno 10048]` port 8000 in use | Stop the existing `uvicorn` process or pass `--port 8001` |

## Known limitations

- **In-memory sessions only:** Restarting the server clears `session_store`, so previous `session_id` chat/log links return `404`.
- **Single-file `.txt` input:** The Webapp dropzone currently accepts plain `.txt` medical reports only.
- **No user authentication:** Anyone with access to the server URL uses the configured `.env` API key.

## Project Documentation

- [Technical Requirement Document](cookbook/01-ai-agents-for-medical-diagnostics/docs/01-technical-requirement-document.md)
- [Product Requirements](cookbook/01-ai-agents-for-medical-diagnostics/docs/02-product-requirements.md)
- [UI/UX Brief](cookbook/01-ai-agents-for-medical-diagnostics/docs/03-ui-ux-brief.md)
- [Backend Schema](cookbook/01-ai-agents-for-medical-diagnostics/docs/04-backend-schema.md)
- [High-Level Design](cookbook/01-ai-agents-for-medical-diagnostics/docs/05-high-level-design.md)
- [Low-Level Design](cookbook/01-ai-agents-for-medical-diagnostics/docs/06-low-level-design.md)
