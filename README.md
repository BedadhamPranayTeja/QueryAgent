# QueryAgent — Natural Language Database Explorer

An AI-powered tool that lets you explore any PostgreSQL database using natural language. Connect your database, visualize its schema, and ask questions in plain English — the agent generates SQL, asks for your approval, and returns results.

## Architecture

```
┌─────────────┐     ┌─────────────────┐     ┌──────────────────┐
│  Streamlit   │────▶│  FastAPI Server  │────▶│  Ollama (Local)  │
│  Frontend    │◀────│  + Agent Layer   │◀────│  CodeLlama/SQL   │
└─────────────┘     └────────┬────────┘     └──────────────────┘
                             │
                    ┌────────┴────────┐
                    ▼                 ▼
            ┌────────────┐   ┌──────────────┐
            │  App DB     │   │  User's DB    │
            │  (Postgres) │   │  (Read-Only)  │
            └────────────┘   └──────────────┘
```

## Features

- **Secure Database Connection** — Provide credentials to connect to any PostgreSQL instance. Credentials are held in-memory only (never persisted).
- **Schema Visualization** — Automatically fetches table structures, columns, and foreign key relationships and renders them as an interactive diagram.
- **Natural Language Queries** — Ask questions in plain English. The AI agent translates them into SQL.
- **Human-in-the-Loop Approval** — Every generated SQL query is shown to the user for review before execution. Nothing runs without your explicit approval.
- **Read-Only Enforcement** — Enforced at multiple layers: database role, SQL AST validation, and statement parsing.
- **Local LLM** — Powered by Ollama running locally. Your data never leaves your infrastructure.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | Streamlit |
| Backend | FastAPI (Python) |
| AI/LLM | Ollama (containerized) — CodeLlama, SQLCoder, or DeepSeek-Coder |
| App Database | PostgreSQL (containerized) |
| Orchestration | Docker Compose |

## Getting Started

### Prerequisites

- Docker & Docker Compose
- GPU recommended for Ollama (CPU works but slower)

### Run

```bash
git clone https://github.com/your-username/query-agent.git
cd query-agent
docker compose up --build
```

| Service | URL |
|---------|-----|
| Frontend | `http://localhost:8501` |
| API | `http://localhost:8000` |
| API Docs | `http://localhost:8000/docs` |

## How It Works

1. **Login** — Authenticate with the app.
2. **Connect** — Enter your PostgreSQL host, port, database, and credentials.
3. **Explore** — The system fetches `information_schema` and renders your DB structure.
4. **Ask** — Type a natural language question (e.g., _"What are the top 10 customers by order count?"_).
5. **Review** — The agent proposes a SQL query with an explanation. You approve or reject.
6. **Results** — Approved queries execute read-only against your database and results are displayed as tables or charts.

## Security

| Layer | Mechanism |
|-------|-----------|
| Credentials | In-memory only, encrypted at rest during session, never persisted to disk or database |
| DB Connection | Connects with a read-only role; `SET default_transaction_read_only = ON` |
| SQL Validation | AST parsing rejects any non-`SELECT` statement; deny-list for dangerous functions |
| Query Limits | `SET statement_timeout` prevents long-running queries |
| Network | All services run in an isolated Docker network; Ollama has no internet access |

## Project Structure

```
query-agent/
├── docker-compose.yml
├── frontend/
│   ├── Dockerfile
│   ├── app.py                 # Streamlit app
│   ├── components/
│   │   ├── auth.py            # Login/signup UI
│   │   ├── schema_viewer.py   # ER diagram renderer
│   │   ├── chat.py            # Chat interface
│   │   └── approval.py        # SQL approval flow
│   └── requirements.txt
├── backend/
│   ├── Dockerfile
│   ├── main.py                # FastAPI entrypoint
│   ├── routers/
│   │   ├── auth.py            # Auth endpoints
│   │   ├── connections.py     # DB connection management
│   │   └── queries.py         # Query execution
│   ├── services/
│   │   ├── agent.py           # LLM orchestration
│   │   ├── schema.py          # Schema extraction
│   │   └── validator.py       # SQL validation
│   └── requirements.txt
├── ollama/
│   └── Dockerfile             # Ollama with pre-pulled model
└── README.md
```

## Roadmap

- [x] Architecture design
- [ ] **V1** — Login, connect DB, schema list, single-turn Q&A with approval
- [ ] **V2** — Visual ER diagram, multi-turn chat with context, result charts
- [ ] **V3** — Saved connections (opt-in), query history, CSV export, MySQL support

## Tradeoffs

| Decision | Upside | Downside |
|----------|--------|----------|
| Streamlit | Fast to build, Python-only | Limited UI flexibility, doesn't scale well for many concurrent users |
| Local Ollama | Full data privacy, zero API cost | Needs GPU for speed; smaller models are less accurate than cloud LLMs |
| Read-only only | Safe and trustworthy | Can't support write operations even when users want them |
| In-memory credentials | Minimal security risk | Users must re-enter credentials each session |

## License

MIT
