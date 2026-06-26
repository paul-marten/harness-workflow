# Harness Workflow Agent Starter

Use this file when applying the Harness workflow toolkit to a Spring Boot service repository.

## Mission

Prepare a Java 21 Spring Boot 3.x service to run through the standardized Harness workflow in this repository.

## Required Stack

| Layer | Technology |
| --- | --- |
| Language | Java 21 |
| Framework | Spring Boot 3.x, RestTemplate |
| Build | Gradle, Spotless, JaCoCo, SonarQube |
| Database | Postgres, Flyway |
| Testing | JUnit 5, Mockito, AssertJ, WireMock, Testcontainers |
| Observability | Micrometer, Prometheus, Brave tracing |
| Logging | Logstash Logback Encoder structured JSON |

## Start Here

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

## Engineering Expectations

- Keep controllers thin and delegate to application facades.
- Keep business rules in domain services, policies, or use cases.
- Use factories for non-trivial object or client construction.
- Use adapters for Postgres, Flyway, RestTemplate, metrics, tracing, and logging integrations.
- Use structured JSON logs with `trace_id`, `span_id`, and `correlation_id`.
- Human approval remains required before final deployment acknowledgement.

## Done Criteria

- Harness YAML renders without manual template editing.
- Toolkit validation passes.
- Service repository passes Gradle unit, integration, Spotless, JaCoCo, and SonarQube steps.
- Postgres integration tests run with Flyway migrations enabled.
- Prometheus metrics and Brave trace correlation are visible in runtime logs.
