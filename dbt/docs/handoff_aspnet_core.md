# Current Warehouse-to-Backend Handoff

## Component Ownership

- Mahmoud: Backend and collection.
- Momen: Data warehouse and dbt.

## Integration Boundaries

The ASP.NET Core backend consumes canonical opportunities
and taxonomy from PostgreSQL Gold through warehouse repositories.

ClickHouse supplies market insights and pipeline freshness
when enabled by application configuration.

SQL Server stores transactional application-domain data.

Warehouse transformation and publication responsibilities
remain outside the transactional application database.

## Data Semantics

- Data Contract v3.0.0.
- Canonical opportunity grain.
- Source-level attribution.
- Explicit lifecycle and unknown-value semantics.
- Release-aware analytical consumption.

The actual API contract is authoritative for response shapes.

## References

- [Backend API Contract](../../backend/docs/api-contract.md)
- [Backend Setup](../../backend/docs/setup.md)
- [Data Contract](../../docs/data_contract.md)
- [Final Integration](../../docs/engineering/FINAL_APPLICATION_INTEGRATION.md)
- [Airflow Delivery](../../docs/engineering/AIRFLOW_FINAL_DELIVERY.md)