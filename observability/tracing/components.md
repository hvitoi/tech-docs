# Sistributed traces Stack

- **Instrumentation**
  - Creates spans for operations such as HTTP calls, database queries and user actions
  - OpenTelemetry SDKs and libraries across backend, web, iOS and Android

- **Context propagation**
  - Links spans across services into the same trace
  - W3C Trace Context, using the traceparent HTTP header

- **Transport**
  - Sends spans from applications to the collector
  - OTLP, over HTTP or gRPC depending on the application and configuration

- **Collection and processing**
  - Receives and processes telemetry, then exports it to the appropriate backend
  - OpenTelemetry Collector

- **Trace storage and querying**
  - Stores spans and supports filtering and analysis.
  - E.g., ClickHouse, which can be queried using SQL.

- **Exploration and visualization**
  - Displays traces, timelines and dashboards.
  - Grafana, Jaeger

- **Metrics and alerting**
  - Turns selected spans into aggregate measures such as call rate, error rate and latency
  - The collector’s SpanMetrics connector, Prometheus and Grafana; alerts can be routed to Slack
