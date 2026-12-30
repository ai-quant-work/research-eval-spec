# research-eval-spec

Open schemas and verification invariants for deterministic quantitative research runtimes.

## Motivation

Autonomous research agents can synthesize and test thousands of systematic hypotheses per day. Without strict causal boundaries between historical information availability and evaluation horizons, automated search rapidly amplifies subtle timing distortions and regime fragility.

`research-eval-spec` defines a minimal, vendor-neutral contract for representing research runs, causal observation cutoffs, and falsification artifacts across multi-agent evaluation pipelines.

## Core Invariants

1. **Causal Sealing** — Every observation entering a research run carries an immutable availability timestamp strictly preceding the decision horizon. Historical revisions and restatements are versioned rather than overwritten.
2. **Deterministic Replay** — Research runs bind exact dataset snapshots, universe definitions, and parameter manifests so any candidate hypothesis can be reproduced byte-for-byte.
3. **Regime-Stratified Falsification** — Evaluation artifacts report stability across distinct volatility and macro regimes rather than relying on single-period summary metrics.

## Specification Artifacts

- `schemas/research_run.schema.json` — Canonical manifest for an autonomous research execution, causal cutoff bindings, and verification status.

## Status

Early draft (`v0.1.0-draft`) published by [AI-Quant Labs](https://ai-quant.work).
