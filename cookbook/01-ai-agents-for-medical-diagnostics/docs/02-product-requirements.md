# Product Requirements Document (PRD)

**Product:** Octochains — AI Agents for Medical Diagnostics  
**Version:** 0.7.0  
**Date:** 2026-12-09  

---

## 1. Executive Summary
**Octochains Medical Diagnostics** is a clinical decision-support research demo that analyzes patient medical reports using **parallel, isolated specialist AI agents** instead of a single monolithic prompt or sequential agent chain. By isolating each medical specialist during initial analysis, the product prevents cognitive tunnel vision and "groupthink," then synthesizes all perspectives into a unified diagnostic consensus with an interactive follow-up assistant and downloadable audit log.

## 2. Target Users
- **AI Engineers & Researchers:** Evaluating parallel multi-agent architectures vs. sequential chains.
- **Healthcare Technology Evaluators:** Reviewing explainable, auditable AI diagnostic workflows (EU AI Act trace logging).
- **Clinical Informatics Prototypers:** Testing multidisciplinary triage and synthesis UX.

> **Disclaimer:** Research and educational demo only. Not intended for clinical use or as a substitute for professional medical advice.

## 3. Core User Stories & Features

| ID | Feature | User Story | Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **FR-1** | **Report Upload** | As a user, I can drag-and-drop or browse a `.txt` patient medical report to start analysis. | Dropzone accepts `.txt` files via click or drag-and-drop and immediately triggers `/analyze`. |
| **FR-2** | **Parallel Specialist Analysis** | As a user, I want Cardiologist, Psychologist, Pulmonologist, and Neurologist agents to analyze the report independently in parallel. | All 4 agents run concurrently; each node updates to `done` in real time as it finishes. |
| **FR-3** | **Live Pipeline Visualization** | As a user, I want to see animated data flow from the report to specialists and into the consensus node. | SVG phase-1 and phase-2 motion dots animate; zoom `+`/`-` and `ESC` reset work. |
| **FR-4** | **Multidisciplinary Consensus** | As a user, I want a synthesized final diagnosis highlighting the most likely health issues with supporting reasons. | `MultidisciplinaryTeam` aggregates all 4 reports and streams the consensus to the chat panel. |
| **FR-5** | **Interactive Follow-Up Chat** | As a user, I can ask follow-up questions about the diagnosis and specialist findings. | Chat input submits to `/chat` with `session_id` and displays grounded replies. |
| **FR-6** | **Compliance Trace Log Export** | As a user, I can download a full audit log of the input, individual agent traces, and final consensus. | `Download Trace Log` button appears on completion and downloads `octochains_trace_{session_id}.txt`. |
| **FR-7** | **CLI Batch Demo** | As a developer, I can run `run_demo.py` from the terminal to generate a Markdown diagnostic report. | Outputs structured terminal logs and writes `results/Diagnostic_Report.md`. |

## 4. Out of Scope (Current Release)
- Persistent database storage (currently in-memory `session_store` dictionary).
- Multi-user authentication / RBAC.
- Direct EHR/FHIR integration or PDF/DICOM parsing (`.txt` input only in current Webapp).
- Clinical certification (FDA/CE medical device clearance).
