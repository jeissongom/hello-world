# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

This is a Jupyter notebook project demonstrating Planet Labs satellite imagery Analysis Ready Data (ARD) workflows. The single notebook lives at `jupyter-notebooks/workflows/analysis_ready_data/1_ard_intro_and_best_practices_jeisson.ipynb`.

### Running the notebook

- Start JupyterLab: `jupyter lab --ip=0.0.0.0 --port=8888 --no-browser --ServerApp.token='' --ServerApp.password=''`
- The notebook requires a valid Planet API key via the `PL_API_KEY` environment variable. Without it, cells that call Planet APIs will fail with `InvalidAPIKey`.
- Cells that only define data structures (AOI geometry, filters) or import libraries run without an API key.

### Key dependencies

All Python packages are installed via pip: `planet`, `rasterio`, `shapely`, `numpy`, `matplotlib`, `requests`, `jupyter`, `jupyterlab`.

### Gotchas

- `jupyter` and `jupyterlab` binaries install to `~/.local/bin`; ensure this is on `PATH`.
- There is no `requirements.txt` in this repo; dependencies must be installed manually.
- The notebook was designed for Google Colab (Python 3.12); it works locally with the same Python version.
- If `PL_API_KEY` is set **after** JupyterLab is already running, you must restart the JupyterLab process (not just the kernel) for the notebook to pick up the new environment variable.
