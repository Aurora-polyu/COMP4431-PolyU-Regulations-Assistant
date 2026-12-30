# PolyU Academic Regulations Assistant

**Citation-grounded hybrid RAG chatbot and local MCP server for the PolyU 2026/27 Student Handbook.**

**Docs:** [Architecture](docs/architecture.md) | [MCP Setup](docs/mcp.md) | [Data & Indexing](docs/data-and-indexing.md) | [Evaluation](docs/evaluation/suggested-questions-2026-11-12.md) | [Testing](docs/testing.md) | [Roadmap](docs/roadmap.md)

Built for the COMP4431 group project, this assistant searches the [2026/27 Student Handbook for Taught Programmes](https://www.polyu.edu.hk/ar/docdrive/polyu-students/student-handbook/Student_Handbook_2026-27_English.pdf) using hybrid retrieval (**ChromaDB dense embeddings + BM25 via Reciprocal Rank Fusion**) and answers with verified passage citations and printed/PDF page numbers. Every regulation can be queried either through a **Streamlit web interface** or locally from AI coding agents via a **stdio MCP server**.

> [!IMPORTANT]
> **Unofficial student project — not affiliated with or endorsed by PolyU.** Answers may contain errors or omit conditions even when citations are shown. Always verify important policies against the official handbook and consult the responsible PolyU office.

---

## Motivation

- **Dense policy documents are hard to navigate:** The 137-page handbook spans 102 sections and complex procedural tables (e.g., deferment, subject withdrawal, appeals, credit limits), where keyword search alone often misses related rules.
- **Ungrounded LLM answers risk policy hallucinations:** Generic chat models frequently conflate outdated or generic university rules; retrieval + structured citation validation anchors every response to exact handbook passages and page numbers.
- **Reusable across humans and agents:** Packaging the same manifest-verified hybrid index behind both a Streamlit UI and a local read-only MCP server supports interactive student queries as well as agentic workflows without hosting student data.

---

## Architecture

```mermaid
flowchart LR
    PDF["2026/27 Handbook PDF<br/>(137 pages)"] --> Chunk["scripts/build_chunks.py<br/>186 chunks · 102 sections"]
    Chunk --> Index["scripts/build_index.py<br/>Chroma (BGE-small) + BM25<br/>+ SHA-256 Manifest"]

    Index --> Web["Streamlit App (app.py)<br/>Query Rewrite → RRF Retrieval<br/>→ LLM + Citation Check"]
    Web --> DB["SQLite (user_data.sqlite)<br/>Chats · Collection · Feedback"]

    Index --> MCP["Local MCP Server (mcp_server.py)<br/>search_handbook · get_section"]
    MCP --> Clients["Claude Desktop · Claude Code · Codex"]
```

- **Hybrid Retrieval (`src/retriever.py`):** Combines dense vector search (`BAAI/bge-small-en-v1.5` in ChromaDB) with lexical BM25 scoring via Reciprocal Rank Fusion (RRF). An index manifest binds the built index to the exact `data/chunks.jsonl` SHA-256 hash and embedding model revision.
- **Citation-Validated Generation (`src/conversation.py`, `src/citations.py`, `src/llm_client.py`):** Rewrites follow-up queries using recent conversation context, enforces structured outputs, validates every cited chunk ID against the retrieved set, and returns clarification or insufficient-evidence responses when support is lacking.
- **Streamlit Web App (`app.py`, `src/ui/`):** Includes suggested questions, expandable cited passages with printed/PDF page numbers, automatic SQLite chat history (`search`, `reopen`, `rename`, `delete`), a **Collection** bookmark/notes drawer with export, thumbs/issue **feedback** logging (`scripts/export_feedback.py`), and a two-step **Delete all my data** control.
- **Local MCP Server (`mcp_server.py`):** Exposes two read-only stdio tools — `search_handbook` (top-5 passages) and `get_section` (full section/chapter in handbook order) — requiring no hosted backend and no LLM API key. See [docs/mcp.md](docs/mcp.md).

---

## Corpus & Evaluation Snapshot

### Indexed Handbook Corpus (`data/chunks_stats.json`)

| Metric | Value |
| :--- | ---: |
| Source document | Student Handbook for Taught Programmes 2026/27 |
| Total PDF pages / Printed body pages | 137 / 117 |
| Extracted sections | 102 |
| Indexed chunks (target 100–450 words) | 186 |
| Total words (mean words / chunk) | 36,117 (194.2) |

### Real-Index Suggested-Question Check (`docs/evaluation/suggested-questions-2026-11-12.md`)

Evaluated on the real handbook index on **12 Nov 2026** (`PASS` = status `answered` and first cited chunk matches the expected handbook section; checks reported section match rather than exhaustive answer completeness):

| Regulation Domain | Tested Questions | Section-Match Pass | Expected Sections Verified |
| :--- | :---: | :---: | :--- |
| Pause or leave study | 3 | 3 / 3 | `4.H`, `4.I`, `4.L` |
| Exams and results | 3 | 3 / 3 | `6.I`, `6.G`, `6.C` |
| Subjects and retakes | 3 | 3 / 3 | `5.C`, `5.E`, `5.G` |
| Transcripts and certificates | 3 | 3 / 3 | `7.A`, `7.E` |
| Study load and registration | 3 | 3 / 3 | `5.A`, `4.K`, `5.H` |
| Campus services | 3 | 3 / 3 | `12.C`, `12.A` |
| **Total** | **18** | **18 / 18 (100%)** | **16 distinct sections** |

---

## Quickstart

### Local Python setup (Python 3.12)

You need **Python 3.12** and an API key for an OpenAI-compatible `/chat/completions` provider.

```sh
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Set `MODEL_API_KEY` in `.env` (default model: `deepseek-flash`). To use another compatible provider, also set `MODEL_BASE_URL` and `MODEL_NAME`.

Build the hybrid search index from the included chunks, then launch Streamlit:

```sh
python scripts/build_index.py --chunks data/chunks.jsonl --index-dir "$PWD/handbook-index"
export RETRIEVAL_INDEX_DIR="$PWD/handbook-index"
streamlit run app.py
```

The first index build downloads `BAAI/bge-small-en-v1.5`. Rebuild the index if you move or update `data/chunks.jsonl`, and set `RETRIEVAL_INDEX_DIR` in your shell before starting the app.

### Docker setup

The included `Dockerfile` pre-downloads CPU-only PyTorch and `BAAI/bge-small-en-v1.5` and pre-builds the index at image build time:

```sh
docker build -t polyu-regulations-assistant .
docker run --rm -p 8501:8501 \
  --env-file .env \
  -v "$PWD/userdata:/app/userdata" \
  polyu-regulations-assistant
```

### Local MCP server & feedback export

- **MCP integration (Claude Desktop, Claude Code, Codex):** Follow [docs/mcp.md](docs/mcp.md) to connect `mcp_server.py` over stdio using your local `handbook-index`.
- **Export local ratings and reports:**

  ```sh
  python scripts/export_feedback.py --out feedback.csv
  ```

---

## Repository Structure

```text
COMP4431-PolyU-Regulations-Assistant/
├── .streamlit/                 # Streamlit theme and app configuration
├── assets/                     # UI icons, PolyU logo SVG, and custom CSS
├── data/
│   ├── chunks.jsonl            # 186 reviewed handbook passages with page/section metadata
│   ├── chunks_stats.json       # Corpus summary statistics and source PDF SHA-256
│   ├── page_map.csv            # PDF-page to printed-page mapping
│   └── table_pages.csv         # Detected handbook table locations
├── docs/
│   ├── architecture.md         # End-to-end RAG, storage, and citation flow
│   ├── data-and-indexing.md    # Chunk extraction, validation, and index manifest workflow
│   ├── mcp.md                  # Local MCP server setup for Claude Desktop / Code / Codex
│   ├── testing.md              # Automated test suite and manual verification guide
│   ├── roadmap.md              # Feature status and milestone notes
│   └── evaluation/             # Real-index section-match evaluation snapshot
├── scripts/
│   ├── build_chunks.py         # PDF extraction and reviewed table annotations
│   ├── validate_chunks.py      # Structural and hash validation against handbook PDF
│   ├── build_index.py          # ChromaDB + BM25 hybrid index builder with manifest
│   └── export_feedback.py      # Export locally stored feedback to CSV or JSONL
├── src/
│   ├── conversation.py         # Follow-up query rewrite, orchestration, and response checks
│   ├── retriever.py            # Hybrid vector + BM25 retrieval with RRF and manifest check
│   ├── citations.py            # Citation ID validation against retrieved passages
│   ├── llm_client.py           # OpenAI-compatible chat-completions client
│   ├── pdf_processor.py        # Handbook PDF parsing and page-number extraction
│   ├── chunker.py              # Section-aware chunking (100–450 words)
│   ├── appeal_table.py         # Structured handling for assessment appeal tables
│   ├── table_annotations.py    # Reviewed table fixes for complex handbook layouts
│   ├── contracts.py            # Shared typed data contracts
│   ├── suggested_questions.py  # Curated starter questions across regulation domains
│   ├── user_data.py            # Transactional SQLite persistence for chats/collection/feedback
│   └── ui/                     # Modular Streamlit components (chat, sources, collection, feedback)
├── tests/                      # 16 pytest modules covering pipeline, retrieval, UI, DB, and MCP
├── app.py                      # Streamlit web application entry point
├── mcp_server.py               # Local read-only stdio MCP server
├── Dockerfile                  # Self-contained container with pre-built retrieval index
├── requirements.txt            # Pinned Python dependencies
└── LICENSE                     # MIT License
```

---

## Testing & Troubleshooting

Place the official handbook PDF at `data/handbook.pdf` (optional — PDF-dependent tests skip cleanly when absent) and run:

```sh
python -m pytest -q -rs
```

The test suite uses test doubles and temporary files, so it requires no live LLM API calls.

- **Index not found / manifest mismatch:** Verify `RETRIEVAL_INDEX_DIR` points to the absolute path of your built index, and rebuild via `scripts/build_index.py` if `data/chunks.jsonl` changed.
- **Provider errors:** Check `MODEL_API_KEY`, `MODEL_BASE_URL`, `MODEL_NAME`, and network connectivity.
- **Clear local data:** Use **Delete all my data → Confirm delete** in the sidebar to wipe chats, saved Collection items, and feedback from `data/user_data.sqlite`.

---

## Limitations

- **Citation check ≠ factual guarantee:** Validating that cited chunk IDs came from the retrieved set prevents fabricated IDs, but does not guarantee retrieval completeness or full legal/policy accuracy.
- **Edition-specific extractor:** `scripts/build_chunks.py` and reviewed table annotations are tailored to the 2026/27 Student Handbook edition; later editions require separate review.
- **External LLM provider:** In the Streamlit app, user questions, recent conversation history, and retrieved passages are sent to the configured model provider (the local MCP server requires no external API).
- **Table extraction caveats:** Complex multi-column PDF tables can lose layout cues; verify tabular conditions directly against the official handbook pages.

---

## License

Released under the [MIT License](LICENSE).
