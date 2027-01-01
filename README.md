# Job Assistant Agent

A Streamlit chat assistant ("Mark's Executive Assistant" in the UI) that
answers questions from uploaded internal PDFs and drafts formatted Word
documents. A LangChain tool-calling agent powered by Google Gemini decides
per message whether to search the document knowledge base, search the web,
check today's date, or generate a `.docx` memo/letter that you can download
from the sidebar.

## Features (wired in)

- **PDF knowledge base (RAG)** — upload PDFs in the sidebar; they are saved
  to `data/`, split into 1,000-character chunks (200 overlap), embedded
  locally with Hugging Face `all-MiniLM-L6-v2`, and stored in a persistent
  Chroma database (`chroma_db/`). Each upload batch **replaces** the
  previous knowledge base. Retrieval returns the top 10 chunks.
- **Tool-calling agent** (`src/rag_engine.py`) with four tools:
  - `internal_knowledge_base` — semantic search over the uploaded PDFs
  - `web_search` — DuckDuckGo search for general questions
  - `create_word_document` — builds a formatted memo/letter (Times New
    Roman 12pt, bold `To:`/`From:`/`Re:` header, centred subject,
    right-aligned signature) and forces the real current date, deleting any
    date the model wrote
  - `get_todays_date` — current date from the system clock
- **Downloadable output** — generated documents are saved to
  `data/agent_output_final.docx` and offered in the sidebar as
  `Internship_Memo.docx`.
- **Docker support** — `Dockerfile` + `compose.yaml` run the Streamlit app
  on port 8501 with `data/` and `chroma_db/` as volumes (see the caveat
  under Limitations before using them).

## Tech stack

- Python, Streamlit (UI)
- LangChain (tool-calling agent), Google Gemini (`gemini-flash-latest`,
  temperature 0) via `langchain-google-genai`
- Chroma vector store + local Hugging Face embeddings
  (`all-MiniLM-L6-v2`, downloaded on first use)
- `python-docx` for document generation, DuckDuckGo (`ddgs`) for web search

## Setup

Prerequisites: Python 3.11+ and a Google Gemini API key.

```bash
git clone https://github.com/MuhammadAbdulrehman-bit/Job-Assistant-Agent.git
cd Job-Assistant-Agent
python -m venv venv
# Windows: venv\Scripts\activate
# macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file in the repo root (`.env.example` shows the format;
`.env` is git-ignored):

```env
GOOGLE_API_KEY=your-gemini-api-key-here
```

## Run

```bash
streamlit run src/Dashboard.py
```

Then open the URL Streamlit prints (default `http://localhost:8501`),
upload policy PDFs in the sidebar, click **Save & Process Documents**, and
chat. Asking it to "write a memo…" triggers document generation; the
download button then appears in the sidebar.

The ingestion step can also be run standalone after placing PDFs in `data/`
manually:

```bash
python src/ingest.py
```

Docker (after fixing the Dockerfile filename issue noted below):

```bash
docker compose up --build
```

## Project structure

```text
src/Dashboard.py    Streamlit UI: chat, PDF upload, download button
src/rag_engine.py   Gemini agent + tool wiring + system prompt
src/agent_tools.py  Word-document, web-search, and date tools
src/ingest.py       PDF loading, chunking, embedding into Chroma
requirements.txt    Python dependencies (unpinned)
Dockerfile          Streamlit container image
compose.yaml        App service with data/chroma_db volumes, .env passthrough
.env.example        GOOGLE_API_KEY template
data/               Uploaded PDFs + generated .docx (created at runtime, git-ignored)
chroma_db/          Vector database (created at runtime, git-ignored)
```

## Environment variables

| Variable | Required | Purpose |
| --- | --- | --- |
| `GOOGLE_API_KEY` | Yes | Google Gemini API key used by the agent |

## Limitations / not wired in

- **Docker build is currently broken:** the `Dockerfile` copies
  `requirement.txt`, but the file was renamed to `requirements.txt`. Fix
  those two lines in the `Dockerfile` before `docker compose up`.
- **PDFs only.** The uploader label mentions Docx/Txt, but it accepts only
  `pdf`, and ingestion only scans `data/*.pdf`. Ingesting also wipes the
  existing vector store first — including when no PDFs are found.
- **No conversational memory.** Chat history is displayed in the UI but is
  not passed to the agent; each message is answered standalone.
- The persona is hard-coded ("Supervisor Mark, AI Department") in the
  system prompt, greeting, and signature logic — edit `src/rag_engine.py`
  and `src/agent_tools.py` to rebrand.
- Dependencies in `requirements.txt` are unpinned, and the code imports
  newer LangChain layout modules (e.g. `langchain_classic`), so a future
  LangChain release may break imports until versions are pinned.
- The sidebar download button appears whenever
  `data/agent_output_final.docx` exists, including a stale file from a
  previous session.
