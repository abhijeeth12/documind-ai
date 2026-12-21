# DocuMind AI

A document question-answering prototype pairing a **FastAPI + Qdrant + Sentence-Transformers** retrieval backend with a **Next.js 16 (React 19, TypeScript, Tailwind CSS v4)** frontend scaffold.

---

## 📁 Project Structure

```text
documind-ai/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   ├── upload.py               # POST /upload — chunks UTF-8 text and indexes vectors in Qdrant
│   │   │   └── chat.py                 # POST /chat?query=... — retrieves top-5 context chunks
│   │   ├── services/
│   │   │   ├── document_processor.py   # Fixed-size 500-char overlapping/chunk builder
│   │   │   ├── embedding_service.py    # SentenceTransformer ("all-MiniLM-L6-v2", 384-d)
│   │   │   ├── vector_db.py            # QdrantClient(":memory:") cosine collection
│   │   │   └── rag_service.py          # Embeds query and returns top-5 chunk payloads
│   │   └── main.py                     # FastAPI application entrypoint
│   └── requirements.txt
└── frontend/
    ├── src/app/                        # Next.js 16 + React 19 + Tailwind CSS v4 app scaffold
    └── package.json
```

---

## 🛠️ Tech Stack

- **Backend API:** FastAPI, Uvicorn, Pydantic v2
- **Embeddings & Vector Search:** `sentence-transformers` (`all-MiniLM-L6-v2`), `qdrant-client` (`384`-dim `COSINE` distance, in-memory store)
- **Frontend:** Next.js 16, React 19, TypeScript, Tailwind CSS v4

---

## 🚀 Running Locally

### Backend
```bash
git clone https://github.com/abhijeeth12/documind-ai.git
cd documind-ai/backend
python -m venv .venv
# Windows: .venv\Scripts\activate | Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Endpoints exposed by default:
- `GET /` — health check (`{"message": "DocuMind AI backend running"}`)
- `POST /upload` — upload a text file (`multipart/form-data`) to chunk and index in Qdrant
- `POST /chat?query=...` — retrieve top-5 semantically matching context chunks

### Frontend Scaffold
```bash
cd documind-ai/frontend
npm install
npm run dev
```
*(Note: The frontend currently hosts the base Next.js App Router scaffold; custom UI integration with `/upload` and `/chat` is not yet wired in this repository.)*
