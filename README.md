# DataQuery Agent

Natural-language-to-SQL demo for a star-schema warehouse. The system uses LangGraph to orchestrate schema retrieval, SQL generation, validation, correction, execution, and real-time progress streaming to a React UI.

## Highlights

- LangGraph directed workflow with parallel Qdrant/Elasticsearch retrieval branches.
- FastAPI async backend with Server-Sent Events for live pipeline progress.
- React frontend that shows agent stages, generated/corrected SQL, and result tables.
- MySQL star-schema warehouse with metadata-driven schema context.
- Qdrant vector recall for columns and metrics, Elasticsearch full-text recall for values.
- Redis cache for embeddings and retrieval results.
- SQL validation and self-correction loop with read-only SQL guardrails.
- PostgreSQL query and node-level execution logs.
- MCP server exposing query, table-listing, and schema tools for AI assistants.
- Docker Compose deployment target for an EC2 demo.

## Architecture

```text
User question
  -> Extract keywords
  -> Parallel retrieval
       -> Column recall: Qdrant + Redis cache
       -> Metric recall: Qdrant + Redis cache
       -> Value recall: Elasticsearch + Redis cache
  -> Merge retrieved context
  -> Filter tables and metrics
  -> Add database/date context
  -> Generate SQL
  -> Validate SQL
       -> success: execute SQL
       -> failure: correct SQL and revalidate, up to 3 attempts
  -> Stream SQL, progress, and results to React UI
```

## Tech Stack

| Layer | Technology |
| --- | --- |
| Agent orchestration | LangGraph |
| Backend | FastAPI, SQLAlchemy async |
| Frontend | React, Vite, nginx |
| LLM | Google Gemini via LangChain |
| Embeddings | BGE-large-en-v1.5 via HuggingFace TEI |
| Warehouse | MySQL 8 |
| Vector search | Qdrant |
| Full-text search | Elasticsearch 8 |
| Cache | Redis |
| Logging | PostgreSQL |
| Deployment | Docker Compose on EC2 |

## Local/EC2 Quick Start

1. Create the environment file:

```bash
cp .env.example .env
vim .env
```

Set `GEMINI_API_KEY`.

2. Download the embedding model before the first run:

```bash
pip install huggingface-hub
huggingface-cli download BAAI/bge-large-en-v1.5 --local-dir docker/embedding/bge-large-en-v1.5
```

3. Start the stack:

```bash
docker compose up -d --build
```

4. Build the metadata knowledge base after MySQL, Qdrant, Elasticsearch, and the embedding service are ready:

```bash
docker compose run --rm dq-backend python -m app.scripts.build_meta_knowledge -c conf/meta_config.yaml
```

5. Open the demo:

```text
http://<EC2_PUBLIC_IP>/
```

Health check:

```bash
curl http://localhost:8000/health
```

## EC2 Notes

For a simple portfolio deployment, a single EC2 instance with Docker Compose is enough. Open inbound security-group ports `22` and `80`. Keep backend and data-service ports closed to the public unless you need temporary debugging access.

Useful commands:

```bash
docker compose ps
docker compose logs -f dq-backend
docker compose logs -f dq-frontend
docker compose restart dq-backend
```

## Benchmark

The repository includes a reproducible execution-accuracy smoke benchmark:

```bash
cd backend
python tests/test_accuracy.py
```

Latest checked report: `43/45`, or `95.6%` execution accuracy across 45 queries in 9 categories. The benchmark validates returned result content, not only whether SQL execution succeeds.

## MCP Server

The MCP server wraps the FastAPI backend and exposes:

- `query_database`
- `list_tables`
- `get_table_schema`

Run it after the backend is available:

```bash
cd mcp_server
python server.py --backend-url http://localhost:8000
```

## Example Questions

- What are the total sales by region?
- Top 5 customers by order amount
- Which brand has the highest sales?
- Monthly revenue trend for Electronics in the South
- Percentage of total sales by region

## Project Layout

```text
backend/      FastAPI, LangGraph workflow, retrieval, SQL execution
frontend/     React UI and nginx production image
docker/       MySQL/PostgreSQL seed scripts
mcp_server/   MCP stdio server for assistant integration
docs/         Screenshots and project notes
```
