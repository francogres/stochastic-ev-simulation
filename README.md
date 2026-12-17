# Stochastic Electric Vehicle Fleet Simulation (`V05_4_ev_fleet_sim`)

An open, jurisdiction-independent stochastic simulation model that estimates hourly electric vehicle (EV) charging demand and evaluates grid peak-shaving flexibility from **managed charging (V1G)** and **vehicle-to-grid (V2G)** across a full calendar year (8,760 hours, or 8,784 hours in a leap year).

Developed for **ESC470: Energy Systems Capstone Design** in collaboration with **Posterity Group**.

---

## Repository Contents

* **`V05_4_ev_fleet_sim.ipynb`** — Main 10-step stochastic simulation notebook (input validation, hourly Markov state & SOC simulation, V1G/V2G dispatchability, peak-demand reduction, and Monte Carlo reliability analysis).
* **`toronto_data_prep_V03.ipynb`** — Worked example data-preparation notebook converting raw Toronto 2025 public files into standardized inputs in `data/toronto_v03/`.
* **`los_angeles_data_prep_V03.ipynb`** — Worked example data-preparation notebook converting raw Los Angeles (LADWP) 2025 public files into standardized inputs in `data/los_angeles_v03/`.
* **`ESC470_Comparative_Whitepaper_Toronto_LA.pdf`** — Comparative technical white paper analyzing EV grid impacts, V1G/V2G flexibility, and reliability across Toronto and Los Angeles.
* **`ESC470_Final_Report.pdf`** — Complete ESC470 capstone design report detailing the simulation methodology, validation, and results.
* **`USER_MANUAL.md`** — Comprehensive user manual covering setup, configuration parameters, input/output file schemas, execution workflows, and adapting the model to new jurisdictions.
* **`Requirements.txt`** — Python package dependencies (`numpy`, `pandas`, `matplotlib`, `holidays`).
* **`data/`** — Shared EV specification library (`ev_types.csv`), two pre-processed example jurisdictions (`data/toronto_v03/` and `data/los_angeles_v03/`), and raw/calibration source datasets (`data/raw/` and `data/calibration/`).
* **`outputs/`** — Default output directory (initialized with `.gitkeep`) where running the simulation saves CSV result tables.

---

## Quickstart: Switching Between Toronto and Los Angeles Examples

No regional constants are hardcoded in `V05_4_ev_fleet_sim.ipynb`. Both **Toronto** (`data/toronto_v03/`) and **Los Angeles** (`data/los_angeles_v03/`) are included as ready-to-run worked examples.

1. **Install dependencies** (local Python 3.10+, or open directly in Google Colab):
   ```bash
   pip install -r Requirements.txt
   ```
2. **Open `V05_4_ev_fleet_sim.ipynb`** and locate the **Settings (`config`)** cell near the top of the notebook.
3. **Set the jurisdiction-specific parameters** for either worked example:

   | Setting Key | Toronto Example (`toronto_v03`) | Los Angeles Example (`los_angeles_v03`) |
   | :--- | :--- | :--- |
   | `data_folder` | `"data/toronto_v03"` | `"data/los_angeles_v03"` |
   | `output_folder` | `"outputs/V05.4_Toronto_output"` | `"outputs/V05.4_LA_output"` |
   | `timezone` | `"America/Toronto"` | `"America/Los_Angeles"` |
   | `holiday_country` | `"CA"` | `"US"` |
   | `holiday_region` | `"ON"` | `"CA"` |

4. **Run the notebook** (**Runtime $\rightarrow$ Run all** in Colab, or **Run $\rightarrow$ Run All Cells** in Jupyter). Results are exported automatically to `output_folder`.

> **Important Note on New Jurisdictions:** Toronto (`data/toronto_v03/`) and Los Angeles (`data/los_angeles_v03/`)—along with their respective `*_data_prep_V03.ipynb` notebooks—are provided as **worked examples**. Because public weather, utility load, and EV registration datasets vary in format across utilities and agencies, running the simulation on a **new jurisdiction** will likely require creating or adapting a dedicated data-preparation script to convert your local raw files into the standardized CSV schemas documented in [`USER_MANUAL.md`](USER_MANUAL.md).
