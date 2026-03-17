# DataQuery Agent

A natural language to SQL agent that converts business questions into executable SQL queries against a star-schema data warehouse. Built with LangGraph for multi-step agent orchestration and a RAG (Retrieval-Augmented Generation) pipeline for schema-aware SQL generation.

![Python](https://img.shields.io/badge/Python-3.12+-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-0.128+-green)
![Vue](https://img.shields.io/badge/Vue-3.5-brightgreen)
![LangGraph](https://img.shields.io/badge/LangGraph-1.0+-orange)

## Architecture

```
User Question
      │
      ▼
┌─────────────────┐
│ Extract Keywords │  ← spaCy NLP (POS tagging + lemmatization)
└─────────────────┘
      │
      ▼
┌─────────────────────────────────────────────┐
│         3-Way Parallel RAG Retrieval         │
│  ┌──────────┐  ┌──────────┐  ┌───────────┐  │
│  │  Column   │  │  Metric  │  │   Value   │  │
│  │  Recall   │  │  Recall  │  │  Recall   │  │
│  │ (Qdrant)  │  │ (Qdrant) │  │   (ES)    │  │
│  └──────────┘  └──────────┘  └───────────┘  │
└─────────────────────────────────────────────┘
      │
      ▼
┌─────────────────┐
│  Merge & Filter  │  ← LLM-based table/metric selection
└─────────────────┘
      │
      ▼
┌─────────────────┐
│  Generate SQL    │  ← LLM with full schema context
└─────────────────┘
      │
      ▼
┌─────────────────┐
│ Validate & Fix   │  ← Syntax check + LLM correction loop
└─────────────────┘
      │
      ▼
┌─────────────────┐
│  Execute SQL     │  ← Against star-schema DW
└─────────────────┘
```

## Key Features

- **Multi-path RAG retrieval**: Parallel vector search (Qdrant) for column/metric recall + full-text search (Elasticsearch) for value matching, maximizing schema coverage
- **LangGraph agent orchestration**: 12-node directed graph with conditional branching, parallel execution, and retry logic for SQL correction
- **LLM-powered query understanding**: Uses keyword expansion prompts to bridge the gap between natural language and database schema
- **Self-correcting SQL pipeline**: Validates generated SQL against the database, automatically detects and fixes errors through an LLM correction loop
- **Streaming SSE responses**: Real-time progress updates streamed to the frontend via Server-Sent Events

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Agent Framework | LangGraph |
| LLM | Google Gemini 2.5 Flash (via LangChain) |
| Embedding | BGE-large-en-v1.5 (1024-dim) via HuggingFace TEI |
| Vector DB | Qdrant |
| Full-text Search | Elasticsearch 8.x |
| Backend | FastAPI (async), SQLAlchemy |
| Frontend | Vue 3 + Vite |
| Database | MySQL 8.0 (star schema) |
| Tokenizer | spaCy (en_core_web_sm) |
| Infra | Docker Compose |

## Data Model

Star schema with 4 dimension tables and 1 fact table:

- `fact_order` — 200 order records with amount, quantity, dates
- `dim_region` — US states and regions (California, New York, Texas, etc.)
- `dim_customer` — 20 customers with membership levels (Gold/Silver/Bronze/Platinum)
- `dim_product` — 30 products across 6 categories (Electronics, Apparel, Food, etc.)
- `dim_date` — Date dimension for time-based analysis

## Quick Start

### Prerequisites

- Docker & Docker Compose
- Python 3.12+
- Node.js 18+
- A Google Gemini API key

### 1. Download the embedding model

```bash
pip install huggingface-hub
huggingface-cli download BAAI/bge-large-en-v1.5 --local-dir docker/embedding/bge-large-en-v1.5
```

### 2. Start infrastructure

```bash
docker compose up -d
```

This launches MySQL, Elasticsearch, Qdrant, and the embedding service.

### 3. Configure API key

```bash
cp backend/conf/app_config.yaml.example backend/conf/app_config.yaml
# Edit app_config.yaml and set your API key
```

### 4. Install dependencies & build knowledge base

```bash
cd backend
pip install -e .
python -m spacy download en_core_web_sm
python -m app.scripts.build_meta_knowledge -c conf/meta_config.yaml
```

### 5. Start the application

```bash
# Terminal 1: Backend
cd backend
python main.py

# Terminal 2: Frontend
cd frontend
npm install && npm run dev
```

Open http://localhost:5173 and try:
- *"What is the total sales revenue by region?"*
- *"Show me the top 5 customers by order amount"*
- *"Which brand had the highest sales in California?"*

## Benchmark

Evaluated using **Execution Accuracy (EX)** — the industry-standard metric for Text-to-SQL systems (used by Spider, BIRD benchmarks). Each query result is validated against gold-standard SQL output, not just query success.

**Overall: 95.6% EX on 45 queries across 9 categories**

```
Category                        Accuracy
────────────────────────────────────────
Simple Aggregation              █████ 5/5  (100%)
Single Dimension Filtering      █████ 5/5  (100%)
Multi-Dimension Analysis        █████ 5/5  (100%)
Ranking / Top-N                 █████ 5/5  (100%)
Computed Metrics                █████ 5/5  (100%)
Time-Based                      ████░ 4/5  ( 80%)
Complex Multi-Table Joins       █████ 5/5  (100%)
Ambiguous / Colloquial          ████░ 4/5  ( 80%)
Edge Cases & Stress Tests       █████ 5/5  (100%)
────────────────────────────────────────
Total                          43/45 (95.6%)
```

Run the benchmark yourself:
```bash
cd backend
python tests/test_accuracy.py
```

## Demo

![DataQuery Agent Demo](docs/demo-screenshot.png)

*The agent processes a natural language query through 12 pipeline stages and returns structured results.*

## Example Queries

| Natural Language Question | Generated SQL |
|--------------------------|---------------|
| Total revenue by region | `SELECT r.region_name, SUM(f.order_amount) FROM fact_order f JOIN dim_region r ON ... GROUP BY r.region_name` |
| Gold members with most orders | `SELECT c.customer_name, COUNT(*) FROM fact_order f JOIN dim_customer c ON ... WHERE c.membership_level = 'Gold' GROUP BY ... ORDER BY ... DESC` |
| Monthly sales trend for Electronics | `SELECT d.month, SUM(f.order_amount) FROM fact_order f JOIN dim_product p ON ... JOIN dim_date d ON ... WHERE p.category = 'Electronics' GROUP BY d.month` |

## Project Structure

```
├── docker-compose.yaml
├── docker/mysql/              # DDL + seed data
├── backend/
│   ├── main.py                # FastAPI entry point
│   ├── conf/                  # App config + meta config
│   ├── prompts/               # 7 LLM prompt templates
│   └── app/
│       ├── agent/
│       │   ├── graph.py       # LangGraph workflow definition
│       │   ├── state.py       # Agent state schema
│       │   └── nodes/         # 12 agent nodes
│       ├── api/               # REST endpoints (SSE streaming)
│       ├── clients/           # DB/ES/Qdrant/Embedding clients
│       ├── repositories/      # Data access layer
│       ├── services/          # Business logic
│       └── scripts/           # Knowledge base builder
└── frontend/                  # Vue 3 SPA
```

## License

MIT
