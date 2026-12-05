# SRE Interview Prep: Observability, Monitoring & Noise Reduction

**Revision guide for DevOps / SRE engineers.** Easy language, interview-focused.

**Stack covered:** Prometheus, Alertmanager, Grafana, Loki, Grafana Alloy (Promtail's successor), Sentry, New Relic, OpenTelemetry, CloudWatch, Azure Monitor, GCP Cloud Monitoring, on Kubernetes / ECS / Docker on VMs / on-prem.

> **How to study:** Start with Part 0 for rapid recall. Study Parts 1–9 for core concepts, tools and noise reduction; Parts 10–12 for platform parameters, setup and cloud services; Parts 13–18 for comparisons, troubleshooting, SRE practices, interview answers and revision. Then use Parts 19–27 for deeper log filtering, telemetry optimization, platform-specific monitoring, incident scenarios, hands-on implementation and final revision.
>
> **Merged guide:** This document combines both uploaded guides. The first guide forms the main interview path; additional detailed material from the second guide is included as Parts 19–27. Repeated copy of the second guide was not duplicated.
>
> **Golden rule for answers:** *What is it -> why needed -> how I implemented it -> how I troubleshoot it.* Separate what you **built in production** from what you **studied**. Never claim production experience you only read about.

---

## Table of Contents
0. [30-second answers (rapid fire)](#0-30-second-answers)
1. [Fundamentals](#1-fundamentals)
2. [SLI, SLO, SLA, error budget, burn rate](#2-sli-slo-sla-error-budget-burn-rate)
3. [Prometheus](#3-prometheus)
4. [Grafana](#4-grafana)
5. [Logging: Loki, Alloy, Promtail](#5-logging-loki-alloy-promtail)
6. [APM: New Relic and Sentry](#6-apm-new-relic-and-sentry)
7. [OpenTelemetry and tracing](#7-opentelemetry-and-tracing)
8. [Alerting and Alertmanager](#8-alerting-and-alertmanager)
9. [Noise reduction (alerts, logs, metrics, traces)](#9-noise-reduction)
10. [Parameters per platform (K8s, ECS, Docker/VM, on-prem)](#10-parameters-per-platform)
11. [Setup steps (K8s, AWS, Azure, GCP, on-prem)](#11-setup-steps)
12. [Cloud monitoring services](#12-cloud-monitoring-services)
13. [Differences table](#13-differences-table)
14. [Troubleshooting scenarios](#14-troubleshooting-scenarios)
15. [Incident management and SRE practices](#15-incident-management-and-sre-practices)
16. [Interview Q&A (say-this answers)](#16-interview-qa)
17. [Command cheat sheet](#17-command-cheat-sheet)
18. [Final checklist](#18-final-checklist)
19. [Log filtering and log noise reduction — deep dive](#19-log-filtering-and-log-noise-reduction)
20. [Metrics and tracing optimization — deep dive](#20-metrics-and-tracing-optimization)
21. [Kubernetes, ECS and Linux monitoring — deep dive](#21-kubernetes-ecs-and-linux-monitoring)
22. [AWS, Azure and GCP monitoring — deep dive](#22-cloud-monitoring-aws-azure-and-gcp)
23. [Incident management and troubleshooting scenarios](#23-incident-management-and-troubleshooting)
24. [SRE interview questions and answers — extended](#24-sre-interview-questions-and-answers)
25. [Practical observability implementation guide](#25-practical-implementation-guide)
26. [Monitoring command cheat sheet — extended](#26-command-cheat-sheet)
27. [Final revision checklist and interview strategy](#27-final-revision-checklist)

---

## 0. 30-second answers

| Question | Answer in one breath |
|---|---|
| Monitoring vs observability? | Monitoring tells you *something is wrong* (known failures). Observability lets you find *why* using metrics, logs, traces (unknown failures). |
| Three pillars? | Metrics (trends), logs (details), traces (request path). |
| Golden signals? | Latency, traffic, errors, saturation. |
| RED vs USE? | RED = Rate, Errors, Duration for **services**. USE = Utilization, Saturation, Errors for **resources**. |
| SLI / SLO / SLA? | What we measure / our internal target / the contract with penalty. |
| Error budget? | 100% - SLO. 99.9% = about 43 min downtime per 30 days. |
| Why Prometheus pull? | Easy to detect dead targets (`up==0`), central control of what is scraped. |
| Counter vs gauge? | Counter only goes up (use `rate()`); gauge goes up and down. |
| Histogram vs summary? | Histogram can be aggregated across pods; summary cannot. Prefer histogram. |
| What is cardinality? | Number of unique label combinations = number of time series. Too many = memory blow-up. |
| Loki vs ELK? | Loki indexes only labels (cheap, fast by label). ELK indexes full text (powerful, expensive). |
| Why Alloy? | Promtail is end-of-life (March 2026). Alloy is Grafana's collector for logs + metrics + traces, OTel-compatible. |
| APM vs Prometheus? | Prometheus says *that* latency is high. APM says *which endpoint / query / dependency*. |
| Sentry vs New Relic? | Sentry = errors + releases (developer view). New Relic = full-stack APM + infra (ops view). |
| Alert fatigue fix? | Symptom/SLO alerts, `for:`, group, dedupe, inhibit, silence, route by severity, delete non-actionable alerts. |
| OOMKilled vs throttling? | Memory over limit -> killed (exit 137). CPU over limit -> slowed, not killed. |
| Liveness vs readiness? | Liveness: restart if dead. Readiness: remove from traffic if not ready. |
| First step in an incident? | Mitigate (rollback, scale, failover) before finding root cause. |

---

## 1. Fundamentals

### 1.1 Monitoring vs Observability
- **Monitoring:** collect predefined metrics and alert (CPU 95%, error rate 5%). Answers *"Is it broken?"*
- **Observability:** understand internal state from the data a system emits. Answers *"Why is it broken?"*

Example: API latency jumps from 200 ms to 5 s. Monitoring alerts you. Observability (a trace) shows a MongoDB query taking 4 s.

### 1.2 Three pillars (+ extras)
| Pillar | What | Best for | Tools |
|---|---|---|---|
| **Metrics** | Numbers over time (cheap) | Trends, dashboards, alerts | Prometheus, CloudWatch, New Relic |
| **Logs** | Timestamped event text | Exact error details | Loki, CloudWatch Logs, ELK |
| **Traces** | One request across services | Finding the slow hop | Tempo, Jaeger, New Relic, Sentry |
| *Events* | Deploys, config changes, scaling | "What changed?" | Grafana annotations |
| *Profiles* | CPU/memory per function | Deep performance issues | Pyroscope |

### 1.3 Golden signals (Google SRE)
| Signal | Meaning | Example |
|---|---|---|
| Latency | Time to serve a request (track success and error latency separately) | p99 = 2 s |
| Traffic | Demand | 1,000 req/s |
| Errors | Failed requests (explicit 5xx, wrong content, too slow) | 5% 5xx |
| Saturation | How full the system is | CPU, memory, queue depth, DB connections |

### 1.4 RED vs USE
- **RED (services):** Rate, Errors, Duration.
- **USE (resources):** Utilization, Saturation, Errors.
- Trick: *RED = what users touch. USE = what machines run.*

### 1.5 Percentiles
p50 = typical user, p95 = slow tail, p99 = worst 1%. **Averages hide slow requests**, so alert on percentiles.

### 1.6 Time metrics
| Term | Meaning |
|---|---|
| MTTD | Mean time to **detect** |
| MTTA | Mean time to **acknowledge** |
| MTTR | Mean time to **recover** |
| MTBF | Mean time **between** failures |
| RTO / RPO | Target recovery time / acceptable data loss |

### 1.7 More must-know words
- **Cardinality:** unique label combinations. Putting `user_id` or `request_id` in a metric label can create millions of series -> high memory, slow queries, high cost.
- **Black-box monitoring:** test from outside like a user (HTTP, DNS, TCP, SSL). **White-box:** internal metrics.
- **Synthetic monitoring:** scripted fake users. **RUM:** real user data from browsers.
- **Toil:** manual, repetitive, automatable work. Target: under 50% of SRE time.
- **Blast radius:** how much breaks if one thing fails.
- **Symptom vs cause alerts:** alert on what users feel (error rate), investigate causes (CPU) on dashboards.

---

## 2. SLI, SLO, SLA, error budget, burn rate

| Term | Meaning | Example |
|---|---|---|
| SLI | The measurement | % requests with status < 500 |
| SLO | Internal target for the SLI | 99.9% over 30 days |
| SLA | Customer contract with consequences | 99.5% or refund |
| Error budget | 100% - SLO | 0.1% = ~43 min / 30 days |

SLO should be **stricter than SLA** so you are warned before paying penalties.

### Allowed downtime (30 days)
| SLO | Downtime |
|---|---|
| 99% | ~7.2 hours |
| 99.5% | ~3.6 hours |
| 99.9% | ~43 min |
| 99.95% | ~21.6 min |
| 99.99% | ~4.3 min |

### Error budget policy
- Budget left -> ship features faster.
- Budget used up -> freeze risky releases, focus on reliability.

### Burn rate
Burn rate 1 = budget lasts exactly the whole window. Burn rate 14.4 = budget gone in ~2 days for a 30-day window... and 2% of budget burnt in 1 hour.

Standard multi-window, multi-burn-rate alerts (30-day SLO):
| Action | Burn rate | Long window | Short window | Meaning |
|---|---|---|---|---|
| **Page** | 14.4 | 1h | 5m | 2% of budget gone in 1 hour |
| **Page** | 6 | 6h | 30m | 5% gone in 6 hours |
| **Ticket** | 1 | 3d | 6h | 10% gone in 3 days |

Why two windows? Long window = real problem. Short window = still happening (alert clears quickly after the fix).

```promql
# 99.9% SLO -> error budget 0.001. Page if burning 14.4x
(
  sum(rate(http_requests_total{status=~"5.."}[1h])) / sum(rate(http_requests_total[1h])) > (14.4 * 0.001)
)
and
(
  sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m])) > (14.4 * 0.001)
)
```

---

## 3. Prometheus

### 3.1 What it is
Open-source metrics collector + time-series DB + alert rule engine. **Pull model:** it scrapes `/metrics` from targets at `scrape_interval`.

### 3.2 Architecture
```
Targets (/metrics)                Prometheus                      Alertmanager
 - your app (client lib)  <-scrape-  - TSDB (local disk)   -alerts->  - group / dedupe / inhibit / silence / route
 - node_exporter                     - PromQL                              |
 - cAdvisor / kubelet                - rules (alert + recording)           v
 - kube-state-metrics                - service discovery             Teams / Slack / PagerDuty / Email
 - blackbox_exporter                        |
Short batch jobs --push--> Pushgateway      v
                                          Grafana (dashboards)
```

### 3.3 Components and default ports
| Component | Purpose | Port |
|---|---|---|
| Prometheus | Collect + store + query | 9090 |
| Alertmanager | Alert handling | 9093 |
| node_exporter | Linux host metrics | 9100 |
| Pushgateway | Short-lived job metrics | 9091 |
| blackbox_exporter | HTTP/TCP/ICMP/DNS probes, SSL expiry | 9115 |
| cAdvisor | Container metrics | 8080 |
| kube-state-metrics | K8s object state | 8080 |
| Grafana | Dashboards | 3000 |
| Loki | Logs | 3100 |
| OTLP gRPC / HTTP | OpenTelemetry | 4317 / 4318 |

### 3.4 Metric types
| Type | Behaviour | Example |
|---|---|---|
| Counter | Only increases (resets on restart) | `http_requests_total` |
| Gauge | Up and down | memory used, queue size |
| Histogram | Buckets; aggregatable; quantiles computed in PromQL | request duration |
| Summary | Quantiles computed in client; not aggregatable | request duration |

### 3.5 PromQL you must know
```promql
# Request rate
sum(rate(http_requests_total[5m])) by (service)

# Error %
100 * sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))

# p99 latency
histogram_quantile(0.99, sum by (le, service) (rate(http_request_duration_seconds_bucket[5m])))

# Node CPU %
100 - (avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Memory available %
100 * node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes

# Disk will be full in 4h?
predict_linear(node_filesystem_avail_bytes{fstype!="tmpfs"}[1h], 4*3600) < 0

# Pod restarts
increase(kube_pod_container_status_restarts_total[15m]) > 3

# Container memory near limit
container_memory_working_set_bytes / container_spec_memory_limit_bytes > 0.9

# CPU throttling
rate(container_cpu_cfs_throttled_periods_total[5m]) / rate(container_cpu_cfs_periods_total[5m]) > 0.25

# Target down
up == 0

# Top 10 metric names by series count (cardinality hunt)
topk(10, count by (__name__)({__name__=~".+"}))
```

### 3.6 rate vs irate vs increase
- `rate()` = smooth per-second average. Best for alerts.
- `irate()` = last two points, spiky. For fast zoomed graphs.
- `increase()` = total growth in window.
- Range window should be **at least 4x scrape interval**.

### 3.7 Config
```yaml
global:
  scrape_interval: 30s        # default is 1m
  evaluation_interval: 30s
rule_files: ["rules/*.yml"]
alerting:
  alertmanagers:
    - static_configs: [{targets: ["alertmanager:9093"]}]
scrape_configs:
  - job_name: node
    static_configs: [{targets: ["node-exporter:9100"]}]
```
Useful flags: `--storage.tsdb.retention.time=15d` (default 15d), `--storage.tsdb.retention.size`, `--web.enable-lifecycle`.

### 3.8 Service discovery
Kubernetes SD (pod, service, endpoints, node), EC2, Azure, GCE, Consul, DNS, file_sd. In Kubernetes use **Prometheus Operator** (`kube-prometheus-stack`) with `ServiceMonitor`, `PodMonitor`, `PrometheusRule` CRDs.

### 3.9 Recording rules
Pre-compute heavy queries into a new metric (faster dashboards and alerts).
```yaml
- record: service:http_requests:rate5m
  expr: sum by (service) (rate(http_requests_total[5m]))
```

### 3.10 Scaling and HA
Prometheus local TSDB is single-node. Options: two identical replicas (HA, dedupe downstream), **Thanos / Mimir / VictoriaMetrics / Cortex** for long-term and global view, **remote_write** to managed services (Amazon Managed Prometheus, Azure Managed Prometheus, Google Managed Prometheus), federation, sharding.

### 3.11 Common problems
| Problem | Cause | Fix |
|---|---|---|
| High memory | High cardinality | Drop labels/metrics via `metric_relabel_configs` |
| Target DOWN | Network, port, auth, TLS | `/targets` page, security groups, ServiceMonitor selectors |
| Gaps in graphs | Scrape timeout, restarts | Check `up`, raise `scrape_timeout` |
| Disk full | Retention too long | Size-based retention, remote_write |
| Slow dashboards | Expensive queries | Recording rules |
| Negative/odd counters | Missing `rate()` | Use `rate()` / `increase()` |

**Pushgateway:** only for short batch jobs. Not for normal services (stale data, single point of failure).

---

## 4. Grafana

Visualization + alerting UI. It **stores no metrics**; it queries data sources (Prometheus, Loki, Tempo, CloudWatch, Azure Monitor, GCP, New Relic, SQL, Elasticsearch).

**Key features:** data sources, dashboards, panels, **variables** (`$namespace`, `$pod`), **annotations** (deploy markers), **Explore** (ad-hoc, jump logs <-> metrics), unified **alerting** (rules, contact points, notification policies, mute timings), folders + RBAC, SSO (OAuth/LDAP/SAML), **provisioning as code** (YAML/JSON in Git, Terraform provider, K8s ConfigMaps via sidecar).

**Grafana Cloud** = hosted Grafana + Mimir + Loki + Tempo. **Self-hosted** = you run and scale everything.

### Good dashboard design
1. Top row: availability, SLO status, golden signals.
2. Then per-service, then per-pod/node, then dependencies (DB, Redis, queues).
3. Use variables (env, cluster, namespace, service).
4. Show units and thresholds, add deploy annotations, link to runbooks and logs.
5. One dashboard = one question ("Is checkout healthy?"). Avoid 50-panel walls.

### Prometheus alerting vs Grafana alerting
| | Prometheus rules + Alertmanager | Grafana alerting |
|---|---|---|
| Defined in | YAML (Git-friendly) | Grafana UI or provisioning |
| Data | Prometheus | Any data source (Loki, CloudWatch...) |
| Best for | Core infra, large scale, GitOps | Multi-source, team self-service |

Tip: Node Exporter Full dashboard ID **1860** (import by ID).

---

## 5. Logging: Loki, Alloy, Promtail

### 5.1 Loki
"Prometheus for logs." Indexes **only labels**, not full text. Log chunks live in cheap object storage (S3, GCS, Azure Blob, MinIO). Keep labels **low cardinality** (`app`, `namespace`, `env`). Never use `user_id` / `request_id` as labels.

Modes: monolithic (small), simple scalable, microservices (distributor, ingester, querier, query-frontend, compactor). Retention is handled by the compactor.

### 5.2 Promtail vs Grafana Alloy
**Promtail** (agent that tails files and pushes to Loki) is **deprecated and reached end of life in March 2026**. **Grafana Alloy** is the successor: one collector for logs, metrics and traces, with OpenTelemetry support. Be ready to say: *"My earlier setup used Promtail; for new work I use Alloy, and migration is mostly converting pipeline stages to Alloy components."* Other collectors: Fluent Bit, Vector, OTel Collector.

### 5.3 Architecture
```
Pods / VMs -> Grafana Alloy (DaemonSet) -> [parse, filter, drop, redact] -> Loki -> Grafana
```

### 5.4 Alloy example (illustrative: discover pods, drop health checks, push to Loki)
```alloy
discovery.kubernetes "pods" { role = "pod" }

discovery.relabel "pods" {
  targets = discovery.kubernetes.pods.targets
  rule { source_labels = ["__meta_kubernetes_namespace"]       target_label = "namespace" }
  rule { source_labels = ["__meta_kubernetes_pod_label_app"]   target_label = "app" }
}

loki.source.kubernetes "pods" {
  targets    = discovery.relabel.pods.output
  forward_to = [loki.process.filter.receiver]
}

loki.process "filter" {
  stage.drop { expression = ".*(GET /health|healthcheck).*" }   // drop noisy lines
  forward_to = [loki.write.default.receiver]
}

loki.write "default" {
  endpoint { url = "http://loki:3100/loki/api/v1/push" }
}
```
(Old Promtail equivalent: `pipeline_stages: - drop: {expression: ".*healthcheck.*"}`.)

### 5.5 LogQL
```logql
{namespace="production"} |= "ERROR"                          # contains
{app="backend"} != "healthcheck"                             # exclude
{app="backend"} | json | status >= 500                       # parse JSON then filter
count_over_time({namespace="production"} |= "ERROR" [5m])    # logs -> numbers
sum by (pod) (rate({app="backend"} |= "error" [5m]))
```

### 5.6 Structured logs
Use JSON: `timestamp, level, service, trace_id, message`. Benefits: easy filter, consistent fields, **trace correlation** (click from trace to logs). Log to **stdout** in containers, never log secrets/PII.

### 5.7 Loki vs ELK
| | Loki | ELK / EFK |
|---|---|---|
| Index | Labels only | Full text |
| Cost | Low | High (RAM, disk) |
| Search | Fast by label, slower grep | Very fast full-text |
| Fit | K8s + Grafana teams | Heavy analytics, SIEM |

---

## 6. APM: New Relic and Sentry

### 6.1 APM basics
Application Performance Monitoring looks **inside the app**: response time per endpoint, throughput, error rate, DB query time, external calls, slow transactions, traces. Related: **RUM** (browser), **Synthetics** (scripted probes), **Infra** (hosts/containers).

### 6.2 New Relic
- **Agents:** language agent in the app + infrastructure agent on the host. K8s: `nri-bundle` Helm chart.
- **Env vars:** `NEW_RELIC_LICENSE_KEY`, `NEW_RELIC_APP_NAME`. Keep the key in a secret, never in Git.
- **Terms:** Apdex (satisfied <= T, tolerating <= 4T, frustrated > 4T), transactions, throughput, error rate, distributed tracing, service map, deployment markers.
- **NRQL:**
```sql
SELECT average(duration), percentile(duration, 95) FROM Transaction
WHERE appName = 'production-backend' SINCE 1 hour ago TIMESERIES

SELECT percentage(count(*), WHERE error IS true) FROM Transaction
WHERE appName = 'production-backend' SINCE 30 minutes ago
```
- **Node.js quick setup:** `npm install newrelic` -> config `app_name` + `license_key` from env -> `node -r newrelic server.js`.
- **Alerting:** Alert policy -> conditions (static, baseline, anomaly) -> workflows -> destinations (Teams, Slack, PagerDuty, email). Send **deployment success/failure** notifications from CI to Teams.
- **Setup steps:** account -> license key -> infra agent -> APM agent -> app name -> deploy -> verify data -> dashboards -> alerts.

### 6.3 Sentry
**Error tracking first**, plus performance tracing, session replay, cron monitoring.
- **Terms:** DSN, issue (grouped events by fingerprint), release, environment, source maps, breadcrumbs, `tracesSampleRate`, alert rules, ownership.
- **Setup:** create project -> DSN -> install SDK -> `Sentry.init({dsn, environment, release, tracesSampleRate})` -> upload source maps and create release in CI (`sentry-cli`) -> alert rules (new issue, regression, spike) -> Slack/Jira integration.
- **Value:** "This error started in release 1.4.2, in this line, affecting N users."

### 6.4 Which tool answers what
| Tool | Focus | Question it answers |
|---|---|---|
| Prometheus | Metrics | "Is latency/error rate high?" |
| Grafana | Dashboards | "Show me everything in one place" |
| Loki | Logs | "What did the app print?" |
| New Relic | Full-stack APM + infra | "Which endpoint / query / host is slow?" |
| Sentry | Errors + releases | "Which exception, which release?" |

**Why APM if you have Prometheus?** Metrics show *that* it is slow; APM shows *where* (endpoint, SQL query, downstream call) and links the exact trace.

---

## 7. OpenTelemetry and tracing

**OpenTelemetry (OTel):** vendor-neutral standard (APIs, SDKs, Collector, OTLP protocol) for metrics, logs, traces. Instrument once, export to anything (Prometheus, Tempo, Jaeger, New Relic, Sentry).

```
App + OTel SDK -> OTel Collector (receivers -> processors -> exporters) -> Prometheus / Tempo / Jaeger / New Relic
```
Collector parts: **receiver** (OTLP, Prometheus), **processor** (batch, memory_limiter, attributes, sampling), **exporter**, **connector**, **extension**. Deploy as agent (DaemonSet/sidecar) and/or gateway.

**Tracing words:** trace, span, trace ID, span ID, **context propagation** (W3C `traceparent` header carries IDs between services), baggage.
**Sampling:** head (decide at start, cheap) vs **tail** (decide after trace ends; keep errors and slow traces).
**Correlation:** put `trace_id` in logs; use **exemplars** to jump from a metric spike to a sample trace.

---

## 8. Alerting and Alertmanager

### 8.1 Flow
```
Metrics -> Prometheus alert rules (for: 5m) -> Alertmanager -> route by labels -> Teams / Slack / PagerDuty / Email
```

### 8.2 Alert rule
```yaml
groups:
- name: app-alerts
  rules:
  - alert: HighErrorRate
    expr: sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m])) > 0.05
    for: 5m
    labels: {severity: critical, team: backend}
    annotations:
      summary: "5xx above 5% for 5m on {{ $labels.service }}"
      runbook_url: "https://wiki/runbooks/high-5xx"
```

### 8.3 Alertmanager responsibilities
Grouping, deduplication, inhibition, silencing, routing, notification delivery.

### 8.4 Production-style config
```yaml
route:
  receiver: teams-default
  group_by: [alertname, cluster, namespace]
  group_wait: 30s          # wait before first notification (collect related alerts)
  group_interval: 5m       # wait before sending updates to a group
  repeat_interval: 4h      # reminder if still firing
  routes:
    - matchers: [severity="critical"]
      receiver: pagerduty
      repeat_interval: 1h
    - matchers: [alertname="Watchdog"]       # always-firing heartbeat from kube-prometheus-stack
      receiver: "null"

receivers:
  - name: "null"
  - name: teams-default
    msteamsv2_configs:                       # Teams Workflows webhook (check your Alertmanager version)
      - webhook_url_file: /etc/alertmanager/secrets/teams-webhook
  - name: pagerduty
    pagerduty_configs:
      - routing_key_file: /etc/alertmanager/secrets/pd-key
```
Note: Microsoft is retiring old Office 365 connector webhooks for Teams; newer setups use Workflows webhooks. Check the Alertmanager docs for the receiver supported by your version.

**Dead man's switch:** an always-firing `Watchdog` alert sent to an external service; if it stops arriving, your monitoring itself is broken. Strong senior-level point.

### 8.5 Severity
| Severity | Meaning | Action |
|---|---|---|
| Critical | User impact now | Page immediately |
| Warning | Likely problem soon | Ticket / working hours |
| Info | FYI | Dashboard only |

### 8.6 Test alerts
Fire a test alert (`amtool alert add ...` or a rule `vector(1)`), verify **firing and resolved** messages, check grouping and routing.

---

## 9. Noise reduction

> **Most-asked SRE topic.** Goal is **not** to collect less blindly. Goal: keep useful signal, remove noise.

### 9.1 What is noise? What is alert fatigue?
Noise = data or alerts with no operational value (duplicates, flapping alerts, health-check logs, debug spam, alerts during planned maintenance, useless labels).
**Alert fatigue:** engineers get so many notifications that they start ignoring them, and the real incident is missed.
Example: 200 alerts/hour, all from one database outage (100 CPU, 50 restarts, 30 health checks, 20 app errors). The one root cause is buried.

### 9.2 The "I get 300 alerts a day, what do you do?" playbook (say this)
1. **Measure:** export alert history, count by alert name. Usually 10 alerts create ~80% of noise.
2. **Classify each alert:** *Is it actionable? Is it urgent?* -> **Page**, **Ticket**, **Dashboard only**, or **Delete**.
3. **Fix the cheap wins:** raise sensible thresholds, add `for:`, remove duplicates, fix flapping.
4. **Group + dedupe + inhibit** in Alertmanager; route by severity and team.
5. **Replace cause alerts with symptom / SLO burn-rate alerts.**
6. **Automate** recurring manual fixes (toil) or auto-remediate.
7. **Governance:** every alert has an owner and runbook; alerts as code in Git with PR review; monthly alert review.
8. **Measure again.**

**Alert quality KPIs:** % of alerts that were actionable, pages per on-call shift (Google SRE suggests aiming for about 2 incidents or fewer per shift), time to acknowledge, number of flapping alerts, top 10 noisiest alerts.

### 9.3 Alert noise: methods
| # | Method | How |
|---|---|---|
| 1 | Sensible thresholds | Base on real workload and SLOs, not guesses. `cpu > 85` for 5m, not `> 50` |
| 2 | `for:` duration | Condition must hold for N minutes. Stops spikes and **flapping** |
| 3 | Grouping | 10 pod alerts from one DB outage -> 1 notification (`group_by`, `group_wait`...) |
| 4 | Deduplication | 3 Prometheus replicas send the same alert -> Alertmanager sends one |
| 5 | Inhibition | Higher-level alert suppresses dependent ones |
| 6 | Silences / mute timings | Planned maintenance. Silence only expected alerts, never everything |
| 7 | Symptom-based alerts | Alert on error rate/latency, not every CPU blip |
| 8 | SLO burn-rate alerts | Page only when user-facing budget burns fast |
| 9 | Severity routing | Critical -> page, warning -> ticket/Teams |
| 10 | Runbook + owner | Every alert tells what to do and who owns it |
| 11 | Hysteresis | Different trigger and recovery thresholds to avoid flip-flopping |
| 12 | Delete useless alerts | If nobody acts on it, remove it |

**Inhibition examples**
```yaml
inhibit_rules:
  # (a) Same alert at critical suppresses its own warning
  - source_matchers: [severity="critical"]
    target_matchers: [severity="warning"]
    equal: [alertname, cluster, namespace]

  # (b) Database down suppresses dependent service alerts
  - source_matchers: [alertname="DatabaseDown"]
    target_matchers: [service=~"backend|auth|payment"]
    equal: [cluster, environment]
```
Define `equal` labels carefully so unrelated alerts are not suppressed.

**Grouping vs dedupe vs inhibition (interview favourite):**
- **Grouping:** combine *related different* alerts into one message.
- **Deduplication:** drop *identical* alerts coming from multiple sources.
- **Inhibition:** hide *symptom* alerts when the *cause* alert is firing.
- **Silence:** manually mute for a time window.

**Deployment noise:** use deploy-aware mute timings or a short `for:`; keep user-impact alerts (error rate) active so a bad deploy still pages.

### 9.4 Log noise
**Log noise examples:** repeated "health check OK", `DEBUG` in prod, duplicate lines, retries printed 1000 times.
**Why reduce:** lower storage cost, lower ingestion, faster queries, easier debugging, better signal-to-noise.

| # | Method | Notes |
|---|---|---|
| 1 | Proper log levels | DEBUG (dev), INFO (normal events), WARN (recoverable), ERROR (failed op), FATAL (can't continue) |
| 2 | **Filter at collection layer** | Drop health checks in Alloy/Fluent Bit *before* Loki. LogQL filters only hide, they don't save storage |
| 3 | Sampling | Keep a sample/count of repetitive INFO. Never sample errors, security, audit logs |
| 4 | Structured JSON logs | Easy filters, trace correlation |
| 5 | Low-cardinality Loki labels | `app`, `namespace`, `env` only |
| 6 | Retention | Debug 1-3d, INFO 7-14d, ERROR 30d, audit per compliance (examples, not rules) |
| 7 | Rotation | `logrotate`; Docker `--log-opt max-size=10m --log-opt max-file=3` |
| 8 | Redact secrets/PII | Before shipping logs |
| 9 | Monitor ingestion | Watch bytes/day per app, dropped logs, 429 rate-limit errors |

**Never drop:** security/audit logs, auth failures, real errors, compliance-required records.
Should we drop all INFO logs? **No.** INFO often holds business and operational events. Filter selectively.

logrotate example:
```
/var/log/application/*.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
}
```

### 9.5 Metrics noise and cost
- **Drop unneeded metrics:**
```yaml
metric_relabel_configs:
  - source_labels: [__name__]
    regex: "unnecessary_metric_total"
    action: drop
```
- `relabel_configs` = change **targets** during discovery. `metric_relabel_configs` = change/drop **scraped metrics**. `write_relabel_configs` = filter **before remote_write**.
- **Remove high-cardinality labels** (user_id, request_id, full URLs).
- **Recording rules** for heavy queries.
- **Right-size scrape intervals** (30s-60s is typical; not 1s without a reason).
- **Track:** active series, ingestion rate, storage, query time.

### 9.6 Trace noise and cost
- **Sample** (head 5-10%) and use **tail sampling** to keep errors and slow traces.
- Drop health-check spans.
- Keep enough context so all spans of a kept trace stay together.

### 9.7 Cost / observability budget
Track metrics series, log GB/day, trace volume, retention. Principle: **optimize telemetry without losing what you need to detect, investigate, and audit incidents.** Test after every filter that important errors and security events still appear.

### 9.8 Noise reduction checklist
- [ ] Duplicate alert rules removed
- [ ] Thresholds based on real behaviour, `for:` added
- [ ] Group, dedupe, inhibit, silence configured
- [ ] Severity routing + runbook links + owners
- [ ] Symptom / SLO alerts replace cause alerts
- [ ] Health-check logs filtered at collection layer
- [ ] Structured logs, low-cardinality labels
- [ ] Retention + rotation set
- [ ] High-cardinality metrics dropped
- [ ] Trace sampling set
- [ ] Ingestion and cost dashboards exist
- [ ] Monthly alert review scheduled

---

## 10. Parameters per platform

### 10.1 Kubernetes (EKS / AKS / GKE)
**Components:** `metrics-server` (kubectl top + HPA), `kube-state-metrics`, `node_exporter`, cAdvisor (in kubelet), Prometheus, Grafana, Loki + Alloy.

| Layer | Watch | Metric | Alert idea |
|---|---|---|---|
| Pod | Restarts / CrashLoop | `kube_pod_container_status_restarts_total` | > 3 in 15m |
| Pod | OOMKilled (exit 137) | `kube_pod_container_status_last_terminated_reason{reason="OOMKilled"}` | any |
| Pod | Pending | `kube_pod_status_phase{phase="Pending"}` | > 5m |
| Pod | Not ready | `kube_pod_status_ready` | any in prod |
| Pod | Memory vs limit | `container_memory_working_set_bytes` | > 90% |
| Pod | CPU throttling | `container_cpu_cfs_throttled_periods_total` | > 25% |
| Deployment | Unavailable replicas | `kube_deployment_status_replicas_unavailable` | > 0 for 10m |
| HPA | At max replicas | `kube_horizontalpodautoscaler_status_current_replicas` vs max | at max 15m |
| Node | NotReady, Memory/Disk/PID pressure | `kube_node_status_condition` | any |
| Node | CPU, memory, disk, inodes, network | `node_*` | > 85% |
| Storage | PVC nearly full | `kubelet_volume_stats_available_bytes` | < 15% |
| Control plane | API latency/errors | `apiserver_request_duration_seconds` | p99 high |
| Control plane | etcd fsync | `etcd_disk_wal_fsync_duration_seconds` | > 10 ms bad |
| Scheduler | Pending queue | `scheduler_pending_pods` | growing |
| DNS | CoreDNS failures | `coredns_dns_responses_total{rcode="SERVFAIL"}` | spike |
| Ingress | 5xx, latency | ingress-nginx metrics | 5xx > 1% |
| Certs | Expiry | `certmanager_certificate_expiration_timestamp_seconds` | < 14 days |

**Reliability settings that matter**
- `requests` (scheduling guarantee) vs `limits` (hard cap). Memory over limit -> **OOMKilled**; CPU over limit -> **throttled**.
- QoS: **Guaranteed** (requests = limits), **Burstable**, **BestEffort** (evicted first).
- Probes: `startupProbe` (slow starters), `readinessProbe` (traffic), `livenessProbe` (restart). Bad liveness = restart storms.
- `PodDisruptionBudget`, `topologySpreadConstraints`, `podAntiAffinity` for HA.
- **HPA** (CPU/memory), **VPA** (right-size), **KEDA** (event-driven: SQS, Kafka lag, Prometheus query, cron; can scale to zero), **Cluster Autoscaler / Karpenter** (nodes).
- **Falco:** runtime security via syscalls/eBPF (shell in container, writes to /etc). Send alerts with Falcosidekick to Slack/Teams/Loki.
- Events: `kubectl get events --sort-by=.lastTimestamp` (export events to logs).

**Managed notes:** EKS: enable control plane logs (api, audit, authenticator, controllerManager, scheduler), CloudWatch Observability add-on or AMP. AKS: Container Insights + Managed Prometheus/Grafana. GKE: built-in monitoring + Managed Prometheus (`PodMonitoring`).

### 10.2 AWS ECS (Fargate / EC2)
Enable **Container Insights** on the cluster.

| What | Metric | Notes |
|---|---|---|
| CPU / memory | `CPUUtilization`, `MemoryUtilization` | % of reserved; memory near 100% = OOM kill |
| Tasks | `RunningTaskCount`, `DesiredTaskCount`, `PendingTaskCount` | Running < Desired = problem |
| Stops | Task `stoppedReason` | "Essential container exited", "OutOfMemoryError: Container killed" |
| Network/storage | `NetworkRxBytes`, `NetworkTxBytes`, `EphemeralStorageUtilized` | Fargate default ephemeral 20 GB |
| ALB | `HTTPCode_Target_5XX_Count`, `TargetResponseTime`, `HealthyHostCount`, `UnHealthyHostCount`, `RequestCount` | Best user-facing signals |
| Deployments | Circuit breaker, rollback events | Stops bad deploys |
| Autoscaling | Target tracking on CPU, memory, `ALBRequestCountPerTarget` | Set min/max/cooldown |

**Task definition parameters**
- Task `cpu` + `memory` (Fargate has fixed valid combinations).
- Container `memory` (hard limit -> kill) vs `memoryReservation` (soft).
- Container `healthCheck` (command, interval, timeout, retries, `startPeriod`).
- Service **health check grace period** (don't kill slow starters), ALB target group health check path/thresholds, **deregistration delay** (connection draining).
- `logConfiguration`: `awslogs` (CloudWatch) or **FireLens** (Fluent Bit -> Loki/others).
- `essential`, `stopTimeout`, `ulimits`, secrets from Secrets Manager / SSM.
- Zero-downtime: `minimumHealthyPercent`, `maximumPercent`, deployment circuit breaker.
- Prometheus on ECS: ECS service discovery / ADOT sidecar -> AMP. CloudWatch is the easy default.

### 10.3 Docker container on a VM (EC2 / Azure VM / GCE)
**VM level (USE method)**
| Resource | Utilization | Saturation | Errors |
|---|---|---|---|
| CPU | `node_cpu_seconds_total` | load average / cores, run queue | - |
| Memory | `node_memory_MemAvailable_bytes` | swap in/out, major page faults | `node_vmstat_oom_kill` |
| Disk | `node_filesystem_avail_bytes`, **inodes** | `node_disk_io_time_weighted_seconds_total` | disk errors in `dmesg` |
| Network | `node_network_*_bytes_total` | drops | `node_network_*_errs_total` |
| Other | file descriptors, clock skew, reboots | | |

**Cloud VM gotcha:** EC2 default metrics have **no memory and no disk-space** (install CloudWatch Agent). Azure VM needs Azure Monitor Agent. GCE needs **Ops Agent**.

**Container level** (cAdvisor / `docker stats`): CPU %, memory vs limit, network and block I/O, PIDs, restart count, OOMKilled flag.
Run with limits: `--memory=512m --cpus=1 --restart=unless-stopped --health-cmd ... --log-opt max-size=10m --log-opt max-file=3`.

**OOM story (for interviews):** without limits one container can eat host memory and the kernel OOM-killer may kill a random process. With limits only that container dies and others survive. Swap gives a short buffer but heavy swapping = thrashing. Evidence: `docker inspect -f '{{.State.OOMKilled}}'`, `dmesg -T | grep -i oom`, memory graph climbing to the limit.

**NGINX in front:** `stub_status` + `nginx-prometheus-exporter` (9113), log `$request_time $upstream_response_time $status`. Watch active connections, 4xx/5xx, upstream latency, 429 (rate-limit), cert expiry.

### 10.4 On-premises
| Area | What to do |
|---|---|
| Servers | `node_exporter` on all hosts (systemd, deploy via Ansible) |
| Hardware | `ipmi_exporter`/Redfish (fans, temp, PSU), `smartctl_exporter` (disk SMART), RAID metrics |
| Network devices | `snmp_exporter` (interface traffic, errors, CPU), ping with blackbox |
| Virtualization | vSphere/Hyper-V/Proxmox exporters, CPU ready time, datastore latency |
| Endpoints | `blackbox_exporter` (HTTP, TCP, ICMP, DNS, SSL expiry) |
| Time | NTP/chrony offset (bad time breaks logs, certs, auth) |
| Logs | Alloy/Fluent Bit -> Loki (MinIO/NFS storage) or central rsyslog |
| Storage planning | disk ~= retention seconds x samples/sec x ~1-2 bytes/sample |
| HA | 2 Prometheus replicas, clustered Alertmanagers (`--cluster.peer`), Thanos/Mimir for long term |
| Security | Firewall only needed ports, TLS + auth via reverse proxy, Grafana SSO (LDAP/AD) |
| Alert path | Alertmanager -> SMTP, Teams/Slack, PagerDuty/Opsgenie, SMS |
| Backup | Dashboards + rules in Git, Grafana DB backup, TSDB snapshots |
| Hybrid | `remote_write` to Grafana Cloud / AMP for a single pane |

### 10.5 What to check first, by system
| System | First five |
|---|---|
| Web service | request rate, error %, p95/p99 latency, saturation, dependency health |
| Database | connections, slow queries, replication lag, CPU/IOPS, disk free, locks, cache hit |
| Queue (SQS/Kafka) | depth / consumer lag, oldest message age, DLQ count, consumer errors |
| Cache (Redis) | hit ratio, memory, evictions, clients, latency |
| Load balancer | 5xx (LB vs target), target latency, healthy hosts, connection errors |
| Batch / cron | last success time, duration, failures (Pushgateway or Sentry crons) |
| MongoDB Atlas | connections, opcounters, replication lag, slow queries, cache usage |

---

## 11. Setup steps

### 11.1 Kubernetes (any cloud): standard stack
```bash
# Metrics + alerts + dashboards
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace \
  --set prometheus.prometheusSpec.retention=15d

# Logs: Loki + Alloy
helm repo add grafana https://grafana.github.io/helm-charts
helm install loki grafana/loki -n monitoring            # use S3/GCS/Blob storage in prod
helm install alloy grafana/alloy -n monitoring          # DaemonSet; supply your pipeline config

# Access Grafana
kubectl port-forward svc/monitoring-grafana 3000:80 -n monitoring
```
Then: add Loki data source -> expose `/metrics` in app (Python `prometheus-client`, Node `prom-client`, Java Micrometer) -> create `ServiceMonitor` -> add `PrometheusRule` alerts -> configure Alertmanager receivers -> import dashboards -> connect Sentry/New Relic -> test firing and resolved alerts.

### 11.2 AWS
- **EKS:** control plane logs on -> CloudWatch Observability add-on **or** AMP + Managed Grafana -> kube-prometheus-stack with `remote_write` to AMP (IRSA role) -> alarms -> SNS -> Slack/Chatbot.
- **ECS Fargate:** Container Insights on -> `awslogs` (needs task execution role) -> alarms: ALB 5xx, `TargetResponseTime`, `UnHealthyHostCount`, CPU/memory, `RunningTaskCount < Desired` -> SNS -> email/Slack -> optional ADOT -> AMP/AMG or FireLens -> Loki -> circuit breaker on.
- **EC2 + Docker:** CloudWatch Agent via SSM (memory + disk) **or** node_exporter + cAdvisor + Prometheus -> Docker log driver `awslogs` or Alloy -> alarms on `StatusCheckFailed`, CPU, memory, disk -> ALB health checks.
- Also: CloudTrail, VPC Flow Logs, GuardDuty, AWS Config, Budgets for cost alerts.

### 11.3 Azure
1. Create **Log Analytics workspace**.
2. **AKS:** Container Insights + **Azure Managed Prometheus** + **Azure Managed Grafana**.
3. **VMs:** Azure Monitor Agent + Data Collection Rule.
4. **Apps:** Application Insights (connection string / auto-instrumentation).
5. **Diagnostic settings** on resources (Key Vault, SQL, Storage) -> Log Analytics.
6. **Alert rules** (metric, KQL log, activity log) -> **Action Groups** (email, SMS, Teams webhook, Logic App, ITSM).
7. Workbooks, Service Health alerts, Advisor.

### 11.4 GCP
1. **GKE:** monitoring/logging on by default; add Managed Service for Prometheus (`PodMonitoring`).
2. **Compute Engine:** install **Ops Agent** (memory/disk + logs).
3. **Cloud Run / Functions:** automatic metrics/logs; Cloud Trace.
4. **Uptime checks** + **alerting policies** -> notification channels (email, Slack, PagerDuty, webhook, Pub/Sub).
5. Dashboards in Cloud Monitoring or Grafana with the Google Cloud Monitoring data source.
6. Cloud Audit Logs; log sinks to BigQuery/GCS for retention.

### 11.5 On-prem
1. Monitoring host (e.g., 4 vCPU / 16 GB / SSD for a few hundred targets).
2. `node_exporter` everywhere (Ansible).
3. Prometheus + Alertmanager + blackbox + snmp exporters, `file_sd` targets.
4. Grafana + Node Exporter Full (1860).
5. Loki (MinIO) + Alloy on servers.
6. Alert rules: host down, disk, CPU, memory, cert expiry -> Teams/Slack/email.
7. Secure (firewall, TLS, SSO), back up configs in Git.
8. Add HA and long-term storage as scale grows.

### 11.6 "Set up monitoring from scratch" (generic answer)
1. Understand architecture, users, critical paths and dependencies.
2. Define **SLIs/SLOs**.
3. **Instrument:** metrics endpoint, structured logs, tracing (OTel).
4. **Collect:** Prometheus/agents, Alloy, APM agent.
5. **Visualize:** golden-signal dashboards in Grafana.
6. **Alert:** actionable, symptom/SLO-based, with runbooks and owners.
7. **Notify:** Teams/PagerDuty with severity routing, escalation policy.
8. **Reduce noise:** thresholds, `for:`, group, dedupe, inhibit, log and metric filtering.
9. **Test:** game days, fire test alerts, verify recovery.
10. **Improve:** postmortems, alert review, cost review.

---

## 12. Cloud monitoring services

| Cloud | Metrics | Logs | Traces | K8s / containers | Alerting | Managed Prom / Grafana |
|---|---|---|---|---|---|---|
| AWS | CloudWatch Metrics | CloudWatch Logs + Logs Insights | X-Ray / ADOT | Container Insights, Observability add-on | CloudWatch Alarms -> SNS | AMP + Managed Grafana |
| Azure | Azure Monitor Metrics | Log Analytics (KQL) | Application Insights | Container Insights | Alert rules -> Action Groups | Azure Managed Prometheus + Grafana |
| GCP | Cloud Monitoring | Cloud Logging | Cloud Trace | GKE built-in | Alerting policies -> channels | Managed Service for Prometheus |

**Audit trails:** CloudTrail (AWS), Activity Log (Azure), Cloud Audit Logs (GCP).

```kusto
// KQL
ContainerLog | where LogEntry contains "error" | summarize count() by bin(TimeGenerated, 5m)
```
```
# CloudWatch Logs Insights
fields @timestamp, @message | filter @message like /ERROR/ | stats count() by bin(5m)
```

---

## 13. Differences table

| Topic | A | B |
|---|---|---|
| Monitoring vs Observability | Watch known failures | Explore unknown failures with rich data |
| Push vs Pull | Push: app sends (CloudWatch agent, StatsD, New Relic) | Pull: server scrapes (Prometheus). Pull makes dead targets obvious |
| Prometheus vs CloudWatch | Open source, PromQL, K8s-native, you operate it | AWS-managed, deep AWS integration, pay per metric |
| Prometheus vs New Relic | Self-hosted metrics, free | SaaS APM + infra + logs, pay for ingest |
| Loki vs ELK | Label index, cheap | Full-text index, heavy |
| Promtail vs Alloy | Logs only, end-of-life | Logs + metrics + traces, OTel-ready |
| Grafana vs Kibana | Many data sources, metrics-first | Elasticsearch-only, log-first |
| Sentry vs New Relic | Errors + releases | Full-stack APM + infra |
| APM vs RUM vs Synthetic | Server-side code performance | Real user browser experience | Scripted probe from outside |
| Counter vs Gauge | Only increases | Up and down |
| Histogram vs Summary | Aggregatable | Client-side quantiles |
| rate vs irate | Smooth average | Instant, spiky |
| Grouping vs Dedupe vs Inhibition | Combine related | Drop identical | Hide symptoms when cause fires |
| Silence vs Inhibition | Manual, time-bound | Automatic, rule-based |
| Alert vs Page vs Ticket | Any notification | Wakes a human now | Fix in working hours |
| Symptom vs Cause alert | Error rate high | CPU 90% |
| Head vs Tail sampling | Decide at trace start | Decide after trace ends |
| Liveness vs Readiness vs Startup | Restart if dead | Out of traffic if not ready | Protect slow starters |
| Requests vs Limits | Scheduling guarantee | Hard cap |
| OOMKilled vs Throttling | Memory over limit: killed | CPU over limit: slowed |
| HPA vs VPA vs KEDA vs CA | Pods by CPU/mem | Resize pods | Event-driven, scale to zero | Add/remove nodes |
| ECS vs EKS | AWS-native, simpler | Kubernetes, more control/ecosystem |
| Fargate vs EC2 | No servers to manage | You manage nodes, cheaper at scale |
| Black-box vs White-box | Outside view | Inside view |
| Blue/green vs Canary vs Rolling | Two environments, switch | Small % traffic first | Gradual replacement |
| Thanos vs Mimir vs VictoriaMetrics | Sidecar + object store | Scalable multi-tenant | Simple, fast, Prom-compatible |
| SAST vs DAST vs SCA | Scan source code | Attack running app | Scan dependencies/images (Trivy) |

---

## 14. Troubleshooting scenarios

### "Users say the app is slow"
1. Confirm with dashboards: all users or one region/endpoint?
2. **What changed?** deploy, config, traffic, dependency (annotations).
3. Narrow: LB -> app -> DB/cache/external. Use traces for the slow span.
4. Saturation: CPU throttling, memory, connection pool, DB slow queries, disk I/O.
5. **Mitigate first** (rollback, scale out, rate limit, failover), root cause after.
6. Communicate, verify recovery, write postmortem.

| Scenario | Steps |
|---|---|
| **CrashLoopBackOff** | `kubectl describe pod` (exit code, events) -> `kubectl logs --previous` -> check config/secret, failing probe, OOM, missing dependency, bad command/image |
| **OOMKilled** | Exit 137. Memory graph vs limit; leak or too-low limit; JVM heap vs container limit (`-XX:MaxRAMPercentage`); alert at 85-90% |
| **Pod Pending** | `describe pod`: insufficient resources, taints/selectors, unbound PVC, quota. Autoscaler or fix requests |
| **ImagePullBackOff** | Wrong tag, registry auth (ECR/ACR token, imagePullSecrets), NAT/network |
| **5xx after deploy** | Deploy marker -> compare errors -> **rollback** if budget burning fast -> debug later |
| **Node NotReady** | kubelet, disk/memory pressure, network, cloud instance. `describe node`, `journalctl -u kubelet` |
| **Disk full (VM)** | `df -h`, `df -i` (inodes!), `du -xh / --max-depth=1 | sort -h`, Docker logs, `docker system df`, logrotate; alert at 80% + `predict_linear` |
| **High CPU** | `top`, `pidstat`, `docker stats`, load vs cores, steal time, iowait |
| **High load, low CPU** | Waiting on disk I/O or locks: `iostat -x`, `vmstat` |
| **Prometheus high memory** | Cardinality: `/tsdb-status`, topk query, drop labels, longer scrape interval, shard |
| **Target DOWN / metrics missing** | `/targets`, security group/firewall, port, ServiceMonitor label selectors, scrape timeout, TLS/auth |
| **Alert storm** | Probably one root cause: grouping + inhibition, find shared dependency (DNS, DB, network), prune later |
| **Alert not reaching Teams** | Prometheus alert state -> Alertmanager received? -> routing -> webhook reachable/valid -> response codes -> resolved msg |
| **Logs missing in Loki** | Alloy pod running, discovery/labels, permissions, pipeline `drop` rules, Loki 429/limits, time skew, storage perms |
| **ECS task restarting** | `describe-tasks` stoppedReason, exit code, memory limit, health check/grace period, secrets/role errors, image pull, ALB health path |
| **Cert expired** | Prevention: `probe_ssl_earliest_cert_expiry` alerts at 30/14/7 days, cert-manager auto-renew |
| **Duplicate alerts** | Check multiple Prometheus replicas + Grafana + New Relic sending the same condition; unify routing and dedupe |
| **Too much log ingestion** | Top apps by GB/day, find chatty lines, drop at Alloy, fix log level, retention |

---

## 15. Incident management and SRE practices

### Lifecycle
**Detect -> Triage -> Mitigate -> Resolve -> Review -> Improve.**
Severity: SEV1 (full outage/major impact), SEV2 (major degradation), SEV3 (minor).

### Roles
Incident Commander (coordinates, doesn't debug), Ops/Tech lead, Communications lead, Scribe.

### Rules of thumb
Mitigate before root cause. Dedicated channel. Timeline kept. Updates every 15-30 min.

### Blameless postmortem
1. Summary + impact (users, duration, error budget used)
2. Timeline (detect, respond, fix)
3. Root cause + contributing factors (5 Whys)
4. What went well / badly / lucky
5. Action items with owner and date (better alerts, runbooks, automation)

### On-call good practice
Fair rotation, escalation policy, runbooks, handover notes, limit pages per shift.

### DORA metrics
Deployment frequency, lead time for changes, change failure rate, time to restore service.

### Other topics worth a sentence each
Capacity planning, load testing (k6, Locust), chaos engineering (Chaos Mesh, AWS FIS), DR (backups, **restore tests**, multi-AZ/region), graceful degradation, retries with exponential backoff + jitter, timeouts, circuit breakers, rate limiting, canary/blue-green, feature flags, GitOps (ArgoCD/Flux), FinOps, SOC 2 evidence from audit logs.

---

## 16. Interview Q&A

### Fundamentals
**Q: Monitoring vs observability?** Monitoring detects predefined problems and answers "is it broken?". Observability uses metrics, logs and traces to explain *why*, including problems we did not predict.

**Q: What is cardinality and why care?** Number of unique label combinations. High cardinality (user_id, request_id) explodes series count, raising Prometheus memory, storage and query time. Keep labels bounded; put IDs in logs/traces.

**Q: Why percentiles, not averages?** Averages hide slow tails. p99 shows the experience of the slowest 1% of requests.

### Prometheus / Grafana
**Q: Pull vs push?** Pull gives central control and makes a dead target visible with `up == 0`. Push suits short batch jobs (Pushgateway) or firewalled hosts. Prometheus is pull-first.

**Q: How do you scale Prometheus?** Run HA replicas, use Thanos/Mimir/VictoriaMetrics for long-term and global queries, `remote_write` to a managed service, shard by target, reduce cardinality, use recording rules.

**Q: Prometheus vs Grafana?** Prometheus collects, stores and evaluates alerts. Grafana visualizes and can also alert across many data sources.

### Logging / APM / tracing
**Q: Why Loki over Elasticsearch?** Cost and simplicity: Loki indexes only labels and stores chunks in object storage. Trade-off: slower free-text search.

**Q: Promtail or Alloy?** Alloy. Promtail reached end of life in March 2026. Alloy covers logs, metrics, traces with OTel support.

**Q: Why APM if Prometheus exists?** Prometheus shows abnormal metrics. APM shows the exact transaction, SQL query or dependency responsible.

**Q: New Relic vs Sentry?** New Relic = full-stack performance (APM, infra, logs). Sentry = exceptions with stack traces and release tracking. They complement each other.

**Q: How do you correlate logs, metrics, traces?** Common labels (service, env), `trace_id` in logs, exemplars on metrics, OTel context propagation, Grafana data source links.

### Alerting and noise
**Q: How do you reduce alert noise?** Measure the noisiest alerts, classify (page/ticket/dashboard/delete), tune thresholds and `for:`, group/dedupe/inhibit in Alertmanager, move to symptom and SLO-burn alerts, add runbooks/owners, review monthly.

**Q: Grouping vs dedupe vs inhibition?** Grouping bundles related alerts, dedupe removes identical ones, inhibition suppresses symptoms when the cause alert fires.

**Q: How do you prevent flapping?** `for:` duration, sensible thresholds, hysteresis (different fire/recover thresholds), smoothing with `avg_over_time`/`rate`.

**Q: How do you avoid noise during deployments?** Mute timings for expected alerts, short rollout windows, but keep error-rate and SLO alerts active so a bad deploy still pages.

**Q: How do you remove unwanted logs?** Right log levels, drop at collection layer (Alloy), structured logs, sampling for repetitive INFO, retention and rotation. Never drop security/audit/real errors.

**Q: What is a good alert?** Actionable, urgent, user-impact based, has a runbook and owner, fires rarely, and every page leads to action.

**Q: How would you know your monitoring itself is down?** Dead man's switch (always-firing `Watchdog` to an external receiver), alert on `up{job="prometheus"}`, scrape failures, rule-evaluation failures, Alertmanager notification failures.

### SRE concepts
**Q: What happens when error budget is exhausted?** Pause risky launches, prioritize reliability work until budget recovers.

**Q: How do you choose an SLO?** Start from user journeys, measure current performance, pick a target users actually need (not 100%), review with product, iterate.

**Q: What would you do in the first 10 minutes of a SEV1?** Acknowledge, assign incident commander, open a channel, check dashboards and recent changes, mitigate (rollback/scale/failover), communicate status, then investigate.

### Resume-based (prepare STAR stories with numbers)
| Resume line | Likely questions |
|---|---|
| Prometheus + Grafana + Loki + Promtail + Sentry, alerts + runbooks, reduced MTTR | Draw the architecture. Which alerts? MTTR before/after? Alert fatigue? Scale/HA? Promtail to Alloy migration? |
| Fixed OOM kills with swap and CPU/RAM limits | How did you prove it was OOM? Why limits? Swap downsides? |
| Zero-downtime deploys to ECS Fargate | Rolling %, health checks, grace period, circuit breaker, draining |
| Trivy, SonarQube, Semgrep, ZAP | SAST vs DAST vs SCA vs image scan; where in pipeline; fail on which severity? |
| Terraform modules, S3 state + DynamoDB lock | Drift, state loss/lock, workspaces vs separate state |
| EKS + Helm overrides | Helm vs Kustomize, rollback, values per env |
| KEDA + Falco (AKS) | KEDA vs HPA; what Falco detects and where alerts go |
| New Relic + Teams notifications | Alert setup, Apdex, fatigue handling |
| Azure Key Vault in pipelines | Managed identity/OIDC, no secrets in logs |
| NGINX rate limiting, TLS, health checks | `limit_req`, upstream checks, termination vs passthrough |
| Cost governance and tagging | How you found waste, tag policy, budgets |
| MongoDB Atlas | Connections, opcounters, replication lag, slow queries |
| Watch Tower uptime project | False-positive handling (retries, multi-region), alert dedupe, repeat frequency |

**Prepare numbers:** number of services, requests/day, alert volume before/after, MTTR change, cost saved. Be honest about depth: *"I have run X in production; Y I have built in a lab; Z I would approach like this."*

---

## 17. Command cheat sheet

### Kubernetes
```bash
kubectl get pods -A -o wide
kubectl describe pod <pod> -n <ns>
kubectl logs <pod> -n <ns> --previous -f
kubectl top pods -A --sort-by=memory ; kubectl top nodes     # needs metrics-server
kubectl get events -A --sort-by=.lastTimestamp
kubectl rollout status|history|undo deploy/<name>
kubectl get hpa -A
kubectl describe node <node> | grep -A5 Conditions
```

### Docker
```bash
docker ps -a ; docker stats --no-stream
docker logs -f --tail 100 <c>
docker inspect <c> --format '{{.State.OOMKilled}} {{.RestartCount}} {{.State.ExitCode}}'
docker system df ; docker system prune
```

### Linux
```bash
top ; htop ; uptime                  # load average
free -h ; vmstat 1 ; iostat -x 1
df -h ; df -i ; du -xh / --max-depth=1 | sort -h
ss -tulpn
dmesg -T | grep -i -E "oom|killed process"
journalctl -u <service> --since "1 hour ago"
lsof -p <pid> | wc -l ; ulimit -n
curl -w "@curl-format.txt" -o /dev/null -s https://site
```

### AWS CLI
```bash
aws ecs describe-services --cluster c --services s
aws ecs describe-tasks --cluster c --tasks <id>       # stoppedReason
aws logs tail /ecs/my-service --follow
aws cloudwatch describe-alarms --state-value ALARM
```

### Prometheus UI paths
`/targets`, `/alerts`, `/graph`, `/rules`, `/tsdb-status`, `/config`

### Quick references
- **Exit codes:** `0` OK, `1` app error, `137` SIGKILL (often OOM), `139` segfault, `143` SIGTERM.
- **HTTP:** `401/403` auth, `404` missing, `429` rate-limited, `499` client closed (NGINX), `500` app error, `502` bad upstream response, `503` no healthy backend, `504` upstream timeout.
- **Numbers:** Prometheus scrape default 1m, retention 15d, port 9090. 99.9% = ~43 min/month. Burn rate 14.4 (1h) and 6 (6h) = page; 1 (3d) = ticket. Memory limit = kill; CPU limit = throttle.

---

## 18. Final checklist

**Fundamentals**
- [ ] Monitoring vs observability, three pillars, golden signals, RED vs USE
- [ ] p50/p95/p99, cardinality, black-box vs white-box, synthetic vs RUM
- [ ] SLI/SLO/SLA, error budget, burn-rate alerts

**Tools**
- [ ] Draw Prometheus + Alertmanager + Grafana + Loki/Alloy architecture
- [ ] 6 PromQL queries from memory (rate, error %, p99, CPU, memory, restarts)
- [ ] Counter/gauge/histogram/summary, `rate` vs `irate`, recording rules, relabeling
- [ ] LogQL basics, Promtail -> Alloy, structured logging
- [ ] New Relic vs Sentry vs Prometheus roles, NRQL basics
- [ ] OpenTelemetry (collector, OTLP, sampling, context propagation)

**Noise reduction**
- [ ] The 300-alerts playbook
- [ ] Group vs dedupe vs inhibit vs silence
- [ ] `for:`, symptom alerts, SLO alerts, flapping, hysteresis
- [ ] Log filtering at collection layer, sampling, retention, rotation
- [ ] Cardinality control, metric dropping, trace sampling, cost tracking
- [ ] Dead man's switch for monitoring health

**Platforms**
- [ ] Key metrics for Kubernetes, ECS, Docker on VM, on-prem
- [ ] OOMKilled vs throttling, probes, requests vs limits, QoS
- [ ] EC2 memory/disk need an agent (CloudWatch Agent / AMA / Ops Agent)
- [ ] CloudWatch vs Azure Monitor vs GCP Cloud Monitoring setup

**Incidents**
- [ ] "App is slow", CrashLoopBackOff, OOMKilled, disk full, alert storm walkthroughs
- [ ] Incident roles, mitigate-first, blameless postmortem, DORA

**You**
- [ ] 3 STAR stories with numbers from your resume
- [ ] Clear split: built in production vs studied vs would do
- [ ] Know weak spots and say how you would learn or solve them

---

### Final tip
Answer in this shape: **one-line concept -> example from your work -> trade-off**. Always say *what you alert on, why, and what happens next (runbook/rollback)*. Good observability is not collecting everything or alerting on everything. It is detecting real user-impacting problems quickly, keeping the right evidence, removing noise, and sending actionable alerts to the right people. Good luck! 🚀


---

# Additional Deep-Dive Modules

The following chapters preserve the detailed material from the second guide that expands the main study path. They are intentionally placed after the main guide so you can study the core concepts first and then practice implementation and operational detail.

# 19. Log Filtering and Log Noise Reduction

## 19.1 What is Log Noise?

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

## 19.2 Why Should We Reduce Log Noise?

1. Reduce log storage costs.
2. Reduce ingestion volume.
3. Improve query performance.
4. Make debugging easier.
5. Reduce unnecessary alerts.
6. Improve signal-to-noise ratio.

## 19.3 Method 1: Use Proper Log Levels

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

## 19.4 Method 2: Filter Unnecessary Logs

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

## 19.5 Method 3: Filter Logs at the Collection Layer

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

## 19.6 Method 4: Use Log Sampling

If an application generates millions of repetitive INFO events, sampling can reduce volume.

Example:

Instead of storing every identical successful health-check event, retain a representative sample or aggregate count.

Keep unsampled:
- Critical errors.
- Security events.
- Important audit records.
- Events required for investigations.

Sampling must preserve enough context for debugging.

## 19.7 Method 5: Use Structured Logging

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

## 19.8 Method 6: Avoid High-Cardinality Loki Labels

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

## 19.9 Method 7: Configure Log Retention

Not all logs need to be stored forever.

Example retention policy:

| Log type | Example retention |
|---|---|
| Debug logs | 1–3 days |
| Application INFO logs | 7–14 days |
| Application ERROR logs | 30 days |
| Security audit logs | According to compliance requirements |

These are illustrative policies, not universal standards. Follow business, legal and compliance requirements.

## 19.10 Method 8: Log Rotation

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

## 19.11 Log Noise Reduction Checklist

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

# 20. Metrics and Tracing Optimization

Noise reduction is not limited to alerts and logs.

Metrics and traces can also create unnecessary volume and cost.

## 20.1 Reduce Unnecessary Metrics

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

## 20.2 Use Recording Rules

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

## 20.3 Optimize Scrape Intervals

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

## 20.4 Use Trace Sampling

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

## 20.5 Monitor Observability Costs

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

# 21. Kubernetes, ECS and Linux Monitoring

## 21.1 Kubernetes Monitoring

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

## 21.2 ECS Fargate Monitoring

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

## 21.3 Linux Monitoring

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

# 22. Cloud Monitoring – AWS, Azure and GCP

## 22.1 AWS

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

## 22.2 Azure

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

## 22.3 GCP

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

# 23. Incident Management and Troubleshooting

## 23.1 Incident Lifecycle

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

## 23.2 Application Is Slow

1. Check Grafana latency dashboards.
2. Check request throughput and error rates.
3. Check CPU and memory.
4. Investigate Loki logs.
5. Use New Relic APM to find slow transactions.
6. Investigate database queries.
7. Check Redis and external dependencies.
8. Fix the bottleneck.
9. Verify recovery.

## 23.3 Pod Keeps Restarting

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

## 23.4 Application Returns HTTP 500

1. Check application error rate.
2. Check Loki logs.
3. Check Sentry exceptions.
4. Check New Relic traces.
5. Investigate database connectivity.
6. Verify Redis.
7. Identify root cause.

## 23.5 Prometheus Stops Collecting Metrics

1. Open Prometheus Targets.
2. Check UP or DOWN status.
3. Verify service discovery.
4. Check connectivity.
5. Check endpoint availability.
6. Verify authentication and TLS.
7. Inspect Prometheus logs.

## 23.6 Alert Is Not Reaching Teams

1. Check Prometheus alert state.
2. Verify Alertmanager receives the alert.
3. Check routing configuration.
4. Validate webhook connectivity.
5. Inspect endpoint responses.
6. Verify delivery and resolved notifications.

## 23.7 Disk Full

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

## 23.8 Alert Storm

An alert storm happens when many alerts fire simultaneously.

Solution:
- Group related alerts.
- Configure inhibition.
- Deduplicate notifications.
- Find the shared dependency.
- Prioritize user-impacting alerts.

## 23.9 Logs Not Appearing in Loki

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

# 24. SRE Interview Questions and Answers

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

# 25. Practical Implementation Guide

## 25.1 Build an Observability Stack on Kubernetes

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

## 25.2 Install Prometheus and Grafana Using Helm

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

## 25.3 Configure Application Metrics

Expose:

```text
http://backend-service:8080/metrics
```

Client libraries:

- Python: prometheus-client.
- Node.js: prom-client.
- Java: Micrometer.

Configure ServiceMonitor or PodMonitor when using Prometheus Operator.

## 25.4 Configure Logging

1. Deploy Loki.
2. Deploy Grafana Alloy.
3. Configure Kubernetes log discovery.
4. Configure filtering pipelines.
5. Configure Loki as the destination.
6. Add Loki to Grafana.
7. Test LogQL queries.

## 25.5 Configure Alerting

1. Create Prometheus alert rules.
2. Configure Alertmanager.
3. Configure grouping and routing.
4. Configure Teams or Slack.
5. Add inhibition and silencing rules.
6. Test firing and resolved notifications.
7. Create runbooks.

## 25.6 Configure Noise Reduction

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

## 25.7 Generic Interview Answer: Monitoring from Scratch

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

# 26. Command Cheat Sheet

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

# 27. Final Revision Checklist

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

## 27.1 Final Interview Preparation Strategy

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
