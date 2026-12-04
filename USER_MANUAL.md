# User Manual — Stochastic Electric Vehicle Fleet Simulation (`V05_4_ev_fleet_sim.ipynb`)

## 1. Overview

This repository contains an open, configurable stochastic simulation model that estimates hourly electric vehicle (EV) charging demand and evaluates the grid flexibility available from **managed charging (V1G)** and **vehicle-to-grid (V2G)** over a full calendar year (8,760 hours, or 8,784 hours in a leap year).

Key capabilities:
* **Individual-Vehicle Stochastic Simulation:** Models a weighted sample of battery-electric vehicles (BEVs) across four built-in duty classes (`passenger_car`, `passenger_suv`, `delivery_van`, `transit_bus`), tracking each vehicle's hourly operating state, location, driving energy, and battery state of charge (SOC).
* **Grid Flexibility & Peak Reduction:** Evaluates hourly shiftable load (V1G) and bidirectional export capacity (V2G) subject to charger limits, battery SOC floors, and driver next-trip energy reserves, then dispatches both strategies against jurisdiction baseline demand.
* **Monte Carlo Uncertainty & Reliability:** Runs repeated simulated years with distinct random seeds to report P10, P50 (median), P90, and mean profiles, 90%-reliable peak-window capacity, and the minimum participating fleet size needed to meet a target MW threshold.
* **Jurisdiction-Independent Design:** No regional constants are hardcoded in `V05_4_ev_fleet_sim.ipynb`. You can analyze a new city or utility territory solely by supplying a new folder of CSV input files.

---

## 2. Repository Structure

```text
├── V05_4_ev_fleet_sim.ipynb       # Main 10-step stochastic EV fleet simulation notebook
├── toronto_data_prep.ipynb        # Worked example: converts raw Toronto data into model inputs
├── USER_MANUAL.md                 # Detailed user guide (this document)
├── README.md                      # Project summary and quickstart
├── Requirements.txt               # Python package dependencies
├── .gitignore                     # Git ignore rules
├── data/
│   ├── ev_types.csv               # Built-in EV technical specifications library (shared across runs)
│   ├── toronto_v03/               # Pre-processed, model-ready Toronto 2025 input files
│   │   ├── ev_counts.csv
│   │   ├── weather.csv
│   │   ├── baseline_load.csv
│   │   ├── tou_schedule.csv
│   │   ├── reference_values.csv
│   │   ├── prep_log.csv
│   │   └── calibration/
│   │       ├── driving.csv
│   │       └── arrivals.csv
│   ├── raw/                       # Raw public downloads for Toronto (inputs to toronto_data_prep.ipynb)
│   │   ├── weather/               # ECCC hourly climate CSVs (Station 31688)
│   │   ├── ieso_ontario_hourly_demand_2025.csv
│   │   ├── mto_ev_counts_by_fsa_2025Q4.csv
│   │   └── statcan_new_registrations_ontario_2025_by_vehicle_type.csv
│   └── calibration/               # Raw calibration downloads (inputs to toronto_data_prep.ipynb)
│       ├── data_for_fleet_dna_composite_data.csv
│       └── tts2022_pd_Toronto.csv
└── outputs/                       # Default output directory for generated CSV tables
```

---

## 3. Environment Setup

The model requires **Python 3.10 or later** and four open-source packages (`numpy`, `pandas`, `matplotlib`, `holidays`).

### Option A: Google Colab (Recommended — No Local Installation)
1. Upload the repository folder (or clone it) into your Google Drive, or open `V05_4_ev_fleet_sim.ipynb` directly in Google Colab.
2. In the **Setup** cell at the top of the notebook, mount Google Drive if your `data/` and `outputs/` folders live on Drive:
   ```python
   from google.colab import drive
   import os

   drive.mount('/content/drive')
   os.chdir('/content/drive/MyDrive/<your-project-folder>')
   ```
3. Ensure `Path.cwd()` points to the root repository folder containing `data/` and `outputs/`.
4. *Runtime expectations:* On a standard free Google Colab CPU runtime (2 vCPU, 13.6 GB RAM), 1 simulated year of 2,000 weighted vehicles takes ~45–60 seconds; a full 50-run Monte Carlo simulation takes ~35–45 minutes.

### Option B: Local JupyterLab / VS Code
1. Clone the repository and install dependencies:
   ```bash
   git clone <repository-url>
   cd <repository-folder>
   pip install -r Requirements.txt
   ```
2. Launch JupyterLab or VS Code and open `V05_4_ev_fleet_sim.ipynb`:
   ```bash
   jupyter lab V05_4_ev_fleet_sim.ipynb
   ```

---

## 4. Input Files & Data Preparation Pipeline

Data flows through two stages:
1. **Raw Public Data (`data/raw/`, `data/calibration/`) $\rightarrow$ `toronto_data_prep.ipynb` $\rightarrow$ Model-Ready Inputs (`data/toronto_v03/`)**
2. **Model-Ready Inputs (`data/toronto_v03/` + `data/ev_types.csv`) $\rightarrow$ `V05_4_ev_fleet_sim.ipynb` $\rightarrow$ Output CSVs & Plots**

> **Note:** Pre-processed Toronto 2025 files are already included in `data/toronto_v03/`. You only need to run `toronto_data_prep.ipynb` if you want to regenerate those files from raw sources or adapt the script for a new jurisdiction.

### 4.1 Data Preparation Notebook (`toronto_data_prep.ipynb`)
`toronto_data_prep.ipynb` converts raw public files into standardized CSVs in `data/toronto_v03/`, reads external assumptions from `data/toronto_v03/reference_values.csv`, and writes an audit trail to `data/toronto_v03/prep_log.csv`:

| Function | Raw Inputs Read | Standardized File Written | Processing Summary |
| :--- | :--- | :--- | :--- |
| `build_weather()` | `data/raw/weather/*.csv` | `weather.csv` | Filters ECCC Station `31688` for 2025, aligns to all 8,760 local standard hours, and linearly interpolates missing hours. |
| `build_baseline_load()` | `data/raw/ieso_ontario_hourly_demand_2025.csv` | `baseline_load.csv` | Parses IESO hour-ending demand into local standard time and scales by `toronto_share_of_ontario_demand` (`0.18`). |
| `build_ev_counts()` | `data/raw/mto_ev_counts_by_fsa_2025Q4.csv`, `data/raw/statcan_new_registrations_ontario_2025_by_vehicle_type.csv` | `ev_counts.csv` | Sums BEVs across Toronto FSAs (`M*`), deducts TTC electric buses (`100`), and splits remaining vehicles using StatCan registration shares. |
| `build_tou_schedule()` | Reference parameters (`reference_values.csv`) | `tou_schedule.csv` | Generates Ontario Energy Board (OEB) winter (Nov–Apr) and summer (May–Oct) weekday/weekend TOU periods by clock hour. |
| `build_driving_calibration()` | `data/calibration/data_for_fleet_dna_composite_data.csv` | `calibration/driving.csv` | Converts NREL Fleet DNA commercial vehicle driving logs (`>= 0.5 hr`) into `distance_km` per driving hour for `delivery_van` and `transit_bus`. |
| `build_arrivals_calibration()` | `data/calibration/tts2022_pd_Toronto.csv` | `calibration/arrivals.csv` | Maps 2022 Transportation Tomorrow Survey weekday trips to `home` (`0`), `work` (`1`), or `public` (`2`) arrival locations for cars and SUVs. |

### 4.2 Required vs. Optional Model Input Files (`V05_4_ev_fleet_sim.ipynb`)

#### Required Files
If any required file is missing or fails validation, the simulation halts with a detailed error report naming the file and offending rows.

| File | Location | Required Columns | Format & Constraints |
| :--- | :--- | :--- | :--- |
| **`ev_counts.csv`** | `data/<jurisdiction>/ev_counts.csv` | `ev_type`, `count` | Non-negative integer BEV counts per vehicle type (`passenger_car`, `passenger_suv`, `delivery_van`, `transit_bus`). |
| **`weather.csv`** | `data/<jurisdiction>/weather.csv` | `timestamp`, `temp_c` | Exactly 8,760 consecutive hourly rows (8,784 for leap years) in **local standard time** (no DST gap/overlap). Temperatures must be within `[-50, 50]` °C. |
| **`ev_types.csv`** | `data/ev_types.csv` | `ev_type`, `duty_class`, `battery_kwh`, `kwh_per_km`, `charger_kw`, `v2g_kw` | Shared vehicle library supplied with the model. Every `ev_type` in `ev_counts.csv` must appear here. |

#### Optional Files & Fallback Behaviour
If an optional file is omitted, the model logs a note in `run_record.csv` and applies a documented fallback:

| File | Location | Required Columns | Fallback When Omitted |
| :--- | :--- | :--- | :--- |
| **`baseline_load.csv`** | `data/<jurisdiction>/baseline_load.csv` | `timestamp`, `load_mw` | Skips peak-window selection, peak-demand reduction (Step 8), and reliable capacity calculations (Step 9). Charging load outputs (Steps 6–7) still run. |
| **`participation.csv`** | `data/<jurisdiction>/participation.csv` | `ev_type`, `managed_charging_rate`, `v2g_rate` | Applies the global `managed_charging_rate` and `v2g_rate` set in `config` uniformly across all EV types. |
| **`tou_schedule.csv`** | `data/<jurisdiction>/tou_schedule.csv` | `month`, `day_type`, `hour`, `period` | Treats every hour of the year as `"off-peak"` (drivers exhibit no TOU price-delay response). |
| **`calibration/*.csv`** | `data/<jurisdiction>/calibration/` | Varies by table (`driving.csv`, `arrivals.csv`, `transitions.csv`, `drivers.csv`, `soc.csv`, `tou.csv`) | Uses built-in empirical/literature behavioural defaults for any missing table or thinly populated vehicle/time group (`< 20` observations). |

---

## 5. Configuration Settings (`config`)

All user-configurable parameters are defined in the **Settings / Configuration** cell near the top of `V05_4_ev_fleet_sim.ipynb`:

| Setting | Default (Toronto) | Allowed Range / Type | Description |
| :--- | :--- | :--- | :--- |
| `input_folder` | `"data/toronto_v03"` | Valid directory path | Folder containing the jurisdiction's input CSVs. |
| `output_folder` | `"outputs/V05.4_output"` | Valid directory path | Folder where output CSVs and `run_record.csv` are saved. |
| `ev_types_file` | `"data/ev_types.csv"` | Valid CSV path | Path to the shared EV technical specification library. |
| `sample_size` | `2000` | Integer `>= 1` | Number of individual weighted vehicles simulated. Higher values reduce sampling noise at the cost of runtime and RAM. |
| `n_runs` | `50` | Integer `>= 1` | Number of Monte Carlo simulated years (using seeds `seed` through `seed + n_runs - 1`). |
| `seed` | `1` | Integer | Base random seed ensuring deterministic reproducibility. |
| `managed_charging_rate` | `0.25` | Float `[0.0, 1.0]` | Share of each EV type enrolled in managed charging (V1G) at home/depot chargers. |
| `v2g_rate` | `0.10` | Float `[0.0, 1.0]` | Share of each EV type enrolled in V2G at home/depot chargers (drawn as a subset of V1G participants). |
| `peak_window_hours` | `100` | Integer `[1, 8760]` | Number of highest baseline-load hours per year defining the grid peak window. |
| `reliability_level` | `0.90` | Float `(0.0, 1.0)` | Threshold probability across simulated years for reliable capacity (`0.90` = 10th percentile across runs). |
| `target_capacity_mw` | `10.0` | Float `> 0` | Target grid flexibility (MW) used to solve for minimum participating EVs. |
| `soc_floor` | `0.30` | Float `[0.0, 1.0]` | Minimum battery SOC permitted during V2G grid export. |
| `next_trip_reserve` | `0.10` | Float `[0.0, 1.0]` | Extra battery SOC margin reserved above the energy required for the vehicle's next driving sequence. |
| `charge_efficiency` | `0.90` | Float `(0.0, 1.0]` | Grid-to-battery charging efficiency ($\eta$). |
| `export_efficiency` | `0.90` | Float `(0.0, 1.0]` | Battery-to-grid V2G inverter export efficiency ($\eta_e$). |
| `low_soc_threshold` | `0.20` | Float `[0.0, 1.0]` | Battery SOC below which a parked vehicle plugs in immediately regardless of TOU price period. |
| `capacity_mode` | `"sustained"` | `"sustained"` or `"instantaneous"` | `"sustained"` shares one energy/headroom pool across consecutive peak hours; `"instantaneous"` evaluates each hour independently. |
| `holiday_country` | `"CA"` | ISO country code | Country code passed to the `holidays` package (public holidays are treated as `"weekend"`). |
| `holiday_region` | `"ON"` | Province/state code | Sub-national region code for public holidays (e.g., `"ON"` for Ontario, `"CA"` for California). |
| `timezone` | `"America/Toronto"` | IANA timezone string | Local timezone used to map local standard timestamps to local clock hours (with DST) for driver schedules and TOU periods. |

---

## 6. Model Calculation Workflow (Steps 1–10)

`V05_4_ev_fleet_sim.ipynb` executes ten sequential modules:

1. **Step 1 — Input Loading (`load_inputs`):**
   Reads `config`, locates required and optional files in `input_folder`, records file paths and fallback status, and stops immediately if a required file is missing.
2. **Step 2 — Input Validation (`validate_inputs`):**
   Audits all loaded DataFrames and `config` bounds: verifies column presence, numeric types, physical bounds (e.g., non-negative EV counts, temperatures in `[-50, 50]` °C, efficiencies in `(0, 1]`), and continuous 1-hour timestamps. Up to **3 consecutive blank hours** in `weather.csv` or `baseline_load.csv` trigger a warning and are interpolated; longer gaps or invalid values halt execution with an error report.
3. **Step 3 — Input Preparation & Calendar Construction (`prepare_inputs`):**
   Interpolates short gaps ($\le 3$ hours), builds the 8,760-hour (or 8,784-hour) calendar mapping local standard time to local clock time, flags weekends and statutory holidays, assigns TOU periods, flags the top `peak_window_hours` of `baseline_load_mw` as `is_peak_hour`, and computes the hourly temperature driving-energy multiplier $f(T)$ (Yuksel & Michalek fifth-order polynomial normalized to $1.00$ at $18\,^\circ\text{C}$, clamped to $[-26, 43]\,^\circ\text{C}$).
4. **Step 4 — Behavioural Parameter Estimation (`estimate_parameters`):**
   Builds hourly Markov state-transition matrices across EV type, day type (`weekday`/`weekend`), month, clock hour, location (`HOME`, `WORK`, `PUBLIC`), 4 SOC bands (`0–20%`, `20–50%`, `50–80%`, `80–100%`), and current state. Where `calibration/` tables contain $\ge 20$ observations for a group, empirical frequencies are used; sparse groups borrow hierarchically (same season $\rightarrow$ same duty class $\rightarrow$ full year $\rightarrow$ documented default).
5. **Step 5 — Weighted Fleet Creation (`create_fleet`):**
   Draws `sample_size` individual vehicles in proportion to `ev_counts.csv` (minimum 1 per EV type), assigning each vehicle a scaling weight ($w_i = N_{\text{type}} / n_{\text{sim,type}}$), battery capacity, energy consumption rate, 1:1 home/depot charger rating, V2G rating, driver profile (`commuter` 55%, `occasional` 25%, `weekend` 20%), target SOC ($\mathcal{U}(0.90, 0.98)$), TOU-responder flag, and V1G/V2G enrollment flags.
6. **Step 6 — Hourly Fleet Behaviour & SOC Simulation (`EVFleetSimulation` & `find_charging_sessions`):**
   Runs a 7-day pre-year warm-up (discarded) so vehicles enter January 1 at 00:00 with realistic locations and SOCs, then simulates all 8,760 hours via vectorized NumPy draws across four states (`DRIVING`, `PARKED`, `CHARGING`, `PLUGGED_IDLE`). Updates SOC hourly:
   $$\text{SOC}_{t+1} = \text{SOC}_t + \frac{\eta P_t - d_t \cdot m \cdot k \cdot f(T_t)}{B}$$
   Extracts every plug-in session with its `next_trip_soc` (energy needed until the next plug-in plus `next_trip_reserve`) and verifies fleet-wide energy conservation within `0.1%`.
7. **Step 7 — Managed Charging & V2G Capacity (`calculate_fleet_availability`, `calculate_capacities`):**
   Aggregates weighted hourly charging demand (total, by EV type, and by location) and computes each home/depot session's deferrable V1G power and V2G exportable power without violating `soc_floor`, `next_trip_soc`, or charger/inverter ratings—both at configured participation rates and with 100% of eligible chargers enrolled.
8. **Step 8 — Grid Impact & Peak Reduction (`_plan_managed_charging`, `_dispatch_v2g`, `calculate_peak_reduction`):**
   * *Managed Charging (V1G):* Shifts each participant's home/depot session energy into the lowest-demand hours of that same session (prioritizing hours before peak windows for V2G-enrolled vehicles).
   * *V2G Dispatch:* Exports power exclusively during `is_peak_hour` windows from enrolled home/depot vehicles, then recharges the exported energy plus round-trip losses in the lowest-demand later off-peak hours of the same or subsequent sessions.
   * *Grid Impact:* Computes annual system peak demand and peak reductions (MW and %) for unmanaged charging, managed charging only, V2G only, and managed charging + V2G combined, logging skipped sessions as missed opportunities and verifying zero constraint breaches.
9. **Step 9 — Monte Carlo Simulation & Reliability (`run_monte_carlo`, `calculate_reliability`, `find_minimum_evs`):**
   Repeats Steps 6–8 across `n_runs` seeds using the same fleet, computes P10/P50/P90/mean distributions, extracts 90%-reliable capacity (`P10` across runs) for both the single lowest peak-window hour and the peak-window average, and uses weighted bootstrap resampling (`500` draws) with bisection search to find the minimum participating EVs required to meet `target_capacity_mw` (up to $5\times$ the jurisdiction's fleet).
10. **Step 10 — Output Formatting, Plotting & Export (`format_outputs`, `plot_results`, `export_outputs`):**
    Verifies full 8,760-hour (or 8,784-hour) continuity with zero NaNs, generates diagnostic figures inline, and exports all summary and hourly tables plus `run_record.csv` to `config["output_folder"]`.

---

## 7. How to Run the Notebook: All at Once vs. Cell-by-Cell

### Method 1: Run All at Once (Recommended for Standard Full Runs)
1. Set your parameters in the **Settings / Configuration** cell.
2. Execute the entire notebook in one step:
   * **Google Colab:** Click **Runtime $\rightarrow$ Run all** (or `Ctrl+F9` / `Cmd+F9`).
   * **Local JupyterLab / VS Code:** Click **Run $\rightarrow$ Run All Cells** (or **Run All**).
3. Wait for all 50 Monte Carlo runs in Step 9 and Step 10 export to complete.

> **Google Colab Shared-File Note:** If you open a notebook stored in a shared Google Drive folder where multiple people have *Editor* access, Colab displays a security banner disabling `Run all`. To enable `Run all`:
> * Click **File $\rightarrow$ Save a copy in Drive** and run your personal copy, **or**
> * Click **File $\rightarrow$ Open in playground mode** (as long as Google Drive is mounted and `config["output_folder"]` points to `/content/drive/MyDrive/...`, all output CSVs will still save directly to Drive).

### Method 2: Run Cell-by-Cell (`Shift + Enter`)
Running cell-by-cell is ideal when testing a new jurisdiction or inspecting single-year intermediate diagnostics:
1. Run the **Setup**, **Imports**, and **Settings (`config`)** cells in order.
2. Run **Steps 1 through 5** sequentially and check the printed validation summary and fleet table.
3. **Optional Single-Year Preview (Steps 6–8):** The notebook includes standalone execution cells after Steps 6, 7, and 8 that run a single test year (`seed`) so you can inspect individual session counts, capacity summaries, and single-year dispatch plots immediately.
4. Run **Step 9** (`run_monte_carlo` and `calculate_reliability`) to execute all `n_runs` simulated years, followed by **Step 10** (`format_outputs`, `plot_results`, and `export_outputs`) to generate the final figures and CSV files. *(If you only want the final 50-year results, you can skip the standalone single-year test execution cells in Steps 6–8 and jump straight from defining the functions to Step 9 and Step 10.)*

---

## 8. Outputs: Where to Find Them & How to Interpret Them

### 8.1 In-Notebook Plots (`plot_results`)
When Step 10 completes, `plot_results()` renders diagnostic figures directly below the Step 10 code cell:
1. **Fleet Charging Load Through the Year (Daily Mean):** Time series of daily mean unmanaged EV charging load (MW), showing the median (`P50`) line and shaded `P10–P90` uncertainty band across simulated years.
2. **Average Weekday Charging Load by Season:** 24-hour weekday load profiles (MW) comparing Winter, Spring, Summer, and Fall.
3. **EV Fleet Load on the Highest-Demand Day / Peak-Window Comparison:** Compares hourly EV fleet net charging load (MW) across four dispatch cases—*Unmanaged charging*, *Managed charging only*, *V2G only*, and *Managed charging + V2G*—showing evening load deferral, afternoon V2G export dips, and overnight V2G recharge.
4. **Reliable Capacity Against Participating EVs (Log Scale):** Plots 90%-reliable capacity (MW) against participating fleet size for both programs (*managed* and *v2g*) and both peak-window measures (*average hour* and *lowest hour*) alongside the horizontal `target_capacity_mw` line.

### 8.2 Exported CSV Files (`config["output_folder"]`)
All tabular results are saved as standard UTF-8 CSV files in `config["output_folder"]` (default: `outputs/V05.4_output/`):

| Output File | Rows | Key Contents |
| :--- | :--- | :--- |
| **`hourly_profile.csv`** | `8,760` (`8,784` leap) | Complete hourly time series (`timestamp`, `month`, `season`, `day_type`, `hour`, `baseline_load_mw`, `is_peak_hour`) plus `p10`, `p50`, `p90`, and `mean` for total charging MW, EV-type splits, location splits, average SOC, shiftable MW, V2G MW, net grid loads, and V2G export/recharge MW. |
| **`summary.csv`** | ~`36` metrics | `metric`, `p10`, `p50`, `p90`, and `mean` across all Monte Carlo runs (annual EV MWh, peak EV MW, system peak with EVs, managed/V2G/combined peak reductions in MW and %, V2G exported/recharged MWh, unmet driving MWh, and missed-opportunity counts). |
| **`daily_load_shape.csv`** | `192` (`4 seasons × 2 day types × 24 h`) | Mean 24-hour charging load profile (MW) by season and day type, broken down by total fleet, EV type, and charging location. |
| **`average_soc.csv`** | `68` (`52 weeks + 12 months + 4 seasons`) | Fleet-wide mean battery SOC (`period_type`, `period`, `average_soc`). |
| **`reliability.csv`** | ~`12` items | Scalar reliability metrics (`reliable_managed_mw`, `reliable_managed_avg_mw`, `reliable_v2g_mw`, `reliable_v2g_avg_mw`, full-enrolment capacities, participant counts, and `min_evs_*` to meet `target_capacity_mw`). |
| **`capacity_by_participants.csv`** | ~`60` rows | Lookup table (`program`, `measure`, `n_evs`, `reliable_mw`) used to plot reliable capacity curves across fleet sizes. |
| **`run_record.csv`** | ~`50–80` rows | Complete reproducibility audit log (`category`, `item`, `value`) recording `MODEL_VERSION`, seeds, all `config` settings, input file paths, parameter sources, gap-filling notes, and headline P50 results. |

---

## 9. Worked Example: Toronto 2025 Benchmark

Running `V05_4_ev_fleet_sim.ipynb` with default settings (`input_folder = "data/toronto_v03"`, `sample_size = 2000`, `n_runs = 50`, `seed = 1`, `managed_charging_rate = 0.25`, `v2g_rate = 0.10`) simulates Toronto's **30,508 BEVs** (`3,979` cars, `25,435` SUVs/pickups, `994` delivery vans, `100` transit buses) and should reproduce the following headline P50 (P10–P90) benchmarks:

* **Annual EV Charging Energy:** `128.7 GWh` (`128.4–128.9 GWh`)
* **Peak Unmanaged EV Charging Load:** `42.3 MW` (`39.9–44.4 MW`)
* **Annual System Peak (Unmanaged):** `4,504.2 MW` (`4,501.1–4,508.3 MW`)
* **Combined Peak Reduction (Managed + V2G):** `8.95 MW` / `0.20%` (`6.70–12.11 MW`)
* **90%-Reliable Capacity (Average Peak-Window Hour):** `3.55 MW` for managed charging (`7,943` participants); `7.41 MW` for V2G (`3,112` participants)
* **Minimum Participating EVs for 10 MW Target (Average Peak-Window Hour):** ~`4,400` V2G EVs or ~`23,200` managed-charging EVs

---

## 10. Adapting the Model to a New Jurisdiction

To run the simulation for another city or utility without editing model code:
1. Create a new folder `data/<new_jurisdiction>/`.
2. Add at minimum **`ev_counts.csv`** and **`weather.csv`** (8,760 hourly rows in local standard time) matching the column schemas in Section 4.2.
3. Optionally add **`baseline_load.csv`**, **`tou_schedule.csv`**, **`participation.csv`**, and any local **`calibration/*.csv`** tables (using `toronto_data_prep.ipynb` as a template).
4. In `V05_4_ev_fleet_sim.ipynb`, update `config["input_folder"]`, `config["output_folder"]`, `config["holiday_country"]`, `config["holiday_region"]`, and `config["timezone"]`, then run the notebook.

---

## 11. Troubleshooting

| Issue / Error Message | Cause | Fix |
| :--- | :--- | :--- |
| **`CRITICAL` validation error: missing/duplicate hours** | `weather.csv` or `baseline_load.csv` uses daylight-saving timestamps (leaving a 1-hour gap in spring and duplicate hour in fall) or has `> 3` consecutive blank rows. | Convert timestamps to continuous local standard time (`8,760` rows, or `8,784` in a leap year) and fill long data gaps before running. |
| **Colab session crashes / Out of Memory (RAM)** | `sample_size` is too large for free Colab's 13.6 GB RAM (vehicles $\gtrsim 20,000$). | Keep `sample_size` at `2000`–`5000` (vehicles are weighted automatically to represent the full fleet). |
| **Peak reduction & reliability outputs skipped** | `baseline_load.csv` was not found in `config["input_folder"]`. | Add `baseline_load.csv` (`timestamp`, `load_mw`) to `input_folder` if you need grid peak-shaving and reliability metrics. |
| **Outputs disappear when Colab disconnects** | `config["output_folder"]` is set to a relative path (`"outputs/..."`) without Google Drive mounted. | Mount Google Drive in Cell 1 or download the `outputs/` folder before closing your Colab session. |