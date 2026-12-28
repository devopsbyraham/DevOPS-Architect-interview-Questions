# Azure Cloud Engineer Interview Questions & Answers

> **40 commonly asked Azure interview questions with simple model answers** for engineers with around **5 years of Cloud / DevOps experience**.
>
> Focus: Azure fundamentals, identity, networking, compute, storage, databases, AKS, CI/CD, Terraform, monitoring, security, and production troubleshooting.
>
> **DevOpsByRaham | Raham Shaik**

---

## Interview roadmap

| Level | Focus area | Questions |
|---|---|---:|
| Level 1 | Foundations | Q1–Q8 |
| Level 2 | Core Azure services | Q9–Q16 |
| Level 3 | Networking, identity and security | Q17–Q24 |
| Level 4 | DevOps, AKS and operations | Q25–Q32 |
| Level 5 | Production scenarios | Q33–Q40 |

## How to prepare

For each question:
1. Understand the short answer.
2. Explain it in your own words.
3. Give one practical example.
4. For scenario questions, explain how you would troubleshoot and validate the fix.

---

# Level 1 — Beginner: Azure Foundations

### Q1. What is Microsoft Azure?

**Answer:** Microsoft Azure is a cloud computing platform. It provides services for compute, networking, storage, databases, identity, security, analytics, and application hosting. Teams use Azure to build, deploy, and operate applications without managing every physical infrastructure component.

### Q2. What is the difference between a Region and an Availability Zone?

**Answer:**
- **Region:** A geographical area containing one or more Azure datacenters.
- **Availability Zone:** A physically separate location within a supported region, with independent power, cooling, and networking.

Use Availability Zones to improve resilience against a datacenter-level failure. Not every Azure service or region supports zones in the same way, so verify service availability before designing.

### Q3. What is a Resource Group?

**Answer:** A Resource Group is a logical container for Azure resources that share a lifecycle or management boundary. It helps organize, deploy, monitor, and control access to resources.

**Example:** Keep the resources for one application environment—such as a VM, NIC, disk, and public IP—in a resource group.

### Q4. What is an Azure Subscription?

**Answer:** A Subscription is a management, billing, and access boundary in Azure. Resources are created inside subscriptions. Organizations often separate subscriptions by environment, team, workload, or security boundary.

### Q5. Explain the Azure management hierarchy.

**Answer:** A common hierarchy is:

`Management Group → Subscription → Resource Group → Resource`

Management Groups help apply governance across multiple subscriptions. Policies and access controls can be assigned at different scopes and inherited by child scopes.

### Q6. What is Azure Resource Manager (ARM)?

**Answer:** Azure Resource Manager is the management layer used to deploy and manage Azure resources. It provides a consistent control plane for resource creation, updates, access control, tagging, and policy enforcement.

### Q7. What is the difference between Azure Portal, Azure CLI, and Azure PowerShell?

**Answer:**
- **Azure Portal:** Browser-based graphical interface.
- **Azure CLI:** Cross-platform command-line tool, commonly using `az` commands.
- **Azure PowerShell:** PowerShell modules and cmdlets for Azure management.

Use automation tools such as CLI, PowerShell, Bicep, or Terraform for repeatable infrastructure operations.

### Q8. What is an Azure Resource Manager (ARM) template?

**Answer:** An ARM template is a declarative JSON file that describes Azure infrastructure. Azure uses it to deploy resources consistently. Bicep is a more concise language that compiles to ARM templates.

---

# Level 2 — Intermediate: Core Azure Services

### Q9. What is an Azure Virtual Machine?

**Answer:** An Azure Virtual Machine is an on-demand compute resource that runs Windows or Linux. You select the VM size, image, disks, networking, and availability options based on workload requirements.

### Q10. What is a VM Scale Set?

**Answer:** Virtual Machine Scale Sets let you deploy and manage a group of load-balanced VMs. They support scaling the number of instances and are useful for applications that need consistent VM fleets.

### Q11. What is the difference between Availability Set and Availability Zone?

**Answer:**
- **Availability Set:** Distributes VMs across fault domains and update domains within a datacenter environment.
- **Availability Zone:** Places resources in separate physical zones within a region.

Availability Zones generally provide stronger datacenter-level isolation where supported. Choose based on service support, availability needs, and cost.

### Q12. What is an Azure Storage Account?

**Answer:** A Storage Account provides scalable storage services such as Blob, Files, Queues, and Tables. It is used for objects, file shares, messages, and NoSQL key-value data depending on the storage service.

### Q13. What is the difference between Blob Storage and Azure Files?

**Answer:**
- **Blob Storage:** Object storage for unstructured data such as images, backups, logs, and documents.
- **Azure Files:** Managed file shares accessible using protocols such as SMB and, for supported configurations, NFS.

Choose based on how applications access the data.

### Q14. What are the Blob access tiers?

**Answer:** Common online tiers include Hot, Cool, and Cold; Archive is an offline tier with different retrieval behavior. Select a tier based on access frequency, retention, retrieval latency, and transaction costs. Check current regional and account support before using a tier.

### Q15. What is Azure App Service?

**Answer:** Azure App Service is a managed platform for hosting web applications and APIs. Azure manages much of the underlying infrastructure, while developers focus on application code, configuration, scaling, and deployment.

### Q16. What is Azure SQL Database?

**Answer:** Azure SQL Database is a managed relational database service based on SQL Server technology. Microsoft manages many infrastructure and platform tasks, while customers manage schema, queries, data, and workload configuration.

---

# Level 3 — Advanced: Networking, Identity and Security

### Q17. What is an Azure Virtual Network (VNet)?

**Answer:** A VNet is a logically isolated network in Azure. It allows Azure resources to communicate with each other, the internet, and on-premises networks through configured connectivity.

### Q18. What is a Network Security Group (NSG)?

**Answer:** An NSG contains inbound and outbound allow or deny rules for network traffic. It can be associated with a subnet or network interface. Rules are evaluated by priority, with lower numbers evaluated first.

### Q19. What is the difference between NSG and Azure Firewall?

**Answer:**
- **NSG:** Provides basic stateful network traffic filtering at subnet or NIC level.
- **Azure Firewall:** A managed, centralized network security service with capabilities such as application and network rules, threat intelligence, and centralized traffic inspection.

Use NSGs for workload-level segmentation and Azure Firewall when centralized network control and inspection are required.

### Q20. What is VNet Peering?

**Answer:** VNet Peering connects two Azure virtual networks over the Microsoft backbone. Peered VNets can communicate using private IP addresses, subject to routing and security rules. Peering is not transitive by default.

### Q21. What is the difference between VPN Gateway and ExpressRoute?

**Answer:**
- **VPN Gateway:** Connects networks over encrypted VPN tunnels across the internet.
- **ExpressRoute:** Provides private connectivity between on-premises networks and Microsoft cloud services through a connectivity provider.

Choose based on latency, bandwidth, resilience, connectivity requirements, and cost.

### Q22. What is Azure Load Balancer versus Application Gateway?

**Answer:**
- **Azure Load Balancer:** Layer 4 load balancing for TCP and UDP traffic.
- **Application Gateway:** Layer 7 web traffic load balancing with HTTP/HTTPS routing features and optional Web Application Firewall.

Choose based on protocol and application-layer routing needs.

### Q23. What is Microsoft Entra ID (formerly Azure Active Directory)?

**Answer:** Microsoft Entra ID is Microsoft's cloud identity and access management service. It supports authentication, single sign-on, multifactor authentication, conditional access, and application identities.

### Q24. What is the difference between Azure RBAC and Microsoft Entra roles?

**Answer:**
- **Azure RBAC:** Controls access to Azure resources, such as VMs, storage accounts, and networks, at Azure scopes.
- **Microsoft Entra roles:** Control access to identity directory tasks, such as managing users, groups, and identity settings.

Assign the narrowest role at the narrowest appropriate scope.

---

# Level 4 — Expert: DevOps, AKS and Operations

### Q25. What is a Managed Identity in Azure?

**Answer:** Managed Identity gives an Azure resource an identity in Microsoft Entra ID so it can access supported services without storing credentials in code. Use system-assigned or user-assigned managed identities and grant only required permissions.

### Q26. What is Azure Key Vault?

**Answer:** Azure Key Vault securely stores and controls access to secrets, keys, and certificates. Applications should access secrets using managed identity where possible, with permissions scoped to the required vault objects.

### Q27. What is Azure Kubernetes Service (AKS)?

**Answer:** AKS is Azure's managed Kubernetes service. Azure manages the Kubernetes control plane, while the customer manages worker node pools, workloads, networking choices, identity, policies, and operational configuration according to the selected AKS mode and features.

### Q28. How does a pod access Azure services securely from AKS?

**Answer:** Use Microsoft Entra Workload ID with Kubernetes service accounts and federated identity credentials, where supported. This allows workloads to obtain tokens for Azure resources without embedding client secrets. Assign least-privilege Azure roles to the workload identity.

### Q29. What is Azure Container Registry (ACR)?

**Answer:** ACR is a managed private registry for storing and managing container images and related artifacts. AKS can pull images from ACR using an appropriately configured identity and permissions.

### Q30. How do you deploy an application to AKS?

**Answer:** A common process is:
1. Build and test the application.
2. Build and scan the container image.
3. Push the image to ACR.
4. Deploy Kubernetes manifests or Helm charts.
5. Verify rollout and readiness.
6. Monitor application health and roll back if required.

Use immutable image tags or digests rather than repeatedly overwriting a production tag.

### Q31. What is Azure DevOps?

**Answer:** Azure DevOps is a suite of development tools. Common services include Azure Repos for source control, Azure Pipelines for CI/CD, Azure Boards for work tracking, Azure Test Plans for testing, and Azure Artifacts for package management.

### Q32. How do you implement CI/CD using Azure Pipelines?

**Answer:** Store pipeline YAML in source control. A typical pipeline includes checkout, build, tests, code and dependency scans, artifact publishing, deployment to lower environments, approval gates, and production deployment. Use service connections with secure authentication and least privilege.

---

# Level 5 — Production Scenarios and Troubleshooting

### Q33. A VM is running, but you cannot connect through SSH or RDP. How do you troubleshoot?

**Answer:**
1. Confirm VM power state and boot diagnostics.
2. Check public/private IP and DNS.
3. Review NSG rules and effective security rules.
4. Check route tables, VPN or Bastion connectivity, and firewall paths.
5. Verify the guest OS firewall and SSH/RDP service.
6. Check credentials, keys, and account access.
7. Use Azure Bastion, Serial Console, or Run Command where appropriate.

Do not open SSH or RDP to the entire internet as a quick fix.

### Q34. An application hosted on an Azure VM is slow. What do you check?

**Answer:** Check Azure Monitor metrics for CPU, memory where available through guest monitoring, disk latency/IOPS, network throughput, and VM throttling. Then inspect application logs, database latency, dependency calls, connection pools, and recent deployments. Identify the bottleneck before resizing the VM.

### Q35. A VM cannot access the internet. What do you investigate?

**Answer:** Check subnet route tables, NSGs, Azure Firewall or network virtual appliances, NAT Gateway or outbound connectivity configuration, DNS, and guest OS firewall. Confirm the VM has a supported outbound path; do not assume that assigning a private IP automatically provides internet access.

### Q36. An AKS pod is in `CrashLoopBackOff`. How do you troubleshoot?

**Answer:**

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace> --previous
kubectl get events -n <namespace> --sort-by=.lastTimestamp
kubectl get pod <pod-name> -n <namespace> -o yaml
```

Check application logs, exit code, probes, environment variables, secrets, image, resource limits, OOMKilled status, and dependency connectivity. Fix the cause rather than simply increasing probe delays.

### Q37. An AKS pod is stuck in Pending. What do you check?

**Answer:** Check pod events and scheduling messages. Common causes include insufficient CPU or memory, node selectors, taints and tolerations, affinity rules, unbound persistent volume claims, quota limits, and unavailable node capacity.

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl get nodes
kubectl get pvc -n <namespace>
kubectl get events -n <namespace> --sort-by=.lastTimestamp
```

### Q38. How do you monitor Azure infrastructure and applications?

**Answer:** Use Azure Monitor for platform metrics and alerts, Log Analytics workspaces for queryable logs, and Application Insights for application performance and distributed tracing. Define actionable alerts, dashboards, retention, ownership, and runbooks.

### Q39. How do you secure an Azure environment for production?

**Answer:**
- Use Microsoft Entra ID, MFA, and least-privilege RBAC.
- Prefer managed identities and workload identity over stored credentials.
- Store secrets in Key Vault.
- Apply NSGs, private endpoints, and centralized network controls where appropriate.
- Use Azure Policy for governance.
- Enable Defender for Cloud recommendations and security monitoring as required.
- Enable diagnostic logs and activity auditing.
- Patch systems and scan images and dependencies.
- Protect backups and test recovery.

### Q40. How would you design a highly available application on Azure?

**Answer:** Start with availability, latency, RTO, RPO, security, and cost requirements. A typical design may include:
- Azure Front Door or Traffic Manager where global routing is needed.
- Application Gateway or Load Balancer based on traffic requirements.
- Multiple Availability Zones where supported.
- VM Scale Sets, App Service, or AKS for compute.
- Zone-resilient database and storage configuration.
- Private networking and managed identities.
- Azure Monitor, Log Analytics, and Application Insights.
- Backup, tested recovery, and infrastructure as code.

Remove single points of failure and validate the design with load, failover, and restore tests.

---

## Quick revision sheet

| Topic | Remember |
|---|---|
| Region | Geographic Azure area |
| Availability Zone | Separate physical location within a region |
| Resource Group | Logical resource lifecycle container |
| Subscription | Billing and management boundary |
| ARM | Azure resource management layer |
| VNet | Private virtual network |
| NSG | Stateful network traffic rules |
| Azure Firewall | Centralized managed network firewall |
| VNet Peering | Private connectivity between VNets |
| Entra ID | Identity and access management |
| Azure RBAC | Permissions on Azure resources |
| Managed Identity | Azure resource identity without stored credentials |
| Key Vault | Secrets, keys, and certificates |
| AKS | Managed Kubernetes service |
| ACR | Private container registry |
| Azure Monitor | Monitoring and alerting platform |
| Log Analytics | Query and analyze collected logs |
| Application Insights | Application performance monitoring |

## Hands-on practice checklist

- [ ] Create a Resource Group and deploy a Linux VM.
- [ ] Create a VNet with public and private subnets.
- [ ] Configure NSG rules and test connectivity.
- [ ] Create a Storage Account and upload a Blob.
- [ ] Create a Key Vault and access a secret using Managed Identity.
- [ ] Configure VNet Peering and verify private connectivity.
- [ ] Deploy a web application to App Service.
- [ ] Create an Azure Container Registry and push an image.
- [ ] Deploy a sample application to AKS.
- [ ] Configure workload identity for an AKS application.
- [ ] Create an Azure DevOps YAML pipeline.
- [ ] Provision Azure resources using Terraform or Bicep.
- [ ] Configure Azure Monitor alerts and a Log Analytics query.
- [ ] Troubleshoot a VM connectivity issue and an AKS pod failure.

## How to answer a 5-year experience scenario

Use this simple structure:

1. **Understand the impact:** Which users, application, region, and environment are affected?
2. **Check evidence:** Metrics, logs, events, recent deployments, and configuration.
3. **Narrow the scope:** Identity, network, compute, storage, database, or application.
4. **Mitigate safely:** Restore service without creating a larger security or availability risk.
5. **Validate:** Confirm recovery using user-facing checks and monitoring.
6. **Prevent recurrence:** Document root cause, corrective actions, and automation.

## Interview preparation advice

For a 5-year Azure Cloud / DevOps role, be ready to explain not only what a service does, but also:
- Why you selected it.
- How you secure it.
- How it scales.
- How it fails.
- How you monitor it.
- How you troubleshoot it.
- How you automate it using Terraform, Bicep, Azure CLI, or Azure Pipelines.

**DevOpsByRaham | Raham Shaik**
