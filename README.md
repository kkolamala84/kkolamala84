<div align="center">

# Krishna Mohan Kolamala

### Sr QA Lead · AI Automation Test Engineer · AI Evaluation Engineer

**15+ years in QA & test automation — now building evaluation systems for LLM and agent products.**

![AI Evals](https://img.shields.io/badge/AI_Evaluations-DeepEval%20%C2%B7%20RAGAS%20%C2%B7%20MLflow-6f42c1)
![Playwright](https://img.shields.io/badge/Playwright-TypeScript-2ea44f)
![Python](https://img.shields.io/badge/Python-LangGraph%20%C2%B7%20LangChain-3776ab)
![CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088ff)

Redmond, WA · Sr QA Lead, AI Automation @ Highspot (since 2022)

</div>

---

## About

I lead QA and test automation for AI-powered products, and my current focus is
**AI evaluation engineering**: golden datasets, LLM-as-a-judge with human
calibration, agent trajectory/tool-call scoring, RAG quality gates, and
CI pipelines that block releases when model quality regresses.

My approach: treat evals like tests — versioned datasets, deterministic
scorers where possible, slice-level pass rates (not just averages), honest
confidence intervals on small samples, and gates that fail loudly.

## Expertise

| Area | Depth |
|------|-------|
| **AI / LLM evaluation** | DeepEval, RAGAS, MLflow GenAI scorers, LLM-as-a-judge, golden-dataset design, champion/challenger A/B gates, red-teaming, PII/leakage checks |
| **Agent & RAG systems** | LangGraph/LangChain multi-agent orchestration, hybrid retrieval (dense + BM25, RRF), Qdrant, RBAC + metadata filtering, MCP tools, checkpoint recovery |
| **Test automation** | Playwright (TypeScript) at scale — POM, fixtures, multi-user auth, API + UI + accessibility (Axe), sharded CI; API contract testing from OpenAPI |
| **Performance testing** | Grafana k6 by category — smoke, load, spike, stress, soak, breakpoint — with thresholds as CI gates and rate-limit-safe defaults |
| **CI/CD & quality gates** | GitHub Actions (sharding, Docker images, Pages reports), PR gates, nightly triage, Allure/HTML reporting |
| **Observability** | OpenTelemetry tracing (local/self-hosted), eval run records, trajectory & span-level verification |
| **Languages & platforms** | Python, TypeScript/Node.js, SQL/SQLite/Postgres, Databricks/MLflow, Docker |

## Featured projects

### 🧪 [Playwright TypeScript Portfolio](https://github.com/kkolamala84/playwright-typescript-portfolio)
Production-style Playwright framework: **55 tests** (Smoke/P1/Regression/API/
Accessibility, 3 teams, feature tags) across SauceDemo, The Internet, and
DummyJSON. Multi-environment (`QA|STAGING|PROD`), race-safe multi-user
`storageState` auth, Page Object Model, Arrange/Act/Assert, API mocking,
file upload, Axe WCAG scans, and a Claude Code agent pipeline
(spec → test cases → review → automation → PR → nightly triage).
Sharded GitHub Actions (≤20 tests/shard) in the Playwright Docker image —
full Regression run in ~1.5 minutes, HTML report published to
[GitHub Pages](https://kkolamala84.github.io/playwright-typescript-portfolio/reports/latest/).
Secrets via GitHub Secrets + local `.env`; nothing sensitive committed.

### 🤖 [Multi-Agent Healthcare RAG](https://github.com/kkolamala84/multi-agent-rag-prod)
Production-grade multi-agent RAG: **LangGraph** orchestration (safety →
query understanding → planner → retriever fan-out → grader → tool agent →
generator → verifier → memory), **Qdrant hybrid search** (dense + BM25, RRF),
RBAC + metadata filtering, tools + MCP (consume and expose), shared memory,
checkpoint recovery, and local OpenTelemetry. Eval harness verifies response,
retrieval, tools, spans, trajectory, memory, recovery, and RBAC leakage —
not just the final answer. Golden gate **52/54**, 13 multi-turn
conversations, leakage/PII/toxicity at zero. Runs fully offline by default.

### 🔌 [Product API Service](https://github.com/kkolamala84/product-api-service)
Authenticated Node.js + SQLite Product CRUD/search API built as a reference
for **PR-gated API testing**: every PR deploys the service ephemerally,
regenerates the client + contract tests from its live OpenAPI spec, runs
Playwright API tests with automatic token injection, and posts the HTML
report link on the PR. Swagger UI published to
[GitHub Pages](https://kkolamala84.github.io/product-api-service/).

### 📊 [Databricks AI Eval](https://github.com/kkolamala84/databricks_ai_eval)
Reusable **MLflow 3 / Databricks GenAI evaluation framework** for Model
Serving agent endpoints: agent registry via YAML, tool-coverage datasets
with calendar-aware ground truth, code-based scorers (tool coverage,
latency, token cost) + LLM judges, Unity Catalog metrics tables, and a
Lakeview dashboard for latency/cost/deviation analysis.

### ⚡ [k6 Performance Tests](https://github.com/kkolamala84/k6-performance-tests)
Grafana k6 suite organised by category — **smoke, load, spike, stress,
soak, breakpoint** — against the DummyJSON API. Minimal-load by design for a
public API: hard 20-VU cap enforced in code, pacing sleeps, one shared login
token, read-only workload, manual-only CI with summary artifacts. Thresholds
(p95 latency, error rate, checks) fail the run like a quality gate.

### 🏥 Healthcare RAG + DeepEval *(private)*
Single-agent RAG over synthetic healthcare documents with a 36-case golden
dataset, 9 deterministic DeepEval scorers, hybrid retrieval, OpenTelemetry
tracing, Allure reporting, and a champion/challenger gate that correctly
fails a weaker configuration (champion 0.889 vs challenger 0.722) — with
cross-document questions identified as the weak slice and sized for
statistical confidence before expanding.

## Currently

- 🎯 Pivoting deeper into **AI Eval Test Engineer** roles — eval harness design, judge calibration, agent evaluation
- 🎤 Preparing a talk on evaluation gates for LLM systems for **Innovate QA 2027** (Bellevue)
- 🔬 Exploring agent trajectory evaluation and MCP-based tool testing

## Tech I reach for

`Python` · `TypeScript` · `Playwright` · `DeepEval` · `RAGAS` · `MLflow` ·
`LangGraph` · `LangChain` · `Qdrant` · `OpenTelemetry` · `k6` · `GitHub Actions` ·
`Docker` · `Node.js` · `Postgres` · `SQLite` · `Databricks`

---

<div align="center">

*Evals are tests for probabilistic systems — versioned, gated, and honest about uncertainty.*

</div>
