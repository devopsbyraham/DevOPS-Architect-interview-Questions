# Ansible Interview Questions & Answers

> **30 frequently asked Ansible interview questions with simple model answers** for DevOps engineers, including 7+ years experience.
> Progression: fundamentals → playbooks → roles and automation → enterprise practices → production scenarios.

## Interview roadmap

| Level | Focus | Questions |
|---|---|---:|
| 1 | Beginner — foundations | Q1–Q6 |
| 2 | Intermediate — inventory and playbooks | Q7–Q12 |
| 3 | Advanced — roles, variables and control flow | Q13–Q18 |
| 4 | Enterprise — security, scale and reliability | Q19–Q24 |
| 5 | Production scenarios and architecture | Q25–Q30 |

---

## Level 1 — Beginner: Foundations

### Q1. What is Ansible?
**Answer:** Ansible is an automation tool used to configure servers, deploy applications, and manage infrastructure. It commonly connects to Linux hosts over SSH and uses YAML playbooks to describe tasks.

### Q2. What does agentless mean in Ansible?
**Answer:** It usually does not require a permanent Ansible agent on managed Linux hosts. The control node connects remotely, commonly over SSH. Many modules still require Python on the managed host.

### Q3. What are the control node and managed node?
**Answer:** The control node is where Ansible runs. Managed nodes are the servers or devices that Ansible configures.

### Q4. What is an inventory?
**Answer:** Inventory lists the managed hosts and groups. It can be a static file or dynamically generated from a cloud or another source.

```ini
[web]
web1 ansible_host=10.0.1.10
web2 ansible_host=10.0.1.11

[db]
db1 ansible_host=10.0.2.10
```

### Q5. What is an Ansible ad hoc command?
**Answer:** It is a one-time command used to perform a task on selected hosts without writing a playbook.

```bash
ansible web -i inventory.ini -m ping
```

### Q6. What is a playbook?
**Answer:** A playbook is a YAML file containing one or more plays. Each play maps hosts to an ordered set of tasks.

---

## Level 2 — Intermediate: Inventory and Playbooks

### Q7. What is the difference between a play and a task?
**Answer:** A play targets a group of hosts and defines how to manage them. A task is one operation within the play, such as installing a package or copying a file.

### Q8. What are Ansible modules?
**Answer:** Modules are task units that perform actions, such as `package`, `copy`, `file`, `service`, `user`, and cloud resource modules. Prefer purpose-built modules over shell commands when available.

### Q9. What is idempotency?
**Answer:** Idempotency means applying the same desired-state task repeatedly leaves the system in the same intended state. For example, ensuring a service is started does not restart it unnecessarily when it is already running.

### Q10. What is the difference between `command` and `shell`?
**Answer:** `command` runs a command without shell parsing. `shell` runs through a shell and supports features such as pipes, redirection, and environment expansion. Prefer `command` unless shell features are needed.

### Q11. What are Ansible facts?
**Answer:** Facts are information gathered from managed hosts, such as OS, IP addresses, memory, and architecture. The `setup` module gathers facts, which can be used in conditions and templates.

### Q12. What are Ansible variables and where can you define them?
**Answer:** Variables store reusable values. They can be defined in playbooks, inventory, `group_vars`, `host_vars`, roles, or passed at runtime. Variable precedence determines which value wins.

---

## Level 3 — Advanced: Roles, Variables and Control Flow

### Q13. What is an Ansible role?
**Answer:** A role is a standard directory structure for reusable automation. It can organize tasks, handlers, variables, defaults, templates, files, and metadata.

### Q14. What are handlers?
**Answer:** Handlers are tasks triggered by `notify` when another task reports a change. They commonly restart or reload a service only when its configuration changes.

### Q15. What are templates in Ansible?
**Answer:** Templates use Jinja2 syntax to generate files from variables and facts. They are useful for creating environment-specific configuration files.

### Q16. What are tags?
**Answer:** Tags let you select or skip particular tasks or roles when running a playbook. They help run a focused part of a larger automation workflow.

### Q17. How do you handle errors in Ansible?
**Answer:** Use task results, `failed_when`, `changed_when`, `ignore_errors` selectively, and `block`, `rescue`, and `always` for structured error handling. Do not hide failures that should stop a deployment.

### Q18. What is the difference between `when` and loops?
**Answer:** `when` conditionally runs a task. Loops repeat a task over a list of items. They can be combined when each item needs a condition.

---

## Level 4 — Enterprise: Security, Scale and Reliability

### Q19. What is Ansible Vault?
**Answer:** Ansible Vault encrypts sensitive data such as passwords and tokens in files or variables. Protect vault passwords separately and restrict access to decrypted secrets.

### Q20. What is Ansible Galaxy?
**Answer:** Ansible Galaxy is a hub and command-line workflow for sharing and installing Ansible content, including roles and collections. Collections package modules, plugins, roles, and related content.

### Q21. What is a dynamic inventory?
**Answer:** Dynamic inventory obtains host information from an external source such as AWS, Azure, or a CMDB. It helps automation target changing infrastructure without manually maintaining host lists.

### Q22. How do you manage different environments such as dev, test, and prod?
**Answer:** Use separate inventories or inventory groups, environment-specific variables, and controlled credentials. Keep reusable logic common and protect production execution with approvals and access controls.

### Q23. How do you make Ansible runs safer?
**Answer:** Use check mode where supported, `--diff` carefully, limited host targeting, staged rollouts, backups, validation tasks, and explicit approvals for risky changes. Check mode is not a perfect simulation for every module.

### Q24. How do you improve Ansible performance?
**Answer:** Reduce unnecessary fact gathering, use efficient inventory, tune forks carefully, use SSH pipelining where appropriate, avoid repeated expensive tasks, and use `serial` for controlled batches. Measure before tuning.

---

## Level 5 — Production Scenarios and Architecture

### Q25. Ansible cannot connect to a host. How do you troubleshoot?
**Answer:** Check DNS/IP, routing, port 22 access, firewall/security groups, SSH username and key, host-key verification, privilege escalation, and the inventory variables. Test SSH directly from the control node.

### Q26. A playbook reports success, but the service is not working. What do you check?
**Answer:** Verify the service state, application logs, configuration syntax, listening port, firewall, dependencies, and health endpoint. A successful task does not automatically prove the application is healthy.

### Q27. A task runs on the wrong hosts. How do you prevent this?
**Answer:** Review inventory groups, `hosts`, patterns, limits, and group membership. For production, print or verify the target set and use `--limit` or approval gates where appropriate.

### Q28. How do you deploy an application to hundreds of servers safely?
**Answer:** Use rolling batches with `serial`, health checks, pre-deployment validation, and a rollback plan. Deploy to a small canary group first, verify, then continue in controlled batches.

### Q29. How would you provision AWS resources using Ansible?
**Answer:** Install the required AWS collection and SDK dependencies, configure credentials securely (prefer instance roles or short-lived credentials), and use the appropriate cloud modules. Apply least-privilege IAM permissions and validate the resulting resources.

### Q30. How would you structure Ansible for a large organization?
**Answer:** Separate inventories and environment variables, create reusable roles and collections, use version control and code review, manage secrets with Vault or an external secret manager, test changes, and run through controlled CI/CD workflows with auditability.

---

## Quick revision

| Topic | Remember |
|---|---|
| Ansible | Configuration and automation tool |
| Control node | Runs Ansible |
| Managed node | Host being configured |
| Inventory | List/grouping of targets |
| Playbook | YAML automation definition |
| Module | Performs a task |
| Idempotency | Repeated run keeps desired state |
| Facts | Information gathered from hosts |
| Role | Reusable automation structure |
| Handler | Runs when notified |
| Vault | Encrypts sensitive Ansible data |
| Galaxy | Shares and installs Ansible content |

## Hands-on practice checklist

- [ ] Install Ansible on a control node.
- [ ] Configure SSH access to two managed Linux hosts.
- [ ] Create static inventory with groups and variables.
- [ ] Run `ping`, `setup`, and common ad hoc commands.
- [ ] Write a playbook to install and start a web server.
- [ ] Use a template and handler to update configuration.
- [ ] Create a role and reuse it across environments.
- [ ] Encrypt a variable file with Ansible Vault.
- [ ] Test check mode, tags, and limited host execution.
- [ ] Deploy to multiple hosts in batches and verify health.

**Interview tip:** Explain the desired state, idempotency, target hosts, privilege escalation, failure handling, and how you validate the result.

**DevOpsByRaham**
