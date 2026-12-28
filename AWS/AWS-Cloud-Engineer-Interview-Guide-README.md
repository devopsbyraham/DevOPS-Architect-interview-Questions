# AWS Cloud Engineer Interview Guide

> **Senior DevOps • SRE • Cloud Platform Engineer**
>
> Interview preparation guide by **Raham Shaik | DevOpsByRaham**.

## How to use this guide

- Read each question and try answering it before opening the answer.
- Explain the design choice, trade-offs, security controls, and failure handling.
- Practice the commands and production scenarios in a lab.
- For behavioral questions, use real examples and measurable outcomes.

## Interview topics

1. AWS Architecture and Design
2. IAM and AWS Security
3. AWS Networking
4. EC2, Auto Scaling, and Load Balancing
5. S3, Storage, and Data Protection
6. RDS, Aurora, and Databases
7. Containers and Amazon EKS
8. CI/CD and DevSecOps
9. Terraform and Infrastructure as Code
10. Observability and SRE
11. Disaster Recovery and Business Continuity
12. Performance and Cost Optimization
13. Messaging and Event-Driven Architecture
14. Linux, Scripting, and Troubleshooting
15. Leadership and Behavioral Questions
16. Senior-Level System Design Questions

---


## 1. AWS Architecture and Design


### Q1. How would you design a highly available AWS application?

**Answer:**

I start by identifying the workload’s availability target, traffic pattern, RTO, RPO, security requirements, and budget.
A typical highly available design would include:
Multiple Availability Zones in one AWS Region.
Route 53 for DNS and health-based routing.
CloudFront for global content delivery.
WAF for application-layer protection.
ALB across multiple Availability Zones.
Stateless application instances running in an Auto Scaling Group or EKS.
RDS Multi-AZ or Aurora for relational data.
ElastiCache for frequently accessed data.
SQS or EventBridge for asynchronous processing.
S3 for durable object storage.
CloudWatch, CloudTrail, centralized logging, and alerting.
Infrastructure provisioned through Terraform or CloudFormation.
I remove single points of failure, test failure scenarios regularly, and validate the design against the required RTO and RPO.

### Q2. What is the difference between Multi-AZ and Multi-Region architecture?

**Answer:**

I normally use Multi-AZ as the baseline for production workloads. Multi-Region should be introduced only when business requirements justify the additional cost and operational complexity.

### Q3. How do you approach AWS architecture reviews?

**Answer:**

I review the architecture against:
Business requirements and service-level objectives.
Security boundaries and identity design.
Failure domains and recovery mechanisms.
Scalability and performance limits.
Operational visibility and incident response.
Cost and resource utilization.
Sustainability and resource efficiency.
I document risks, prioritize them by business impact, and create a remediation backlog. I also verify that architecture decisions are supported by load tests, recovery tests, and operational metrics rather than assumptions.

### Q4. How would you design a multi-account AWS environment?

**Answer:**

I use AWS Organizations with separate accounts for:
Security and audit.
Log archive.
Shared services.
Networking.
Development.
Testing.
Production.
Disaster recovery, if required.
I apply Service Control Policies at the organizational-unit level, use centralized identity federation, enable CloudTrail organization trails, centralize security findings, and enforce tagging and region restrictions.
Networking could use a centralized Transit Gateway or a shared VPC model. Account separation provides better isolation, blast-radius reduction, billing visibility, and security governance.

## 2. IAM and AWS Security

AWS recommends temporary credentials, federation, and least-privilege permissions instead of long-lived access keys and broad policies.[[docs.aws.amazon](https://docs.aws.amazon.com/us_en/IAM/latest/UserGuide/best-practices.md)][[docs.aws.amazon](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.md)][[docs.aws.amazon](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)]

### Q5. What is the difference between an IAM user, group, role, and policy?

**Answer:**

IAM user: An identity representing a person or long-lived application identity.
IAM group: A collection of users to simplify permission management.
IAM role: An assumable identity that provides temporary credentials to users, AWS services, workloads, or external accounts.
IAM policy: A JSON permission document defining allowed or denied actions on resources under specific conditions.
For modern environments, I prefer federation for human access and IAM roles for workloads. I avoid embedding access keys in applications, source code, or CI/CD systems.

### Q6. How do you implement least privilege in AWS?

**Answer:**

I use the following process:
Start with no permissions or a narrowly scoped policy.
Identify the exact AWS actions required.
Restrict access to specific resources.
Add conditions such as source VPC endpoint, encryption requirements, tags, or MFA.
Use IAM Access Analyzer and CloudTrail activity to refine permissions.
Review permissions periodically.
Separate deployment, operational, read-only, and break-glass roles.
Use permission boundaries and SCPs .
For example, instead of granting s3:* on all buckets, I allow only the required actions on one bucket and specific prefixes.

### Q7. How would you secure CI/CD access to AWS?

**Answer:**

I use OIDC federation between the CI/CD platform and AWS IAM. The pipeline assumes a short-lived IAM role instead of storing long-lived AWS access keys.
Controls include:
Restricting the trust policy to the exact repository and branch or environment.
Separating roles for build, deployment, and production approval.
Restricting deployment permissions to specific resources.
Using protected environments and manual approval for production.
Logging all role assumptions through CloudTrail.
Scanning code, dependencies, containers, and IaC before deployment.
The trust policy itself must be narrowly scoped; a broad OIDC trust relationship can become a major supply-chain risk.

### Q8. How do you secure secrets in AWS?

**Answer:**

I use AWS Secrets Manager or Systems Manager Parameter Store rather than storing secrets in source control, AMIs, container images, or plain-text pipeline variables.
The design includes:
KMS encryption.
IAM policies scoped to individual secrets.
Automatic rotation where supported.
Versioned secret values.
Runtime retrieval rather than build-time embedding.
Application support for secret refresh.
CloudTrail monitoring for access.
No secret values in logs.
For EKS, I integrate Secrets Manager with the External Secrets Operator or a CSI driver, depending on the platform requirements.

### Q9. What is the difference between identity policy, resource policy, SCP, and permissions boundary?

**Answer:**

Identity policy: Attached to a user, group, or role and grants permissions.
Resource policy: Attached directly to a resource such as an S3 bucket, KMS key, SQS queue, or SNS topic.
SCP: Defines the maximum permissions available within an AWS Organization account or OU; it does not grant permissions by itself.
Permissions boundary: Defines the maximum permissions an IAM identity can receive.
Effective permissions are the result of the intersection of applicable permissions and restrictions. Explicit denies override allows.

## 3. AWS Networking


### Q10. Explain a production VPC design.

**Answer:**

A common production VPC design contains:
Multiple Availability Zones.
Public subnets for internet-facing load balancers or NAT gateways.
Private application subnets for EC2, ECS, or EKS workloads.
Isolated database subnets without direct internet access.
Separate route tables per subnet tier.
Internet Gateway for public traffic.
NAT Gateway for controlled outbound access from private subnets.
VPC endpoints for private access to AWS services.
Security groups as stateful workload-level controls.
Network ACLs as subnet-level stateless controls.
VPC flow logs for traffic analysis.
For larger organizations, I consider Transit Gateway, centralized egress, inspection VPCs, and AWS Network Firewall.

### Q11. What is the difference between a Security Group and a Network ACL?

**Answer:**

I use security groups as the primary control and NACLs for broad subnet-level restrictions or additional defense in depth.

### Q12. How do you troubleshoot connectivity between two EC2 instances?

**Answer:**

I check the problem systematically:
Confirm both instances are running and have the expected private IPs.
Check route tables for the source and destination subnets.
Verify security group ingress and egress rules.
Verify NACL inbound and outbound rules, including ephemeral ports.
Check host-level firewall rules such as iptables or firewalld.
Confirm the service is listening on the expected interface and port.
Check DNS resolution.
Validate VPC peering, Transit Gateway, or VPN routes if applicable.
Use VPC Reachability Analyzer, flow logs, nc, curl, and traceroute .
Check whether the service is bound only to localhost.
I separate network-path failures from application-listener failures rather than changing security groups immediately.

### Q13. What are VPC endpoints and when would you use them?

**Answer:**

VPC endpoints allow private communication between a VPC and supported AWS services without requiring traffic to traverse the public internet or NAT Gateway.
Gateway endpoints: Primarily for S3 and DynamoDB.
Interface endpoints: Powered by PrivateLink and used for services such as ECR, CloudWatch, Secrets Manager, STS, and Systems Manager.
They improve security, reduce NAT data-processing charges, and support private-subnet workloads. I also apply endpoint policies to restrict which resources can be accessed.

### Q14. How would you design AWS connectivity to an on-premises data center?

**Answer:**

For initial or lower-throughput connectivity, I may use Site-to-Site VPN with redundant tunnels. For predictable throughput and lower latency, I use Direct Connect, usually with VPN backup.
The design includes:
Redundant connections.
BGP routing.
Transit Gateway for centralized routing.
Route filtering and segmentation.
Monitoring for tunnel and BGP status.
Encryption requirements.
Failover testing.
Clear CIDR planning to prevent overlap.

## 4. EC2, Auto Scaling, and Load Balancing


### Q15. How does an Auto Scaling Group maintain availability?

**Answer:**

An Auto Scaling Group launches instances using a launch template and maintains the desired capacity across selected Availability Zones.
It can use:
Health checks.
Minimum, maximum, and desired capacity.
Target tracking scaling.
Step or scheduled scaling.
Instance refresh.
Lifecycle hooks.
Warm pools.
Capacity rebalancing for Spot Instances.
I use application load-balancer health checks, not only EC2 status checks, because an instance can be healthy at the infrastructure level while the application is unavailable.

### Q16. What is the difference between ALB, NLB, and Gateway Load Balancer?

**Answer:**

ALB: Layer 7 HTTP/HTTPS load balancing, host/path routing, redirects, authentication integrations, and WebSocket support.
NLB: Layer 4 TCP/UDP/TLS load balancing, static IP support, very high throughput, and low latency.
Gateway Load Balancer: Used to insert network appliances such as firewalls and intrusion-prevention systems into traffic paths.
I select the load balancer based on protocol, routing requirements, latency, client IP handling, and integration needs.

### Q17. How would you perform a zero-downtime EC2 deployment?

**Answer:**

I use an immutable or rolling deployment strategy:
Build and validate a new AMI.
Create a new launch template version.
Start a new instance group or use ASG instance refresh.
Register new instances with the load balancer.
Wait for health checks and readiness validation.
Shift traffic gradually or replace instances in batches.
Monitor error rate, latency, and business metrics.
Roll back to the previous launch template if thresholds are violated.
For higher-risk changes, I use blue/green deployment with separate target groups.

## 5. S3, Storage, and Data Protection


### Q18. What are important S3 security and reliability practices?

**Answer:**

I implement:
Block Public Access unless explicitly required.
Bucket policies based on least privilege.
Bucket-owner-enforced object ownership.
Versioning.
Server-side encryption with SSE-S3 or SSE-KMS.
TLS-only access using bucket policy conditions.
S3 access logging or CloudTrail data events where needed.
Lifecycle policies and intelligent tiering.
Cross-Region Replication for suitable DR requirements.
Object Lock for immutable retention requirements.
Macie or equivalent controls for sensitive data discovery.
I also ensure that application roles access only the required bucket and prefixes.

### Q19. Explain S3 storage classes and lifecycle management.

**Answer:**

S3 Standard is suited for frequently accessed data. Infrequent Access classes are useful for data accessed less often but requiring rapid retrieval. Glacier classes are appropriate for archival data with longer retrieval times.
Lifecycle rules can:
Transition objects to lower-cost storage.
Expire temporary objects.
Remove old versions.
Abort incomplete multipart uploads.
Apply different policies based on tags or prefixes.
The decision should consider access frequency, retrieval time, retention, and minimum storage-duration charges.

### Q20. How do you protect data from accidental deletion or ransomware?

**Answer:**

I use layered controls:
S3 versioning and Object Lock .
Separate backup accounts.
Cross-account and cross-Region backups.
AWS Backup policies.
KMS key separation and restricted key administration.
MFA-protected deletion for sensitive workflows.
CloudTrail and alerting for destructive API activity.
Restricted administrator access.
Restore testing.
Immutable backup retention.
Backups are not sufficient unless restoration is regularly tested.

## 6. RDS, Aurora, and Databases


### Q21. What is the difference between RDS Multi-AZ, read replicas, and Aurora?

**Answer:**

RDS Multi-AZ: Primarily improves availability through a standby instance and managed failover; it is not intended primarily for read scaling.
Read replica: Asynchronously replicates data for read scaling, reporting, or some DR scenarios.
Aurora: A cloud-optimized relational database engine with distributed storage, managed replication, read replicas, and additional scaling capabilities.
The choice depends on availability requirements, read/write workload, replication lag tolerance, engine compatibility, cost, and operational needs.

### Q22. How do you troubleshoot high database CPU or connection exhaustion?

**Answer:**

I investigate:
CloudWatch metrics such as CPU, connections, free storage, I/O, latency, and replica lag.
Performance Insights and slow-query logs.
Recent application releases or traffic changes.
Connection-pool configuration.
Long-running transactions and locks.
Missing indexes or inefficient queries.
Read/write distribution.
Database parameter settings.
Connection proxy options such as RDS Proxy.
Scaling or caching opportunities.
I first mitigate customer impact, then identify the root cause. Increasing instance size alone may hide the underlying problem.

### Q23. How would you perform a database schema change with minimal downtime?

**Answer:**

I prefer backward-compatible changes:
Add the new column or table without removing the old one.
Deploy application code that can read both formats.
Backfill data in controlled batches.
Monitor replication lag, locks, and application performance.
Switch reads and writes gradually.
Remove the old structure only after validation and a rollback window.
For large or high-risk migrations, I might use AWS DMS, CDC, blue/green database deployment, or an expand-and-contract migration pattern.

## 7. Containers and Amazon EKS

AWS provides dedicated EKS guidance for security and reliability, including pod security, runtime security, network security, and detective controls.[[docs.aws.amazon](https://docs.aws.amazon.com/eks/latest/best-practices/introduction.html)][[docs.aws.amazon](https://docs.aws.amazon.com/eks/latest/best-practices/security.html)]

### Q24. Explain the main components of Amazon EKS.

**Answer:**

EKS consists of:
AWS-managed Kubernetes control plane.
Worker nodes using managed node groups, self-managed nodes, or serverless compute such as Fargate.
VPC CNI for pod networking.
ECR for container images.
IAM integration for AWS permissions.
Kubernetes API server and authentication.
Kubernetes RBAC for authorization.
Services and ingress for traffic exposure.
Add-ons such as CoreDNS, kube-proxy, and VPC CNI.
A production cluster also requires observability, security policies, backup, upgrade planning, and workload-specific resource governance.

### Q25. What is the difference between IRSA and EKS Pod Identity?

**Answer:**

Both provide workload-level AWS permissions without attaching application permissions directly to the node role.
IRSA: Uses an IAM OIDC provider and a Kubernetes service account trust relationship.
EKS Pod Identity: Provides a newer AWS-managed association model intended to simplify workload identity and role association.
For new designs, I evaluate EKS Pod Identity where supported. For existing clusters, IRSA remains important. In both cases, IAM roles should be narrowly scoped to the workload and service account. Current EKS guidance recommends Pod Identity for new workloads and cautions against placing application permissions on node roles.[[aws-samples.github](https://aws-samples.github.io/sample-apex-skills/docs/skills/eks/eks-best-practices/)]

### Q26. How do you secure an EKS cluster?

**Answer:**

I secure multiple layers:
Private or restricted API endpoint access.
EKS access entries for cluster authentication .
Kubernetes RBAC with namespace-scoped permissions.
Pod Security Standards.
Non-root containers and read-only filesystems.
Network policies with default-deny rules.
Security groups for pods where required.
IAM Pod Identity or IRSA.
KMS encryption for Kubernetes secrets.
ECR image scanning and image signing.
Admission policies using Kyverno or OPA Gatekeeper.
Control-plane audit logs.
Runtime detection and centralized observability.
Regular patching and upgrade testing.
The security model must cover IAM, Kubernetes RBAC, network traffic, container runtime, images, secrets, and the node operating system.

### Q27. How do you troubleshoot a pod in CrashLoopBackOff?

**Answer:**

I follow this sequence:
``
```bash
kubectl describe pod <pod> -n <namespace>
```
```bash
kubectl logs <pod> -n <namespace> --previous
```
```bash
kubectl get events -n <namespace> --sort-by=.lastTimestamp
```
```bash
kubectl get pod <pod> -n <namespace> -o yaml
```
`
I check:
Application logs.
Exit code and termination reason.
Liveness and readiness probes.
Environment variables and mounted secrets.
Image entrypoint and command.
CPU and memory limits.
OOMKilled events.
File permissions.
Dependency connectivity.
Service-account permissions.
I distinguish a startup failure from a liveness-probe failure. Increasing probe delays may help startup-heavy applications, but it should not hide a real application failure.

### Q28. How do HPA, VPA, Cluster Autoscaler, and Karpenter differ?

**Answer:**

HPA: Adjusts the number of pod replicas based on metrics.
VPA: Adjusts pod CPU and memory requests or recommendations.
Cluster Autoscaler: Adds or removes nodes based on unschedulable pods and node utilization.
Karpenter: Provisions and consolidates nodes based on pending workload requirements and scheduling constraints.
A typical design may use HPA for application scaling and Karpenter or Cluster Autoscaler for node scaling. I avoid uncontrolled interaction between VPA and HPA and define resource requests carefully.

### Q29. How do you perform an EKS upgrade safely?

**Answer:**

Review Kubernetes and AWS version compatibility.
Inventory deprecated APIs and add-ons.
Test the upgrade in a non-production cluster.
Validate CoreDNS, kube-proxy, VPC CNI, ingress, storage, and monitoring versions.
Upgrade the control plane.
Upgrade managed add-ons.
Upgrade node groups using surge or blue/green replacement.
Validate PDBs, capacity, scheduling, and application health.
Monitor error rates and cluster events.
Keep a rollback or recovery plan.
I not treat an EKS upgrade as only a control-plane operation. Workload compatibility and node replacement are equally important.

## 8. CI/CD and DevSecOps


### Q30. Design a production CI/CD pipeline for AWS.

**Answer:**

A mature pipeline could contain:
Pull request validation.
Formatting, linting, and unit tests.
Dependency and secret scanning.
IaC validation and security scanning.
Container image build.
SBOM generation and image scanning.
Image signing and push to ECR.
Integration and contract testing.
Deployment to a development environment.
Automated smoke tests.
Promotion to staging.
Load or acceptance tests.
Approval and deployment to production.
Canary, blue/green, or rolling release.
Post-deployment verification and automatic rollback.
The artifact should be built once and promoted between environments. Production deployments should use short-lived credentials, approvals, audit logs, and measurable rollback criteria.

### Q31. What is the difference between rolling, blue/green, and canary deployment?

**Answer:**

For a high-risk customer-facing change, I prefer canary or blue/green with automated health checks and business-metric validation.

### Q32. How do you implement rollback in Kubernetes?

**Answer:**

For a standard Deployment, I can use:
`
```bash
kubectl rollout status deployment/<name>
```
```bash
kubectl rollout history deployment/<name>
```
```bash
kubectl rollout undo deployment/<name>
```
`
In a GitOps model, I revert the Git commit and allow the controller to reconcile the previous desired state.
For more advanced delivery, I use Argo Rollouts or a similar progressive-delivery tool with:
Error-rate analysis.
Latency checks.
Traffic weighting.
Automated promotion.
Automated abort.
Versioned manifests.
Rollback must include database compatibility and external API compatibility; reverting application containers alone may not be sufficient.

## 9. Terraform and Infrastructure as Code


### Q33. How do you manage Terraform state securely?

**Answer:**

I use:
An S3 backend with versioning.
Server-side encryption using KMS.
Restricted bucket access.
State locking using the supported locking mechanism for the chosen Terraform setup.
Separate state files for independent environments or components.
CI-based plan and apply workflows.
Restricted production apply permissions.
State backup and recovery procedures.
No secrets in outputs or variables unless unavoidable.
I avoid using local state for shared production infrastructure.

### Q34. What is Terraform drift, and how do you handle it?

**Answer:**

Drift occurs when infrastructure changes outside Terraform differ from the declared configuration.
I detect it through scheduled plans, AWS Config, CloudTrail analysis, and operational reviews. Then I decide whether to:
Import the change into Terraform.
Revert the manual change.
Update the Terraform code.
Add a lifecycle rule only when justified.
Improve access controls to prevent unmanaged changes.
I do not automatically apply a plan without understanding why drift occurred.

### Q35. How do you design reusable Terraform modules?

**Answer:**

A good module should:
Have a clear, narrow responsibility.
Expose only meaningful variables.
Use validated input types.
Provide useful outputs.
Avoid hard-coded environment values.
Pin provider and module versions.
Include tagging standards.
Support security defaults.
Include examples and documentation.
Be tested through plan and deployment validation.
I separate reusable modules from environment composition. The environment layer should express business-specific configuration, while modules implement reusable infrastructure patterns.

### Q36. Terraform plan shows destructive changes. What do you do?

**Answer:**

I stop the apply and investigate:
Identify the exact resource and attribute.
Compare the current state, configuration, and actual AWS resource.
Check provider or module version changes.
Review renames and resource address changes.
Use terraform state list and terraform state show.
Consider terraform state mv for refactoring.
Import resources where required.
Use a replacement only when it is intentional and safe.
Run the plan in a controlled environment.
Require peer review before production apply.
I never use -auto-approve for unexplained destructive changes.

## 10. Observability and SRE


### Q37. Explain the difference between metrics, logs, traces, and events.

**Answer:**

Metrics: Numerical time-series data, such as latency, CPU, error rate, and request count.
Logs: Detailed records of events or application behavior.
Traces: A request’s path across multiple services.
Events: State changes or significant occurrences that trigger actions.
Metrics are useful for alerting, logs for investigation, traces for distributed request analysis, and events for automation and correlation.

### Q38. What are SLI, SLO, SLA, and error budget?

**Answer:**

SLI: The measurement, such as successful request percentage or latency.
SLO: The internal reliability target, such as 99.9% successful requests.
SLA: A customer-facing contractual commitment, often with consequences.
Error budget: The allowed unreliability derived from the SLO.
For example, a 99.9% monthly availability SLO allows approximately 43 minutes of unavailability in a 30-day month. Teams can use the error budget to balance release velocity and reliability work.

### Q39. What makes a good production alert?

**Answer:**

A good alert is:
Actionable.
Owned by a team.
Connected to customer impact or a meaningful risk.
Based on a threshold that indicates a real problem.
Routed to the correct escalation channel.
Supported by a runbook.
Designed to avoid duplicate notifications.
Tested periodically.
I prefer SLO-based alerts and burn-rate alerts for customer-facing services rather than alerting on every infrastructure metric.

### Q40. Describe your approach to a production incident.

**Answer:**

My incident process is:
Confirm the impact and declare severity.
Assign an incident commander and communication owner.
Stabilize the system first.
Check recent deployments, infrastructure changes, traffic, and dependencies.
Use dashboards, logs, traces, and AWS service metrics.
Apply the lowest-risk mitigation.
Communicate status at regular intervals.
Validate recovery using customer-facing indicators.
Preserve evidence.
Conduct a blameless post-incident review.
Track corrective actions to completion.
The interview answer should include measurable results such as reduced MTTR, fewer repeat incidents, or improved alert quality.

## 11. Disaster Recovery and Business Continuity

AWS describes four common recovery strategies: backup and restore, pilot light, warm standby, and multi-site active/active. The appropriate choice depends on RTO, RPO, complexity, and cost.[[docs.aws.amazon](https://docs.aws.amazon.com/pdfs/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-workloads-on-aws.pdf)][[docs.aws.amazon](https://docs.aws.amazon.com/wellarchitected/2022-03-31/framework/rel_planning_for_recovery_disaster_recovery.md)][[docs.aws.amazon](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_planning_for_recovery_disaster_recovery.html)]

### Q41. Explain RTO and RPO.

**Answer:**

RTO: Maximum acceptable time to restore service after an outage.
RPO: Maximum acceptable amount of data loss measured in time.
For example, an RTO of 30 minutes means the service must be restored within 30 minutes. An RPO of 5 minutes means the business accepts losing no more than approximately five minutes of data.
I design the architecture backward from these objectives rather than selecting a DR pattern first.

### Q42. Compare AWS DR strategies.

**Answer:**

AWS describes backup and restore as having RPOs in hours and RTOs up to 24 hours, while warm standby and active/active support progressively lower recovery times.[[docs.aws.amazon](https://docs.aws.amazon.com/wellarchitected/2022-03-31/framework/rel_planning_for_recovery_disaster_recovery.md)][[docs.aws.amazon](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_planning_for_recovery_disaster_recovery.html)]

### Q43. How do you test a disaster recovery plan?

**Answer:**

I test DR through:
Backup restoration tests.
Database point-in-time recovery.
Region or service failover exercises.
DNS failover.
Application dependency validation.
Access and secret availability checks.
Capacity validation.
Communication and escalation drills.
RTO/RPO measurement.
Post-test remediation.
A DR strategy that has never been restored or failed over is only a design document.

## 12. Performance and Cost Optimization


### Q44. How do you reduce AWS cost without reducing reliability?

**Answer:**

I start with visibility:
Allocate costs by account, environment, service, and owner.
Enforce tags.
Review Cost Explorer and Cost Anomaly Detection.
Use AWS Compute Optimizer.
Identify idle or oversized resources.
Then I apply safe optimizations:
Right-size EC2, RDS, and EKS nodes.
Use Graviton where workloads support it.
Use Savings Plans for stable compute usage.
Use Spot Instances for fault-tolerant workloads.
Apply S3 lifecycle rules.
Reduce NAT Gateway data-processing cost using VPC endpoints.
Tune log retention and data volume.
Use autoscaling and scheduled shutdown for non-production.
Remove unattached EBS volumes and unused elastic IPs.
Every optimization should be validated against availability, performance, security, and operational risk.

### Q45. How do you troubleshoot high application latency?

**Answer:**

I break the latency into components:
Client-to-edge latency.
CloudFront or load-balancer latency.
Application processing time.
Database time.
Cache access time.
External dependency time.
Network or DNS delay.
I compare current values with a baseline using CloudWatch, ALB metrics, application metrics, distributed traces, logs, and database performance data. I check whether the issue is global or isolated to a path, AZ, service, dependency, or release.
I avoid scaling immediately until I understand whether the bottleneck is CPU, connection pools, database locks, network, serialization, or a downstream service.

## 13. Messaging and Event-Driven Architecture


### Q46. Compare SQS, SNS, EventBridge, and Kinesis.

**Answer:**

SQS: Durable queue for decoupling producers and consumers.
SNS: Pub/sub fan-out to multiple subscribers.
EventBridge: Event bus for routing events between AWS services, SaaS systems, and applications.
Kinesis: High-throughput streaming for ordered or near-real-time data processing.
Important design concerns include retries, visibility timeouts, dead-letter queues, idempotency, ordering, duplicate delivery, retention, and consumer scaling.

### Q47. How do you guarantee exactly-once processing?

**Answer:**

In distributed systems, exactly-once end-to-end processing is difficult. I design for at-least-once delivery with idempotent consumers.
Techniques include:
Unique event or transaction IDs.
Deduplication tables.
Idempotency keys.
Conditional writes.
Outbox pattern.
Dead-letter queues.
Retry with exponential backoff.
Visibility timeout tuning.
Consumer checkpoints.
Monitoring poison messages.
The key is that processing the same event twice must not create an incorrect business result.

## 14. Linux, Scripting, and Troubleshooting


### Q48. How do you troubleshoot high CPU on a Linux server?

**Answer:**

I check:
```bash
top
```
```bash
ps aux --sort=-%cpu | head
```
```bash
uptime
```
```bash
mpstat -P ALL
```
```bash
pidstat 1
```
Then I determine whether high CPU is caused by:
Application traffic.
A runaway process.
Garbage collection.
Encryption or compression.
Insufficient capacity.
A kernel or system process.
A recent deployment.
I correlate operating-system data with load-balancer requests, application latency, deployment history, and CloudWatch metrics before taking action.

### Q49. How do you troubleshoot memory pressure?

**Answer:**

I use:
`
```bash
free -m
```
```bash
vmstat 1
```
`
I check for memory leaks, excessive concurrency, cache growth, container limits, JVM heap behavior, and swap activity. In Kubernetes, I inspect whether the pod was OOMKilled, whether requests and limits are correctly configured, and whether the node has sufficient allocatable memory.

### Q50. What makes a production automation script reliable?

**Answer:**

A reliable script should include:
Input validation.
Explicit timeouts.
Retry with exponential backoff.
Idempotent behavior.
Clear exit codes.
Structured logs.
Safe handling of secrets.
Dry-run capability.
Concurrency controls where required.
Signal handling and cleanup.
Unit or integration testing.
Metrics or notifications for failures.
I prefer small, composable automation rather than large scripts that silently modify many resources.

## 15. Leadership and Behavioral Questions


### Q51. How do you balance delivery speed and reliability?

**Answer:**

I use engineering controls instead of relying on manual caution:
Automated tests and security checks.
Small, reversible changes.
Progressive delivery.
Feature flags.
SLOs and error budgets.
Automated rollback.
Production readiness reviews.
Runbooks and ownership.
Post-incident learning.
If the error budget is exhausted, I prioritize reliability work unless there is an exceptional business reason to accept additional risk.

### Q52. How do you handle disagreement about an architecture decision?

**Answer:**

I first clarify the objective and constraints. Then I compare options using measurable criteria such as reliability, security, cost, performance, delivery time, and operational complexity.
I document the alternatives and trade-offs, run a proof of concept or load test when necessary, and make the decision reversible where possible. Once the team agrees, I record the decision in an architecture decision record.

### Q53. How do you mentor engineers on a DevOps/SRE team?

**Answer:**

I use a combination of:
Design reviews.
Pair troubleshooting.
Runbook development.
Incident rotations.
Infrastructure code reviews.
Internal workshops.
Clear ownership and learning goals.
Follow-up feedback after incidents and projects.
The objective is to improve independent decision-making, not create dependency on a senior engineer.

### Q54. Tell me about a major production incident you handled.

**Answer:**

Use the STAR format:
Situation: What failed and what was the customer impact?
Task: What responsibility did you own?
Action: How did you detect, mitigate, communicate, and fix it?
Result: Include measurable outcomes.
Learning: Explain the preventive changes.
A strong answer includes incident severity, affected services, time to mitigation, root cause, and permanent corrective actions.

## 16. Senior-Level System Design Questions

Prepare complete answers for these scenarios:
Design a multi-account AWS platform for EKS-based microservices.
Design a two-Region disaster recovery architecture with a 15-minute RTO.
Design a secure CI/CD pipeline from GitHub to EKS without long-lived credentials.
Design a highly available payment or e-commerce platform.
Migrate a monolith running on EC2 to EKS with minimal downtime.
Reduce AWS cost by 30% while maintaining an availability SLO.
Design centralized logging and observability for multiple AWS accounts.
Design private EKS clusters that can pull images and access AWS services without public internet.
Design an event-driven order-processing system using SQS, SNS, EventBridge, and Lambda.
Plan a zero-downtime EKS version upgrade.
Design a secure landing zone for multiple development and production teams.
Design an active/passive multi-Region application with Route 53 failover.
For every system design answer, cover:
Requirements.
Assumptions.
Traffic and capacity.
Architecture.
Security.
Reliability.
Observability.
Deployment strategy.
Disaster recovery.
Cost.
Trade-offs.
`

---

## Senior-level system design questions

Prepare complete designs for these scenarios:

- Design a multi-account AWS platform for EKS-based microservices.
- Design a two-Region disaster recovery architecture with a 15-minute RTO.
- Design a secure CI/CD pipeline from GitHub to EKS without long-lived credentials.
- Design a highly available payment or e-commerce platform.
- Migrate a monolith running on EC2 to EKS with minimal downtime.
- Reduce AWS cost by 30% while maintaining an availability SLO.
- Design centralized logging and observability for multiple AWS accounts.
- Design private EKS clusters that can pull images and access AWS services without public internet.
- Design an event-driven order-processing system using SQS, SNS, EventBridge, and Lambda.
- Plan a zero-downtime EKS version upgrade.
- Design a secure landing zone for multiple development and production teams.
- Design an active/passive multi-Region application with Route 53 failover.

For every system design answer, cover:

- Requirements and assumptions
- Traffic and capacity
- Architecture and trade-offs
- Security and identity
- Reliability and observability
- Deployment strategy and rollback
- Disaster recovery
- Cost


## Quick comparison tables

### Multi-AZ vs Multi-Region

| Area | Multi-AZ | Multi-Region |
|---|---|---|
| Primary purpose | High availability within a Region | Disaster recovery, global availability, or low latency |
| Failure addressed | Availability Zone failure | Regional failure |
| Complexity | Lower | Higher |
| Cost | Moderate | High |
| Data replication | Usually synchronous or service-managed | Often asynchronous |
| DNS strategy | Standard load balancing | Route 53 failover, latency, or geolocation routing |

### Security Group vs Network ACL

| Feature | Security Group | Network ACL |
|---|---|---|
| Scope | ENI or resource | Subnet |
| Stateful | Yes | No |
| Rules | Allow only | Allow and deny |
| Evaluation | All applicable rules | Ordered rules |
| Typical use | Workload-level access control | Subnet-level boundary or explicit deny |

### Rolling vs Blue/Green vs Canary deployment

| Strategy | Description | Advantage | Risk |
|---|---|---|---|
| Rolling | Replace instances or pods gradually | Efficient resource usage | Old and new versions coexist |
| Blue/green | Maintain separate old and new environments | Fast rollback | Requires additional capacity |
| Canary | Send a small percentage of traffic to the new version | Limits blast radius | Requires traffic control and metrics |

### AWS disaster recovery strategies

| Strategy | Typical recovery profile | Cost | Example |
|---|---|---|---|
| Backup and restore | Hours to a day | Low | Restore snapshots and deploy with IaC |
| Pilot light | Tens of minutes | Low to moderate | Replicated data and minimal core services |
| Warm standby | Minutes | Moderate to high | Scaled-down but functional environment |
| Active/active | Very low recovery time when correctly designed | High | Traffic served from multiple Regions |

> Actual RTO and RPO depend on workload design, replication, automation, dependencies, and test results. Validate them rather than relying on generic estimates.

## Final interview preparation checklist

- [ ] Explain architecture decisions with trade-offs.
- [ ] Demonstrate least-privilege IAM and OIDC-based CI/CD access.
- [ ] Troubleshoot VPC, EC2, load balancer, and database connectivity.
- [ ] Explain EKS networking, workload identity, security, scaling, and upgrades.
- [ ] Demonstrate Terraform state, drift, modules, and safe plans.
- [ ] Define SLIs, SLOs, error budgets, and actionable alerts.
- [ ] Walk through an incident from detection to postmortem.
- [ ] Explain RTO/RPO and demonstrate a recovery test.
- [ ] Present one real production incident using STAR.

**DevOpsByRaham | Raham Shaik**
