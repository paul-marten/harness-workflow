# Changelog

## 1.3.0

- Switched the standardized database dependency from MySQL back to Postgres.
- Replaced OpenFeign guidance with RestTemplate as the standard HTTP client.
- Updated pipeline secrets, JDBC URL, service dependency, Testcontainers guidance, and agent starter docs for Postgres.

## 1.2.0

- Standardized the workflow on Gradle only.
- Replaced Postgres service dependency with MySQL and Flyway expectations.
- Added quality steps for Spotless, JaCoCo, and SonarQube.
- Aligned testing contract with JUnit 5, Mockito, AssertJ, WireMock, and Testcontainers.
- Replaced OpenTelemetry/Barito guidance with Micrometer, Prometheus, Brave tracing, and Logstash Logback Encoder.
- Added `agents.MD` as the starting guide for applying this workflow to a Spring Boot service repository.

## 1.1.0

- Added reusable `bin/harness-workflow` entrypoint for cross-repository usage.
- Added workflow manifest and version metadata.
- Expanded CI service dependencies to Postgres, Kafka, and Redis.
- Added automated workflow diagnostics and bounded retry support.
- Added human approval before final deployment acknowledgement.
- Added OpenTelemetry, Barito logging, and trace correlation contracts.
- Added clean architecture and clean code service guidance.

## 1.0.0

- Added initial Harness workflow for Spring Boot and Postgres.
