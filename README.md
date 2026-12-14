# MATCHPOINT

**Your Next Opportunity Starts Here.**

MATCHPOINT is an opportunity discovery, personalized recommendation and labor market intelligence platform for students, fresh graduates and job seekers in Egypt.

## Problem and Solution

Career opportunities are fragmented across multiple platforms. MATCHPOINT consolidates opportunity information into a unified discovery experience, supported by a structured data pipeline, personalized recommendations and market analytics.

## Features

- Multi-source opportunity discovery, search and filtering.
- Authentication and personalized profiles.
- Opportunity recommendations, skill gap analysis and learning recommendations.
- Saved opportunities and application tracking.
- Native market analytics and Power BI dashboard snapshots.

## Architecture

```mermaid
flowchart TD
    A[Opportunity sources] --> B[Python collectors]
    B --> C[Validation and normalization]
    C --> D[PostgreSQL Bronze]
    D --> E[dbt staging and intermediate models]
    E --> F[Silver]
    F --> G[Gold]
    G --> H[ClickHouse publication]
    G --> I[ASP.NET Core API]
    H --> I
    H --> J[Power BI]
    K[SQL Server] <--> I
    I <--> L[React frontend]
    J --> M[Dashboard snapshots]
    M --> L
    N[Apache Airflow] -.-> B
    N -.-> E
    N -.-> H
```

## Technology Stack

| Layer | Technology |
|---|---|
| Collection | Python, Requests, Beautiful Soup, Pydantic |
| Warehouse | PostgreSQL 16 |
| Transformation | SQL, dbt |
| Analytical serving | ClickHouse 25.8 |
| Orchestration | Apache Airflow 3.3.2 |
| Backend | ASP.NET Core |
| Application database | SQL Server 2022 |
| Frontend | React, TypeScript, Vite |
| Business intelligence | Power BI |
| Infrastructure | Docker, Docker Compose, Nginx, Azure |
| Version control | Git, GitHub |

## Operational Collection Scope

| Source | Collection unit | Strategy |
|---|---|---|
| Wuzzuf | Jobs | Full |
| EgyIncs | Jobs | Incremental |
| EgyIncs | Courses | Incremental |
| NTI | Training | Full |
| Devpost | Hackathons and competitions | Full |

Four active sources and five collection units constitute the final operational scope. ITIDA is temporarily paused; Forasna and UN Volunteers are excluded from current collection; Bayt is decommissioned. Historical records remain subject to eligibility rules.

## Data Engineering

MATCHPOINT uses batch-oriented ELT with validation and normalization before Bronze ingestion.

- **Bronze:** source listings, collection runs, content history, observations, invalid records and checkpoints.
- **Silver:** standardization, lifecycle evaluation, deduplication and canonical opportunity identification.
- **Gold:** dimensions, facts, bridges and analytical marts.

The documented warehouse baseline contains six Bronze tables, ten migrations, six dbt seeds and 44 dbt models, including 20 Gold models.

## Orchestration and Analytical Publication

The two primary operational Airflow DAGs are `ingestion_sources` and `matchpoint_downstream`. Upstream collection and downstream transformation/publication are coordinated through completeness and eligibility gates. ClickHouse uses protected release-based publication and consumer-facing serving views.

## Application and Analytics

The ASP.NET Core API supports the React frontend, using SQL Server for transactional application data and PostgreSQL and ClickHouse for opportunity and analytical workloads.

The final Power BI delivery contains two dashboards:

1. Market Overview.
2. Students & Fresh Graduates.

Editable Power BI project artifacts are retained. The website displays static dashboard snapshots, not interactive Power BI embeds. Native application analytics remain interactive.

## Accepted Data Snapshot

These figures describe the documented December 2026 accepted release, not current live production statistics.

| Metric | Value |
|---|---:|
| Source listings | 14,181 |
| Canonical opportunities | 14,143 |
| Published Gold tables | 20 |
| Serving views | 15 |
| Active opportunities | 5,042 |
| Unknown lifecycle | 8,773 |
| Expired opportunities | 238 |
| Closed opportunities | 90 |

## Repository Structure

| Directory | Purpose |
|---|---|
| `scrapers/` | Collection and ingestion |
| `database/` | Warehouse schema and migrations |
| `dbt/` | Transformation models and tests |
| `clickhouse/` | Analytical database configuration |
| `clickhouse_loader/` | Analytical publication |
| `airflow/` | Orchestration |
| `backend/` | ASP.NET Core application |
| `frontend/` | React application |
| `analytics/` | Power BI artifacts |
| `tests/` | Automated tests |
| `tools/` | Engineering and validation utilities |
| `docs/` | Project and engineering documentation |

## Getting Started

Prerequisites: Git, Docker with Docker Compose, and Python 3.12 for local collector development. Power BI Desktop is required to edit the standalone dashboards.

```bash
git clone https://github.com/mahmoud-maged11/Match-Point.git
cd Match-Point
```

Create a local `.env` from `.env.example` and configure environment-specific values securely. Validate the Compose configuration:

```bash
docker compose config --quiet
```

Follow the [Docker runtime guide](docs/engineering/DOCKER_RUNTIME_GUIDE.md) for initialization, startup order and integration. A fresh environment requires an authorized collection and publication workflow or a prepared dataset before populated analytics are available. Do not replay migrations against an initialized warehouse or run acceptance fixtures against production.

## Testing and Deployment

Component tests and scoped acceptance evidence are documented in the [acceptance ledger](docs/engineering/PHASE_ACCEPTANCE_LEDGER.md). Historical test results do not substitute for fresh-clone validation.

MATCHPOINT was deployed to Azure using Docker, Nginx and HTTPS. The application passed documented browser acceptance checks. Cloud Airflow was deployed with its operational DAGs paused; live cloud collection and publication were outside the accepted deployment scope. See the [deployment documentation](docs/engineering/WS09/README.md).

## Security and Limitations

Use environment-based configuration, restrict database network exposure, protect authentication credentials, and respect source access policies and rate limits. Do not commit secrets or expose raw diagnostic configuration.

Source availability and lifecycle evidence vary. Historical snapshots are not live statistics. Power BI snapshots do not refresh automatically on the website. Cloud pipeline execution was not accepted as part of deployment. Consult the engineering evidence for scope-specific limitations.

## Documentation

- [Project documentation](docs/)
- [Data contract](docs/data_contract.md)
- [Architecture decisions](docs/architecture_decisions.md)
- [Docker runtime guide](docs/engineering/DOCKER_RUNTIME_GUIDE.md)
- [Airflow final delivery](docs/engineering/AIRFLOW_FINAL_DELIVERY.md)
- [Final application integration](docs/engineering/FINAL_APPLICATION_INTEGRATION.md)
- [Power BI](analytics/powerbi/README.md)
- [Azure deployment](docs/engineering/WS09/README.md)
- [Acceptance ledger](docs/engineering/PHASE_ACCEPTANCE_LEDGER.md)

Historical engineering evidence is retained and must be interpreted within its original date and scope.

## Team Contributions

| Team member | Responsibilities |
|---|---|
| Mahmoud | Web Scraping, Backend Development, Frontend Development |
| Momen | Data Warehouse, dbt Transformations, Data Quality |
| Ramadan | Power BI, ClickHouse |
| Andrew | ClickHouse, Apache Airflow |
| Abdelrahman | Apache Airflow |

## License

See the repository license for applicable terms.
