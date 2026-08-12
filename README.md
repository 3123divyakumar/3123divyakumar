## Hi, I'm Divya 👋

Final-year **B.Tech (Electrical Engineering)** at **IIT Jodhpur**, graduating 2027.
I build **LLM systems** — retrieval, agents, and the evaluation harnesses that prove they work.

Currently looking for **AI/ML internships and 2027 new-grad roles**.

---

### 🔍 RAG Pipeline with Hybrid Search
**[→ repo](https://github.com/3123divyakumar/RAG-Pipeline-with-Hybrid-Search-Over-Internal-Docs)**

Hybrid-retrieval RAG built **from scratch, no LangChain** — dense embeddings + BM25 fused with
Reciprocal Rank Fusion, then cross-encoder reranking, over a 244-document corpus.

| Metric | Score |
|---|---|
| Retrieval hit@5 | **0.92** |
| Answer correctness | **0.83** (vs 0.80 dense-only) |
| Faithfulness | **0.84** |

Measured on a **53-question golden set** with a 5-metric eval harness. Every architecture
decision was chosen by measurement, not vibes — including a 3-way chunking comparison across
~10K chunks where recursive beat fixed-size by 7 points.

Per-claim citation verification with an LLM-as-judge, plus a confidence-gated refusal path that
rejected 4/4 unanswerable trap questions. FastAPI + React, single Docker image, 60 unit tests,
and a provider swap between a local 7B and a cloud 70B on one env var.

`Python` `FastAPI` `ChromaDB` `BM25` `Sentence-Transformers` `Docker` `React` `Ollama` `Groq`

---

### 🤖 Multi-Agent Task Orchestrator
**[→ repo](https://github.com/3123divyakumar/multi-agent-orchestrator)**

A supervisor–specialist–reviewer agent hierarchy on **LangGraph**. The supervisor decomposes
tasks into cycle-checked DAGs executed as parallel wavefronts; a reviewer gate caught **3/3
injected defects** in live evaluation.

- **Human-in-the-loop:** 5 escalation triggers mapped to 4 approval levels, with fail-closed timeouts
- **Two-tier memory:** Redis working memory + ChromaDB semantic memory with importance scoring and decay
- **Full observability:** OpenTelemetry spans persisted to Postgres, per-token cost accounting, and record/replay with divergence diffing
- **126 offline tests**, and it runs at **$0** on local models

`LangGraph` `Python` `FastAPI` `Redis` `PostgreSQL` `ChromaDB` `OpenTelemetry` `Docker`

---

### 💬 Gwen — Voice-First AI Companion
*Software Development Intern (AI/ML), OScode Solutions*

A voice-first mental-health companion supporting **9 Indian languages**. Cut voice response
latency **from ~5s to 1.2s** by streaming LLM replies sentence-by-sentence into a queued TTS
pipeline, so audio starts before the response finishes generating.

Also built a consent-gated long-term memory system with importance-weighted decay and retroactive
correction of misremembered facts.

`Node.js` `Express` `MongoDB` `Three.js` `Claude` `ElevenLabs`

---

### 🧳 Travel Companion
**[→ Play Store](https://play.google.com/store/apps/details?id=com.devluplabs.travel_companiion)** ·
**[→ repo](https://github.com/devlup-labs/travel_companion)** ·
**[→ my commits](https://github.com/devlup-labs/travel_companion/commits?author=3123divyakumar)**

Cross-platform trip-sharing app, built with Devlup Labs. I led the **request feature** —
mutual-consent contact exchange and secure request handling. **400+ registered users and 175+
downloads in month one**, sustaining a 5-star rating across 31 reviews.

`Flutter` `Firebase`

---

### Stack

**Languages** — Python · C++ · JavaScript · SQL · Dart

**AI/LLM** — RAG (hybrid retrieval, RRF, reranking) · Multi-agent systems · LLM-as-judge evaluation · Function calling · Embeddings & vector search

**Backend** — FastAPI · Express · PostgreSQL · Redis · MongoDB · ChromaDB · Docker · OpenTelemetry

---

📫 **3123divyakumar@gmail.com** · [LinkedIn](https://www.linkedin.com/in/divya-kumar-681645288/)
