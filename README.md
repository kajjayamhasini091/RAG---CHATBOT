# 🧠 RAG Chatbot

A production-ready Retrieval-Augmented Generation chatbot built with:
- **LLM**: Anthropic Claude Sonnet
- **Vector DB**: ChromaDB (local, no external service needed)
- **Embeddings**: `all-MiniLM-L6-v2` (free, runs locally)
- **UI**: Streamlit with file upload and chat history

---

## ⚡ Quick Start (5 minutes)

### 1. Install dependencies

```bash
cd rag-chatbot
pip install -r requirements.txt
```

### 2. Set your API key

```bash
cp .env.example .env
# Edit .env and add your Anthropic API key
```

Get a key at https://console.anthropic.com

### 3. Add documents

Drop any `.txt`, `.md`, `.pdf`, or `.docx` files into the `docs/` folder.

### 4. Ingest documents

```bash
python ingest.py
```

### 5. Start the chatbot

```bash
streamlit run app.py
```

Open http://localhost:8501 — you can also upload files directly in the UI.

---

## 📁 Project Structure

```
rag-chatbot/
├── .env.example       # env var template
├── requirements.txt   # Python dependencies
├── ingest.py          # Document → chunks → ChromaDB
├── rag_chain.py       # Query → retrieve → Claude → answer
├── app.py             # Streamlit UI
├── eval.py            # Basic evaluation script
├── docs/              # Put your documents here
└── chroma_db/         # Auto-created: vector store
```

---

## ⚙️ Configuration (.env)

| Variable | Default | Description |
|---|---|---|
| `ANTHROPIC_API_KEY` | required | Your Anthropic API key |
| `CHROMA_PERSIST_DIR` | `./chroma_db` | Where ChromaDB stores data |
| `CHUNK_SIZE` | `512` | Words per chunk |
| `CHUNK_OVERLAP` | `50` | Overlap between chunks |
| `TOP_K` | `5` | Chunks retrieved per query |

---

## 🖥️ CLI Mode

Skip the UI and use the terminal directly:

```bash
python rag_chain.py
```

---

## 🧪 Run Evaluation

```bash
python eval.py
```

Prints latency, source citation rate, and answer previews for 5 test queries.

---

## 🔧 Troubleshooting

**"No documents found"** → Make sure files are in `docs/` and run `python ingest.py` first.

**"API key invalid"** → Check `.env` has a valid `ANTHROPIC_API_KEY`.

**Slow first response** → The embedding model (`all-MiniLM-L6-v2`) downloads on first run (~90MB). Subsequent runs are fast.

**ChromaDB error on re-ingest** → Safe to delete `chroma_db/` folder and re-run `ingest.py`.

---

## 🚀 Next Steps

- Add **hybrid search** (BM25 + vector) for better recall
- Add **re-ranking** with a cross-encoder for precision
- Swap ChromaDB for **Pinecone** for cloud-scale deployments
- Add **FastAPI** endpoints for production API access
"# RAG---CHATBOT" 
