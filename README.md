# RAG PDFBot

I built this project as a modular, production-ready Retrieval-Augmented Generation (RAG) chatbot that lets users upload multiple PDFs and chat with the content.

This app is built with Streamlit and LangChain, with support for multiple LLM providers and a local Chroma vector database.

---

## 🧪 Demo

![demo-gif](./assets/demo.gif)

---

## 🚀 What I Built

- Multi-PDF upload and text extraction
- Document chunking and embeddings
- Persistent local vector store with ChromaDB
- Retrieval-augmented QA using LangChain
- Support for Groq and Google Gemini LLMs
- Streamlit UI with sidebar controls and chat history
- Downloadable chat history export
- Developer vectorstore inspector for debugging

---

## ✨ Features

- `Groq` and `Gemini` model provider support
- PDF parsing using `pypdf`
- Embeddings using:
  - `sentence-transformers/all-MiniLM-L12-v2` for Groq
  - `Google Generative AI Embeddings` for Gemini
- Vector DB: `ChromaDB`
- Retrieval chain built with LangChain
- Modular code structure under `utils/`
- Chat session state management in Streamlit
- Automatic vectorstore reuse and append-on-upload
- Clear, reset, undo controls
- Local data persistence in `data/<provider>_vector_store.chroma`

---

## 🧠 LLMs & Providers

- **Groq**
  - Uses `langchain-groq`
  - Model options:
    - `llama-3.1-8b-instant`
    - `llama3-70b-8192`

- **Gemini**
  - Uses `langchain-google-genai`
  - Model options:
    - `gemini-2.0-flash`
    - `gemini-2.5-flash`

---

## 🗄️ Database / Vector Storage

- Vector DB: `ChromaDB`
- Storage is persisted locally under `data/`
- `utils/vectorstore_handler.py`:
  - builds embeddings
  - loads existing vector store if present
  - appends new PDF text chunks when files are uploaded again

---

## 🛠️ Project Structure

```
.
├── app.py
├── requirements.txt
├── README.md
├── .env
├── data/
├── assets/
└── utils/
    ├── chat_handler.py
    ├── sidebar_handler.py
    ├── llm_handler.py
    ├── vectorstore_handler.py
    ├── pdf_handler.py
    ├── config.py
    └── developer_mode.py
```

- `app.py` — main Streamlit application
- `utils/chat_handler.py` — chat flow, response display, downloads
- `utils/sidebar_handler.py` — model selection and PDF upload UI
- `utils/llm_handler.py` — LangChain chain builder
- `utils/vectorstore_handler.py` — embedding + Chroma logic
- `utils/pdf_handler.py` — PDF text extraction and chunking
- `utils/config.py` — environment variables and model metadata
- `utils/developer_mode.py` — inspector for Chroma vectorstore

---

## 📦 Installation

```bash
git clone <your-repo-url>
cd rag-bot-chroma-main
python -m venv .venv
.venv/Scripts/activate      # Windows
# or source .venv/bin/activate on macOS/Linux
pip install -r requirements.txt
```

---

## 🔐 Required API Keys

Create a `.env` file with:

```env
GROQ_API_KEY=your-groq-key
GOOGLE_API_KEY=your-google-key
```

The project reads these keys in `utils/config.py` through `dotenv`.

---

## ▶️ Run Locally

```bash
streamlit run app.py
```

Then:
1. Choose a model provider
2. Pick a model
3. Upload PDFs
4. Submit and ask questions

---

## 💡 Notes

- This is a Streamlit app, so it should be run with `streamlit run app.py`
- `uvicorn app:app --reload` is not the correct command for this repo
- Keep secrets out of source control; use `.env` locally or Streamlit secrets in deployment

---

## 📌 Tech Stack

- UI: `Streamlit`
- Orchestration: `LangChain`
- Vector DB: `ChromaDB`
- Embeddings: `HuggingFace` + `Google Generative AI`
- PDFs: `pypdf`
- LLM Providers: `Groq`, `Google Gemini`

---

## ✅ What This Project Shows

- A clean, modular RAG architecture
- Real LLM provider support
- Local document storage + persistent retrieval
- Fast PDF-to-chat workflow
- Developer-friendly inspection and debugging tools
