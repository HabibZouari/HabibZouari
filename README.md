<a id="top"></a>

<img src="assets/banner.svg" width="100%" alt="Habib Zouari, AI Engineer: Agentic AI, LLMs, RAG and MLOps"/>

<div align="center">

<a href="https://habib-zouari-portfolio.vercel.app"><img src="https://img.shields.io/badge/Portfolio-eab308?style=for-the-badge&logo=vercel&logoColor=black" alt="Portfolio"/></a>
<a href="https://www.linkedin.com/in/habib-zouari/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"/></a>
<a href="mailto:zouarihabib.hz@gmail.com"><img src="https://img.shields.io/badge/Email-18181b?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>

[Projects](#projects) · [Experience](#experience) · [How I build agents](#how-i-build-agents) · [Tech stack](#tech-stack) · [Education](#education-and-certifications)

</div>

I'm an **AI Engineer** specializing in **agentic AI, LLMs and MLOps**. In two AI Engineer roles I shipped a custom Rovo agent that automates course authoring, Claude-based translation and certificates chosen by benchmarking, token quotas that control AI spend, and an MCP-powered CV–offer matching pipeline. On GitHub I build **multi-agent platforms** that cite their sources, ask before they act, and ship with tests.

**Open to:** AI Engineer · Generative AI Engineer · Agentic AI / LLM Engineer · MLOps Engineer<br/>
**Languages:** Arabic (native) · English (fluent) · French (fluent)

## Projects

<table>
<tr>
<td width="50%" valign="top">

### TenderPilot

<sub>🔒 Private repository</sub>

Finds public tenders, reads the documents, checks them against a company's verified facts and recommends whether to bid. **Every claim cites its source page.**

- LangGraph orchestrator with 6 agents, two of them served over **A2A**
- **MCP server**, OCR and hybrid RAG with page citations
- Rules decide, the LLM only explains, people approve
- 68 backend tests, 9 browser journeys, evaluation harness, CI

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white) ![A2A](https://img.shields.io/badge/A2A-334155?style=flat-square) ![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)

</td>
<td width="50%" valign="top">

### OpsPilot

<sub>🔒 Private repository</sub>

Takes an application **from commit to production**, watches it there, and investigates when something breaks. Agents propose repairs and people approve them.

- 10 LangGraph agents with 36 MCP tools on a local model
- Jenkins, Trivy, Harbor and Argo CD, with approval and rollback
- OpenTofu and Ansible with drift detection, 6 chaos experiments
- 305 backend tests; repair proposed **19 s** after an incident in a local cluster test

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Argo CD](https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white) ![OpenTofu](https://img.shields.io/badge/OpenTofu-B8860B?style=flat-square&logo=opentofu&logoColor=white) ![Ansible](https://img.shields.io/badge/Ansible-1A1918?style=flat-square&logo=ansible&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### DataForge AI

<sub>🔒 Private repository</sub>

An autonomous data engineering platform: connect sources, check quality, build pipelines, follow **every column back to its origin** and report on the results.

- 10 agents that propose pipelines and corrections for approval
- Visual studio with 14 step types, versions, rollback and backfills
- Column lineage, OpenLineage events, Polars and dbt export
- MCP server with 16 tools, two A2A agents, SQL allowlist

![DuckDB](https://img.shields.io/badge/DuckDB-33312E?style=flat-square&logo=duckdb&logoColor=FFF000) ![Polars](https://img.shields.io/badge/Polars-0075FF?style=flat-square&logo=polars&logoColor=white) ![Dagster](https://img.shields.io/badge/Dagster-4F43DD?style=flat-square) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white) ![A2A](https://img.shields.io/badge/A2A-334155?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)

</td>
<td width="50%" valign="top">

### Football Tactics AI

<sub>🔒 Private repository</sub>

A football intelligence workspace: match and team analysis, scouting, predictions, a tactics board and live goals, with **an AI analyst that is checked against the data**.

- LangGraph analyst with 35 read-only tools and a grounding check
- Dixon-Coles forecasts: RPS **0.203** against a 0.232 base rate over 906 Bundesliga matches ([OpenLigaDB](https://www.openligadb.de) data)
- Season projections from 10,000 Monte Carlo runs
- 389 API tests and 37 browser journeys in CI

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Nexus AI: Business Automation](https://github.com/HabibZouari/AI-Business-Automation-Platform)

AI agents read emails and documents, then act through **n8n workflows**. Sensitive actions wait for **human approval**.

- LangGraph agents, RAG on pgvector, resumable runs
- n8n pack: email intake, approvals, reports, alerts
- KPIs, anomaly detection and AI-written reports
- Role-based access, signed webhooks, 66 backend tests

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white) ![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)

</td>
<td width="50%" valign="top">

### [AI Customer Support Command Center](https://github.com/HabibZouari/ai-support-command-center)

A router sends each message to knowledge, support or billing agents, and a **quality gate** escalates low-confidence answers to a person.

- RAG over Pinecone with sources and confidence scores
- MLflow tracking with a golden-dataset **CI evaluation gate**
- Kubernetes with autoscaling, Prometheus and Grafana
- JWT authentication, Docker Compose, GitHub Actions

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![Pinecone](https://img.shields.io/badge/Pinecone-1B1B1D?style=flat-square) ![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square) ![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [ResolveAI: Incident Intelligence](https://github.com/HabibZouari/Multi-Agent-Incident-Intelligence)

A **supervisor agent** routes incident questions through retrieval, investigation, diagnosis and action planning.

- BM25 and pgvector fused with RRF, with cited sources
- **MCP server** with 7 typed tools
- 300 synthetic incidents, 50 runbooks, golden evaluation suite
- Runs offline without an API key

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white) ![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</td>
<td width="50%" valign="top">

### [Agent Orchestration Workbench](https://github.com/HabibZouari/Agent-Orchestration-Workbench)

An agent that plans, calls tools and **pauses for approval before any destructive action**, then resumes from its checkpoint.

- LangGraph interrupts with risk-rated tools
- Local thread pool, or Celery and Redis
- SQLite FTS5, or PostgreSQL with pgvector
- Hybrid search with local embeddings

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)

</td>
</tr>
</table>

**[MLOps: Visa Qualification Prediction](https://github.com/HabibZouari/MLops_Visa)** (2024): an end-to-end pipeline with EvidentlyAI validation, training, evaluation and deployment to AWS S3, served with FastAPI. It compares KNN, RandomForest and XGBoost and reaches **96% accuracy** with KNN.

<p align="right"><a href="#top">Back to top</a></p>

## Experience

**AI Engineer, Creativas** · 11/2025 – 07/2026
- **Rovo LMS Agent:** a custom Atlassian Rovo agent that creates courses, learning paths and content through tool calling and Confluence REST APIs.
- **Course translation:** replaced OpenAI services with Forge LLMs and selected Claude Haiku 4.5 after benchmarking quality, latency and cost.
- **Certificate generation:** AI-assisted HTML/CSS to PDF templates with Claude Sonnet 4.5.
- **Cost governance:** token estimation, usage tracking, quotas and deductions on Forge KVS.

**AI Engineer, Spark-IT Collaboration** · 07/2025 – 11/2025
- **CV–offer matching:** refactored the pipeline with Qwen2.5vl:32b, context engineering and MCP, added a third scoring and elimination step, and exposed it through FastAPI.
- **Career management:** graph-based career recommendations and skill-gap analysis with LangChain and GraphRAG.
- **HR chatbot for ERP:** a RAG assistant with SQL-to-LLM translation, served through Streamlit.

<details>
<summary><b>Internships</b> (2023 – 2025)</summary>
<br/>

- **End-of-studies internship, Spark-IT Collaboration** · 02/2025 – 06/2025: CV–job offer matching with DeepSeek-R1:14B, from PDF to structured JSON, with LLM similarity scoring, weighted keywords and a Streamlit app.
- **AI / NLP intern, Djagora Foundation** · 07/2024: translation and summarization of training videos with Whisper, BERT and BART.
- **AI intern, Artibedded Safaqis** · 06/2023 – 08/2023: prompt engineering and LLM fine-tuning to answer farmers' questions.

</details>

## How I build agents

```mermaid
flowchart LR
    U([User or MCP client]) --> API[FastAPI]
    API --> S{Supervisor}
    S --> K[Knowledge agent]
    S --> T[Specialist agents]
    T <-->|A2A| X[Remote agents]
    K --> R[(Hybrid retrieval<br/>BM25 + vectors)]
    K & T --> G{Quality or<br/>approval gate}
    G -- approved --> OUT([Answer or action<br/>with sources])
    G -- risky or unsure --> H([Human review])
```

| Principle | In practice |
|---|---|
| **People stay in control** | Agents propose. Sensitive actions wait for approval |
| **Grounded answers** | Cited sources, and checks that reject facts missing from the data |
| **Evaluate everything** | Golden datasets, CI evaluation gates, model benchmarks before adoption |
| **Balance quality, latency and cost** | A model chosen per feature, with token quotas |
| **Easy to run and verify** | Docker Compose, local models, and tests that run in CI |

## Tech stack

<div align="center">
<img src="https://skillicons.dev/icons?i=python,ts,react,nextjs,fastapi,pytorch,tensorflow,sklearn,opencv,postgres,mongodb,redis,docker,kubernetes,jenkins,ansible,terraform,aws,prometheus,grafana&perline=10" alt="Python, TypeScript, React, Next.js, FastAPI, PyTorch, TensorFlow, Scikit-learn, OpenCV, PostgreSQL, MongoDB, Redis, Docker, Kubernetes, Jenkins, Ansible, Terraform, AWS, Prometheus, Grafana"/>
</div>

**Agents and LLMs**<br/>
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white) ![A2A](https://img.shields.io/badge/A2A-334155?style=flat-square) ![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) ![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white) ![Rovo / Forge](https://img.shields.io/badge/Rovo%20%2F%20Forge-0052CC?style=flat-square&logo=atlassian&logoColor=white) ![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)

**Retrieval and knowledge**<br/>
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Pinecone](https://img.shields.io/badge/Pinecone-1B1B1D?style=flat-square) ![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat-square&logo=meta&logoColor=white) ![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446?style=flat-square) ![GraphRAG](https://img.shields.io/badge/GraphRAG-334155?style=flat-square) ![Knowledge graphs](https://img.shields.io/badge/Knowledge%20graphs-334155?style=flat-square)

**Machine learning and MLOps**<br/>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![XGBoost](https://img.shields.io/badge/XGBoost-337AB7?style=flat-square) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white) ![EvidentlyAI](https://img.shields.io/badge/EvidentlyAI-ED0400?style=flat-square) ![AWS S3](https://img.shields.io/badge/AWS%20S3-569A31?style=flat-square)

**Data engineering**<br/>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![DuckDB](https://img.shields.io/badge/DuckDB-33312E?style=flat-square&logo=duckdb&logoColor=FFF000) ![Polars](https://img.shields.io/badge/Polars-0075FF?style=flat-square&logo=polars&logoColor=white) ![Dagster](https://img.shields.io/badge/Dagster-4F43DD?style=flat-square) ![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white) ![OpenLineage](https://img.shields.io/badge/OpenLineage-334155?style=flat-square) ![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square)

**DevOps, observability and testing**<br/>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white) ![Argo CD](https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![OpenTofu](https://img.shields.io/badge/OpenTofu-B8860B?style=flat-square&logo=opentofu&logoColor=white) ![Ansible](https://img.shields.io/badge/Ansible-1A1918?style=flat-square&logo=ansible&logoColor=white) ![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=trivy&logoColor=white) ![Harbor](https://img.shields.io/badge/Harbor-60B932?style=flat-square&logo=harbor&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) ![Loki / Jaeger](https://img.shields.io/badge/Loki%20%2F%20Jaeger-F46800?style=flat-square) ![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square)

## Education and certifications

- **Data Engineering and Decision-Making Systems**, ENET'COM Sfax (2022 – 2025)
- **Preparatory Scientific Cycle**, Physics and Chemistry, IPEIS Sfax (2020 – 2022)
- **Microsoft Certified:** Azure AI Fundamentals · Azure Data Fundamentals
- **TOEIC:** level B2

## GitHub activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HabibZouari/HabibZouari/output/github-snake-dark.svg"/>
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/HabibZouari/HabibZouari/output/github-snake.svg"/>
</picture>

**Let's build something reliable together:** [zouarihabib.hz@gmail.com](mailto:zouarihabib.hz@gmail.com)

</div>
