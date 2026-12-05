# Station-Level Neural Post-Processing for AI Weather Foundation Models

**ETH Zürich — Diploma of Advanced Studies (DAS) in Data Science Capstone Project**  
*In collaboration with the Swiss Data Science Center (SDSC)*  
**Supervisors:** Dr. Yun Cheng (`yun.cheng@sdsc.ethz.ch`), Dr. Özdemir Firat (`firat.ozdemir@sdsc.ethz.ch`)

---

## Project Overview

Data-driven AI weather foundation models (such as GraphCast, AIFS, and GenCast) produce global forecasts on $0.25^\circ$ grids (~25 km), whereas operational decisions take place at discrete surface weather stations affected by local topography and microclimates. This capstone project develops and evaluates probabilistic neural post-processing methods mapping gridded AI weather forecasts and local terrain/station features to calibrated station-level predictive distributions (evaluated via proper scoring rules such as CRPS).

---

## Research Directory (`research/`)

The `research/` directory contains the literature review, illustrated study summaries, interactive conceptual demos, and WeatherBench 2 exploration notebooks:

```
research/
├── DAS8_CHENG.pdf                      # Capstone project description
├── W1-papers/                          # Week 1 papers (GraphCast, AIFS, GenCast, WeatherBench 2)
├── W2-papers/                          # Week 2 papers (Gneiting & Raftery 2007, Rasp & Lerch 2018, Schulz & Lerch 2022)
├── W3-papers/                          # Week 3 papers
├── graphcast_summary/                  # Illustrated study summary: GraphCast (Lam et al., 2023)
├── aifs_summary/                       # Illustrated study summary: ECMWF AIFS (Lang et al., 2024)
├── gencast_summary/                    # Illustrated study summary: GenCast (Price et al., 2024)
├── weatherbench2_summary/              # Illustrated study summary: WeatherBench 2 (Rasp et al., 2024)
├── gneiting2007_summary/               # Study notes: Scoring Rules & CRPS (Gneiting & Raftery, 2007)
├── rasp_lerch_2018_summary/            # Illustrated study summary: Neural Post-Processing (Rasp & Lerch, 2018)
├── schulz_lerch_2022_summary/          # Illustrated study summary: DRN/BQN/HEN (Schulz & Lerch, 2022)
├── zanetta_2024_summary/               # Illustrated study summary: Zanetta et al. (2024)
├── blurring_vs_diffusion_onepager/     # One-pager: MSE Blurring vs. Diffusion
├── model_comparison_summary/           # Cross-model comparison table & figures
├── graphcast_blurring_demo/            # Toy scripts & interactive HTML explorer for forecast blurring
└── wb2_exploration/                    # WeatherBench 2 notebooks (wb2_one_day.ipynb, wb2_forecast_vs_era5.ipynb, crps_sandbox.ipynb)
```

---

## Verified WeatherBench 2 Data Notes

- **GraphCast:** `2018` and `2020` only, 00/12 UTC init, 6h–10d leads, coordinates `lat`/`lon` (open with `decode_timedelta=True`; latitude south→north).
- **IFS-HRES:** `2016–2022`, 00/12 UTC init, 0h–10d leads, coordinates `latitude`/`longitude`.
- **ERA5:** `1959–2023`, 6-hourly reference fields (latitude north→south).
- **AIFS:** Not included in WeatherBench 2.
- All WB2 $0.25^\circ$ Zarr stores are publicly accessible on GCS (`gs://weatherbench2/datasets/`) with `storage_options={"token": "anon"}`, using longitudes in $[0^\circ, 360^\circ)$.

---

## Running Notebooks & Environment Setup

### 1. Local (macOS `.venv` + Jupyter Notebook)
Launch Jupyter Notebook locally (e.g., for the WeatherBench 2 notebooks):
```bash
cd /Users/roukayakeinj/Desktop/project/research/wb2_exploration
python3 -m notebook
```
Then open a notebook and select **`Python 3.13 (.venv)`** as the kernel (already registered).

- **Activate `.venv` in terminal (for running `.py` scripts or installing packages):**
  ```bash
  cd /Users/roukayakeinj/Desktop/project
  source .venv/bin/activate
  ```
- **Re-register the `.venv` kernel (only needed if `Python 3.13 (.venv)` stops showing up):**
  ```bash
  cd /Users/roukayakeinj/Desktop/project
  .venv/bin/python -m ipykernel install --user --name project-venv --display-name "Python 3.13 (.venv)"
  ```
- **Recreate `.venv` from scratch (requires Python $\ge$ 3.10; macOS default 3.9 is too old):**
  ```bash
  python3.12 -m venv .venv   # or python3.13
  source .venv/bin/activate
  pip install torch numpy scipy pandas xarray zarr gcsfs matplotlib ipykernel pytest
  ```

### 2. Renku (JupyterLab)
1. Open a Terminal (**File → New → Terminal**) and install the packages into the default `Python3` environment:
   ```bash
   pip install pandas xarray zarr gcsfs matplotlib
   ```
2. Open your notebook, select **`Python3`** (**Kernel → Change Kernel… → Python3**), restart the kernel (**Kernel → Restart Kernel…**), and run the cells.
3. Wait until terminal commands finish before clicking **Pause** on the Renku session.

### 3. Google Colab
1. Go to [colab.research.google.com](https://colab.research.google.com) → **File → Upload notebook** (or open from your GitHub repo).
2. Run this in the first cell to install the WeatherBench 2 dependencies (`pandas` and `matplotlib` are already pre-installed in Colab):
   ```python
   !pip install -q xarray zarr gcsfs
   ```
3. *(Optional for GPU training)*: **Runtime → Change runtime type → T4 GPU**.
