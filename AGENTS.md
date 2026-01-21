# AGENTS.md

This file contains guidelines and commands for agentic coding agents working in this repository.

## Project Overview

This is a Python FastAPI RAG (Retrieval-Augmented Generation) API that:
- Uses ChromaDB for vector storage and retrieval
- Integrates with Ollama for LLM inference (tinyllama model)
- Provides REST endpoints for querying and adding knowledge
- Containerized with Docker and deployable on Kubernetes

## Build and Development Commands

### Environment Setup
```bash
# Create and activate virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
# or
venv\Scripts\activate     # Windows

# Install dependencies
pip install fastapi uvicorn chromadb ollama
```

### Running the Application
```bash
# Run development server
uvicorn app:app --reload --host 0.0.0.0 --port 8000

# Run production server
uvicorn app:app --host 0.0.0.0 --port 8000

# Initialize database with content
python embed.py
```

### Docker Commands
```bash
# Build Docker image
docker build -t rag-app .

# Run container
docker run -p 8000:8000 rag-app

# Build and run in one command
docker build -t rag-app . && docker run -p 8000:8000 rag-app
```

### Kubernetes Commands
```bash
# Apply Kubernetes configurations
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

# Check deployment status
kubectl get deployments
kubectl get pods
kubectl get services

# Clean up
kubectl delete -f deployment.yaml
kubectl delete -f service.yaml
```

### Testing
```bash
# No formal test suite currently exists
# Test endpoints manually:
# POST /query with {"q": "your question"}
# POST /add with {"text": "your content"}

# Health check
curl http://localhost:8000/docs
```

## Code Style Guidelines

### Python Structure
- Use Python 3.11+ (Dockerfile specifies 3.11-slim)
- Follow PEP 8 style guidelines
- Use type hints where appropriate
- Keep functions small and focused

### Import Organization
```python
# Standard library imports first
import uuid
from typing import Optional

# Third-party imports next
from fastapi import FastAPI
import chromadb
import ollama

# Local imports last (if any)
```

### Error Handling
- Use try-except blocks for external service calls
- Return structured error responses with status field
- Log errors appropriately (consider adding logging)

### API Design Patterns
- Use FastAPI for REST endpoints
- Return JSON responses with consistent structure
- Use POST for operations that modify data
- Include status and message fields in responses

### Database Operations
- Use ChromaDB PersistentClient for vector storage
- Collection name: "docs"
- Generate UUIDs for document IDs
- Handle empty query results gracefully

### File Organization
```
/
├── app.py          # Main FastAPI application
├── embed.py        # Database initialization script
├── k8s.txt         # Sample knowledge base content
├── Dockerfile      # Container configuration
├── deployment.yaml # K8s deployment config
├── service.yaml    # K8s service config
├── db/            # ChromaDB data directory
└── venv/          # Virtual environment
```

### Naming Conventions
- Variables: snake_case
- Functions: snake_case
- Classes: PascalCase
- Constants: UPPER_CASE
- Files: snake_case.py

### Dependencies
- FastAPI: Web framework
- ChromaDB: Vector database
- Ollama: LLM inference
- Uvicorn: ASGI server
- UUID: Unique identifier generation

### Security Considerations
- No authentication currently implemented
- Consider adding API keys or JWT tokens
- Validate input data
- Sanitize user queries before processing

### Performance Notes
- ChromaDB handles vector similarity search efficiently
- Ollama integration may have latency considerations
- Consider caching frequently accessed documents
- Monitor memory usage with large document sets

### Development Workflow
1. Make changes to Python files
2. Test locally with uvicorn
3. Build Docker image to test containerization
4. Deploy to Kubernetes for production testing
5. Update documentation as needed

### Environment Variables
- OLLAMA_HOST: Ollama server endpoint (used in K8s config)
- Default: localhost:11434 for local development

### Logging
- Consider adding structured logging
- Log API requests and responses
- Monitor ChromaDB operations
- Track Ollama inference calls

## Important Notes

- The database persists in the `./db` directory
- Run `embed.py` after starting fresh to populate initial data
- Ollama must be running and accessible for LLM inference
- The application uses tinyllama model by default
- Kubernetes deployment assumes Minikube or similar environment