# 🏗️ Terraform Interview Questions

> **50 senior-level Terraform interview questions with model answers** for **7+ years DevOps / Cloud / Platform Engineers**.

A structured path from **Terraform fundamentals → state → modules → CI/CD → troubleshooting → security → enterprise governance → multi-account/multi-cloud → production architecture**.

## 📚 Interview Roadmap

| Level | Focus Area | Questions |
|---|---|---:|
| 🟢 Level 1 | Beginner — Foundations | Q1–Q10 |
| 🟡 Level 2 | Intermediate — State, Modules & Workflows | Q11–Q20 |
| 🔴 Level 3 | Expert — Internals, Patterns & Troubleshooting | Q21–Q30 |
| 🟣 Level 4 | Enterprise — Scale, Governance & Security | Q31–Q40 |
| 🏗️ Level 5 | Advanced Scenarios & Architecture | Q41–Q50 |

## 🧭 Quick Navigation

- [🟢 Level 1 — Beginner](#-level-1--beginner-foundations)
- [🟡 Level 2 — Intermediate](#-level-2--intermediate-state-modules-workflows)
- [🔴 Level 3 — Expert](#-level-3--expert-internals-patterns-troubleshooting)
- [🟣 Level 4 — Enterprise](#-level-4--enterprise-scale-governance-security)
- [🏗️ Level 5 — Advanced Architecture](#-level-5--advanced-scenarios--architecture)

---

## Level 1 – Beginner (Foundations)

### Q1. What is Terraform and what problems does it solve?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Terraform is an open‑source Infrastructure as Code (IaC) tool that lets you define cloud and on‑prem resources in declarative config files and provision them consistently. It solves manual, error‑prone provisioning, environment drift, and lack of versioned infrastructure.

***

</details>

### Q2. What is the difference between Terraform and other IaC tools like Ansible or CloudFormation?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- **Terraform:** multi‑cloud, declarative, focuses on provisioning (infra).  
- **Ansible:** configuration management and orchestration (mutable/immutable).  
- **CloudFormation:** AWS‑only, tightly integrated with AWS services.  
Often used together: Terraform for infra, Ansible for config.

***

</details>

### Q3. What is a Terraform provider?

<details>
<summary><strong>💡 Model Answer</strong></summary>

A provider is a plugin that enables Terraform to interact with a specific platform (AWS, Azure, GCP, Kubernetes, etc.). It defines resource types and data sources.

***

</details>

### Q4. What is a Terraform resource?

<details>
<summary><strong>💡 Model Answer</strong></summary>

A resource is a block in Terraform config that represents a piece of infrastructure (e.g., `aws_instance`, `azurerm_resource_group`). Terraform creates/updates/deletes these to match the desired state.

***

</details>

### Q5. What is the purpose of `terraform init`?

<details>
<summary><strong>💡 Model Answer</strong></summary>

`terraform init` initializes a working directory: downloads providers/modules, sets up backend, and prepares for `plan`/`apply`. Must be run before other commands in a new directory.

***

</details>

### Q6. What is the difference between `terraform plan` and `terraform apply`?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- `plan`: shows what changes Terraform will make (dry run).  
- `apply`: executes the plan and makes real changes to infrastructure.  
Best practice: always review plan before apply.

***

</details>

### Q7. What is Terraform state and why is it important?

<details>
<summary><strong>💡 Model Answer</strong></summary>

State (`terraform.tfstate`) maps real resources to your config. It tracks IDs, metadata, and dependencies. Critical for updates, deletes, and drift detection. Must be stored securely and shared in teams.

***

</details>

### Q8. Where is Terraform state stored by default?

<details>
<summary><strong>💡 Model Answer</strong></summary>

By default, in a local file `terraform.tfstate` in the working directory. For teams, use remote backends (S3+DynamoDB, Azure Blob, GCS, Terraform Cloud).

***

</details>

### Q9. What is a Terraform module?

<details>
<summary><strong>💡 Model Answer</strong></summary>

A module is a reusable, versioned package of Terraform config (resources, variables, outputs). Promotes DRY, standardization, and easier maintenance.

***

</details>

### Q10. What is the difference between `count` and `for_each`?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- `count`: creates multiple instances by index (`count.index`).  
- `for_each`: creates instances by set/map keys (`each.key`, `each.value`), more flexible and stable on changes.  
Prefer `for_each` for non‑trivial cases.

***

</details>

## Level 2 – Intermediate (State, Modules, Workflows)

### Q11. How do you manage Terraform state in a team environment?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Use a **remote backend** (e.g., S3 + DynamoDB for locking, Terraform Cloud/Enterprise). Enable state locking and encryption. Avoid local state; restrict access via IAM/RBAC.

***

</details>

### Q12. What is state locking and why is it important?

<details>
<summary><strong>💡 Model Answer</strong></summary>

State locking prevents concurrent `apply` operations that could corrupt state. Implemented via backend (e.g., DynamoDB lock table for S3). Ensures only one operation modifies state at a time.

***

</details>

### Q13. How do you organize Terraform code for multiple environments (dev/stage/prod)?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Common patterns:  
- Separate directories per env with shared modules.  
- Use workspaces (less common for strong isolation).  
- Use Terragrunt or similar for DRY env configs.  
Prefer separate state files per env.

***

</details>

### Q14. What are Terraform workspaces and when would you use them?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Workspaces allow multiple state files from the same config. Useful for lightweight env separation or testing. For strong isolation (prod vs non‑prod), prefer separate configs/state.

***

</details>

### Q15. How do you handle secrets in Terraform?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Avoid hardcoding; use variables + external secret stores (Vault, AWS Secrets Manager, Azure Key Vault).  
- Pass via env vars or CI secrets.  
- Mark sensitive variables; encrypt state at rest; restrict access.

***

</details>

### Q16. What is the difference between `variables.tf`, `outputs.tf`, and `locals.tf`?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- `variables.tf`: defines input variables.  
- `outputs.tf`: exposes values for other configs/teams.  
- `locals.tf`: defines local values for internal reuse (not exposed).

***

</details>

### Q17. How do you import existing infrastructure into Terraform?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Use `terraform import <resource> <id>` to bring resources under Terraform management, then write matching config. For large imports, use scripts or tools like `terraformer`.

***

</details>

### Q18. What is `terraform refresh` and when should you use it?

<details>
<summary><strong>💡 Model Answer</strong></summary>

`refresh` updates state from real infrastructure without changing resources. Useful to detect drift. In newer versions, integrated into `plan`; avoid standalone `refresh` in automation unless needed.

***

</details>

### Q19. How do you version Terraform providers and modules?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Providers: use `required_providers` with version constraints.  
- Modules: pin versions via `ref` (Git tags) or registry versions.  
Prevents breaking changes from upstream updates.

***

</details>

### Q20. How do you run Terraform in CI/CD pipelines securely?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Store state in remote backend with locking.  
- Use CI secrets for credentials (OIDC where possible).  
- Run `plan` on PR, `apply` on merge with approval.  
- Scan configs (checkov, tfsec) and enforce policies.

***

</details>

## Level 3 – Expert (Internals, Patterns, Troubleshooting)

### Q21. Explain how Terraform dependency resolution works.

<details>
<summary><strong>💡 Model Answer</strong></summary>

Terraform builds a dependency graph from resource references and `depends_on`. It determines create/update/destroy order. Implicit deps via attribute references are preferred; explicit `depends_on` for non‑reference dependencies.

***

</details>

### Q22. What is the difference between `depends_on` and implicit dependencies?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- **Implicit:** derived from expressions (e.g., using `aws_instance.id` in another resource).  
- **Explicit `depends_on`:** forces ordering when no direct reference exists.  
Use implicit where possible; `depends_on` sparingly.

***

</details>

### Q23. How do you detect and fix configuration drift?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Run `terraform plan` to see differences between state and real infra.  
- If manual changes are valid, update config; if not, apply to revert.  
- Use automation (scheduled plans) and policy to prevent manual changes.

***

</details>

### Q24. What are `lifecycle` rules (`create_before_destroy`, `prevent_destroy`) and when do you use them?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- `create_before_destroy`: ensures new resource is created before old is destroyed (zero‑downtime).  
- `prevent_destroy`: blocks accidental deletion; must be removed manually.  
Use for critical resources (DBs, prod LBs).

***

</details>

### Q25. How do you implement blue/green or canary deployments with Terraform?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Create two environments (blue/green) with separate resources.  
- Use `create_before_destroy` and weighted routing (ALB, Route53, service mesh).  
- Switch traffic via DNS or target group changes; destroy old after validation.

***

</details>

### Q26. How do you manage multi‑cloud deployments with Terraform?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Use multiple provider blocks with aliases (AWS, Azure, GCP).  
- Organize by logical layers (networking, compute) per cloud.  
- Use modules with provider arguments to abstract cloud specifics.

***

</details>

### Q27. How do you structure Terraform for 100+ microservices across multiple environments?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Separate root modules per service/env or per domain (networking, security, apps).  
- Use shared modules and remote state.  
- Enforce naming, tagging, and policy via CI and policy‑as‑code.

***

</details>

### Q28. How do you test Terraform code before applying to production?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Use `terraform validate`, `tflint`, `checkov`, `tfsec`.  
- Run `plan` in CI with review.  
- Use staging envs, Terratest for integration tests, and policy checks (OPA/Sentinel).

***

</details>

### Q29. How do you handle partial state issues (e.g., after refactor)?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Use `terraform state mv` to rename/move resources in state.  
- Use `terraform state rm` carefully to remove from state (backup first).  
- Re‑import if needed; always backup state before changes.

***

</details>

### Q30. What is `terraform graph` and how is it useful?

<details>
<summary><strong>💡 Model Answer</strong></summary>

`terraform graph` outputs a DOT dependency graph of resources. Useful to visualize dependencies, debug complex configs, and detect circular dependencies.

***

</details>

## Level 4 – Enterprise (Scale, Governance, Security)

### Q31. How would you design a Terraform architecture for 300+ teams and 5,000+ cloud accounts?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Central platform team provides approved modules and policies.  
- Per‑team/per‑account root modules with remote state.  
- Use Org‑level guardrails (SCP, Azure Policy) + policy‑as‑code (OPA/Sentinel).  
- Automate via CI/CD with self‑service pipelines and guardrails.

***

</details>

### Q32. How do you design a multi‑account AWS landing zone with Terraform?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Root module for Organizations, accounts, and baseline (network, IAM, logging).  
- Per‑account modules via `for_each`, remote state per account.  
- Use provider aliases with `assume_role` for cross‑account access.

***

</details>

### Q33. How do you implement modularization in Terraform at enterprise scale?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Create versioned, documented modules for common patterns (VPC, EKS, AKS, DB).  
- Enforce module usage via policy and CI templates.  
- Avoid over‑nesting; keep interfaces simple and stable.

***

</details>

### Q34. How do you manage provider versioning to avoid breaking changes in long‑lived projects?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Pin provider versions with constraints in `required_providers`.  
- Test provider upgrades in non‑prod before rolling out.  
- Use separate branches/streams for major version migrations.

***

</details>

### Q35. How do you handle Terraform upgrades (e.g., 0.12 → 1.x) in production without downtime?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Follow upgrade guides; run `terraform 0.12upgrade` / migration tools.  
- Test in non‑prod with full `plan`/`apply` cycles.  
- Schedule upgrades during maintenance windows; have rollback plan.

***

</details>

### Q36. How do you implement Terraform in a CI/CD pipeline while ensuring security of sensitive variables?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Use CI secrets or OIDC for cloud credentials.  
- Store state in encrypted remote backend with strict access.  
- Mask sensitive outputs; avoid logging secrets; use ephemeral runners.

***

</details>

### Q37. How do you enforce compliance and guardrails across all Terraform usage in an enterprise?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Policy‑as‑code (OPA, Sentinel, Terraform Cloud policies).  
- Pre‑commit hooks and CI checks (lint, security, cost).  
- Approved module catalog and reference architectures.

***

</details>

### Q38. How do you manage cost and prevent runaway spend with Terraform?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Enforce tagging, budgets, and alerts via policies.  
- Use cost estimation tools (Infracost) in CI.  
- Restrict expensive resource types/sizes via policy.

***

</details>

### Q39. How do you handle cross‑environment or cross‑account dependencies?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Use remote state data sources to read outputs from other states.  
- Use provider aliases with `assume_role` for cross‑account.  
- Minimize tight coupling; prefer event‑driven or API‑based integration.

***

</details>

### Q40. How do you design Terraform projects for disaster recovery and business continuity?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Separate states for DR region; replicate critical configs.  
- Automate DR environment provisioning.  
- Document and test restore procedures regularly.

***

</details>

## Level 5 – Advanced Scenarios & Architecture

### Q41. How would you design a Terraform setup for a multi‑region, highly available infrastructure?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Separate modules per region with provider aliases.  
- Use global resources (Route53, global LB) + regional stacks.  
- Independent state per region; automate failover via DNS/traffic manager.

***

</details>

### Q42. Your team is facing state file corruption. How would you troubleshoot and recover safely?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Stop all Terraform runs; restore from latest good backup.  
- Compare restored state with real infra via `plan`.  
- Use `state mv/rm/import` to reconcile; improve locking/backup processes.

***

</details>

### Q43. How do you implement zero‑downtime infrastructure changes with Terraform?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Use `create_before_destroy` and proper dependency ordering.  
- Blue/green or rolling patterns at resource level (ASG, LB, DB replicas).  
- Validate new resources before switching traffic/destroying old.

***

</details>

### Q44. How do you combine Terraform with configuration management (e.g., Ansible) in large environments?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Terraform provisions infra; Ansible configures OS/apps.  
- Use `local-exec` or separate CI stages; pass inventory from Terraform outputs.  
- Keep boundary clear: Terraform for infra, Ansible for config.

***

</details>

### Q45. How do you use data sources to reference existing infrastructure? Give a practical example.

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Use `data` blocks to read existing resources (VPC, subnets, images).  
- Example: `data "aws_vpc" "existing" { id = "vpc-123" }` then reference `data.aws_vpc.existing.id` in new resources.

***

</details>

### Q46. How do you handle Terraform in a regulated environment (audit, change control)?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Store all configs in Git with PR reviews and approvals.  
- Use CI to run `plan`/`apply` with audit logs.  
- Integrate with ITSM for change tickets; keep evidence of who/what/when.

***

</details>

### Q47. How do you design Terraform for a shared services platform used by many product teams?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Central platform repo with modules for networking, security, observability.  
- Product teams consume modules via versioned sources.  
- Enforce standards via policy, templates, and CI pipelines.

***

</details>

### Q48. How do you manage Terraform for ephemeral environments (per‑PR, per‑feature)?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Use CI to spin up envs with unique prefixes/namespaces.  
- Isolated state per env (backend key or workspace).  
- Auto‑destroy on PR merge/close; cost controls and quotas.

***

</details>

### Q49. How do you handle Terraform in a hybrid cloud (on‑prem + public cloud) scenario?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Use providers for on‑prem (vSphere, OpenStack) and public clouds.  
- Abstract common patterns in modules; separate states per domain.  
- Ensure network connectivity and identity integration across environments.

***

</details>

### Q50. How do you continuously improve a large Terraform codebase over time?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Regular refactoring, module extraction, and de‑duplication.  
- Enforce linting, security, and cost checks in CI.  
- Track tech debt, version upgrades, and adopt new best practices incrementally.

***

If you want, I can next:

- Turn these 50 Q&A into a **Markdown/PDF study guide** for your students.  
- Or create a **Terraform interview prep repo** with labs (e.g., “design multi‑account landing zone”, “implement blue/green with TF”, “troubleshoot state corruption”).

</details>

---

## 🎯 Interview Preparation Strategy

### 🟢 Foundation
Master Terraform, providers, resources, init/plan/apply, state, backends, modules and `count` vs `for_each`.

### 🟡 Core Terraform
Practice remote state, locking, environments, workspaces, secrets, variables, outputs, imports, provider/module versioning and secure CI/CD.

### 🔴 Expert
Focus on dependency graphs, drift, lifecycle rules, blue/green deployments, multi-cloud design, large-scale code organization, testing and state recovery.

### 🟣 Enterprise
Understand platform architecture, landing zones, modularization, provider upgrades, governance, compliance, cost controls, cross-account dependencies and DR.

### 🏗️ Architecture
Prepare for multi-region infrastructure, state corruption, zero-downtime changes, Terraform + Ansible, data sources, regulated environments, shared platforms, ephemeral environments and hybrid cloud.

## 📁 Recommended GitHub Repository Structure

```text
terraform-interview-prep/
├── README.md
├── beginner/
│   └── foundations.md
├── intermediate/
│   ├── state-management.md
│   ├── modules.md
│   └── cicd.md
├── expert/
│   ├── internals.md
│   ├── troubleshooting.md
│   ├── testing.md
│   └── patterns.md
├── enterprise/
│   ├── governance.md
│   ├── security.md
│   ├── multi-account.md
│   ├── multi-cloud.md
│   └── disaster-recovery.md
├── architecture/
│   └── production-scenarios.md
├── modules/
│   ├── networking/
│   ├── security/
│   ├── compute/
│   └── kubernetes/
├── environments/
│   ├── dev/
│   ├── staging/
│   └── production/
└── labs/
    ├── state-management/
    ├── multi-account/
    ├── multi-region/
    ├── blue-green/
    ├── policy-as-code/
    └── dr/
```

## 🧪 Recommended Hands-on Labs

- Build a remote state backend with locking and encryption
- Create reusable Terraform modules for VPC and EKS
- Implement secure Terraform CI/CD with OIDC
- Detect and remediate infrastructure drift
- Import existing AWS resources into Terraform
- Design a multi-account AWS landing zone
- Implement blue/green infrastructure changes
- Add Checkov/TFLint/Terratest validation to CI
- Implement Terraform policy-as-code
- Simulate and recover from state corruption
- Build ephemeral per-PR environments
- Design multi-region disaster recovery infrastructure

