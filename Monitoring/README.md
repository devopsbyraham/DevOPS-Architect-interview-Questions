# Prometheus + Grafana Interview Questions

> **50 interview-ready questions and model answers** for **7+ years DevOps / SRE professionals**.

This guide progresses from **monitoring fundamentals → PromQL → alerting → Kubernetes → troubleshooting → high availability → multi-cluster architecture → production scenarios**.

## 📚 Interview Roadmap

| Level | Focus Area | Questions |
|---|---|---:|
| 🟢 Level 1 | Beginner — Foundations | Q1–Q10 |
| 🟡 Level 2 | Intermediate — Monitoring & Alerting | Q11–Q20 |
| 🔴 Level 3 | Expert — Scaling, Performance & Troubleshooting | Q21–Q30 |
| 🟣 Level 4 | Enterprise — HA, Multi-Cluster & Governance | Q31–Q40 |
| 🏗️ Level 5 | Advanced Scenarios & Architecture | Q41–Q50 |

## 🧭 Quick Navigation

- [🟢 Level 1 — Beginner](#-level-1--beginner-foundations)
- [🟡 Level 2 — Intermediate](#-level-2--intermediate-core-monitoring--alerting)
- [🔴 Level 3 — Expert](#-level-3--expert-scaling-performance-troubleshooting)
- [🟣 Level 4 — Enterprise](#-level-4--enterprise-ha-multi-cluster-governance)
- [🏗️ Level 5 — Advanced Architecture](#-level-5--advanced-scenarios--architecture)

---

## Level 1 – Beginner (Foundations)

### Q1. What is Prometheus and how does it work at a high level?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Prometheus is an open‑source monitoring and alerting system that scrapes metrics from targets, stores them as time series, and allows querying via PromQL and alerting via Alertmanager.

***

</details>

### Q2. What are the core components of the Prometheus architecture?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- **Prometheus server:** scrapes and stores metrics.
- **Exporters:** expose metrics from systems (node_exporter, kube‑state‑metrics).
- **Service discovery:** finds targets (K8s, EC2, static).
- **TSDB:** time‑series database.
- **Alertmanager:** handles alerts (routing, grouping, silencing).

***

</details>

### Q3. What is Grafana and how does it complement Prometheus?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Grafana is a visualization and dashboarding tool that queries data sources like Prometheus to create dashboards, alerts, and reports, turning raw metrics into actionable insights.

***

</details>

### Q4. Explain the difference between a metric, a time series, and a label in Prometheus.

<details>
<summary><strong>💡 Model Answer</strong></summary>

- **Metric:** name of what’s measured (e.g., `http_requests_total`).
- **Time series:** metric + unique label set over time.
- **Label:** key‑value pair that adds dimensions (e.g., `method="POST"`, `service="api"`).

***

</details>

### Q5. What are the main metric types in Prometheus? Give one real example of each.

<details>
<summary><strong>💡 Model Answer</strong></summary>

- **Counter:** monotonically increasing (e.g., `http_requests_total`).
- **Gauge:** can go up/down (e.g., `node_memory_usage_bytes`).
- **Histogram:** distributions of values (e.g., request latency buckets).
- **Summary:** similar to histogram but with quantiles on the client side.

***

</details>

### Q6. How does Prometheus scrape metrics? What is a scrape config and where is it defined?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Prometheus periodically HTTP‑GETs `/metrics` endpoints from targets. Scrape configs define targets, intervals, and relabeling in `prometheus.yml` under `scrape_configs`.

***

</details>

### Q7. What is an exporter? Name 3 commonly used exporters.

<details>
<summary><strong>💡 Model Answer</strong></summary>

An exporter exposes metrics from non‑Prometheus systems in Prometheus format. Common ones: `node_exporter` (host metrics), `kube‑state‑metrics` (K8s objects), `blackbox_exporter` (probing endpoints).

***

</details>

### Q8. How do you add Prometheus as a data source in Grafana?

<details>
<summary><strong>💡 Model Answer</strong></summary>

In Grafana UI: Configuration → Data sources → Add data source → Prometheus → set URL (e.g., `http://prometheus:9090`) → Save & test.

***

</details>

### Q9. What is PromQL and how is it different from SQL?

<details>
<summary><strong>💡 Model Answer</strong></summary>

PromQL is Prometheus’ query language for time‑series data. Unlike SQL (tabular, joins), PromQL operates on time‑series with functions like `rate()`, `sum()`, and label matching, optimized for metrics over time.

***

</details>

### Q10. How do you create a simple Grafana dashboard panel that queries a Prometheus metric?

<details>
<summary><strong>💡 Model Answer</strong></summary>

In Grafana: Create dashboard → Add panel → select Prometheus data source → write PromQL (e.g., `rate(http_requests_total[5m])`) → choose visualization (graph, stat) → save.

***

</details>

## Level 2 – Intermediate (Core Monitoring & Alerting)

### Q11. How do you write a PromQL query to calculate requests per second from a counter metric?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Use `rate()` over a range:
`rate(http_requests_total[5m])` gives per‑second rate over last 5 minutes.

***

</details>

### Q12. What is the difference between `rate()`, `irate()`, and `increase()`? When would you use each?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- `rate()`: average per‑second rate over range; smooth, good for graphs.
- `irate()`: instant rate using last two points; more volatile, good for fast changes.
- `increase()`: total increase over range (counter).
Use `rate()` for most dashboards, `irate()` for very recent spikes, `increase()` for totals.

***

</details>

### Q13. How do you join two metrics using labels in PromQL? Give an example.

<details>
<summary><strong>💡 Model Answer</strong></summary>

Use binary operators with `on()`/`ignoring()`:
`kube_pod_container_resource_requests * on (pod, namespace) group_left() kube_pod_labels`
Matches on specified labels, ignoring others.

***

</details>

### Q14. How do you configure alerting rules in Prometheus? Explain `alert`, `expr`, `for`, `labels`, and `annotations`.

<details>
<summary><strong>💡 Model Answer</strong></summary>

In `rules.yml`:

```yaml
- alert: HighErrorRate
  expr: rate(http_requests_total{status="500"}[5m]) / rate(http_requests_total[5m]) > 0.05
  for: 5m
  labels:
    severity: critical
  annotations:
    summary: "High 5xx error rate"
    description: "Error rate is {{ $value | humanizePercentage }}"
```

- `alert`: name.
- `expr`: condition.
- `for`: time to be true before firing.
- `labels`: routing/metadata.
- `annotations`: human‑readable info.

***

</details>

### Q15. What is Alertmanager and what are its key features?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Alertmanager handles alerts from Prometheus. Key features:
- **Grouping:** batch alerts.
- **Routing:** send to Slack/Email/PagerDuty based on labels.
- **Inhibition:** suppress alerts if another fires.
- **Silencing:** temporarily mute alerts.

***

</details>

### Q16. How do you integrate Alertmanager with Slack/Email/PagerDuty?

<details>
<summary><strong>💡 Model Answer</strong></summary>

In `alertmanager.yml`, define receivers:

```yaml
receivers:
  - name: slack
    slack_configs:
      - api_url: 'https://hooks.slack.com/...'
        channel: '#alerts'
  - name: pagerduty
    pagerduty_configs:
      - service_key: '...'
route alerts by labels to these receivers.
```

***

</details>

### Q17. What are recording rules and why would you use them?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Recording rules precompute expensive queries and store results as new metrics, improving query performance and simplifying dashboards/alerts.

***

</details>

### Q18. How do you monitor Kubernetes clusters with Prometheus? Which components/exporters are essential?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Deploy Prometheus via Helm (e.g., kube‑prometheus‑stack). Essential:
- `kube‑state‑metrics` (K8s objects)
- `node_exporter` (node metrics)
- `cAdvisor` (container metrics via kubelet)
- Service monitors for apps.

***

</details>

### Q19. How do you configure service discovery in Prometheus for Kubernetes?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Use `kubernetes_sd_configs` in `prometheus.yml` with roles: `node`, `pod`, `service`, `endpoints`. Example:

```yaml
- job_name: 'kubernetes-pods'
  kubernetes_sd_configs:
    - role: pod
  relabel_configs: [...]
```

Filter via annotations/labels.

***

</details>

### Q20. How do you design Grafana dashboards for different stakeholders?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- **Dev:** latency, error rates, deploy markers.
- **Ops:** infra health, saturation, alerts.
- **Business:** SLOs, user‑facing KPIs, high‑level availability.
Use separate dashboards/folders, tailored panels and variables.

***

</details>

## Level 3 – Expert (Scaling, Performance, Troubleshooting)

### Q21. How does Prometheus handle metric staleness? How can it impact query results and alerts?

<details>
<summary><strong>💡 Model Answer</strong></summary>

If a target stops scraping, metrics become “stale” after `scrape_timeout` + grace period. Queries may show old data; alerts might not fire. Use `absent()` or `up == 0` checks to detect missing metrics.

***

</details>

### Q22. What is metric cardinality? Why is high cardinality dangerous? Give a real example.

<details>
<summary><strong>💡 Model Answer</strong></summary>

Cardinality = number of unique label combinations. High cardinality (e.g., `user_id` label with millions of users) explodes TSDB size and slows queries. Avoid unbounded labels; aggregate instead.

***

</details>

### Q23. Your Prometheus server is running out of memory. How do you diagnose and fix it?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Check TSDB size, head chunks, and cardinality (`prometheus_tsdb_*` metrics).
- Identify high‑cardinality metrics via `/api/v1/status/tsdb`.
- Reduce retention, drop noisy metrics via `metric_relabel_configs`, or scale horizontally (federation/Thanos).

***

</details>

### Q24. How do you troubleshoot a Prometheus server missing metrics from specific K8s pods?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Check target status in Prometheus UI (`/targets`).
- Verify service monitor / pod annotations.
- Inspect network policies, labels, namespaces.
- Check exporter logs and scrape errors.

***

</details>

### Q25. An alert fires but the Grafana dashboard shows nothing unusual. How do you explain and debug this?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Possible causes:
- Different time ranges or aggregation in dashboard vs alert.
- Recording rule vs raw metric difference.
- Timezone or step size differences.
Compare exact PromQL, time range, and grouping between alert rule and panel.

***

</details>

### Q26. How do recording rules improve query performance, and what are the potential drawbacks?

<details>
<summary><strong>💡 Model Answer</strong></summary>

They precompute heavy queries into new metrics, reducing runtime cost. Drawbacks: extra storage, potential staleness, and added complexity in metric naming/versioning.

***

</details>

### Q27. What are the trade‑offs between Histograms and Summaries? When would you choose one over the other?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- **Histogram:** server‑side quantiles, flexible, better with aggregation.
- **Summary:** client‑side quantiles, fixed, harder to aggregate.
Prefer histograms for most cases; summaries only when client‑side quantiles are required.

***

</details>

### Q28. How do you optimize a slow‑loading Grafana dashboard that queries millions of time series?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Use recording rules / pre‑aggregated metrics.
- Add template variables to limit scope (namespace, service).
- Increase query step, reduce resolution.
- Use downsampled data sources (Thanos, Cortex) for long ranges.

***

</details>

### Q29. How do you manage dashboard versioning and promote dashboards across environments?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Use **Grafana provisioning** (dashboards as JSON in Git) + CI/CD. Store per‑env folders, use variables for env‑specific labels, and promote via pipelines.

***

</details>

### Q30. How do you secure Grafana access in a large organization?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Integrate with SSO (OAuth, SAML, LDAP).
- Use orgs, teams, and roles (Viewer/Editor/Admin).
- Restrict data source permissions per team.
- Enforce least privilege and audit access.

***

</details>

## Level 4 – Enterprise (HA, Multi‑Cluster, Governance)

### Q31. How do you run Prometheus in a highly available configuration?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Common patterns:
- Run **paired Prometheus replicas** scraping same targets.
- Use **Alertmanager clustering** with deduplication.
- For global HA + long‑term storage, use **Thanos** or **Cortex**.

***

</details>

### Q32. What breaks about alerting when you run multiple Prometheus replicas, and how is it solved?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Each replica fires the same alerts → duplicates. Solved by:
- Alertmanager deduplication (same alertname + labels).
- Using `external_labels` to identify replicas.
- Proper clustering and routing config.

***

</details>

### Q33. How do you design a multi‑cluster Prometheus architecture for Kubernetes?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Per‑cluster Prometheus (or agent) scraping local metrics.
- Central aggregation via **Thanos Query** or **Cortex** for global view.
- Central Alertmanager for unified alerting.

***

</details>

### Q34. What challenges arise with long‑term metric storage, and how do Thanos/Cortex address them?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Challenges: TSDB size, retention limits, global queries.
Thanos/Cortex provide:
- Object storage backend (S3, GCS).
- Global query layer.
- Downsampling and compaction for efficiency.

***

</details>

### Q35. How do you implement multi‑tenancy in Grafana + Prometheus?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Grafana: orgs, teams, folder permissions, data source restrictions.
- Prometheus: label‑based isolation, separate recording rules per tenant, or separate Prometheus instances per tenant.

***

</details>

### Q36. How do you manage Grafana at scale with multiple environments?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Use **provisioning** for dashboards, data sources, plugins.
- Store configs in Git; apply via CI/CD.
- Separate orgs/folders per env; use variables for env‑specific filters.

***

</details>

### Q37. How do you audit Grafana changes for compliance?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Enable audit logging (Enterprise or external logging).
- Track dashboard/data source changes via Git (provisioning).
- Integrate with SIEM/audit tools for access logs.

***

</details>

### Q38. How do you design SLI/SLO dashboards for business‑critical services?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Define SLIs (availability, latency, error rate) as PromQL.
- Create error budget panels and burn‑rate graphs.
- Use SLO‑based alerting (multi‑window burn‑rate).

***

</details>

### Q39. How do you handle missing or inconsistent metrics in dashboards during incidents?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Use fallback metrics or synthetic checks.
- Design dashboards with “data quality” panels (e.g., `up` metrics).
- Document known gaps and alternative signals in runbooks.

***

</details>

### Q40. Grafana vs managed observability platforms — when do you choose which?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- **Grafana + Prometheus:** control, cost‑efficiency, customizability, self‑managed.
- **Managed (Datadog, New Relic, etc.):** faster setup, support, integrated logs/traces, less ops overhead.
Choose based on team size, compliance, budget, and desired control.

***

</details>

## Level 5 – Advanced Scenarios & Architecture

### Q41. How would you design a highly available Prometheus architecture for a multi‑region production environment?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Per‑region Prometheus clusters (paired replicas).
- Thanos/Cortex for global query and long‑term storage in object store.
- Central Alertmanager with region‑aware routing and failover.
- Use `external_labels` for region identification.

***

</details>

### Q42. Your Prometheus TSDB is growing 3GB/day unexpectedly. How do you find and fix the cause?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Use `/api/v1/status/tsdb` to find top cardinality metrics.
- Identify new high‑cardinality labels or noisy exporters.
- Drop/aggregate via `metric_relabel_configs`, reduce retention, or scale storage.

***

</details>

### Q43. A Grafana dashboard loads fine for one team but times out for another. What do you investigate?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Query complexity and time range differences.
- Data source permissions and rate limits.
- Network/proxy issues, different orgs, or variable scopes.
- Check Grafana logs and query inspector for slow queries.

***

</details>

### Q44. How would you monitor a Kubernetes rollout and automatically trigger rollback on SLO breach?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Track SLO metrics (error rate, latency) via Prometheus during rollout.
- Use Argo Rollouts or similar with analysis templates querying Prometheus.
- Define thresholds; if SLO breach detected, analysis fails → automatic rollback.

***

</details>

### Q45. During a production outage, Prometheus itself becomes unavailable. What alternative strategies would you rely on?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Secondary monitoring (managed APM, cloud monitoring).
- Logs (ELK/Loki) and traces for triage.
- Synthetic checks and health endpoints.
- Runbooks with fallback queries and manual checks.

***

</details>

### Q46. How do you design an alerting strategy that avoids alert fatigue without missing real incidents?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Use SLO‑based, multi‑window burn‑rate alerts.
- Separate pages (critical) from tickets (warnings).
- Tune thresholds, add `for` durations, and use inhibition/silencing.
- Regularly review alert effectiveness and noise.

***

</details>

### Q47. How do you implement a global view of metrics across hundreds of clusters? What are the trade‑offs?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Use Thanos Query or Cortex as global query layer over many Prometheus instances.
- Trade‑offs: added complexity, network latency, cost of object storage, query performance at scale.

***

</details>

### Q48. How would you create a Grafana dashboard that can efficiently visualize millions of time‑series data points without timing out?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Use downsampled data (Thanos/Cortex recording rules).
- Limit series via template variables and filters.
- Increase step size, reduce resolution, and use aggregation.
- Avoid raw high‑cardinality queries over long ranges.

***

</details>

### Q49. How do you integrate logs and traces with Prometheus metrics in Grafana for full observability?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Add Loki (logs) and Tempo/Jaeger (traces) as data sources.
- Use linked dashboards/panels: click on a metric spike → show correlated logs/traces.
- Correlate via common labels (service, namespace, trace ID).

***

</details>

### Q50. You need to migrate from self‑hosted Prometheus/Grafana to a managed platform (or vice versa). What is your migration strategy and risk mitigation plan?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Run both stacks in parallel; dual‑write metrics if possible.
- Recreate dashboards/alerts in target system; validate with side‑by‑side comparison.
- Migrate in phases (namespaces/services).
- Keep rollback path (old stack) until confidence is high; monitor for gaps.

***

If you’d like, I can next:
- Turn these 50 Q&A into a **PDF/Markdown study guide** for your students, or
- Build a **Prometheus + Grafana interview prep repo** with labs (e.g., “design SLO dashboards”, “simulate high cardinality”, “build multi‑cluster setup”).

</details>

---

## 🎯 How to Use This Repository

### 🟢 Beginner
Build a strong foundation in Prometheus, Grafana, metrics, labels, exporters, scraping and PromQL.

### 🟡 Intermediate
Practice PromQL, alerting rules, Alertmanager, Kubernetes monitoring and dashboard design.

### 🔴 Expert
Focus on cardinality, TSDB performance, troubleshooting, recording rules, Grafana optimization and security.

### 🟣 Enterprise
Master HA, multi-cluster monitoring, long-term storage, multi-tenancy, governance and SLOs.

### 🏗️ Architecture
Prepare for scenario-based interviews involving multi-region monitoring, incident response, global observability, automated rollback and migrations.

## 📁 Recommended Repository Structure

```text
prometheus-grafana-interview-prep/
├── README.md
├── beginner/
│   └── foundations.md
├── intermediate/
│   ├── prometheus-promql.md
│   └── alerting-grafana.md
├── expert/
│   ├── troubleshooting.md
│   └── performance.md
├── enterprise/
│   ├── high-availability.md
│   ├── multi-cluster.md
│   └── governance.md
├── architecture/
│   └── production-scenarios.md
├── labs/
│   ├── prometheus-installation/
│   ├── grafana-dashboards/
│   ├── alertmanager/
│   ├── kubernetes-monitoring/
│   └── thanos/
└── examples/
    ├── prometheus.yml
    ├── rules.yml
    ├── alertmanager.yml
    └── grafana/
```
