
<div align="center">
  <img src="https://github.com/KU-GraduationProject.png" width="150" alt="Leafy AIOps Logo"/>

  <h1>Leafy AIOps</h1>

  <p><b>Observe · Analyze · Respond · Verify</b></p>

  <p>LLM-powered AIOps platform for unified observability,<br/>
  root cause analysis, and policy-driven remediation.</p>

  <p>Konkuk University · Computer Science · Graduation Project</p>

  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square"/>
</div>

---

## About

Leafy AIOps integrates infrastructure observability,
LLM-based root cause analysis, and policy-driven
incident response into a unified platform.

## Core Features

- **Observability** — Unified logs, metrics, and network events
- **Detection** — Rule-based failure and security anomaly detection
- **Analysis** — Local LLM-based root cause analysis
- **Remediation** — Policy-driven actions with human approval
- **Verification** — Action verification and recovery tracking

## Architecture

```mermaid
flowchart LR
    A[Observability] --> B[Detection]
    B --> C[LLM RCA]
    C --> D[Policy Engine]
    D --> E[Human Approval]
    E --> F[Remediation]
    F --> G[Verification]
```

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Metrics | Prometheus, Alertmanager |
| Logging | Fluentd, Fluent Bit, Loki |
| Network | Zeek, Python Enricher |
| Visualization | Grafana |
| AI / LLM | Ollama, FastAPI |
| Infrastructure | Docker Compose, Tailscale |
| Incident Response | Policy Engine, Slack, Docker SDK |

## Repository

[**Leafy AIOps — Main Repository**](https://github.com/KU-GraduationProject/graduation-project)

## Project Status

Remote remediation is implemented and mock-tested.
Live deployment and end-to-end verification are pending.

---

<div align="center">
  Konkuk University Graduation Project · 2026
</div>
