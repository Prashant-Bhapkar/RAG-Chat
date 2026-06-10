# RAG-Chat — Self-Hosted Document Intelligence Platform

> Upload your documents. Ask questions in plain English. Get answers with exact source citations — all running on your own infrastructure, no data ever leaving your environment.

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4-06B6D4?logo=tailwindcss&logoColor=white)
![MinIO](https://img.shields.io/badge/MinIO-Object_Storage-C72E49?logo=minio&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-Vector_DB-DC244C)
![xterm.js](https://img.shields.io/badge/xterm.js-5.5-green)

---

## What Is This?

RAG-Chat is a **full-stack Retrieval-Augmented Generation (RAG) platform** you deploy yourself. It combines a cloud-native object store, a vector database, and any OpenAI-compatible LLM into a clean, role-based web application that lets your team upload documents and have real conversations with them — with every answer traceable back to the exact source chunk.

Think of it as your own private, self-hosted **ChatGPT for your internal documentation** — engineering runbooks, product specs, compliance policies, research papers, anything you wouldn't want to hand to a third-party SaaS.

---

## Why We Built This

Most RAG tutorials stop at a Jupyter notebook. Production teams need:

- **Persistent, organized storage** — not a one-off script reading a folder of files
- **A real UI** — not a terminal prompt
- **Access control** — admins who can delete/re-embed, regular users who can only read and chat
- **Observability** — structured logs, health dashboards, configurable settings at runtime
- **Privacy** — your documents never leave your server; only the LLM API call goes out (and even that can be pointed at a local Ollama instance)

We built RAG-Chat to fill that gap: a production-grade RAG stack that you can stand up in under 30 minutes and actually hand to a non-technical teammate.

---

## Where to Use It

| Scenario | Example |
|---|---|
| **Engineering team knowledge base** | Upload RFCs, ADRs, runbooks — let engineers ask "how do we handle auth token rotation?" |
| **HR & compliance portal** | Upload policies, handbooks — employees ask "what is our remote work policy?" |
| **Research / literature review** | Upload papers — ask "which papers discuss transformer attention efficiency?" |
| **Customer support** | Internal support team queries documentation before escalating tickets |
| **Personal AI project** | Learn RAG by running a complete, real system end-to-end |

---

## Why Use This (or Contribute)

- **Fully self-hosted** — MinIO, Qdrant, and Postgres run on your infrastructure. Your documents stay on your machines.
- **LLM-provider agnostic** — points at any OpenAI-compatible API (OpenAI, Azure OpenAI, Groq, Together AI, local Ollama, etc.)
- **Production patterns, not toy code** — JWT auth, role-based access, async background tasks, structured logging, health checks
- **Modular and hackable** — clean separation between storage, embedding, and LLM layers; swap any piece out
- **Complete UI** — file browser with grid/list views, deep search, folder management, chat with source citations, admin dashboard — all included
- **MIT licensed** — use it in commercial or personal projects, fork it, ship it

### Good first contributions

- [ ] Persistent chat history (store sessions in PostgreSQL)
- [ ] Multi-file drag-and-drop upload
- [ ] Support for additional file types (`.pptx`, `.xlsx`, `.html`)
- [ ] Streaming chat responses (SSE / Server-Sent Events)
- [ ] Folder-scoped chat (RAG over a specific folder only)
- [ ] Configurable top-K retrieval and similarity threshold in UI
- [ ] User-facing upload history / activity log
- [ ] i18n / localization support

---

## Features

### System Health Monitor
- **Real-time dashboard** of all your SSH-accessible servers — ping status, SSH connectivity, and service runner state shown at a glance
- **In-browser SSH terminal** — click the terminal icon on any card to open a full interactive shell directly in the browser (powered by xterm.js + WebSocket PTY bridge); no separate SSH client needed
- **One-click service restart** — restart a configured service on a remote host without leaving the page
- **Edit system cards** — update IP, hostname, username, password, or service name at any time without re-adding the system
- **Add / remove systems** as an admin; non-admin users can view status and open terminals
- Works through corporate networks that use SSH ProxyJump / ProxyCommand (`~/.ssh/config` is respected because connections go through the host running the backend)

### Quick Links
- **Personal bookmark bar** — store and organise frequently visited URLs with a title, URL, and optional description
- Open any link in a new tab with a single click
- Admin users can add, edit, and delete links; regular users can view and use them
- Useful for centralising team dashboards, monitoring tools, wikis, and runbooks alongside the RAG chat

### Document Management
- **File browser** with grid and list views, breadcrumb navigation, and deep-search across all folders
- **Upload** PDF, DOCX, TXT, Markdown, and CSV files — chunked and embedded automatically in the background
- **Folder management** — create, navigate, and delete folders (handles both app-created and console-created MinIO folders)
- **File preview** — inline preview for PDFs, images, text, Markdown, CSV directly in the browser
- **Re-embed on demand** — force re-embedding of any document from the detail panel
- **Embedding status check** — see exactly how many chunks a document has in the vector store

### Intelligent Chat (RAG)
- Ask questions in plain English against your entire document library
- Answers include **source citations** with filename, page number, and similarity score
- Full **conversation history** carried across turns in the same session
- Suggested starter questions on the welcome screen

### Authentication & Access Control
- JWT-based login with configurable session expiry
- Two roles: **admin** (full access) and **user** (read + chat only)
- Admin-only actions: delete files/folders, re-embed documents, manage users, change config
- Password change for all users; admin can create/delete accounts

### Admin Dashboard
- **Health panel** — real-time status for API, MinIO, Qdrant, and AI service
- **Logs viewer** — filterable live log stream from both backend and frontend, stored in PostgreSQL
- **Config panel** — view and override any environment variable at runtime without restarting
- **User management** — create, list, and delete users

### Developer-Friendly
- Structured HTTP request logs with response timing
- All configuration via `.env` — no code changes to switch LLM providers
- Health check endpoints (`/api/health`, `/api/health/full`) ready for monitoring integration
- Sensitive config values masked in admin UI (API keys, passwords never shown in plain text)

---

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                     Browser (React + Vite)               │
│  ┌───────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │ File      │  │  Chat UI     │  │  Admin           │  │
│  │ Browser   │  │  (RAG Q&A)   │  │  Dashboard       │  │
│  └─────┬─────┘  └──────┬───────┘  └────────┬─────────┘  │
└────────┼───────────────┼───────────────────┼────────────┘
         │               │  /api/*            │
         │        ┌──────▼───────────────────▼──────┐
         │        │         FastAPI Backend           │
         │        │  ┌──────────┐  ┌──────────────┐ │
         │        │  │  /files  │  │  /chat       │ │
         │        │  │  /auth   │  │  /admin      │ │
         │        │  │  /health │  │              │ │
         │        │  └──────────┘  └──────────────┘ │
         │        └───────┬──────────────┬──────────┘
         │                │              │
    ┌────▼────┐    ┌───────▼──┐   ┌──────▼──────────┐
    │  MinIO  │    │  Qdrant  │   │   PostgreSQL     │
    │ (files) │    │ (vectors)│   │  (users, logs)   │
    └─────────┘    └────┬─────┘   └─────────────────┘
                        │
                 ┌──────▼──────────────────┐
                 │  LLM / Embedding API     │
                 │  (OpenAI-compatible)     │
                 └─────────────────────────┘
```

**Upload flow**: File → MinIO (raw storage) → Background task → Text extraction → Chunking → Embedding → Qdrant (vector index)

**Chat flow**: Question → Embed query → Qdrant similarity search → Top-5 chunks → LLM with context → Answer + source citations

---

## Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Frontend** | React 18, Vite, Tailwind CSS | SPA, dev server, styling |
| **Icons** | Lucide React | UI icons |
| **HTTP client** | Axios (uploads), native fetch (API) | API communication |
| **Browser terminal** | xterm.js (`@xterm/xterm`, `@xterm/addon-fit`) | In-browser SSH terminal with full ANSI support |
| **Backend** | Python 3.11+, FastAPI, Uvicorn | REST API, async background tasks, WebSocket |
| **WebSocket** | `websockets` Python package | Required for uvicorn WebSocket support |
| **SSH automation** | `pexpect` + `sshpass` | PTY-based SSH checks that work through corporate DPI |
| **Object Storage** | MinIO (S3-compatible) | File persistence |
| **Vector Database** | Qdrant | Semantic similarity search |
| **Relational DB** | PostgreSQL | Users, sessions, audit logs, systems, links |
| **Auth** | python-jose (JWT), bcrypt | Stateless sessions + password hashing |
| **Credential storage** | Fernet symmetric encryption | SSH passwords encrypted at rest |
| **PDF parsing** | PyMuPDF (fitz) | Text extraction from PDFs |
| **DOCX parsing** | python-docx | Text extraction from Word files |
| **LLM / Embeddings** | Any OpenAI-compatible API | Chat completions + text embeddings |

---

## Prerequisites

You need the following services running before starting:

| Service | Quick start | Notes |
|---|---|---|
| **MinIO** | `docker run -p 9000:9000 -p 9001:9001 minio/minio server /data --console-address ":9001"` | S3-compatible object store |
| **Qdrant** | `docker run -p 6333:6333 qdrant/qdrant` | Vector database |
| **PostgreSQL** | `docker run -p 5432:5432 -e POSTGRES_PASSWORD=changeme postgres:16` | Relational database |
| **LLM Provider** | OpenAI, Groq, Azure OpenAI, or local Ollama | Must expose `/v1/embeddings` + `/v1/chat/completions` |
| **Python** | 3.11+ | Backend runtime |
| **Node.js** | 18+ | Frontend build tooling |
| **sshpass** | `sudo apt-get install -y sshpass` | Required for SSH health checks (Linux only) |

---

## Setup Guide

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/RAG-Chat.git
cd RAG-Chat
```

### 2. Configure the backend

```bash
cd backend
cp .env.example .env
```

Open `.env` and fill in your values:

```env
# ── MinIO ──────────────────────────────────────────────────
MINIO_ENDPOINT=localhost:9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=minioadmin
MINIO_BUCKET=documents
MINIO_SECURE=false

# ── Qdrant ─────────────────────────────────────────────────
QDRANT_URL=http://localhost:6333

# ── LLM / Embedding API ────────────────────────────────────
# Point this at any OpenAI-compatible endpoint:
#   OpenAI:       https://api.openai.com/v1
#   Groq:         https://api.groq.com/openai/v1
#   Local Ollama: http://localhost:11434/v1
AI_BASE_URL=https://api.openai.com/v1
OPENAI_API_KEY=sk-...

EMBEDDING_MODEL=text-embedding-3-small
CHAT_MODEL=gpt-4o-mini
QDRANT_COLLECTION=documents

# ── Chunking ───────────────────────────────────────────────
CHUNK_SIZE=500
CHUNK_OVERLAP=50

# ── PostgreSQL ─────────────────────────────────────────────
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_USER=ragchat
POSTGRES_PASSWORD=changeme
POSTGRES_DB=ragchat

# ── JWT Auth ───────────────────────────────────────────────
JWT_SECRET=change-this-to-a-long-random-string
JWT_EXPIRY_MINUTES=480
```

### 3. Install all dependencies (recommended)

A single script installs all system packages, Python dependencies, and Node modules:

```bash
bash setup.sh
```

This runs `sudo apt-get install sshpass`, `pip install -r requirements.txt` inside a virtual environment, and `npm install`. Skip to step 6 if you use this script.

**Or install manually:**

```bash
sudo apt-get install -y sshpass        # system package
pip install -r requirements.txt        # Python deps
cd ../frontend && npm install          # Node deps
```

### 4. Start the backend

```bash
uvicorn main:app --reload --port 8000
```

The API will be available at `http://localhost:8000`.  
Visit `http://localhost:8000/docs` for the interactive Swagger UI.

### 5. Create your first admin user

Connect to your PostgreSQL database. Generate a bcrypt hash for your password first:

```python
import bcrypt
print(bcrypt.hashpw(b"your-password", bcrypt.gensalt()).decode())
```

Then insert the admin user:

```sql
INSERT INTO users (username, hashed_password, role)
VALUES ('admin', '<paste-bcrypt-hash-here>', 'admin');
```

### 6. Install frontend dependencies

```bash
cd frontend
npm install
```

### 7. Start the frontend

```bash
npm run dev
```

The app will be at `http://localhost:5173`. The Vite dev server automatically proxies all `/api` requests to the backend — no manual CORS or port configuration needed.

### 8. Create the MinIO bucket

Log into the MinIO console at `http://localhost:9001` (default: `minioadmin` / `minioadmin`) and create a bucket matching your `MINIO_BUCKET` value. Or use the MinIO CLI:

```bash
mc alias set local http://localhost:9000 minioadmin minioadmin
mc mb local/documents
```

Log in at `http://localhost:5173` and start uploading documents.

---

## Configuration Reference

All configuration is through environment variables. The admin panel lets you override values at runtime without restarting the server.

| Variable | Default | Description |
|---|---|---|
| `MINIO_ENDPOINT` | `localhost:9000` | MinIO address (no `http://` prefix) |
| `MINIO_BUCKET` | `documents` | Bucket name for all uploads |
| `MINIO_SECURE` | `false` | Set `true` for HTTPS MinIO |
| `QDRANT_URL` | `http://localhost:6333` | Qdrant REST API base URL |
| `AI_BASE_URL` | — | Base URL of your LLM provider |
| `OPENAI_API_KEY` | — | API key (sent as Bearer token) |
| `EMBEDDING_MODEL` | `text-embedding-3-small` | Model name for generating embeddings |
| `CHAT_MODEL` | `gpt-4o-mini` | Model name for chat completions |
| `QDRANT_COLLECTION` | `documents` | Qdrant collection name |
| `CHUNK_SIZE` | `500` | Characters per document chunk |
| `CHUNK_OVERLAP` | `50` | Overlap characters between consecutive chunks |
| `JWT_SECRET` | — | Secret key for signing tokens (use a long random string) |
| `JWT_EXPIRY_MINUTES` | `480` | Session duration (default 8 hours) |
| `POSTGRES_HOST` | `localhost` | PostgreSQL host |
| `POSTGRES_PORT` | `5432` | PostgreSQL port |
| `POSTGRES_USER` | — | Database username |
| `POSTGRES_PASSWORD` | — | Database password |
| `POSTGRES_DB` | — | Database name |

---

## API Overview

All endpoints live under the `/api` prefix.

| Method | Endpoint | Role | Description |
|---|---|---|---|
| `POST` | `/auth/login` | Public | Authenticate and receive JWT |
| `GET` | `/auth/me` | User | Current user profile |
| `POST` | `/auth/change-password` | User | Change own password |
| `GET` | `/browse` | User | List files/folders at a prefix |
| `GET` | `/search?q=` | User | Full-text search across all files |
| `POST` | `/upload` | User | Upload a file (multipart/form-data) |
| `GET` | `/download?path=` | User | Download a file |
| `GET` | `/preview?path=` | User | Get preview URL for a file |
| `POST` | `/chat` | User | Ask a question (RAG Q&A) |
| `DELETE` | `/delete?path=` | Admin | Delete a single file |
| `DELETE` | `/delete-folder?path=` | Admin | Delete folder and all its contents |
| `POST` | `/create-folder` | User | Create a new folder |
| `GET` | `/embedding-status?name=` | User | Check embedding state for a file |
| `POST` | `/re-embed` | Admin | Force re-embed a document |
| `GET` | `/health` | Public | Simple liveness probe |
| `GET` | `/health/full` | Admin | Health of all connected services |
| `GET` | `/admin/logs` | Admin | View application logs |
| `DELETE` | `/admin/logs` | Admin | Clear all logs |
| `GET` | `/admin/config` | Admin | View current configuration |
| `PUT` | `/admin/config` | Admin | Override a config value at runtime |
| `GET` | `/admin/users` | Admin | List all users |
| `POST` | `/admin/users` | Admin | Create a user |
| `DELETE` | `/admin/users/{id}` | Admin | Delete a user |
| `GET` | `/systems` | User | List all monitored systems |
| `POST` | `/systems` | Admin | Add a system to the health monitor |
| `PUT` | `/systems/{id}` | Admin | Edit a system (IP, hostname, credentials) |
| `DELETE` | `/systems/{id}` | Admin | Remove a system |
| `POST` | `/systems/{id}/check` | User | Run SSH + ping check on demand |
| `POST` | `/systems/{id}/restart` | Admin | Restart a service on the remote host |
| `POST` | `/systems/{id}/terminal` | User | Open gnome-terminal with SSH (fallback) |
| `WS` | `/systems/{id}/ws-terminal` | User | WebSocket PTY — powers in-browser terminal |
| `GET` | `/links` | User | List all saved links |
| `POST` | `/links` | Admin | Add a link |
| `PUT` | `/links/{id}` | Admin | Edit a link |
| `DELETE` | `/links/{id}` | Admin | Delete a link |

Full interactive documentation available at `http://localhost:8000/docs`

---

## Project Structure

```
RAG-Chat/
├── setup.sh                 # First-time setup: sshpass + pip + npm in one command
├── backend/
│   ├── main.py              # FastAPI app, middleware, router registration
│   ├── config.py            # Environment variable bindings
│   ├── requirements.txt
│   ├── .env.example
│   ├── routers/
│   │   ├── files.py         # Upload, browse, search, delete, embed endpoints
│   │   ├── chat.py          # RAG Q&A endpoint
│   │   ├── auth.py          # Login, JWT, user management
│   │   ├── health.py        # Liveness + readiness checks
│   │   ├── admin.py         # Logs, config, admin user management
│   │   ├── systems.py       # System health monitor + WebSocket SSH terminal
│   │   └── links.py         # Quick links CRUD
│   └── services/
│       ├── storage.py       # MinIO operations (upload, list, delete, search)
│       ├── embedding.py     # Chunking, Qdrant upsert, vector search, LLM calls
│       ├── database.py      # PostgreSQL connection pool (with TCP keepalives)
│       ├── auth.py          # JWT creation and verification
│       └── ssh_checker.py   # pexpect-based SSH/ping checker + PTY terminal launcher
└── frontend/
    ├── vite.config.js       # Dev server + /api proxy config (ws: true for WebSocket)
    ├── tailwind.config.js
    └── src/
        ├── App.jsx          # Client-side router + auth guard
        ├── api/index.js     # Typed API client (all endpoints including systems/links)
        ├── context/
        │   ├── AuthContext.jsx
        │   ├── ThemeContext.jsx
        │   └── ToastContext.jsx
        └── components/
            ├── browser/     # File browser, modals, detail panel, grid/list views
            ├── chat/        # Chat UI, message list, input area
            ├── admin/       # Admin dashboard (health, logs, config, users)
            ├── auth/        # Login page
            ├── systems/     # System health cards, edit modal, SSH terminal modal
            └── links/       # Quick links page
```

---

## Supported File Types

| Extension | Embedded to Qdrant | Preview in Browser |
|---|---|---|
| `.pdf` | Yes (PyMuPDF) | Yes |
| `.docx` | Yes (python-docx) | No |
| `.txt` | Yes | Yes |
| `.md` | Yes | Yes |
| `.csv` | Yes | Yes |
| `.png`, `.jpg`, `.jpeg`, `.gif`, `.svg` | No | Yes |
| `.mp4`, `.mp3`, `.zip`, `.tar`, `.gz` | No | No |
| All others | No | No |

---

## Deployment Notes

**Production frontend**: Run `npm run build` to get a static `dist/` folder. Serve it with Nginx or any CDN.

**Production backend**: Use multiple workers behind a reverse proxy:
```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --workers 4
```

**HTTPS for MinIO**: Set `MINIO_SECURE=true` and update `MINIO_ENDPOINT` to your HTTPS hostname (without the `https://` prefix).

**Fully air-gapped deployment**: Point `AI_BASE_URL` at a local [Ollama](https://ollama.ai) instance (`http://localhost:11434/v1`). No internet access required once models are pulled. Choose an Ollama model that supports both embedding and chat completions.

**Scaling**: The FastAPI backend is stateless (all auth via JWT), so you can run multiple instances behind a load balancer. MinIO and Qdrant both support clustering for larger workloads.

---

## Contributing

Contributions are welcome. Here's how to get started:

1. Fork the repo and create a branch: `git checkout -b feature/my-feature`
2. Make your changes — keep backend and frontend concerns in their respective directories
3. Test locally with all services running (MinIO, Qdrant, PostgreSQL, LLM API)
4. Open a pull request with a clear description of what changed and why

For larger features, please open an issue first so we can align on the approach before you invest significant time.

**Code style:**
- Backend: PEP 8, type hints where useful, no commented-out code blocks
- Frontend: functional components only, hooks, no class components
- Never commit secrets or `.env` files — keep all config in `.env.example` with placeholder values only

---

## License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for the full text.

You are free to use, modify, and distribute this project for any purpose, including commercially. Attribution is appreciated but not required.

---

## Acknowledgements

Built with these excellent open-source projects:

- [FastAPI](https://fastapi.tiangolo.com/) — modern async Python web framework
- [MinIO](https://min.io/) — high-performance S3-compatible object storage
- [Qdrant](https://qdrant.tech/) — vector similarity search engine
- [React](https://react.dev/) + [Vite](https://vitejs.dev/) + [Tailwind CSS](https://tailwindcss.com/) — frontend stack
- [xterm.js](https://xtermjs.org/) — full-featured browser terminal emulator powering the in-browser SSH terminal
- [pexpect](https://pexpect.readthedocs.io/) — PTY-based process control for reliable SSH automation through corporate networks
- [PyMuPDF](https://pymupdf.readthedocs.io/) — PDF text extraction
- [python-docx](https://python-docx.readthedocs.io/) — Word document parsing
- [Lucide](https://lucide.dev/) — clean, consistent icon library

---

*If this project saves you time or helps you learn, a ⭐ on GitHub is appreciated.*
