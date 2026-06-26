# Harness Setup

## Required Connectors

Create these Harness connectors before running the pipeline:

| Connector | Example Ref | Purpose |
| --- | --- | --- |
| Git provider | `account.github` | Source checkout |
| Docker registry | `account.dockerhub` or `account.ecr` | Pull Postgres and push Spring Boot image |
| Kubernetes cluster | `account.dev_k8s` | Optional deploy stage |
| Notification provider | `account.slack` or `account.email` | Human approval notification |
| SonarQube | `account.sonarqube` | Static analysis and quality gate |

The pipeline file uses placeholder connector refs. Replace them with your Harness connector identifiers.

## Required Secrets

Create these Harness secrets:

| Secret | Purpose |
| --- | --- |
| `postgres_test_password` | Password for the CI Postgres service |
| `sonar_token` | SonarQube token, if the connector does not own authentication |
| `docker_username` | Registry username, if your connector requires it |
| `docker_password` | Registry password or token, if your connector requires it |

Prefer Harness connectors for registry authentication. Use explicit username/password secrets only when connector-level auth is not available.

## Repository Variables

Set these values in the pipeline before first production use:

| Variable | Example |
| --- | --- |
| `service_name` | `orders-service` |
| `image_name` | `registry.example.com/platform/orders-service` |
| `java_version` | `21` |
| `postgres_version` | `16` |
| `workflow_version` | `1.3.0` |
| `sonar_project_key` | `orders-service` |

## Recommended Branch Policy

Use a simple promotion model:

| Branch | Pipeline Behavior |
| --- | --- |
| feature branches | tests only |
| `main` | tests, package, image push |
| release tags | tests, package, image push, human approval, deploy |

## Quality Gates To Add Next

- minimum coverage threshold
- dependency vulnerability scan
- container image scan
- database migration validation
- SonarQube quality gate enforcement
- smoke test after deployment
- rollback strategy per environment

## Human Approval

The pipeline includes a manual approval stage before final deployment acknowledgement. Keep this gate for production and release-tag workflows. Automated diagnostics may suggest or prepare a retry, but a human approver owns final promotion.
