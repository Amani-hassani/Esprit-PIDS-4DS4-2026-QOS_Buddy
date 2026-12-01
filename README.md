<div align="center">

<img src="assets/showcase/banner.svg" alt="QoS Buddy: multi-agent AI for network quality of service. 1st Prize in Data Science, ESPRIT 2026" width="100%"/>

<img src="assets/showcase/cards.svg" alt="1st Prize · −31% regret vs rule baseline · 96/111 oracle matches · 98 test cases" width="100%"/>

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-services-009688?logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker%20Compose-stack-2496ED?logo=docker&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-RBAC-4D4D4D?logo=keycloak&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Streams-DC382D?logo=redis&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-tracking-0194E2?logo=mlflow&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-Jaeger-425CC7?logo=opentelemetry&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-local%20LLM-000000?logo=ollama&logoColor=white)

**[▶ Watch the demo](https://youtu.be/hh9mBwo952o)** · [Team repository](https://github.com/AzizX25/Esprit-PIDS-4DS4-2026-QOS_Buddy) · [Optimization agent](Deployment/optimization%20agent)

</div>

> [!NOTE]
> This is my fork of our team's ESPRIT capstone, built with industry partner **Amaris** (Jan–Jun 2026). I was
> **team lead**. I owned the **Optimization Agent**, the **inter-agent communication layer**, the **RAG service**, the
> **MLOps/LLMOps tooling** and the **final integration**. Parts of the industry work are covered by an NDA and are not
> published here.

## 🎬 Demo

<div align="center">
<a href="https://youtu.be/hh9mBwo952o">
  <img src="https://img.youtube.com/vi/hh9mBwo952o/maxresdefault.jpg" alt="QoS Buddy demo video" width="80%"/>
</a>
<br/><sub>Click to watch the walkthrough on YouTube</sub>
</div>

## 👩‍💻 My role: Amani Hassani, Team Lead (Applied AI and MLOps)

- **Leadership.** Led a six-person team, designed the multi-agent architecture and its contracts, and reviewed and
  merged teammates' work.
- **Optimization Agent (owner).** Built it end to end: the policy benchmark, the hybrid orchestrator, the policy gate,
  the FastAPI service and Svelte UI, MLflow experiment and prompt tracking, Jira ticketing, 98 test cases and a GitHub
  Actions CI workflow.
- **Human approval gate (designer).** Designed the human-in-the-loop step where an operator approves or rejects every
  proposed fix before anything is executed.
- **Inter-agent communication (owner).** Built the event bus the agents talk through: Redis Streams consumer groups
  with retries and a dead-letter queue, nine event channels specified in
  [AsyncAPI](Deployment/qos-buddy/contracts/asyncapi.yaml) with typed schemas, one bridge per agent, and
  OpenTelemetry trace propagation across every hop ([`bus/`](Deployment/qos-buddy/bus)).
- **RAG service (owner).** Built the shared memory every agent reads and writes: a FastAPI service over a persistent
  ChromaDB store with sentence-transformer embeddings and Ollama, holding incidents, runbooks, operator notes and
  preferences ([`rag-service/`](Deployment/qos-buddy/rag-service)).
- **MLOps and LLMOps (owner).** MLflow experiment tracking and GenAI tracing (agent, tool and LLM spans, token usage),
  a versioned prompt registry with content hashes and response caching, policy evaluation against an oracle, and
  telemetry drift reports ([`llmops/`](Deployment/optimization%20agent/deployment/llmops)).
- **Final application integration.** Integrated all six agents and their features into the final application, connecting
  them through Keycloak SSO/RBAC, PostgreSQL for approvals and the audit trail, OpenTelemetry/Jaeger tracing and
  health-checked Docker Compose services.

## 🏗️ How the agents work together

```mermaid
flowchart LR
    MON["📡 Monitoring<br/>iperf3 · ICMP · Wi-Fi · router"] --> BUS[["Redis Streams<br/>event bus"]]
    BUS --> DET["🚨 Detection<br/>autoencoder"]
    BUS --> PRED["📈 Prediction<br/>XGBoost / LSTM<br/>SLA-breach risk"]
    DET --> DIAG["🔎 Diagnostic<br/>root cause · FAISS similarity"]
    PRED --> DIAG
    DIAG --> OPT["🎯 Optimization<br/>hybrid bandit policy<br/>+ policy gate"]
    OPT --> HUM{"👤 Human approval<br/>(designed by me)"}
    HUM --> ACT["Simulated action<br/>+ Jira ticket"]
    OPT --> REP["📝 Reporting<br/>RAG memory · ChromaDB · Ollama"]
    GW["Gateway + dashboard<br/>Keycloak RBAC"] --- BUS
    OBS["MLflow · OpenTelemetry · Jaeger"] -.- OPT

    style OPT fill:#13285a,stroke:#5ee0ff,color:#ffffff
    style HUM fill:#fff4e5,stroke:#c98a1b,color:#3a2a05
```

## 🎯 Optimization Agent: results

The agent chooses a remediation action for each diagnosed incident. I benchmarked every policy on **111 real
episodes from a chronological hold-out set** (later in time than all training data), against an oracle upper bound and a
100-run random baseline.

| Policy | Mean reward ↑ | Mean regret ↓ | Oracle matches | Role in the final design |
|---|---|---|---|---|
| Oracle (upper bound) | 0.669 | 0.000 | 111 / 111 | reference only |
| **Hybrid Orchestrator** | **0.646** | **0.023** | **96 / 111** | **deployed policy** |
| RuleLookup | 0.635 | 0.033 | 92 / 111 | transparent safety anchor and fallback |
| M8 RewardRanker | 0.635 | 0.033 | 92 / 111 | offline reward-ranking lens |
| Epsilon-greedy bandit | 0.628 | 0.041 | 102 / 111 | best online learner |
| M6 LinUCB (contextual) | 0.615 | 0.053 | 80 / 111 | contextual bandit baseline |
| M7 LinUCB + LLM layer | 0.611 | 0.057 | 80 / 111 | auditable reasoning layer |

**The hybrid cuts regret by 31% compared with the rule baseline** (0.023 vs 0.033). It closes **80%** of the gap
between random and oracle performance.

A paired bootstrap over the 111 episodes (20,000 resamples) gives a **95% CI of 7%–59%** for the regret reduction, and a
Wilcoxon signed-rank test gives p = 0.035. The two policies disagree on 17 of the 111 episodes: the hybrid does better on
11 and worse on 6. Most of the gain comes from coverage-hole and SINR-degradation incidents.

<details>
<summary><b>Method and honest caveats (click to expand)</b></summary>

<br/>

- **Setup.** 662 training and validation episodes and 111 test episodes. The test split uses only real telemetry, and
  test episodes are excluded from all training. Each episode lets the agent choose from 14 actions, masked by root cause.
- **Reward.** Rewards come from an intent-based reward model that scores each action against the diagnosed root cause.
  Actions are **simulated**: QoS Buddy never changes a live network without human approval.
- **Robustness.** I re-ran the policies with 10–40% of diagnoses deliberately corrupted, 20 repetitions per level, to
  measure sensitivity to upstream errors.
- **LLM layer.** In the offline benchmark, the local LLM did not return valid structured choices, so all 111 M7
  decisions used its deterministic UCB fallback. The gains above come from the bandits and rules. The LLM's role is
  generating explanations and supporting operators, not driving the benchmark score.
</details>

<details>
<summary><b>Team results for the other agents (click to expand)</b></summary>

<br/>

| Agent (built by teammates) | Offline result |
|---|---|
| Diagnostic: 8 root causes, augmented benchmark | 81.7% accuracy · 87.1% top-3 hit rate on the test split |
| Detection: autoencoder | 0.992 AUROC (team-reported) |
| Prediction | XGBoost/LSTM forecasting of SLA breaches 60 minutes ahead |
</details>

---

# About the project (team README)

QoS Buddy is an AI-assisted network quality-of-service platform. We built it as a multi-agent system that monitors live network conditions, detects anomalies, predicts service risk, diagnoses likely root causes, recommends remediation actions, and produces operational reports.

This repository was developed for the PIDS 4DS4 engineering program at Esprit School of Engineering during the 2025-2026 academic year. The project is organized as a runnable local demo plus the individual agent workspaces used to build and validate the system.

## What We Built

QoS Buddy connects several specialized agents into one network operations workflow:

- Monitoring Agent: collects host, Wi-Fi, router, and QoS telemetry.
- Detection Agent: identifies abnormal network behavior from live metrics.
- Prediction Agent: forecasts QoS degradation and service breach risk.
- Diagnostic Agent: infers likely root causes using model evidence and historical similarity.
- Optimization Agent: recommends remediation actions with policy checks and approvals.
- Reporting Agent: generates operational and executive summaries.
- RAG memory layer: stores incidents, reports, lessons, and context for assistant answers.
- Dashboard and Gateway: expose the user interface, APIs, role-based access, chatbot, and live views.

## Repository Guide

The main runnable stack is under `Deployment/`. The top-level folders provide navigation for the portfolio version of the repository.

```text
.
|-- Deployment/                 Runnable integrated demo and agent workspaces
|-- docs/                       Project guide, architecture, runbook, and artifact notes
|-- notebooks/                  Curated notebooks for model evaluation and reporting
|-- agents/                     Portfolio navigation for agent responsibilities
|-- shared/                     Placeholder for shared schemas, constants, and utilities
|-- data/                       Placeholder for small public samples
|-- scripts/                    Placeholder for repository-level helper scripts
`-- README.md                   Project overview for GitHub visitors
```

For a first review, start with:

1. `docs/PROJECT_GUIDE.md`
2. `docs/ARCHITECTURE.md`
3. `Deployment/qos-buddy/README.md`
4. `docs/RUNBOOK.md`
5. `docs/ARTIFACTS.md`

## Technology Stack

- Frontend: Next.js, React, TypeScript, SvelteKit, React dashboard components.
- Backend: Python, FastAPI, Docker, Docker Compose, Redis, PostgreSQL.
- Authentication: Keycloak with role-based access.
- AI and ML: scikit-learn, XGBoost, Random Forest, GRU, LSTM, autoencoders, FAISS.
- Memory and reporting: ChromaDB, local Ollama, Qwen2.5, MLflow, PDF reporting.
- Monitoring: host collectors, JSONL event streams, iperf3, router and Wi-Fi metrics.

## Run The Local Demo

The current demo targets Windows with Docker Desktop and PowerShell.

Prerequisites:

- Docker Desktop in Linux container mode.
- Python 3.10 or newer on `PATH`.
- PowerShell.
- Ollama installed and running locally.
- Local model available:

```powershell
ollama pull qwen2.5
```

Start the stack from the deployment folder:

```powershell
cd Deployment
Set-ExecutionPolicy -Scope Process Bypass
.\START-HERE.ps1
```

Open the dashboard:

```text
http://localhost:3000
```

Main local services:

| Service | URL |
| --- | --- |
| Dashboard | `http://localhost:3000` |
| Gateway API | `http://localhost:8080` |
| Keycloak | `http://localhost:8081` |
| RAG Service | `http://localhost:8088` |
| Reporting Service | `http://localhost:8089` |
| Jaeger | `http://localhost:16686` |

Demo users are imported into the local Keycloak realm on first startup:

| User | Password | Role |
| --- | --- | --- |
| `noc-exec` | `demo` | NOC Executive |
| `noc-engineer` | `demo` | NOC Engineer |
| `engineer` | `demo` | AI Engineer |
| `admin-noc` | `demo` | Site Admin |

These credentials are for the local demo only.

## Documentation

- `docs/PROJECT_GUIDE.md`: product goal, agent responsibilities, and reviewer path.
- `docs/ARCHITECTURE.md`: event flow, services, data movement, and deployment shape.
- `docs/RUNBOOK.md`: setup, startup, shutdown, health checks, and troubleshooting.
- `docs/ARTIFACTS.md`: why trained models, datasets, notebooks, and reports are committed.
- `Deployment/README_DEPLOYMENT.md`: portable demo package notes.
- `Deployment/README_DEMO_PACKAGE.md`: demo flow and operational checklist.

## Data And Artifacts

This repository intentionally includes selected trained models, notebooks, CSV samples, generated figures, and deployment artifacts. We keep them in Git because this academic demo is designed to be inspectable and runnable without requiring every reviewer to retrain the models first.

Runtime state, real environment files, logs, local databases, Docker volumes, and private credentials should remain untracked. See `docs/ARTIFACTS.md` and `.gitignore` for details.

## Contributors

- Amri Mohamed Aziz
- Hassani Amani
- Darghoumi Nour Elhoude
- Gannouni Nour Elhoude
- Soulaymane Diallo
- Ghassen Saddem

## Acknowledgments

We thank Esprit School of Engineering for the academic framework and project supervision. We also acknowledge the open-source communities behind the monitoring, machine learning, web, and infrastructure tools used in this project.
