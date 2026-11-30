# DBArena

A benchmark environment for database tasks: a Gymnasium environment over SQL databases (OLTP, analytics, OLAP, RAG), a task catalog with exact oracles and LLM-judged tasks, a standard observation format (`dbarena-observation/v1`), an admin GUI for task parametrization and manual stepping, an MCP server for AI agents, and a fully dockerized stack.

## Prerequisites

- **Docker Engine + Docker Compose v2** (Linux) or **Docker Desktop with the WSL2 backend** (Windows) — the only hard requirement. No host Python, pip, or Node is needed to run the stack.
- **Disk and RAM:** ~3 GB disk and 8 GB RAM for the core stack; add ≈40 GB (the SGLang image) and prefer 16 GB RAM if you enable in-stack embeddings.
- **Optional — NVIDIA GPU** for accelerated embeddings: Linux needs the driver plus `nvidia-container-toolkit`; Windows needs Docker Desktop (WSL2) plus an NVIDIA driver with WSL2 GPU support. Everything runs without a GPU.
- **Optional — `make`** (preinstalled on Linux/macOS; on Windows install it via Git Bash, Chocolatey, or Scoop). Every `make` target below has a plain `docker compose` equivalent shown alongside it.

## Deployment — Linux / macOS

All commands run from the repository root.

### 1. Configure

```bash
cp .env.example .env
```

Edit `.env`: change the database passwords (`ADMINDB_PASSWORD`, `TASKDB_PASSWORD`, `RAGDB_PASSWORD`) and, if the defaults collide with other services, the host ports (`FRONTEND_PORT=8080`, `BACKEND_PORT=8000`, `MCP_PORT=8090`, `ADMINDB_PORT=5433`, `TASKDB_PORT=5434`, `RAGDB_PORT=5435`). Secrets stay in `.env` — never commit it.

### 2. Build

```bash
make build                        # or: docker compose build
```

### 3. Start — always with the access overlay

```bash
docker compose -f docker-compose.yml -f docker-compose.access.yml up -d
```

> **Pitfall:** the base `docker-compose.yml` publishes no ports (the `dbarena` network is internal). Starting without the access overlay produces a healthy-looking but unreachable stack. Confirm the `PORTS` column is populated afterwards: `docker compose -f docker-compose.yml -f docker-compose.access.yml ps`.

### 4. Seed (idempotent)

```bash
make seed-tasks
```

`make seed-tasks` chains five idempotent steps — safe to re-run against already-seeded data:

| Step | Loads |
| --- | --- |
| `make seed` | TPC-C 5.11 (1 warehouse) into `taskdb` |
| `make seed-olap` | TPC-H SF 0.01 fixture into `./data/olapdb/olap-tpch.duckdb` |
| `make seed-ds` | TPC-DS SF 0.01 retail fixture into `./data/dsdb/tpcds.duckdb` |
| `make seed-ragdb` | incident-report corpus into `ragdb` (no embeddings yet) |
| `make tasks` | the starter task catalog into `admindb` |

Without `make`, run the equivalents: `docker compose --profile seed run --rm initializer`, then the same for `olapdb`, `dsdb`, and `ragdb-fixture`, and finally `docker compose exec -T backend python /opt/db/seed_tasks.py`.

### 5. Smoke-test

```bash
make smoke                        # or: docker compose exec -T backend python /opt/db/smoke_test.py
```

Verifies stack health, task CRUD through the API, seeded TPC-C queries, a playground round trip, OLAP and RAG round trips, CC episodes on the DuckDB fixtures (including rollback), and persisted episode history. Until the embedding lifecycle reports `ready`, exactly two checks fail — the RAG and the judged round trips. Step 6 fixes both.

### 6. Optional — RAG embeddings and the answer judge

#### (a) RAG embeddings — unlocks every `category: RAG` task

**With an NVIDIA GPU:**

```bash
docker compose -f docker-compose.yml -f docker-compose.embed-gpu.yml --profile embed up -d embed-server
```

**Without a GPU (CPU — works, slower):**

```bash
docker compose -f docker-compose.yml --profile embed up -d embed-server
```

> **Wait for `healthy` first:** the first start builds a multi-GB image and loads the model — it can take several minutes. Monitor the container (`docker ps --filter "name=embed-server"` shows the health state in STATUS, or follow `docker logs -f dbarena-embed-server-1`) and only then run:

```bash
make reembed                      # configures the endpoint from .env and waits until the lifecycle reports ready
make smoke                        # judged checks may still fail until (b) is done
```

The server is SGLang serving `BAAI/bge-large-en-v1.5` (1024-dimensional vectors) behind an OpenAI-compatible API, reachable from the stack as `http://embed-server:30000/v1`; force a device with `SGLANG_DEVICE=cpu`. Any other OpenAI-compatible `/v1/embeddings` endpoint (Ollama, LM Studio, OpenAI, ...) works too — point these `.env` variables at it:

```dotenv
EMBEDDING_BASE_URL=http://embed-server:30000/v1
EMBEDDING_API_KEY=
EMBEDDING_MODEL=BAAI/bge-large-en-v1.5
EMBEDDING_DIM=1024
```

#### (b) Answer judge — required only for LLM-judged tasks (for example `DBA-R03-001`)

> **There is no working default.** Judged submissions return a `judge_error` and the judged smoke checks stay red until an OpenAI-compatible chat endpoint is configured.

**Option 1 — set it in `.env` (bootstrap):**

```dotenv
# example: Ollama running on the host
JUDGE_LLM_BASE_URL=http://host.docker.internal:11434/v1
JUDGE_LLM_MODEL=llama3.1:8b
JUDGE_LLM_API_KEY=
```

Then recreate the judge container so the new values are picked up — a plain `restart` keeps the old environment:

```bash
docker compose -f docker-compose.yml -f docker-compose.access.yml up -d judge
```

**Option 2 — configure it live from the admin GUI:** stored values take precedence over `.env` and apply immediately on the next judged submission — no reload needed.

### 7. Open it

| What | Where |
| --- | --- |
| Admin GUI (playground, task editor) | `http://127.0.0.1:8080` |
| API health / docs | `http://127.0.0.1:8000/api/health` · `http://127.0.0.1:8000/api/docs` |
| MCP endpoint for AI agents | `http://127.0.0.1:8090/mcp` |
| `admindb` / `taskdb` (psql) | `127.0.0.1:5433` / `127.0.0.1:5434` |

## Deployment — Windows (PowerShell)

Same flow as Linux; the differences are the shell and `make`. From a PowerShell session in the repository root:

### 1. Configure

```powershell
Copy-Item .env.example .env
```

Edit `.env` exactly as in the Linux section (passwords, then ports only if they collide).

### 2. Build and start

```powershell
docker compose build
docker compose -f docker-compose.yml -f docker-compose.access.yml up -d
```

### 3. Seed (idempotent)

```powershell
docker compose --profile seed run --rm initializer
docker compose --profile seed run --rm olapdb
docker compose --profile seed run --rm dsdb
docker compose --profile seed run --rm ragdb-fixture
docker compose exec -T backend python /opt/db/seed_tasks.py
```

With `make` installed this is a single `make seed-tasks`.

### 4. Smoke-test

```powershell
docker compose exec -T backend python /opt/db/smoke_test.py
```

Same expectations as the Linux section: the RAG and judged checks stay red until the embedding lifecycle reports `ready`.

### 5. Optional — embeddings and judge

**With an NVIDIA GPU** (Docker Desktop with the WSL2 backend + NVIDIA driver with WSL2 GPU support):

```powershell
docker compose -f docker-compose.yml -f docker-compose.embed-gpu.yml --profile embed up -d embed-server
```

**Without a GPU (CPU — works, slower):**

```powershell
docker compose -f docker-compose.yml --profile embed up -d embed-server
```

> **Wait for `healthy` first:** the first start builds a multi-GB image and loads the model (several minutes). Monitor with `docker ps --filter "name=embed-server"`, then run the re-embed:

```powershell
docker compose exec -T backend python /opt/db/reembed.py
```

For the answer judge — `.env` setup plus the judge reload command, or the live admin GUI option — follow **Linux section, step 6 (b)**.

### 6. Open it

Same endpoints as the Linux section: GUI `http://127.0.0.1:8080`, API `http://127.0.0.1:8000`, MCP `http://127.0.0.1:8090/mcp`, `admindb` on `127.0.0.1:5433`, `taskdb` on `127.0.0.1:5434`.

## Day-to-day operations

```bash
make status                     # docker compose ps — check STATE and PORTS
make logs SERVICE=backend       # docker compose logs -f backend
make down                       # docker compose down — volumes preserved
make reset                      # stop, recreate, re-apply all seed data
```

**After code changes:** `docker compose restart` does not pick up image changes — rebuild the changed service and bring the stack back with the overlay:

```bash
docker compose build backend    # or mcp, frontend, judge, embed-server
docker compose -f docker-compose.yml -f docker-compose.access.yml up -d
```

**Resetting a store:** named volumes survive `down` — remove one for a true reset:

```bash
docker compose -f docker-compose.yml -f docker-compose.access.yml down
docker volume rm dbarena_admindb_data   # or dbarena_taskdb_data / dbarena_ragdb_data
docker compose -f docker-compose.yml -f docker-compose.access.yml up -d
make seed-tasks
```

The DuckDB fixtures are files (`./data/olapdb/olap-tpch.duckdb`, `./data/dsdb/tpcds.duckdb`): stop the backend, delete the file, then re-run `make seed-olap` or `make seed-ds` followed by `make tasks`.

## What's in the stack

| Service | Tech | Role | Host port (access overlay) |
| --- | --- | --- | --- |
| `backend` | FastAPI (Python 3.12) | Admin API + Gymnasium environment; owns all databases | `127.0.0.1:8000` |
| `frontend` | React + nginx | Admin GUI (proxies `/api` to the backend) | `127.0.0.1:8080` |
| `mcp` | Python MCP server | Streamable-HTTP MCP endpoint for AI clients | `127.0.0.1:8090` |
| `judge` | FastAPI | LLM answer judge for judged RAG tasks (internal only; configured via `JUDGE_LLM_*` or the admin GUI) | none |
| `embed-server` | SGLang (embed profile) | Local embedding model, OpenAI-compatible API (internal only) | none |
| `admindb` | PostgreSQL 17 | Task catalog, sessions, episode history, judge/embedding config | `127.0.0.1:5433` |
| `taskdb` | PostgreSQL 17 | OLTP playground database (TPC-C fixture) | `127.0.0.1:5434` |
| `ragdb` | PostgreSQL 17 + pgvector | RAG corpus + embeddings | declares `5435` — inert (internal only); reach it through the backend/GUI |

The analytics fixtures are DuckDB **files**, not services: `./data/olapdb/olap-tpch.duckdb` (TPC-H SF 0.01) and `./data/dsdb/tpcds.duckdb` (TPC-DS SF 0.01), bind-mounted into the backend. A DuckDB file allows one read-write process at a time; the backend owns each file between episodes, and state-check tasks roll back every write — including `CREATE TABLE` — at episode end.

Storage: named volumes `admindb_data` (catalog + config, DDL in `db/init`), `taskdb_data` (TPC-C), and `ragdb_data` (corpus + vectors) persist across `docker compose down`; the DuckDB fixtures live under `./data`. All seeding is idempotent.

## MCP: using DBArena from AI agents

The `mcp` service exposes the admin API to AI clients (Claude Desktop, IDE copilots, agent harnesses) over streamable-HTTP at `http://127.0.0.1:8090/mcp` — nine stateless tools: `dbarena_health`, `list_task_classifications`, `list_tasks` / `get_task`, `start_session`, `step_session` (`run_sql`, `describe_table`, `describe_tables`, `describe_schema`, `run_rag_query`, `submit_final_answer`), `reset_session` / `get_session`, and `get_interface`.

**stdio clients (e.g. Claude Desktop):** build once (`docker compose build mcp`), then add to the client's `mcpServers`:

```json
{
  "mcpServers": {
    "dbarena": {
      "command": "docker",
      "args": [
        "run", "--rm", "-i",
        "-e", "DBARENA_API_URL=http://host.docker.internal:8000",
        "-e", "MCP_TRANSPORT=stdio",
        "dbarena-mcp"
      ]
    }
  }
}
```

Without Docker on the client: `pip install -e ".[mcp]"` from the repository root and point the client at `python -m mcp_server` with `DBARENA_API_URL=http://127.0.0.1:8000`. Flags override environment variables (`python -m mcp_server --help` shows all); `DBARENA_TIMEOUT_SECONDS` defaults to 120.

## Development and tests (containerized)

```bash
docker build -t dbarena-dev -f dev/Dockerfile .
docker run --rm -v "$(pwd)":/app -w /app dbarena-dev python -m pytest tests/
docker run --rm -v "$(pwd)":/app -w /app dbarena-dev ruff check src tests db mcp_server
```

On Windows, replace `$(pwd)` with `${PWD}`. Integration tests need an ephemeral PostgreSQL via `TEST_PG_URL` — without it they skip silently (a green run may not have exercised them). Frontend development uses Vite with an `/api` proxy: `cd gui/frontend && npm install && npm run dev`.

## Benchmark evidence

benchmark_evidence/ holds the reviewed evidence supporting the paper's benchmark comparison: three selected family-level passes per agent—Codex, OpenWorker, and TarzanAI—across OLTP, OLAP, Analytics, and RAG, comprising 135 task executions per agent and 405 overall. Each agent folder contains its available source evidence, a consolidated metrics.json audit file, and a README documenting metric extraction, measurement rules, and historical corrections.

| Agent | Primary evidence | Documentation |
| --- | --- | --- |
| Codex | structured session logs (execution + review JSONL), retry reports, result artifacts | [benchmark_evidence/codex/README.md](benchmark_evidence/codex/README.md) |
| OpenWorker | token usage exports, session histories, retry and execution reports | [benchmark_evidence/openworker/README.md](benchmark_evidence/openworker/README.md) |
| TarzanAI | conversation histories and retry reports | [benchmark_evidence/tarzanai/README.md](benchmark_evidence/tarzanai/README.md) |

Each metrics.json traces every selected value (seconds, tokens, episode retries — per run and per task) to its source with line references and SHA-256 hashes, and records each agent's measurement scope.

## Authors

- **Ivan Conde-Sarmiento** — CISE Program, University of Puerto Rico, Mayagüez — ivan.conde@upr.edu
- **Manuel Rodriguez-Martinez** — CSE Department, University of Puerto Rico, Mayagüez — manuel.rodriguez7@upr.edu

## Acknowledgments

This material is based upon work supported by the National Science Foundation under Grant No. OAC-2407329. This paper was supported in part by a grant from the Center of Excellence for Transportation and Logistics (CETL) at University of Puerto Rico, Mayagüez. Any opinions, findings, and conclusions or recommendations expressed in this material are those of the author(s) and do not necessarily reflect the views of the National Science Foundation, or the CETL.

## License

DBArena is released under the [Apache License 2.0](LICENSE).
