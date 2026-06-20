# LawyerGPT

A RAG-based (Retrieval-Augmented Generation) legal chatbot that enables legal professionals to ask legal questions and receive accurate, citation-backed answers grounded in uploaded legal documents.

Upload any legal PDF — contracts, case law, statutes — and LawyerGPT will ingest it, store it as vector embeddings, and use it to answer your questions with exact source citations (document name + page number).

---

## Features

- **PDF Document Ingestion** — Upload legal PDFs; they're chunked, embedded, and stored in ChromaDB
- **RAG-Powered Q&A** — Answers are grounded in your uploaded documents, not hallucinated
- **Source Citations** — Every response includes document name and page number references
- **Token-by-Token Streaming** — Real-time SSE streaming for responsive answers
- **Multi-Model Support** — Switch between OpenAI (GPT-5.5, GPT-4o, GPT-4o Mini) and Anthropic (Claude Sonnet 4.6, Claude Haiku 4.5)
- **Conversation Management** — Create, switch, and delete conversations with full history
- **Multi-Turn Context** — Maintains conversation context with automatic summarization for long chats

---

## Architecture

LawyerGPT follows a three-layer architecture:

```
┌─────────────────────────────────────────────────────────────┐
│                   PRESENTATION LAYER                        │
│              React + TypeScript + Tailwind CSS              │
│         (ChatGPT-inspired layout with streaming)            │
├─────────────────────────────────────────────────────────────┤
│                     SERVICE LAYER                           │
│                  Python + FastAPI + SQLite                  │
│         (REST APIs, SSE streaming, file upload)             │
├─────────────────────────────────────────────────────────────┤
│                       AI LAYER                              │
│              Python + LangChain + ChromaDB                  │
│     (Data Ingestion Pipeline + Query Orchestration)         │
└─────────────────────────────────────────────────────────────┘
```

### Two Core Pipelines

**1. Data Ingestion (ETL)** — What happens when you upload a PDF:
```
PDF Upload → Extract (PyPDF/OCR) → Chunk (2000 chars) → Embed (text-embedding-3-large) → Store (ChromaDB)
```

**2. Query Orchestration** — What happens when you ask a question:
```
User Query → Retrieve (top-5 chunks) → Augment (system prompt + context + history) → Generate (LLM stream) → Response with Citations
```

---

## Tech Stack

### Backend (Python)
| Technology | Purpose |
|-----------|---------|
| FastAPI | REST API framework with async support |
| SQLAlchemy + SQLite | Conversation and message storage |
| LangChain | LLM orchestration, embeddings, document loading |
| ChromaDB | Vector store for document embeddings |
| OpenAI API | GPT-5.5, GPT-4o, GPT-4o Mini |
| Anthropic API | Claude Sonnet 4.6, Claude Haiku 4.5 |
| SSE-Starlette | Server-Sent Events for token streaming |
| PyPDF + Tesseract | PDF text extraction + OCR fallback |
| UV | Python dependency management |

### Frontend (TypeScript)
| Technology | Purpose |
|-----------|---------|
| React 19 | UI framework |
| TypeScript | Type safety |
| Tailwind CSS 4 | Styling |
| Vite 8 | Build tool and dev server |
| Axios | HTTP client |
| EventSource API | SSE streaming consumption |
| React Markdown | Render assistant responses |

### DevOps
| Technology | Purpose |
|-----------|---------|
| Docker | Multi-stage container builds |
| GitHub Actions | CI (tests) + CD (build, push, deploy) |
| Azure Container Registry | Docker image storage |
| Azure Kubernetes Service | Production hosting |
| Nginx | Frontend serving + reverse proxy |

---

## Project Structure

```
LawyerGPT/
├── client/                          # Presentation Layer
│   └── src/
│       ├── components/
│       │   ├── Chat/                # ChatArea, MessageBubble, CitationCard, StreamingIndicator
│       │   ├── Input/               # ChatInput, FileUpload
│       │   ├── Layout/              # AppLayout, ModelSelector
│       │   └── Sidebar/             # Sidebar, ConversationList, NewChatButton
│       ├── hooks/                   # useChat, useConversations, useFileUpload
│       ├── services/api.ts          # Axios HTTP client
│       └── types/index.ts           # TypeScript types + model definitions
│
├── server/                          # Service Layer
│   └── app/
│       ├── routes/                  # conversations, chat, documents
│       ├── services/                # Business logic
│       ├── data/                    # Database, ORM models, repositories
│       ├── schemas/                 # Pydantic request/response validation
│       ├── exceptions/              # Custom errors + global handler
│       ├── config.py                # Settings and env vars
│       └── main.py                  # FastAPI entry point
│
├── engine/                          # AI Layer
│   ├── ingestion/                   # ETL pipeline
│   │   ├── loader.py                # PDF extraction + OCR fallback
│   │   ├── chunker.py               # Recursive text splitting
│   │   ├── embedder.py              # OpenAI embedding generation
│   │   └── store.py                 # ChromaDB batch insert
│   ├── orchestration/               # Query pipeline
│   │   ├── retriever.py             # ChromaDB similarity search (top-5)
│   │   ├── augmentor.py             # Prompt construction + history management
│   │   └── generator.py             # Multi-model LLM streaming
│   ├── prompts/templates.py         # System prompt and prompt templates
│   └── pipeline.py                  # High-level pipeline orchestrator
│
├── OPS/                             # Docker & Nginx
│   ├── Dockerfile.backend           # Multi-stage Python build
│   ├── Dockerfile.frontend          # Multi-stage Node + Nginx build
│   └── nginx.conf                   # Reverse proxy + static serving
│
├── k8s/                             # Kubernetes manifests
│   ├── namespace.yaml               # lawyergpt namespace
│   ├── secrets.yaml                 # API keys (git-ignored)
│   ├── configmap.yaml               # Non-secret env vars
│   ├── pvc.yaml                     # Persistent storage (ChromaDB, SQLite, uploads)
│   ├── backend-deployment.yaml      # Backend pod spec
│   ├── backend-service.yaml         # ClusterIP service (internal)
│   ├── frontend-deployment.yaml     # Frontend pod spec
│   └── frontend-service.yaml        # LoadBalancer service (public)
│
├── tests/                           # Test suites
│   ├── server/                      # API, schema, exception tests
│   └── engine/                      # Chunker, augmentor, template tests
│
├── .github/workflows/
│   ├── ci.yml                       # Tests + build verification
│   └── cd.yml                       # Build → ACR push → AKS deploy
│
├── docs/                            # Documentation
│   ├── cd-deployment-guide.md       # Full AKS deployment guide
│   ├── diagrams.md                  # Mermaid sequence diagrams
│   └── *.mmd                        # Diagram source files
│
├── pyproject.toml                   # Python dependencies (UV)
├── CLAUDE.md                        # AI assistant project blueprint
└── .env                             # Environment variables (git-ignored)
```

---

## Getting Started

### Prerequisites

- Python 3.12+
- Node.js 20+
- [UV](https://docs.astral.sh/uv/) (Python package manager)
- OpenAI API key
- Anthropic API key (optional, for Claude models)

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/LawyerGPT.git
cd LawyerGPT
```

### 2. Environment Variables

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=sk-proj-...
ANTHROPIC_API_KEY=sk-ant-...
APP_ENV=development
LOG_LEVEL=INFO
```

### 3. Start the Backend

```bash
uv sync
uv run uvicorn server.app.main:app --reload --port 8000
```

The API will be available at `http://localhost:8000`.

### 4. Start the Frontend

```bash
cd client
npm install
npm run dev
```

The UI will be available at `http://localhost:5173`.

### 5. Upload a Document & Ask Questions

1. Open `http://localhost:5173` in your browser
2. Click the paperclip icon to upload a legal PDF
3. Ask a legal question — the answer will include source citations

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/conversations` | Create a new conversation |
| `GET` | `/api/v1/conversations` | List all conversations |
| `GET` | `/api/v1/conversations/{id}` | Get conversation with messages |
| `DELETE` | `/api/v1/conversations/{id}` | Delete a conversation |
| `POST` | `/api/v1/chat/{conversation_id}` | Send message + get SSE-streamed response |
| `POST` | `/api/v1/documents/upload` | Upload and ingest a PDF document |
| `GET` | `/api/v1/documents` | List ingested documents |
| `GET` | `/health` | Health check |

---

## Available Models

| Model ID | Display Name | Provider |
|----------|-------------|----------|
| `gpt-5.5` | GPT-5.5 (default) | OpenAI |
| `gpt-4o` | GPT-4o | OpenAI |
| `gpt-4o-mini` | GPT-4o Mini | OpenAI |
| `claude-sonnet-4-6` | Claude Sonnet 4.6 | Anthropic |
| `claude-haiku-4-5` | Claude Haiku 4.5 | Anthropic |

Select the model from the dropdown in the header. The selection is sent with each chat request.

---

## Running Tests

### Backend Tests
```bash
uv run pytest tests/ -v
```

### Frontend Tests
```bash
cd client
npx vitest run
```

### Type Checking
```bash
cd client
npx tsc -b --noEmit
```

---

## CI/CD Pipeline

The project uses GitHub Actions for continuous integration and deployment.

### CI Pipeline (`.github/workflows/ci.yml`)

Triggered on every push and PR to `main`:

```
Push/PR → Backend Tests (pytest) → Frontend Tests (vitest) → Backend Build Check → Frontend Build Check
```

### CD Pipeline (`.github/workflows/cd.yml`)

Triggered automatically after CI passes on `main`:

```
CI passes → Azure Login → ACR Login → Build & Push Images → AKS Deploy → Rollout Verification
```

Each image is tagged with the git commit SHA for traceability.

---

## Deployment (AKS)

LawyerGPT is deployed to Azure Kubernetes Service with the following infrastructure:

```
Internet → Azure Load Balancer → AKS Node → Frontend Pod (Nginx) → Backend Pod (FastAPI)
                                                                          │
                                                                    ChromaDB + SQLite + Uploads
                                                                    (Persistent Volume Claims)
```

| Component | Azure Resource |
|-----------|---------------|
| Container Registry | Azure Container Registry (ACR) |
| Kubernetes Cluster | Azure Kubernetes Service (AKS) |
| VM Size | Standard_D2s_v3 (2 vCPU, 8 GB RAM) |
| Storage | Azure Managed Disks (PVCs) |
| Load Balancer | Azure Load Balancer (public IP) |

For the full deployment guide including setup steps, troubleshooting, and architecture deep dives, see [docs/cd-deployment-guide.md](docs/cd-deployment-guide.md).

---

## Documentation

| Document | Description |
|----------|-------------|
| [CLAUDE.md](CLAUDE.md) | Project blueprint — architecture, design decisions, coding standards |
| [CD Deployment Guide](docs/cd-deployment-guide.md) | Full AKS deployment walkthrough with troubleshooting |
| [Diagrams](docs/diagrams.md) | Mermaid sequence diagrams (user flow, ingestion, chat, conversations) |

---

## Environment Variables Reference

| Variable | Default | Description |
|----------|---------|-------------|
| `OPENAI_API_KEY` | — | OpenAI API key (required) |
| `ANTHROPIC_API_KEY` | — | Anthropic API key (required for Claude models) |
| `APP_ENV` | `development` | `development` or `production` |
| `LOG_LEVEL` | `INFO` | `DEBUG`, `INFO`, `WARNING`, `ERROR` |
| `DEFAULT_LLM_MODEL` | `gpt-5.5` | Fallback model if client doesn't specify |
| `CHROMA_PERSIST_DIR` | `./chroma_db` | ChromaDB storage directory |
| `CHROMA_COLLECTION_NAME` | `legal_documents` | ChromaDB collection name |
| `EMBEDDING_MODEL` | `text-embedding-3-large` | OpenAI embedding model |
| `RETRIEVAL_TOP_K` | `5` | Number of chunks retrieved per query |
| `CHUNK_SIZE` | `2000` | Characters per text chunk |
| `CHUNK_OVERLAP` | `100` | Overlap between chunks |
| `BATCH_SIZE` | `100` | Vectors per ChromaDB batch insert |
