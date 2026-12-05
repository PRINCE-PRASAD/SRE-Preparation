# SRE Interview Preparation – Observability, Monitoring & Noise Reduction

**Practical revision guide for DevOps / SRE Engineers**

This guide covers monitoring fundamentals, observability architecture, metrics, logs, distributed tracing, APM, alerting, noise reduction, Kubernetes monitoring, cloud monitoring, incident management and production troubleshooting.

## Technology stack

| Category | Tools |
|---|---|
| Metrics | Prometheus |
| Visualization | Grafana |
| Logging | Loki, Promtail, Grafana Alloy |
| APM | New Relic |
| Error Tracking | Sentry |
| Distributed Tracing | OpenTelemetry, Jaeger, Tempo |
| Cloud Monitoring | AWS CloudWatch, Azure Monitor, GCP Cloud Monitoring |
| Notifications | Microsoft Teams, Slack, PagerDuty |
| Infrastructure | Kubernetes, Docker, ECS, Linux |

---

# Table of Contents

1. [Monitoring vs Observability](#1-monitoring-vs-observability)
2. [Three Pillars of Observability](#2-three-pillars-of-observability)
3. [SRE Monitoring Concepts](#3-sre-monitoring-concepts)
4. [SLI, SLO, SLA and Error Budget](#4-sli-slo-sla-and-error-budget)
5. [Prometheus](#5-prometheus)
6. [Grafana](#6-grafana)
7. [Loki and Log Management](#7-loki-and-log-management)
8. [New Relic and Sentry](#8-new-relic-and-sentry)
9. [OpenTelemetry and Distributed Tracing](#9-opentelemetry-and-distributed-tracing)
10. [Alerting](#10-alerting)
11. [Noise Reduction and Alert Management](#11-noise-reduction-and-alert-management)
12. [Log Filtering and Log Noise Reduction](#12-log-filtering-and-log-noise-reduction)
13. [Metrics and Tracing Optimization](#13-metrics-and-tracing-optimization)
14. [Kubernetes, ECS and Linux Monitoring](#14-kubernetes-ecs-and-linux-monitoring)
15. [AWS, Azure and GCP Monitoring](#15-aws-azure-and-gcp-monitoring)
16. [Incident Response and Troubleshooting](#16-incident-response-and-troubleshooting)
17. [SRE Interview Questions and Answers](#17-sre-interview-questions-and-answers)
18. [Practical Implementation](#18-practical-implementation)
19. [Monitoring Command Cheat Sheet](#19-monitoring-command-cheat-sheet)
20. [Preparation Checklist](#20-preparation-checklist)

---

# SRE Interview Preparation – Observability, Monitoring & Noise Reduction

**Practical revision guide for DevOps / SRE Engineers**

This guide covers monitoring fundamentals, observability architecture, metrics, logs, distributed tracing, APM, alerting, noise reduction, Kubernetes monitoring, cloud monitoring, incident management and production troubleshooting.

## Technology stack

| Category | Tools |
|---|---|
| Metrics | Prometheus |
| Visualization | Grafana |
| Logging | Loki, Promtail, Grafana Alloy |
| APM | New Relic |
| Error Tracking | Sentry |
| Distributed Tracing | OpenTelemetry, Jaeger, Tempo |
| Cloud Monitoring | AWS CloudWatch, Azure Monitor, GCP Cloud Monitoring |
| Notifications | Microsoft Teams, Slack, PagerDuty |
| Infrastructure | Kubernetes, Docker, ECS, Linux |

---

# Table of Contents

1. Monitoring vs Observability
2. Three Pillars of Observability
3. Important SRE Monitoring Concepts
4. SLI, SLO, SLA and Error Budget
5. Prometheus
6. Grafana
7. Centralized Logging – Loki and Promtail
8. APM – New Relic and Sentry
9. OpenTelemetry and Distributed Tracing
10. Alerting and Notifications
11. Noise Reduction and Alert Management
12. Log Filtering and Log Noise Reduction
13. Metrics and Tracing Optimization
14. Kubernetes, ECS and Linux Monitoring
15. Cloud Monitoring – AWS, Azure and GCP
16. Incident Management and Troubleshooting
17. SRE Interview Questions and Answers
18. Practical Implementation Guide
19. Command Cheat Sheet
20. Final Revision Checklist

---

# 1. Monitoring vs Observability

## 1.1 What is Monitoring?

Monitoring is the process of continuously collecting and analyzing metrics to understand the health and performance of infrastructure and applications.

Examples:
- CPU utilization.
- Memory consumption.
- Disk utilization.
- Network traffic.
- Application availability.
- API response time.
- HTTP error rates.
- Kubernetes pod health.

Example:

Your production server has 95% CPU utilization.

Monitoring detects this condition and can trigger an alert.

## 1.2 What is Observability?

Observability is the ability to understand the internal state of a system by analyzing the data it generates.

It helps engineers investigate unknown problems and identify root causes.

Example:

Users report that the application is slow.

Monitoring tells you that API response time has increased from 200 ms to 5 seconds.

Observability helps you discover that a MongoDB query is taking 4 seconds, causing application latency.

## 1.3 Difference

| Monitoring | Observability |
|---|---|
| Tracks predefined metrics | Helps investigate unknown problems |
| Detects known problems | Helps identify root causes |
| Uses dashboards and alerts | Uses metrics, logs and traces |
| Answers: Is something wrong? | Answers: Why is it wrong? |

---

# 2. Three Pillars of Observability

## 2.1 Metrics

Metrics are numerical measurements collected over time.

Examples:

| Metric | Example |
|---|---|
| CPU utilization | 85% |
| Memory utilization | 90% |
| HTTP requests | 1,000 requests/min |
| Error rate | 5% |
| API latency | 500 ms |

Tools: Prometheus, Grafana, New Relic and CloudWatch.

## 2.2 Logs

Logs are timestamped records of events generated by applications and infrastructure.

Example:

```text
2026-12-05 10:00:00 INFO User login successful
2026-12-05 10:01:00 ERROR Database connection timeout
2026-12-05 10:02:00 WARN Redis connection retry
```

Logs help identify:
- Application errors.
- Authentication failures.
- Database connection issues.
- Kubernetes events.
- Deployment failures.

Tools: Loki, Grafana Alloy, Elasticsearch and Fluent Bit.

## 2.3 Distributed Tracing

Distributed tracing tracks a request as it travels through multiple services.

```text
User Request
     |
     v
API Gateway          100 ms
     |
     v
Authentication       200 ms
     |
     v
Backend Service     1000 ms
     |
     v
MongoDB Query        800 ms
```

It helps identify slow services, database bottlenecks and external API latency.

Tools: New Relic, Sentry, OpenTelemetry, Jaeger and Grafana Tempo.

## 2.4 Additional signals

- **Events:** Deployment, configuration changes, scaling and restarts.
- **Profiles:** CPU and memory consumption at function or process level.

---

# 3. Important SRE Monitoring Concepts

## 3.1 Golden Signals

The four Golden Signals are:

| Signal | Meaning | Example |
|---|---|---|
| Latency | How long requests take | API response time |
| Traffic | How much demand exists | Requests per second |
| Errors | How many requests fail | HTTP 500 |
| Saturation | How full the system is | CPU, memory, queues |

## 3.2 RED Method

Used primarily for monitoring services.

- Rate – Requests per second.
- Errors – Failed requests.
- Duration – Request processing time.

## 3.3 USE Method

Used primarily for monitoring infrastructure.

- Utilization – Resource usage.
- Saturation – Resource queues or contention.
- Errors – Resource failures.

Remember:

- RED = Services.
- USE = Infrastructure.

## 3.4 Percentiles

| Percentile | Response time |
|---|---:|
| P50 | 100 ms |
| P95 | 500 ms |
| P99 | 2 seconds |

P99 means 99% of requests complete within the measured time.

Percentiles help identify slow requests that averages can hide.

## 3.5 Important SRE Time Metrics

| Term | Meaning |
|---|---|
| MTTD | Mean Time to Detect |
| MTTA | Mean Time to Acknowledge |
| MTTR | Mean Time to Recover/Resolve |
| MTBF | Mean Time Between Failures |
| RTO | Recovery Time Objective |
| RPO | Recovery Point Objective |

## 3.6 Cardinality

Cardinality is the number of unique combinations of metric labels.

Example:

```promql
http_requests_total{
  service="backend",
  environment="production"
}
```

Adding millions of unique `user_id` or `request_id` labels can create millions of time series.

This increases:
- Prometheus memory consumption.
- Storage requirements.
- Query execution time.
- Monitoring costs.

Best practice: Avoid highly dynamic labels.

## 3.7 Black-box vs White-box Monitoring

**Black-box:** Checks the system from outside, like a user.

Examples: HTTP availability, DNS, TCP and SSL checks.

**White-box:** Checks internal metrics.

Examples: CPU, memory, application metrics and database connections.

## 3.8 Synthetic Monitoring vs RUM

**Synthetic Monitoring:** Simulates user activity through automated scripts.

**RUM (Real User Monitoring):** Collects actual user experience data from browsers and devices.

---

# 4. SLI, SLO, SLA and Error Budget

## SLI – Service Level Indicator

A measurable indicator of service performance.

Examples: availability, API latency and error rate.

## SLO – Service Level Objective

A target for an SLI.

Example: Application availability of 99.9%.

## SLA – Service Level Agreement

A contractual agreement with customers defining expected service levels and possible consequences.

| Term | Meaning |
|---|---|
| SLI | What we measure |
| SLO | What we target |
| SLA | What we promise |

## Error Budget

```text
Error Budget = 100% - SLO
```

For a 99.9% availability SLO:

```text
Error Budget = 0.1%
```

For a 30-day month, this is approximately 43.2 minutes of downtime.

## Burn Rate

Burn rate measures how quickly an application consumes its error budget.

A high burn rate indicates that the service is consuming its reliability budget faster than expected.

SRE teams can use multi-window burn-rate alerts to detect serious reliability problems without paging on every small fluctuation.

---

# 5. Prometheus

## 5.1 What is Prometheus?

Prometheus is an open-source monitoring and alerting toolkit.

It collects metrics, stores time-series data and allows engineers to query metrics using PromQL.

## 5.2 Architecture

```text
Applications / Kubernetes
          |
          v
    Exporters / Metrics
          |
          v
      Prometheus
          |
          +-------> PromQL
          |
          +-------> Alert Rules
          |               |
          |               v
          |          Alertmanager
          |               |
          |               v
          |         Teams / Email
          |
          v
        Grafana
          |
          v
       Dashboards
```

## 5.3 Important Components

| Component | Purpose |
|---|---|
| Prometheus Server | Collects and stores metrics |
| Node Exporter | Linux metrics |
| Kube State Metrics | Kubernetes object state |
| cAdvisor | Container metrics |
| Blackbox Exporter | Endpoint and network probing |
| Pushgateway | Short-lived batch job metrics |
| Alertmanager | Alert management |

## 5.4 Pull Model

Prometheus primarily uses a pull-based model.

1. Application exposes `/metrics`.
2. Prometheus periodically scrapes the endpoint.
3. Metrics are stored in TSDB.
4. Engineers query metrics using PromQL.

## 5.5 Metric Types

| Type | Behavior | Example |
|---|---|---|
| Counter | Only increases, except reset | HTTP requests |
| Gauge | Increases or decreases | Memory |
| Histogram | Observations in buckets | Request duration |
| Summary | Client-side quantiles | Request duration |

## 5.6 Important PromQL Queries

Request rate:

```promql
sum(rate(http_requests_total[5m]))
```

Error percentage:

```promql
100 *
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```

CPU usage:

```promql
100 - (
  avg by(instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  ) * 100
)
```

Memory available percentage:

```promql
100 *
node_memory_MemAvailable_bytes
/
node_memory_MemTotal_bytes
```

Pod restart count:

```promql
increase(kube_pod_container_status_restarts_total[5m])
```

Target down:

```promql
up == 0
```

P99 latency:

```promql
histogram_quantile(
  0.99,
  sum by (le, service) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)
```

## 5.7 rate(), irate() and increase()

| Function | Purpose |
|---|---|
| rate() | Average per-second increase |
| irate() | Instantaneous rate using recent samples |
| increase() | Total increase over a time window |

Use `rate()` for most alerting scenarios because it produces smoother results.

## 5.8 Prometheus Configuration

```yaml
global:
  scrape_interval: 30s
  evaluation_interval: 30s

rule_files:
  - "rules/*.yml"

scrape_configs:
  - job_name: node
    static_configs:
      - targets:
          - "node-exporter:9100"
```

## 5.9 Scaling and High Availability

Prometheus local TSDB is not a distributed clustered database.

For larger environments, understand:

- Multiple Prometheus replicas.
- Thanos.
- Grafana Mimir.
- VictoriaMetrics.
- Remote write.
- Federation and sharding.

## 5.10 Common Problems

| Problem | Cause | Solution |
|---|---|---|
| High memory | High cardinality | Remove unnecessary labels |
| Target DOWN | Network or endpoint failure | Check targets |
| Missing metrics | Incorrect scrape configuration | Verify service discovery |
| Disk full | Retention too high | Configure retention |
| Slow queries | Expensive queries | Recording rules |

---

# 6. Grafana

Grafana is a visualization and observability platform.

It queries data from multiple data sources and presents it using dashboards.

## Important Features

- Data Sources.
- Dashboards.
- Panels.
- Variables.
- Annotations.
- Explore.
- Alerting.
- Folders and RBAC.
- Dashboard provisioning.

## How to configure Grafana

1. Install Grafana.
2. Add Prometheus as a data source.
3. Configure the endpoint.
4. Create dashboards.
5. Add panels.
6. Write PromQL queries.
7. Configure alert rules.

## Good Dashboard Design

A production dashboard should show:

1. Application availability.
2. Golden Signals.
3. CPU and memory.
4. Pod and node health.
5. API error rates.
6. Database performance.
7. Relevant alerts.
8. Deployment annotations.

Avoid creating dashboards with dozens of unrelated panels.

---

# 7. Centralized Logging – Loki and Promtail

## 7.1 Loki

Loki is a log aggregation system developed by Grafana Labs.

It primarily indexes log labels rather than the full contents of every log line.

## 7.2 Promtail

Promtail was a log collection agent used to send logs to Loki.

**Important:** Promtail is deprecated and reached end of life in March 2026. Use Grafana Alloy or another supported collector for new implementations.

## 7.3 Architecture

```text
Kubernetes Pods
      |
      v
Grafana Alloy
      |
      v
     Loki
      |
      v
    Grafana
```

## 7.4 Implementation Steps

1. Deploy Loki.
2. Deploy Grafana Alloy as a DaemonSet.
3. Configure Kubernetes log discovery.
4. Configure Loki as the destination.
5. Add Loki to Grafana.
6. Test LogQL queries.

## 7.5 LogQL Examples

Find application errors:

```logql
{namespace="production"} |= "ERROR"
```

Find Redis errors:

```logql
{app="backend"} |= "Redis"
```

Exclude health checks:

```logql
{app="backend"} != "healthcheck"
```

Count errors:

```logql
count_over_time(
  {namespace="production"} |= "ERROR" [5m]
)
```

## 7.6 Structured Logging

Prefer JSON logs.

```json
{
  "timestamp": "2026-12-05T10:00:00Z",
  "level": "ERROR",
  "service": "backend",
  "trace_id": "abc123",
  "message": "Database connection timeout"
}
```

Benefits:
- Easier filtering.
- Consistent fields.
- Better searching.
- Trace correlation.

---

# 8. APM – New Relic and Sentry

## 8.1 What is APM?

APM stands for Application Performance Monitoring.

It monitors:
- API response time.
- Request throughput.
- Error rates.
- Database query performance.
- External service dependencies.
- Slow transactions.
- Distributed traces.

## 8.2 Important APM Metrics

| Metric | Meaning |
|---|---|
| Response Time | Time taken to process a request |
| Throughput | Number of requests processed |
| Error Rate | Percentage of failed requests |
| Apdex | Application satisfaction score |
| Database Latency | Database operation duration |
| Transaction Trace | Details of an application transaction |

## 8.3 New Relic Implementation

1. Create a New Relic account.
2. Generate a license key.
3. Install the application agent.
4. Configure the application name.
5. Configure credentials securely.
6. Deploy the instrumented application.
7. Verify telemetry.
8. Create dashboards and alert policies.

Node.js example:

```bash
npm install newrelic
```

Configuration:

```javascript
exports.config = {
  app_name: ['production-backend'],
  license_key: process.env.NEW_RELIC_LICENSE_KEY
};
```

Start application:

```bash
node -r newrelic server.js
```

Important concepts:
- Apdex.
- Transactions.
- Throughput.
- Error rate.
- Distributed tracing.
- Service maps.
- Deployment markers.
- NRQL.

Example NRQL:

```sql
SELECT average(duration),
       percentile(duration, 95)
FROM Transaction
WHERE appName = 'production-backend'
SINCE 1 hour ago
TIMESERIES
```

## 8.4 Sentry

Sentry is primarily an error-tracking platform with performance monitoring and tracing.

It helps identify:
- Exceptions.
- Stack traces.
- Failed transactions.
- Regressions.
- Errors introduced by deployments.

Implementation:

1. Create a Sentry project.
2. Obtain the DSN.
3. Install the SDK.
4. Configure environment and release.
5. Upload source maps where needed.
6. Configure error alerts.

## 8.5 New Relic vs Sentry vs Prometheus

| Tool | Primary focus |
|---|---|
| Prometheus | Metrics |
| Grafana | Dashboards |
| New Relic | Full-stack observability and APM |
| Sentry | Application errors and performance tracing |

---

# 9. OpenTelemetry and Distributed Tracing

## What is OpenTelemetry?

OpenTelemetry is a vendor-neutral framework for generating, collecting and exporting telemetry.

It supports metrics, logs and traces.

## Architecture

```text
Application
     |
     v
OpenTelemetry SDK
     |
     v
OTel Collector
     |
     +-----------+
     |           |
     v           v
  Metrics      Traces
     |           |
     v           v
Prometheus   Tempo / Jaeger
```

## Important Components

| Component | Purpose |
|---|---|
| Receiver | Receives telemetry |
| Processor | Processes telemetry |
| Exporter | Sends telemetry |
| Connector | Connects pipelines |
| Extension | Additional functionality |

## Important Tracing Concepts

- Trace: Complete request journey.
- Span: Individual operation.
- Trace ID: Unique trace identifier.
- Span ID: Individual span identifier.
- Context propagation: Passes trace context between services.

## Sampling

Collecting every trace can be expensive.

- Head sampling: Decision at trace start.
- Tail sampling: Decision after trace data is available.

Tail sampling can retain slow or failed traces based on defined policies.

---

# 10. Alerting and Notifications

## 10.1 What is Alerting?

Alerting automatically notifies engineers when a predefined condition is met.

Examples:
- CPU above 85%.
- Memory above 90%.
- Pod restart count increasing.
- API error rate above 5%.
- API latency above 2 seconds.
- Application unavailable.

## 10.2 Alerting Architecture

```text
Application / Infrastructure
             |
             v
         Prometheus
             |
             v
        Alert Rules
             |
             v
        Alertmanager
             |
             v
      Notification Channel
             |
       +-----+------+
       |            |
       v            v
   Microsoft     Email
     Teams
```

## 10.3 Implementation Steps

**Step 1:** Collect metrics.

**Step 2:** Create alert rules.

Example:

```yaml
groups:
  - name: infrastructure-alerts
    rules:
      - alert: HighCPUUsage
        expr: |
          100 * (1 - avg by (instance) (
            rate(node_cpu_seconds_total{
              mode="idle"
            }[5m])
          )) > 85

        for: 5m

        labels:
          severity: warning

        annotations:
          summary: "High CPU usage detected"
          description: "CPU usage above 85% for 5 minutes."
```

**Step 3:** Configure Alertmanager.

**Step 4:** Configure Teams, Slack or email.

**Step 5:** Test firing and resolved notifications.

## 10.4 Alertmanager Responsibilities

- Grouping.
- Deduplication.
- Silencing.
- Inhibition.
- Routing.
- Notification delivery.

## 10.5 New Relic Alerting

1. Create alert policy.
2. Create alert conditions.
3. Configure thresholds.
4. Configure destinations.
5. Create notification workflows.
6. Test notifications.

## 10.6 Alert Severity

| Severity | Meaning |
|---|---|
| Critical | Immediate action required |
| Warning | Potential issue |
| Info | Informational event |

---

# 11. Noise Reduction and Alert Management

<mark>Important SRE interview topic</mark>

## 11.1 What is Monitoring Noise?

Monitoring noise is unnecessary or repetitive monitoring data that does not provide meaningful operational value.

Examples:

- Too many alerts for the same incident.
- Repeated CPU warnings.
- Alerts for temporary spikes.
- Health-check logs filling Loki.
- Debug logs generated continuously.
- Duplicate notifications from multiple monitoring tools.
- Alerts triggered during planned maintenance.
- Metrics with unnecessary labels.

**Important:** The objective is not to collect less information blindly. The objective is to retain useful signals and remove unnecessary noise.

## 11.2 What is Alert Fatigue?

Alert fatigue occurs when engineers receive too many notifications and begin ignoring or overlooking important alerts.

Example:

An engineer receives 200 notifications in one hour:

- 100 CPU warnings.
- 50 pod restart alerts.
- 30 health-check failures.
- 20 application errors.

Most notifications are related to the same underlying database outage.

The important incident gets buried in noise.

## 11.3 How to Reduce Alert Noise

### Method 1: Use meaningful thresholds

Avoid alerting on every small metric fluctuation.

Bad example:

```yaml
expr: cpu_usage > 50
```

Better example:

```yaml
expr: cpu_usage > 85
for: 5m
```

The condition must remain true for five minutes before firing.

The exact threshold should be based on workload behavior and service objectives.

### Method 2: Use the `for` duration

Without a duration, temporary spikes can trigger unnecessary alerts.

Example:

```yaml
- alert: HighMemoryUsage
  expr: memory_usage_percent > 90
  for: 5m
```

Meaning:

Memory must remain above 90% for five minutes before the alert fires.

This helps reduce transient alerts.

### Method 3: Group related alerts

Suppose ten pods fail because a database is unavailable.

Instead of receiving ten independent notifications, group them into one notification.

Alertmanager example:

```yaml
route:
  receiver: teams
  group_by:
    - alertname
    - cluster
    - namespace

  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h

receivers:
  - name: teams
```

Important parameters:

| Parameter | Purpose |
|---|---|
| group_by | Groups related alerts |
| group_wait | Wait before sending first notification |
| group_interval | Wait before sending updates |
| repeat_interval | Time before repeating notification |

### Method 4: Deduplicate alerts

Deduplication prevents identical alert notifications from being repeatedly sent.

Example:

Three Prometheus replicas report the same alert.

Alertmanager can deduplicate the notifications so the engineer does not receive three identical pages.

### Method 5: Use Inhibition

Inhibition suppresses lower-level alerts when a higher-level alert is already firing.

Example:

```text
Database Down
     |
     +----> Backend Service Down
     |
     +----> Authentication Service Down
     |
     +----> Payment Service Down
```

If the database is down, individual dependent-service alerts may be suppressed.

Example Alertmanager configuration:

```yaml
inhibit_rules:
  - source_matchers:
      - severity="critical"

    target_matchers:
      - severity="warning"

    equal:
      - cluster
      - alertname
```

This is an illustrative configuration. In production, define matching labels carefully so unrelated alerts are not suppressed.

### Method 6: Use Silencing and Maintenance Windows

During planned maintenance, some alerts may be expected.

Examples:
- Node upgrades.
- Kubernetes upgrades.
- Planned database maintenance.
- Infrastructure migrations.

Use Alertmanager silences or Grafana mute timings.

Important: Suppress only the expected alerts. Do not blindly disable all production alerts during maintenance.

### Method 7: Alert on Symptoms, Not Every Cause

Cause-based alert:

```text
CPU usage is 90%.
```

Symptom-based alert:

```text
Application error rate is 10%.
```

High CPU does not always mean users are affected.

Prioritize alerts that indicate actual service degradation, while retaining useful infrastructure warnings for investigation.

### Method 8: Use SLO-Based Alerts

Instead of alerting on every small metric threshold, monitor how quickly your error budget is being consumed.

For example:

- A sudden high burn rate triggers a critical page.
- A slower burn rate creates a ticket for investigation.

This aligns alerts with user impact.

## 11.4 Alert Noise Reduction Checklist

- [ ] Remove duplicate alert rules.
- [ ] Set meaningful thresholds.
- [ ] Use `for` durations.
- [ ] Group related alerts.
- [ ] Configure deduplication.
- [ ] Configure inhibition.
- [ ] Use maintenance silences.
- [ ] Define critical, warning and informational severity.
- [ ] Add runbook links.
- [ ] Remove alerts that do not require action.
- [ ] Review alert history regularly.
- [ ] Test notification delivery.

---

# 12. Log Filtering and Log Noise Reduction

## 12.1 What is Log Noise?

Log noise is unnecessary log data that makes it difficult to identify important events.

Examples:

```text
INFO Health check successful
INFO Health check successful
INFO Health check successful
INFO Health check successful
DEBUG Request received
DEBUG Request received
```

If an application generates thousands of health-check logs every minute, important errors can become difficult to find.

## 12.2 Why Should We Reduce Log Noise?

1. Reduce log storage costs.
2. Reduce ingestion volume.
3. Improve query performance.
4. Make debugging easier.
5. Reduce unnecessary alerts.
6. Improve signal-to-noise ratio.

## 12.3 Method 1: Use Proper Log Levels

Common log levels:

| Level | Purpose | Example |
|---|---|---|
| DEBUG | Detailed debugging | Variable values |
| INFO | Normal application events | Application started |
| WARN | Unexpected but recoverable | Retry triggered |
| ERROR | Operation failed | Database timeout |
| FATAL | Application cannot continue | Startup failure |

Production logging should use an appropriate level rather than generating DEBUG logs continuously.

Do not hide important ERROR or security events just to reduce volume.

## 12.4 Method 2: Filter Unnecessary Logs

Example: Find only application errors.

```logql
{app="backend"} |= "ERROR"
```

Exclude health-check messages:

```logql
{app="backend"} != "healthcheck"
```

Exclude noisy endpoints:

```logql
{app="backend"} != "/health"
```

These queries filter what you see. To reduce ingestion and storage, apply filters in the log collection pipeline before sending logs to Loki.

## 12.5 Method 3: Filter Logs at the Collection Layer

A log collection agent can filter records before forwarding them.

Example pipeline concept:

```text
Container Logs
      |
      v
Grafana Alloy
      |
      v
Parse Log Level
      |
      v
Drop Unwanted Health Checks
      |
      v
Remove Sensitive Fields
      |
      v
Send to Loki
```

Possible filters:

- Exclude repetitive health-check logs.
- Drop known non-actionable debug events.
- Remove duplicate messages.
- Filter unwanted namespaces.
- Exclude unnecessary container logs.

Use filters carefully. Never discard security audit logs, authentication failures, important errors or compliance-required records without an approved retention policy.

## 12.6 Method 4: Use Log Sampling

If an application generates millions of repetitive INFO events, sampling can reduce volume.

Example:

Instead of storing every identical successful health-check event, retain a representative sample or aggregate count.

Keep unsampled:
- Critical errors.
- Security events.
- Important audit records.
- Events required for investigations.

Sampling must preserve enough context for debugging.

## 12.7 Method 5: Use Structured Logging

Bad:

```text
Something went wrong
```

Better:

```json
{
  "level": "ERROR",
  "service": "payment",
  "status": 500,
  "trace_id": "abc123",
  "message": "Database timeout"
}
```

Structured logs make it easier to filter, search and correlate events.

## 12.8 Method 6: Avoid High-Cardinality Loki Labels

Good labels:

```text
app="backend"
namespace="production"
environment="prod"
```

Avoid labels such as:

```text
user_id="12345"
request_id="abc123"
session_id="xyz789"
```

Why?

Each unique label combination can create additional log streams and increase index and resource overhead.

Put request IDs and user IDs in structured log content rather than stream labels.

## 12.9 Method 7: Configure Log Retention

Not all logs need to be stored forever.

Example retention policy:

| Log type | Example retention |
|---|---|
| Debug logs | 1–3 days |
| Application INFO logs | 7–14 days |
| Application ERROR logs | 30 days |
| Security audit logs | According to compliance requirements |

These are illustrative policies, not universal standards. Follow business, legal and compliance requirements.

## 12.10 Method 8: Log Rotation

Log rotation prevents log files from consuming all available disk space.

Linux example:

```text
/var/log/application/*.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
}
```

Docker example:

```bash
docker run \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  my-application
```

## 12.11 Log Noise Reduction Checklist

- [ ] Use appropriate log levels.
- [ ] Remove repetitive non-actionable logs.
- [ ] Filter health-check logs where appropriate.
- [ ] Use structured JSON logs.
- [ ] Avoid sensitive data in logs.
- [ ] Avoid high-cardinality labels.
- [ ] Configure log sampling carefully.
- [ ] Configure retention policies.
- [ ] Configure log rotation.
- [ ] Preserve security and audit records.
- [ ] Monitor ingestion volume and dropped records.

---

# 13. Metrics and Tracing Optimization

Noise reduction is not limited to alerts and logs.

Metrics and traces can also create unnecessary volume and cost.

## 13.1 Reduce Unnecessary Metrics

Avoid collecting every possible metric if it does not provide operational value.

Example:

A metric containing millions of unique user IDs creates unnecessary time series.

Prometheus example:

```yaml
metric_relabel_configs:
  - source_labels: [__name__]
    regex: "unnecessary_metric_total"
    action: drop
```

This drops a selected metric after scraping, before it is ingested into the TSDB.

Important distinction:

- `relabel_configs`: Changes target labels during service discovery.
- `metric_relabel_configs`: Changes or drops individual scraped metrics.
- `write_relabel_configs`: Filters samples before remote write.

Use these carefully because dropped metrics cannot be queried later from that storage path.

## 13.2 Use Recording Rules

Recording rules precompute expensive PromQL queries.

Example:

```yaml
groups:
  - name: application-recording-rules
    interval: 1m
    rules:
      - record: service:http_requests:rate5m
        expr: |
          sum by (service) (
            rate(http_requests_total[5m])
          )
```

Benefits:
- Faster dashboards.
- Less repeated query computation.
- More efficient alert evaluation.

## 13.3 Optimize Scrape Intervals

Example:

```yaml
global:
  scrape_interval: 30s
```

Do not scrape every metric every second unless there is a real need.

Choose intervals according to:
- Metric importance.
- Detection requirements.
- System load.
- Storage budget.

## 13.4 Use Trace Sampling

Tracing every request can generate a large amount of data.

Example:

```text
10,000 requests
       |
       v
Sampling at 10%
       |
       v
1,000 sampled traces
```

This is a simplified illustration.

Use policies that retain errors and slow transactions where possible. Sampling decisions should consider whether all spans belonging to a trace can be correlated.

## 13.5 Monitor Observability Costs

Important metrics to track:

- Total metrics ingested.
- Active time series.
- Log ingestion volume.
- Trace ingestion volume.
- Storage utilization.
- Query execution time.
- Retention consumption.

**Important principle:** Optimize telemetry without removing the information needed to detect, investigate and audit production incidents.

---

# 14. Kubernetes, ECS and Linux Monitoring

## 14.1 Kubernetes Monitoring

### Cluster Level

Monitor:
- Node CPU.
- Node memory.
- Node readiness.
- Cluster capacity.
- Node pressure conditions.

### Namespace Level

Monitor:
- Resource consumption.
- Pod distribution.
- Namespace quotas.

### Pod Level

Monitor:
- CPU and memory.
- Pod restarts.
- Container status.
- OOMKilled.
- CrashLoopBackOff.

### Application Level

Monitor:
- HTTP request rate.
- API latency.
- Error rate.
- Application logs.

### Important Components

| Component | Purpose |
|---|---|
| Metrics Server | Resource metrics for HPA and kubectl top |
| Node Exporter | Node metrics |
| Kube State Metrics | Kubernetes object state |
| cAdvisor | Container metrics |
| Prometheus | Metrics collection |
| Grafana | Visualization |
| Loki | Logs |
| Alloy | Telemetry collection |

### Kubernetes Commands

```bash
kubectl get nodes

kubectl get pods -A

kubectl top nodes

kubectl top pods -A

kubectl describe pod <pod-name> -n <namespace>

kubectl logs <pod-name> -n <namespace>

kubectl logs <pod-name> -n <namespace> --previous

kubectl get events -n <namespace> --sort-by=.lastTimestamp
```

### Important Reliability Concepts

- CPU limit: CPU throttling.
- Memory limit: Can cause OOMKilled.
- Requests: Scheduling reservation.
- Limits: Resource consumption cap.
- Readiness probe: Controls traffic eligibility.
- Liveness probe: Determines whether a container should restart.
- Startup probe: Protects slow-starting applications.

## 14.2 ECS Fargate Monitoring

Use CloudWatch Container Insights.

Important metrics:

| Metric | Purpose |
|---|---|
| CPUUtilization | CPU |
| MemoryUtilization | Memory |
| RunningTaskCount | Running tasks |
| DesiredTaskCount | Expected tasks |
| PendingTaskCount | Pending tasks |
| TargetResponseTime | ALB latency |
| HTTPCode_Target_5XX_Count | Application errors |
| HealthyHostCount | Healthy targets |

## 14.3 Linux Monitoring

| Resource | What to monitor |
|---|---|
| CPU | Utilization and load |
| Memory | Available memory and swap |
| Disk | Space and I/O |
| Inodes | Available inode count |
| Network | Traffic, errors and drops |
| Processes | Process count and file descriptors |

Commands:

```bash
top
htop
free -h
df -h
df -i
du -sh /var/log/*
iostat -x 1
vmstat 1
uptime
ss -tulpn
```

---

# 15. Cloud Monitoring – AWS, Azure and GCP

## 15.1 AWS

| Service | Purpose |
|---|---|
| CloudWatch Metrics | Infrastructure metrics |
| CloudWatch Logs | Centralized logging |
| CloudWatch Alarms | Alerting |
| Logs Insights | Log querying |
| AWS X-Ray | Distributed tracing |
| CloudTrail | API audit logs |
| Container Insights | ECS/EKS monitoring |
| Amazon Managed Prometheus | Managed metrics |
| Amazon Managed Grafana | Dashboards |

Important interview point: EC2 standard monitoring does not automatically provide guest memory and filesystem metrics. Use CloudWatch Agent or another agent.

## 15.2 Azure

| Service | Purpose |
|---|---|
| Azure Monitor | Monitoring platform |
| Log Analytics | Log querying |
| Application Insights | APM |
| Container Insights | AKS monitoring |
| Azure Managed Prometheus | Metrics |
| Azure Managed Grafana | Dashboards |
| Action Groups | Notifications |
| Activity Log | Resource activity |

### AKS Monitoring Implementation

1. Configure Log Analytics.
2. Enable Container Insights if required.
3. Configure Azure Managed Prometheus.
4. Configure Azure Managed Grafana.
5. Enable diagnostic settings.
6. Create alert rules.
7. Configure Action Groups.
8. Test notifications.

KQL example:

```kusto
ContainerLog
| where LogEntry contains "error"
| summarize count() by bin(TimeGenerated, 5m)
```

## 15.3 GCP

| Service | Purpose |
|---|---|
| Cloud Monitoring | Metrics and dashboards |
| Cloud Logging | Logs |
| Cloud Trace | Tracing |
| Error Reporting | Application errors |
| Managed Service for Prometheus | Prometheus-compatible metrics |
| Alerting Policies | Alerts |
| Notification Channels | Notifications |

---

# 16. Incident Management and Troubleshooting

## 16.1 Incident Lifecycle

```text
Detect
  |
  v
Triage
  |
  v
Mitigate
  |
  v
Resolve
  |
  v
Review
  |
  v
Improve
```

## 16.2 Application Is Slow

1. Check Grafana latency dashboards.
2. Check request throughput and error rates.
3. Check CPU and memory.
4. Investigate Loki logs.
5. Use New Relic APM to find slow transactions.
6. Investigate database queries.
7. Check Redis and external dependencies.
8. Fix the bottleneck.
9. Verify recovery.

## 16.3 Pod Keeps Restarting

```bash
kubectl get pods -n production

kubectl describe pod <pod-name> -n production

kubectl logs <pod-name> -n production --previous

kubectl get events -n production
```

Check:
- OOMKilled.
- Application exceptions.
- Liveness failures.
- Missing environment variables.
- Configuration errors.
- Dependency connectivity.

## 16.4 Application Returns HTTP 500

1. Check application error rate.
2. Check Loki logs.
3. Check Sentry exceptions.
4. Check New Relic traces.
5. Investigate database connectivity.
6. Verify Redis.
7. Identify root cause.

## 16.5 Prometheus Stops Collecting Metrics

1. Open Prometheus Targets.
2. Check UP or DOWN status.
3. Verify service discovery.
4. Check connectivity.
5. Check endpoint availability.
6. Verify authentication and TLS.
7. Inspect Prometheus logs.

## 16.6 Alert Is Not Reaching Teams

1. Check Prometheus alert state.
2. Verify Alertmanager receives the alert.
3. Check routing configuration.
4. Validate webhook connectivity.
5. Inspect endpoint responses.
6. Verify delivery and resolved notifications.

## 16.7 Disk Full

```bash
df -h
df -i
du -xh /var --max-depth=1 | sort -h
docker system df
```

Check:
- Large application logs.
- Unrotated Docker logs.
- Temporary files.
- Inode exhaustion.
- Unused images.

## 16.8 Alert Storm

An alert storm happens when many alerts fire simultaneously.

Solution:
- Group related alerts.
- Configure inhibition.
- Deduplicate notifications.
- Find the shared dependency.
- Prioritize user-impacting alerts.

## 16.9 Logs Not Appearing in Loki

Check:
- Alloy collector status.
- Log discovery configuration.
- File permissions.
- Pipeline filters.
- Loki ingestion errors.
- Network connectivity.
- Timestamp and parsing issues.
- Storage permissions.

Also verify that the logs were not intentionally dropped by a filtering rule.

---

# 17. SRE Interview Questions and Answers

## Fundamentals

**Q1. What is monitoring vs observability?**

Monitoring detects predefined problems. Observability uses metrics, logs and traces to investigate system behavior and identify root causes.

**Q2. What are the three pillars?**

Metrics, logs and traces.

**Q3. What are Golden Signals?**

Latency, Traffic, Errors and Saturation.

**Q4. What is RED vs USE?**

RED monitors services. USE monitors infrastructure resources.

**Q5. What is cardinality?**

The number of unique metric time series. High cardinality can increase memory and storage consumption.

## Prometheus and Grafana

**Q6. What is Prometheus?**

An open-source time-series monitoring and alerting toolkit.

**Q7. What is Grafana?**

A visualization platform that queries different data sources.

**Q8. Prometheus vs Grafana?**

Prometheus collects and stores metrics. Grafana visualizes them.

**Q9. What is PromQL?**

Prometheus Query Language.

**Q10. Counter vs Gauge?**

Counter increases monotonically except reset. Gauge can increase and decrease.

## Logging

**Q11. What is Loki?**

A log aggregation system that primarily indexes labels.

**Q12. What is Promtail?**

A deprecated log collection agent for Loki. Grafana Alloy is its successor.

**Q13. Loki vs Elasticsearch?**

Loki indexes labels, while Elasticsearch provides full-text indexing.

## APM and Tracing

**Q14. What is APM?**

Application Performance Monitoring.

**Q15. What is distributed tracing?**

Tracking a request across multiple services.

**Q16. New Relic vs Sentry?**

New Relic provides broad APM and observability. Sentry focuses primarily on error tracking and performance tracing.

**Q17. Why use APM if Prometheus exists?**

Prometheus identifies abnormal metrics. APM helps identify the exact transaction, endpoint or dependency responsible.

## Alerting and Noise Reduction

**Q18. What is Alertmanager?**

It manages Prometheus alerts through grouping, deduplication, inhibition, silencing and routing.

**Q19. What is alert fatigue?**

Too many unnecessary alerts cause engineers to overlook important notifications.

**Q20. How do you reduce alert noise?**

Use meaningful thresholds, evaluation windows, grouping, deduplication, inhibition, silencing and symptom-based alerting.

**Q21. What is the difference between grouping and deduplication?**

Grouping combines related alerts into fewer notifications. Deduplication prevents identical alerts from generating repeated notifications.

**Q22. What is inhibition?**

It suppresses lower-priority alerts when a related higher-priority alert is firing.

**Q23. How do you remove unwanted logs?**

Use appropriate log levels, collection-pipeline filtering, structured logging, sampling and retention policies.

**Q24. Should we drop all INFO logs?**

No. INFO logs can contain important business and operational events. Filter selectively according to their usefulness.

**Q25. How do you prevent alert flapping?**

Use evaluation windows, `for` durations, sensible thresholds, hysteresis where supported and proper recovery conditions.

**Q26. How do you avoid duplicate notifications during deployments?**

Use deployment-aware silences or mute timings for expected alerts, while keeping critical user-impacting alerts active.

**Q27. What is log sampling?**

Retaining a representative subset of repetitive logs to reduce ingestion volume while preserving important events.

**Q28. What is trace sampling?**

Collecting only a selected percentage of traces or selecting traces based on defined policies.

## SRE Concepts

**Q29. What is SLI?**

A measurable service indicator.

**Q30. What is SLO?**

A target for an SLI.

**Q31. What is SLA?**

A contractual service-level agreement.

**Q32. What is an error budget?**

The allowable unreliability within an SLO.

**Q33. What happens when an error budget is exhausted?**

The team may pause risky deployments and prioritize reliability improvements.

---

# 18. Practical Implementation Guide

## 18.1 Build an Observability Stack on Kubernetes

Architecture:

```text
Kubernetes Cluster
        |
        +------> Prometheus
        |             |
        |             v
        |           Grafana
        |
        +------> Grafana Alloy
        |             |
        |             v
        |            Loki
        |             |
        |             v
        |           Grafana
        |
        +------> New Relic
        |
        +------> Sentry
```

## 18.2 Install Prometheus and Grafana Using Helm

```bash
helm repo add prometheus-community \
  https://prometheus-community.github.io/helm-charts

helm repo update

helm install monitoring \
  prometheus-community/kube-prometheus-stack \
  -n monitoring \
  --create-namespace
```

Check pods:

```bash
kubectl get pods -n monitoring
```

Access Grafana:

```bash
kubectl port-forward \
  svc/monitoring-grafana \
  3000:80 \
  -n monitoring
```

Open:

```text
http://localhost:3000
```

## 18.3 Configure Application Metrics

Expose:

```text
http://backend-service:8080/metrics
```

Client libraries:

- Python: prometheus-client.
- Node.js: prom-client.
- Java: Micrometer.

Configure ServiceMonitor or PodMonitor when using Prometheus Operator.

## 18.4 Configure Logging

1. Deploy Loki.
2. Deploy Grafana Alloy.
3. Configure Kubernetes log discovery.
4. Configure filtering pipelines.
5. Configure Loki as the destination.
6. Add Loki to Grafana.
7. Test LogQL queries.

## 18.5 Configure Alerting

1. Create Prometheus alert rules.
2. Configure Alertmanager.
3. Configure grouping and routing.
4. Configure Teams or Slack.
5. Add inhibition and silencing rules.
6. Test firing and resolved notifications.
7. Create runbooks.

## 18.6 Configure Noise Reduction

1. Review the existing alerts and identify duplicates.
2. Remove alerts that do not require action.
3. Adjust thresholds based on actual workload behavior.
4. Add evaluation windows.
5. Group alerts by service, cluster and severity.
6. Configure inhibition for dependent failures.
7. Review noisy application logs.
8. Filter unwanted logs in the collection pipeline.
9. Reduce high-cardinality metrics.
10. Configure sampling and retention.
11. Monitor dropped telemetry and ingestion costs.
12. Test that important errors and security events are still visible.

## 18.7 Generic Interview Answer: Monitoring from Scratch

If an interviewer asks:

"How would you implement monitoring and observability for a production application?"

Answer:

1. Understand the application architecture.
2. Define SLIs and SLOs.
3. Identify critical services and dependencies.
4. Instrument applications for metrics.
5. Implement structured logging.
6. Configure distributed tracing.
7. Deploy Prometheus for metrics collection.
8. Configure Grafana dashboards.
9. Deploy Loki and a log collector.
10. Implement APM using New Relic or an equivalent platform.
11. Configure actionable alert rules.
12. Configure Teams or PagerDuty notifications.
13. Implement alert and log noise reduction.
14. Create runbooks and escalation policies.
15. Test the monitoring and recovery process.
16. Continuously improve based on incidents.

---

# 19. Command Cheat Sheet

## Kubernetes

```bash
kubectl get pods -A
kubectl get nodes
kubectl top nodes
kubectl top pods -A

kubectl describe pod <pod-name> -n <namespace>

kubectl logs <pod-name> -n <namespace>

kubectl logs <pod-name> -n <namespace> --previous

kubectl get events -A --sort-by=.lastTimestamp

kubectl get hpa -A
```

## Docker

```bash
docker ps
docker ps -a
docker stats
docker logs -f <container-name>
docker inspect <container-name>
docker system df
```

## Linux

```bash
top
htop
free -h
df -h
df -i
du -sh /var/log/*
iostat -x 1
vmstat 1
uptime
ss -tulpn
```

## Prometheus

```text
/targets
/alerts
/graph
/tsdb-status
```

## Important Ports

| Component | Port |
|---|---:|
| Prometheus | 9090 |
| Alertmanager | 9093 |
| Node Exporter | 9100 |
| Pushgateway | 9091 |
| Blackbox Exporter | 9115 |
| Grafana | 3000 |
| Loki | 3100 |
| OTLP gRPC | 4317 |
| OTLP HTTP | 4318 |

---

# 20. Final Revision Checklist

## Fundamentals
- [ ] Monitoring vs Observability
- [ ] Three pillars
- [ ] Golden Signals
- [ ] RED vs USE
- [ ] P50, P95 and P99
- [ ] Cardinality
- [ ] Black-box vs White-box
- [ ] Synthetic Monitoring vs RUM

## Prometheus
- [ ] Architecture
- [ ] Pull vs Push
- [ ] Exporters
- [ ] PromQL
- [ ] Counter, Gauge, Histogram and Summary
- [ ] rate(), irate(), increase()
- [ ] Scrape configuration
- [ ] Alert rules
- [ ] High availability

## Grafana
- [ ] Data sources
- [ ] Dashboards
- [ ] Panels and variables
- [ ] Annotations
- [ ] Alerting

## Logging
- [ ] Loki architecture
- [ ] Promtail vs Grafana Alloy
- [ ] LogQL
- [ ] Structured logging
- [ ] Log filtering
- [ ] Log sampling
- [ ] Retention and rotation

## APM and Tracing
- [ ] New Relic APM
- [ ] Sentry
- [ ] Application latency
- [ ] Throughput and error rate
- [ ] Distributed tracing
- [ ] OpenTelemetry
- [ ] Trace sampling

## Alerting and Noise Reduction
- [ ] Alertmanager
- [ ] Alert rules
- [ ] Severity levels
- [ ] Grouping
- [ ] Deduplication
- [ ] Inhibition
- [ ] Silencing
- [ ] Alert fatigue
- [ ] Alert flapping
- [ ] Symptom-based alerting
- [ ] Log filtering
- [ ] Metric filtering
- [ ] High-cardinality reduction
- [ ] Trace sampling
- [ ] Observability cost optimization

## SRE
- [ ] SLI, SLO and SLA
- [ ] Error Budget
- [ ] Burn Rate
- [ ] MTTR, MTTD and MTBF
- [ ] Incident Management
- [ ] Postmortems
- [ ] DORA Metrics

## Infrastructure
- [ ] Kubernetes monitoring
- [ ] ECS monitoring
- [ ] Linux CPU and memory
- [ ] Disk and inode monitoring
- [ ] Database monitoring
- [ ] Network monitoring
- [ ] AWS CloudWatch
- [ ] Azure Monitor
- [ ] GCP Cloud Monitoring

## Troubleshooting
- [ ] Application response time increases
- [ ] High CPU utilization
- [ ] High memory utilization
- [ ] Pod CrashLoopBackOff
- [ ] OOMKilled
- [ ] Prometheus target DOWN
- [ ] Loki logs missing
- [ ] Alert not reaching Teams
- [ ] Disk full
- [ ] Alert storm
- [ ] Duplicate alerts
- [ ] Excessive log ingestion

---

# Final Interview Preparation Strategy

For every topic, prepare to answer four questions:

1. **What is it?** Explain the concept in simple words.
2. **Why do we need it?** Explain the production problem it solves.
3. **How do we implement it?** Explain the architecture and configuration.
4. **How do we troubleshoot it?** Explain a real-world scenario.

### Most important SRE principle

Good observability does not mean collecting everything or generating alerts for everything.

It means:

- Collecting meaningful telemetry.
- Detecting actual user-impacting problems.
- Removing unnecessary monitoring noise.
- Keeping important logs and traces available.
- Sending actionable alerts to the right engineers.
- Reducing MTTR.
- Continuously improving system reliability.

**My primary observability stack:**

Prometheus + Grafana + Loki + Grafana Alloy + Sentry + New Relic.

**My primary SRE focus:**

Monitoring → Detection → Alerting → Investigation → Root Cause Analysis → Recovery → Continuous Improvement.

**Interview tip:** Explain what you personally implemented, what you studied and what you would implement in a new production environment separately. Never claim production experience with a feature you have only studied.

Good luck with your SRE preparation! 🚀

---

# 1. Monitoring vs Observability

## 1.1 What is Monitoring?

Monitoring is the process of continuously collecting and analyzing metrics to understand the health and performance of infrastructure and applications.

Examples:
- CPU utilization.
- Memory consumption.
- Disk utilization.
- Network traffic.
- Application availability.
- API response time.
- HTTP error rates.
- Kubernetes pod health.

Example:

Your production server has 95% CPU utilization.

Monitoring detects this condition and can trigger an alert.

## 1.2 What is Observability?

Observability is the ability to understand the internal state of a system by analyzing the data it generates.

It helps engineers investigate unknown problems and identify root causes.

Example:

Users report that the application is slow.

Monitoring tells you that API response time has increased from 200 ms to 5 seconds.

Observability helps you discover that a MongoDB query is taking 4 seconds, causing application latency.

## 1.3 Difference

| Monitoring | Observability |
|---|---|
| Tracks predefined metrics | Helps investigate unknown problems |
| Detects known problems | Helps identify root causes |
| Uses dashboards and alerts | Uses metrics, logs and traces |
| Answers: Is something wrong? | Answers: Why is it wrong? |

---

# 2. Three Pillars of Observability

## 2.1 Metrics

Metrics are numerical measurements collected over time.

Examples:

| Metric | Example |
|---|---|
| CPU utilization | 85% |
| Memory utilization | 90% |
| HTTP requests | 1,000 requests/min |
| Error rate | 5% |
| API latency | 500 ms |

Tools: Prometheus, Grafana, New Relic and CloudWatch.

## 2.2 Logs

Logs are timestamped records of events generated by applications and infrastructure.

Example:

```text
2026-12-05 10:00:00 INFO User login successful
2026-12-05 10:01:00 ERROR Database connection timeout
2026-12-05 10:02:00 WARN Redis connection retry
```

Logs help identify:
- Application errors.
- Authentication failures.
- Database connection issues.
- Kubernetes events.
- Deployment failures.

Tools: Loki, Grafana Alloy, Elasticsearch and Fluent Bit.

## 2.3 Distributed Tracing

Distributed tracing tracks a request as it travels through multiple services.

```text
User Request
     |
     v
API Gateway          100 ms
     |
     v
Authentication       200 ms
     |
     v
Backend Service     1000 ms
     |
     v
MongoDB Query        800 ms
```

It helps identify slow services, database bottlenecks and external API latency.

Tools: New Relic, Sentry, OpenTelemetry, Jaeger and Grafana Tempo.

## 2.4 Additional signals

- **Events:** Deployment, configuration changes, scaling and restarts.
- **Profiles:** CPU and memory consumption at function or process level.

---

# 3. Important SRE Monitoring Concepts

## 3.1 Golden Signals

The four Golden Signals are:

| Signal | Meaning | Example |
|---|---|---|
| Latency | How long requests take | API response time |
| Traffic | How much demand exists | Requests per second |
| Errors | How many requests fail | HTTP 500 |
| Saturation | How full the system is | CPU, memory, queues |

## 3.2 RED Method

Used primarily for monitoring services.

- Rate – Requests per second.
- Errors – Failed requests.
- Duration – Request processing time.

## 3.3 USE Method

Used primarily for monitoring infrastructure.

- Utilization – Resource usage.
- Saturation – Resource queues or contention.
- Errors – Resource failures.

Remember:

- RED = Services.
- USE = Infrastructure.

## 3.4 Percentiles

| Percentile | Response time |
|---|---:|
| P50 | 100 ms |
| P95 | 500 ms |
| P99 | 2 seconds |

P99 means 99% of requests complete within the measured time.

Percentiles help identify slow requests that averages can hide.

## 3.5 Important SRE Time Metrics

| Term | Meaning |
|---|---|
| MTTD | Mean Time to Detect |
| MTTA | Mean Time to Acknowledge |
| MTTR | Mean Time to Recover/Resolve |
| MTBF | Mean Time Between Failures |
| RTO | Recovery Time Objective |
| RPO | Recovery Point Objective |

## 3.6 Cardinality

Cardinality is the number of unique combinations of metric labels.

Example:

```promql
http_requests_total{
  service="backend",
  environment="production"
}
```

Adding millions of unique `user_id` or `request_id` labels can create millions of time series.

This increases:
- Prometheus memory consumption.
- Storage requirements.
- Query execution time.
- Monitoring costs.

Best practice: Avoid highly dynamic labels.

## 3.7 Black-box vs White-box Monitoring

**Black-box:** Checks the system from outside, like a user.

Examples: HTTP availability, DNS, TCP and SSL checks.

**White-box:** Checks internal metrics.

Examples: CPU, memory, application metrics and database connections.

## 3.8 Synthetic Monitoring vs RUM

**Synthetic Monitoring:** Simulates user activity through automated scripts.

**RUM (Real User Monitoring):** Collects actual user experience data from browsers and devices.

---

# 4. SLI, SLO, SLA and Error Budget

## SLI – Service Level Indicator

A measurable indicator of service performance.

Examples: availability, API latency and error rate.

## SLO – Service Level Objective

A target for an SLI.

Example: Application availability of 99.9%.

## SLA – Service Level Agreement

A contractual agreement with customers defining expected service levels and possible consequences.

| Term | Meaning |
|---|---|
| SLI | What we measure |
| SLO | What we target |
| SLA | What we promise |

## Error Budget

```text
Error Budget = 100% - SLO
```

For a 99.9% availability SLO:

```text
Error Budget = 0.1%
```

For a 30-day month, this is approximately 43.2 minutes of downtime.

## Burn Rate

Burn rate measures how quickly an application consumes its error budget.

A high burn rate indicates that the service is consuming its reliability budget faster than expected.

SRE teams can use multi-window burn-rate alerts to detect serious reliability problems without paging on every small fluctuation.

---

# 5. Prometheus

## 5.1 What is Prometheus?

Prometheus is an open-source monitoring and alerting toolkit.

It collects metrics, stores time-series data and allows engineers to query metrics using PromQL.

## 5.2 Architecture

```text
Applications / Kubernetes
          |
          v
    Exporters / Metrics
          |
          v
      Prometheus
          |
          +-------> PromQL
          |
          +-------> Alert Rules
          |               |
          |               v
          |          Alertmanager
          |               |
          |               v
          |         Teams / Email
          |
          v
        Grafana
          |
          v
       Dashboards
```

## 5.3 Important Components

| Component | Purpose |
|---|---|
| Prometheus Server | Collects and stores metrics |
| Node Exporter | Linux metrics |
| Kube State Metrics | Kubernetes object state |
| cAdvisor | Container metrics |
| Blackbox Exporter | Endpoint and network probing |
| Pushgateway | Short-lived batch job metrics |
| Alertmanager | Alert management |

## 5.4 Pull Model

Prometheus primarily uses a pull-based model.

1. Application exposes `/metrics`.
2. Prometheus periodically scrapes the endpoint.
3. Metrics are stored in TSDB.
4. Engineers query metrics using PromQL.

## 5.5 Metric Types

| Type | Behavior | Example |
|---|---|---|
| Counter | Only increases, except reset | HTTP requests |
| Gauge | Increases or decreases | Memory |
| Histogram | Observations in buckets | Request duration |
| Summary | Client-side quantiles | Request duration |

## 5.6 Important PromQL Queries

Request rate:

```promql
sum(rate(http_requests_total[5m]))
```

Error percentage:

```promql
100 *
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```

CPU usage:

```promql
100 - (
  avg by(instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  ) * 100
)
```

Memory available percentage:

```promql
100 *
node_memory_MemAvailable_bytes
/
node_memory_MemTotal_bytes
```

Pod restart count:

```promql
increase(kube_pod_container_status_restarts_total[5m])
```

Target down:

```promql
up == 0
```

P99 latency:

```promql
histogram_quantile(
  0.99,
  sum by (le, service) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)
```

## 5.7 rate(), irate() and increase()

| Function | Purpose |
|---|---|
| rate() | Average per-second increase |
| irate() | Instantaneous rate using recent samples |
| increase() | Total increase over a time window |

Use `rate()` for most alerting scenarios because it produces smoother results.

## 5.8 Prometheus Configuration

```yaml
global:
  scrape_interval: 30s
  evaluation_interval: 30s

rule_files:
  - "rules/*.yml"

scrape_configs:
  - job_name: node
    static_configs:
      - targets:
          - "node-exporter:9100"
```

## 5.9 Scaling and High Availability

Prometheus local TSDB is not a distributed clustered database.

For larger environments, understand:

- Multiple Prometheus replicas.
- Thanos.
- Grafana Mimir.
- VictoriaMetrics.
- Remote write.
- Federation and sharding.

## 5.10 Common Problems

| Problem | Cause | Solution |
|---|---|---|
| High memory | High cardinality | Remove unnecessary labels |
| Target DOWN | Network or endpoint failure | Check targets |
| Missing metrics | Incorrect scrape configuration | Verify service discovery |
| Disk full | Retention too high | Configure retention |
| Slow queries | Expensive queries | Recording rules |

---

# 6. Grafana

Grafana is a visualization and observability platform.

It queries data from multiple data sources and presents it using dashboards.

## Important Features

- Data Sources.
- Dashboards.
- Panels.
- Variables.
- Annotations.
- Explore.
- Alerting.
- Folders and RBAC.
- Dashboard provisioning.

## How to configure Grafana

1. Install Grafana.
2. Add Prometheus as a data source.
3. Configure the endpoint.
4. Create dashboards.
5. Add panels.
6. Write PromQL queries.
7. Configure alert rules.

## Good Dashboard Design

A production dashboard should show:

1. Application availability.
2. Golden Signals.
3. CPU and memory.
4. Pod and node health.
5. API error rates.
6. Database performance.
7. Relevant alerts.
8. Deployment annotations.

Avoid creating dashboards with dozens of unrelated panels.

---

# 7. Centralized Logging – Loki and Promtail

## 7.1 Loki

Loki is a log aggregation system developed by Grafana Labs.

It primarily indexes log labels rather than the full contents of every log line.

## 7.2 Promtail

Promtail was a log collection agent used to send logs to Loki.

**Important:** Promtail is deprecated and reached end of life in March 2026. Use Grafana Alloy or another supported collector for new implementations.

## 7.3 Architecture

```text
Kubernetes Pods
      |
      v
Grafana Alloy
      |
      v
     Loki
      |
      v
    Grafana
```

## 7.4 Implementation Steps

1. Deploy Loki.
2. Deploy Grafana Alloy as a DaemonSet.
3. Configure Kubernetes log discovery.
4. Configure Loki as the destination.
5. Add Loki to Grafana.
6. Test LogQL queries.

## 7.5 LogQL Examples

Find application errors:

```logql
{namespace="production"} |= "ERROR"
```

Find Redis errors:

```logql
{app="backend"} |= "Redis"
```

Exclude health checks:

```logql
{app="backend"} != "healthcheck"
```

Count errors:

```logql
count_over_time(
  {namespace="production"} |= "ERROR" [5m]
)
```

## 7.6 Structured Logging

Prefer JSON logs.

```json
{
  "timestamp": "2026-12-05T10:00:00Z",
  "level": "ERROR",
  "service": "backend",
  "trace_id": "abc123",
  "message": "Database connection timeout"
}
```

Benefits:
- Easier filtering.
- Consistent fields.
- Better searching.
- Trace correlation.

---

# 8. APM – New Relic and Sentry

## 8.1 What is APM?

APM stands for Application Performance Monitoring.

It monitors:
- API response time.
- Request throughput.
- Error rates.
- Database query performance.
- External service dependencies.
- Slow transactions.
- Distributed traces.

## 8.2 Important APM Metrics

| Metric | Meaning |
|---|---|
| Response Time | Time taken to process a request |
| Throughput | Number of requests processed |
| Error Rate | Percentage of failed requests |
| Apdex | Application satisfaction score |
| Database Latency | Database operation duration |
| Transaction Trace | Details of an application transaction |

## 8.3 New Relic Implementation

1. Create a New Relic account.
2. Generate a license key.
3. Install the application agent.
4. Configure the application name.
5. Configure credentials securely.
6. Deploy the instrumented application.
7. Verify telemetry.
8. Create dashboards and alert policies.

Node.js example:

```bash
npm install newrelic
```

Configuration:

```javascript
exports.config = {
  app_name: ['production-backend'],
  license_key: process.env.NEW_RELIC_LICENSE_KEY
};
```

Start application:

```bash
node -r newrelic server.js
```

Important concepts:
- Apdex.
- Transactions.
- Throughput.
- Error rate.
- Distributed tracing.
- Service maps.
- Deployment markers.
- NRQL.

Example NRQL:

```sql
SELECT average(duration),
       percentile(duration, 95)
FROM Transaction
WHERE appName = 'production-backend'
SINCE 1 hour ago
TIMESERIES
```

## 8.4 Sentry

Sentry is primarily an error-tracking platform with performance monitoring and tracing.

It helps identify:
- Exceptions.
- Stack traces.
- Failed transactions.
- Regressions.
- Errors introduced by deployments.

Implementation:

1. Create a Sentry project.
2. Obtain the DSN.
3. Install the SDK.
4. Configure environment and release.
5. Upload source maps where needed.
6. Configure error alerts.

## 8.5 New Relic vs Sentry vs Prometheus

| Tool | Primary focus |
|---|---|
| Prometheus | Metrics |
| Grafana | Dashboards |
| New Relic | Full-stack observability and APM |
| Sentry | Application errors and performance tracing |

---

# 9. OpenTelemetry and Distributed Tracing

## What is OpenTelemetry?

OpenTelemetry is a vendor-neutral framework for generating, collecting and exporting telemetry.

It supports metrics, logs and traces.

## Architecture

```text
Application
     |
     v
OpenTelemetry SDK
     |
     v
OTel Collector
     |
     +-----------+
     |           |
     v           v
  Metrics      Traces
     |           |
     v           v
Prometheus   Tempo / Jaeger
```

## Important Components

| Component | Purpose |
|---|---|
| Receiver | Receives telemetry |
| Processor | Processes telemetry |
| Exporter | Sends telemetry |
| Connector | Connects pipelines |
| Extension | Additional functionality |

## Important Tracing Concepts

- Trace: Complete request journey.
- Span: Individual operation.
- Trace ID: Unique trace identifier.
- Span ID: Individual span identifier.
- Context propagation: Passes trace context between services.

## Sampling

Collecting every trace can be expensive.

- Head sampling: Decision at trace start.
- Tail sampling: Decision after trace data is available.

Tail sampling can retain slow or failed traces based on defined policies.

---

# 10. Alerting and Notifications

## 10.1 What is Alerting?

Alerting automatically notifies engineers when a predefined condition is met.

Examples:
- CPU above 85%.
- Memory above 90%.
- Pod restart count increasing.
- API error rate above 5%.
- API latency above 2 seconds.
- Application unavailable.

## 10.2 Alerting Architecture

```text
Application / Infrastructure
             |
             v
         Prometheus
             |
             v
        Alert Rules
             |
             v
        Alertmanager
             |
             v
      Notification Channel
             |
       +-----+------+
       |            |
       v            v
   Microsoft     Email
     Teams
```

## 10.3 Implementation Steps

**Step 1:** Collect metrics.

**Step 2:** Create alert rules.

Example:

```yaml
groups:
  - name: infrastructure-alerts
    rules:
      - alert: HighCPUUsage
        expr: |
          100 * (1 - avg by (instance) (
            rate(node_cpu_seconds_total{
              mode="idle"
            }[5m])
          )) > 85

        for: 5m

        labels:
          severity: warning

        annotations:
          summary: "High CPU usage detected"
          description: "CPU usage above 85% for 5 minutes."
```

**Step 3:** Configure Alertmanager.

**Step 4:** Configure Teams, Slack or email.

**Step 5:** Test firing and resolved notifications.

## 10.4 Alertmanager Responsibilities

- Grouping.
- Deduplication.
- Silencing.
- Inhibition.
- Routing.
- Notification delivery.

## 10.5 New Relic Alerting

1. Create alert policy.
2. Create alert conditions.
3. Configure thresholds.
4. Configure destinations.
5. Create notification workflows.
6. Test notifications.

## 10.6 Alert Severity

| Severity | Meaning |
|---|---|
| Critical | Immediate action required |
| Warning | Potential issue |
| Info | Informational event |

---

# 11. Noise Reduction and Alert Management

<mark>Important SRE interview topic</mark>

## 11.1 What is Monitoring Noise?

Monitoring noise is unnecessary or repetitive monitoring data that does not provide meaningful operational value.

Examples:

- Too many alerts for the same incident.
- Repeated CPU warnings.
- Alerts for temporary spikes.
- Health-check logs filling Loki.
- Debug logs generated continuously.
- Duplicate notifications from multiple monitoring tools.
- Alerts triggered during planned maintenance.
- Metrics with unnecessary labels.

**Important:** The objective is not to collect less information blindly. The objective is to retain useful signals and remove unnecessary noise.

## 11.2 What is Alert Fatigue?

Alert fatigue occurs when engineers receive too many notifications and begin ignoring or overlooking important alerts.

Example:

An engineer receives 200 notifications in one hour:

- 100 CPU warnings.
- 50 pod restart alerts.
- 30 health-check failures.
- 20 application errors.

Most notifications are related to the same underlying database outage.

The important incident gets buried in noise.

## 11.3 How to Reduce Alert Noise

### Method 1: Use meaningful thresholds

Avoid alerting on every small metric fluctuation.

Bad example:

```yaml
expr: cpu_usage > 50
```

Better example:

```yaml
expr: cpu_usage > 85
for: 5m
```

The condition must remain true for five minutes before firing.

The exact threshold should be based on workload behavior and service objectives.

### Method 2: Use the `for` duration

Without a duration, temporary spikes can trigger unnecessary alerts.

Example:

```yaml
- alert: HighMemoryUsage
  expr: memory_usage_percent > 90
  for: 5m
```

Meaning:

Memory must remain above 90% for five minutes before the alert fires.

This helps reduce transient alerts.

### Method 3: Group related alerts

Suppose ten pods fail because a database is unavailable.

Instead of receiving ten independent notifications, group them into one notification.

Alertmanager example:

```yaml
route:
  receiver: teams
  group_by:
    - alertname
    - cluster
    - namespace

  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h

receivers:
  - name: teams
```

Important parameters:

| Parameter | Purpose |
|---|---|
| group_by | Groups related alerts |
| group_wait | Wait before sending first notification |
| group_interval | Wait before sending updates |
| repeat_interval | Time before repeating notification |

### Method 4: Deduplicate alerts

Deduplication prevents identical alert notifications from being repeatedly sent.

Example:

Three Prometheus replicas report the same alert.

Alertmanager can deduplicate the notifications so the engineer does not receive three identical pages.

### Method 5: Use Inhibition

Inhibition suppresses lower-level alerts when a higher-level alert is already firing.

Example:

```text
Database Down
     |
     +----> Backend Service Down
     |
     +----> Authentication Service Down
     |
     +----> Payment Service Down
```

If the database is down, individual dependent-service alerts may be suppressed.

Example Alertmanager configuration:

```yaml
inhibit_rules:
  - source_matchers:
      - severity="critical"

    target_matchers:
      - severity="warning"

    equal:
      - cluster
      - alertname
```

This is an illustrative configuration. In production, define matching labels carefully so unrelated alerts are not suppressed.

### Method 6: Use Silencing and Maintenance Windows

During planned maintenance, some alerts may be expected.

Examples:
- Node upgrades.
- Kubernetes upgrades.
- Planned database maintenance.
- Infrastructure migrations.

Use Alertmanager silences or Grafana mute timings.

Important: Suppress only the expected alerts. Do not blindly disable all production alerts during maintenance.

### Method 7: Alert on Symptoms, Not Every Cause

Cause-based alert:

```text
CPU usage is 90%.
```

Symptom-based alert:

```text
Application error rate is 10%.
```

High CPU does not always mean users are affected.

Prioritize alerts that indicate actual service degradation, while retaining useful infrastructure warnings for investigation.

### Method 8: Use SLO-Based Alerts

Instead of alerting on every small metric threshold, monitor how quickly your error budget is being consumed.

For example:

- A sudden high burn rate triggers a critical page.
- A slower burn rate creates a ticket for investigation.

This aligns alerts with user impact.

## 11.4 Alert Noise Reduction Checklist

- [ ] Remove duplicate alert rules.
- [ ] Set meaningful thresholds.
- [ ] Use `for` durations.
- [ ] Group related alerts.
- [ ] Configure deduplication.
- [ ] Configure inhibition.
- [ ] Use maintenance silences.
- [ ] Define critical, warning and informational severity.
- [ ] Add runbook links.
- [ ] Remove alerts that do not require action.
- [ ] Review alert history regularly.
- [ ] Test notification delivery.

---

# 12. Log Filtering and Log Noise Reduction

## 12.1 What is Log Noise?

Log noise is unnecessary log data that makes it difficult to identify important events.

Examples:

```text
INFO Health check successful
INFO Health check successful
INFO Health check successful
INFO Health check successful
DEBUG Request received
DEBUG Request received
```

If an application generates thousands of health-check logs every minute, important errors can become difficult to find.

## 12.2 Why Should We Reduce Log Noise?

1. Reduce log storage costs.
2. Reduce ingestion volume.
3. Improve query performance.
4. Make debugging easier.
5. Reduce unnecessary alerts.
6. Improve signal-to-noise ratio.

## 12.3 Method 1: Use Proper Log Levels

Common log levels:

| Level | Purpose | Example |
|---|---|---|
| DEBUG | Detailed debugging | Variable values |
| INFO | Normal application events | Application started |
| WARN | Unexpected but recoverable | Retry triggered |
| ERROR | Operation failed | Database timeout |
| FATAL | Application cannot continue | Startup failure |

Production logging should use an appropriate level rather than generating DEBUG logs continuously.

Do not hide important ERROR or security events just to reduce volume.

## 12.4 Method 2: Filter Unnecessary Logs

Example: Find only application errors.

```logql
{app="backend"} |= "ERROR"
```

Exclude health-check messages:

```logql
{app="backend"} != "healthcheck"
```

Exclude noisy endpoints:

```logql
{app="backend"} != "/health"
```

These queries filter what you see. To reduce ingestion and storage, apply filters in the log collection pipeline before sending logs to Loki.

## 12.5 Method 3: Filter Logs at the Collection Layer

A log collection agent can filter records before forwarding them.

Example pipeline concept:

```text
Container Logs
      |
      v
Grafana Alloy
      |
      v
Parse Log Level
      |
      v
Drop Unwanted Health Checks
      |
      v
Remove Sensitive Fields
      |
      v
Send to Loki
```

Possible filters:

- Exclude repetitive health-check logs.
- Drop known non-actionable debug events.
- Remove duplicate messages.
- Filter unwanted namespaces.
- Exclude unnecessary container logs.

Use filters carefully. Never discard security audit logs, authentication failures, important errors or compliance-required records without an approved retention policy.

## 12.6 Method 4: Use Log Sampling

If an application generates millions of repetitive INFO events, sampling can reduce volume.

Example:

Instead of storing every identical successful health-check event, retain a representative sample or aggregate count.

Keep unsampled:
- Critical errors.
- Security events.
- Important audit records.
- Events required for investigations.

Sampling must preserve enough context for debugging.

## 12.7 Method 5: Use Structured Logging

Bad:

```text
Something went wrong
```

Better:

```json
{
  "level": "ERROR",
  "service": "payment",
  "status": 500,
  "trace_id": "abc123",
  "message": "Database timeout"
}
```

Structured logs make it easier to filter, search and correlate events.

## 12.8 Method 6: Avoid High-Cardinality Loki Labels

Good labels:

```text
app="backend"
namespace="production"
environment="prod"
```

Avoid labels such as:

```text
user_id="12345"
request_id="abc123"
session_id="xyz789"
```

Why?

Each unique label combination can create additional log streams and increase index and resource overhead.

Put request IDs and user IDs in structured log content rather than stream labels.

## 12.9 Method 7: Configure Log Retention

Not all logs need to be stored forever.

Example retention policy:

| Log type | Example retention |
|---|---|
| Debug logs | 1–3 days |
| Application INFO logs | 7–14 days |
| Application ERROR logs | 30 days |
| Security audit logs | According to compliance requirements |

These are illustrative policies, not universal standards. Follow business, legal and compliance requirements.

## 12.10 Method 8: Log Rotation

Log rotation prevents log files from consuming all available disk space.

Linux example:

```text
/var/log/application/*.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
}
```

Docker example:

```bash
docker run \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  my-application
```

## 12.11 Log Noise Reduction Checklist

- [ ] Use appropriate log levels.
- [ ] Remove repetitive non-actionable logs.
- [ ] Filter health-check logs where appropriate.
- [ ] Use structured JSON logs.
- [ ] Avoid sensitive data in logs.
- [ ] Avoid high-cardinality labels.
- [ ] Configure log sampling carefully.
- [ ] Configure retention policies.
- [ ] Configure log rotation.
- [ ] Preserve security and audit records.
- [ ] Monitor ingestion volume and dropped records.

---

# 13. Metrics and Tracing Optimization

Noise reduction is not limited to alerts and logs.

Metrics and traces can also create unnecessary volume and cost.

## 13.1 Reduce Unnecessary Metrics

Avoid collecting every possible metric if it does not provide operational value.

Example:

A metric containing millions of unique user IDs creates unnecessary time series.

Prometheus example:

```yaml
metric_relabel_configs:
  - source_labels: [__name__]
    regex: "unnecessary_metric_total"
    action: drop
```

This drops a selected metric after scraping, before it is ingested into the TSDB.

Important distinction:

- `relabel_configs`: Changes target labels during service discovery.
- `metric_relabel_configs`: Changes or drops individual scraped metrics.
- `write_relabel_configs`: Filters samples before remote write.

Use these carefully because dropped metrics cannot be queried later from that storage path.

## 13.2 Use Recording Rules

Recording rules precompute expensive PromQL queries.

Example:

```yaml
groups:
  - name: application-recording-rules
    interval: 1m
    rules:
      - record: service:http_requests:rate5m
        expr: |
          sum by (service) (
            rate(http_requests_total[5m])
          )
```

Benefits:
- Faster dashboards.
- Less repeated query computation.
- More efficient alert evaluation.

## 13.3 Optimize Scrape Intervals

Example:

```yaml
global:
  scrape_interval: 30s
```

Do not scrape every metric every second unless there is a real need.

Choose intervals according to:
- Metric importance.
- Detection requirements.
- System load.
- Storage budget.

## 13.4 Use Trace Sampling

Tracing every request can generate a large amount of data.

Example:

```text
10,000 requests
       |
       v
Sampling at 10%
       |
       v
1,000 sampled traces
```

This is a simplified illustration.

Use policies that retain errors and slow transactions where possible. Sampling decisions should consider whether all spans belonging to a trace can be correlated.

## 13.5 Monitor Observability Costs

Important metrics to track:

- Total metrics ingested.
- Active time series.
- Log ingestion volume.
- Trace ingestion volume.
- Storage utilization.
- Query execution time.
- Retention consumption.

**Important principle:** Optimize telemetry without removing the information needed to detect, investigate and audit production incidents.

---

# 14. Kubernetes, ECS and Linux Monitoring

## 14.1 Kubernetes Monitoring

### Cluster Level

Monitor:
- Node CPU.
- Node memory.
- Node readiness.
- Cluster capacity.
- Node pressure conditions.

### Namespace Level

Monitor:
- Resource consumption.
- Pod distribution.
- Namespace quotas.

### Pod Level

Monitor:
- CPU and memory.
- Pod restarts.
- Container status.
- OOMKilled.
- CrashLoopBackOff.

### Application Level

Monitor:
- HTTP request rate.
- API latency.
- Error rate.
- Application logs.

### Important Components

| Component | Purpose |
|---|---|
| Metrics Server | Resource metrics for HPA and kubectl top |
| Node Exporter | Node metrics |
| Kube State Metrics | Kubernetes object state |
| cAdvisor | Container metrics |
| Prometheus | Metrics collection |
| Grafana | Visualization |
| Loki | Logs |
| Alloy | Telemetry collection |

### Kubernetes Commands

```bash
kubectl get nodes

kubectl get pods -A

kubectl top nodes

kubectl top pods -A

kubectl describe pod <pod-name> -n <namespace>

kubectl logs <pod-name> -n <namespace>

kubectl logs <pod-name> -n <namespace> --previous

kubectl get events -n <namespace> --sort-by=.lastTimestamp
```

### Important Reliability Concepts

- CPU limit: CPU throttling.
- Memory limit: Can cause OOMKilled.
- Requests: Scheduling reservation.
- Limits: Resource consumption cap.
- Readiness probe: Controls traffic eligibility.
- Liveness probe: Determines whether a container should restart.
- Startup probe: Protects slow-starting applications.

## 14.2 ECS Fargate Monitoring

Use CloudWatch Container Insights.

Important metrics:

| Metric | Purpose |
|---|---|
| CPUUtilization | CPU |
| MemoryUtilization | Memory |
| RunningTaskCount | Running tasks |
| DesiredTaskCount | Expected tasks |
| PendingTaskCount | Pending tasks |
| TargetResponseTime | ALB latency |
| HTTPCode_Target_5XX_Count | Application errors |
| HealthyHostCount | Healthy targets |

## 14.3 Linux Monitoring

| Resource | What to monitor |
|---|---|
| CPU | Utilization and load |
| Memory | Available memory and swap |
| Disk | Space and I/O |
| Inodes | Available inode count |
| Network | Traffic, errors and drops |
| Processes | Process count and file descriptors |

Commands:

```bash
top
htop
free -h
df -h
df -i
du -sh /var/log/*
iostat -x 1
vmstat 1
uptime
ss -tulpn
```

---

# 15. Cloud Monitoring – AWS, Azure and GCP

## 15.1 AWS

| Service | Purpose |
|---|---|
| CloudWatch Metrics | Infrastructure metrics |
| CloudWatch Logs | Centralized logging |
| CloudWatch Alarms | Alerting |
| Logs Insights | Log querying |
| AWS X-Ray | Distributed tracing |
| CloudTrail | API audit logs |
| Container Insights | ECS/EKS monitoring |
| Amazon Managed Prometheus | Managed metrics |
| Amazon Managed Grafana | Dashboards |

Important interview point: EC2 standard monitoring does not automatically provide guest memory and filesystem metrics. Use CloudWatch Agent or another agent.

## 15.2 Azure

| Service | Purpose |
|---|---|
| Azure Monitor | Monitoring platform |
| Log Analytics | Log querying |
| Application Insights | APM |
| Container Insights | AKS monitoring |
| Azure Managed Prometheus | Metrics |
| Azure Managed Grafana | Dashboards |
| Action Groups | Notifications |
| Activity Log | Resource activity |

### AKS Monitoring Implementation

1. Configure Log Analytics.
2. Enable Container Insights if required.
3. Configure Azure Managed Prometheus.
4. Configure Azure Managed Grafana.
5. Enable diagnostic settings.
6. Create alert rules.
7. Configure Action Groups.
8. Test notifications.

KQL example:

```kusto
ContainerLog
| where LogEntry contains "error"
| summarize count() by bin(TimeGenerated, 5m)
```

## 15.3 GCP

| Service | Purpose |
|---|---|
| Cloud Monitoring | Metrics and dashboards |
| Cloud Logging | Logs |
| Cloud Trace | Tracing |
| Error Reporting | Application errors |
| Managed Service for Prometheus | Prometheus-compatible metrics |
| Alerting Policies | Alerts |
| Notification Channels | Notifications |

---

# 16. Incident Management and Troubleshooting

## 16.1 Incident Lifecycle

```text
Detect
  |
  v
Triage
  |
  v
Mitigate
  |
  v
Resolve
  |
  v
Review
  |
  v
Improve
```

## 16.2 Application Is Slow

1. Check Grafana latency dashboards.
2. Check request throughput and error rates.
3. Check CPU and memory.
4. Investigate Loki logs.
5. Use New Relic APM to find slow transactions.
6. Investigate database queries.
7. Check Redis and external dependencies.
8. Fix the bottleneck.
9. Verify recovery.

## 16.3 Pod Keeps Restarting

```bash
kubectl get pods -n production

kubectl describe pod <pod-name> -n production

kubectl logs <pod-name> -n production --previous

kubectl get events -n production
```

Check:
- OOMKilled.
- Application exceptions.
- Liveness failures.
- Missing environment variables.
- Configuration errors.
- Dependency connectivity.

## 16.4 Application Returns HTTP 500

1. Check application error rate.
2. Check Loki logs.
3. Check Sentry exceptions.
4. Check New Relic traces.
5. Investigate database connectivity.
6. Verify Redis.
7. Identify root cause.

## 16.5 Prometheus Stops Collecting Metrics

1. Open Prometheus Targets.
2. Check UP or DOWN status.
3. Verify service discovery.
4. Check connectivity.
5. Check endpoint availability.
6. Verify authentication and TLS.
7. Inspect Prometheus logs.

## 16.6 Alert Is Not Reaching Teams

1. Check Prometheus alert state.
2. Verify Alertmanager receives the alert.
3. Check routing configuration.
4. Validate webhook connectivity.
5. Inspect endpoint responses.
6. Verify delivery and resolved notifications.

## 16.7 Disk Full

```bash
df -h
df -i
du -xh /var --max-depth=1 | sort -h
docker system df
```

Check:
- Large application logs.
- Unrotated Docker logs.
- Temporary files.
- Inode exhaustion.
- Unused images.

## 16.8 Alert Storm

An alert storm happens when many alerts fire simultaneously.

Solution:
- Group related alerts.
- Configure inhibition.
- Deduplicate notifications.
- Find the shared dependency.
- Prioritize user-impacting alerts.

## 16.9 Logs Not Appearing in Loki

Check:
- Alloy collector status.
- Log discovery configuration.
- File permissions.
- Pipeline filters.
- Loki ingestion errors.
- Network connectivity.
- Timestamp and parsing issues.
- Storage permissions.

Also verify that the logs were not intentionally dropped by a filtering rule.

---

# 17. SRE Interview Questions and Answers

## Fundamentals

**Q1. What is monitoring vs observability?**

Monitoring detects predefined problems. Observability uses metrics, logs and traces to investigate system behavior and identify root causes.

**Q2. What are the three pillars?**

Metrics, logs and traces.

**Q3. What are Golden Signals?**

Latency, Traffic, Errors and Saturation.

**Q4. What is RED vs USE?**

RED monitors services. USE monitors infrastructure resources.

**Q5. What is cardinality?**

The number of unique metric time series. High cardinality can increase memory and storage consumption.

## Prometheus and Grafana

**Q6. What is Prometheus?**

An open-source time-series monitoring and alerting toolkit.

**Q7. What is Grafana?**

A visualization platform that queries different data sources.

**Q8. Prometheus vs Grafana?**

Prometheus collects and stores metrics. Grafana visualizes them.

**Q9. What is PromQL?**

Prometheus Query Language.

**Q10. Counter vs Gauge?**

Counter increases monotonically except reset. Gauge can increase and decrease.

## Logging

**Q11. What is Loki?**

A log aggregation system that primarily indexes labels.

**Q12. What is Promtail?**

A deprecated log collection agent for Loki. Grafana Alloy is its successor.

**Q13. Loki vs Elasticsearch?**

Loki indexes labels, while Elasticsearch provides full-text indexing.

## APM and Tracing

**Q14. What is APM?**

Application Performance Monitoring.

**Q15. What is distributed tracing?**

Tracking a request across multiple services.

**Q16. New Relic vs Sentry?**

New Relic provides broad APM and observability. Sentry focuses primarily on error tracking and performance tracing.

**Q17. Why use APM if Prometheus exists?**

Prometheus identifies abnormal metrics. APM helps identify the exact transaction, endpoint or dependency responsible.

## Alerting and Noise Reduction

**Q18. What is Alertmanager?**

It manages Prometheus alerts through grouping, deduplication, inhibition, silencing and routing.

**Q19. What is alert fatigue?**

Too many unnecessary alerts cause engineers to overlook important notifications.

**Q20. How do you reduce alert noise?**

Use meaningful thresholds, evaluation windows, grouping, deduplication, inhibition, silencing and symptom-based alerting.

**Q21. What is the difference between grouping and deduplication?**

Grouping combines related alerts into fewer notifications. Deduplication prevents identical alerts from generating repeated notifications.

**Q22. What is inhibition?**

It suppresses lower-priority alerts when a related higher-priority alert is firing.

**Q23. How do you remove unwanted logs?**

Use appropriate log levels, collection-pipeline filtering, structured logging, sampling and retention policies.

**Q24. Should we drop all INFO logs?**

No. INFO logs can contain important business and operational events. Filter selectively according to their usefulness.

**Q25. How do you prevent alert flapping?**

Use evaluation windows, `for` durations, sensible thresholds, hysteresis where supported and proper recovery conditions.

**Q26. How do you avoid duplicate notifications during deployments?**

Use deployment-aware silences or mute timings for expected alerts, while keeping critical user-impacting alerts active.

**Q27. What is log sampling?**

Retaining a representative subset of repetitive logs to reduce ingestion volume while preserving important events.

**Q28. What is trace sampling?**

Collecting only a selected percentage of traces or selecting traces based on defined policies.

## SRE Concepts

**Q29. What is SLI?**

A measurable service indicator.

**Q30. What is SLO?**

A target for an SLI.

**Q31. What is SLA?**

A contractual service-level agreement.

**Q32. What is an error budget?**

The allowable unreliability within an SLO.

**Q33. What happens when an error budget is exhausted?**

The team may pause risky deployments and prioritize reliability improvements.

---

# 18. Practical Implementation Guide

## 18.1 Build an Observability Stack on Kubernetes

Architecture:

```text
Kubernetes Cluster
        |
        +------> Prometheus
        |             |
        |             v
        |           Grafana
        |
        +------> Grafana Alloy
        |             |
        |             v
        |            Loki
        |             |
        |             v
        |           Grafana
        |
        +------> New Relic
        |
        +------> Sentry
```

## 18.2 Install Prometheus and Grafana Using Helm

```bash
helm repo add prometheus-community \
  https://prometheus-community.github.io/helm-charts

helm repo update

helm install monitoring \
  prometheus-community/kube-prometheus-stack \
  -n monitoring \
  --create-namespace
```

Check pods:

```bash
kubectl get pods -n monitoring
```

Access Grafana:

```bash
kubectl port-forward \
  svc/monitoring-grafana \
  3000:80 \
  -n monitoring
```

Open:

```text
http://localhost:3000
```

## 18.3 Configure Application Metrics

Expose:

```text
http://backend-service:8080/metrics
```

Client libraries:

- Python: prometheus-client.
- Node.js: prom-client.
- Java: Micrometer.

Configure ServiceMonitor or PodMonitor when using Prometheus Operator.

## 18.4 Configure Logging

1. Deploy Loki.
2. Deploy Grafana Alloy.
3. Configure Kubernetes log discovery.
4. Configure filtering pipelines.
5. Configure Loki as the destination.
6. Add Loki to Grafana.
7. Test LogQL queries.

## 18.5 Configure Alerting

1. Create Prometheus alert rules.
2. Configure Alertmanager.
3. Configure grouping and routing.
4. Configure Teams or Slack.
5. Add inhibition and silencing rules.
6. Test firing and resolved notifications.
7. Create runbooks.

## 18.6 Configure Noise Reduction

1. Review the existing alerts and identify duplicates.
2. Remove alerts that do not require action.
3. Adjust thresholds based on actual workload behavior.
4. Add evaluation windows.
5. Group alerts by service, cluster and severity.
6. Configure inhibition for dependent failures.
7. Review noisy application logs.
8. Filter unwanted logs in the collection pipeline.
9. Reduce high-cardinality metrics.
10. Configure sampling and retention.
11. Monitor dropped telemetry and ingestion costs.
12. Test that important errors and security events are still visible.

## 18.7 Generic Interview Answer: Monitoring from Scratch

If an interviewer asks:

"How would you implement monitoring and observability for a production application?"

Answer:

1. Understand the application architecture.
2. Define SLIs and SLOs.
3. Identify critical services and dependencies.
4. Instrument applications for metrics.
5. Implement structured logging.
6. Configure distributed tracing.
7. Deploy Prometheus for metrics collection.
8. Configure Grafana dashboards.
9. Deploy Loki and a log collector.
10. Implement APM using New Relic or an equivalent platform.
11. Configure actionable alert rules.
12. Configure Teams or PagerDuty notifications.
13. Implement alert and log noise reduction.
14. Create runbooks and escalation policies.
15. Test the monitoring and recovery process.
16. Continuously improve based on incidents.

---

# 19. Command Cheat Sheet

## Kubernetes

```bash
kubectl get pods -A
kubectl get nodes
kubectl top nodes
kubectl top pods -A

kubectl describe pod <pod-name> -n <namespace>

kubectl logs <pod-name> -n <namespace>

kubectl logs <pod-name> -n <namespace> --previous

kubectl get events -A --sort-by=.lastTimestamp

kubectl get hpa -A
```

## Docker

```bash
docker ps
docker ps -a
docker stats
docker logs -f <container-name>
docker inspect <container-name>
docker system df
```

## Linux

```bash
top
htop
free -h
df -h
df -i
du -sh /var/log/*
iostat -x 1
vmstat 1
uptime
ss -tulpn
```

## Prometheus

```text
/targets
/alerts
/graph
/tsdb-status
```

## Important Ports

| Component | Port |
|---|---:|
| Prometheus | 9090 |
| Alertmanager | 9093 |
| Node Exporter | 9100 |
| Pushgateway | 9091 |
| Blackbox Exporter | 9115 |
| Grafana | 3000 |
| Loki | 3100 |
| OTLP gRPC | 4317 |
| OTLP HTTP | 4318 |

---

# 20. Final Revision Checklist

## Fundamentals
- [ ] Monitoring vs Observability
- [ ] Three pillars
- [ ] Golden Signals
- [ ] RED vs USE
- [ ] P50, P95 and P99
- [ ] Cardinality
- [ ] Black-box vs White-box
- [ ] Synthetic Monitoring vs RUM

## Prometheus
- [ ] Architecture
- [ ] Pull vs Push
- [ ] Exporters
- [ ] PromQL
- [ ] Counter, Gauge, Histogram and Summary
- [ ] rate(), irate(), increase()
- [ ] Scrape configuration
- [ ] Alert rules
- [ ] High availability

## Grafana
- [ ] Data sources
- [ ] Dashboards
- [ ] Panels and variables
- [ ] Annotations
- [ ] Alerting

## Logging
- [ ] Loki architecture
- [ ] Promtail vs Grafana Alloy
- [ ] LogQL
- [ ] Structured logging
- [ ] Log filtering
- [ ] Log sampling
- [ ] Retention and rotation

## APM and Tracing
- [ ] New Relic APM
- [ ] Sentry
- [ ] Application latency
- [ ] Throughput and error rate
- [ ] Distributed tracing
- [ ] OpenTelemetry
- [ ] Trace sampling

## Alerting and Noise Reduction
- [ ] Alertmanager
- [ ] Alert rules
- [ ] Severity levels
- [ ] Grouping
- [ ] Deduplication
- [ ] Inhibition
- [ ] Silencing
- [ ] Alert fatigue
- [ ] Alert flapping
- [ ] Symptom-based alerting
- [ ] Log filtering
- [ ] Metric filtering
- [ ] High-cardinality reduction
- [ ] Trace sampling
- [ ] Observability cost optimization

## SRE
- [ ] SLI, SLO and SLA
- [ ] Error Budget
- [ ] Burn Rate
- [ ] MTTR, MTTD and MTBF
- [ ] Incident Management
- [ ] Postmortems
- [ ] DORA Metrics

## Infrastructure
- [ ] Kubernetes monitoring
- [ ] ECS monitoring
- [ ] Linux CPU and memory
- [ ] Disk and inode monitoring
- [ ] Database monitoring
- [ ] Network monitoring
- [ ] AWS CloudWatch
- [ ] Azure Monitor
- [ ] GCP Cloud Monitoring

## Troubleshooting
- [ ] Application response time increases
- [ ] High CPU utilization
- [ ] High memory utilization
- [ ] Pod CrashLoopBackOff
- [ ] OOMKilled
- [ ] Prometheus target DOWN
- [ ] Loki logs missing
- [ ] Alert not reaching Teams
- [ ] Disk full
- [ ] Alert storm
- [ ] Duplicate alerts
- [ ] Excessive log ingestion

---

# Final Interview Preparation Strategy

For every topic, prepare to answer four questions:

1. **What is it?** Explain the concept in simple words.
2. **Why do we need it?** Explain the production problem it solves.
3. **How do we implement it?** Explain the architecture and configuration.
4. **How do we troubleshoot it?** Explain a real-world scenario.

### Most important SRE principle

Good observability does not mean collecting everything or generating alerts for everything.

It means:

- Collecting meaningful telemetry.
- Detecting actual user-impacting problems.
- Removing unnecessary monitoring noise.
- Keeping important logs and traces available.
- Sending actionable alerts to the right engineers.
- Reducing MTTR.
- Continuously improving system reliability.

**My primary observability stack:**

Prometheus + Grafana + Loki + Grafana Alloy + Sentry + New Relic.

**My primary SRE focus:**

Monitoring → Detection → Alerting → Investigation → Root Cause Analysis → Recovery → Continuous Improvement.

**Interview tip:** Explain what you personally implemented, what you studied and what you would implement in a new production environment separately. Never claim production experience with a feature you have only studied.

Good luck with your SRE preparation! 🚀
