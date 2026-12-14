# MATCHPOINT Backend

ASP.NET Core 10 Web API for opportunity discovery,
personalized recommendations, career profiles,
saved opportunities and market intelligence.

## Architecture

- Domain: entities, enums and domain rules.
- Application: DTOs, interfaces, validation and matching.
- Infrastructure: persistence, authentication and services.
- API: HTTP endpoints and application configuration.

## Database Integration

- SQL Server: transactional application data using EF Core.
- PostgreSQL Gold: opportunity discovery and taxonomy.
- ClickHouse: analytical insights and pipeline freshness
  when ClickHouse integration is enabled.
- PostgreSQL analytics repositories remain available
  when ClickHouse integration is disabled.

## Authentication

ASP.NET Core Identity and JWT-based authentication
support protected application operations.

## Testing

Run the backend test suite from the backend directory:

    dotnet test MatchPoint.slnx

Default integration tests do not replace dedicated
SQL Server provider acceptance.

## Documentation

- [Setup Guide](docs/setup.md)
- [API Contract](docs/api-contract.md)
- [HTTP Requests](requests.http)
- [Final Integration](../docs/engineering/FINAL_APPLICATION_INTEGRATION.md)
- [Docker Runtime](../docs/engineering/DOCKER_RUNTIME_GUIDE.md)

## Contributor

Mahmoud: Backend Development.