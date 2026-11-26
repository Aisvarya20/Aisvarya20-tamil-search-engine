# Bilingual Tamil & English Semantic Search Engine (RAG)

An offline, stateful multi-agent Retrieval-Augmented Generation (RAG) and bilingual semantic search engine supporting English and Tamil queries. Built with *LangGraph, **FastAPI, **FAISS, and **PyTorch*, it runs 100% locally on CPU—delivering zero external API costs, full data privacy, deterministic agent routing, dense vector retrieval, and abstractive summarization.

---

## 🎯 Executive Summary (Project Overview)

* *What It Solves:* Enables fast, private, and accurate semantic search and summarization across both Tamil and English domain documents without sending sensitive data to external cloud APIs.
* *Key Value:* 100% offline CPU execution, zero recurring token/API costs, bilingual Unicode script handling, and modular tool exposure via Model Context Protocol (MCP).

---

## 🧩 Project Stack & Component Breakdown

* *Agent Orchestration:* *LangGraph (StateGraph) & LangChain (LCEL)* — Manages stateful multi-agent routing, conditional decision edges, and automated query recovery loops (graph_agent.py).
* *LLM / Local NLP Models:* *Hugging Face Transformers (BART / DistilBERT) & Sentence-Transformers* — Runs 100% offline, CPU-optimized abstractive summarization (summarizer.py), semantic scoring, and bilingual text understanding.
* *MCP (Model Context Protocol):* *JSON-RPC Tool Interface (tools/list & tools/call)* — Exposes the local FAISS semantic search and summarization pipeline as standardized callable tools over stdio or SSE/HTTP for external AI hosts and agents.
* *Vector Database & Embeddings:* *FAISS (index.faiss) & Dense Vector Embeddings* — Indexes domain knowledge (knowledge.txt) into high-dimensional vectors (build_vector_vault.py) for sub-millisecond similarity retrieval across Tamil and English.
* *Backend & REST API:* *Python 3, FastAPI & Uvicorn* — Serves high-throughput asynchronous REST endpoints (app.py, main.py) with automatic OpenAPI/Swagger documentation (/docs).
* *Text Processing & Validation:* *Python Unicode Regex (re) & Pydantic* — Sanitizes mixed Tamil/English scripts, prevents malformed symbol crashes, and enforces strict JSON request/response schemas.
* *Observability, Testing & Profiling:* *Pytest, Stress Profiler & Runtime Audit Logs* — Validates search accuracy (test_agent.py, test_search_api.py, verify_search.py), benchmarks latency (stress_profiler.py), and logs state transitions (agent_runtime_audit.txt).
* *Compute & Runtime:* *PyTorch (CPU-Optimized Inference)* — Powers local neural network execution in network-isolated environments.

---

## 🏗️ Architecture Flow

text
[User Query (Tamil / English)]
              │
              ▼
[Linguistic Sanitization & Routing] ──► (Conditional Edge) ──► [Trigger Recovery]
              │
              ▼
[LangGraph Agent] ◄──► [MCP Tool Call (tools/list & tools/call)]
              │
              ▼
    [Vector Vault Node (FAISS)]
              │
              ▼
 [Local Transformer LLM (Summarizer)]
              │
              ▼
       [JSON Response]


---

## ⚙️ End-to-End Walkthrough: How Python & MCP Function

### 1. How the Python Backend Functions (4-Step Flow)
1. *API Layer (app.py):* FastAPI and Uvicorn receive the incoming POST /search JSON request and validate the input schema using Pydantic.
2. *Agent Routing & Sanitization (graph_agent.py):* LangGraph cleans the Tamil or English text using Unicode regex and decides the execution path—automatically triggering query recovery if the input is noisy.
3. *Vector Retrieval (build_vector_vault.py / index.faiss):* Python converts the clean query into dense vector embeddings and searches the local FAISS index to pull the closest matching facts from knowledge.txt.
4. *Local Summarization & Audit (summarizer.py):* A local Hugging Face Transformer model synthesizes the retrieved chunks into a concise answer, logs runtime telemetry to agent_runtime_audit.txt, and returns a 200 OK JSON response.

### 2. How MCP (Model Context Protocol) Is Called (3-Step Flow)
To make this search engine reusable by external AI assistants or multi-agent systems:
1. *Tool Discovery (tools/list):* The MCP Client connects to the Python MCP Server (via stdio locally or SSE/HTTP over a network) and fetches the schema of available tools (such as search_knowledge_base).
2. *Tool Invocation (tools/call):* When an AI agent needs domain knowledge, it sends a structured JSON-RPC tools/call request specifying the tool name and query argument ({"query": "..."}).
3. *Execution & Grounded Return:* The Python backend runs the FAISS/LangGraph pipeline and sends the retrieved, grounded context straight back to the MCP client.

---

## 🚀 Key Features

* *Stateful Multi-Agent Orchestration (graph_agent.py):* Uses a LangGraph StateGraph pipeline with conditional routing to sanitize inputs, trigger automated query recovery when needed, and execute vector retrieval.
* *Bilingual Semantic Vector Search (build_vector_vault.py, index.faiss):* Indexes domain knowledge (knowledge.txt) into dense vector embeddings for sub-millisecond semantic retrieval across Tamil and English queries.
* *High-Throughput REST API (app.py, main.py):* Exposes production endpoints via FastAPI and Uvicorn for low-latency search inference and document summarization (summarizer.py).
* *Runtime Observability & Stress Profiling (agent_runtime_audit.txt, stress_profiler.py):* Tracks execution paths, latency baselines, and agent state transitions in agent_runtime_audit.txt.

---

## ⚡ Quick Start

1. *Clone the repository:*
   bash
   git clone https://github.com
   cd Aisvarya20-tamil-search-engine
   

2. *Create a virtual environment and install dependencies:*
   bash
   python -m venv venv
   # On Linux/macOS:
   source venv/bin/activate
   # On Windows:
   venv\Scripts\activate

   pip install -r requirements.txt
   

3. *Build the FAISS vector index (if regenerating):*
   bash
   python build_vector_vault.py
   

4. *Start the FastAPI server:*
   bash
   uvicorn app:app --host 0.0.0.0 --port 8000 --reload
   

---

## 🧪 API Verification & Testing

### 1. Server Health Check (cURL)
Verify that the Uvicorn server and vector index are running cleanly:
bash
curl -X GET http://127.0.0

(You can also inspect the interactive Swagger UI at http://127.0.0docs)

### 2. Testing via Talend API Tester / Postman
To test bilingual semantic search and inference endpoints:
* *Method:* POST
* *Endpoint URL:* http://127.0.0search (or /query depending on your route in app.py)
* *Headers:*
  * Content-Type: application/json
  * Accept: application/json

*Example 1 — English Query Payload:*
json
{
  "query": "What is Retrieval Augmented Generation and how does semantic search work?"
}


*Example 2 — Tamil Query Payload:*
json
{
  "query": "செயற்கை நுண்ணறிவு என்றால் என்ன?"
}


* *Expected Response:* 200 OK with retrieved semantic chunks, confidence score, and summarized output.antic chunks, confidence score, and summarized output.
