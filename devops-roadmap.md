# DevOps Learning Roadmap

## Meta
- **Main project:** HiveBox (https://devopsroadmap.io/projects/hivebox/)
- **Skill-specific projects:** roadmap.sh (https://roadmap.sh/devops/projects)
- **Strategy:** HiveBox is the spine. roadmap.sh projects are prep before each HiveBox phase.
- **Level:** Starting as beginner, progressing to mid-level
- **Goal:** Cloud/DevOps Engineer role

---

## Shortcuts (for Claude)
- `/roadmap` → Show full roadmap overview
- `/phase [n]` → Show details for that phase number
- `/current` → Show what I am currently working on
- `/next` → Show the next phase or prep project to tackle
- `/checkpoint` → Show the 3 milestone checkpoints and their status
- `/status [phase n] [done|in-progress|todo]` → Update status of a phase

---

## Roadmap Overview

| Step | Type | Name | Status |
|------|------|------|--------|
| 1 | Prep | Docker basics (Basic Dockerfile) | done |
| 2 | HiveBox | Phase 2 — First app + container | done |
| 3 | Prep | CI/CD basics (GitHub Pages Deployment) | done |
| 4 | HiveBox | Phase 3 — Real API + CI pipeline | done |
| — | Milestone | Checkpoint 1 — Working API in CI | done |
| 5 | Prep | Containers & multi-service (Dockerized Service + Multi-Container App) | done |
| 6 | HiveBox | Phase 4 — Kubernetes + CD pipeline | done |
| 7 | Prep | IaC & monitoring (IaC on DigitalOcean + Azure + Prometheus & Grafana + Automated DB Backups) | done (3/3; backups completed as agreed Azure adaptation) |
| 8 | HiveBox | Phase 5 — Production-grade | done (approved CI deferral) |
| — | Milestone | Checkpoint 2 — Production-grade system | done (approved CI deferral) |
| 9 | Prep | Networking & security (Bastion Host + Linux Server Setup + Blue-Green Deployment) | done |
| 10 | HiveBox | Phase 6 — GitOps & optimization | todo |
| 11 | HiveBox | Phase 7 — Capstone (your own project) | todo |
| — | Milestone | Checkpoint 3 — Cloud/DevOps Engineer ready | todo |

---

## Foundation

---

### Step 1 — Prep: Docker basics
**Source:** roadmap.sh
**Project:** Basic Dockerfile
**URL:** https://roadmap.sh/projects/basic-dockerfile
**Status:** todo

**Why this comes first:**
HiveBox Phase 2 requires you to write a Dockerfile and run a container locally.
This project teaches you that workflow in isolation before the HiveBox codebase adds complexity.

**What you will learn:**
- Writing a Dockerfile (FROM, WORKDIR, COPY, RUN, CMD)
- Building an image with `docker build`
- Running a container with `docker run`
- Difference between an image and a container

**Prerequisites:**
- Docker Desktop installed and working (`docker run hello-world`)
- Basic terminal/command line comfort

**Done when:**
- You can build a Docker image from scratch and run it locally

---

### Step 2 — HiveBox Phase 2: First app + container
**Source:** HiveBox
**Roadmap module:** Welcome to the DevOps World
**URL:** https://devopsroadmap.io/projects/hivebox/#phase-2
**Status:** todo

**Goal:**
Build a minimal Python app, containerize it, and run it locally.

**Tasks:**
- Fork the HiveBox repository on GitHub
- Create a GitHub Kanban board for the project
- Write a Python script that prints the app version (`v0.0.1`)
- Write a Dockerfile that containerizes the app
- Build the image and run it locally
- Verify the container prints the correct version
- Open each phase as a Pull Request against your own `main` branch (never push directly)
- Document how to test the app in the README

**Tools:**
- Git
- VS Code
- Docker

**Done when:**
- Container runs locally and returns the correct version output
- Phase is merged via Pull Request

---

### Step 3 — Prep: CI/CD basics
**Source:** roadmap.sh
**Project:** GitHub Pages Deployment
**URL:** https://roadmap.sh/projects/github-actions-deployment-workflow
**Status:** todo

**Why this comes before Phase 3:**
HiveBox Phase 3 requires you to write a GitHub Actions CI workflow.
This project gives you hands-on practice with Actions syntax and workflow structure first.

**What you will learn:**
- GitHub Actions workflow YAML structure
- Triggers (on: push, pull_request)
- Jobs and steps
- Deploying a static site automatically on push

**Done when:**
- A GitHub Actions workflow runs automatically on push and deploys a static site

---

### Step 4 — HiveBox Phase 3: Real API + CI pipeline
**Source:** HiveBox
**Roadmap module:** Start — Laying the Base
**URL:** https://devopsroadmap.io/projects/hivebox/#phase-3
**Status:** todo

**Goal:**
Build real API endpoints, write unit tests, and wire up a full CI pipeline.

**Tasks:**
- Use Conventional Commits for all Git commits from this point forward
- Implement `/version` endpoint — returns the deployed app version
- Implement `/temperature` endpoint — returns average temperature from openSenseMap (data must be no older than 1 hour)
- Write unit tests for all endpoints
- Apply Docker best practices to the Dockerfile
- Create a GitHub Actions CI workflow that:
  - Lints the code (Pylint) and Dockerfile (Hadolint)
  - Builds the Docker image
  - Runs unit tests
  - Calls `/version` endpoint and verifies the response
- Set up OpenSSF Scorecard GitHub Action

**Tools:**
- Python Flask or FastAPI
- Pylint
- Hadolint
- GitHub Actions
- openSenseMap API (https://docs.opensensemap.org/)

**SenseBox IDs to use:**
- 5eba5fbad46fb8001b799786
- 5c21ff8f919bf8001adf2488
- 5ade1acf223bd80019a1011c

**Done when:**
- Two endpoints working and tested
- CI pipeline passes on every Pull Request

---

### Checkpoint 1 — Working API in CI
**Status:** todo

You have a real containerized Python API with a passing GitHub Actions CI pipeline.
The project is documented on GitHub with a clear README.
This is already a solid portfolio item for a Junior DevOps role.

---

## Intermediate

---

### Step 5 — Prep: Containers & multi-service
**Source:** roadmap.sh
**Projects:**
- Dockerized Service — https://roadmap.sh/projects/dockerized-service-deployment
- Multi-Container Application — https://roadmap.sh/projects/multi-container-service
**Status:** todo

**Why this comes before Phase 4:**
HiveBox Phase 4 introduces Kubernetes. Before dealing with Kubernetes manifests,
you need to be comfortable with multi-container deployments and Docker Compose.

**What you will learn:**
- Deploying a Dockerized app via GitHub Actions to a remote server
- Docker Compose for running multiple containers together
- Networking between containers
- Environment variable configuration across services

**Done when:**
- You can run a multi-container app locally with Docker Compose
- You understand how services communicate inside a Compose network

---

### Step 6 — HiveBox Phase 4: Kubernetes + CD pipeline
**Source:** HiveBox
**Roadmap module:** Expand — Constructing a Shell
**URL:** https://devopsroadmap.io/projects/hivebox/#phase-4
**Status:** done

**Goal:**
Deploy the app on a local Kubernetes cluster and build a full CD pipeline.

**Tasks:**
- Implement `/metrics` endpoint — returns default Prometheus metrics
- Update `/temperature` endpoint to include a status field:
  - Less than 10 → Too Cold
  - 11–36 → Good
  - More than 37 → Too Hot
- Make senseBox IDs configurable via environment variables
- Write integration tests
- Create a KIND cluster configuration with Ingress-Nginx
- Create Kubernetes core manifests to deploy the app
- Add to CI pipeline:
  - Integration tests
  - SonarQube for code quality and security analysis
  - Terrascan for Kubernetes manifest misconfiguration scanning
- Create a CD GitHub Actions workflow that:
  - Pushes a versioned Docker image to GitHub Container Registry

**Tools:**
- KIND (Kubernetes in Docker)
- kubectl
- SonarQube
- Terrascan
- GitHub Container Registry

**Done when:**
- App runs on local Kubernetes cluster
- Versioned Docker image pushed to registry on every release
- CI + CD pipelines both pass

---

### Step 7 — Prep: IaC & monitoring
**Source:** roadmap.sh
**Notion tracker:** https://www.notion.so/DevOps-Learning-Roadmap-327875ec8f1b81ce91d9e3109b6dd863
**Projects:**
- IaC on DigitalOcean (Terraform) — https://roadmap.sh/projects/iac-digitalocean
  (also ported to **Azure/AKS** — Azure is the primary cloud going forward; DO kept as reference)
- Prometheus and Grafana — https://roadmap.sh/projects/monitoring
- Automated DB Backups — https://roadmap.sh/projects/automated-backups
**Status:** done (3 of 3 projects; backups completed as agreed Azure adaptation)

**Progress:**
- ✅ IaC on DigitalOcean (Terraform) — DOKS cluster + VPC provisioned via Terraform, remote state + locking on DO Spaces, verified `kubectl get nodes` on cloud (2 nodes Ready), then destroyed. Merged via PR #33.
- ✅ IaC on Azure (Terraform) — same workload ported to **AKS**. `terraform/azure/` provisions a resource group + `azurerm_kubernetes_cluster` (2× `Standard_B2s_v2` in `swedencentral`) with SystemAssigned managed identity; remote state on an Azure Storage blob backend (`hivebox-tfstate-rg`, keyless `use_azuread_auth`). Full lifecycle verified: bootstrap → init → apply → `az group list`/portal check → destroy → verify only the state backend + NetworkWatcherRG remain. Azure is the primary cloud going forward; DO config kept in `terraform/digitalocean/` as reference.
- ✅ Prometheus and Grafana — `kube-prometheus-stack` (Helm) deployed on AKS with a HiveBox `ServiceMonitor` (label `release: monitoring`); target verified UP, 3-panel Grafana dashboard (availability / CPU / memory), then destroyed for cost. Repo artifacts: `k8s/servicemonitor.yaml`, `k8s/deployment.yaml` image tag → `v0.0.6`. Merged via PR #36.
- ✅ Automated DB Backups (agreed Azure adaptation) — Azure VM, seeded MongoDB, manual tarball, and separate restore verified on 2026-09-27; user chose Azure Blob Storage instead of upstream R2 to avoid managing a second cloud provider. Private `mongodb-backups` container, VM identity role assignment, identity-authenticated blob upload, 427 B blob in portal, byte-identical Azure download, timestamped upload from saved script as `azureuser`, active 00:00/12:00 UTC cron entry, and manual cron-command trigger with exit 0 verified. Backup-lab Azure resource group deletion verified by `az group exists --name hivebox-backups-rg` returning `false`; the downloaded local SSH key was later verified absent. An elapsed scheduled firing was intentionally not observed to avoid VM charges; the optional download-latest-and-restore script was not built.

**Why this comes before Phase 5:**
HiveBox Phase 5 uses Terraform to provision a real Kubernetes cluster and
Grafana to visualize metrics. These projects give you hands-on practice first.

**What you will learn:**
- Terraform basics: providers, resources, state, apply/destroy
- Prometheus scraping and alerting
- Grafana dashboards and data sources
- Scheduled automation (cron jobs, workflows)

**Done when:**
- You can write basic Terraform to provision cloud infrastructure
- You can set up a Prometheus + Grafana stack and create a dashboard
- You can configure a 12-hour MongoDB backup, manually verify the tarball and restore, and upload it to Azure Blob Storage

---

### Step 8 — HiveBox Phase 5: Production-grade
**Source:** HiveBox
**Roadmap module:** Transform — Finishing the Structure
**URL:** https://devopsroadmap.io/projects/hivebox/#phase-5
**Status:** done — 2026-12-19, by explicit user-approved CI deferral. Implementation merged, understanding assessment complete; deferred findings remain open below.

**Goal:**
Add caching, storage, Helm packaging, Terraform infrastructure, and end-to-end tests.

**Tasks:**
- Add Redis-compatible caching layer using Valkey
- Add S3-compatible storage using MinIO — store data every 5 minutes automatically
- Implement `/store` endpoint — triggers immediate data store to MinIO
- Extend `/metrics` with custom Prometheus metrics
- Implement `/readyz` endpoint — returns HTTP 200 unless:
  - at least `max(1, N - 1)` configured senseBoxes are inaccessible (`N` is the configured count)
  - OR cached content is older than 10 minutes (two cache cycles)
  - OR the last successfully stored snapshot is older than 10 minutes (two storage cycles)
  - Agreed adaptation (2026-10-17): intentionally replace the official majority threshold with `max(1, N - 1)`; adopt the official OR logic and two-cycle freshness limits. With three configured boxes, two inaccessible boxes trigger failure. A single MinIO save failure does not itself fail the snapshot-age condition. Readiness was implemented and verified on AKS, by Venom on KIND, and in the December KIND recovery exercise.
- Configure `/readyz` as Kubernetes readiness probe
- Create a Helm chart for the application
- Create Kustomize manifests for infrastructure resources
- Review and apply Kubernetes security best practices
- Deploy Grafana agent to collect logs and metrics (use Grafana Cloud free tier)
- Provision a Kubernetes cluster using Terraform
- Add end-to-end tests using Venom
- Run full E2E test suite in CI: spin up KIND cluster → deploy app → run tests

**Tools:**
- Valkey (Redis-compatible)
- MinIO (S3-compatible)
- Helm
- Kustomize
- Terraform
- Grafana Cloud (free tier)
- Venom (E2E testing)

**Done when:**
- Full stack running: API → caching → storage → Kubernetes → IaC → monitoring → CI/CD
- All tests pass end-to-end

**Recorded evidence (2026-12-19):**
- [PR #39](https://github.com/arashzitaly/hiveBox/pull/39) merged at `cd9832f`. Prior delivery evidence includes Valkey, MinIO, Helm/Kustomize, Terraform-provisioned AKS, Grafana metrics and logs, 65 Python tests and five Venom cases; Azure lab cleanup was verified.
- Windows KIND lab restored. Helm revision 2 introduced a bad readiness path (HTTP 404), revision 3 rolled back to revision 1, and `/readyz` recovered to 200. Scaling Valkey to zero and back to one produced `200 → 503 → 200`; the same HiveBox Pod remained Running with zero restarts.
- Understanding assessment completed with guided recall, independent predictions and live diagnostics. Strengths and remaining retrieval checks are recorded in `study-notes/learning-gaps.md`.
- [PR CI run](https://github.com/arashzitaly/hiveBox/actions/runs/45881797932): Venom passed; SonarQube failed, Terrascan was skipped and the separate SonarCloud quality gate failed. [Merge-commit Scorecard](https://github.com/arashzitaly/hiveBox/actions/runs/45883064356) passed.
- [PR #40](https://github.com/arashzitaly/hiveBox/pull/40) merged at `0cc5a16`. Its [CI run](https://github.com/arashzitaly/hiveBox/actions/runs/50509294802) passed Venom and SonarCloud Code Analysis; SonarQube scanner failed at JRE metadata with HTTP 403 while using `SONAR_TOKEN`, and CI Terrascan was skipped. [Post-merge Scorecard](https://github.com/arashzitaly/hiveBox/actions/runs/50509777898) passed.
- Independent Terrascan verification: `docker run --rm -v "$PWD:/workspace:ro" -w /workspace tenable/terrascan:1.18.11 scan -d k8s -i k8s --iac-version v1 -t k8s --skip-rules AC_K8S_0069` returned exit code 3 with 41 policies validated and 18 findings (6 high, 8 medium, 4 low). Findings cover secrets as environment variables, root admission, seccomp/AppArmor, root filesystem and probe rules; historical manifests and already-set Pod security contexts require triage against rendered active resources.
- Closure decision (2026-12-19): user explicitly approved closing Step 8 and Checkpoint 2 and beginning Step 9 with the SonarQube scanner failure deferred and Terrascan findings carried into security work. These are unresolved checks, not successful scan evidence.

---

### Checkpoint 2 — Production-grade system
**Status:** done (2026-12-19, approved CI deferral recorded under Step 8)

Full stack project: Python API, Docker, Kubernetes, Helm, Terraform, Prometheus, Grafana, CI/CD.
The GitHub repository documents the entire SDLC.
This is an interview-ready portfolio for a DevOps Engineer role.

---

## Advanced

---

### Step 9 — Prep: Networking & security
**Source:** roadmap.sh
**Projects:**
- Bastion Host — https://roadmap.sh/projects/bastion-host
- Linux Server Setup — https://roadmap.sh/projects/linux-server-setup
- Blue-Green Deployment — https://roadmap.sh/projects/blue-green-deployment
**Status:** done (all three labs and guided understanding review complete)

**Understanding:** Understanding demonstrated after guided practice. The learner verified manual rollback by version through the proxy, held traffic on Blue in a failed readiness scenario, and explained why switching releases cannot repair a shared Valkey outage. Revisit host and container ports during Phase 6 routing work. Carry the Phase 5 Terrascan findings forward into security review.

**Blue-Green Deployment:** On Mac, both releases passed readiness. Nginx on port 8080 served Blue 0.0.1, then Green 0.0.2. Stopping Green produced HTTP 502. Manual rollback restored HTTP 200 and Blue 0.0.1 with Green stopped. The lab sampled responses during a manual switch. Continuous availability and automatic failover were not demonstrated. [Study evidence and cleanup](study-notes/step7-study-progress.md#blue-green-deployment) · [Port review](study-notes/learning-gaps.md#blue-green-deployment)

**Bastion Host:** Lab and cleanup done per learner handoff. Live SSH through ProxyJump reached private-vm. Azure IP flow verify simulated allowed and denied sources. Understanding demonstrated after guided practice in the 13-question Bastion quiz. [Lab README](docs/bastion-host/README.md) documents the configuration and evidence. Bastion Host done.

**Linux Server Setup — done (2026-12-26).** On Ubuntu 24.04, a fresh SSH login using only the Windows-generated ED25519 key returned azureuser on linux-lab-vm. UFW and the Fail2Ban SSH jail survived reboot. Five security updates installed, daily APT timers and security origins verified. Azure group deletion returned false on the existence check. See [study evidence](study-notes/step7-study-progress.md#linux-server-setup) and [retrieval checks](study-notes/learning-gaps.md#linux-server-setup).

**Why this comes before Phase 6:**
HiveBox Phase 6 introduces production DNS, certificates, and policy-as-code.
These projects build the networking and security foundation you need.

**What you will learn:**
- Managing access to private infrastructure via a bastion host
- Hardening a Linux server (firewall, SSH config, fail2ban)
- Zero-downtime deployments with blue-green strategy

**Done when:**
- You understand how to secure access to cloud infrastructure
- You can implement a blue-green deployment strategy

---

### Step 10 — HiveBox Phase 6: GitOps & optimization
**Source:** HiveBox
**Roadmap module:** Optimize — Keep Improving
**URL:** https://devopsroadmap.io/projects/hivebox/#phase-6
**Status:** todo

**Goal:**
Move to a fully declarative GitOps deployment model and harden the system.

**Recommended tasks:**
- Deploy the application using ArgoCD in declarative GitOps style
- Set up ExternalDNS for automatic DNS management
- Set up Cert-Manager for automatic TLS certificate provisioning
- Automate dependency updates with Dependabot
- Set up Kyverno for Policy as Code

**Optional advanced tasks:**
- Move all external services (Grafana Cloud, Terraform Cloud) onto the cluster using open-source alternatives
- Build multi-environment clusters (Dev, Stage, Prod) with Terraform and Kustomize
- Use TestKube for better test execution
- Develop a Kubernetes Operator for app operations

**Tools:**
- ArgoCD
- ExternalDNS
- Cert-Manager
- Dependabot
- Kyverno

**Done when:**
- Application deploys declaratively via ArgoCD on every Git push
- DNS and certificates are automated
- At least one Kyverno policy is enforced

---

### Step 11 — HiveBox Phase 7: Capstone project
**Source:** HiveBox
**Roadmap module:** Capstone Project
**URL:** https://devopsroadmap.io/projects/hivebox/#phase-7
**Status:** todo

**Goal:**
Design and build your own original project using everything you have learned.
You choose the idea and the tech stack.

**Requirements:**
- Follow the same SDLC structure as HiveBox (planning → code → containers → CI/CD → IaC → monitoring)
- Document everything as if someone else will read it
- Present it as a public GitHub repository

**Done when:**
- Original project is live, documented, and publicly available on GitHub

---

### Checkpoint 3 — Cloud/DevOps Engineer ready
**Status:** todo

Two complete projects on GitHub: HiveBox (end-to-end DevOps) + your own original capstone.
Full GitOps pipeline, Kubernetes expertise, IaC, monitoring, and security hardening.
Ready to target mid-level DevOps and Cloud Engineering roles.

---

## Tools master list

| Tool | First introduced | Phase |
|------|-----------------|-------|
| Git + GitHub | Foundation | Step 1 |
| Docker | Foundation | Step 1 |
| Python (Flask/FastAPI) | Foundation | Step 4 |
| GitHub Actions | Foundation | Step 3 |
| Pylint / Hadolint | Foundation | Step 4 |
| Docker Compose | Intermediate | Step 5 |
| Kubernetes / KIND / kubectl | Intermediate | Step 6 |
| Prometheus | Intermediate | Step 6 |
| SonarQube / Terrascan | Intermediate | Step 6 |
| Helm | Intermediate | Step 8 |
| Kustomize | Intermediate | Step 8 |
| Terraform | Intermediate | Step 7 |
| Grafana | Intermediate | Step 7 |
| Valkey (Redis) | Intermediate | Step 8 |
| MinIO (S3) | Intermediate | Step 8 |
| ArgoCD | Advanced | Step 10 |
| Cert-Manager / ExternalDNS | Advanced | Step 10 |
| Kyverno | Advanced | Step 10 |

---

## Notes
## Learning sequence and gap policy — agreed 2026-10-04

- Finish the existing HiveBox roadmap before starting PlatformForge: Phase 5 -> understanding evaluation and focused remediation -> Step 9 networking/security prep -> Phase 6 -> Phase 7 capstone -> final handoff. Do not start the two curricula in parallel.
- Use realistic DevOps tickets: an application/configuration change, pipeline failure, container or Kubernetes incident, infrastructure change, deployment recovery, or monitoring/security problem. Keep each ticket small and tied to the current phase.
- Follow Understand -> learner writes -> Verify -> controlled Break -> Diagnose and recover -> Reflect and recall. The learner predicts outcomes and identifies the decisive evidence. AI explains, asks targeted diagnostics, reviews, and helps; it must not silently supply finished learning work. A full solution explicitly requested by the learner requires explain-back and a variation.
- Learn Python, Linux/networking, containers, GitHub Actions, Kubernetes, Terraform/Azure, and architecture in the tasks that expose the need. Do not require an entire Python course before CI/CD practice.
- Architecture runs throughout: explain request/data flow, component ownership, identity/access boundaries, dependency failure, deployment/rollback, observability, recovery, and cost. Keep the application's design as simple as the required deliverables allow.
- Record demonstrated gaps with triggering task/evidence, precise missing concept, priority (blocking/foundational/later), bounded study exercise, independent closure evidence, status, and a later retrieval check. Agreement or an AI-written answer does not close a gap.
- A demonstrated foundational gap may justify a short study session outside the project sequence. State the question, the completion condition, and the task to resume; this is reinforcement, not permission to add tools or project scope. Broader scope changes require an explicit roadmap revision.
- After Phase 5 deliverables are verified, assess Python/application understanding, CI/CD, containers, Kubernetes, infrastructure, and architecture using short uncoached questions plus a configuration change and a controlled failure. Record strengths as well as gaps. Remediate gaps needed for the next step; schedule non-blocking gaps without restarting completed phases.
- Repeat focused understanding checks at later phase exits. Track implementation completion separately from understanding (not assessed / needs reinforcement / demonstrated). Preserve existing delivery and mastery gates; do not invent pass evidence.
- PlatformForge starts only after the full HiveBox roadmap closes, including the capstone unless the user explicitly revises that boundary. Carry forward gap and evaluation evidence. Diagnose familiar topics first and shorten explanation where understanding is demonstrated; retain required operational outcomes and phase exit gates.
- GitHub Actions remains the primary CI tool and Azure/AKS the existing cloud direction. Azure DevOps is a later explicitly scoped extension, not a parallel pipeline curriculum. Use https://roadmap.sh/devops as a coverage reference, not a requirement to learn every tool.
- Prioritize CI/CD, containers/Kubernetes, IaC, observability, security, and operational recovery. PlatformForge golden paths and developer self-service stay in their later phases; no phase is silently removed or marked complete.

Gap register: `study-notes/learning-gaps.md`. This process update changes no phase status.

- Each HiveBox phase must be opened as a Pull Request — never push directly to main
- Use Conventional Commits from Phase 3 onward
- Document as you go — always write README updates alongside code changes
- The three checkpoints are natural stopping points if life gets busy
- Consistency over speed — one focused session per week beats sporadic marathons
