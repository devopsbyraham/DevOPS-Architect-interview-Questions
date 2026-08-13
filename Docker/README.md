# 🐳 Docker Interview Questions

> **50 senior-level Docker interview questions with model answers** for **7+ years DevOps / SRE engineers**.

A structured path from **Docker fundamentals → image optimization → networking → security → CI/CD → enterprise governance → production troubleshooting → architecture**.

## 📚 Interview Roadmap

| Level | Focus Area | Questions |
|---|---|---:|
| 🟢 Level 1 | Beginner — Foundations | Q1–Q10 |
| 🟡 Level 2 | Intermediate — Core Usage & Patterns | Q11–Q20 |
| 🔴 Level 3 | Expert — Internals, Security & Performance | Q21–Q30 |
| 🟣 Level 4 | Enterprise — Hardening, Governance & Scale | Q31–Q40 |
| 🏗️ Level 5 | Advanced Scenarios & Architecture | Q41–Q50 |

## 🧭 Quick Navigation

- [🟢 Level 1 — Beginner](#-level-1--beginner-foundations)
- [🟡 Level 2 — Intermediate](#-level-2--intermediate-core-usage--patterns)
- [🔴 Level 3 — Expert](#-level-3--expert-internals-security-performance)
- [🟣 Level 4 — Enterprise](#-level-4--enterprise-hardening-governance-scale)
- [🏗️ Level 5 — Advanced Architecture](#-level-5--advanced-scenarios--architecture)

---

## Level 1 – Beginner (Foundations)

### Q1. What is Docker and how is it different from a virtual machine?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Docker is a containerization platform that packages applications and dependencies into lightweight, isolated containers sharing the host OS kernel. VMs run full guest OSes on a hypervisor, making them heavier and slower to start. Containers are faster, more portable, and use fewer resources.

***

</details>

### Q2. What are Docker images and containers?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- **Image:** Immutable, read‑only template with app code, libs, and config.  
- **Container:** Runnable instance of an image with a writable layer on top.

***

</details>

### Q3. What is a Dockerfile?

<details>
<summary><strong>💡 Model Answer</strong></summary>

A text file with instructions (`FROM`, `RUN`, `COPY`, `CMD`, etc.) that defines how to build a Docker image.

***

</details>

### Q4. What is the difference between `COPY` and `ADD` in a Dockerfile?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- `COPY`: copies local files/directories into the image.  
- `ADD`: can also fetch remote URLs and auto‑extract tarballs.  
Best practice: use `COPY` unless you need `ADD`’s extra features.

***

</details>

### Q5. What is Docker Hub?

<details>
<summary><strong>💡 Model Answer</strong></summary>

A public registry for storing and sharing Docker images. Also supports private repos and organizations.

***

</details>

### Q6. How do you create a Docker image?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Use `docker build`:

```bash
docker build -t myapp:1.0 .
```

This reads `Dockerfile` in the current directory and tags the image as `myapp:1.0`.

***

</details>

### Q7. How do you start, stop, and remove a container?

<details>
<summary><strong>💡 Model Answer</strong></summary>

```bash
docker start <container>
docker stop <container>
docker rm <container>
```

Use `-f` to force removal if needed.

***

</details>

### Q8. How is data persisted in Docker containers?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Via **volumes** or **bind mounts**. Containers’ writable layers are ephemeral; volumes store data outside the container lifecycle.

***

</details>

### Q9. What is the purpose of the `.dockerignore` file?

<details>
<summary><strong>💡 Model Answer</strong></summary>

It tells Docker which files/directories to exclude from the build context, reducing build time and image size.

***

</details>

### Q10. What command lists all running containers?

<details>
<summary><strong>💡 Model Answer</strong></summary>

`docker ps` (add `-a` for all, including stopped).

***

</details>

## Level 2 – Intermediate (Core Usage & Patterns)

### Q11. How do you optimize a Dockerfile for smaller image size?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Use minimal base images (e.g., `alpine`, `distroless`).  
- Combine `RUN` commands to reduce layers.  
- Remove unnecessary files/dependencies.  
- Use multi‑stage builds.

***

</details>

### Q12. What are multi‑stage builds and why are they useful?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Multi‑stage builds use multiple `FROM` statements to separate build and runtime environments. Only final artifacts are copied to the final image, reducing size and attack surface.

***

</details>

### Q13. What is the difference between bind mounts and volumes?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- **Bind mount:** maps a host path into the container; host‑dependent.  
- **Volume:** managed by Docker (`/var/lib/docker/volumes`); portable, better for backups and sharing.

***

</details>

### Q14. What is the difference between `ENTRYPOINT` and `CMD`?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- `ENTRYPOINT`: sets the main executable; harder to override.  
- `CMD`: default args to `ENTRYPOINT` or default command; easier to override at runtime.  
Combined: `ENTRYPOINT` defines binary, `CMD` provides defaults.

***

</details>

### Q15. How can you share data between containers?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Use shared **volumes** or **named volumes** mounted into multiple containers. For networking, use user‑defined bridge networks.

***

</details>

### Q16. How do you expose ports in a Docker container?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Use `EXPOSE` in Dockerfile (documentation) and `-p` at runtime:

```bash
docker run -p 8080:80 myapp
```

Maps host port 8080 to container port 80.

***

</details>

### Q17. Explain Docker networking. What are the default network drivers?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Docker provides network isolation and connectivity. Default drivers:  
- `bridge` (default for single host)  
- `host` (shares host network)  
- `none` (no network)  
- `overlay` (multi‑host, Swarm)  
- `macvlan` (direct L2 connectivity).

***

</details>

### Q18. How does Docker Compose work and what are its key benefits?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Compose uses `docker-compose.yml` to define multi‑container apps (services, networks, volumes). Benefits: one‑command up/down, env‑specific overrides, easy local dev stacks.

***

</details>

### Q19. How do you scale services using Docker Compose?

<details>
<summary><strong>💡 Model Answer</strong></summary>

With `--scale` (v2) or in Compose v3+ with Swarm:

```bash
docker-compose up --scale web=3
```

Or use `deploy.replicas` in Swarm mode.

***

</details>

### Q20. How do you troubleshoot a non‑starting container?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Check exit code: `docker inspect`.  
- View logs: `docker logs`.  
- Run interactively with override command: `docker run -it --entrypoint sh`.  
- Validate image, env vars, volumes, and ports.

***

</details>

## Level 3 – Expert (Internals, Security, Performance)

### Q21. What is the difference between Docker Swarm and Kubernetes?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- **Swarm:** built‑in orchestrator, simpler, good for small/medium setups.  
- **Kubernetes:** more powerful, complex, ecosystem‑rich, standard for large‑scale production.  
Swarm is easier; K8s offers more control and features.

***

</details>

### Q22. How does Docker ensure container isolation?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Using Linux **namespaces** (PID, net, mount, UTS, IPC, user) for isolation and **cgroups** for resource limits. Images are layered and immutable; containers get a writable layer.

***

</details>

### Q23. What are cgroups and namespaces in the context of Docker?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- **Namespaces:** isolate resources (processes, network, filesystem) per container.  
- **Cgroups:** limit and account for CPU, memory, I/O per container.

***

</details>

### Q24. How would you monitor Docker containers in production?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Use metrics exporters (e.g., `docker stats`, cAdvisor, node_exporter).  
- Integrate with Prometheus/Grafana, Datadog, etc.  
- Monitor CPU, memory, I/O, restarts, and OOM kills.

***

</details>

### Q25. What are best practices for securing Docker containers?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Run as non‑root user.  
- Drop capabilities (`--cap-drop=ALL`, add only needed).  
- Use read‑only root filesystem where possible.  
- Scan images for vulnerabilities (Trivy, Snyk, Docker Scout).  
- Keep images and daemon updated.

***

</details>

### Q26. How do you deal with image vulnerabilities?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Scan images in CI and registry (Trivy, Snyk, Docker Scout).  
- Patch base images and dependencies.  
- Use minimal/distroless images.  
- Enforce policies (only allow scanned, signed images).

***

</details>

### Q27. Can you explain the lifecycle of a Docker container?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Created → Running → Paused (optional) → Stopped → Removed.  
Images are immutable; containers are ephemeral instances with a writable layer.

***

</details>

### Q28. What are the performance implications of using Docker?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Generally low overhead vs VMs, but:  
- Storage driver and filesystem layers add some I/O cost.  
- Networking (NAT, overlays) adds latency.  
- Misconfigured resource limits can cause contention.

***

</details>

### Q29. How do you implement CI/CD with Docker?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Build images in CI (Jenkins, GitLab CI, GitHub Actions).  
- Run tests inside containers.  
- Push images to registry.  
- Deploy to K8s/Swarm/VMs using image tags.

***

</details>

### Q30. What’s the difference between `--link`, user‑defined bridge networks, and overlay networks?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- `--link`: legacy, static links; not recommended.  
- **User‑defined bridge:** DNS‑based service discovery on a single host.  
- **Overlay:** multi‑host networking (Swarm/K8s) using VXLAN.

***

</details>

## Level 4 – Enterprise (Hardening, Governance, Scale)

### Q31. What is a Software Bill of Materials (SBOM), and why is it important in Docker?

<details>
<summary><strong>💡 Model Answer</strong></summary>

SBOM is a complete inventory of all packages/libs in an image. Important for:  
- Vulnerability management.  
- Compliance and supply‑chain transparency.  
- Faster incident response.

***

</details>

### Q32. How do Docker image signing and verification improve container security?

<details>
<summary><strong>💡 Model Answer</strong></summary>

They ensure only trusted, untampered images are used. Tools: Docker Content Trust (DCT), cosign, Notary. Prevents supply‑chain attacks and enforces policy.

***

</details>

### Q33. What role does GitOps play in Docker‑based deployments?

<details>
<summary><strong>💡 Model Answer</strong></summary>

GitOps stores desired state (manifests, Compose files, K8s YAML) in Git. CI/CD or agents (Argo CD, Flux) reconcile cluster to match Git. Improves auditability, rollback, and consistency.

***

</details>

### Q34. How is eBPF changing container monitoring and observability?

<details>
<summary><strong>💡 Model Answer</strong></summary>

eBPF enables low‑overhead, kernel‑level tracing of containers (network, syscalls, performance) without agents in every container. Tools like Cilium, Pixie use eBPF for deep observability.

***

</details>

### Q35. How can AI improve Docker operations in enterprise environments?

<details>
<summary><strong>💡 Model Answer</strong></summary>

AI can:  
- Suggest Dockerfile optimizations.  
- Detect anomalous container behavior.  
- Auto‑tune resource limits.  
- Prioritize vulnerabilities based on context.

***

</details>

### Q36. How do you optimize Docker images for faster deployments and lower storage usage?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Multi‑stage builds, minimal base images.  
- Layer caching best practices (order instructions wisely).  
- Remove build tools, caches, and docs.  
- Use shared base images and registry deduplication.

***

</details>

### Q37. How do you store Docker credentials securely in CI/CD?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Use CI secrets (GitHub Secrets, GitLab CI variables, Jenkins credentials).  
- Avoid hardcoding; use `docker login` with env vars.  
- Prefer OIDC / short‑lived tokens where supported.

***

</details>

### Q38. Container can’t reach the internet — possible reasons?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- DNS misconfiguration.  
- Proxy settings missing.  
- Network policies / firewall rules.  
- Wrong network driver or no default route.

***

</details>

### Q39. “Port already in use” error — how do you resolve it?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Find process: `lsof -i :<port>` or `netstat`.  
- Stop conflicting service or change host port mapping.  
- In Compose, adjust `ports` mapping.

***

</details>

### Q40. Disk usage too high from Docker — how do you clean up safely?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- `docker system df` to inspect usage.  
- `docker system prune` (containers, networks, images, volumes).  
- Remove dangling images: `docker image prune -a`.  
- Set log rotation and retention policies.

***

</details>

## Level 5 – Advanced Scenarios & Architecture

### Q41. You updated a Dockerfile but the container still uses old code — why?

<details>
<summary><strong>💡 Model Answer</strong></summary>

Likely due to **image caching** or using an old image tag.  
- Rebuild with `--no-cache` if needed.  
- Ensure you’re running the new image tag/digest.  
- Clear old images if tags are reused.

***

</details>

### Q42. How do you debug a container that keeps exiting immediately?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Check logs: `docker logs`.  
- Inspect exit code: `docker inspect`.  
- Override entrypoint: `docker run -it --entrypoint sh`.  
- Validate env vars, configs, and dependent services.

***

</details>

### Q43. How do you persist application logs from a container?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Write logs to stdout/stderr and capture via logging driver (json‑file, fluentd, etc.).  
- Or mount a volume/bind mount for log files.  
- Ship logs to central system (ELK, Loki, Splunk).

***

</details>

### Q44. How do you check environment variables inside a running container?

<details>
<summary><strong>💡 Model Answer</strong></summary>

```bash
docker exec <container> env
# or
docker inspect --format='{{range .Config.Env}}{{println .}}{{end}}' <container>
```

***

</details>

### Q45. Design a secure, multi‑tenant Docker platform for multiple teams.

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Use K8s or Swarm with namespaces/projects per team.  
- Enforce resource quotas and network policies.  
- Central image registry with RBAC and scanning.  
- Use Pod Security Standards / seccomp / AppArmor profiles.  
- Audit logs and image signing.

***

</details>

### Q46. How would you migrate a legacy monolith into Docker without rewriting everything?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Containerize as‑is first (lift‑and‑shift).  
- Externalize config (env vars, volumes).  
- Add health checks and logging.  
- Gradually refactor into services (strangler pattern).

***

</details>

### Q47. How do you implement zero‑downtime deployments with Docker?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Use orchestrator (K8s/Swarm) with rolling updates.  
- Health checks and readiness probes.  
- Blue/green or canary via multiple versions and traffic shifting.  
- Automated rollback on failure.

***

</details>

### Q48. How do you handle secrets (passwords, tokens) in Docker securely?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Avoid env vars in images; use secrets management (Docker Swarm secrets, K8s Secrets, Vault).  
- Mount secrets as files with restricted permissions.  
- Rotate regularly; audit access.

***

</details>

### Q49. How do you limit container resources and prevent noisy neighbors?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Use `--memory`, `--cpus`, `--blkio` flags or Compose `deploy.resources`.  
- In K8s, set requests/limits.  
- Monitor and alert on throttling/OOM.

***

</details>

### Q50. You need to run Windows and Linux containers on the same host — what are the constraints and design options?

<details>
<summary><strong>💡 Model Answer</strong></summary>

- Docker Desktop can switch between Linux/Windows modes but not run both simultaneously easily.  
- In production, use separate hosts or VMs for each OS.  
- For mixed workloads, use K8s with node selectors/taints for OS‑specific nodes.

***

If you want, I can next:

- Turn these 50 Q&A into a **Markdown/PDF study guide** for your students.  
- Or create a **Docker interview prep repo** with labs (e.g., “optimize a fat image”, “design secure multi‑tenant setup”, “troubleshoot exit code 137”).

</details>

---

## 🎯 Interview Preparation Strategy

### 🟢 Foundation
Master images, containers, Dockerfiles, registries, volumes and core commands.

### 🟡 Core Usage
Practice image optimization, multi-stage builds, networking, Compose and container troubleshooting.

### 🔴 Expert
Focus on namespaces, cgroups, monitoring, security, vulnerabilities, performance and CI/CD.

### 🟣 Enterprise
Understand SBOM, image signing, GitOps, eBPF, AI operations, secure credentials, networking and governance.

### 🏗️ Architecture
Practice real production scenarios: stale images, crashing containers, logging, multi-tenancy, migrations, zero-downtime deployments, secrets and resource isolation.

## 📁 Recommended GitHub Repository Structure

```text
docker-interview-prep/
├── README.md
├── beginner/
│   └── foundations.md
├── intermediate/
│   ├── dockerfile.md
│   ├── networking.md
│   └── compose.md
├── expert/
│   ├── internals.md
│   ├── security.md
│   └── performance.md
├── enterprise/
│   ├── governance.md
│   ├── supply-chain-security.md
│   └── observability.md
├── architecture/
│   └── production-scenarios.md
├── labs/
│   ├── image-optimization/
│   ├── container-security/
│   ├── docker-compose/
│   ├── troubleshooting/
│   └── zero-downtime-deployment/
└── examples/
    ├── Dockerfiles/
    ├── compose/
    └── scripts/
```

## 🧪 Recommended Hands-on Labs

- Optimize a large Docker image using multi-stage builds
- Build a production-ready Docker Compose stack
- Troubleshoot a container with exit code `137`
- Implement Docker image vulnerability scanning
- Configure secure container networking
- Implement non-root containers
- Build a zero-downtime deployment
- Design a secure multi-tenant container platform


