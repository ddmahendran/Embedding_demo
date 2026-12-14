# ChromaDB – Embedding and Metadata Filtering

## About the Project
This project demonstrates how to generate text embeddings using Sentence Transformers and store them in ChromaDB. It also implements metadata-based filtering and semantic similarity search to retrieve relevant information based on user queries.

## Technologies Used
- Python
- Google Colab
- ChromaDB
- Sentence Transformers
- all-MiniLM-L6-v2 Embedding Model

## Concepts Implemented

1. **Text Embeddings:** Convert text documents into numerical vectors using Sentence Transformers.
2. **Vector Database:** Store and manage embeddings using ChromaDB.
3. **Persistent Storage:** Store vector data using ChromaDB PersistentClient.
4. **Metadata Creation:** Assign categories to documents, such as AI, Programming, Database, and Web Development.
5. **Metadata Filtering:** Retrieve documents belonging to a selected category.
6. **Semantic Similarity Search:** Find relevant documents based on the meaning of a user query.
7. **Cosine Distance:** Measure the similarity between query and document embeddings.
8. **Relevance Threshold:** Filter out less relevant documents using a cosine distance threshold.

## How It Works

1. Create sample text documents.
2. Generate unique IDs for each document.
3. Assign metadata to documents.
4. Generate embeddings using the Sentence Transformer model.
5. Store documents, embeddings, and metadata in ChromaDB.
6. Accept a user query and category.
7. Generate an embedding for the query.
8. Apply metadata filtering and semantic similarity search.
9. Retrieve relevant documents based on the selected category and similarity threshold.

## Example

**User Input:**
- Query: Explain Python
- Category: Programming

**Retrieved Information:**
- Python is a popular programming language.

The system filters documents by the Programming category and uses cosine distance to exclude less relevant results.

## Installation

```bash
pip install chromadb sentence-transformers
```

## Embedding Model

`all-MiniLM-L6-v2`

## Repository Structure

```text
embedding_demo/
│
├── ChromaDB_Metadata_Filtering.ipynb
└── README.md
```

## Learning Outcome

Through this practical, I learned how to:
- Generate text embeddings.
- Store vectors in a vector database.
- Perform metadata filtering.
- Implement semantic similarity search.
- Retrieve relevant information using ChromaDB.

## Future Enhancement

Integrate this retrieval system into a Retrieval-Augmented Generation (RAG) application to provide context-aware answers using Large Language Models.

---

**Project:** ChromaDB Embedding and Metadata Filtering  
**Domain:** Generative Artificial Intelligence  
**Purpose:** Hands-on learning and practical implementation of vector database concepts.
