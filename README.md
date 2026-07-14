# Document Policy RAG Assistant

A small Retrieval-Augmented Generation (RAG) project that answers questions about policy documents. The notebook retrieves relevant passages from local text files and uses a local Mistral model, served with Ollama, to generate a grounded answer.

## What it does

1. Loads the `.txt` policy documents in `docs/`.
2. Splits each document into 500-character chunks with a 50-character overlap.
3. Creates embeddings with `sentence-transformers/all-MiniLM-L6-v2`.
4. Stores the chunks, embeddings, and source metadata in ChromaDB.
5. Embeds a user's question and retrieves the three closest chunks.
6. Sends the question and retrieved context to local Mistral through Ollama.
7. Returns the answer, source filenames, retrieved context, and elapsed time.

## Repository structure

```text
.
├── student_rag_project_final.ipynb  # Completed RAG pipeline
├── rag_helpers.py                   # Embedding, ChromaDB, Ollama, and display helpers
├── docs/
│   ├── Attendance_Rules.txt
│   ├── Cheating_Rules.txt
│   └── School_Parking_Rules.txt
├── test_setup.ipynb                 # Optional environment checks
├── dockerfile                       # Local Ollama + Mistral image
├── docker_starter.md                # Docker setup instructions
├── docker_commands.md               # Docker command reference
└── .gitignore
```

`student_chroma_db/` is created locally when the notebook runs. It is generated data and is intentionally not committed.

## Prerequisites

- Python 3.12 or later
- Docker Desktop
- At least 8 GB of RAM (16 GB recommended)

Install the Python packages:

```bash
pip install sentence-transformers chromadb requests
```

## Run locally

1. Build and start the local Ollama/Mistral container:

   ```bash
   docker build -f dockerfile -t ollama-mistral-img .
   docker run -d --rm --name ollama-mistral-offline -p 127.0.0.1:11434:11434 ollama-mistral-img
   ```

2. Open `student_rag_project_final.ipynb` in Jupyter or VS Code.

3. Run the cells in order. The notebook loads the files in `./docs`, creates the ChromaDB index in `./student_chroma_db`, and runs example questions.

4. To use your own source material, replace or add `.txt` files in `docs/`, then recreate the vector database before re-indexing.

## Implementation details

- **Chunking:** Fixed-size character chunking: 500 characters per chunk with 50-character overlap. The 50-character overlap preserves context at chunk boundaries.
- **Embeddings:** `sentence-transformers/all-MiniLM-L6-v2` converts chunks and questions into semantic vectors.
- **Vector database:** ChromaDB stores vectors with the source filename and chunk number as metadata.
- **Retrieval:** The query retrieves the top three closest chunks (`TOP_K = 3`).
- **Generation:** Ollama serves `mistral:7b` locally at `http://127.0.0.1:11434`.

## Evaluation

The notebook includes three example questions and reports:

- average end-to-end response latency;
- whether each query returned context;
- retrieval hit rate; and
- source documents used.

The retrieval hit rate indicates that context was returned; it is not, by itself, a measure of answer correctness. A stronger evaluation would also measure source relevance and answer faithfulness.

## Limitations and next steps

- The loader currently supports `.txt` files only; it does not ingest Word, PDF, or Excel files.
- Character-based chunking can split a sentence or numbered rule. A next iteration could use sentence-, section-, or semantic-aware chunking.
- The prompt could explicitly require the model to say it does not know when the retrieved context does not contain the answer.
- Re-running the indexer against an existing collection may conflict with reused chunk IDs. Clear and rebuild `student_chroma_db/` when changing the source documents.

## Project scope

This repository focuses on the document-policy RAG pipeline. Separate Excel-analysis and agent experiments from the original course workspace are intentionally excluded.
