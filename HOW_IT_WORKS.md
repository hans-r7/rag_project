# How the Document Policy RAG Assistant Works

This project is a small Retrieval-Augmented Generation (RAG) system. It answers questions from a collection of policy text files by retrieving relevant passages first and then giving those passages to a language model.

## The flow at a glance

```text
Text policy files
  -> Load documents
  -> Split into chunks
  -> Create embeddings
  -> Store in ChromaDB
  -> Retrieve relevant chunks for a question
  -> Send context and question to Mistral
  -> Return an answer, sources, and response time
```

## 1. Load the documents

The notebook starts by reading all `.txt` files in the `docs/` directory. Each document is kept as a dictionary containing its full text and filename.

```python
{
    "content": "...document text...",
    "filename": "Attendance_Rules.txt"
}
```

The filename is preserved so the system can show which document was used to answer a question.

## 2. Split documents into chunks

Long documents are not embedded or retrieved as one large block. The `chunk_text()` function divides them into chunks of up to 500 characters, with 50 characters repeated between consecutive chunks.

```python
CHUNK_SIZE = 500
OVERLAP = 50
```

The next chunk starts 450 characters after the previous chunk starts. The overlap helps preserve meaning when a sentence or rule falls near a chunk boundary.

Each chunk also receives metadata:

```python
{
    "source": "Attendance_Rules.txt",
    "chunk_id": 0
}
```

This is a simple fixed-size character chunking strategy. A future version could use sentence-, section-, or semantic-aware chunking to avoid splitting a rule in the middle.

## 3. Create embeddings

The project uses the Hugging Face model `sentence-transformers/all-MiniLM-L6-v2` to convert each text chunk into an embedding: a numeric vector representing its semantic meaning.

```python
embeddings = embedder.embed_multiple(chunk_texts)
```

Embeddings allow the application to find text with similar meaning, rather than matching only exact keywords. For example, a question about missing class can retrieve an "excused absences" rule even when the wording is different.

## 4. Index chunks in ChromaDB

The project stores the original chunk text, its embedding, and metadata in ChromaDB, a persistent vector database.

```python
vector_db.add_chunks(chunk_texts, embeddings, chunk_metadatas)
```

The local database is created in `student_chroma_db/`. It is generated data, so it is excluded from version control and can be rebuilt from the source documents.

## 5. Retrieve evidence for a user question

When a user asks a question, the application converts that question into an embedding using the same embedding model.

```python
query_embedding = embedder.embed_text(question)
```

It then searches ChromaDB for the three nearest chunks:

```python
results = vector_db.search(query_embedding, top_k=3)
```

Those three chunks are the retrieved context. Their metadata provides the source filenames for the answer.

## 6. Augment the prompt and generate an answer

The application combines the retrieved chunks and the user's question into a prompt:

```text
Answer the question based on the context below.

Context:
[retrieved chunks]

Question: [user question]

Answer:
```

The prompt is sent to a local `mistral:7b` model through Ollama at `http://127.0.0.1:11434`. The model generates a natural-language answer using the retrieved context.

This is the key RAG idea: the documents are not used to retrain the model. They are retrieved and supplied in the prompt only when a related question is asked.

## 7. Return a traceable result

The `rag_query()` function returns:

```python
{
    "question": question,
    "answer": answer,
    "sources": sources,
    "contexts": retrieved_chunks,
    "time": elapsed_time
}
```

The notebook displays the answer, the source document names, and response time. Keeping the retrieved chunks and sources makes it easier to inspect why the system answered the way it did.

## 8. Evaluate the system

The notebook runs a small test set of questions and records:

- average response latency;
- whether each query retrieved any context;
- retrieval hit rate; and
- source documents used.

The retrieval hit rate only confirms that some context was returned. It does not prove that the retrieved passages were correct or that the generated answer was fully faithful. A stronger production evaluation would also measure source relevance and answer correctness.

## Key limitations

- Only `.txt` documents are supported.
- Character-based chunks can cut through a sentence or numbered rule.
- The language model can still infer beyond the retrieved text unless the prompt explicitly instructs it to say when information is unavailable.
- Re-indexing into an existing database may conflict with reused chunk IDs, so rebuild the local database after changing source documents.
