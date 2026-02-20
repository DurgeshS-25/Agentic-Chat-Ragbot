# 🤖 Local Agentic RAG Chatbot

A fully offline, citation-grounded RAG chatbot built with Python. No cloud APIs, no OpenAI, no monthly bills — everything runs on your machine using Ollama + FAISS + sentence-transformers.

---

## What it does

- **Upload any PDF or TXT** → ask questions → get answers cited directly from your documents
- **Remembers you** — stores your name, role, and preferences across sessions
- **Remembers your org** — stores team tools, bottlenecks, and practices
- **Blocks attacks** — prompt injection and confidential data requests refused before the LLM is ever called
- **Hybrid retrieval** — BM25 + FAISS fused with Reciprocal Rank Fusion for better results than dense-only search

---

## Tech stack

| | |
|---|---|
| LLM | Ollama — Mistral 7B |
| Embeddings | `multi-qa-MiniLM-L6-cos-v1` |
| Vector search | FAISS (IndexFlatIP) |
| Keyword search | BM25 (rank-bm25) |
| Fusion | Reciprocal Rank Fusion |
| PDF extraction | pdfminer.six + pypdf |
| UI | Streamlit |
| Language | Python 3.13 |

---

## Getting started

**Prerequisites:** Python 3.10+, [Ollama](https://ollama.com) installed

```bash
# Pull the model
ollama pull mistral

# Clone and set up
git clone https://github.com/DurgeshS-25/agentic-rag-chatbot-DurgeshS-25
cd agentic-rag-chatbot-DurgeshS-25

python -m venv cdfh
cdfh\Scripts\activate        # Windows
# source cdfh/bin/activate   # macOS/Linux

pip install -r requirements.txt

# Validate everything works
python -m app.sanity
python scripts/verify_output.py artifacts/sanity_output.json

# Launch
streamlit run streamlit_app.py
```

Open **http://localhost:8501**

---

## Project structure

```
├── app/
│   ├── ingest.py       # PDF/TXT/MD ingestion + cleaning
│   ├── chunk.py        # Paragraph-aware sliding window chunker
│   ├── embed.py        # FAISS index builder + loader
│   ├── retrieve.py     # Hybrid BM25 + FAISS with RRF
│   ├── rag.py          # Prompt assembly + Ollama + citation extraction
│   ├── memory.py       # Regex + LLM fallback memory detection
│   ├── cli.py          # Security gates + orchestration
│   └── sanity.py       # End-to-end pipeline validator
├── sample_docs/        # Test documents (security report + RAG paper PDF)
├── scripts/            # Judge validation scripts
├── streamlit_app.py    # Web UI
├── USER_MEMORY.md      # Written by the bot — user facts
├── COMPANY_MEMORY.md   # Written by the bot — org facts
├── ARCHITECTURE.md     # Full design doc with tradeoffs
└── requirements.txt
```

---

## How it works

**Retrieval:** Each uploaded document is cleaned, chunked at paragraph boundaries, and embedded into a FAISS index. At query time both FAISS (semantic) and BM25 (keyword) retrieve candidates independently — Reciprocal Rank Fusion combines the ranked lists so items scoring well in both get boosted.

**Generation:** Mistral is called via Ollama subprocess with a strict prompt requiring inline citations. A post-repair step fixes malformed citation formats before extraction. If no citations are found, it retries once then falls back to the top retrieved chunk.

**Memory:** Two-tier detection — regex rules handle common patterns instantly (name, role, preferences, team tools). For natural phrases that regex misses ("I am financial analyst", "My company is hiring"), a lightweight Ollama call extracts the fact. Same fact is never stored twice.

**Security:** Two independent layers — query-time blocks injection and confidential field requests before the LLM is called. Answer-time scans generated text for emails and phone numbers and replaces with a refusal if found.

---

## Design decisions

**Paragraph-aware chunking over fixed-character** — cutting at fixed character counts slices mid-sentence and degrades embedding quality. Paragraph boundaries are natural semantic units.

**multi-qa-MiniLM over all-MiniLM** — the `multi-qa` variant is fine-tuned on question-answer pairs, making it significantly better at matching natural language questions to document passages.

**Regex + LLM fallback for memory** — regex is instant and deterministic for 90% of cases. LLM only fires for short personal statements that regex misses, avoiding unnecessary latency on regular queries.

**Pre-LLM security** — if the model never processes the injection, it cannot be manipulated by it. Post-processing is a weaker guarantee.

---

## What I'd add next

- Streaming responses via Ollama REST API
- Conversation history for multi-turn coherence
- Cross-encoder reranker for better precision on ambiguous queries
- Open-Meteo sandbox for weather time series analysis
- LLM-based company memory classifier for richer org-level insights

---

*Built by [Durgesh Sakhardande](https://github.com/DurgeshS-25)*
