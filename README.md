# RAG Workflow Builder

**A visual prototype for configuring retrieval-augmented generation workflows, with a modular FastAPI backend.**

This project explores how non-developers can configure document-grounded AI workflows through an approachable interface. It was prototyped with Bolt.new and combines a JavaScript frontend with Python API services.

## What the project demonstrates

- Document upload and processing through a modular API.
- PDF text extraction, indexing and retrieval-oriented workflow execution.
- A frontend and backend separated into distinct components.
- REST endpoints, environment-based configuration and containerized development.

## Architecture

```mermaid
flowchart LR
  A[Visual workflow UI] --> B[FastAPI API]
  B --> C[Document ingestion]
  C --> D[Embedding and vector storage]
  D --> E[Retrieval and workflow service]
  E --> F[LLM integration]
  F --> A
```

## Repository guide

The application lives in the [RAG Workflow Builder](RAG%20Workflow%20Builder/) directory.

| Location | Purpose |
|---|---|
| [app/](RAG%20Workflow%20Builder/app/) | Python backend with routers, configuration and services |
| [frontend/](RAG%20Workflow%20Builder/frontend/) | User interface source |
| [requirements.txt](RAG%20Workflow%20Builder/requirements.txt) | Python dependencies |
| [Dockerfile](RAG%20Workflow%20Builder/Dockerfile) | Container configuration |
| [Backend README](RAG%20Workflow%20Builder/README.md) | Detailed setup, API endpoints and usage examples |

## Local exploration

From the repository root:

```bash
cd "RAG Workflow Builder"
python -m venv .venv
# Activate your environment, then:
pip install -r requirements.txt
cp .env.example .env
# Configure your own service credentials locally.
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

The documented API endpoints include `GET /api/health`, `POST /api/upload-doc`, `POST /api/index-doc` and `POST /api/run-workflow`. API docs are available at `http://127.0.0.1:8000/docs` when the backend is running. See the nested README for full configuration.

## Scope and next steps

This is a portfolio prototype, not a production deployment. External LLM and data services require appropriate configuration. Improve reliability with a documented end-to-end demo, automated API tests, retrieval-quality evaluation and deployment hardening.
