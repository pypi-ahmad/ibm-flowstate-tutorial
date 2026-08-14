# IBM FlowState (TSFM) Zero-to-Mastery Tutorial (Notebook-Only)

Notebook-first, end-to-end tutorial for IBM Research **FlowState**: a pretrained **time-series forecasting** model
exposed via `granite-tsfm` / `tsfm_public`.

This repo is designed to be:
- **Runnable end-to-end** on CPU (GPU optional if available)
- **Reproducible** via `uv` + a committed lockfile
- **Notebook-only code** (all tutorial logic lives in `.ipynb`)

## What You’ll Learn
- How FlowState expects inputs (`past_values`, `prediction_length`, `scale_factor`)
- How to get **mean** and **quantile** forecasts (uncertainty)
- How to evaluate vs a baseline (MAE, sMAPE, coverage-style checks)
- How to run an applied mini-project on `monash_tsf/tourism_monthly`

## Prerequisites
- Python `>=3.13`
- `uv` installed
- Internet access on first run (downloads deps, FlowState checkpoint, and dataset)

## Quickstart
```bash
cd /path/to/ibm-flowstate-tutorial

# Note: this repo’s environment may run in a restricted sandbox where ~/.cache is read-only.
# If you hit uv cache write errors, set UV_CACHE_DIR as below.
UV_CACHE_DIR=/tmp/uv-cache uv sync

UV_CACHE_DIR=/tmp/uv-cache uv run jupyter lab
```

Open the notebooks in order from `notebooks/`.

## Run End-to-End (Headless)
Executes all notebooks in sequence (useful for CI-style verification):
```bash
UV_CACHE_DIR=/tmp/uv-cache uv run jupyter nbconvert --to notebook --execute --inplace notebooks/00_setup_and_concepts.ipynb
UV_CACHE_DIR=/tmp/uv-cache uv run jupyter nbconvert --to notebook --execute --inplace notebooks/01_quickstart_flowstate.ipynb
UV_CACHE_DIR=/tmp/uv-cache uv run jupyter nbconvert --to notebook --execute --inplace notebooks/02_scaling_uncertainty_and_metrics.ipynb
UV_CACHE_DIR=/tmp/uv-cache uv run jupyter nbconvert --to notebook --execute --inplace notebooks/03_applied_project_tourism_monthly.ipynb
```

## Repo Structure
- `notebooks/`: the full tutorial (all functional code lives here)
- `artifacts/` (gitignored): local caches + generated plots/tables from executed notebooks
- `docs/`: short design spec for the tutorial

## Notes On Caching
The notebooks set Hugging Face caches under `artifacts/` (model weights + dataset) to avoid writing to home
directories in restricted environments.

## References
- Model checkpoint: `ibm-research/flowstate` on Hugging Face (revision `r1.1`)
- `granite-tsfm` / `tsfm_public` library: https://github.com/ibm-granite/granite-tsfm
- Dataset: Tourism Monthly `.tsf` from `sktime/tsf-datasets` (Monash TSF archive)

## License
This repository is a tutorial wrapper. Licenses for FlowState weights, `granite-tsfm`, and the dataset are governed by
their respective upstream projects. Review those licenses before commercial use.

<p align="center">Made with ❤️ by Ahmad Mujtaba</p>
