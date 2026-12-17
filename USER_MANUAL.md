# User Manual — Stochastic Electric Vehicle Fleet Simulation (`V05_4_ev_fleet_sim.ipynb`)

## 1. Overview

This repository contains an open, configurable stochastic simulation model that estimates hourly electric vehicle (EV) charging demand and evaluates the grid flexibility available from **managed charging (V1G)** and **vehicle-to-grid (V2G)** over a full calendar year (8,760 hours, or 8,784 hours in a leap year).

Key capabilities:
* **Individual-Vehicle Stochastic Simulation:** Models a weighted sample of battery-electric vehicles (BEVs) across four built-in duty classes (`passenger_car`, `passenger_suv`, `delivery_van`, `transit_bus`), tracking each vehicle's hourly operating state, location, driving energy, and battery state of charge (SOC).
* **Grid Flexibility & Peak Reduction:** Evaluates hourly shiftable load (V1G) and bidirectional export capacity (V2G) subject to charger limits, battery SOC floors, and driver next-trip energy reserves, then dispatches both strategies against jurisdiction baseline demand.
* **Monte Carlo Uncertainty & Reliability:** Runs repeated simulated years with distinct random seeds to report P10, P50 (median), P90, and mean profiles, 90%-reliable peak-window capacity, and the minimum participating fleet size needed to meet a target MW threshold.
* **Jurisdiction-Independent Core Model:** No regional constants are hardcoded in `V05_4_ev_fleet_sim.ipynb`. Two complete worked examples—**Toronto** (`data/toronto_v03/`) and **Los Angeles** (`data/los_angeles_v03/`)—are included with both raw data-preparation notebooks and pre-processed model inputs.

For the complete design rationale, literature background, validation analysis, and cross-city findings, see `ESC470_Final_Report.pdf` and `ESC470_Comparative_Whitepaper_Toronto_LA.pdf` in the repository root.

---

## 2. Repository Structure

```text
├── V05_4_ev_fleet_sim.ipynb                        # Main 10-step stochastic EV fleet simulation notebook
├── toronto_data_prep_V03.ipynb                     # Example data prep: raw Toronto data -> data/toronto_v03/
├── los_angeles_data_prep_V03.ipynb                 # Example data prep: raw LA data -> data/los_angeles_v03/
├── ESC470_Comparative_Whitepaper_Toronto_LA.pdf    # Comparative white paper (Toronto vs. Los Angeles)
├── ESC470_Final_Report.pdf                         # Complete capstone report (methodology, validation, results)
├── USER_MANUAL.md                                  # Detailed user guide (this document)
├── README.md                                       # Project summary and quickstart
├── Requirements.txt                                # Python package dependencies
├── .gitignore                                      # Git ignore rules
├── data/
│   ├── ev_types.csv                                # Shared EV technical specifications library
│   ├── toronto_v03/                                # Pre-processed Toronto 2025 example inputs
│   │   ├── ev_counts.csv
│   │   ├── weather.csv
│   │   ├── baseline_load.csv
│   │   ├── tou_schedule.csv
│   │   ├── participation.csv
│   │   ├── reference_values.csv
│   │   ├── prep_log.csv
│   │   └── calibration/
│   │       ├── driving.csv
│   │       └── arrivals.csv
│   ├── los_angeles_v03/                            # Pre-processed Los Angeles (LADWP) 2025 example inputs
│   │   ├── ev_counts.csv
│   │   ├── weather.csv
│   │   ├── baseline_load.csv
│   │   ├── tou_schedule.csv
│   │   ├── participation.csv
│   │   ├── reference_values.csv
│   │   ├── prep_log.csv
│   │   └── calibration/
│   │       └── driving.csv
│   ├── raw/                                        # Raw public downloads used by the data prep notebooks
│   │   ├── weather/                                # ECCC hourly climate CSVs (Toronto Station 31688)
│   │   ├── ieso_ontario_hourly_demand_2025.csv
│   │   ├── mto_ev_counts_by_fsa_2025Q4.csv
│   │   ├── statcan_new_registrations_ontario_2025_by_vehicle_type.csv
│   │   └── los_angeles/                            # Raw Los Angeles downloads
│   │       ├── KLAX_2025-2025.csv
│   │       ├── LAWDP_CAISO_Actual_Load.csv
│   │       ├── Vehicle_Population_Last_updated_04-28-2026_ada.xlsx
│   │       └── Medium_Heavy_Duty_Vehicle_Population_Last_updated_04-28-2026_ada.xlsx
│   └── calibration/                                # Raw calibration datasets
│       ├── data_for_fleet_dna_composite_data.csv   # Shared NREL Fleet DNA dataset (Toronto & LA)
│       └── tts2022_pd_Toronto.csv                  # Toronto 2022 Transportation Tomorrow Survey
└── outputs/                                        # Default output directory for generated CSV tables
```

---

## 3. Environment Setup

The model requires **Python 3.10 or later** and four open-source packages (`numpy`, `pandas`, `matplotlib`, `holidays`).

### Option A: Google Colab (Recommended — No Local Installation)
1. Upload or clone the repository folder into your Google Drive, or open `V05_4_ev_fleet_sim.ipynb` directly in Google Colab.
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

## 4. Switching Between the Toronto and Los Angeles Examples

Both **Toronto** (`data/toronto_v03/`) and **Los Angeles** (`data/los_angeles_v03/`) are pre-processed and ready to run out of the box without running the data preparation notebooks first.

### 4.1 Editing `V05_4_ev_fleet_sim.ipynb` Settings
Open `V05_4_ev_fleet_sim.ipynb` and update the **Settings (`config`)** cell near the top of the notebook depending on which worked example you want to run:

| `config` Key | Setting for **Toronto** | Setting for **Los Angeles (LADWP)** | Purpose |
| :--- | :--- | :--- | :--- |
| `data_folder` | `"data/toronto_v03"` | `"data/los_angeles_v03"` | Directory containing all jurisdiction input CSVs. |
| `output_folder` | `"outputs/V05.4_Toronto_output"` | `"outputs/V05.4_LA_output"` | Destination folder for CSV exports (use distinct names so runs do not overwrite each other). |
| `timezone` | `"America/Toronto"` | `"America/Los_Angeles"` | Local timezone used to map standard timestamps to local clock hours (with DST) for driver schedules and TOU periods. |
| `holiday_country` | `"CA"` | `"US"` | ISO country code for public holidays (treated as `"weekend"`). |
| `holiday_region` | `"ON"` | `"CA"` | Province/state code (`"ON"` = Ontario, `"CA"` = California). |
| `ev_types_file` | `"data/ev_types.csv"` | `"data/ev_types.csv"` | Shared across both jurisdictions. |

> **Note on `participation.csv`:** Both `data/toronto_v03/` and `data/los_angeles_v03/` contain a `participation.csv` file (`25%/10%` for cars and SUVs, `50%/15%` for delivery vans, and `100%/10%` for transit buses). When `participation.csv` is present in `data_folder`, those per-EV-type rates automatically override the scalar `managed_charging_rate` and `v2g_rate` defaults in `config` so both cities are evaluated under identical program adoption assumptions.

### 4.2 Editing Settings in the Data Preparation Notebooks (Optional)
You only need to run `toronto_data_prep_V03.ipynb` or `los_angeles_data_prep_V03.ipynb` if you want to regenerate the pre-processed CSVs from raw files or test different regional assumptions:
* **File paths & year (Imports/Setup cell):**
  * In `toronto_data_prep_V03.ipynb`: `RAW = Path("data/raw")`, `OUT = Path("data/toronto_v03")`, `YEAR = 2025`.
  * In `los_angeles_data_prep_V03.ipynb`: `RAW = Path("data/raw/los_angeles")`, `OUT = Path("data/los_angeles_v03")`, `YEAR = 2025`.
* **External regional parameters (`reference_values.csv`):**
  * Both notebooks write a `reference_values.csv` file inside their output folder on first run (`data/toronto_v03/reference_values.csv` or `data/los_angeles_v03/reference_values.csv`).
  * To test alternative assumptions—for example, changing `ev_share_in_load_area` in Los Angeles from `0.413` (LADWP service territory share) to `1.0` (full Los Angeles County)—edit `reference_values.csv` directly and re-run the data preparation notebook.

---

## 5. Input Files & Data Preparation Pipeline

Data flows through two stages:
1. **Raw Public Data (`data/raw/`, `data/calibration/`) $\rightarrow$ Example Data Prep Notebook $\rightarrow$ Model-Ready Inputs (`data/<jurisdiction>/`)**
2. **Model-Ready Inputs (`data/<jurisdiction>/` + `data/ev_types.csv`) $\rightarrow$ `V05_4_ev_fleet_sim.ipynb` $\rightarrow$ Output CSVs & Plots**

### 5.1 Worked Example Data Preparation Notebooks

#### Example A: Toronto (`toronto_data_prep_V03.ipynb` $\rightarrow$ `data/toronto_v03/`)
| Function | Raw Inputs Read | Standardized File Written | Processing Summary |
| :--- | :--- | :--- | :--- |
| `build_weather()` | `data/raw/weather/*.csv` | `weather.csv` | Filters ECCC Station `31688` for 2025, aligns to all 8,760 EST hours, and interpolates short gaps. |
| `build_baseline_load()` | `data/raw/ieso_ontario_hourly_demand_2025.csv` | `baseline_load.csv` | Parses IESO hour-ending demand into EST and scales by `toronto_share_of_ontario_demand` (`0.18`). |
| `build_ev_counts()` | `data/raw/mto_ev_counts_by_fsa_2025Q4.csv`, `data/raw/statcan_new_registrations_ontario_2025_by_vehicle_type.csv` | `ev_counts.csv` | Sums BEVs across Toronto FSAs (`M*`), deducts TTC electric buses (`100`), and splits remaining vehicles using StatCan registration shares. |
| `build_tou_schedule()` | `data/toronto_v03/reference_values.csv` | `tou_schedule.csv` | Generates OEB winter (Nov–Apr) and summer (May–Oct) weekday/weekend TOU periods. |
| `build_driving_calibration()` | `data/calibration/data_for_fleet_dna_composite_data.csv` | `calibration/driving.csv` | Converts NREL Fleet DNA commercial vehicle logs (`>= 0.5 hr`) into `distance_km` per driving hour for vans and buses. |
| `build_arrivals_calibration()` | `data/calibration/tts2022_pd_Toronto.csv` | `calibration/arrivals.csv` | Maps 2022 Transportation Tomorrow Survey weekday trips to `home` (`0`), `work` (`1`), or `public` (`2`) arrival locations (~85% weekday night arrivals at home). |

#### Example B: Los Angeles (`los_angeles_data_prep_V03.ipynb` $\rightarrow$ `data/los_angeles_v03/`)
| Function | Raw Inputs Read | Standardized File Written | Processing Summary |
| :--- | :--- | :--- | :--- |
| `build_weather()` | `data/raw/los_angeles/KLAX_2025-2025.csv` | `weather.csv` | Converts NOAA LAX observations from local clock time to PST and `°F` to `°C`, filling multi-hour gaps from the prior day's diurnal shape. |
| `build_baseline_load()` | `data/raw/los_angeles/LAWDP_CAISO_Actual_Load.csv` | `baseline_load.csv` | Filters CAISO/EnergyOnline hourly load to zone `LADWP` and converts local clock time to PST. |
| `build_ev_counts()` | `data/raw/los_angeles/Vehicle_Population_...xlsx`, `Medium_Heavy_Duty_Vehicle_Population_...xlsx` | `ev_counts.csv` | Classifies 2025 Los Angeles County BEVs by make/model and body style, then scales by `ev_share_in_load_area` (`0.413`) to match the LADWP service area. |
| `build_tou_schedule()` | `data/los_angeles_v03/reference_values.csv` | `tou_schedule.csv` | Generates LADWP Schedule R-1B residential TOU periods (on-peak `13–17`, mid-peak `10–13` and `17–20` weekdays; off-peak all other hours). |
| `build_driving_calibration()` | `data/calibration/data_for_fleet_dna_composite_data.csv` | `calibration/driving.csv` | Uses the same shared U.S. NREL Fleet DNA commercial vehicle dataset for `delivery_van` and `transit_bus`. |
| `build_participation()` | Built-in scenario table | `participation.csv` | Writes the same per-EV-type V1G/V2G participation rates as Toronto for a controlled cross-city comparison. |

*(Methodological note: Because Los Angeles has no public travel survey equivalent to Toronto's TTS in the raw dataset, `los_angeles_data_prep_V03.ipynb` does not write `calibration/arrivals.csv`; LA passenger arrivals use the simulation's built-in defaults, which place ~75% of weekday night arrivals at home compared to ~85% from the TTS for Toronto.)*

### 5.2 Required vs. Optional Model Input Files (`V05_4_ev_fleet_sim.ipynb`)

#### Required Files
If any required file is missing or fails validation, the simulation halts with a detailed error report naming the file and offending rows.

| File | Location | Required Columns | Format & Constraints |
| :--- | :--- | :--- | :--- |
| **`ev_counts.csv`** | `<data_folder>/ev_counts.csv` | `ev_type`, `count` | Non-negative integer BEV counts per vehicle type (`passenger_car`, `passenger_suv`, `delivery_van`, `transit_bus`). |
| **`weather.csv`** | `<data_folder>/weather.csv` | `timestamp`, `temp_c` | Exactly 8,760 consecutive hourly rows (8,784 for leap years) in **local standard time** (no DST gap/overlap). Temperatures within `[-50, 50]` °C. |
| **`ev_types.csv`** | `data/ev_types.csv` | `ev_type`, `duty_class`, `battery_kwh`, `kwh_per_km`, `charger_kw`, `v2g_kw` | Shared vehicle library supplied with the model. Every `ev_type` in `ev_counts.csv` must appear here. |

#### Optional Files & Fallback Behaviour
If an optional file is omitted, the model logs a note in `run_record.csv` and applies a documented fallback:

| File | Location | Required Columns | Fallback When Omitted |
| :--- | :--- | :--- | :--- |
| **`baseline_load.csv`** | `<data_folder>/baseline_load.csv` | `timestamp`, `load_mw` | Skips peak-window selection, peak-demand reduction (Step 8), and reliable capacity calculations (Step 9). Charging load outputs (Steps 6–7) still run. |
| **`participation.csv`** | `<data_folder>/participation.csv` | `ev_type`, `managed_charging_rate`, `v2g_rate` | Applies the global `managed_charging_rate` and `v2g_rate` set in `config` uniformly across all EV types. |
| **`tou_schedule.csv`** | `<data_folder>/tou_schedule.csv` | `month`, `day_type`, `hour`, `period` | Treats every hour of the year as `"off-peak"` (drivers exhibit no TOU price-delay response). |
| **`calibration/*.csv`** | `<data_folder>/calibration/` | Varies by table (`driving.csv`, `arrivals.csv`, `transitions.csv`, `drivers.csv`, `soc.csv`, `tou.csv`) | Uses built-in empirical/literature behavioural defaults for any missing table or thinly populated vehicle/time group (`< 20` observations). |

---

## 6. Configuration Settings (`config`)

All user-configurable parameters are defined in the **Settings / Configuration** cell near the top of `V05_4_ev_fleet_sim.ipynb`:

| Setting | Default | Allowed Range / Type | Description |
| :--- | :--- | :--- | :--- |
| `data_folder` | `"data/toronto_v03"` | Valid directory path | Folder containing the jurisdiction's input CSVs (`"data/toronto_v03"` or `"data/los_angeles_v03"` for the included examples). |
| `output_folder` | `"outputs/V05.4_output"` | Valid directory path | Folder where output CSVs and `run_record.csv` are saved. |
| `ev_types_file` | `"data/ev_types.csv"` | Valid CSV path | Path to the shared EV technical specification library. |
| `sample_size` | `2000` | Integer `>= 1` | Number of individual weighted vehicles simulated. Higher values reduce sampling noise at the cost of runtime and RAM. |
| `n_runs` | `50` | Integer `>= 1` | Number of Monte Carlo simulated years (using seeds `seed` through `seed + n_runs - 1`). |
| `seed` | `1` | Integer | Base random seed ensuring deterministic reproducibility. |
| `managed_charging_rate` | `0.25` | Float `[0.0, 1.0]` | Fallback share of each EV type enrolled in managed charging (V1G) when `participation.csv` is absent. |
| `v2g_rate` | `0.10` | Float `[0.0, 1.0]` | Fallback share of each EV type enrolled in V2G when `participation.csv` is absent. |
| `peak_window_hours` | `100` | Integer `[1, 8760]` | Number of highest baseline-load hours per year defining the grid peak window. |
| `reliability_level` | `0.90` | Float `(0.0, 1.0)` | Threshold probability across simulated years for reliable capacity (`0.90` = 10th percentile across runs). |
| `target_capacity_mw` | `10.0` | Float `> 0` | Target grid flexibility (MW) used to solve for minimum participating EVs. |
| `soc_floor` | `0.30` | Float `[0.0, 1.0]` | Minimum battery SOC permitted during V2G grid export. |
| `next_trip_reserve` | `0.10` | Float `[0.0, 1.0]` | Extra battery SOC margin reserved above the energy required for the vehicle's next driving sequence. |
| `charge_efficiency` | `0.90` | Float `(0.0, 1.0]` | Grid-to-battery charging efficiency ($\eta$). |
| `export_efficiency` | `0.90` | Float `(0.0, 1.0]` | Battery-to-grid V2G inverter export efficiency ($\eta_e$). |
| `low_soc_threshold` | `0.20` | Float `[0.0, 1.0]` | Battery SOC below which a parked vehicle plugs in immediately regardless of TOU price period. |
| `capacity_mode` | `"sustained"` | `"sustained"` or `"instantaneous"` | `"sustained"` shares one energy/headroom pool across consecutive peak hours; `"instantaneous"` evaluates each hour independently. |
| `holiday_country` | `"CA"` | ISO country code | Country code passed to the `holidays` package (`"CA"` for Toronto, `"US"` for Los Angeles). |
| `holiday_region` | `"ON"` | Province/state code | Sub-national region code (`"ON"` for Ontario, `"CA"` for California). |
| `timezone` | `"America/Toronto"` | IANA timezone string | Local timezone (`"America/Toronto"` or `"America/Los_Angeles"`). |

---

## 7. Model Calculation Workflow (Steps 1–10)

`V05_4_ev_fleet_sim.ipynb` executes ten sequential modules:

1. **Step 1 — Input Loading (`load_inputs`):** Reads `config`, locates required and optional files in `data_folder`, records file paths and fallback status, and stops immediately if a required file is missing.
2. **Step 2 — Input Validation (`validate_inputs`):** Audits all loaded DataFrames and `config` bounds: verifies column presence, numeric types, physical bounds, and continuous 1-hour timestamps. Up to **3 consecutive blank hours** in `weather.csv` or `baseline_load.csv` trigger a warning and are interpolated; longer gaps or invalid values halt execution with an error report.
3. **Step 3 — Input Preparation & Calendar Construction (`prepare_inputs`):** Interpolates short gaps ($\le 3$ hours), builds the 8,760-hour (or 8,784-hour) calendar mapping local standard time to local clock time, flags weekends and statutory holidays, assigns TOU periods, flags the top `peak_window_hours` of `baseline_load_mw` as `is_peak_hour`, and computes the hourly temperature driving-energy multiplier $f(T)$.
4. **Step 4 — Behavioural Parameter Estimation (`estimate_parameters`):** Builds hourly Markov state-transition matrices across EV type, day type, month, clock hour, location (`HOME`, `WORK`, `PUBLIC`), 4 SOC bands, and current state, borrowing hierarchically or falling back to documented defaults where `calibration/` data are absent or sparse (`< 20` observations).
5. **Step 5 — Weighted Fleet Creation (`create_fleet`):** Draws `sample_size` individual vehicles in proportion to `ev_counts.csv`, assigning scaling weights ($w_i = N_{\text{type}} / n_{\text{sim,type}}$), technical specs, driver profiles, target SOCs ($\mathcal{U}(0.90, 0.98)$), and V1G/V2G enrollment flags.
6. **Step 6 — Hourly Fleet Behaviour & SOC Simulation (`EVFleetSimulation` & `find_charging_sessions`):** Runs a 7-day pre-year warm-up (discarded), simulates all 8,760 hours via vectorized NumPy draws across four states (`DRIVING`, `PARKED`, `CHARGING`, `PLUGGED_IDLE`), extracts plug-in sessions with `next_trip_soc`, and verifies fleet-wide energy conservation within `0.1%`.
7. **Step 7 — Managed Charging & V2G Capacity (`calculate_fleet_availability`, `calculate_capacities`):** Aggregates weighted hourly charging demand and computes each home/depot session's deferrable V1G power and V2G exportable power without violating `soc_floor`, `next_trip_soc`, or charger ratings.
8. **Step 8 — Grid Impact & Peak Reduction (`_plan_managed_charging`, `_dispatch_v2g`, `calculate_peak_reduction`):** Shifts V1G sessions into lowest-demand off-peak hours, dispatches V2G exclusively during `is_peak_hour` windows with same-session off-peak recharging, and evaluates unmanaged, managed-only, V2G-only, and combined cases.
9. **Step 9 — Monte Carlo Simulation & Reliability (`run_monte_carlo`, `calculate_reliability`, `find_minimum_evs`):** Repeats Steps 6–8 across `n_runs` seeds, computes P10/P50/P90/mean distributions, extracts 90%-reliable capacity (`P10` across runs), and solves for minimum participating EVs needed to meet `target_capacity_mw`.
10. **Step 10 — Output Formatting, Plotting & Export (`format_outputs`, `plot_results`, `export_outputs`):** Verifies full annual hour continuity with zero NaNs, renders diagnostic figures inline, and exports all CSV tables plus `run_record.csv` to `config["output_folder"]`.

---

## 8. How to Run the Notebook: All at Once vs. Cell-by-Cell

### Method 1: Run All at Once (Recommended for Standard Full Runs)
1. Set your parameters in the **Settings / Configuration** cell.
2. Execute the entire notebook in one step:
   * **Google Colab:** Click **Runtime $\rightarrow$ Run all** (or `Ctrl+F9` / `Cmd+F9`).
   * **Local JupyterLab / VS Code:** Click **Run $\rightarrow$ Run All Cells** (or **Run All**).
3. Wait for all 50 Monte Carlo runs in Step 9 and Step 10 export to complete.

> **Google Colab Shared-File Note:** If you open a notebook stored in a shared Google Drive folder where multiple people have *Editor* access, Colab displays a security banner disabling `Run all`. To enable `Run all`, click **File $\rightarrow$ Save a copy in Drive** or **File $\rightarrow$ Open in playground mode** (ensure Google Drive is mounted and `config["output_folder"]` points to `/content/drive/MyDrive/...` so CSV exports persist).

### Method 2: Run Cell-by-Cell (`Shift + Enter`)
1. Run the **Setup**, **Imports**, and **Settings (`config`)** cells in order.
2. Run **Steps 1 through 5** sequentially and check the printed validation summary and fleet table.
3. **Optional Single-Year Preview (Steps 6–8):** Standalone execution cells after Steps 6, 7, and 8 let you inspect single-year session counts, capacity summaries, and dispatch plots immediately.
4. Run **Step 9** (`run_monte_carlo`, `calculate_reliability`) and **Step 10** (`format_outputs`, `plot_results`, `export_outputs`) to generate the full Monte Carlo figures and CSV files.

---

## 9. Outputs: Where to Find Them & How to Interpret Them

### 9.1 In-Notebook Plots (`plot_results`)
1. **Fleet Charging Load Through the Year (Daily Mean):** Daily mean unmanaged EV charging load (MW), showing the median (`P50`) curve and shaded `P10–P90` uncertainty band.
2. **Average Weekday Charging Load by Season:** 24-hour weekday load profiles (MW) comparing Winter, Spring, Summer, and Fall.
3. **EV Fleet Charging Load on the Highest-Demand Day (P50):** Compares hourly EV fleet net charging load (MW) across *Unmanaged charging*, *Managed charging only*, *V2G only*, and *Managed charging + V2G*.
4. **Reliable Capacity Against Participating EVs (Log Scale):** Plots 90%-reliable capacity (MW) against participating fleet size for both programs (`managed` and `v2g`) and both peak-window measures (`average hour` and `lowest hour`) alongside the `target_capacity_mw` line.

### 9.2 Exported CSV Files (`config["output_folder"]`)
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

## 10. Adapting the Model to a New Jurisdiction

The **Toronto (`data/toronto_v03/`)** and **Los Angeles (`data/los_angeles_v03/`)** folders—along with `toronto_data_prep_V03.ipynb` and `los_angeles_data_prep_V03.ipynb`—are provided as **worked examples**.

Because public utility load files, meteorological records, vehicle registration databases, and travel surveys use different schemas, time conventions (local clock time vs. standard time, hour-beginning vs. hour-ending), and geographic boundaries across jurisdictions, **running the model on a new jurisdiction will likely require writing or adapting a dedicated data-preparation script** rather than feeding raw agency files directly into `V05_4_ev_fleet_sim.ipynb`.

To add a new jurisdiction:
1. **Build standardized CSVs:** Use `toronto_data_prep_V03.ipynb` or `los_angeles_data_prep_V03.ipynb` as a template to convert your raw local data into a new folder `data/<new_jurisdiction>/` containing at minimum **`ev_counts.csv`** and **`weather.csv`** (8,760 consecutive hourly rows in local standard time) matching the schemas in Section 5.2.
2. **Add optional regional files (recommended):** Generate **`baseline_load.csv`**, **`tou_schedule.csv`**, **`participation.csv`**, and any local **`calibration/*.csv`** tables if utility peak-shaving and reliability metrics are needed.
3. **Update `config` in `V05_4_ev_fleet_sim.ipynb`:** Point `data_folder` to `"data/<new_jurisdiction>"`, set a new `output_folder`, and update `timezone`, `holiday_country`, and `holiday_region` to match the new jurisdiction.

---

## 11. Troubleshooting

| Issue / Error Message | Cause | Fix |
| :--- | :--- | :--- |
| **`CRITICAL` validation error: missing/duplicate hours** | `weather.csv` or `baseline_load.csv` uses daylight-saving timestamps (leaving a 1-hour gap in spring and duplicate hour in fall) or has `> 3` consecutive blank rows. | Convert timestamps to continuous local standard time (`8,760` rows, or `8,784` in a leap year) and fill long data gaps in your data prep script before running. |
| **Colab session crashes / Out of Memory (RAM)** | `sample_size` is too large for free Colab's 13.6 GB RAM (vehicles $\gtrsim 20,000$). | Keep `sample_size` at `2000`–`5000` (vehicles are weighted automatically to represent the full fleet). |
| **Peak reduction & reliability outputs skipped** | `baseline_load.csv` was not found in `config["data_folder"]`. | Add `baseline_load.csv` (`timestamp`, `load_mw`) to `data_folder` if you need grid peak-shaving and reliability metrics. |
| **Outputs disappear when Colab disconnects** | `config["output_folder"]` is set to a relative path (`"outputs/..."`) without Google Drive mounted. | Mount Google Drive in Cell 1 or download the `outputs/` folder before closing your Colab session. |
