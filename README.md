<div align="center">

# Dev

### AI Engineer · LLM Systems · Retrieval · Inference

I build LLM systems that can be checked: grounded answers with citations, agents that run inside explicit state graphs,
and benchmarks that report their limits as well as their results.

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://github.com/Dev048?tab=repositories&language=python)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](#tech-stack)
[![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)](#tech-stack)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)](#tech-stack)
[![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logoColor=white)](#tech-stack)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)](#tech-stack)

</div>

---

## What I work on

- **Grounded retrieval and RAG:** hybrid BM25 + dense search, rank fusion, reranking, citation checks, and refusing when the evidence is not there.
- **Agent orchestration:** multi-agent workflows in LangGraph where the graph controls the flow and agents do bounded, structured work.
- **LLM inference performance:** speculative decoding, prompt lookup decoding and quantization, measured on small consumer GPUs.
- **Evaluation:** eval sets with trap and unanswerable questions, injected-error tests for verifiers, held-out splits, and reported failure cases.
- **AI infrastructure:** MCP servers, FastAPI backends, vector stores, Docker deployments and Prometheus metrics.

---

## Featured projects

### 💊 [LabelCheck](https://github.com/Dev048/labelcheck): cited Q&A over FDA drug labels · [**live demo**](https://labelcheck-w975.onrender.com)

Answers questions about 20 FDA drug labels using only retrieved label text. Every answer sentence cites its source passage
and must pass word, number, qualifier, negation and drug-name checks, or it is dropped. Questions the labels don't answer are refused.

- **40/40** correct refuse-or-answer decisions · **12/12** unanswerable questions refused · **29/29** corrupted numbers caught by the verifier
- Extractive mode needs no LLM or API keys (p50 3.3 ms per question); optional LLM mode with an LLM judge
- `Python` `FastAPI` `BM25` `Docker` `Render`

### ⚡ [SpecDecodeLab](https://github.com/Dev048/SpecDecodeLab): choosing an LLM decoding strategy per prompt

Benchmarks autoregressive, speculative (SmolLM-135M draft) and prompt lookup decoding for an INT8 SmolLM-1.7B on a
**4 GB RTX 3050**, then picks a strategy for each prompt from features measured before generation starts.

- Prompt lookup decoding reached up to **2.03× speedup** on repetitive logs with **zero extra VRAM**
- The adaptive selector reached a **1.34× mean speedup** over autoregressive decoding on 8 held-out prompts, within 22 ms of the hindsight oracle
- Reports its limits: the margin over fixed prompt lookup is about 5 ms, and 8 test prompts are too few for strong claims
- `PyTorch` `Transformers` `bitsandbytes` `CUDA`

### 🔎 [Agentic Competitive Intelligence](https://github.com/Dev048/AgenticCompetitiveIntelligence): evidence-grounded monitoring platform

Tracks competitor websites, pricing and release notes, and turns changes into recommendations that a person must
accept or reject. Each recommendation traces back through 10 provenance layers to the exact source chunk and URL.

- Agentic RAG with query decomposition, sufficiency checks and contradiction detection
- Hybrid retrieval: BGE-M3 dense + BM25 sparse, reciprocal rank fusion and a cross-encoder reranker
- Multi-tenant isolation, per-task LLM and token budgets, Prometheus metrics, `mypy --strict`
- `FastAPI` `PostgreSQL` `Qdrant` `Crawl4AI` `Docker`

### 🗂️ [Filesystem MCP Server](https://github.com/Dev048/filesystem-mcp-server): sandboxed file tools for AI agents

A Model Context Protocol server that exposes file and directory tools and resources to AI clients. Every path is
resolved and checked against the workspace root, which blocks directory traversal.

- `Python` `MCP`

---

## More projects

| Project | What it does | Stack |
|---|---|---|
| [Autonomous AI Research Lab](https://github.com/Dev048/autonomous-ai-research-lab) | Closed-loop research agents: hypotheses → experiments → evaluation → critique → next round, with LLM call budgets | LangGraph · Pydantic |
| [Iterative Deep Research Engine](https://github.com/Dev048/iterative-deep-research-engine) | Web search → fetch → chunk → embed → hybrid retrieval → rerank → answers with sources | FastAPI · Qdrant · Sentence Transformers |
| [AI Instruction Dataset Generator](https://github.com/Dev048/ai-instruction-dataset-generator) | Synthetic SFT data: topic expansion, JSON validation, deduplication and an LLM-as-judge quality filter | Python · LLM APIs |
| [AI Project Manager](https://github.com/Dev048/AI-project-manager) | Plan → execute with tools → reflect → replan loop for goal-driven tasks | LangGraph · tool calling |
| [Policy Impact Simulator](https://github.com/Dev048/policy-impact-simulator) | Economic, social, environmental and risk analysts run in parallel and an aggregator merges their reports | LangGraph · Groq |

---

## How I build

- **The graph controls execution.** Agents reason inside explicit state machines; they don't decide the control flow.
- **Deterministic where possible.** Hashing, deduplication, chunking and score fusion are plain code. LLMs handle the parts that need language understanding.
- **Every claim is grounded.** Answers cite their sources, and unsupported sentences are dropped instead of shown.
- **Measured, with limits reported.** Each result comes with its eval set and sample size, and with the cases where it falls short.
- **Reproducible.** Typed state (Pydantic), one-command Docker setup, and tests that make no real LLM calls.

---

## Tech stack

**Languages & backend:** Python · FastAPI · Pydantic · asyncio · SQLAlchemy

**LLM & agents:** LangGraph · tool calling · MCP · RAG · LLM-as-judge · OpenAI-compatible APIs (Groq)

**Retrieval:** Qdrant · BM25 · BGE-M3 · Sentence Transformers · cross-encoder reranking · reciprocal rank fusion

**ML & inference:** PyTorch · Hugging Face Transformers · bitsandbytes · speculative & prompt lookup decoding

**Infrastructure:** Docker · PostgreSQL · Prometheus · Render · pytest · mypy

---

## Currently exploring

- Evaluation frameworks and regression testing for LLM systems
- Tracing and observability for agent workflows
- Memory architectures for long-running agents
- Inference optimization on small GPUs

<div align="center">

<sub>Open to AI engineering roles and collaborations. The quickest way to reach me is an issue or discussion on any of my repositories.</sub>

</div>
