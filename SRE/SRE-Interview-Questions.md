# Site Reliability Engineering (SRE) Interview Questions & Answers

> **30 frequently asked SRE interview questions with simple model answers** for DevOps/SRE engineers, including 7+ years experience.
> Progression: SRE foundations → SLIs/SLOs → monitoring and incident response → reliability engineering → production scenarios.

## Interview roadmap

| Level | Focus | Questions |
|---|---|---:|
| 1 | Beginner — foundations | Q1–Q6 |
| 2 | Intermediate — service reliability | Q7–Q12 |
| 3 | Advanced — monitoring and incidents | Q13–Q18 |
| 4 | Enterprise — resilience and capacity | Q19–Q24 |
| 5 | Production scenarios and architecture | Q25–Q30 |

---

## Level 1 — Beginner: Foundations

### Q1. What is Site Reliability Engineering (SRE)?
**Answer:** SRE applies software engineering practices to operations. The goal is to build and run reliable services through automation, measurement, and disciplined incident response.

### Q2. What is the difference between DevOps and SRE?
**Answer:** DevOps is a broad culture and set of practices that improve collaboration between development and operations. SRE is one way to implement those goals, with explicit reliability targets, error budgets, and engineering-led operations.

### Q3. What is reliability?
**Answer:** Reliability is the ability of a service to perform its intended function correctly and consistently over time. It is measured from the user's point of view, not only by whether servers are running.

### Q4. What is availability?
**Answer:** Availability is the proportion of time a service is usable. It should be measured using a clearly defined user-facing success condition and time window.

### Q5. What is the difference between monitoring and observability?
**Answer:** Monitoring tells you whether known conditions are healthy through metrics and alerts. Observability helps you investigate unfamiliar problems using telemetry such as metrics, logs, and traces.

### Q6. What are the three common pillars of observability?
**Answer:** Metrics show numeric measurements over time, logs record discrete events, and traces show a request's path across services. Together they help identify and diagnose failures.

---

## Level 2 — Intermediate: Service Reliability

### Q7. What is an SLA?
**Answer:** A Service Level Agreement is an external commitment between a service provider and a customer. It may define availability, support response, and remedies if commitments are missed.

### Q8. What is an SLO?
**Answer:** A Service Level Objective is an internal or customer-facing reliability target for a service, measured over a defined time window. Example: 99.9% of valid requests succeed over 30 days.

### Q9. What is an SLI?
**Answer:** A Service Level Indicator is the measurement used to evaluate an SLO. Examples include successful request ratio, latency, freshness, and durability.

### Q10. Explain the relationship between SLI, SLO, and SLA.
**Answer:** SLI is the measurement, SLO is the target for that measurement, and SLA is the formal agreement with customers. Example: measure successful requests (SLI), target 99.9% (SLO), and define contractual terms (SLA).

### Q11. What is an error budget?
**Answer:** An error budget is the allowed unreliability implied by an SLO. If the SLO is 99.9%, the budget is 0.1% of eligible events in the measurement window.

### Q12. What do you do when the error budget is exhausted?
**Answer:** Follow the organization's error-budget policy. Typically, prioritize reliability work, reduce risky releases, investigate major causes, and agree on actions with product and engineering teams.

---

## Level 3 — Advanced: Monitoring and Incident Response

### Q13. What is the difference between latency and throughput?
**Answer:** Latency is the time taken to complete an operation. Throughput is the number of operations completed per unit of time. A service can have high throughput but poor latency.

### Q14. What are the four golden signals?
**Answer:** Latency, traffic, errors, and saturation. They provide a practical starting point for understanding service health.

### Q15. What is the RED method?
**Answer:** RED stands for Rate, Errors, and Duration. It is commonly used to monitor request-driven services: request rate, error rate, and request duration.

### Q16. What is the USE method?
**Answer:** USE stands for Utilization, Saturation, and Errors. It is commonly used to analyze infrastructure resources such as CPU, memory, disks, and network devices.

### Q17. What makes a good alert?
**Answer:** A good alert is actionable, user-impact oriented, timely, and routed to the correct owner. It should include context and a runbook link, and avoid excessive noise.

### Q18. What is an incident postmortem?
**Answer:** It is a structured review after an incident to understand impact, contributing factors, detection, response, and prevention. A blameless postmortem focuses on improving systems rather than blaming individuals.

---

## Level 4 — Enterprise: Resilience and Capacity

### Q19. What is MTTR?
**Answer:** MTTR can mean mean time to repair, recover, or resolve depending on the team's definition. State the exact definition and measurement boundaries when reporting it.

### Q20. What is MTBF?
**Answer:** Mean Time Between Failures estimates the average operating time between failures for a repairable system. It is useful only when the failure definition and population are consistent.

### Q21. What is the difference between horizontal and vertical scaling?
**Answer:** Vertical scaling adds resources to one machine. Horizontal scaling adds more instances or nodes. Horizontal scaling can improve resilience but requires the application and dependencies to support distribution.

### Q22. What is a circuit breaker pattern?
**Answer:** A circuit breaker temporarily stops calls to a failing dependency. It helps prevent repeated failures from exhausting resources and gives the dependency time to recover.

### Q23. What are retries, timeouts, and backoff?
**Answer:** A timeout limits how long a caller waits. A retry repeats a failed operation. Backoff spaces retries out, often with jitter. Use bounded retries and ensure operations are safe to retry.

### Q24. What is a disaster recovery (DR) strategy?
**Answer:** DR defines how a service is restored after a major outage. It includes backups, replication, recovery procedures, and tested targets such as RTO (recovery time objective) and RPO (recovery point objective).

---

## Level 5 — Production Scenarios and Architecture

### Q25. CPU utilization is suddenly 100%. How do you investigate?
**Answer:** Confirm user impact and scope, identify the affected hosts or containers, inspect process-level CPU, traffic, recent deployments, and saturation. Compare with historical patterns, mitigate safely, and preserve evidence for root-cause analysis.

### Q26. An application is slow, but CPU and memory look normal. What do you check?
**Answer:** Check request latency by endpoint, dependency latency, database queries and connection pools, network errors, queue depth, thread pools, DNS, and external APIs. Use distributed traces to locate the slow segment.

### Q27. A service returns intermittent 5xx errors. What is your approach?
**Answer:** Break down errors by service, endpoint, region, version, and dependency. Correlate with deployments and traffic changes, inspect logs and traces, check saturation and dependency health, then mitigate through rollback or traffic shifting if justified.

### Q28. How do you handle a production incident?
**Answer:** Declare the incident, assign an incident lead, assess customer impact, communicate updates, and prioritize mitigation. Keep a timeline, verify recovery from the user perspective, and follow up with a blameless review and tracked actions.

### Q29. How would you design a highly available application on AWS?
**Answer:** Use multiple Availability Zones, load balancing, health checks, autoscaling, resilient data services, backups, and monitored dependencies. Remove single points of failure, define SLOs, test failover, and validate recovery objectives.

### Q30. How do you reduce alert fatigue and improve on-call reliability?
**Answer:** Alert on user-impacting symptoms and SLO burn rates, remove duplicate or non-actionable alerts, tune thresholds using real behavior, add runbooks, and review noisy alerts after incidents. Measure pages per on-call shift and time to acknowledge/mitigate.

---

## Quick revision

| Topic | Remember |
|---|---|
| SRE | Engineering approach to reliable operations |
| SLI | What you measure |
| SLO | Reliability target |
| SLA | Customer/service commitment |
| Error budget | Allowed unreliability |
| Golden signals | Latency, traffic, errors, saturation |
| RED | Rate, Errors, Duration |
| USE | Utilization, Saturation, Errors |
| MTTR | Mean time to repair/recover/resolve—define it |
| MTBF | Mean time between failures |
| RTO | Target time to restore |
| RPO | Target data-loss window |

## Hands-on practice checklist

- [ ] Define an SLI and SLO for a sample web service.
- [ ] Calculate the error budget for a 30-day window.
- [ ] Build a dashboard for latency, traffic, errors, and saturation.
- [ ] Create actionable alerts with runbook links.
- [ ] Use logs and traces to investigate a slow request.
- [ ] Simulate a dependency outage and test timeout/retry behavior.
- [ ] Write an incident timeline and blameless postmortem.
- [ ] Document an RTO/RPO and test a restore procedure.
- [ ] Run a load test and identify the saturation point.
- [ ] Review alert noise and improve paging rules.

**Interview tip:** Structure scenario answers as: user impact → scope → evidence → mitigation → recovery validation → root cause → prevention. Explain trade-offs and how you measure improvement.

**DevOpsByRaham**
