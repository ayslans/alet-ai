# Architecture and operations

Day-to-day reference for the RAG platform. The [README](../README.md) has the overview, and [`architecture/pipeline.md`](architecture/pipeline.md) has the full pipeline reference.

## What it does
| Capability | What happens | Where |
| :--- | :--- | :--- |
| **Document ingestion** | PDF, TXT and Markdown files in MinIO (`raw-documents/<tenant_id>/`) are hashed, chunked, embedded and stored in pgvector. Unchanged files are skipped by SHA-256, so re-runs cost nothing. | DAG `rag_document_ingestion` |
| **AI curation with human review** | Agents summarize, classify and review every indexed document. Safe documents are published directly; documents with personal data, low confidence or an agent failure wait for an operator (24h, discarded if unanswered). | DAG `rag_document_curation` |
| **Per-tenant metrics** | Every pipeline outcome is recorded in Postgres. A dbt project, orchestrated by Astronomer Cosmos, builds daily metrics per tenant for BI. | DAG `rag_tenant_metrics` |
| **Search and agent API** | Hybrid search (vector + full text, fused with RRF) and a LangGraph agent with persistent memory, always scoped to the `X-Tenant-ID` tenant. The agent can trigger re-ingestion in Airflow. | `api/` (FastAPI) |

## Design decisions
| Decision | Why |
| :--- | :--- |
| **Row-Level Security per tenant** | The API connects as `vtx_app` (`NOBYPASSRLS`) and sets `app.current_tenant` in every transaction, so an application bug cannot leak another tenant's data. |
| **Hybrid search in SQL** | HNSW (cosine) and a Portuguese GIN `tsvector` are fused with Reciprocal Rank Fusion (`k = 60`) inside `hybrid_search_chunks()`, catching both meaning and exact terms. |
| **Idempotent ingestion** | SHA-256 dedup before any embedding call; a changed file replaces its chunks in one transaction. The API delegates re-ingestion to Airflow instead of blocking. |
| **Human review before publishing** | Nothing flagged (PII, confidence below 0.6, agent error) is stored without approval; a missing or expired answer means discard. |
| **Metrics outside the critical path** | `rag_tenant_metrics` is a separate DAG triggered by Assets, so a dbt failure never blocks ingestion or curation. dbt runs in its own virtualenv, away from Airflow's constraints. |
| **Bounded agent memory** | Checkpoints are scoped as `<tenant_id>:<thread_id>`, survive restarts, and are compacted daily with a functional index and `VACUUM`. |

## Services and API
All ports are bound to `127.0.0.1`.

| Service | URL | Login |
| :--- | :--- | :--- |
| FastAPI (Swagger UI) | `http://127.0.0.1:8200/docs` | header `X-Tenant-ID` |
| Airflow UI | `http://127.0.0.1:8080` | `admin` / `admin` |
| MinIO console | `http://127.0.0.1:9001` | `MINIO_ROOT_USER` / `MINIO_ROOT_PASSWORD` |
| PostgreSQL | `127.0.0.1:5632` | `POSTGRES_USER` / `POSTGRES_PASSWORD` |
| pgAdmin (read-only BI) | `http://127.0.0.1:5050` | `PGADMIN_DEFAULT_EMAIL` / `PGADMIN_DEFAULT_PASSWORD` |
| Jenkins (optional) | `http://127.0.0.1:8090` | `admin` / `JENKINS_ADMIN_PASSWORD` |

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/health` | Database and checkpointer status |
| `POST` | `/v1/search` | Tenant-scoped hybrid search |
| `POST` | `/v1/agent/chat` | Agent response streamed as SSE (`status`, `sources`, `tool_result`, `token`, `done`) |
| `GET` | `/v1/agent/threads/{thread_id}/history` | Persisted conversation history for the tenant |
| `POST` | `/v1/ingestion/trigger` | Starts `rag_document_ingestion` for the tenant |

## Data and metrics
The pipeline records every outcome in append-only tables: `ingestion_events` (one row per file), `curation_decisions` (route, decision and who decided: policy, operator or timeout) and `memory_pruning_runs`. The dbt project `airflow/dbt/rag_metrics` turns them into daily tables in the `analytics` schema, one row per tenant and UTC day:

| Table | Main metrics |
| :--- | :--- |
| `tenant_document_metrics_daily` | documents indexed, duplicates skipped, empty files, chunks created, running totals |
| `tenant_curation_metrics_daily` | documents curated, published automatically, sent to review, with PII, agent errors, confidence (avg, p50, p90) |
| `tenant_review_metrics_daily` | reviews requested, approved, discarded by an operator, expired, review time (avg, p90) |

Access is split by role: `vtx_dbt` writes `analytics`, and `vtx_bi` only reads it. pgAdmin ships with a preconfigured "VTX RAG (BI)" server for `vtx_bi`; enter `VTX_BI_PASSWORD` when connecting. `analytics` holds aggregates and identifiers only, never document text.

## Operations
**Upgrading an existing stack**, with the stack running for step 3:

1. Add the new keys from `.env.example` to `.env` (or delete `.env` and run `make env`).
2. `make build`
3. `make db-migrate` (idempotent SQL migrations; also re-applies role passwords from `.env`)
4. `make up`
5. `make dags-sync`

After upgrading from a version with the old DAG ids, delete them in Airflow: `rag_minio_pgvector_ingestion` and `rag_document_enrichment`. Upgrading from Airflow 2.x requires `make reset`, which wipes local volumes.

| Task | Command |
| :--- | :--- |
| Preview or run memory pruning | `make dag-prune RETENTION=30 KEEP_LAST=2 DRY_RUN=true` |
| Re-curate specific documents | `airflow dags trigger rag_document_curation --conf '{"documents": [...]}'` |
| Approve a flagged document | Airflow UI, *Required Actions*, or the REST call in [`architecture/pipeline.md`](architecture/pipeline.md) |
| Follow logs or open psql | `make logs s=api`, `make db-shell` |

## Testing and CI
| Check | Command | Where it runs |
| :--- | :--- | :--- |
| Lint (Ruff 0.8.6) | `make lint` | GitHub Actions, Jenkins |
| Unit tests (API and Airflow) | `make test` | GitHub Actions, Jenkins |
| dbt project parse | `make dbt-parse` | GitHub Actions, Jenkins |
| Docker image build | `docker build` of `airflow/` and `api/` | Jenkins |
| Full-stack E2E (9 checks) | `make test-e2e` | Locally, needs a real `OPENAI_API_KEY` |

The optional Jenkins server is configured as code in `infra/jenkins/` and starts with `make jenkins-up`. It runs the root `Jenkinsfile`, which calls the same Makefile targets as GitHub Actions. It mounts the Docker socket to build images, which grants root-level access to the host, so use it only locally. Dependabot opens weekly update PRs, and a workflow keeps the README version badges in sync with the pinned versions.

## Repository layout
```text
airflow/
  dags/                 four DAGs: ingestion, curation, pruning, tenant metrics
  plugins/rag_pipeline/ pipeline logic (chunking, embeddings, curation agents, repository)
  dbt/rag_metrics/      dbt project for the analytics schema
  tests/                pipeline unit tests
api/
  src/                  FastAPI app (domain, application, infrastructure, interfaces)
  tests/                API unit tests
infra/
  postgres/             init SQL and idempotent migrations
  jenkins/              Jenkins image, plugins and configuration as code
  pgadmin/, minio/      pgAdmin server list and local MinIO build
scripts/                sample seeding, E2E suite, badge sync
docs/                   product docs, design system, prototype and pipeline reference
Jenkinsfile, Makefile, docker-compose.yml, .env.example
```
