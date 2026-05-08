# Contributing to RAG-Chat

Thanks for taking the time to contribute. Here's everything you need to know.

---

## Before You Start

- For **bug fixes or small improvements** — open a PR directly.
- For **new features or larger changes** — open an issue first so we can discuss the approach before you invest time building it.
- For **questions** — use GitHub Discussions.

---

## Development Setup

### 1. Fork and clone

```bash
git clone https://github.com/<your-username>/RAG-Chat.git
cd RAG-Chat
```

### 2. Start infrastructure services

```bash
docker compose up postgres minio qdrant -d
```

### 3. Backend

```bash
cd backend
cp .env.example .env   # then fill in your values
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

### 4. Frontend

```bash
cd frontend
npm install
npm run dev
```

The app runs at `http://localhost:5173`.

---

## Project Layout

```
backend/
  main.py           — FastAPI app entry point
  config.py         — env variable bindings (add new config here)
  routers/          — one file per feature area
  services/         — storage, embedding, db, auth logic

frontend/
  src/api/index.js  — all API calls go through here
  src/components/   — browser/, chat/, admin/, auth/
  src/context/      — Auth, Theme, Toast providers
```

---

## Code Style

### Backend (Python)
- PEP 8
- Type hints on function signatures
- No commented-out code blocks
- Keep each router focused — business logic belongs in `services/`, not `routers/`

### Frontend (React)
- Functional components and hooks only — no class components
- Keep components focused; extract sub-components when a file gets long
- Style with Tailwind utility classes — no custom CSS unless absolutely necessary
- All API calls go through `src/api/index.js`, not direct `fetch`/`axios` calls in components

### Both
- Never commit `.env` files or secrets
- No `console.log` left in production paths
- Keep `package.json` / `requirements.txt` clean — remove unused dependencies

---

## Adding a New API Endpoint

1. Add the route in the appropriate file under `backend/routers/`
2. Put the actual logic in `backend/services/`
3. Add the corresponding call in `frontend/src/api/index.js`
4. If it's admin-only, add the `require_admin` dependency (see existing examples)

---

## Adding a New Config Variable

1. Add it to `backend/config.py` with a sensible default
2. Add it to `backend/.env.example` with a comment explaining its purpose
3. Update the Configuration Reference table in `README.md`

---

## Submitting a Pull Request

1. Branch off `main`: `git checkout -b feature/your-feature-name`
2. Make your changes
3. Test the full stack locally (all four services running)
4. Open a PR against `main` with:
   - A clear title (what changed)
   - A brief description of why
   - Any screenshots if the change affects the UI

---

## What Makes a Good PR

- Single responsibility — one feature or fix per PR
- No unrelated formatting or refactor changes mixed in
- Existing behavior is not silently broken
- New config values have defaults so existing `.env` files keep working

---

## Reporting a Bug

Use the bug report issue template. Include:
- Steps to reproduce
- What you expected to happen
- What actually happened
- Your environment (OS, Python version, Node version, browser)

---

## Code of Conduct

Be respectful. Constructive feedback only. We're all here to build something useful.
