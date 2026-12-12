<div align="center">

# 🏛️ Cayo Eduardo | AI Engineering Portfolio
### **Software Engineering | Generative AI Systems & LLMs**

[![GitHub](https://img.shields.io/badge/GitHub-CayoEsn-101828?style=for-the-badge&logo=github&logoColor=white)](https://github.com/CayoEsn)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-cayoeduardo-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/cayoeduardo)
[![Email](https://img.shields.io/badge/Email-cayoesn%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:cayoesn@gmail.com)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)

</div>

---

## 🎯 Portfolio Overview & Engineering Focus

I am a software engineer specializing in architecting, integrating, and optimizing **production-grade LLM systems, neural networks, MLOps, and LLMOps platforms**.

This portfolio brings together **14 complete, standalone engineering ecosystems** built from the ground up to solve core production challenges in applied AI:
- **Multi-Agent Orchestration & Distributed Protocols**: Strict finite state machines (FSMs), distributed FIPA Contract Net auctions, directed acyclic graphs (DAGs) with parallel wave execution, 2026 Model Context Protocol (**MCP SDK v2.3+**, **SEP-1865 `ui://` MCP Apps**, **Elicitation**, **SEP-1686 Durable Tasks**), and cryptographically tamper-evident execution logs.
- **Tri-Modal Agentic GraphRAG, Multi-Format OCR & Cognitive Memory**: LangGraph conversational orchestration unifying **OpenSearch** Apache 2.0 hybrid search (BM25 PT/EN + HNSW kNN), **Neo4j Community** 2-hop **GraphRAG** with community detection, **RapidOCR ONNX** & security-hardened recursive `.zip` ingestion across 7+ file formats, Weighted Tri-Modal RRF, O(N log K) min-heap reranking, **3-tier Cognitive Memory** (Redis short-term + PostgreSQL long-term + Ebbinghaus forgetting curve + SIMD NumPy MMR), **Arize Phoenix** OTel tracing, and automated 4-way RAG evaluation.
- **Factual Safety, Moderation & Guardrails**: Direct and indirect prompt-injection defense, Llama-Guard 3 risk classification, single-pass O(|T|) reversible PII redaction, and Base64 payload inspection.
- **Non-Autoregressive System-1 Neural Decision & Calibration**: Single-pass inference under 5 ms with zero metered output tokens, structured decision primitives (`choice`, `noul`, `score`), post-hoc RLCD calibration, and inline RAG verification (`JevEval`).
- **Level-2 MLOps & Open-Source Multimodal LLMOps**: End-to-end predictive and generative lifecycle governance unifying **Feast Feature Store**, **DVC/CML**, **MLflow**, **Apache Airflow**, **Kubeflow**, **Whisper ASR**, **ONNX Runtime**, and concurrent **Text, Audio, Image, and Video** fusion with cross-modal synergy detection, automated drift-triggered retraining, and FinOps/GDPR/LGPD governance.
- **Statistical Evaluation, Gold-Standard Post-Training (Fine-Tuning) & Deep Learning Fundamentals**: Atomic Claim Decomposition, inter-rater agreement via Cohen's Kappa, real end-to-end **DoRA + rsLoRA + NEFTune Completion-Only SFT → RPO-Stabilized DPO → GGUF `Q8_0` / Ollama** post-training with **89.87% prompt token compression** and **99.86% FinOps cost arbitrage**, plus from-scratch PyTorch Decoder-Only Transformers with Causal Self-Attention and Nucleus (Top-P) sampling.

---

## 📋 Master Summary of the 14 Ecosystem Repositories

| # | Repository | Architectural Domain | Key Algorithm / Data Structure | Core Stack |
| :---: | :--- | :--- | :--- | :--- |
| **01** | [**`llm-sales-agent`**](#11-llm-sales-agent) | Sales Agent & Strict FSM | Personalized PageRank O(V+E) & Sigmoid Utility | LangGraph, Mem0, Qdrant, FastAPI |
| **02** | [**`llm-antigravity-orchestrator`**](#12-llm-antigravity-orchestrator) | Agent Orchestration & AGY Runtime | Immutable SHA-256 Hash Chain & Async Hooks | Google AGY SDK, Gemini 1.5, FastAPI |
| **03** | [**`llm-a2a-protocol`**](#13-llm-a2a-protocol) | Distributed Agent-to-Agent Protocol | Multi-Attribute FIPA Contract Net Auction & TTL | FIPA ACL, Redis, CloudEvents, FastAPI |
| **04** | [**`llm-tool-calling`**](#14-llm-tool-calling) | Structured Tool Invocation | `graphlib` Topological DAG, Parallel Waves & Fail-Fast Skip | Tool Engine, OpenTelemetry, MLflow |
| **05** | [**`llm-mcp-platform`**](#15-llm-mcp-platform) | Full-Spectrum 2026 MCP Platform | Stateless Streamable HTTP, SEP-1865 `ui://` Apps, Resolve/Elicit DAG & OAuth 2.1 CIMD | Python MCP SDK v2.3+, FastAPI, Pydantic v2 |
| **06** | [**`llm-agentic-graphrag`**](#21-llm-agentic-graphrag) | Tri-Modal GraphRAG, OCR & Cognitive Memory | Tri-Modal RRF O(D+S+G+N log K), 2-Hop Cypher GraphRAG, Ebbinghaus Decay, SIMD MMR & Safe ZIP/ONNX OCR | OpenSearch, Neo4j, LangGraph, RapidOCR, FastEmbed, Phoenix, FastAPI |
| **07** | [**`llm-semantic-router`**](#22-llm-semantic-router) | Cascade Router & Semantic Cache | O(1) LRU Cache with TTL & BLAS Cosine Similarity | Qdrant, Cascade Routing, FastAPI |
| **08** | [**`llm-llmops`**](#31-llm-llmops) | Enterprise AI Gateway & LLMOps | O(1) Token Bucket, Circuit Breaker & Quality Gates | Langfuse, Token Bucket, FastAPI |
| **09** | [**`llm-guardrails-proxy`**](#32-llm-guardrails-proxy) | Factual Safety & Moderation | Single-Pass O(\|T\|) Regex, Atomic De-Anonymizer & Llama-Guard | Llama-Guard 3, PII Vault, FastAPI |
| **10** | [**`llm-eval-suite`**](#41-llm-eval-suite) | Offline Evaluation & LLM Judges | Atomic Claim Decomposition & Cohen's Kappa | RAGAS, DeepEval, G-Eval CoT, FastAPI |
| **11** | [**`llm-finetuning`**](#42-llm-finetuning) | Post-Training, Fine-Tuning & FinOps | DoRA + rsLoRA, NEFTune, RPO-DPO, MinHash LSH & GGUF `Q8_0` | PyTorch, PEFT, TRL, Ollama, MLflow |
| **12** | [**`llm-create-model`**](#43-llm-create-model) | Neural Networks & Pre-Training | Decoder-Only Transformer, Causal Attention & Top-P | PyTorch, RMSNorm, MLflow, FastAPI |
| **13** | [**`llm-jev-engine`**](#51-llm-jev-engine) | System-1 Neural Decision & Calibration | Choice/Noul/Score Primitives, RLCD Calibration & JevEval | NumPy SIMD, FastAPI, Pydantic v2, Prometheus |
| **14** | [**`llm-mlops-multimodal-platform`**](#61-llm-mlops-multimodal-platform) | Level-2 MLOps & Multimodal LLMOps | Feast PIT Join O(Q log M), PSI/KS Drift, LoRA & Audio/Video/ONNX Fusion | Feast, DVC/CML, MLflow, Airflow, Whisper, ONNX |

---

## 🏛️ Enterprise AI Ecosystem Topology

The diagram below illustrates how these 14 subsystems integrate to form a unified, production-ready enterprise AI platform:

```mermaid
graph TD
    Client([👤 API Consumer / Application]) --> LLMOpsGateway[🏆 08. llm-llmops<br/>Unified Gateway & Quality Gates]
    LLMOpsGateway --> Guardrails[🛡️ 09. llm-guardrails-proxy<br/>Llama-Guard + Single-Pass PII Vault]
    Guardrails --> Router[🔀 07. llm-semantic-router<br/>Cascade Selector + LRU Semantic Cache]
    Router --> JevEngine[⚡ 13. llm-jev-engine<br/>System-1 Decision Primitives + RLCD Calibration]

    subgraph "Core Agent Runtime, Protocols & Cognitive GraphRAG"
        Router --> SalesAgent[🤖 01. llm-sales-agent<br/>LangGraph + PPR Graph-RAG + FSM]
        Router --> Orchestrator[⚡ 02. llm-antigravity-orchestrator<br/>Google AGY SDK + SHA-256 Audit Chain]
        Router --> A2A[🌐 03. llm-a2a-protocol<br/>FIPA Contract Net + Weighted Utility]
        Router --> ToolCalling[🛠️ 04. llm-tool-calling<br/>DAG Topological Sorter + Wave Parallelism]
        Router --> MCPPlatform[🔌 05. llm-mcp-platform<br/>MCP v2.3+ + SEP-1865 Apps + OAuth 2.1 CIMD]
        Router --> GraphRAG[🧠 06. llm-agentic-graphrag<br/>OpenSearch Hybrid + Neo4j GraphRAG + OCR/ZIP + Ebbinghaus Memory]

        SalesAgent --> GraphRAG
    end

    subgraph "MLOps Level-2 & Multimodal Engines"
        Router --> OmniPulse[🎙️ 14. llm-mlops-multimodal-platform<br/>MLOps Level-2 + Multimodal Audio/Video/Vision LLMOps]
    end

    subgraph "Offline Evaluation & Post-Training (Fine-Tuning)"
        FineTuning[🔬 11. llm-finetuning<br/>DoRA/rsLoRA SFT → RPO-DPO → GGUF Q8_0 Ollama] --> Eval[📊 10. llm-eval-suite<br/>Atomic Claim Decomposition + Cohen's Kappa]
    end

    subgraph "Fundamentals & Model Pre-Training"
        CreateModel[🧠 12. llm-create-model<br/>Decoder-Only Mini-GPT PyTorch + Top-P Sampling]
    end
```

---

## 💎 Detailed Breakdown of the 14 Projects by Domain

---

### 🤖 1. Autonomous Agents, Tools & Multi-Agent Orchestration

---

#### 1.1 [**`llm-sales-agent`**](https://github.com/cayoesn/llm-sales-agent)
> **Conversational Sales Specialist Agent with Knowledge Graph and Strict FSM**

- 🎯 **What it does:** Drives complex end-to-end sales conversations (prospecting, discovery, proposal presentation, objection handling, and closing) while enforcing commercial approval policies so the model never hallucinates discounts or deviates from the sales funnel.
- ⚙️ **Architecture & Key Mechanisms:**
  - **Utility-Driven Discount FSM**: Enforces negotiation state transitions (*Prospecting → Discovery → Proposal → Objections → Closing*). During counter-offers, it models closing probability against gross margin impact to avoid unnecessary concessions.
  - **Graph-RAG with Personalized PageRank (PPR)**: Runs random walks with restart over a NetworkX product graph to surface the highest-relevance complementary items across the enterprise catalog.
  - **Episodic Customer Memory**: Continuously stores and retrieves customer profiles and interaction history via **Mem0** backed by **Qdrant** vector persistence.
- 🛠️ **Tech Stack:** Python 3.12, LangGraph, Qdrant, Mem0, NetworkX, FastAPI, Pydantic v2.

---

#### 1.2 [**`llm-antigravity-orchestrator`**](https://github.com/cayoesn/llm-antigravity-orchestrator)
> **High-Efficiency Agent Orchestrator with Google Antigravity SDK & Cryptographic Audit Chain**

- 🎯 **What it does:** Orchestrates autonomous agents executing long-running background workflows on the Google Antigravity SDK, delivering granular cost governance and tamper-evident audit logging.
- ⚙️ **Architecture & Key Mechanisms:**
  - **Cryptographic Audit Trail (SHA-256 Hash Chain)**: Links every token consumption record and cost event into a hash chain, enabling linear-time verification of log integrity.
  - **Asynchronous Interception Hooks**: Intercepts the agent lifecycle before and after every turn and tool invocation for inspection, policy enforcement, and preemptive cancellation.
  - **Reasoning Token Accounting**: Precisely separates input tokens, text generation tokens, and *thinking tokens* across models such as Gemini 1.5.
- 🛠️ **Tech Stack:** Python 3.12, Google Antigravity SDK, Gemini 1.5 Pro/Flash, FastAPI, OpenTelemetry, Langfuse.

---

#### 1.3 [**`llm-a2a-protocol`**](https://github.com/cayoesn/llm-a2a-protocol)
> **Distributed Agent-to-Agent Protocol with FIPA Contract Net Auction & Circuit Breaker**

- 🎯 **What it does:** Standardizes distributed communication and task delegation across independent autonomous agents through structured auctions with built-in fault isolation.
- ⚙️ **Architecture & Key Mechanisms:**
  - **Multi-Attribute FIPA Contract Net Auction**: The coordinator broadcasts Calls for Proposals (CFPs) and scores competing agent bids across confidence, historical reputation, latency, and cost.
  - **Automatic Bid Expiration (TTL)**: Discards stale bids that exceed the maximum time-to-live tolerance before auction close.
  - **Tri-State Circuit Breaker**: Tracks per-agent failure rates, automatically isolates degraded peers, and routes unprocessed messages to dead-letter queues (DLQ) for recovery.
- 🛠️ **Tech Stack:** Python 3.12, FIPA ACL, Redis Pub/Sub, W3C CloudEvents, FastAPI, Pydantic v2.

---

#### 1.4 [**`llm-tool-calling`**](https://github.com/cayoesn/llm-tool-calling)
> **DAG Execution Engine with Strict Validation & Distributed Tracing**

- 🎯 **What it does:** Resolves complex multi-step action plans produced by LLMs, compiling interdependent tool calls into a directed acyclic graph for safe concurrent execution.
- ⚙️ **Architecture & Key Mechanisms:**
  - **Topological DAG Scheduler (`graphlib`)**: Builds the dependency graph across tool invocations and dispatches independent nodes in concurrent asynchronous waves via `asyncio.gather`.
  - **Fail-Fast Skip Propagation**: Immediately aborts all downstream dependent tools if a required upstream tool fails, eliminating wasted compute and network round trips.
  - **Cycle Prevention**: Validates graph topology prior to execution to reject circular dependencies and infinite loops.
- 🛠️ **Tech Stack:** Python 3.12, `graphlib`, OpenTelemetry, MLflow, FastAPI, Pydantic v2.

---

#### 1.5 [**`llm-mcp-platform`**](https://github.com/cayoesn/llm-mcp-platform)
> **Full-Spectrum 2026 Model Context Protocol (MCP) Platform — SDK v2.3+, SEP-1865 `ui://` Apps, Multi-Round-Trip Elicitation & Zero-Trust OAuth 2.1**

- 🎯 **What it does:** Provides a progressive 6-level engineering reference, unified dual-era MCP server, programmatic v2 reference host/client, and interactive sandboxed web inspector covering every capability of the Model Context Protocol (`2026-07-28` stateless specification + `2025-11-25` backwards compatibility).
- ⚙️ **Architecture & Key Mechanisms:**
  - **6 Progressive Levels of MCP Primitives**: Covers foundational tools, UTF-8/binary resources, and multi-turn prompts; validated `outputSchema` (`structuredContent`), `ToolAnnotations`, **SEP-973** theme-aware icons, PNG/WAV multimodal blocks, `O(log N)` `bisect` completions, and HMAC-signed stateless pagination cursors; **Stateless Streamable HTTP** (`/mcp`) with `O(1)` `Last-Event-ID` SSE replay, live `subscriptions/listen` push invalidation, and dynamic tool hot-reloading (`list_changed`).
  - **Multi-Round-Trip Elicitation (`Resolve` + `Elicit`), SEP-1686 Durable Tasks & SEP-1865 MCP Apps**: Implements AES-GCM-sealed `InputRequiredResult` Form Elicitation, out-of-band URL Elicitation (`-32042`) for credential safety, durable background task state machines (`tasks/*`), and interactive **`ui://` HTML micro-applications (`text/html;profile=mcp-app`)** rendered inside a sandboxed `iframe` communicating via JSON-RPC `postMessage`.
  - **Zero-Trust Enterprise Security & Observability**: Exposes **SEP-2127** discovery cards (`/.well-known/mcp.json`), `server.json` registry manifests, **OAuth 2.1 + PKCE (`S256`) + HTTPS Client ID Metadata Documents (CIMD) + `403 insufficient_scope` Step-Up Authorization**, **SEP-414** W3C `_meta.traceparent` propagation, and an HMAC-SHA256 cryptographic audit chain.
- 🛠️ **Tech Stack:** Python 3.12, Official MCP Python SDK v2.3+, FastAPI, Pydantic v2, JSON-RPC 2.0, OAuth 2.1 PKCE/CIMD, Prometheus, Docker.

---

### 🔍 2. Tri-Modal Agentic GraphRAG, Cognitive Memory & Semantic Routing

---

#### 2.1 [**`llm-agentic-graphrag`**](https://github.com/cayoesn/llm-agentic-graphrag)
> **100% Open-Source Agentic Tri-Modal GraphRAG, Multi-Format ONNX OCR & 3-Tier Cognitive Memory Platform**

- 🎯 **What it does:** Unifies an autonomous **LangGraph** conversational agent with **short-term & long-term cognitive memory**, a **security-hardened 7+ format OCR & recursive `.zip` ingestion pipeline**, **OpenSearch Apache 2.0 hybrid search**, **Neo4j Community multi-hop GraphRAG**, full resource-level observability, and an automated **4-way RAG evaluation & ablation suite**—running entirely locally on CPU in ~2.6 GiB RAM.
- ⚙️ **Architecture & Key Mechanisms:**
  - **Multi-Format Ingestion & ONNX OCR Pipeline (`RapidOCR` + `ZipSafetyGuard`)**: Extracts and indexes **7+ extensions** (native & image-only scanned `.pdf`, `.png/.jpg/.tiff`, `.docx`, `.xlsx/.csv`, `.pptx`, `.md/.txt/.html`, and recursive `.zip` bundles containing nested documents/images) with in-memory guards against **Zip Slip**, **Zip Bombs**, and excessive nesting depth, plus layout-aware chunking with SHA-256 deduplication.
  - **Tri-Modal Hybrid Retrieval (OpenSearch BM25 + HNSW kNN + Neo4j GraphRAG)**: Combines Portuguese/English BM25 lexical search and **FastEmbed ONNX** (`multilingual-e5-small`) HNSW dense vectors in **OpenSearch 2.18** with **Neo4j** entity/relation extraction, modularity community detection, and 2-hop Cypher traversal—fused via **Weighted Tri-Modal RRF** O(D+S+G+N log K), async **HyDE**, O(N log K) min-heap reranking, and O(S log M) chronological compression.
  - **Dual-Layer 3-Tier Cognitive Memory (Redis + PostgreSQL + Ebbinghaus + SIMD MMR)**: Pairs per-session **Redis** working memory & O(1) LRU semantic caching with tenant-isolated **PostgreSQL** long-term memory (Episodic, Consolidated Insights + persistent `UserProfile`, and Global Principles), governed by the **Ebbinghaus Forgetting Curve** with spaced-repetition reinforcement and vectorized NumPy **MMR** diversification O(K * N).
  - **Audit-Grade Observability, Guardrails & 4-Way RAG Evaluation**: Instruments every LangGraph node, memory operation, OCR page, and retrieval channel via **OpenTelemetry -> Arize Phoenix**, **Prometheus**, pre-provisioned **Grafana** dashboards, and inline `telemetry_summary` payloads; defends against direct/indirect prompt injection & PII leaks; and ships a 10-case golden corpus benchmark verifying **1.0000 Recall@5**, **0.9333 MRR**, **0.9500 NDCG@5**, and **1.0000 Atomic Faithfulness** across `bm25_only`, `vector_only`, `hybrid`, and `tri_modal` modes.
- 🛠️ **Tech Stack:** Python 3.12, LangGraph, OpenSearch 2.18 (Apache 2.0), Neo4j 5.26 Community, PostgreSQL 16, Redis 7, RapidOCR ONNX, FastEmbed ONNX, Ollama (`qwen2.5:1.5b`), OpenTelemetry, Arize Phoenix, Prometheus, Grafana, FastAPI, Pydantic v2, Docker Compose.

---

#### 2.2 [**`llm-semantic-router`**](https://github.com/cayoesn/llm-semantic-router)
> **Cascade Semantic Router with Sub-5ms O(1) LRU Semantic Cache**

- 🎯 **What it does:** Classifies incoming request intent semantically to serve recurring queries immediately from cache or route them to the most cost-effective model capable of fulfilling the task.
- ⚙️ **Architecture & Key Mechanisms:**
  - **O(1) LRU Semantic Cache**: Serves semantically equivalent responses in under 5 ms with automatic eviction by recency or time-to-live (TTL).
  - **Cascade Model Routing**: Dispatches straightforward operational queries to smaller, lower-cost models while reserving frontier models for high-complexity analytical reasoning.
- 🛠️ **Tech Stack:** Python 3.12, Qdrant, FastAPI, Pydantic v2.

---

### 🛡️ 3. Security, Moderation & Enterprise AI Gateway (LLMOps)

---

#### 3.1 [**`llm-llmops`**](https://github.com/cayoesn/llm-llmops)
> **Enterprise LLMOps Gateway with O(1) Token Bucket, Circuit Breaker & Quality Gates**

- 🎯 **What it does:** Serves as the unified ingress gateway for enterprise LLM traffic, enforcing rate quotas, isolating upstream provider outages, and tracking real-time operational telemetry.
- ⚙️ **Architecture & Key Mechanisms:**
  - **O(1) Token Bucket Rate Limiter**: Enforces requests-per-minute (RPM) and tokens-per-minute (TPM) quotas with minimal compute overhead and zero database locking.
  - **Circuit Breaker with Safe Fallback**: Detects upstream latency spikes or error bursts and switches cleanly to safe fallback responses.
  - **Release Quality Gates**: Validates prompt revisions and model upgrades prior to production rollout to catch behavioral regressions and unexpected cost spikes.
- 🛠️ **Tech Stack:** Python 3.12, Langfuse, Prometheus, FastAPI, Pydantic v2.

---

#### 3.2 [**`llm-guardrails-proxy`**](https://github.com/cayoesn/llm-guardrails-proxy)
> **Production Security Proxy with Unified O(|T|) Regex, PII Vault & Llama-Guard 3**

- 🎯 **What it does:** Protects enterprise AI applications against adversarial prompt injection, accidental Personally Identifiable Information (PII) leakage, and unsafe or toxic outputs.
- ⚙️ **Architecture & Key Mechanisms:**
  - **Single-Pass PII Redaction**: Detects and replaces sensitive entities (tax IDs, credit cards, and email addresses) with opaque vault tokens in a single O(|T|) scan.
  - **Atomic Safe Restoration**: Re-hydrates protected tokens in the response returned to the caller without exposing raw PII to upstream model providers or logs.
  - **Llama-Guard 3 Moderation & Base64 Inspection**: Decodes obfuscated payloads and classifies prompts against Meta's standardized safety taxonomy.
- 🛠️ **Tech Stack:** Python 3.12, Llama-Guard 3, FastAPI, Pydantic v2.

---

### 📊 4. Offline Evaluation, Post-Training (Fine-Tuning) & AI Fundamentals

---

#### 4.1 [**`llm-eval-suite`**](https://github.com/cayoesn/llm-eval-suite)
> **Continuous Evaluation Framework with Atomic Claim Decomposition & Cohen's Kappa**

- 🎯 **What it does:** Measures factual accuracy and faithfulness across RAG pipelines and agentic workflows, pinpointing hallucinations and quantifying automated judge reliability.
- ⚙️ **Architecture & Key Mechanisms:**
  - **Atomic Claim Decomposition**: Breaks long-form answers into atomic factual statements and verifies whether each claim is directly supported by retrieved context.
  - **Inter-Rater Agreement (Cohen's Kappa)**: Quantifies true agreement across multiple automated LLM judges beyond chance coincidence.
  - **CI-Ready Reporting**: Outputs structured Markdown and JSON evaluation reports for continuous tracking in CI/CD pipelines.
- 🛠️ **Tech Stack:** Python 3.12, RAGAS, DeepEval, G-Eval CoT, FastAPI, Pydantic v2.

---

#### 4.2 [**`llm-finetuning`**](https://github.com/cayoesn/llm-finetuning)
> **Production-Grade Post-Training & FinOps Cost-Reduction Pipeline — DoRA/rsLoRA SFT → RPO-Stabilized DPO → GGUF `Q8_0` Ollama & Multi-Turn Agentic Benchmark**

- 🎯 **What it does:** Proves **FinOps via Fine-Tuning** end-to-end by baking e-commerce sales persona, product catalog, strict discount policies, structured JSON output contracts, and single-task focus directly into the weights of a compact local model (`Qwen2.5-0.5B-Instruct`) served via **Ollama**—eliminating bloated system prompts and frontier API inference costs.
- ⚙️ **Architecture & Key Mechanisms:**
  - **Curated Fictitious Data Factory & Zero-Leakage Gate**: Generates English single-turn and multi-turn e-commerce dialogues + `(chosen, rejected)` preference pairs curated with banded **MinHash LSH** O(N * K) deduplication, anti-loop filtering, SHA-256 manifests, and strict zero-leakage verification against 18 held-out agentic scenarios.
  - **Gold-Standard Post-Training Engine (`PEFT` + `TRL` + `MLflow`)**: Runs **DoRA + rsLoRA** across all 7 linear layers (`1.81%` trainable params), **NEFTune** ($\alpha=5.0$), and **Completion-Only Loss Masking** (`SFTTrainer`), followed by reference-free **RPO-Stabilized DPO** (`loss_type=["sigmoid", "sft"]`, fixing DPO likelihood displacement / EOS collapse), with deterministic **GRPO/RLVR** reward verifiers and automatic **4-bit NF4 QLoRA** on CUDA (plus native AVX2 FP32 auto-detection yielding a 261x CPU speedup over emulated BF16).
  - **Strict `Q8_0` Parity GGUF Export & Multi-Turn Agentic FinOps Benchmark**: Merges weights via `merge_and_unload()`, exports pure-Python `Q8_0` GGUF (`531 MB`) into Dockerized **Ollama**, and benchmarks 3 live arms (`Base + Fat Prompt` vs. `Base + Lean Prompt` vs. `Fine-Tuned + Lean Prompt`) at `temperature=0.0`—delivering **84.34% Overall Sales Score** (vs. **7.18%** Base Fat / **0.00%** Base Lean), **100% valid JSON** & **100% adversarial discount defense**, **89.87% prompt token reduction**, **3.69x faster TTFT**, and **99.86% projected cost savings** vs. frontier APIs (while transparently documenting over-refusal and catalog-staleness trade-offs).
- 🛠️ **Tech Stack:** Python 3.12, PyTorch, HuggingFace Transformers, PEFT (DoRA/rsLoRA), TRL (SFT/DPO/GRPO), GGUF (`llama.cpp`), Ollama, MLflow 3.x, FastAPI, Pydantic v2, Docker Compose.

---

#### 4.3 [**`llm-create-model`**](https://github.com/cayoesn/llm-create-model)
> **From-Scratch Decoder-Only Transformer (Mini-GPT) in PyTorch with Causal Attention & Top-P**

- 🎯 **What it does:** Implements a Decoder-Only Transformer from first principles in PyTorch, demonstrating deep mastery of causal self-attention internals and autoregressive decoding strategies.
- ⚙️ **Architecture & Key Mechanisms:**
  - **From-Scratch Decoder-Only PyTorch Architecture**: Custom implementation of Multi-Head Causal Self-Attention with triangular masking, Query/Key/Value projections, RMSNorm/layer normalization, and residual connections.
  - **Autoregressive Sampling Controls**: Supports **Top-P (Nucleus Sampling)**, **Top-K**, temperature scaling, and repetition penalties.
  - **Training & Checkpointing Pipeline**: Handles mini-batch loss computation, periodic weight checkpointing, and MLflow experiment tracking.
- 🛠️ **Tech Stack:** Python 3.12, PyTorch, MLflow, FastAPI, Pydantic v2.

---

### ⚡ 5. Non-Autoregressive System-1 Neural Decision & Statistical Calibration

---

#### 5.1 [**`llm-jev-engine`**](https://github.com/cayoesn/llm-jev-engine)
> **Single-Pass Non-Autoregressive System-1 Neural Decision Engine with RLCD Calibration & JevEval**

- 🎯 **What it does:** Replaces slow, expensive generative LLM (System-2) calls on routing, classification, factual verification, and scoring workloads with a single-pass non-autoregressive System-1 neural decision engine inspired by the Jev (`jev.dev`) architecture—delivering calibrated probability distributions in under 5 ms with zero metered output tokens.
- ⚙️ **Architecture & Key Mechanisms:**
  - **Three Native Single-Pass Primitives (`choice`, `noul`, `score`)**: Executes multi-class selection across 2–255 options (`choice`), binary propositional verification with 95% Wilson credible intervals (`noul`), and continuous ordinal rubric scoring across 2–10 levels with expected value and variance (`score`), eliminating JSON parsing failures and autoregressive decoding overhead.
  - **Post-Hoc RLCD Statistical Calibration**: Calibrates raw logits using numerically stable temperature scaling and Platt logistic scaling, minimizing Expected Calibration Error (ECE), Brier Score, and Negative Log-Likelihood via vectorized golden-section search in NumPy SIMD/BLAS.
  - **Shared-State Parallel Sampling & Confidence Gating**: Encodes input state once and evaluates multiple questions concurrently via `asyncio.gather` with an O(1) LRU cache, routing decisions through deterministic confidence gates (`AUTO_EXECUTE`, `FALLBACK_SYSTEM2`, or `ESCALATE_HITL`) backed by an HMAC-SHA256 hash-chained audit trail.
  - **Four Production Enterprise Workflows & Quantified Gains**:
    1. *AI Gateway & Hot-Path Cascade Routing*: Evaluates compute route, anti-jailbreak safety, and analytical complexity in under 3 ms, deflecting 65%–80% of trivial or adversarial traffic before hitting frontier LLMs (>340x speedup).
    2. *Confidence-Governed CRM & Support Ticket Triage*: Classifies support queue, SLA urgency, technical defect likelihood, and customer frustration in a single shared pass, cutting input token usage by 70% and eliminating 100% of output tokens.
    3. *`JevEval` — Production Inline Anti-Hallucination Judge for RAG Pipelines*: Replaces slow offline LLM-as-a-Judge checks with real-time inline verification (<3 ms) of context faithfulness, policy compliance, and answer quality before user delivery.
    4. *Unmetered-Output FinOps Benchmark Engine*: Simulates and audits enterprise-scale cost and latency savings in real time, demonstrating >99% net monthly inference cost reduction versus System-2 generative models.
- 🛠️ **Tech Stack:** Python 3.12, FastAPI, NumPy BLAS/SIMD, Pydantic v2, AsyncIO, Prometheus, Langfuse, Docker.

---

### 🎙️ 6. Level-2 MLOps & Open-Source Multimodal LLMOps (Audio, Video, Image & Text)

---

#### 6.1 [**`llm-mlops-multimodal-platform`**](https://github.com/cayoesn/llm-mlops-multimodal-platform)
> **OmniPulse AI Unified Enterprise Platform — Level-2 MLOps, Open-Source LLMOps & Multimodal Fusion (Text, Audio, Image & Video)**

- 🎯 **What it does:** Unifies three advanced stages of AI operations engineering—**Classical Level-2 MLOps**, **Self-Hosted Textual LLMOps**, and **Synchronized Multimodal LLMOps (Text, Audio, Image, and Video)**—into a single enterprise platform for omnichannel risk scoring, policy copiloting, and automated dispute inspection. Built 100% on open-source industry-standard tooling with 3D observability, GDPR/LGPD privacy governance, and continuous FinOps ROI enforcement.
- ⚙️ **Architecture & Key Mechanisms:**
  - **Pillar 1 — Classical Level-2 MLOps with Feast, DVC/CML, MLflow, Airflow & Kubeflow**: Manages dual-layer features through **Feast Feature Store** (*Offline Apache Parquet* with O(Q log M) binary-search point-in-time joins that prevent data leakage and training-serving skew, paired with a **Redis** *Online Store* for O(1) serving). Versions data and declarative pipelines with **DVC** (`dvc.yaml`, `params.yaml`) and automated **CML** pull-request reports; tracks experiments and ONNX artifacts in **MLflow** with lifecycle gates (`Staging`, `Production`, `Archived`) and Champion/Challenger A/B routing; orchestrates workflows via **Apache Airflow** and **Kubeflow Pipelines**; and monitors *Data Drift* (PSI and Kolmogorov-Smirnov test) and *Concept Drift* to trigger closed-loop automated retraining and promotion.
  - **Pillar 2 — Open-Source Textual LLMOps with Qdrant, Ollama/vLLM, RAGAS & LoRA/RLHF**: Implements versioned prompt registries and quantized checkpoint sharding planners (`FP16`, `INT8`, `INT4`), two-tier semantic caching (exact O(1) LRU + BLAS-vectorized cosine similarity), single-pass O(|T|) reversible PII redaction with anti-jailbreak and toxicity filters, hybrid dense/lexical RRF search in **Qdrant** with O(N log K) Top-K selection, inline **RAGAS** semantic evaluation (*Faithfulness*, *Contextual Relevance*, *Contextual Precision*, and *Answer Relevance*), and continuous low-rank adaptation (**LoRA**) driven by human preference pairs (**RLHF/DPO**).
  - **Pillar 3 — Concurrent Multimodal LLMOps across Audio, Image, Video & Text**: Executes non-blocking parallel ingestion and inference via `asyncio.gather`, combining:
    1. *Acoustic Pipeline (Audio MLOps)*: FFT spectral noise reduction, RMS normalization, voice activity detection (VAD), signal-to-noise ratio (SNR in dB), open-source **Whisper** ASR with per-utterance latency profiling, space-optimal dynamic programming Word Error Rate (WER), and voice biometric timbre anonymization gated by cryptographic GDPR/LGPD consent tokens.
    2. *Edge Vision & Video Pipeline (Vision & Video MLOps)*: Pre-decode decompression-bomb protection, intelligent video keyframe extraction blending uniform temporal sampling with L1 scene-change peaks, accelerated inference via **ONNX Runtime** with INT8 quantization profiling, IoU/mAP object-detection evaluation, and *Visual Data Drift* monitoring using Jensen-Shannon divergence over RGB histograms and Laplacian sharpness.
    3. *Cross-Modal Fusion & Synergy*: Projects all four modalities into a shared normalized semantic space, computes a multimodal synergy matrix to surface contradictions between spoken/written claims and visual photo/video evidence, evaluates **Multimodal RAGAS**, and streams real-time audiovisual inference over **WebSocket**.
  - **3D Observability, Time-Series Forecasting, K8s Autoscaling & FinOps**: Exports unified infrastructure, service, and statistical/semantic quality metrics via **OpenTelemetry**, **Prometheus**, and **Grafana** dashboards with Holt's linear trend forecasting; provides **Kubernetes** **HPA** and **VPA** manifests; includes end-to-end CI/CD workflows for **GitHub Actions**, **GitLab CI**, and **Jenkins**; maintains an immutable HMAC-SHA256 audit chain; and enforces FinOps guardrails against negative-ROI inference scenarios.
- 🛠️ **Tech Stack:** Python 3.12, FastAPI (REST & WebSocket), Feast, DVC & CML, MLflow, Apache Airflow, Kubeflow, ONNX Runtime, Whisper, Qdrant, Redis, Ollama/vLLM, OpenTelemetry, Prometheus, Grafana, Kubernetes (HPA/VPA), Docker Compose.

---

## 🛠️ Technical Skills & Engineering Domains Matrix

| Engineering Domain | Core Technologies, Frameworks & Protocols |
| :--- | :--- |
| **Level-2 MLOps & Multimodal LLMOps** | Feast Feature Store (Parquet & Redis PIT), DVC & CML, MLflow Registry, Apache Airflow, Kubeflow Pipelines, Whisper ASR (VAD/WER/SNR), ONNX Runtime INT8, Multimodal RAGAS |
| **System-1 Decision & Statistical Calibration** | Single-Pass Non-Autoregressive Inference (Jev), Choice/Noul/Score Primitives, RLCD Calibration (ECE/Brier/Platt), JevEval Inline RAG |
| **Agent Frameworks & Distributed Protocols** | Model Context Protocol (MCP SDK v2.3+, Streamable HTTP, SEP-1865 `ui://` Apps, SEP-1686 Tasks), Google Antigravity (AGY) SDK, LangGraph, FIPA Contract Net Protocol, W3C CloudEvents, Topological DAG Execution (`graphlib`), Mem0 |
| **Search, GraphRAG & Cognitive Memory** | OpenSearch 2.18 (BM25 + HNSW kNN + Hybrid Pipelines), Neo4j Community (Cypher Multi-Hop GraphRAG & Communities), PostgreSQL 16, Qdrant, Redis (Working Memory & Semantic Cache), RapidOCR & FastEmbed ONNX, HyDE, Tri-Modal RRF, Ebbinghaus Decay, Vectorized NumPy MMR |
| **Security, Moderation & Guardrails** | OAuth 2.1 + PKCE (`S256`) & CIMD Step-Up Auth, Llama-Guard 3, Reversible Single-Pass PII Vault, Anti-Jailbreak, Indirect Prompt-Injection Defense, Safe ZIP Guards & HMAC/SHA-256 Audit Chains |
| **Post-Training, Fine-Tuning & FinOps** | PyTorch, HuggingFace Transformers, PEFT (DoRA, rsLoRA, QLoRA NF4), TRL (Completion-Only SFT, RPO-DPO, GRPO/RLVR), NEFTune, GGUF (`llama.cpp`), Ollama, MinHash LSH Curation |
| **LLMOps, Evaluation & Observability** | 4-Way RAG Ablation (Recall@K/MRR/NDCG), RAGAS, DeepEval, G-Eval CoT, Atomic Claim Decomposition, Cohen's Kappa, Arize Phoenix, Langfuse, OpenTelemetry, MLflow, Prometheus, Grafana |
| **Software Engineering & Runtime** | Python 3.12, FastAPI (REST & WebSocket), Concurrent AsyncIO, Pydantic v2, PyTorch, NumPy BLAS/SIMD, Kubernetes (HPA/VPA), Docker & Docker Compose, Ruff, Mypy Strict |

---

<div align="center">
  <sub>Built by <b>Cayo Eduardo</b>.</sub>
</div>
