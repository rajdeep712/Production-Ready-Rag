# Enterprise Agentic RAG - Stage 6 (Evals)

[![Python](https://img.shields.io/badge/Python-3.12+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Streamlit](https://img.shields.io/badge/Streamlit-UI-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Qdrant](https://img.shields.io/badge/Qdrant-Vector%20DB-DC244C)](https://qdrant.tech/)
[![LangGraph](https://img.shields.io/badge/LangGraph-Agent%20Flow-121212)](https://www.langchain.com/langgraph)
[![NeMo Guardrails](https://img.shields.io/badge/NeMo-Guardrails-76B900)](https://github.com/NVIDIA/NeMo-Guardrails)

A production-style Agentic RAG system with safety guardrails, memory-aware orchestration, retrieval + reranking, and a full evaluation suite.

This project combines:

- FastAPI backend for query serving
- LangGraph planner/retriever/responder workflow
- NeMo Guardrails pre-checks (block jailbreak/off-topic)
- Qdrant semantic search + FlashRank reranking
- Streamlit chat app + Streamlit eval dashboard
- RAGAS-based quality metrics and guardrails scoring

## What This Project Does

- Answers enterprise technical questions from ingested documentation
- Distinguishes conversational follow-ups from retrieval-heavy queries
- Applies guardrails before expensive retrieval/generation
- Preserves user memory via thread-scoped conversation state
- Evaluates output quality and safety with a repeatable eval workflow

## System Architecture

### 1) End-to-End Application View

```mermaid
flowchart LR
		U[User] --> S[Streamlit Chat UI]
		S --> API[FastAPI /query]

		API --> G{NeMo Guardrails}
		G -->|Blocked| B[Safe Response]
		G -->|Passed| LG[LangGraph Agent]

		LG --> P[Planner Node]
		P -->|Conversational| RSP[Responder Node]
		P -->|Technical| RET[Retriever Node]
		RET --> Q[Qdrant Vector Search]
		RET --> FR[FlashRank Reranker]
		Q --> RET
		FR --> RET
		RET --> RSP

		RSP --> PK[Portkey Gateway]
		PK --> LLM[Groq-hosted LLM Route]
		RSP --> OUT[Final Answer + Sources]
		OUT --> API
		API --> S

		API -. traces .-> OBS[Logfire + LangSmith]
		S -. traces .-> OBS
```

### 2) Query Lifecycle (Detailed)

```mermaid
sequenceDiagram
		autonumber
		participant User
		participant UI as Streamlit UI
		participant API as FastAPI /query
		participant Rails as Guardrails
		participant Graph as LangGraph
		participant Qdrant
		participant Rank as FlashRank
		participant LLM as Portkey + LLM

		User->>UI: Ask question
		UI->>API: POST /query (q, thread_id)
		API->>Rails: guard(q)

		alt Guardrail Fired
				Rails-->>API: blocked + safe message
				API-->>UI: answer + status=blocked
		else Guardrail Passed
				API->>Graph: invoke(initial_state, thread_id)
				Graph->>Graph: planner decision

				alt Conversational
						Graph->>LLM: memory-based response
				else Technical
						Graph->>Qdrant: semantic retrieval
						Graph->>Rank: rerank retrieved chunks
						Graph->>LLM: context-grounded synthesis
				end

				LLM-->>Graph: final answer
				Graph-->>API: answer + plan + sources
				API-->>UI: JSON response
		end
```

### 3) Ingestion + Indexing Pipeline

```mermaid
flowchart TD
		A[DATA folder] --> B{File Type Router}
		B --> PDF[PDF Loader]
		B --> HTML[HTML Loader]
		B --> TXT[Text Loader]
		B --> OFF[Office Loader DOCX/PPTX]

		PDF --> EX[Extracted Text]
		HTML --> EX
		TXT --> EX
		OFF --> EX

		EX --> CH[Chunking ~1500 chars]
		CH --> SAVE[Save processed JSON metadata]
		CH --> EMB[Embeddings Gemini with fallback]
		EMB --> UPS[Upsert vectors into Qdrant]
```

## Core Components

| Area        | Responsibility                                        |
| ----------- | ----------------------------------------------------- |
| Backend API | Serves /query, /graph, startup initialization         |
| Agent Graph | Planner -> Retriever/Responder routing                |
| Guardrails  | Input safety checks and policy responses              |
| Retrieval   | Embeddings + vector search + reranking                |
| Ingestion   | Parse, chunk, embed, and index docs                   |
| Chat UI     | End-user conversational interface                     |
| Eval Suite  | Pipeline execution, guardrails metrics, RAGAS scoring |

## Evaluation Design

The evaluation flow is split into three practical stages:

1. Ground truth loading from golden_dataset.json
2. Live pipeline run against localhost:8000/query
3. Metric scoring:
   - Faithfulness
   - Answer Relevancy
   - Context Precision
   - Context Recall
   - Answer Correctness
   - Tool Correctness (Jaccard)

Guardrails evaluation is also included with TP/TN/FP/FN reporting and aggregate accuracy/precision/recall.

## Repository Layout

```text
app/
	agents/
		nodes/
	gateway/
	guardrails/
	ingestion/
	services/retrieval/
	main.py
evals/
	app.py
	pipeline.py
	guardrails_eval.py
	metrics.py
	golden_dataset.json
ui/
	app.py
DATA/
	true_data/
	noisy_data/
```

## Environment Variables

Create a .env file at project root and configure at least the following:

| Variable                | Purpose                                                 |
| ----------------------- | ------------------------------------------------------- |
| GEMINI_API_KEY          | Embedding generation                                    |
| QDRANT_CLUSTER_ENDPOINT | Qdrant URL                                              |
| QDRANT_API_KEY          | Qdrant API access                                       |
| GROQ_API_KEY            | LLM access                                              |
| GROQ_FALLBACK_API_KEY   | LLM fallback route                                      |
| PORTKEY_API_KEY         | Portkey gateway auth                                    |
| PORTKEY_CONFIG_ID       | Portkey routing config                                  |
| LOGFIRE_TOKEN           | Observability tracing                                   |
| LANGSMITH_API_KEY       | LangSmith tracing                                       |
| LANGSMITH_PROJECT       | LangSmith project name                                  |
| LANGSMITH_ENDPOINT      | LangSmith endpoint                                      |
| JUDGE_GROQ              | Eval judge key (optional fallback to GROQ_API_KEY)      |
| BACKEND_URL             | Optional UI override, defaults to http://localhost:8000 |

## Small Local Run Guide

1. Install dependencies

```bash
pip install -r requirements.txt
```

2. Ingest documents into Qdrant

```bash
python -m app.ingestion.processor DATA --wipe
```

3. Start backend API

```bash
uvicorn app.main:app --reload --port 8000
```

4. Start chat UI (new terminal)

```bash
streamlit run ui/app.py
```

5. Start eval UI (optional, new terminal)

```bash
streamlit run evals/app.py
```

You now have:

- API at http://localhost:8000
- Chat UI via Streamlit local URL
- Evaluation dashboard via Streamlit local URL
