<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark-v7.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light-v7.svg" />
  <img alt="Uddhav Jain — DevOps at SIG, Infra, SRE and ADLC" src="./assets/header-dark-v7.svg" width="100%" />
</picture>

**DevOps Engineer, MMA Team @ SIG** · Drexel CS '27 · Philadelphia / Remote · **[AMD ROCm Certified Associate](https://www.credly.com/badges/dde3047f-f728-488a-bb59-cecf7514c375/linked_in_profile)** · [Email](mailto:uddhavjain04@gmail.com) · [LinkedIn](https://linkedin.com/in/uddhavjain)

---

### Shipped Systems

| Repository | Scope | Invariant & Evidence | Stack |
| --- | --- | --- | --- |
| **[AgentOS](https://github.com/numbpun/agentos)** | Solo | Hierarchical execution trace, deterministic routing, HITL approval gates, [6 Nix flakes](https://github.com/numbpun/agentos/tree/main/environments) + [7 architecture docs](https://github.com/numbpun/agentos/tree/main/docs). | Next.js, Node, Nix, Ollama |
| **[quadlet-tailscale-relay](https://github.com/numbpun/quadlet-tailscale-relay)** | Solo | Tailscale-isolated rootless Podman + systemd Quadlet, mode-600 secrets, `ffprobe` validation, **34 relay unit tests** ([`relay/tests`](https://github.com/numbpun/quadlet-tailscale-relay/tree/main/relay/tests), [`sendtv-relay.container`](https://github.com/numbpun/quadlet-tailscale-relay/blob/main/deploy/sendtv-relay.container)). | Python `aiohttp`, Podman, Quadlet, Tailscale |
| **[mcp-calendar-guard](https://github.com/numbpun/mcp-calendar-guard)** | Solo | Blocks unapproved external writes behind remote-auth MCP, dry-run gates ([`CALENDAR_SAFETY.md`](https://github.com/numbpun/mcp-calendar-guard/blob/main/docs/CALENDAR_SAFETY.md)), and [`AGENT_CONTRACTS.md`](https://github.com/numbpun/mcp-calendar-guard/blob/main/docs/AGENT_CONTRACTS.md) — 12 specs, `Dockerfile` + `fly.toml`. | Node, Docker, Fly.io, MCP |
| **[VocalStars](https://github.com/xlz1047/VocalStars)** | Team · Eval & Infra | Multi-container Docker Compose stack backed by **12 evaluation & contract reports** (`H0–H4.5` pipeline contracts, `N0–N4` NanoPitch tests). | Python, Docker Compose |

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/adlc-workflow-v7-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/adlc-workflow-v7-light.svg" />
  <img alt="2-track ADLC workflow: Plan with mattpocock/skills and Build and Gate with pstack" src="./assets/adlc-workflow-v7-dark.svg" width="100%" />
</picture>

<p align="center"><sub>Workflow templates: <a href="https://github.com/mattpocock/skills"><code>mattpocock/skills</code></a> (spec &amp; tracer-bullet slicing) + <a href="https://github.com/painhardcore/pstack"><code>pstack</code></a> (TDD, unslop &amp; runtime proof).</sub></p>

### Experience *(employer & research work; private code)*

- **SIG — Susquehanna International Group (DevOps Engineer, MMA Team · Current):** Production monitoring, job scheduling, VCS, administration, and release automation (`Nagios`, `Tidal`, `GitLab`, `Perforce`, `Octopus Deploy`).
- **Revancer (Co-op · Software & DevOps, 2024):** Centralized logging across **50+ K3s microservices** (Fluent Bit + NFS + Grafana); Trivy/Syft CI gates (**217 CVEs blocked** pre-deploy); Go YAML validator → Kafka → Node-RED.
- **PECO / Exelon (Co-op · Data Engineer, 2025):** Rebuilt tariff-simulation ETL in Azure Data Factory (**20M+ records, 95% faster** across 3 environments); Streamlit self-service tool (**−85%** ad-hoc requests).
- **EESI Lab (Research Assistant, 2023–24):** Automated SLURM/HPC preprocessing for **4,000 genomic datasets** (**2h → 36m**; **96.31%** species-ID accuracy).

### Currently Exploring

- **Agent Safety & Shared Context:** RBAC policies for autonomous agents, least-privilege MCP guardrails, and `pgvector` shared team context.
- **AI Home Lab:** Self-hosted GPU lab running local inference and **Wan2.2** video-editing workflows *(private repo)*.
- **Certifications:** **[AMD ROCm Certified Associate](https://www.credly.com/badges/dde3047f-f728-488a-bb59-cecf7514c375/linked_in_profile)** *(AMD · Aug 2026 – Aug 2028)* · GCP Certification *(in progress)*.

### Stack & Agentic Tooling

- **Infra & Ops:** Kubernetes / K3s, Podman (rootless + Quadlet), Docker, Linux / systemd, Nix flakes, Tailscale, SLURM, Nagios, Tidal, GitLab, Perforce, Octopus Deploy
- **Security & Observability:** Trivy, Syft, `gitleaks`, Fluent Bit, Grafana
- **Languages & Data:** Go, Python, TypeScript / Node.js, SQL, Kafka, Azure Data Factory
- **Agentic Orchestration:** Orca, Herdr · **Execution:** Claude Code, Codex, Devin, Antigravity · **Protocols:** MCP

<p align="center">
  <img src="./assets/swarm-agents.jpg" width="300" alt="Pixel-art swarm of golden critters around blue clawfoot tubs with music equals abc bubble" />
  <br />
  <sub><em>Fig. 1 — Keeping the swarm scoped, traced, and out of prod. <code>♪ = abc</code></em></sub>
</p>

<p align="center"><sub>Looking for the editorial / lab version? <a href="./README.atelier.md">Field Notes →</a></sub></p>
