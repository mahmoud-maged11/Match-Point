# WS09 - Cloud Deployment

## Final Deployment Scope

MATCHPOINT was deployed on Microsoft Azure in December 2026.

The accepted deployment reused the integrated application
and an existing validated warehouse publication.

Application code baseline:

    63544ce42795f35055360c21113b213ef386768d

## Infrastructure

| Component | Deployment |
|---|---|
| Cloud provider | Microsoft Azure |
| Virtual machine | Standard B4ms |
| Compute | 4 vCPU, 16 GB RAM |
| Operating system | Ubuntu 24.04 LTS |
| Containers | Docker and Docker Compose |
| Reverse proxy | Nginx |
| Transport security | HTTPS with Let's Encrypt |

## Deployed Components

- PostgreSQL 16 warehouse.
- SQL Server 2022 application database.
- ClickHouse 25.8 analytical database.
- ASP.NET Core backend.
- React frontend.
- Apache Airflow 3.3.2.
- Two static Power BI dashboard snapshots.

## Deployment Approach

The accepted PostgreSQL and ClickHouse datasets were
transferred using verified backups.

Application services were built from the accepted source
baseline and configured using environment-specific settings.

Sensitive configuration was maintained outside the repository.

Database and internal application ports were restricted
to loopback or private container networks.
Nginx provided public HTTP redirection and HTTPS access.

## Accepted Dataset

| Metric | Value |
|---|---:|
| Source listings | 14,181 |
| Canonical opportunities | 14,143 |
| Published Gold tables | 20 |
| Serving views | 15 |

These values describe the accepted deployment snapshot.

## Application Acceptance

The deployment was verified through health checks,
analytical API requests and user-confirmed browser tests.

Accepted browser workflows included registration, login,
profile management, opportunity discovery, filtering,
saved opportunities, recommendations, learning,
dashboard viewing and logout.

## Airflow Deployment

The scheduler, API server, DAG processor and metadata
database were deployed.

Both operational DAGs were discovered without import errors:

- ingestion_sources
- matchpoint_downstream

Both DAGs remained paused.

Cloud collection, transformation and publication execution
were outside the accepted deployment scope.

## Operational Maintenance

The application requires a running Azure virtual machine.

Stopping and deallocating the virtual machine interrupts
public application availability.

After restart, verify the public IP, HTTPS certificate,
database health, application services and Airflow state.

Airflow DAGs must remain paused unless execution is
explicitly authorized.

## Acceptance Boundaries

Deployment acceptance does not establish continuous
availability, automatic data refresh or complete
production security certification.

The Power BI website snapshots are static.

## Historical References

- [Final Application Integration](../FINAL_APPLICATION_INTEGRATION.md)
- [Docker Runtime Guide](../DOCKER_RUNTIME_GUIDE.md)
- [Acceptance Ledger](../PHASE_ACCEPTANCE_LEDGER.md)
- [Archived Early Project Overview](../../archive/ws09_legacy_project_overview.md)