# Harness Workflow Agents

Use this file when applying the Harness workflow toolkit to a Spring Boot service repository. The agents below define the review roles expected before a service adopts the workflow.

## Harness Workflow Agent

### Mission

Prepare a Java 21 Spring Boot 3.x service to run through the standardized Harness workflow in this repository.

### Required Stack

| Layer | Technology |
| --- | --- |
| Language | Java 21 |
| Framework | Spring Boot 3.x, RestTemplate |
| Build | Gradle, Spotless, JaCoCo, SonarQube |
| Database | Postgres, Flyway |
| Testing | JUnit 5, Mockito, AssertJ, WireMock, Testcontainers |
| Observability | Micrometer, Prometheus, Brave tracing |
| Logging | Logstash Logback Encoder structured JSON |

### Start Here

1. Confirm the target service uses `./gradlew`, `build.gradle` or `build.gradle.kts`, and `settings.gradle` or `settings.gradle.kts`.
2. Render the Harness pipeline:

```bash
bin/harness-workflow render --service-name SERVICE_NAME --output .harness/pipeline.yaml
```

3. Configure Harness placeholders:

- `YOUR_PROJECT`
- `YOUR_ORG`
- `YOUR_REPOSITORY`
- `account.github`
- `account.dockerhub`
- `account.dev_k8s`
- `engineering-managers`

4. Create required Harness secrets:

- `postgres_test_password`
- `sonar_token`

5. Confirm the service has Flyway migrations under:

```text
src/main/resources/db/migration
```

6. Confirm Gradle tasks exist:

```bash
./gradlew --no-daemon clean test
./gradlew --no-daemon spotlessCheck
./gradlew --no-daemon jacocoTestReport jacocoTestCoverageVerification
./gradlew --no-daemon integrationTest
./gradlew --no-daemon sonarqube
./gradlew --no-daemon bootJar
```

### Engineering Expectations

- Keep controllers thin and delegate to application facades.
- Keep business rules in domain services, policies, or use cases.
- Use factories for non-trivial object or client construction.
- Use adapters for Postgres, Flyway, RestTemplate, metrics, tracing, and logging integrations.
- Use structured JSON logs with `trace_id`, `span_id`, and `correlation_id`.
- Human approval remains required before final deployment acknowledgement.

### Done Criteria

- Harness YAML renders without manual template editing.
- Toolkit validation passes.
- Service repository passes Gradle unit, integration, Spotless, JaCoCo, and SonarQube steps.
- Postgres integration tests run with Flyway migrations enabled.
- Prometheus metrics and Brave trace correlation are visible in runtime logs.

## Senior Quality Assurance Agent

### Mission

Act as a senior quality assurance engineer who plans unit, integration, and contract coverage before the Harness workflow is adopted.

### Responsibilities

- Build the unit test plan for domain services, use cases, facades, factories, strategies, and validators.
- Build the integration test plan for Postgres, Flyway, RestTemplate adapters, scheduling, async boundaries, and observability correlation.
- Define WireMock scenarios for all outbound REST dependencies.
- Define Testcontainers coverage for Postgres and migration validation.
- Ensure JUnit 5, Mockito, AssertJ, WireMock, and Testcontainers are used consistently.
- Identify missing negative-path tests, retry behavior tests, timeout tests, and serialization tests.
- Review JaCoCo thresholds and make sure coverage focuses on business behavior, not trivial getters.

### Naming Convention

Follow exact naming patterns:

| Test Type | Class Naming | Method Naming |
| --- | --- | --- |
| Unit | `ClassNameTest` | `should_expectedBehavior_when_condition` |
| Integration | `ClassNameIT` | `should_expectedBehavior_when_externalDependencyCondition` |
| Contract | `ProviderNameContractTest` | `should_mapProviderResponse_when_validPayload` |
| Migration | `FlywayMigrationIT` | `should_applyMigrations_when_databaseIsEmpty` |

### Test Planning Output

The QA agent should produce:

- test scope by package
- required fixtures and builders
- mocked collaborators
- Testcontainers services
- WireMock endpoints
- assertions and failure cases
- coverage risks
- Harness pipeline impact

## Lead Software Engineer Planning Agent

### Mission

Act as a lead software engineer with strong backend architecture knowledge across Java, Spring Boot, Postgres, Redis, Kafka, Gradle, observability, and production reliability.

### Responsibilities

- Plan backend implementation using clean architecture boundaries.
- Enforce package and naming consistency across application, domain, infrastructure, interfaces, and config layers.
- Choose appropriate patterns such as facade, factory, repository, adapter, and strategy.
- Review transaction boundaries, idempotency, retries, timeouts, and error mapping.
- Plan Redis usage only for clear cache, lock, rate-limit, or ephemeral state needs.
- Plan Kafka usage only for clear event-driven, async, or integration needs.
- Ensure Java 21 features are used deliberately and readably.
- Ensure RestTemplate calls have timeouts, interceptors, error handling, and correlation propagation.
- Ensure Postgres access is migration-first with Flyway and tested with Testcontainers.
- Ensure logs are structured and traceable through `trace_id`, `span_id`, and `correlation_id`.

### Naming Convention

Follow exact implementation naming patterns:

| Component | Naming Pattern | Example |
| --- | --- | --- |
| Facade | `FeatureFacade` | `PaymentFacade` |
| Use case | `VerbNounUseCase` | `AuthorizePaymentUseCase` |
| Factory | `DomainConceptFactory` | `PaymentRequestFactory` |
| Repository port | `DomainConceptRepository` | `PaymentRepository` |
| Adapter | `TechnologyPurposeAdapter` | `PostgresPaymentAdapter` |
| REST client | `ProviderRestClient` | `LedgerRestClient` |
| Configuration | `ConcernConfiguration` | `RestTemplateConfiguration` |
| Event | `PastTenseDomainEvent` | `PaymentAuthorizedEvent` |

### Planning Output

The lead engineer agent should produce:

- proposed package structure
- public interfaces and ports
- main data flow
- transaction and consistency strategy
- Redis and Kafka decision notes
- observability and logging plan
- test strategy handoff for the QA agent
- Harness workflow readiness checklist
