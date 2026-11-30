# RAG Learning Hub 📚🤖

A hands-on collection of notes, notebooks, code samples, and learning resources for **Retrieval-Augmented Generation (RAG)** and related generative AI topics. Explore the fundamentals, experiment with different retrieval strategies, and build toward advanced RAG workflows.

> **This repository is a learning collection, not one packaged application.** Individual notebooks and subprojects may have their own dependencies, data, and API-key requirements.

## What You’ll Find 🧭

### Core RAG prototype

The Python files in the repository root demonstrate a basic document-to-answer pipeline:

1. **Load documents** from a data folder.
2. **Split documents** into overlapping text chunks.
3. **Create embeddings** with Sentence Transformers.
4. **Index and retrieve** chunks using a FAISS vector store.
5. **Generate a response** from retrieved context using a Groq-hosted language model.

Key files include `app.py`, `data_loader.py`, `embedding.py`, `vectorstore.py`, and `search.py`.

### Advanced RAG examples

`Advanced_Rag_Codes-main/` contains focused modules and notebooks covering:

- Document loaders and text splitting
- Embeddings and vector stores
- Similarity, MMR, BM25, and hybrid retrieval
- RAG fusion, HyDE, and agentic RAG
- Graph RAG, evaluation, and advanced retrievers

### Notebooks and learning resources

- `RAG Code/` — RAG, LangChain, Hugging Face, vector database, and related AI notebooks
- `memory-in-llms-main/` — short-term and long-term memory examples
- `AI/` — generative AI and image-generation experiments
- `Notes/` and `RAG_CampusX/` — reference notes, slides, and study materials
- Root-level notebooks, PDFs, images, and presentations — additional AI, NLP, and RAG resources

## Core RAG Workflow 🏗️

```text
Documents → Loading → Chunking → Embeddings → FAISS retrieval → LLM response
```

The root prototype uses `all-MiniLM-L6-v2` for embeddings, a local FAISS index for similarity search, and Groq for response generation. The related notebooks and subprojects may use other models or vector databases.

## Getting Started ⚙️

### 1. Create a Python environment

Python 3.10 or newer is recommended for the root requirements. In PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 2. Prepare documents

The root document loader accepts PDF, TXT, CSV, XLSX, DOCX, and JSON files. Put the documents you want to index in a `data/` folder at the repository root.

### 3. Configure model access

The RAG search prototype uses a Groq model. Configure a valid Groq API key before using the generation step. Keep credentials out of notebooks, source control, and shared files; use environment variables or a local, ignored `.env` file when the code is configured to read them.

### 4. Explore the examples

Open the relevant `.ipynb` notebook in Jupyter or VS Code. Subprojects under `Advanced_Rag_Codes-main/` have their own `requirements.txt` files; install dependencies for the specific module you plan to use rather than installing every subproject’s requirements at once.

## Notes Before Running the Root Prototype ⚠️

The root Python prototype is an educational starting point and needs a little setup before it runs end-to-end:

- Its modules are stored at the repository root, while some imports refer to a `src` package. Align the imports or place the modules in a `src/` package.
- The example app expects a prepared FAISS index under `faiss_store/`. Build an index from your documents before loading it.
- The Groq client needs a valid API key; do not put a real key in committed code or notebooks.

These notes apply to the root prototype; individual notebooks and subprojects may have different setup instructions.

## Safety and Secrets 🔐

- Never commit API keys, access tokens, passwords, or private credentials.
- Use environment variables or a local `.env` file excluded from Git.
- If a credential was committed or shared, revoke it and create a replacement.
- Review each notebook’s dependencies and external service usage before running it.

## Contributing 🌱

Improvements are welcome: clarify notebook instructions, add small reproducible examples, and document dependencies or required API access. Keep secrets and generated data out of commits.
