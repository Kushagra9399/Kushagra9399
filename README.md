<img src="./assets/header.svg" width="100%" alt="Kushagra Prajapat: AI Systems and Backend Engineer. Build systems, not just demos." />

[Portfolio](https://kushagra-prajapat-portfolio.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/kushagra-prajapat-93107b271/) · [Email](mailto:kushagraprajapat9399@gmail.com) · Pune, India

## About

I build AI-powered backend systems in Python: agents that act through validated tools, pipelines that process documents concurrently, and the caching and memory work that makes them affordable to run.

I’m a GenAI Intern at Parallel Minds and a B.E. Information Technology student at IIIT Pune (2023–2027, CGPA 8.56/10).

```python
class KushagraPrajapat:
    role    = "AI Systems & Backend Engineer"
    builds  = ["agentic systems", "retrieval pipelines", "async backends"]
    cares   = ["architecture", "latency", "memory", "LLM cost"]
    open_to = ["AI Engineer", "GenAI Engineer",
               "Backend Engineer", "AI Software Engineer"]
    motto   = "Build systems, not just demos."
```

## Featured Engineering

### 01 · [Privacy-First Browser AI Agent](https://github.com/Kushagra9399/Privacy_Browser_Extension)

A Chrome extension and FastAPI service that runs multi-step browser tasks, with privacy processing done in the browser before the reasoning model sees the page.

```mermaid
flowchart LR
    A[Observe page] --> B[Detect and redact<br/>in the browser]
    B --> C[Reason<br/>FastAPI + Groq]
    C --> D[Validate target]
    D --> E[Execute action]
    E --> A
```

- Local PII detection (ONNX NER plus DOM and pattern rules) and face detection (YuNet)
- ONNX Runtime Web on WebGPU, with WASM fallback
- Session-scoped state, stable element references, and checks for stale targets and stalled progress

`JavaScript` `Python` `FastAPI` `ONNX` `WebGPU/WASM`

### 02 · [Agentic Commerce](https://github.com/Kushagra9399/AI-Commerce-Agent)

A conversational shopping agent that goes from product discovery to checkout, built in two variants.

- **Semantic catalogue:** [sentence-transformer embeddings searched with pgvector](https://github.com/Kushagra9399/AI-Commerce-Agent)
- **Live catalogue:** [Groq tool calling over SerpAPI results with a 24-hour cache](https://github.com/Kushagra9399/Agentic-E-Commerce), built with Pratik Patil
- **Guardrails:** orders require explicit buyer approval, which resets when the cart changes; Razorpay signatures are verified server-side

`Python` `FastAPI` `PostgreSQL` `pgvector` `Groq` `React`

### 03 · [MindGrade AI](https://github.com/Kushagra9399/MindGrade_AI)

Generates assessments, evaluates typed or image answers, and produces diagnostic learning reports.

Two implementations: the current TypeScript version on Gemini, and a [FastAPI + PostgreSQL version on AWS Bedrock](https://github.com/Kushagra9399/MindGrade_Final) with JWT auth, Alembic migrations, Docker setup and a pytest suite.

- Batched LLM calls with bounded concurrency and staggered workers
- Primary/fallback model routing with cooldown, exponential backoff and jitter

`TypeScript` `Express` `React` `Gemini` `FastAPI` `PostgreSQL` `AWS Bedrock`

### 04 · [RPL Skill Assessment](https://github.com/Kushagra9399/AI_Learning)

AI-assisted Recognition of Prior Learning for an electrician qualification, with a human assessor making the final decision. Built with Pratik Patil.

- Offline assessment and evidence capture using IndexedDB and a service worker
- Asynchronous jobs with status polling, persisted in SQLite
- Competency mapping, practical rubrics and assessor override

`Python` `FastAPI` `SQLite` `TypeScript`

**In progress:** [VoxBridge](https://github.com/Kushagra9399/VoxBridge), a desktop audio translation system. The Linux audio capture and voice activity segmentation layers are in the repository; speech recognition, translation and voice synthesis are planned.

## More Systems

| Project | What it does | Built with |
|---|---|---|
| [NumPy Next-Word Predictor](https://github.com/Kushagra9399/Neural-Network-Learning) | Neural network with hand-derived backpropagation, no deep learning framework | NumPy |
| [Court Judgement Assistant](https://github.com/Kushagra9399/Court_Judgement) | Processes case PDFs with chunked embedding retrieval, plus a verification screen | FastAPI, ChromaDB, sentence-transformers |
| [Multimodal AI Assistant](https://github.com/Kushagra9399/DataSmith_AI) | Detects intent across text, images, PDFs, audio and YouTube links, asking follow-ups when unclear | FastAPI, Groq |
| [AtomQuest](https://github.com/Kushagra9399/Goal_management) | Goal-setting and appraisal portal with JWT auth, audit records and exports | FastAPI, SQLAlchemy, React |

## How I Engineer

- **Validate before acting.** Model output is a proposal: check the target, require approval, verify the signature.
- **Bound the resources.** Concurrency limits, size-capped caches and backoff instead of unbounded fan-out.
- **Keep people in control.** Consequential decisions stay with the buyer or the assessor.

## Engineering Impact

Results from separate, project-specific work during internships. They are not universal benchmarks.

| Area | Change | Outcome |
|---|---|---|
| Backend execution | Async multi-worker processing | Memory 5.8 GB → 1.8 GB |
| Search caching | 50 MB LRU cache | Cache-hit latency 1 s → 10 ms |
| Data access | Scheduled database replication | Query latency 3–4 s → ~800 ms |
| Document matching | Comparison against 600+ raw-material standards | ~96% reported accuracy |

## Technical Stack

| Domain | Tools |
|---|---|
| **Languages** | Python, JavaScript/TypeScript, SQL, Java, C++ |
| **Backend** | FastAPI, REST APIs, AsyncIO, multithreading, webhooks |
| **AI** | Agentic workflows, tool calling, RAG, LangGraph, ONNX, Gemini, Groq, AWS Bedrock |
| **Data** | PostgreSQL, pgvector, ChromaDB, MySQL, SQLite, DuckDB |
| **Infrastructure** | Vertex AI, Amazon SQS, Docker, Linux, Git |

## Experience

**GenAI Intern · Parallel Minds** · June 2026 – Present
Document intelligence and supplier-specification comparison, asynchronous processing, Gemini on Vertex AI, Amazon SQS, and latency, memory and LLM-cost optimization.

**AI/ML Intern · Hanker Analytics** · January – June 2026
Python and FastAPI services, SQL data workflows, result caching that cut processing cost from $8–10 to $4–5 per run, and unit test coverage raised from 90% to 98%.

## Credentials

- **Certifications:** Google Cloud Professional Data Engineer · Oracle Cloud Infrastructure 2025 Generative AI and Data Science · Cisco Python Essentials 1 & 2 · Anthropic Introduction to MCP
- **Competitions:** AgentX Hackathon Winner · 3× Unstop Winner · Kaggle Top 200, Road Accident Risk Prediction
- **Problem solving:** [650+ LeetCode problems](https://leetcode.com/u/Kushagra_Prajapat/)
- **Scholarship:** Reliance Foundation Scholar, 2023
