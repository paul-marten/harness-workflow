# Service Architecture Contract

Spring Boot services using this workflow should follow clean architecture boundaries. The goal is to make CI meaningful: tests should validate business behavior without being tangled in framework details.

## Package Layout

Use a structure close to:

```text
com.company.service
  application
    facade
    usecase
    port
  domain
    model
    service
    policy
  infrastructure
    postgres
    flyway
    resttemplate
    telemetry
    logging
  interfaces
    rest
    messaging
    scheduler
  config
```

## Pattern Guidance

| Pattern | Use For |
| --- | --- |
| Facade | Stable application entrypoints for controllers, message consumers, and schedulers |
| Factory | Creating domain objects or provider clients with non-trivial construction rules |
| Repository | Persistence abstractions owned by the application or domain boundary |
| Adapter | Postgres, Flyway, RestTemplate, observability, logging, and external service integrations |
| Strategy | Swappable business policies, routing, pricing, validation, or retry choices |

## Dependency Direction

Dependencies should point inward:

```text
interfaces -> application -> domain
infrastructure -> application ports
```

The domain layer should not depend on Spring, RestTemplate, JDBC, JPA, Flyway, Micrometer, Brave, or logging implementations.

## Clean Code Rules

- Keep controllers thin; delegate to facades or use cases.
- Keep transaction boundaries in application services, not controllers.
- Do not put business rules in JPA entities, RestTemplate adapters, Flyway migrations, or DTO mappers.
- Prefer constructor injection.
- Keep methods small enough that failure behavior is obvious.
- Name ports by business intent, for example `PaymentLedger` instead of `PaymentRepository` when the domain language is ledger-focused.
- Test domain services without Spring when possible.
- Test adapters with integration tests against real dependencies or Testcontainers.
