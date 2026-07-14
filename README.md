# Modular RAG Pipeline with Langchain

> A modular and extensible Retrieval-Augmented Generation (RAG) pipeline built using LangChain, featuring customizable data loaders, embeddings, and vector stores (FAISS/ChromaDB), along with explorations into Agentic RAG and Vectorless RAG architectures.

## Overview

This repository provides a modular, production-ready foundation for building and evaluating Retrieval-Augmented Generation (RAG) systems. By decoupling the core components (data ingestion, embedding, vector storage, and retrieval), it allows developers to easily swap out underlying technologies or models as needed.

## Key Features

- 🧩 **Modular Architecture:** Cleanly separated components located in the `src/` directory (`data_loader.py`, `embedding.py`, `vectorstore.py`, `search.py`).
- 🗄️ **Flexible Vector Storage:** Supports multiple backend vector databases including FAISS, ChromaDB, and Typesense.
- 🤖 **LLM Integrations:** Seamlessly integrates with OpenAI and Groq via LangChain.
- 🧠 **Advanced RAG Concepts:** Includes experimental notebooks covering Agentic RAG (using LangGraph), Vectorless RAG implementations, and RAG evaluation techniques.
- 🚀 **Quick Start:** Includes a ready-to-use `app.py` script that demonstrates a complete end-to-end document summarization and Q&A flow.

## Project Structure

```text
├── agenticrag/         # Agentic RAG exploration using LangGraph
├── notebook/           # Jupyter notebooks for experiments and evaluation
├── src/                # Core modular RAG components
│   ├── data_loader.py  # Document ingestion and parsing
│   ├── embedding.py    # Embedding model integrations
│   ├── search.py       # Retrieval and generation logic
│   └── vectorstore.py  # Vector database management (FAISS, etc.)
├── app.py              # Main execution script
├── requirements.txt    # Project dependencies
└── README.md           # Project documentation
```

## Setup & Installation

1. Create a virtual environment and activate it:

   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```

2. Install the required dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Set up your environment variables (e.g., API keys for OpenAI, Groq, etc.) in a `.env` file.

## Usage

You can use the provided `app.py` as a starting point to run your RAG pipeline:

```python
from src.data_loader import load_all_documents
from src.vectorstore import FaissVectorStore
from src.search import RAGSearch

if __name__ == "__main__":
    # 1. Load documents
    docs = load_all_documents("data")

    # 2. Initialize and load vector store
    store = FaissVectorStore("faiss_store")
    # store.build_from_documents(docs) # Build if not already built
    store.load()

    # 3. Search and summarize
    rag_search = RAGSearch()
    query = "What is attention mechanism?"
    summary = rag_search.search_and_summarize(query, top_k=3)

    print("Summary:", summary)
```
