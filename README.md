# Brian Stratton

**Senior AI Engineer | Agentic AI, RAG, LLM Evaluation, MLOps | Doctoral Researcher, UMD Smith**

I build production ML and data platforms, and the control systems around models that
make their output usable: evaluation gates, policy floors, abstention routing, budgets,
and traces. Ten-plus years across beverage alcohol, tobacco, hospitality, and financial
services. Doctoral research at the University of Maryland's Smith School on AI-driven
predictive decision systems in healthcare: how automation layers should behave when the
model is not sure.

Most AI research never survives contact with production. Most production AI was never
built to be measured. I work in the gap.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/briankstratton/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:bstratto@umd.edu)

---

## Start here

Three repos that read as one system. Each has tests, CI, and a status line that says
what is real.

| Repo | What it is | Why it exists |
|---|---|---|
| [ai-engineering-standards](https://github.com/BrianKeith2027/ai-engineering-standards) | Risk tiers with inherited controls mapped to NIST AI RMF functions, eval-gate policy, LLMOps/AgentOps baseline, data-handling rules, release checklist, ADRs, runbooks, and `evalgate`: a tested Python package that scores predictions against a golden set, checks thresholds and segment slices, flags regressions, detects drift, and refuses to pass when it cannot evaluate | The artifact a principal owns: the standard, and the exit code that enforces it |
| [langgraph-triage-agents](https://github.com/BrianKeith2027/langgraph-triage-agents) | Multi-agent care-gap triage in LangGraph where abstention is a first-class action. Two model-backed agents inside deterministic orchestration: PII redaction on ingest, rules router, BM25 over heading-chunked policy, structured-output decider under budgets, deterministic verifier floor with advisory LLM critique, confidence gate, queues. 50-case golden set, mock gate in CI, unsafe-act threshold zero | My research thesis as a system a screener can run |
| [spec-gate](https://github.com/BrianKeith2027/spec-gate) | An AI quality gate for engineering artifacts: a pre-build pass reads a spec and surfaces contradictions and unstated assumptions; a post-build pass reads what shipped and reasons against what the first pass found. Voting, confidence, suppression with reasons, fail-closed exit codes, mocked-model tests | Evals and guardrails on the engineering process itself |

Design rules that show up in all three: the tool follows the problem (workflow by default,
agent by exception); policy is the floor and the model proposes; a gate never exits 0
because it could not run; numbers appear only with the run that produced them.

---

## Working systems

| Repo | Description | Stack |
|---|---|---|
| [medallion-pipeline-pandas](https://github.com/BrianKeith2027/spark-medallion-pipeline) | Bronze → Silver → Gold reference implementation with tests and the Spark/Delta mapping spelled out | pandas, Parquet, pytest |
| [data-harmonization-pipeline](https://github.com/BrianKeith2027/data-harmonization-pipeline) | Cleaning and unifying messy datasets into AI-ready frames: fuzzy matching, multi-format dates, validation | pandas |
| [snowflake-analytics-dashboard](https://github.com/BrianKeith2027/snowflake-analytics-dashboard) | Snowflake analytics with Snowpark Python and Streamlit for retail and supply-chain views | Snowflake, Snowpark, Streamlit |
| [ad-spend-forecaster](https://github.com/BrianKeith2027/ad-spend-forecaster) | Ad-spend monitoring and forecasting with Prophet, ARIMA, and XGBoost; budget optimization and dashboards | Python, Prophet, XGBoost, Streamlit |
| [product-growth-simulator](https://github.com/BrianKeith2027/product-growth-simulator) | Growth modeling with Monte Carlo simulation, sensitivity analysis, and trade-off dashboards | Python, Streamlit |

## Partially built, labelled as such

| Repo | State |
|---|---|
| [mlops-clinical-trial-predictor](https://github.com/BrianKeith2027/mlops-clinical-trial-predictor) | Training script, FastAPI service with labelled fallbacks, Streamlit demo, Docker Compose, CI, 18 API tests. Train and serve do not yet share a feature contract; the README says so and it is the first roadmap item |
| [healthcare-knowledge-graph-ml](https://github.com/BrianKeith2027/healthcare-knowledge-graph-ml) | Neo4j schema and query layer committed; graph builder, models, and GraphRAG are design targets, not results |
| [clinical-llm-rag-pipeline](https://github.com/BrianKeith2027/clinical-llm-rag-pipeline) | Architecture and roadmap only; no code yet |
| [automated-data-quality-monitor](https://github.com/BrianKeith2027/automated-data-quality-monitor) | Rules config and a test file; the monitor itself is not yet written |

---

## Stack

**Agents and LLMs:** LangGraph, LangChain, LangSmith, Anthropic API, OpenAI, AWS Bedrock, RAG, structured output, golden-set evals
**ML:** reinforcement learning, time series, gradient boosting, scikit-learn, PyTorch, TensorFlow, MLflow
**Data:** Python, SQL, Snowflake, Snowflake Cortex, Databricks, Delta Lake, Azure Data Factory, PostgreSQL, Neo4j
**Platform:** AWS, Azure, Docker, Kubernetes, GitHub Actions, FastAPI, Streamlit

---

## Background

Lead AI Engineer at Reynolds American: a reinforcement learning system for pricing and
promotional allocation that drove a 7-point market share improvement; oversaw a 20-person
analytics team. Net Revenue Finance and Data Manager at Breakthru Beverage Group: pricing,
margin, and depletion analytics across three markets; a Snowflake Cortex pilot whose
evaluation loop caught a missing filter and a conflicting metric definition before any
recommendation reached leadership. Earlier: ML demand forecasting and decision support in
hospitality (9.5% YoY revenue improvement at Bridge Hotel Group).

MBA. Doctor of Business Administration in Information Systems, University of Maryland,
expected 2027.
