Level 1 – Beginner (Foundations)

Q1. What is GitHub Actions and what problems does it solve?
A: GitHub Actions is GitHub’s built‑in CI/CD and automation platform that lets you define workflows to automate software development tasks (build, test, security scan, deploy, release, etc.) directly inside your repositories.
It solves: manual repetitive tasks, inconsistent environments, slow feedback loops, and fragmented tooling by providing event‑driven, versioned, and auditable automation.

Q2. Where are GitHub Actions workflow files stored in a repository?
A: Workflow YAML files are stored in the .github/workflows/ directory at the root of the repository.
Each .yml or .yaml file in this folder defines one or more workflows.

Q3. What is the basic structure of a GitHub Actions workflow YAML file?
A: A minimal workflow looks like:

text
name: CI

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "Hello from GitHub Actions"
Key top‑level keys: name, on, jobs, and inside jobs: runs-on, steps.

Q4. What is the difference between a workflow, a job, and a step?
A:

Workflow: A complete automation defined in a YAML file; triggered by events.

Job: A set of steps that run on the same runner; jobs can run in parallel or sequentially.

Step: An individual task in a job; can be an action (uses:) or a shell command (run:).

Q5. What does the on: key do in a workflow file? Give examples of common events.
A: The on: key defines which GitHub events trigger the workflow.

Common events: push, pull_request, release, workflow_dispatch (manual), schedule (cron), issues, workflow_run.

Q6. How do you trigger a workflow on every push to main and on every pull request?
A:

text
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
This runs the workflow on pushes to main and on PRs targeting main.

Q7. What is a runner in GitHub Actions? What are the differences between GitHub‑hosted and self‑hosted runners?
A: A runner is the compute environment where jobs execute.

GitHub‑hosted runners: Managed by GitHub, fresh VM per job, predefined OS/images, billed by minute.

Self‑hosted runners: Machines you manage (on‑prem or cloud), reusable across jobs, more control over tools/network, no per‑minute GitHub billing (but you pay infra).

Q8. How do you specify the operating system for a job?
A: Using runs-on in the job:

text
jobs:
  build:
    runs-on: ubuntu-latest
Common values: ubuntu-latest, windows-latest, macos-latest, or specific versions like ubuntu-24.04.

Q9. What is the difference between uses: and run: in a step?
A:

uses: runs a GitHub Action (reusable component) from the Marketplace or a local path.

run: executes a shell command directly on the runner (bash, pwsh, etc.).

Q10. How do you use an action from the GitHub Marketplace in your workflow?
A: Reference it with uses: and a version tag:

text
steps:
  - uses: actions/checkout@v4
  - uses: actions/setup-node@v4
    with:
      node-version: '20'
You find actions on the GitHub Marketplace and pin them by version (e.g., @v4).

Level 2 – Intermediate (Core CI/CD Skills)
Q11. How do you pass data between steps and jobs in a workflow?
A:

Between steps (same job): Use environment variables, GITHUB_OUTPUT, and GITHUB_ENV.

Between jobs: Use job outputs (mapped from step outputs) and reference them via needs.<job>.outputs.

Example (step output):

text
steps:
  - id: version
    run: echo "version=1.2.3" >> $GITHUB_OUTPUT

outputs:
  version:
    value: ${{ steps.version.outputs.version }}
Q12. What are environment variables in GitHub Actions and how do you define them at workflow, job, and step level?
A: Environment variables are key‑value pairs available to steps.

Defined at:

text
env:
  GLOBAL_VAR: hello

jobs:
  build:
    env:
      JOB_VAR: world
    steps:
      - run: echo $GLOBAL_VAR $JOB_VAR
        env:
          STEP_VAR: "!"
Scope: workflow > job > step (later overrides earlier).

Q13. How do you use secrets in GitHub Actions? Where are they configured?
A: Secrets are encrypted values (tokens, passwords, keys) stored in GitHub and accessed as ${{ secrets.NAME }}.

Configured in:

Repo settings → Secrets and variables → Actions (repo secrets)

Org settings (org secrets)

Environment settings (env secrets).

Usage:

text
steps:
  - run: echo ${{ secrets.DEPLOY_TOKEN }}
Q14. How do you create and use environment‑specific secrets (e.g., staging vs production)?
A: Create Environments in the repo (e.g., staging, production) and add secrets per environment.
In the workflow:

text
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - run: echo ${{ secrets.DEPLOY_KEY }}
Only jobs targeting that environment can access its secrets.

Q15. What is a matrix strategy and when would you use it? Give an example.
A: A matrix lets you run the same job with multiple configurations (OS, Node versions, DBs, etc.) in parallel.

text
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest]
        node: [18, 20]
    steps:
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
This runs 4 jobs: 2 OS × 2 Node versions.

Q16. How do you cache dependencies (e.g., npm, pip, Maven) in GitHub Actions? Why is caching important?
A: Use the actions/cache action (or language‑specific setup actions with built‑in caching) to store dependency directories between runs.

text
- uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
Caching reduces build time and cost by avoiding repeated downloads.

Q17. What are artifacts in GitHub Actions? How do you upload and download them?
A: Artifacts are files produced by a workflow (build outputs, test reports, logs) that you can download from the UI or use in other jobs.

Upload:

text
- uses: actions/upload-artifact@v4
  with:
    name: build-output
    path: dist/
Download in another job:

text
- uses: actions/download-artifact@v4
  with:
    name: build-output
    path: dist/
Q18. How do you conditionally run a job or step using if: expressions?
A: Use if: with expressions based on contexts (github, success(), failure(), etc.).

text
steps:
  - run: echo "Only on main"
    if: github.ref == 'refs/heads/main'

jobs:
  deploy:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
Q19. How do you manually trigger a workflow from the GitHub UI? What is workflow_dispatch?
A: Define a workflow_dispatch trigger:

text
on:
  workflow_dispatch:
    inputs:
      environment:
        description: 'Environment'
        required: true
        default: 'staging'
Then in the repo → Actions tab, select the workflow and click Run workflow, providing inputs.

Q20. How do you restrict a workflow to specific branches, tags, or paths?
A: Use filters under on::

text
on:
  push:
    branches: [main, 'release/*']
    tags: ['v*']
    paths:
      - 'src/**'
      - '.github/workflows/ci.yml'
This runs only when matching branches/tags change and only if specified paths are modified.

Level 3 – Expert (Advanced Patterns & Security)
Q21. How do you design a multi‑stage CI/CD pipeline (build → test → security scan → deploy) in GitHub Actions?
A: Define separate jobs with dependencies via needs::

text
jobs:
  build:
    ...
  test:
    needs: build
    ...
  security:
    needs: test
    ...
  deploy:
    needs: security
    environment: production
    ...
Each stage runs only if the previous succeeds, enforcing a clear pipeline.

Q22. How do you implement job dependencies using needs:? How does this affect execution order?
A: Use needs: to specify which jobs must complete before a job runs.

text
jobs:
  build: ...
  test:
    needs: build
  deploy:
    needs: [build, test]
Jobs without dependencies run in parallel; dependent jobs wait until all listed jobs succeed.

Q23. How do you handle failures in a workflow? Explain continue-on-error, failure(), and always().
A:

continue-on-error: true on a step/job lets the workflow continue even if that step fails.

if: failure() runs a step/job only if a previous step failed.

if: always() runs regardless of success/failure (e.g., for notifications or cleanup).

Q24. How do you debug a failing GitHub Actions workflow? What are ACTIONS_STEP_DEBUG, actions/debug, and log inspection techniques?
A:

Enable debug logging by setting ACTIONS_STEP_DEBUG=true (as a repo/org secret or env) to get verbose logs.

Use actions/debug or add explicit echo/print steps to inspect variables.

Inspect logs in the Actions tab, expand steps, and look for error messages, exit codes, and truncated outputs.

Q25. How do you implement concurrency control to avoid overlapping deployments? Explain concurrency: with groups and cancel‑in‑progress.
A: Use the concurrency: key to group runs and optionally cancel in‑progress runs:

text
concurrency:
  group: deploy-${{ github.ref }}
  cancel-in-progress: true
This ensures only one deployment per branch runs at a time; newer runs cancel older in‑progress ones.

Q26. How do you create and use composite actions? When would you prefer them over reusable workflows?
A: A composite action bundles multiple steps into a single reusable action using shell steps in action.yml.

Use when: you want a reusable set of steps that behave like a single action, with inputs/outputs, but still run in the caller’s job context.
Prefer reusable workflows when you need full job‑level isolation, separate runners, or environment controls.

Q27. How do you create a custom JavaScript or Docker action? What files are required (action.yml, entrypoint, etc.)?
A:

JavaScript action:

action.yml (metadata, inputs, outputs, main entrypoint)

index.js (or compiled bundle) using @actions/core / @actions/github.

Docker action:

action.yml pointing to a Dockerfile

Dockerfile and source code inside the container image.

action.yml defines name, description, inputs, outputs, runs (with using: node20 or using: docker).

Q28. How do you secure a workflow against supply chain attacks? Discuss pinning action versions, using hashes, and Dependabot.
A:

Pin actions to full commit SHAs instead of tags (e.g., actions/checkout@<sha>).

Use Dependabot to auto‑update action versions and detect vulnerable dependencies.

Review third‑party actions, limit permissions (permissions:), and use org‑level allowed actions lists.

Q29. How do you use OIDC in GitHub Actions to authenticate to cloud providers (AWS, Azure, GCP) without long‑lived secrets?
A: Configure the cloud provider to trust GitHub’s OIDC issuer (token.actions.githubusercontent.com) and map GitHub subjects to IAM roles.
In the workflow, use actions like aws-actions/configure-aws-credentials, azure/login, or google-github-actions/auth with role-to-assume and no static secrets.

This gives short‑lived, workload‑identity tokens instead of storing long‑lived keys.

Q30. How do you implement branch protection rules and required status checks with GitHub Actions?
A: In repo settings → Branches, define branch protection rules (e.g., for main) requiring:

Pull request reviews

Status checks to pass before merging.

Configure your CI workflow to report status checks (default for workflows triggered on PRs). GitHub then blocks merges until required checks succeed.

Level 4 – Enterprise (Scale, Governance, and Production Patterns)
Q31. How do you design reusable workflows for an organization? How are they called and versioned?
A: Store workflows under .github/workflows/ in a central repo and mark them as reusable (on: workflow_call).

Call from another repo:

text
jobs:
  call-ci:
    uses: org-name/shared-workflows/.github/workflows/ci.yml@main
    with:
      node-version: '20'
Version by branch/tag (e.g., @v1, @release/1.x) and treat them like internal libraries.

Q32. How do you structure GitHub Actions for a monorepo with multiple services and shared libraries?
A:

Use path filters to run workflows only when specific service directories change.

Create shared reusable workflows for common patterns (build, test, deploy).

Organize workflows per service (e.g., ci-service-a.yml, ci-service-b.yml) or use a single workflow with matrix + path detection.

Q33. How do you use path filters and code owners to run workflows only for affected services in a monorepo?
A: Use paths/paths-ignore in on::

text
on:
  push:
    paths:
      - 'services/service-a/**'
Combine with CODEOWNERS to assign reviewers per path; workflows can use changed files to decide which jobs to run (e.g., via dorny/paths-filter).

Q34. How do you implement environment deployment rules (e.g., required reviewers, wait timers, branch restrictions) in GitHub Environments?
A: In repo settings → Environments, configure:

Required reviewers (people/teams who must approve deployments)

Wait timer before deployment proceeds

Branch policies (only allow deploys from specific branches).

Reference the environment in the job:

text
environment: production
GitHub enforces rules before running the job.

Q35. How do you manage secrets at scale across multiple repos and environments? Discuss org‑level secrets, environments, and secret rotation.
A:

Use organization‑level secrets for values shared across repos.

Use environment secrets for env‑specific values (staging vs prod).

Implement secret rotation processes (e.g., periodic rotation, automated via scripts) and limit secret scope to least privilege.

Avoid duplicating secrets in many repos; centralize where possible.

Q36. How do you optimize billing and runner costs in GitHub Actions? Discuss job duration, concurrency, self‑hosted runners, and larger runners.
A:

Minimize job duration: optimize steps, use caching, parallelize sensibly.

Control concurrency to avoid unnecessary parallel jobs.

Use self‑hosted runners for heavy or frequent workloads to reduce billed minutes.

Choose appropriate runner sizes; larger runners cost more per minute, so right‑size based on workload.

Monitor usage in org/repo insights.

Q37. How do you implement auto‑scaling self‑hosted runners (e.g., on Kubernetes, EC2, or VM scale sets) for enterprise workloads?
A:

Use tools like actions-runner-controller (Kubernetes), GitHub Actions Runner Scale Set (Azure), or custom scripts on EC2/VMs.

Configure autoscaling based on queue length or job demand.

Ensure secure registration (short‑lived tokens), network isolation, and cleanup of idle runners.

This gives elastic capacity while keeping control over the environment.

Q38. How do you enforce security policies across all workflows in an organization? Discuss required workflows, org policies, and CodeQL/SAST integration.
A:

Use org‑level allowed actions and required workflows to mandate security scans (e.g., CodeQL, dependency review).

Enforce minimum permissions (permissions:) and restrict GITHUB_TOKEN scopes.

Integrate CodeQL, SAST, and dependency scanning as required checks for PRs.

Combine with branch protection and required status checks.

Q39. How do you integrate dependency review and vulnerability scanning (Dependabot, CodeQL, third‑party scanners) into your CI/CD pipelines?
A:

Enable Dependabot for version updates and security alerts.

Add dependency review action in PR workflows to block vulnerable dependencies.

Run CodeQL or third‑party scanners (Snyk, Trivy, etc.) as CI steps and require them to pass before merge.

Q40. How do you implement blue/green or canary deployments using GitHub Actions with cloud providers or Kubernetes?
A:

Use deployment actions/CLI (e.g., aws deploy, az, gcloud, kubectl, Helm) within jobs to orchestrate blue/green or canary.

Leverage environments and manual approvals for production cutover.

Implement health checks and automated rollback logic in the workflow based on deployment status.

Pattern: deploy to green, run tests, switch traffic, then decommission blue.

Level 4 – Advanced Scenarios & Architecture
Q41. How do you design a multi‑region, multi‑account deployment pipeline using GitHub Actions and OIDC?
A:

Use OIDC to assume roles in each target account/region without static secrets.

Create jobs or steps per region/account, using aws-actions/configure-aws-credentials (or equivalent) with different role-to-assume and aws-region.

Orchestrate ordering (e.g., deploy to non‑prod regions first, then prod) using needs: and environment controls.

Q42. How do you handle large binary assets and Git LFS in CI/CD pipelines efficiently?
A:

Enable Git LFS in the checkout step (lfs: true in actions/checkout).

Cache LFS objects where possible and avoid re‑fetching unchanged binaries.

For very large artifacts, consider storing them in object storage (S3, Blob, GCS) and downloading only what’s needed in CI.

Q43. How do you implement dynamic matrix builds based on changed files or runtime data?
A:

Use a step to detect changed paths (e.g., dorny/paths-filter) and output a JSON list.

Pass that as a matrix via fromJSON() in the job’s strategy.matrix.

This lets you dynamically build/test only affected services or components.

Q44. How do you use workflow artifacts and outputs to pass build metadata (version, commit SHA, image tags) between pipelines and downstream systems?
A:

Write metadata to GITHUB_OUTPUT at job level and expose as job outputs.

Upload metadata files (e.g., manifest.json) as artifacts and download them in downstream workflows.

Downstream systems (deployments, release notes) consume these via API or artifact download.

Q45. How do you implement rollback strategies in GitHub Actions when a deployment fails in production?
A:

Capture previous stable version/image tag as an output or artifact.

On failure (using if: failure()), trigger a rollback job that redeploys the last known good version.

Optionally integrate with feature flags or traffic management to revert quickly.

Q46. How do you integrate GitHub Actions with external event sources (e.g., webhooks, message queues, Jira, ServiceNow) to trigger workflows?
A:

Use repository_dispatch or workflow_dispatch triggered via API from external systems.

Set up webhooks from tools like Jira/ServiceNow to call GitHub’s API and dispatch events.

Optionally use a small middleware service to translate events into GitHub dispatch payloads.

Q47. How do you implement compliance and audit requirements (e.g., SOX, ISO) using GitHub Actions logs, artifacts, and retention policies?
A:

Enable audit logs at org level and export them to SIEM/storage.

Use workflow artifacts to store evidence (test reports, approval logs, deployment manifests).

Configure retention policies for workflows and artifacts to meet compliance timelines.

Document processes and map workflows to control requirements.

Q48. How do you design disaster recovery for your CI/CD system (e.g., runner failures, GitHub outages, secret leaks)?
A:

Use self‑hosted runners in multiple zones/regions for resilience.

Have backup repos/mirrors and documented manual deployment runbooks if GitHub is unavailable.

Implement secret rotation and revocation procedures; store emergency break‑glass credentials securely off‑platform.

Test DR scenarios periodically.

Q49. How do you implement feature flag–based deployments and progressive rollouts using GitHub Actions?
A:

Integrate with a feature flag provider (LaunchDarkly, Split, etc.) via API/actions in the workflow.

Deploy code with flags disabled, then gradually enable for subsets of users via flag rules.

Use GitHub Environments and manual approvals to control rollout stages (canary → 10% → 50% → 100%).

Q50. How do you govern and standardize GitHub Actions across a large organization? Discuss templates, reusable workflows, policies, and internal developer platforms.
A:

Provide workflow templates and reusable workflows for common patterns (CI, security, deploy).

Enforce org policies: allowed actions, required workflows, minimum permissions, and branch protection rules.

Build an internal developer platform (IDP) that abstracts GitHub Actions behind standardized pipelines and self‑service interfaces.
