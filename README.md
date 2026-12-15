# Engineering Document Intelligence

Find the passage behind an answer in an engineering manual. This FastAPI application combines keyword and vector search, returns citations and can decline questions when retrieval evidence is weak. By default it quotes the source. Generative answers require an explicitly configured provider.

![Document ingestion and retrieval architecture](docs/architecture.png)

[API guide](docs/API.md) · [Evaluation protocol](docs/EVALUATION.md) · [Dataset provenance](docs/DATASET.md) · [Third-party notices](docs/THIRD_PARTY_NOTICES.md)

## Try a question

Use Python 3.12 and PowerShell from the repository root. The first run needs network access for a public NIST handbook and the embedding model. No GPU or hosted LLM key is needed.

```powershell
py -3.12 -m venv .venv
$python = '.\.venv\Scripts\python.exe'
& $python -m pip install -e '.[test]'
if (!(Test-Path .env)) { Copy-Item .env.example .env }
```

Edit the local, untracked `.env`. Replace both example key values with distinct random strings, keeping the same tenant for the admin and viewer. The format is `key:tenant:role`. The indexer uses the first admin key.

```dotenv
APP_DATA_DIR=./data
RAG_API_KEYS=REPLACE_ADMIN:demo:admin,REPLACE_VIEWER:demo:viewer
DATABASE_URL=sqlite:///data/app.db
QDRANT_PATH=./data/qdrant
```

Leave `QDRANT_URL` unset for embedded storage. Keep demonstration keys off shared hosts.

```powershell
& $python scripts/download_data.py
& $python scripts/index_documents.py
& $python -m uvicorn app.main:app --reload
```

Open [the local app](http://127.0.0.1:8000), enter the viewer key and ask **What risks remain when using network isolation devices?** Compare the quoted text with its PDF page. Then ask about a topic outside the handbook and inspect whether the answer is withheld.

## How retrieval works

1. [Ingestion](app/ingestion.py) parses PDF or DOCX text and splits it into overlapping passages. Matching file hashes avoid repeat ingestion. Changed files can create new versions.
2. FastEmbed runs the BGE small English model on CPU. Qdrant holds vectors and passage metadata. [SQLAlchemy](app/db.py) stores documents, conversations, messages, feedback and audit events.
3. [Retrieval](app/retrieval.py) combines BM25 keyword matches and dense similarity using reciprocal rank fusion. The answer path prioritizes the leading BM25 passage and applies a similarity threshold.
4. The [answer provider](app/answering.py) attaches chunk references. For optional generation, configure `LLM_PROVIDER=openai-compatible` and supply `OPENAI_API_KEY` privately. Check document-sharing permissions before enabling any hosted provider.

## HTTP interface

Use the `X-API-Key` header for protected routes. See [OpenAPI](http://127.0.0.1:8000/docs) for payloads. Search and ask accept a body such as `{"query":"What is network isolation?","top_k":5}`.

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/health/live`, `/health/ready` | Process and dependency checks |
| GET | `/auth/whoami`, `/api/v1/documents` | Inspect identity and tenant inventory |
| POST | `/api/v1/documents/upload` | Admin multipart upload using `file` |
| POST | `/api/v1/search`, `/api/v1/ask` | Compare retrieved passages with a cited answer |
| GET | `/api/v1/conversations` | Review tenant history |
| POST | `/api/v1/feedback` | Record answer and citation feedback |
| GET | `/api/v1/admin/evaluations/summary` | Read saved evaluation results |
| POST | `/api/v1/admin/reindex` | Rebuild embeddings for current tenant chunks |

## Test and evaluate

Stop the server before opening the same embedded Qdrant store in another process. Run from the same PowerShell session.

```powershell
& $python -m ruff check app scripts tests
& $python -m pytest
& $python scripts/evaluate.py
```

Review the [question set](evaluation/questions.json) alongside the results. Check source relevance and abstention separately. A valid chunk identifier alone cannot establish that a generated sentence is correct.

## Container deployment and limits

Configure a new `POSTGRES_PASSWORD` and replace the sample API keys before starting Compose.

```powershell
docker compose config --quiet
docker compose up --build
```

Compose uses PostgreSQL and Qdrant services. Index the corpus in the target environment or upload the source through its admin UI. Check readiness and repeat the viewer query. Use HTTPS, persistent volumes and private database networking. Review [the source manifest](data/manifest.json) before redistributing any corpus material.

Scanned PDFs require an OCR step that is currently absent. DOCX citations lack stable page numbers. Evaluate a reranker on a separate question set before changing the ranking policy.
