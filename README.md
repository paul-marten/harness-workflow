# Harness Workflow Toolkit for Spring Boot 3 Services

This repository contains a versioned Harness workflow toolkit for Java 21 Spring Boot 3.x services using Gradle, Postgres, Flyway, RestTemplate, Micrometer, Prometheus, Brave tracing, and structured JSON logging.

The workflow is designed for teams that want a practical baseline that can be reused from other repositories:

- run unit and integration tests against a real Postgres service
- standardize Gradle checks with Spotless, JaCoCo, and SonarQube
- build a reproducible Spring Boot artifact
- build and push a container image
- execute automated workflow diagnostics and bounded self-iteration
- require human approval before production acknowledgement or promotion
- standardize trace/log correlation across services

## Files

- `bin/harness-workflow` - reusable command entrypoint for other repositories
- `agents.MD` - starter guide for agents or engineers applying this workflow
- `VERSION` - toolkit semantic version
- `workflow-manifest.yaml` - machine-readable workflow metadata
- `.harness/spring-boot-service-pipeline.yaml` - Harness pipeline template
- `docs/harness-setup.md` - setup checklist for connectors, secrets, and repo expectations
- `docs/installation-guide.md` - installing and using this toolkit from another project
- `docs/spring-boot-service-contract.md` - application conventions expected by the pipeline
- `docs/service-architecture-contract.md` - clean architecture and clean code guidance
- `docs/observability-contract.md` - Micrometer, Prometheus, Brave tracing, and JSON logging contract
- `docs/release-and-versioning.md` - versioning, release, and cross-repo usage model

## Expected Application Shape

The pipeline assumes the Spring Boot service uses Gradle and has a structure similar to:

```text
build.gradle or build.gradle.kts
settings.gradle or settings.gradle.kts
src/main/java/...
src/test/java/...
Dockerfile
```

Maven is intentionally not supported in this workflow so service repositories stay standardized.

## Cross-Repository Usage

Other repositories can consume this project as a pinned version:

```bash
./bin/harness-workflow render --service-name orders-service --output .harness/pipeline.yaml
```

For CI use, publish this repository as a release archive and unpack the `bin/`, `.harness/`, `docs/`, `VERSION`, and `workflow-manifest.yaml` files in the consuming repository. See `docs/release-and-versioning.md`.

For step-by-step project installation, see `docs/installation-guide.md`.

## Fast Start

1. Create the Harness connectors listed in `docs/harness-setup.md`.
2. Add the required Harness secrets.
3. Import `.harness/spring-boot-service-pipeline.yaml` into Harness.
4. Update placeholder values such as connector refs, image name, and deployment environment.
5. Run the pipeline on a feature branch.

## Pipeline Flow

```mermaid
flowchart LR
    A["Checkout"] --> B["Unit tests"]
    B --> C["Postgres service"]
    C --> D["Integration tests"]
    D --> E["Spotless and coverage"]
    E --> F["SonarQube"]
    F --> G["Workflow diagnostics"]
    G --> H["Build and push image"]
    H --> I["Human approval"]
    I --> J["Deploy"]
```

## Team Notes

Use this as a baseline rather than a final production standard. Most teams should add branch protections, code coverage publication, vulnerability thresholds, artifact retention, release notes, and environment-specific deploy stages once the service contract is stable.
