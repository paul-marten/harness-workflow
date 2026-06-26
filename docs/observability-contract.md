# Observability And Logging Contract

Every service using this workflow should emit traces, metrics, and logs with a shared correlation model.

## Micrometer And Prometheus

Expose Prometheus metrics through Spring Boot Actuator:

```properties
management.endpoints.web.exposure.include=health,info,prometheus
management.prometheus.metrics.export.enabled=true
```

Recommended dependency:

```kotlin
implementation("io.micrometer:micrometer-registry-prometheus")
```

## Brave Tracing

Use Micrometer Tracing with Brave:

```kotlin
implementation("io.micrometer:micrometer-tracing-bridge-brave")
implementation("io.zipkin.reporter2:zipkin-reporter-brave")
```

The service should emit these fields:

| Field | Meaning |
| --- | --- |
| `trace_id` | Brave trace id |
| `span_id` | Brave span id |
| `correlation_id` | Business correlation id used to gather related logs into one view |

`correlation_id` should default to the active `trace_id`. If an inbound request provides a trusted `X-Correlation-Id`, store it in MDC and propagate it through RestTemplate interceptors.

Required propagation points:

- inbound HTTP requests
- outbound RestTemplate calls
- scheduled jobs
- async tasks

## Structured JSON Logging

Use Logstash Logback Encoder so logs are JSON and index-friendly:

```kotlin
runtimeOnly("net.logstash.logback:logstash-logback-encoder")
```

Emit these fields at minimum:

```json
{
  "service": "orders-service",
  "environment": "dev",
  "level": "INFO",
  "message": "payment authorized",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7",
  "correlation_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "event": "payment.authorized"
}
```

Do not log secrets, tokens, passwords, raw authorization headers, or full personal data payloads.

## Spring Boot Logging Defaults

Use MDC keys for log correlation:

```properties
logging.pattern.level=%5p trace_id=%X{traceId} span_id=%X{spanId} correlation_id=%X{correlation_id}
```

For JSON logging, map MDC fields into top-level JSON fields so logs can be searched by trace and correlation id.

## Pipeline Expectations

The Harness workflow exports:

- `MANAGEMENT_ENDPOINTS_WEB_EXPOSURE_INCLUDE`
- `MANAGEMENT_PROMETHEUS_METRICS_EXPORT_ENABLED`
- `CORRELATION_ID`

Application tests should assert that inbound HTTP and outbound RestTemplate boundaries preserve correlation context.
