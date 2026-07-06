# FlowState Tutorial (Notebook-Only) — Design

Date: 2026-07-06

## Goal
Create a **zero-to-mastery**, **notebook-first** tutorial repository for IBM Research **FlowState** (TSFM) time-series
forecasting that runs end-to-end on **CPU** and optionally uses **GPU** when available.

## Constraints
- All functional code lives in Jupyter notebooks (no Python package / `src/` module).
- Dependency management is via `uv` (no `pip`/`conda`).
- Secrets are never committed.

## Runtime Targets
- Notebook execution via `jupyter nbconvert --execute` must succeed without manual steps.
- The tutorial downloads model weights from Hugging Face and caches them locally under `artifacts/`.

## Structure
4 notebooks under `notebooks/`:
1. `00_setup_and_concepts.ipynb`: environment checks, determinism, FlowState mental model.
2. `01_quickstart_flowstate.ipynb`: load checkpoint, single-series forecast, uncertainty plotting.
3. `02_scaling_uncertainty_and_metrics.ipynb`: scale factor guidance, quantiles, baseline + metrics.
4. `03_applied_project_tourism_monthly.ipynb`: applied mini-project on `monash_tsf/tourism_monthly`, metrics table and plots.

## Data / Model
- Model: `ibm-research/flowstate` (revision `r1.1`).
- Dataset: Tourism Monthly `.tsf` file downloaded from `sktime/tsf-datasets` (Monash TSF archive).

## Verification
- `uv sync` installs dependencies.
- Execute all notebooks sequentially with `nbconvert`.
- Keep outputs out of git; store plots/tables under `artifacts/` (gitignored).
