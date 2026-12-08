# High-Level Design (HLD)

**Project:** Octochains — Multidisciplinary Medical Diagnostics AI  
**Date:** 2026-12-09  

---

## 1. Architectural Overview
The system follows a **MapReduce-inspired Parallel Isolated Multi-Agent Architecture**:
1. **Map Phase (Parallel Isolated Specialists):** The raw medical report is broadcast simultaneously to independent domain agents. Each agent runs in its own isolated execution context with zero visibility into peer outputs, preventing confirmation bias and groupthink.
2. **Reduce Phase (Centralized Consensus Aggregator):** Once specialist reports return, a centralized aggregator (`MultidisciplinaryTeam` in Webapp, `Synthesizer` in CLI) reconciles findings into a unified clinical consensus.
3. **Interactive & Audit Layer:** The Webapp streams progress in real time to a DAG visualizer, persists session context for follow-up Q&A, and exports a compliance trace log.

## 2. System Context Diagram

```mermaid
flowchart LR
    User["User / Clinician Researcher"] -->|"Upload .txt / Chat"| UI["Browser UI (static/index.html + app.js)"]
    UI -->|"POST /analyze (NDJSON Stream)"| API["FastAPI Server (Webapp/main.py)"]
    UI -->|"POST /chat"| API
    UI -->|"GET /download_log/{id}"| API

    API -->|"Parallel Thread Executor"| C["Cardiologist Agent"]
    API -->|"Parallel Thread Executor"| P["Psychologist Agent"]
    API -->|"Parallel Thread Executor"| Pu["Pulmonologist Agent"]
    API -->|"Parallel Thread Executor"| N["Neurologist Agent"]

    C -->|"Isolated Report"| Agg["MultidisciplinaryTeam Aggregator"]
    P -->|"Isolated Report"| Agg
    Pu -->|"Isolated Report"| Agg
    N -->|"Isolated Report"| Agg

    C & P & Pu & N & Agg -->|"ChatCompletions API"| LLM["LLM Provider (Groq / OpenAI)"]
    API <-->|"Read/Write Session Context"| Store["In-Memory session_store"]
```

## 3. Execution Sequence

```mermaid
sequenceDiagram
    participant U as Browser UI
    participant F as FastAPI (/analyze)
    participant E as Thread Pool (4 Agents)
    participant L as LLM API (Groq/OpenAI)
    participant A as MultidisciplinaryTeam

    U->>F: POST /analyze (patient_report.txt)
    F->>E: Launch Cardiologist, Psychologist, Pulmonologist, Neurologist
    par Parallel Isolated Calls
        E->>L: Specialist Prompts
        L-->>E: Independent Assessments
    end
    loop As each agent finishes
        E-->>F: (role, result)
        F-->>U: NDJSON {"type": "agent_done", ...}
    end
    F->>A: Aggregate 4 specialist reports
    A->>L: AGGREGATOR_PROMPT
    L-->>A: Consensus Synthesis
    F->>F: Save to session_store[session_id]
    F-->>U: NDJSON {"type": "consensus", "session_id": ...}
```

## 4. Key Architectural Decisions
- **Thread-Level Isolation:** `octochains.engine.Engine` (and `Webapp/main.py` via `run_in_executor`) isolates each agent in its own thread; no shared message list exists between specialists.
- **Streaming NDJSON over Polling:** Streaming `/analyze` via `application/x-ndjson` updates the UI immediately as each specialist finishes without WebSocket complexity.
- **Provider Agnosticism:** Using `langchain_openai.ChatOpenAI` with configurable `base_url` and `model` decouples the orchestration layer from any single LLM vendor.
