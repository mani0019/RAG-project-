# Enterprise IT Support Agentic RAG Copilot

An AI-powered enterprise IT support assistant that uses **Agentic RAG** to answer employee queries from internal knowledge bases and external web sources when required.

Built using **Python, LangGraph, LangChain, FastAPI, Pinecone, Groq, and Tavily**.

## Features

- **Agentic Workflow:** Uses LangGraph for intelligent routing and conditional decision-making.
- **Knowledge Retrieval:** Searches internal company documents using Pinecone vector search.
- **Evidence Grading:** Evaluates retrieved context before generating responses.
- **Query Rewriting:** Rewrites weak queries and retries retrieval when evidence is insufficient.
- **Web Search Fallback:** Uses Tavily to retrieve external information when internal knowledge is unavailable.
- **Document Ingestion:** Supports PDF, DOCX, TXT, and Markdown files.
- **REST APIs:** Provides FastAPI endpoints for chat, health checks, and document uploads.
- **Audit Logging:** Uses SQLite to track agent execution paths.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core development |
| LangGraph | Agent workflow orchestration |
| LangChain | LLM and retrieval integration |
| FastAPI | Backend REST APIs |
| Pinecone | Vector database |
| Groq | LLM inference |
| Tavily | External web search |
| HuggingFace | Text embeddings |
| SQLite | Audit logging |
| HTML, CSS, JavaScript | Frontend |

## Architecture

```text
User Query
    |
    v
  FastAPI
    |
    v
 LangGraph
    |
    v
Private Knowledge Retrieval
    |
    v
 Evidence Grading
    |
    +------ Good Evidence ------> Generate Answer
    |
    +------ Weak Evidence ------> Tavily Web Search
                                      |
                                      v
                                Grade Evidence
                                      |
                                      v
                                Generate Answer
```

## Installation

**1. Clone the repository**

```bash
git clone https://github.com/YOUR_USERNAME/Enterprise-IT-Support-Agentic-RAG-Copilot.git
cd Enterprise-IT-Support-Agentic-RAG-Copilot
```

**2. Create a virtual environment**

```bash
python -m venv venv
venv\Scripts\activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Configure environment variables**

Create a `.env` file in the root directory:

```env
GROQ_API_KEY=your_groq_api_key
OPENAI_API_KEY=your_openai_api_key
TAVILY_API_KEY=your_tavily_api_key
PINECONE_API_KEY=your_pinecone_api_key

PINECONE_INDEX_NAME=fde-it-support-rag
PINECONE_NAMESPACE=company-it-kb

ADMIN_API_KEY=your_secure_admin_key
APP_ENV=development
```

**5. Ingest sample documents**

```bash
python ingest_sample_kb.py
```

**6. Start the application**

```bash
python run.py
```

Open the application at:

`http://127.0.0.1:8000`

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Application health check |
| POST | `/api/chat` | Submit user queries |
| POST | `/api/ingest` | Upload knowledge-base documents |

## Supported Documents

- PDF
- DOCX
- TXT
- Markdown

## Security

- API keys are managed through environment variables.
- Administrative document uploads require authentication.
- Never commit `.env` files or expose API credentials.
