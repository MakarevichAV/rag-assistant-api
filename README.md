# RAG Assistant API

Backend service for a document-based RAG (Retrieval-Augmented Generation) knowledge assistant.

The API manages knowledge-base documents, creates vector embeddings, performs semantic retrieval, and generates grounded answers with source references.

## Features

- Upload and delete knowledge-base documents
- Automatic document chunking and indexing
- Vector similarity search
- RAG-based question answering
- Source attribution for generated answers
- REST API for frontend integration

## Tech Stack

- Python
- FastAPI
- LangChain
- Ollama
- PostgreSQL
- pgvector
- Docker

## Architecture

Client
  ↓
FastAPI
  ↓
RAG Service
  ├── LangChain
  ├── Ollama Embeddings
  ├── Ollama LLM
  └── PostgreSQL + pgvector

## API

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/health` | Health check |
| GET | `/api/documents` | List knowledge-base documents |
| POST | `/api/documents` | Upload and index a document |
| DELETE | `/api/documents/{filename}` | Delete a document |
| POST | `/api/ask` | Ask a question using RAG |

## Frontend

The React frontend is maintained separately in:

`rag-assistant-ui`
