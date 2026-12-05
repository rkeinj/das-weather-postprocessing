# Station-Level Neural Post-Processing for AI Weather Foundation Models

**ETH Zürich — Diploma of Advanced Studies (DAS) in Data Science Capstone Project**  
*In collaboration with the Swiss Data Science Center (SDSC)*  
**Supervisors:** Dr. Yun Cheng (`yun.cheng@sdsc.ethz.ch`), Dr. Özdemir Firat (`firat.ozdemir@sdsc.ethz.ch`)

---

## Project Overview

Data-driven AI weather foundation models (such as GraphCast, AIFS, and GenCast) produce global forecasts on $0.25^\circ$ grids (~25 km), whereas operational decisions take place at discrete surface weather stations affected by local topography and microclimates. This capstone project develops and evaluates probabilistic neural post-processing methods mapping gridded AI weather forecasts and local terrain/station features to calibrated station-level predictive distributions (evaluated via proper scoring rules such as CRPS).

---

## Repository Structure

```
├── README.md                       # Project overview & setup instructions
├── requirements.txt                # Shared Python dependencies (used by Renku & local .venv)
├── .gitignore                      # Ignores local .venv/, research/, GEMINI.md, large data & caches
└── notebooks/
    └── wb2_one_day.ipynb           # WeatherBench 2: One GraphCast forecast vs. ERA5 (one day)
```

*(Note: personal study notes, literature PDFs, and illustrated summaries live locally in `research/`, which is ignored in `.gitignore` to keep the Git repository lightweight.)*

---

## Running Notebooks & Environment Setup

### 1. RenkuLab (Zero-Setup — Recommended)
The Renku project uses a **Code-based Session Launcher** built automatically from `requirements.txt`:
1. Open the Renku project and click **Launch** on the code-based JupyterLab launcher.
2. Open `das-weather-postprocessing/notebooks/wb2_one_day.ipynb` and run all cells using the **`Python3`** kernel—all dependencies are pre-installed.
3. Whenever you add a new package to `requirements.txt` and push to GitHub, trigger a rebuild on the Renku launcher so the container image updates.

### 2. Local (macOS `.venv` + Jupyter Notebook)
- **Sync / install dependencies from `requirements.txt`:**
  ```bash
  cd /Users/roukayakeinj/Desktop/project
  .venv/bin/pip install -r requirements.txt
  ```
- **Register `.venv` as `Python3` (one-time, matches Renku's kernel name to avoid Git metadata flips):**
  ```bash
  cd /Users/roukayakeinj/Desktop/project
  .venv/bin/python -m ipykernel install --user --name python3 --display-name "Python3"
  ```
- **Launch Jupyter Notebook:**
  ```bash
  cd /Users/roukayakeinj/Desktop/project/notebooks
  python3 -m notebook
  ```
  Select **`Python3`** as the kernel.
- **Recreate `.venv` from scratch (requires Python $\ge$ 3.10; macOS default 3.9 is too old):**
  ```bash
  python3.12 -m venv .venv   # or python3.13
  .venv/bin/pip install -r requirements.txt ipykernel
  ```

### 3. Google Colab
1. Open [colab.research.google.com](https://colab.research.google.com) → **File → Open notebook → GitHub** (or upload `.ipynb`).
2. Install the WeatherBench 2 dependencies in the first cell:
   ```python
   !pip install -q xarray zarr gcsfs
   ```
3. *(Optional for GPU training)*: **Runtime → Change runtime type → T4 GPU**.

### Git Tip for Notebooks
- If you only opened or ran a notebook to inspect it (no real edits) and Git flags metadata/run-number changes, discard them with:
  ```bash
  git checkout -- notebooks/wb2_one_day.ipynb
  ```

---

## Verified WeatherBench 2 Data Notes

- **GraphCast:** `2018` and `2020` only, 00/12 UTC init, 6h–10d leads, coordinates `lat`/`lon` (open with `decode_timedelta=True`; latitude south→north).
- **IFS-HRES:** `2016–2022`, 00/12 UTC init, 0h–10d leads, coordinates `latitude`/`longitude`.
- **ERA5:** `1959–2023`, 6-hourly reference fields (latitude north→south).
- **AIFS:** Not included in WeatherBench 2.
- All WB2 $0.25^\circ$ Zarr stores are publicly accessible on GCS (`gs://weatherbench2/datasets/`) with `storage_options={"token": "anon"}`, using longitudes in $[0^\circ, 360^\circ)$.
