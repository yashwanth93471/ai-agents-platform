<div align="center">

# AI Agents Platform

### Web Search, PDF Question Answering & Document Intelligence

A modular FastAPI backend combining live web search and
retrieval-augmented generation with persistent vector storage,
citation checks and configurable LLM providers.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

**2 AI Agents · 7 REST Endpoints · 59 Test Functions**

[Getting Started](#getting-started) · [Architecture](#system-architecture) · [API Reference](#api-reference) · [Testing](#testing) · [Source Code](agent/)

</div>

---

## Overview

AI Agents Platform is a Python backend that provides two complementary
AI workflows through a single REST API.

The **Web Search Agent** retrieves information from live web sources
and generates answers with supporting references.

The **PDF RAG Agent** processes uploaded documents, generates local
embeddings, stores them in FAISS and retrieves relevant passages
for question answering and summarization.

The project focuses on both AI application development and backend
engineering, including request validation, dependency injection,
persistent storage, retry handling, rate limiting and automated testing.

---

## Project Highlights

| Capability | Implementation |
|---|---|
| AI agents | Web Search and PDF RAG |
| REST API endpoints | 7 |
| LLM providers | OpenAI and Anthropic |
| Embedding dimensions | 384 |
| Vector search | FAISS |
| Default retrieval size | Top 5 passages |
| Maximum PDF size | 25 MB by default |
| Document deduplication | SHA-256 content hashing |
| Citation checks | Index validation and cosine similarity |
| Test functions | 59 across 13 test modules |
| Deployment | Docker and Docker Compose |

---

## Core Features

### Web Search Agent

- Natural-language web search using Tavily.
- Advanced search depth.
- LLM-based answer generation.
- Structured answers, summaries and source references.
- Numbered inline citations.
- Configurable search result limits.
- Retry handling with exponential backoff.
- Per-IP request rate limiting.

### PDF RAG Agent

- PDF upload and validation.
- Text extraction with fallback processing.
- Sentence-aware chunking with overlap.
- Local embedding generation.
- Persistent FAISS vector indexing.
- Content-based document deduplication.
- Document-specific question answering.
- Document summarization.
- Citation confidence checks.
- Document listing and index deletion.

### Backend Engineering

- FastAPI REST endpoints.
- Pydantic request and response validation.
- Dependency injection.
- Configurable LLM providers.
- Centralized exception handling.
- Request ID propagation.
- Structured logging.
- Startup configuration checks.
- Health and storage status reporting.
- Docker-based deployment.
- Automated unit and API tests.

---

## System Architecture

The application separates HTTP endpoints, service orchestration,
agent logic and infrastructure components.

```text
                    Client
                       |
                       v
                FastAPI Backend
                       |
         Validation / Request IDs
         Rate Limits / Error Handling
                       |
          +------------+------------+
          |                         |
          v                         v
    Search Service              RAG Service
          |                         |
          v                         v
    Web Search Agent          PDF RAG Agent
          |                         |
    Tavily Search             PDF Processing
          |                    Text Chunking
          |                    Embeddings
          |                    FAISS Retrieval
          |                         |
          +------------+------------+
                       |
                       v
               LLM Client Layer
              OpenAI / Anthropic
                       |
                       v
          Structured API Responses
```

### Architecture Layers

| Layer | Responsibility |
|---|---|
| API | Request validation, routing and response serialization |
| Services | Application workflow orchestration |
| Agents | Web search and document intelligence |
| Infrastructure | Embeddings, vector storage and LLM integration |
| Utilities | Logging, citation checks and runtime validation |

This separation allows individual components to be tested independently
and external providers to be replaced without rewriting API routes.

---

## Agent Workflows

### 1. Web Search

```text
User Query
    |
    v
Request Validation
    |
    v
Rate Limit Check
    |
    v
Tavily Web Search
    |
    v
Source Filtering
    |
    v
Numbered Context Construction
    |
    v
LLM Answer Generation
    |
    v
Answer + Summary + Sources
```

The web search agent retrieves relevant web content and provides
the language model with numbered source passages.

The response includes generated text and structured source metadata
so callers can inspect the underlying references.

### 2. PDF Ingestion

```text
PDF Upload
    |
    v
File Validation
    |
    v
Content Hash Deduplication
    |
    v
PDF Text Extraction
    |
    v
Text Cleaning
    |
    v
Sentence-Aware Chunking
    |
    v
Local Embedding Generation
    |
    v
Persistent FAISS Index
```

When an identical PDF has already been indexed, the service returns
the existing document identifier instead of repeating extraction
and embedding generation.

### 3. PDF Question Answering

```text
User Question
    |
    v
Query Embedding
    |
    v
FAISS Similarity Search
    |
    v
Optional Document Filtering
    |
    v
Top-K Context Retrieval
    |
    v
LLM Answer Generation
    |
    v
Citation Confidence Checks
    |
    v
Answer + Sources + Citation Report
```

---

## Technology Stack

| Category | Technology |
|---|---|
| Language | Python |
| Backend | FastAPI, Uvicorn |
| Validation | Pydantic v2 |
| Configuration | Pydantic Settings, python-dotenv |
| LLM Integration | OpenAI SDK, Anthropic SDK |
| Search Provider | Tavily |
| PDF Processing | pdfplumber, PyPDF2 |
| Embeddings | Sentence Transformers |
| Embedding Model | all-MiniLM-L6-v2 |
| Vector Search | FAISS |
| Numerical Operations | NumPy |
| Retry Handling | Tenacity |
| Testing | pytest, pytest-mock, FastAPI TestClient |
| Containerization | Docker, Docker Compose |

---

## Engineering Decisions

### Provider-Independent LLM Integration

The application uses a shared LLM client interface with separate
provider implementations.

The active provider is selected through environment configuration.

This keeps provider-specific request handling separate from
web search and document retrieval logic.

Supported providers:

- OpenAI
- Anthropic

### Document Deduplication

Every uploaded PDF is identified using a SHA-256 hash of its contents.

Before processing a new upload, the application checks whether the
same content already exists in the vector store.

A duplicate upload returns the existing document identifier.

This avoids:

- Repeated PDF extraction.
- Unnecessary embedding generation.
- Duplicate vector entries.
- Repeated retrieval results from identical uploads.

### Sentence-Aware Chunking

Documents are divided into overlapping text passages while
respecting sentence boundaries where possible.

Default configuration:

| Parameter | Value |
|---|---|
| Chunk size | 800 characters |
| Chunk overlap | 120 characters |
| Minimum chunk length | 80 characters |

This approach balances context preservation and retrieval granularity
without requiring an additional semantic boundary detection model.

### Local Vector Embeddings

The platform uses:

```text
sentence-transformers/all-MiniLM-L6-v2
```

The embedding model generates 384-dimensional, L2-normalized vectors.

FAISS uses an inner-product index, which provides cosine similarity
ranking for normalized vectors.

The embedding model is loaded lazily and reused within the process.

### Persistent Vector Storage

The FAISS index and associated document metadata are persisted
to disk.

This allows previously indexed documents to remain available
after application restarts.

The current implementation uses local storage and a JSON metadata
sidecar, making it suitable for local and single-instance deployments.

### Citation Confidence Checks

The PDF question-answering workflow includes a post-generation
citation verification step.

The verifier:

1. Extracts numbered citation markers.
2. Checks citation indices against the retrieved passages.
3. Generates embeddings for the answer and cited passages.
4. Calculates cosine similarity.
5. Flags citations below the configured confidence threshold.

An illustrative citation report:

```json
{
  "cited_indices": [1, 2, 4],
  "invalid_indices": [],
  "low_confidence_indices": [4],
  "similarities": {
    "1": 0.81,
    "2": 0.74,
    "4": 0.21
  }
}
```

The default citation confidence threshold is `0.30`.

These checks identify potentially unreliable citations. They do
not independently establish factual correctness or guarantee that
every generated statement is supported by its cited passage.

### Request Tracing

The API uses request ID middleware to associate requests with
application logs.

Clients can provide an `X-Request-ID` header or allow the
application to generate one.

The request identifier is returned in the response headers,
helping correlate requests during debugging.

---

## Project Structure

```text
ai-agents-platform/
│
├── agent/
│   ├── embeddings/          # Local embedding generation
│   ├── llm/                 # LLM clients and prompt templates
│   ├── pdf_rag/             # PDF ingestion, QA and summarization
│   ├── retrieval/           # Document retrieval
│   └── web_search/          # Search and answer synthesis
│
├── api/
│   ├── routes/
│   │   ├── health.py        # Health endpoint
│   │   ├── pdf.py           # PDF and document endpoints
│   │   └── search.py        # Web search endpoint
│   ├── dependencies.py      # Dependency injection
│   ├── exceptions.py        # Error handling
│   ├── middleware.py        # Request ID middleware
│   └── schemas.py           # Request and response models
│
├── services/
│   ├── rag_service.py       # PDF workflow orchestration
│   └── search_service.py    # Search workflow orchestration
│
├── vectorstore/
│   ├── base.py              # Vector storage interface
│   └── faiss_store.py       # FAISS implementation
│
├── utils/
│   ├── citation.py          # Citation confidence checks
│   ├── logger.py            # Application logging
│   ├── pdf_utils.py         # PDF validation and persistence
│   ├── rate_limit.py        # Request rate limiting
│   ├── runtime.py           # Startup checks
│   └── text_cleaner.py      # Text normalization
│
├── tests/                   # Unit and API tests
├── data/                    # Vector index and metadata
├── uploads/                 # Uploaded PDFs
├── config.py                # Application settings
├── main.py                  # FastAPI entry point
├── demo.py                  # Demonstration script
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── .env.example
└── README.md
```

---

## Getting Started

### Prerequisites

- Python 3.11 recommended
- Git
- OpenAI or Anthropic API credentials
- Tavily API credentials for web search
- Docker and Docker Compose for containerized execution

The embedding model runs locally. Initial model loading may
require an internet connection to download model weights.

### 1. Clone the Repository

```bash
git clone https://github.com/yashwanth93471/ai-agents-platform.git

cd ai-agents-platform
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

**Windows PowerShell**

```powershell
.venv\Scripts\Activate.ps1
```

**Windows Command Prompt**

```cmd
.venv\Scripts\activate.bat
```

**Linux / macOS / Git Bash**

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Configure Environment Variables

Copy the example configuration.

**Linux / macOS / Git Bash**

```bash
cp .env.example .env
```

**Windows PowerShell**

```powershell
Copy-Item .env.example .env
```

Update `.env` with the appropriate configuration.

Example using OpenAI:

```env
LLM_PROVIDER=openai
LLM_MODEL=gpt-4o-mini

OPENAI_API_KEY=your_openai_api_key
TAVILY_API_KEY=your_tavily_api_key
```

Alternatively, configure Anthropic:

```env
LLM_PROVIDER=anthropic
LLM_MODEL=your_supported_anthropic_model

ANTHROPIC_API_KEY=your_anthropic_api_key
TAVILY_API_KEY=your_tavily_api_key
```

Use a model identifier supported by the configured provider
and your account.

Never commit real API keys or private environment files.

### 5. Start the Application

For local development:

```bash
python -m uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

### 6. Explore the API

| Resource | Local URL |
|---|---|
| Swagger UI | http://localhost:8000/docs |
| ReDoc | http://localhost:8000/redoc |
| Health Check | http://localhost:8000/health |
| OpenAPI Schema | http://localhost:8000/openapi.json |

Use Swagger UI to upload PDFs, execute requests and inspect
response schemas.

---

## Running with Docker

Configure `.env` before starting the application.

```bash
docker compose up --build
```

Run in detached mode:

```bash
docker compose up --build -d
```

Check the container status:

```bash
docker compose ps
```

View application logs:

```bash
docker compose logs -f
```

Stop the application:

```bash
docker compose down
```

The Docker Compose configuration mounts the following directories:

| Directory | Purpose |
|---|---|
| `./uploads` | Uploaded PDF files |
| `./data` | Persistent FAISS index and metadata |

The application does not currently implement authentication.
Run it in a trusted local environment and restrict network
access to the published container port.

---

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Application checks and index statistics |
| POST | `/search` | Search the web and generate an answer |
| POST | `/upload-pdf` | Upload and index a PDF |
| POST | `/ask` | Ask questions about indexed documents |
| POST | `/summarize` | Generate a document summary |
| GET | `/documents` | List indexed documents |
| DELETE | `/documents/{document_id}` | Remove a document from the index |

Examples below use Bash-compatible curl syntax.

### GET /health

Returns application metadata, startup checks and document
index statistics.

```bash
curl http://localhost:8000/health
```

The health response includes:

- Application version.
- Environment.
- Configured LLM provider.
- Vector store type.
- Dependency configuration checks.
- Indexed document and chunk counts.

Health status values:

| Status | Meaning |
|---|---|
| `ok` | Configured checks passed |
| `degraded` | A non-critical configuration check failed |
| `unhealthy` | A critical storage check failed |

The health endpoint uses cached startup checks when available.
It is not a live verification of every external provider.

---

### POST /search

Search the web and generate an answer using retrieved sources.

```bash
curl -X POST http://localhost:8000/search \
  -H "Content-Type: application/json" \
  -d '{
    "query": "What is retrieval augmented generation?",
    "max_results": 5
  }'
```

Request parameters:

| Parameter | Type | Required |
|---|---|---|
| `query` | String | Yes |
| `max_results` | Integer, 1–20 | No |

Response fields:

- `answer`
- `summary`
- `sources`

Each source includes a title, URL, snippet, index and
optional relevance score.

---

### POST /upload-pdf

Upload a text-based PDF for indexing.

Replace `document.pdf` with an existing local file.

```bash
curl -X POST http://localhost:8000/upload-pdf \
  -F "file=@document.pdf"
```

Illustrative response:

```json
{
  "document_id": "example-document-id",
  "filename": "document.pdf",
  "page_count": 12,
  "chunk_count": 48,
  "char_count": 32500,
  "deduplicated": false,
  "message": "PDF ingested and indexed successfully."
}
```

Uploading identical file content again returns the existing
document identifier with `deduplicated` set to `true`.

Save the returned `document_id` for subsequent requests.

---

### POST /ask

Ask a question using indexed PDF content.

Replace the example document identifier with the value returned
by the upload endpoint.

```bash
curl -X POST http://localhost:8000/ask \
  -H "Content-Type: application/json" \
  -d '{
    "query": "What are the main conclusions of this document?",
    "document_id": "example-document-id",
    "top_k": 5
  }'
```

| Parameter | Type | Required |
|---|---|---|
| `query` | String | Yes |
| `document_id` | String | No |
| `top_k` | Integer, 1–20 | No |

Omit `document_id` to search across the indexed collection.

The response includes:

- Generated answer.
- Whether retrieved context was used.
- Retrieved source passages.
- Citation confidence report.

---

### POST /summarize

Generate a summary of an indexed document.

```bash
curl -X POST http://localhost:8000/summarize \
  -H "Content-Type: application/json" \
  -d '{
    "document_id": "example-document-id"
  }'
```

The summarization workflow selects passages from the indexed
document and generates a condensed response.

---

### GET /documents

List currently indexed documents.

```bash
curl http://localhost:8000/documents
```

Each document record includes its identifier, filename and
indexed chunk count.

### DELETE /documents/{document_id}

Removes the specified document's chunks from the vector index.

The response reports the document identifier and number
of removed chunks.

This operation removes indexed content; it should not be
treated as guaranteed deletion of the original uploaded file.

---

## Configuration

Configuration is managed through [config.py](config.py)
and environment variables.

### LLM Configuration

| Variable | Default |
|---|---|
| `LLM_PROVIDER` | `openai` |
| `LLM_MODEL` | `gpt-4o-mini` |
| `LLM_TEMPERATURE` | `0.1` |
| `LLM_MAX_TOKENS` | `1024` |
| `LLM_REQUEST_TIMEOUT` | `60` |

### Retrieval Configuration

| Variable | Default |
|---|---|
| `EMBEDDING_MODEL` | `sentence-transformers/all-MiniLM-L6-v2` |
| `EMBEDDING_DIM` | `384` |
| `EMBEDDING_BATCH_SIZE` | `32` |
| `VECTOR_STORE` | `faiss` |
| `VECTOR_TOP_K` | `5` |
| `CHUNK_SIZE` | `800` |
| `CHUNK_OVERLAP` | `120` |
| `MIN_CHUNK_CHARS` | `80` |
| `CITATION_THRESHOLD` | `0.30` |

### Application Configuration

| Variable | Default |
|---|---|
| `MAX_PDF_SIZE_MB` | `25` |
| `RATE_LIMIT_ENABLED` | `true` |
| `RATE_LIMIT_SEARCH_PER_MINUTE` | `60` |
| `RATE_LIMIT_ASK_PER_MINUTE` | `60` |
| `RATE_LIMIT_UPLOAD_PER_MINUTE` | `10` |
| `LOG_FORMAT` | `text` |
| `STRICT_STARTUP_CHECKS` | `true` |

The `/ask` and `/summarize` endpoints share the same
rate-limiter instance.

Changing the embedding model requires a matching vector
dimension and a compatible rebuilt index.

---

## Testing

The repository contains **59 test functions across 13 test modules**.

The test suite uses fake LLM, embedding and search implementations
to exercise application behavior without depending on live
external API responses.

FastAPI dependency overrides allow API routes to be tested
with controlled service implementations.

### Run All Tests

```bash
python -m pytest -v
```

### Collect Tests

```bash
python -m pytest --collect-only -q
```

### Run API Tests

```bash
python -m pytest tests/test_api.py -v
```

### Run Citation Tests

```bash
python -m pytest tests/test_citation.py -v
```

### Run Document Deduplication Tests

```bash
python -m pytest tests/test_dedup.py -v
```

### Test Suite Breakdown

| Test Module | Test Functions |
|---|---:|
| [API Endpoints](tests/test_api.py) | 8 |
| [Text Chunking](tests/test_chunker.py) | 5 |
| [Citation Checks](tests/test_citation.py) | 5 |
| [Document Deduplication](tests/test_dedup.py) | 2 |
| [Health Checks](tests/test_health.py) | 3 |
| [PDF Utilities](tests/test_pdf_utils.py) | 4 |
| [RAG Agent](tests/test_rag_agent.py) | 5 |
| [Rate Limiting](tests/test_rate_limit.py) | 4 |
| [Document Retrieval](tests/test_retriever.py) | 3 |
| [Runtime Validation](tests/test_runtime.py) | 5 |
| [Text Cleaning](tests/test_text_cleaner.py) | 5 |
| [Vector Storage](tests/test_vector_store.py) | 5 |
| [Web Search Agent](tests/test_web_search_agent.py) | 5 |
| **Total** | **59** |

The tests cover application behavior, validation and component
integration. They do not independently establish the factual
accuracy of live LLM-generated answers.

---

## Reliability and Observability

| Feature | Purpose |
|---|---|
| Exponential backoff | Retries transient search failures |
| Request IDs | Correlates requests with logs |
| Rate limiting | Reduces excessive API consumption |
| Structured logging | Supports application debugging |
| Startup validation | Checks configuration and storage |
| Health endpoint | Reports application configuration and index statistics |
| Content deduplication | Avoids repeated document processing |
| Citation checks | Flags invalid and low-similarity references |
| Centralized exceptions | Provides consistent error responses |

### Request ID Example

```bash
curl -X POST http://localhost:8000/search \
  -H "Content-Type: application/json" \
  -H "X-Request-ID: example-request-001" \
  -d '{"query": "How does vector similarity search work?"}'
```

The request identifier is propagated to the response header
and application logging context.

---

## Design Trade-offs

### FAISS Flat Index

The current implementation uses an exact inner-product search
index over normalized vectors.

This simplifies configuration and retrieval behavior for
smaller document collections, but search cost grows with
the number of indexed vectors.

### Local Metadata Persistence

JSON metadata keeps the storage implementation lightweight
and easy to inspect.

A transactional database would be more appropriate for
concurrent writes and distributed deployments.

### Synchronous Document Processing

PDF extraction and embedding generation occur during the
upload workflow.

Larger documents can increase request latency. Background
workers would improve responsiveness for heavier workloads.

### In-Process Rate Limiting

The current rate limiter is suitable for a single application
process.

A shared rate-limiting backend would be required for consistent
enforcement across multiple replicas.

### Citation Similarity

Embedding similarity provides a lightweight signal for
potentially unrelated citations, but it does not establish
logical entailment or factual correctness.

---

## Known Limitations

- Authentication and user-level document isolation are not implemented.
- The application is intended for local or restricted environments.
- CORS configuration should be restricted before public deployment.
- Scanned PDFs require an OCR pipeline that is not currently included.
- Encrypted PDFs are not supported.
- Document indexing is synchronous.
- Vector storage and rate limiting are process-local.
- Retrieval does not currently include a reranking stage.
- Generated answers may contain inaccuracies.
- External model providers receive questions and relevant context.
- Web search requests are sent to Tavily.

Do not upload confidential documents without appropriate
authorization and data handling safeguards.

---

## Future Improvements

- [ ] Authentication and user-level document isolation.
- [ ] Background PDF ingestion.
- [ ] Streaming LLM responses.
- [ ] Hybrid keyword and vector retrieval.
- [ ] Cross-encoder reranking.
- [ ] Redis-backed rate limiting.
- [ ] Incremental document management.
- [ ] Automated retrieval quality evaluation.
- [ ] Answer faithfulness evaluation.
- [ ] OCR support for scanned documents.
- [ ] CI workflows for automated testing.
- [ ] Improved application metrics and tracing.

These are potential extensions rather than currently
implemented features.

---

## Source Code Guide

| Component | Responsibility |
|---|---|
| [Application Entry Point](main.py) | FastAPI initialization and lifespan |
| [Configuration](config.py) | Typed application settings |
| [API Routes](api/routes/) | REST endpoint implementations |
| [Request Schemas](api/schemas.py) | Request and response validation |
| [RAG Service](services/rag_service.py) | Document processing and orchestration |
| [Search Service](services/search_service.py) | Web search orchestration |
| [PDF RAG](agent/pdf_rag/) | Document ingestion and question answering |
| [Web Search](agent/web_search/) | Search provider and answer synthesis |
| [LLM Clients](agent/llm/) | Provider implementations |
| [Embeddings](agent/embeddings/) | Local embedding generation |
| [Vector Store](vectorstore/) | FAISS indexing and persistence |
| [Citation Checks](utils/citation.py) | Citation confidence reporting |
| [Tests](tests/) | Unit and API test suite |

---

## Author

**Yashwanth Sai Buddi**

Python Backend & Full Stack Developer

[GitHub](https://github.com/yashwanth93471) · [LinkedIn](https://www.linkedin.com/in/yashwanth-buddi/) · [Portfolio](https://cyber-yash-code-main.vercel.app/)

---

<div align="center">

**Python · FastAPI · AI Agents · Retrieval-Augmented Generation**

</div>
