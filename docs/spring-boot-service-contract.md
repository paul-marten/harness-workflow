# Spring Boot Service Contract

The Harness workflow assumes each application follows this Java 21 Spring Boot 3.x stack:

| Layer | Technology |
| --- | --- |
| Language | Java 21 |
| Framework | Spring Boot 3.x, RestTemplate |
| Build | Gradle, Spotless, JaCoCo, SonarQube |
| Database | Postgres, Flyway |
| Testing | JUnit 5, Mockito, AssertJ, WireMock, Testcontainers |
| Observability | Micrometer, Prometheus, Brave tracing |
| Logging | Logstash Logback Encoder structured JSON |

## Gradle Commands

The pipeline calls these commands:

```bash
./gradlew --no-daemon clean test
./gradlew --no-daemon spotlessCheck
./gradlew --no-daemon jacocoTestReport jacocoTestCoverageVerification
./gradlew --no-daemon integrationTest
./gradlew --no-daemon sonarqube
./gradlew --no-daemon bootJar
```

Repositories may implement `integrationTest` as a dedicated Gradle source set. If the project does not need a separate source set yet, wire `integrationTest` to the standard `test` task until real integration tests exist.

## Test Profile

Create an `integration-test` Spring profile with environment-driven datasource configuration:

```yaml
spring:
  datasource:
    url: ${SPRING_DATASOURCE_URL}
    username: ${SPRING_DATASOURCE_USERNAME}
    password: ${SPRING_DATASOURCE_PASSWORD}
  flyway:
    enabled: true
    locations: classpath:db/migration
```

Flyway must run in integration tests so migration drift is caught before deployment.

## Postgres Defaults Used By CI

| Setting | Value |
| --- | --- |
| Host | `postgres` |
| Port | `5432` |
| Database | `app_test` |
| Username | `app` |
| Password | Harness secret `postgres_test_password` |

## Required Gradle Plugins

Use equivalent versions approved by your platform team:

```kotlin
plugins {
    java
    jacoco
    id("org.springframework.boot")
    id("io.spring.dependency-management")
    id("com.diffplug.spotless")
    id("org.sonarqube")
}
```

## Test Libraries

Use these for standard tests:

```kotlin
testImplementation("org.junit.jupiter:junit-jupiter")
testImplementation("org.mockito:mockito-junit-jupiter")
testImplementation("org.assertj:assertj-core")
testImplementation("org.wiremock:wiremock")
testImplementation("org.testcontainers:junit-jupiter")
testImplementation("org.testcontainers:postgresql")
```

## Application Health

For deploy stages, expose Spring Boot Actuator health and Prometheus metrics:

```properties
management.endpoints.web.exposure.include=health,info,prometheus
management.endpoint.health.probes.enabled=true
management.prometheus.metrics.export.enabled=true
```
