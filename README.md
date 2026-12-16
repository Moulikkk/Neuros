# Neuros

AI-powered Linux diagnostics.

**Author:** Moulik Satija
**Started:** 13 December 2026 | **Target:** April 2027
**Status:** In progress. Everything below is planned unless marked done.

## Objective

Neuros is a Python-first framework that monitors Linux systems, detects abnormal resource usage, investigates likely causes and produces evidence-backed troubleshooting recommendations. It combines systems programming, machine learning and retrieval-augmented generation (RAG).

## Example workflow

1. A process consumes unusually high CPU.
2. Neuros collects resource metrics and flags the anomaly.
3. It inspects process metadata and relevant logs.
4. It retrieves Linux documentation.
5. It produces a diagnosis with evidence, uncertainty and suggested next steps.

The initial version is **read-only**.

## Scope

**Core**
- Metrics collector
- Reproducible dataset
- Threshold baseline
- Isolation Forest
- Diagnostic report
- Documentation retrieval
- Tests and benchmark results

**Extensions** (not required for a working MVP)
- PyTorch autoencoder
- Agent orchestration
- FastAPI dashboard interface
- Optional Nexos C++ integration

## Architecture

1. **Linux telemetry:** psutil, /proc and permitted system logs
2. **Data pipeline:** timestamp, validate, clean and aggregate metrics with NumPy and Pandas
3. **Detection:** threshold baseline, Isolation Forest, optional PyTorch autoencoder
4. **Evidence retrieval:** trusted documentation retrieved with embeddings and FAISS
5. **Diagnosis:** an LLM combines metrics, logs and retrieved evidence into a structured report
6. **Verification:** validate citations and evidence, flag uncertainty, require user approval for any proposed action

## Safety

- No autonomous shell execution, root access or destructive fixes
- Credentials and sensitive logs are redacted before data is sent to external models
- Fault scenarios are tested only in a disposable Linux VM or WSL environment (WSL metrics may differ from native Linux)

## Tech stack

| Area | Tools |
| --- | --- |
| Language / environment | Python, Linux, WSL; optional C++ / Nexos |
| Data / ML | psutil, NumPy, Pandas, scikit-learn |
| Deep learning | PyTorch |
| LLM / retrieval | LangChain, FAISS; optional CrewAI |
| Interface / testing | CLI first; optional FastAPI, Streamlit; pytest |
| Version control | Git, GitHub, virtual environment |

## Repository structure

```
Neuros/
  src/neuros/      collector, preprocessing, detection, retrieval, diagnosis
  tests/           unit and integration tests
  experiments/     notebooks, benchmark scripts
  data/            sample or synthetic data only
  docs/            architecture, evaluation, roadmap
  README.md
  requirements.txt
  .gitignore
  LICENSE
```

## Milestones

| Week | Dates | Deliverable |
| --- | --- | --- |
| 12 | Mar 1-7 | Collector and dataset: stable sampling, CSV export, missing-value handling, reproducible fault labels |
| 13 | Mar 8-14 | Detection: threshold and Isolation Forest baselines, held-out evaluation, saved model |
| 14 | Mar 15-21 | Deep learning: autoencoder experiment compared against baselines; keep the simpler model if better |
| 15 | Mar 22-28 | RAG: indexed Linux documentation, source references, retrieval tests |
| 16 | Mar 29-Apr 4 | Diagnosis: structured evidence-backed reports, uncertainty handling, optional agent comparison |
| 17 | Apr 5-11 | Integration: CLI demo, tests, reproducible benchmark, README and architecture docs |

## Evaluation plan

- Generate controlled CPU load, memory pressure and disk activity in an isolated environment
- Record normal and anomalous intervals
- Split by run or time to prevent leakage
- Compare precision, recall, F1, false-positive rate and latency
- Evaluate diagnosis against known injected causes and check that cited evidence supports each claim
- Compare RAG versus no RAG and, if time permits, single versus multiple agents
- Report actual results, limitations and failed experiments

## Setup

Windows (PowerShell):

```
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Linux / WSL:

```
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Usage

Not available yet. A CLI demo is planned for Week 17.

## Definition of done

A new user can install dependencies, run a demo, reproduce a benchmark and inspect a diagnosis report. The repository contains tests, documented limitations, sample data, architecture and setup instructions.

## Limitations

To be documented as the project progresses.

## License


This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 Moulik Satija