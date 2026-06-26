# Installation Guide

Use this guide to install the Harness workflow toolkit into another Spring Boot service repository.

## Prerequisites

The target service should use:

- Java 21
- Spring Boot 3.x
- Gradle wrapper
- Postgres
- Flyway
- RestTemplate
- Spotless
- JaCoCo
- SonarQube
- JUnit 5, Mockito, AssertJ, WireMock, and Testcontainers
- Micrometer, Prometheus, Brave tracing, and Logstash Logback Encoder

## Option 1: Install From Release Archive

From the target service repository:

```bash
mkdir -p tools/harness-workflow
tar -xzf harness-workflow-toolkit-1.3.0.tar.gz -C tools/harness-workflow
```

Render the pipeline:

```bash
tools/harness-workflow/bin/harness-workflow render \
  --service-name orders-service \
  --output .harness/pipeline.yaml
```

Validate the toolkit:

```bash
tools/harness-workflow/bin/harness-workflow validate
```

## Option 2: Install From Git Checkout

From the target service repository:

```bash
mkdir -p tools
git clone https://github.com/paul-marten/harness-workflow.git tools/harness-workflow
cd tools/harness-workflow
git checkout v1.3.0
cd -
```

Render the pipeline:

```bash
tools/harness-workflow/bin/harness-workflow render \
  --service-name orders-service \
  --output .harness/pipeline.yaml
```

## Required Target Repository Files

The target service must contain:

```text
build.gradle or build.gradle.kts
settings.gradle or settings.gradle.kts
gradlew
Dockerfile
src/main/java
src/test/java
src/main/resources/db/migration
```

The Gradle wrapper must be executable:

```bash
chmod +x gradlew
```

## Required Gradle Tasks

The Harness pipeline expects:

```bash
./gradlew --no-daemon clean test
./gradlew --no-daemon spotlessCheck
./gradlew --no-daemon jacocoTestReport jacocoTestCoverageVerification
./gradlew --no-daemon integrationTest
./gradlew --no-daemon sonarqube
./gradlew --no-daemon bootJar
```

If `integrationTest` does not exist yet, add it as a real source set or temporarily wire it to `test` while the integration suite is created.

## Harness Configuration

After rendering `.harness/pipeline.yaml`, replace:

- `YOUR_PROJECT`
- `YOUR_ORG`
- `YOUR_REPOSITORY`
- `account.github`
- `account.dockerhub`
- `account.dev_k8s`
- `engineering-managers`

Create required Harness secrets:

- `postgres_test_password`
- `sonar_token`

Set pipeline variables:

- `service_name`
- `image_name`
- `postgres_version`
- `sonar_project_key`

## Adoption Checklist

Before opening the service merge request:

- Run `tools/harness-workflow/bin/harness-workflow validate`.
- Render `.harness/pipeline.yaml`.
- Run all required Gradle tasks locally.
- Confirm Flyway migrations run against Postgres.
- Confirm RestTemplate outbound calls propagate `X-Correlation-Id`.
- Confirm JSON logs include `trace_id`, `span_id`, and `correlation_id`.
- Ask the Senior Quality Assurance Agent in `agents.MD` to plan tests.
- Ask the Lead Software Engineer Planning Agent in `agents.MD` to review architecture.

## Upgrade Path

When a new toolkit version is released:

1. Update the release archive or Git checkout.
2. Re-render `.harness/pipeline.yaml`.
3. Review the diff.
4. Run the Gradle and Harness validation steps.
5. Open a service merge request with the rendered workflow changes.
