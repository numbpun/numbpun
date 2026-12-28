<p align="center">
  <img src="./assets/swarm-agents.jpg" width="680" alt="Pixel-art Thronglets swarm around blue clawfoot bathtubs with music equals abc bubble" />
</p>

```text
 _  _ _   _ __  __ ___ ___ _   _ _  _
| \| | | | |  \/  | _ ) _ \ | | | \| |
| .` | |_| | |\/| | _ \  _/ |_| | .` |
|_|\_|\___/|_|  |_|___/_|  \___/|_|\_|   ♪ = abc
```

<p align="center">
  <b>uddhav jain</b> (<code>@numbpun</code>) · devops @ <b>SIG (MMA)</b> · philly · keeping the swarm scoped, traced &amp; out of prod
</p>

<p align="center">
  <a href="https://www.credly.com/badges/dde3047f-f728-488a-bb59-cecf7514c375/linked_in_profile"><b>AMD ROCm Certified Associate</b></a> ·
  <a href="mailto:uddhavjain04@gmail.com">email</a> ·
  <a href="https://linkedin.com/in/uddhavjain">linkedin</a> ·
  <a href="./README.atelier.md">field notes</a>
</p>

---

### `~/shipped`

| repo | who | what it actually enforces | stack |
| --- | --- | --- | --- |
| **[AgentOS](https://github.com/numbpun/agentos)** | solo | hierarchical traces, deterministic routing, HITL approval gates, [6 Nix flakes](https://github.com/numbpun/agentos/tree/main/environments) + [7 docs](https://github.com/numbpun/agentos/tree/main/docs) | next.js, node, nix, ollama |
| **[quadlet-tailscale-relay](https://github.com/numbpun/quadlet-tailscale-relay)** | solo | rootless Podman + systemd Quadlet over Tailscale, mode-600 secrets, `ffprobe` checks, **34 unit tests** ([`relay/tests`](https://github.com/numbpun/quadlet-tailscale-relay/tree/main/relay/tests), [`sendtv-relay.container`](https://github.com/numbpun/quadlet-tailscale-relay/blob/main/deploy/sendtv-relay.container)) | python, aiohttp, podman, tailscale |
| **[mcp-calendar-guard](https://github.com/numbpun/mcp-calendar-guard)** | solo | remote-auth MCP that blocks unapproved writes via dry-run gates ([`CALENDAR_SAFETY.md`](https://github.com/numbpun/mcp-calendar-guard/blob/main/docs/CALENDAR_SAFETY.md), [`AGENT_CONTRACTS.md`](https://github.com/numbpun/mcp-calendar-guard/blob/main/docs/AGENT_CONTRACTS.md)) — 12 specs, `Dockerfile` + `fly.toml` | node, docker, fly.io, mcp |
| **[VocalStars](https://github.com/xlz1047/VocalStars)** | team | docker-compose stack + **12 eval &amp; contract reports** (`H0–H4.5`, `N0–N4`) measuring pitch models on real singing | python, docker compose |

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/adlc-workflow-v7-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/adlc-workflow-v7-light.svg" />
  <img alt="2-track ADLC workflow: Plan with mattpocock/skills and Build and Gate with pstack" src="./assets/adlc-workflow-v7-dark.svg" width="100%" />
</picture>

<p align="center"><sub>how the swarm doesn't eat the codebase: <a href="https://github.com/mattpocock/skills"><code>mattpocock/skills</code></a> + <a href="https://github.com/painhardcore/pstack"><code>pstack</code></a></sub></p>

### `~/day-job & past`

- **SIG — DevOps Engineer, MMA Team** *(now)* · monitoring, job scheduling, VCS, admin, release automation (`Nagios`, `Tidal`, `GitLab`, `Perforce`, `Octopus Deploy`)
- **Revancer — Software & DevOps Co-op** *(2024)* · **50+ K3s microservices** logged via Fluent Bit + NFS + Grafana · Trivy/Syft gates (**217 CVEs blocked**) · Go YAML → Kafka → Node-RED
- **PECO / Exelon — Data Engineer Co-op** *(2025)* · **20M+ row** ADF ETL (**95% faster** across 3 envs) · Streamlit tool (**−85%** ad-hoc asks)
- **EESI Lab — Research Assistant** *(2023–24)* · **4,000 genomic datasets** on SLURM/HPC (**2h → 36m**, **96.31%** species-ID accuracy)

### `~/tinkering`

```yaml
lab:        self-hosted GPU box + local inference + Wan2.2 video edits (private)
research:   agent RBAC, AI safety, pgvector shared team context
certs:      AMD ROCm Certified Associate (Aug 2026–2028) | GCP (in progress)
swarm:      orca, herdr  ->  claude code, codex, devin, antigravity
infra:      k3s, podman/quadlet, docker, nix, linux/systemd, tailscale, slurm
sec/obs:    trivy, syft, gitleaks, fluent bit, grafana
langs/data: go, python, typescript, sql, kafka, azure data factory
```

<p align="center"><sub><i>if it breaks, check the logs. if it multiplies, check its RBAC.</i></sub></p>
<p align="center"><sub>avatar via <a href="https://pin.it/3AUyyRV4X">let's go sano (<code>arafat1721rahman</code>)</a> on Pinterest</sub></p>
