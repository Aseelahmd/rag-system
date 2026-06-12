# RAG System

A Retrieval-Augmented Generation (RAG) system that combines document retrieval with language generation using OpenAI and ChromaDB.

## Overview

This project implements a RAG pipeline with the following components:

- **Ingestion** (`src/ingestion/`): Document loading and preprocessing
- **Embeddings** (`src/embeddings/`): Vector embedding generation and management
- **Vectorstore** (`src/vectorstore/`): ChromaDB-based vector storage and retrieval
- **Retrieval** (`src/retrieval/`): Query processing and document retrieval
- **Generation** (`src/generation/`): LLM-powered response generation

## Prerequisites

- Python 3.8+
- OpenAI API key

## Setup

1. **Clone or navigate to the project directory:**
   ```bash
   cd /Users/aseel/rag-system
   ```

2. **Create a virtual environment (recommended):**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables:**
   - Copy `.env.example` to `.env`:
     ```bash
     cp .env.example .env
     ```
   - Add your OpenAI API key to `.env`:
     ```
     OPENAI_API_KEY=your_openai_api_key_here
     ```

## Project Structure

```
rag-system/
├── main.py                 # Entry point
├── requirements.txt        # Project dependencies
├── .env.example           # Environment template
├── data/                  # Data directory for documents
├── src/
│   ├── ingestion/         # Document loading and preprocessing
│   ├── embeddings/        # Embedding generation
│   ├── vectorstore/       # Vector database operations
│   ├── retrieval/         # Query and retrieval logic
│   └── generation/        # LLM response generation
└── tests/                 # Test suite

```

## Dependencies

- **openai**: OpenAI Python client for LLM interactions
- **chromadb**: Vector database for storing and retrieving embeddings
- **python-dotenv**: Environment variable management

## Usage

Run the main application:
```bash
python main.py
```

## Development

### Running Tests

```bash
pytest tests/
```

### Adding Documents

Place your documents in the `data/` directory. Supported formats depend on the ingestion module implementation.

## License

[Add your license information here]
