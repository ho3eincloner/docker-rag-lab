# Docker RAG Lab

A hands-on project for learning how to build, containerize, and evolve Python-based AI applications.

## Overview

Docker RAG Lab is a learning project focused on building the foundations of Retrieval-Augmented Generation (RAG) systems.

The project currently provides a lightweight REST API built with FastAPI and runs inside a Docker container. It will gradually evolve into a document-based question-answering system.

## Tech Stack

- **Python 3.12**
- **FastAPI** — REST API development
- **Uvicorn** — ASGI server
- **Docker** — Application containerization

## Current Features

- FastAPI application
- Root endpoint (`GET /`)
- Health check endpoint (`GET /health`)
- Docker image build and container execution
- Git version control and GitHub repository

## Getting Started

### Prerequisites

- Docker Desktop or Docker Engine
- Git

### Build the Docker Image

```bash
docker buildx build --load -t rag-lab:v2 .
```

### Run the Container

```bash
docker run -d --name rag-api -p 8000:8000 rag-lab:v2
```

### Test the API

Root endpoint:

```http
GET /
```

Example response:

```json
{
  "message": "Hello from RAG Lab API"
}
```

Health check:

```http
GET /health
```

Example response:

```json
{
  "status": "ok"
}
```

### Interactive API Documentation

Once the container is running, open:

http://localhost:8000/docs

## Next step: Papyrus RAG Lab

This repository is the first Docker + FastAPI exercise. It intentionally stops at two endpoints and does not include document ingestion, retrieval, or a language model.

For the end-to-end implementation, see [Papyrus RAG Lab](https://github.com/ho3eincloner/papyrus-rag-lab): local document ingestion, multilingual retrieval, Qwen-generated answers with citations, and a Persian React UI, all wired together with Docker Compose.

## License

To be defined.
