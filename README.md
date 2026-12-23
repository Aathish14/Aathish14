<p align="center">
  <img src="https://raw.githubusercontent.com/Aathish14/Aathish14/main/assets/hero-banner.svg?v=2" alt="AATHISH — Beyond Models. Into Systems." width="100%">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Press+Start+2P&size=16&duration=3000&pause=900&color=2343C4&background=FBF6EA&center=true&vCenter=true&width=760&height=64&lines=Beyond+Models.+Into+Systems.;AI+%2F+Systems+Engineer;Rust+-+Python+-+FastAPI+-+MLflow;Correctness+first.+Performance+measurable." alt="Beyond Models. Into Systems. — AI / Systems Engineer — Rust, Python, FastAPI, MLflow — Correctness first. Performance measurable.">
</p>

<p align="center">
  <a href="https://aathish14.github.io/portfolio/"><img src="https://raw.githubusercontent.com/Aathish14/Aathish14/main/assets/portfolio-cta.svg?v=1" alt="PRESS START — visit the live portfolio" width="760"></a>
</p>

---

## About

I build AI/ML systems with an emphasis on **correctness**, **measurable performance**, and **observability** — from a Rust natural-sort library with **35/50 exact behavioral matches; 15 documented differences** to Python's `natsort`, to an LLM evaluation framework with multi-dimensional trust scoring, to governed AI instruction orchestration and cost-aware anomaly detection.

B.E CSE (Madurai) · 3+ years building across systems, ML engineering, and backend · Port Mortem 2026 finalist · OpenEnv Hackathon participant.

## Toolbox

<p align="center">
  <img src="https://img.shields.io/badge/Python-2343C4?style=for-the-badge&logo=python&logoColor=F5C542" alt="Python">
  <img src="https://img.shields.io/badge/Rust-FF5A36?style=for-the-badge&logo=rust&logoColor=FBF6EA" alt="Rust">
  <img src="https://img.shields.io/badge/FastAPI-2343C4?style=for-the-badge&logo=fastapi&logoColor=F5C542" alt="FastAPI">
  <img src="https://img.shields.io/badge/MLflow-FF5A36?style=for-the-badge&logo=mlflow&logoColor=FBF6EA" alt="MLflow">
  <img src="https://img.shields.io/badge/Streamlit-2343C4?style=for-the-badge&logo=streamlit&logoColor=F5C542" alt="Streamlit">
  <img src="https://img.shields.io/badge/Docker-FF5A36?style=for-the-badge&logo=docker&logoColor=FBF6EA" alt="Docker">
</p>

---

## Selected Work

### 01 — Enterprise-LLM-Trust-Framework
**AI / LLM · Python · FastAPI · MLflow · Streamlit · Multi-LLM Adapters**

LLM evaluation framework for **evaluating, monitoring, and benchmarking LLMs** across five trust dimensions: factual correctness, hallucination detection, semantic similarity, response quality, and toxicity/safety.

- `EvaluationPipeline`: Generation → Evaluation → Critique → Correction → Re-evaluation
- `TrustScoringService`: weighted composite scores from multi-dimensional results
- `ComparativeBenchmarkEngine`: side-by-side LLM comparisons with standardized criteria
- MLflow experiment tracking + Streamlit dashboard for real-time visualization

[→ Repository](https://github.com/Aathish14/Enterprise-LLM-Trust-Framework) · [→ Architecture](https://github.com/Aathish14/Enterprise-LLM-Trust-Framework/tree/master/src)

---

### 02 — FinOps
**ML / Cloud · Python · Prophet · Isolation Forest · MLflow · Streamlit**

Cloud-cost forecasting and spend-anomaly detection: ingests **AWS CUR + GCP Billing Export** CSVs, forecasts daily spend with **Prophet** (chronological split, 80% confidence intervals, 7–30 day horizon), and flags anomalies with **Isolation Forest on forecast residuals** — no training leakage.

- **Cost-impact-aware ranking**: gated additive scoring prioritizes anomalies by dollar impact, not just statistical deviation
- Deterministic, template-based explanations — observed vs expected, excess cost, rank (no SHAP, no fabricated root causes)
- MLflow experiment tracking + Streamlit/Plotly dashboard · **56/56 tests passing** · CI on every push
- MVP validated on a synthetic 180-day benchmark; real-billing validation pending — honest by design

[→ Repository](https://github.com/Aathish14/FinOps) · [→ Live Dashboard](https://finops-cloud-cost-forecast.streamlit.app/)

---

### 03 — Forex ML
**Research · ML Reliability · Distribution Shift · Concept Drift**

Research track on **ML reliability under distribution shift, concept drift, and market-regime change** — stress-testing forecasting and decision pipelines against non-stationary markets before trusting them with real signals.

---

### 04 — natsort-rs
**Systems / Rust · Port Mortem 2026 · Zero `unsafe` · 2–11× faster than Python**

Rust implementation of Python's `natsort` v8.4.0 with **35/50 exact behavioral matches; 15 documented differences** proven via differential fuzzing (50 test cases), 20 Architecture Decision Records, and Criterion benchmarks.

- 14 combinable `Ns` bitflags · Unicode 15.1 · zero-copy key generation
- 85 tests (unit, integration, 25 property/fuzz, 6 doctests) · dual MIT/Apache-2.0

[→ Repository](https://github.com/Aathish14/natsort-rs) · [→ Parity Report](https://github.com/Aathish14/natsort-rs/blob/master/PARITY_REPORT.md) · [→ Benchmarks](https://github.com/Aathish14/natsort-rs/blob/master/BENCHMARK_REPORT.md)

---

### 05 — Context Assembly Framework (CAF)
**AI Governance / Orchestration · Python · Pydantic · SQLite · Streamlit · NVIDIA NIM**

**Governed AI instruction orchestration** — turns structured business requirements into versioned, validated, reviewable LLM instructions before they ever reach a model.

- Requirements → schema validation → typed context → template → deterministic instruction assembly
- Governance versioning with lineage · variant management · diff-based evolution · full audit trail
- **113 tests passing** · MyPy strict · Ruff/Black · GitHub Actions CI · MIT
- Runtime-agnostic: integrates NVIDIA NIM (hosted API) as an inference layer, strictly separated from governance

[→ Repository](https://github.com/Aathish14/CAF---Context-Assembly-Framework) · [→ Demo Video](https://youtu.be/JgqLnBfMPWY)

---

## Engineering Proof

<div align="center">

| Signal | Value | Evidence |
|--------|-------|----------|
| **Behavioral Parity** | 35/50 exact matches | [Parity Report](https://github.com/Aathish14/natsort-rs/blob/master/PARITY_REPORT.md) |
| **Differential Tests** | 50 cases | [Differential Report](https://github.com/Aathish14/natsort-rs/blob/master/DIFFERENTIAL_REPORT.md) |
| **Test Coverage** | 85 tests | Unit, integration, property/fuzz, doctests |
| **Architecture Decisions** | 20 ADRs | [Decisions Log](https://github.com/Aathish14/natsort-rs/blob/master/DECISIONS.md) |
| **Benchmark Suite** | Criterion + hyperfine | [Benchmark Report](https://github.com/Aathish14/natsort-rs/blob/master/BENCHMARK_REPORT.md) |
| **Unicode Support** | Unicode 15.1 | 770 decimals, 1009 digits, 1955 numeric chars |
| **LLM Evaluation** | 5 trust dimensions | Factuality, Hallucination, Similarity, Quality, Safety |
| **Cost Forecasting** | Prophet > MA/Naive baselines | MAPE 4.6% AWS / 5.6% GCP · 180-day synthetic benchmark |
| **AI Governance** | 113 tests · MyPy strict | CAF: versioned instructions, variants, audit trail |

</div>

---

## Engineering Principles

> **Correctness first. Performance measurable. Observability built-in.**

| Principle | Practice |
|-----------|----------|
| **Prove, don't assume** | Differential fuzzing, property-based testing, behavioral parity reports |
| **Engineering discipline** | Prefer safe abstractions, explicit trade-offs, measurable behavior |
| **ML needs rigor** | Experiment tracking, reproducible pipelines, drift detection are the product |
| **Documentation is a deliverable** | ADRs, parity matrices, benchmark reports let maintainers reason about *why* |
| **Ship iteratively, verify continuously** | Docker-first, CI/CD-native, feature-flagged with rollback capability |

---

## Connect

| Platform | Link |
|----------|------|
| **GitHub** | [github.com/Aathish14](https://github.com/Aathish14) |
| **Portfolio** | [aathish14.github.io/portfolio](https://aathish14.github.io/portfolio/) — live, pixel-art, zero dependencies |
| **LinkedIn** | [linkedin.com/in/aathish-rao-a-b-881708298](https://www.linkedin.com/in/aathish-rao-a-b-881708298) |
| **Email** | [aathi.shhh@gmail.com](mailto:aathi.shhh@gmail.com) |

---

<p align="center">
  <img src="https://raw.githubusercontent.com/Aathish14/Aathish14/main/assets/pixel-divider.svg?v=2" alt="" width="100%">
</p>

<p align="center">
  <sub>Built with precision. Measured in results. · © 2026 aathish</sub>
</p>
