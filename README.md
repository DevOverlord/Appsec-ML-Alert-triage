# AppSec ML Alert Triage

> **Author:** Dr. Devjyoti Raha
Reproducible ML and graph-learning experiments for prioritizing application-security alerts and detecting risky dismissals.

## Research context

Modern AppSec programs combine SAST, DAST, IAST, SCA, secret scanning, API security, and cloud-security findings. The highest-value problem is not merely alert volume: it is identifying the small number of dismissed or deprioritized findings that deserve renewed human attention.

## Objective

Evaluate whether interpretable ML and Graph Neural Network (GNN) approaches can prioritize alert-review candidates using only sanctioned, sanitized data and clear evaluation criteria.

## Guardrails

- Models recommend a review priority; they do not close findings or override security policy.
- Decision outcomes remain deterministic and human-governed.
- Datasets are synthetic, anonymized, or explicitly approved for release.
- Dataset splits prevent leakage across repositories, services, and time windows.
- Experiments record seeds, versions, configuration, features, and metrics.

## Candidate graph

```text
Finding <-> code component <-> repository <-> dependency
   |               |                 |             |
Scanner         owner/service      policy        CVE/CWE
```

## Evaluation

- Precision/recall for risky-dismissal review candidates
- PR-AUC and calibration
- Analyst-review workload reduction
- False-negative risk and subgroup checks
- Explanation quality and feature/graph ablation

## First milestone

Publish a synthetic dataset specification, baseline deterministic heuristic, and reproducible tabular-model benchmark before introducing a GNN.

## Status

Repository scaffold. This will remain a research-to-production project with explicit safety and governance boundaries.
