# Order Analytics Pipeline

An event-driven data pipeline that ingests e-commerce order events, transforms them 
into business-ready metrics, and serves them via a REST API — built to mirror how 
production data platforms move data from raw events to decision-ready insights.

## Problem

E-commerce and fintech platforms generate high-volume order/transaction events that 
need to become reliable, queryable metrics (revenue, top products, failure rates) 
for downstream consumers — dashboards, other services, or business teams. This 
project simulates that pipeline end-to-end, with production concerns like 
idempotency and backfills in mind, not just a one-time batch script.

## Architecture

[Order Event Generator]
      ↓

[Raw Landing Zone] (Postgres: raw schema)
      ↓

[Airflow DAG] — orchestrates the pipeline on a schedule
      ↓

[dbt] — staging → intermediate → mart models
      ↓

[Postgres: analytics schema]
      ↓

[FastAPI] — serves metrics via REST endpoints

*(diagram image coming soon — will replace this ASCII version)*

## Tech Stack

- **Orchestration:** Airflow
- **Transformation:** dbt
- **Storage:** PostgreSQL
- **Serving Layer:** FastAPI
- **Infra:** Docker Compose (fully local, no cloud account required to run)

## Status

🚧 In active development. Building in public — see commits for progress.

- [ ] Order event generator
- [ ] Raw landing zone + Postgres schema
- [ ] Airflow DAG (scheduling + orchestration)
- [ ] dbt models (staging → marts)
- [ ] FastAPI serving layer
- [ ] Tests
- [ ] Architecture diagram (proper image)

## Running Locally

```bash
docker-compose up
```

*(full instructions coming as each piece is built)*

## Why This Project

Built to demonstrate production data engineering patterns — orchestration, 
transformation modeling, and API design — using tools I use daily (FastAPI) 
alongside tools I'm actively deepening (Airflow, dbt).
