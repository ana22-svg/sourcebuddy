# SourceBuddy — Source-Grounded Study-Abroad Assistant

SourceBuddy is a full-stack chatbot that helps students with questions about universities, admissions, and visas using only a curated set of public documents. It shows clickable citations for every answer, refuses when retrieval evidence is weak, and animates a small character (`thinking`, `answering`, `unsure`, `error`) to reflect system state.

## Scope (v1 — Germany)
- **Universities & Agencies:** Technical University of Munich (TUM), RWTH Aachen University, Heidelberg University, DAAD / Make it in Germany (Student Visa & Blocked Account)
- **Curated Corpus:** 9 public pages in `data/sources/`
- **Eval Set:** 30 test questions (25 in-scope, 5 out-of-scope) in `data/eval/test_questions.json`

## Architecture
- **Frontend:** React + Vite (`frontend/`) — Chat UI with `BuddyCharacter`, clickable inline citations, session history, thumbs up/down feedback, Search Inspector, and Admin source manager
- **Backend:** FastAPI (`backend/`) — Grounded RAG pipeline, pgvector search, session/feedback persistence, and HMAC-authenticated Admin CRUD
- **Database:** PostgreSQL 16 + `pgvector` (with SQLite + NumPy cosine fallback for local testing)
- **Embeddings:** Local ONNX (`fastembed` `BAAI/bge-small-en-v1.5`, 384 dims)
- **LLM Providers:** `gemini` (Gemini API), `ollama` (local Ollama), or `extractive` (offline fallback)

## Quick Start (Docker)
```bash
cp .env.example .env
# Optional: set LLM_PROVIDER=gemini and GEMINI_API_KEY=... in .env
docker compose up --build
```
Ingest the initial Germany corpus:
```bash
docker compose exec backend python -m scripts.ingest
```
- Frontend: http://localhost:5173
- Backend API & Swagger: http://localhost:8000/docs

## Quick Start (Local Development)
### Backend
```bash
cd backend
.venv\Scripts\activate  # Windows
pip install -r requirements.txt
python -m scripts.ingest
uvicorn app.main:app --reload --port 8000
```

### Frontend
```bash
cd frontend
npm install
npm run dev
```

## Evaluation (Sprint 2 & Sprint 6)
- **Chunk-size retrieval benchmark:**
  ```bash
  python -m scripts.eval_retrieval
  ```
- **End-to-end eval bench (retrieval, citations, and refusals):**
  ```bash
  python -m scripts.eval_bench
  ```
  Writes a full report to `data/eval/eval_report.json`.

## Demo Video
- _Add your recorded 1–2 minute walkthrough link here (e.g., Loom / YouTube unlisted) after deployment._
