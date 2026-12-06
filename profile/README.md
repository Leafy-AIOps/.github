<p align="center">
  <img src="./assets/banner.svg" width="100%" alt="Leafy AIOps — Observe · Analyze · Respond · Verify"/>
</p>

<p align="center">
  <a href="https://github.com/Leafy-AIOps/graduation-project"><img src="https://img.shields.io/badge/main%20repo-graduation--project-12C97E?style=for-the-badge&logo=github&logoColor=white&labelColor=010C3A" alt="Main repository"/></a>
  <a href="https://github.com/Leafy-AIOps/graduation-project/actions/workflows/project-tests.yml"><img src="https://img.shields.io/github/actions/workflow/status/Leafy-AIOps/graduation-project/project-tests.yml?branch=main&style=for-the-badge&label=tests&labelColor=010C3A" alt="Project tests"/></a>
  <img src="https://img.shields.io/badge/Konkuk%20Univ.-Capstone%202026-A0FCC6?style=for-the-badge&labelColor=010C3A" alt="Konkuk University capstone 2026"/>
</p>

<p align="center">
  <b>웹 서비스의 장애·보안 이상을 관측하고, LLM으로 원인을 분석하고, 사람의 승인을 거쳐 조치·복구까지 검증하는 AIOps 플랫폼</b><br/>
  <sub>An AIOps platform that turns an alert into an evidence-backed root cause, a policy-checked action, and a verified recovery.</sub>
</p>

---

### 🌿 What we build

When an alert fires, an operator usually has to dig through logs, metrics and network traffic by hand.
**Leafy AIOps** collects that evidence around the alert time and target service, asks an LLM for a structured
root cause analysis, and routes the recommended action through a policy engine and a **Slack human-in-the-loop approval**
before an agent executes it — then checks that the service actually recovered.

<p align="center">
  <img src="./assets/pipeline.svg" width="100%" alt="Observe → Detect → Analyze → Decide → Approve → Act & Verify"/>
</p>

| Capability | What it does |
|---|---|
| 🔭 **Unified observability** | Docker logs → Fluentd → Loki, Zeek network events with service identity, Prometheus metrics from cAdvisor · node · Nginx · PostgreSQL exporters |
| 🚨 **Rule-based detection** | Prometheus and Loki rule packs for failure and security scenarios, grouped per site/service in Alertmanager |
| 🧠 **LLM root cause analysis** | Alert-windowed metrics · logs · network context → structured cause, threat level, evidence, confidence and recommended action (Gemini or local Ollama) |
| 🛡️ **Policy-driven remediation** | Risk decided by policy, not by the LLM; HMAC-signed requests, Slack-signed approvals, allowlisted targets, idempotent execution |
| ✅ **Verification & recovery** | RESTART · THROTTLE · ISOLATE · BLOCK_EGRESS with post-action checks, TTL rollback and an auditable timeline |
| 🗄️ **Data platform** | Airflow-orchestrated Bronze → Silver → Gold incident lake linking alerts, RCA results, scenario runs and remediation records |

### 📈 Measured on the all-in-one stack

<table>
  <tr>
    <td align="center"><h3>70.4 s</h3><sub>MTTD<br/>alert detection</sub></td>
    <td align="center"><h3>102.3 s</h3><sub>MTTR<br/>alert → verified action</sub></td>
    <td align="center"><h3>83.1 s</h3><sub>mean wait for<br/>human approval</sub></td>
    <td align="center"><h3>1.58 s</h3><sub>BLOCK_EGRESS<br/>execute + verify</sub></td>
    <td align="center"><h3>0</h3><sub>duplicate executions<br/>on replayed approvals</sub></td>
  </tr>
</table>

<sub>Mac all-in-one E2E with Gemini, December 2026 (S2-b egress beacon scenario for the BLOCK_EGRESS row). MTTR includes the human approval wait.</sub>

### 🧰 Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Docker%20Compose-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker Compose"/>
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus"/>
  <img src="https://img.shields.io/badge/Loki-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Loki"/>
  <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Grafana"/>
  <img src="https://img.shields.io/badge/Fluentd-0E83C8?style=flat-square&logo=fluentd&logoColor=white" alt="Fluentd"/>
  <img src="https://img.shields.io/badge/Zeek-2E3E50?style=flat-square" alt="Zeek"/>
  <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini"/>
  <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama"/>
  <img src="https://img.shields.io/badge/Apache%20Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white" alt="Apache Airflow"/>
  <img src="https://img.shields.io/badge/Slack-4A154B?style=flat-square&logo=slack&logoColor=white" alt="Slack"/>
  <img src="https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white" alt="Tailscale"/>
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"/>
</p>

### 📦 Repositories

| Repository | What's inside |
|---|---|
| [**graduation-project**](https://github.com/Leafy-AIOps/graduation-project) | Collection & detection config, RCA pipeline, remediation controller/agent, data platform, scenarios, Grafana dashboards |
| [**.github**](https://github.com/Leafy-AIOps/.github) | This organization profile and shared brand assets |

### 👥 Members

<table>
  <tr>
    <td align="center"><a href="https://github.com/galgalrobot"><img src="https://github.com/galgalrobot.png?size=120" width="80" alt="galgalrobot"/><br/><sub><b>@galgalrobot</b></sub></a></td>
    <td align="center"><a href="https://github.com/gicks04"><img src="https://github.com/gicks04.png?size=120" width="80" alt="gicks04"/><br/><sub><b>@gicks04</b></sub></a></td>
  </tr>
</table>

---

<p align="center">
  <img src="./logo.png" width="56" alt="Leafy AIOps logo"/><br/>
  <sub>Konkuk University · Computer Science · Graduation Project 2026</sub>
</p>
