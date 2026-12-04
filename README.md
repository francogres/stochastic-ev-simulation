## Getting Started

### Repository Structure
```text
├── V05_4_ev_fleet_sim.ipynb      # Main stochastic EV fleet & grid flexibility model
├── requirements.txt           # Python dependencies for local execution
├── data/
│   ├── ev_types.csv           # Shared EV type library (battery, efficiency, charger specs)
│   └── toronto_v03/           # Worked example inputs (counts, weather, load, TOU, calibration)
└── outputs/                   # Generated CSV outputs and figures
```

### Option 1: Run in Google Colab (Recommended)
1. **Copy the project files to your Google Drive:**
   * Download this repository (or clone it) and upload the entire folder into your Google Drive (`My Drive/<YOUR-REPO>`), making sure `data/` and `V05_4_ev_fleet_sim.ipynb` sit in the same folder.
2. **Open the notebook in Colab:**
   * Right-click `V05_4_ev_fleet_sim.ipynb` in Google Drive and select **Open with → Google Colaboratory** (or click the **Open in Colab** badge at the top of the notebook).
3. **Verify the working directory:**
   * In the first code cell (**SETUP**), confirm that `PROJECT_DIR` matches the path to your folder in Google Drive (e.g., `"/content/drive/MyDrive/<YOUR-REPO>"`).
4. **Configure and run:**
   * Review the **Model settings** cell (Toronto 2025 is pre-configured as the worked example) and select **Runtime → Run all**.

*(Alternative Colab workflow without Google Drive: open the notebook directly from GitHub in Colab, comment out the `drive.mount` lines in Cell 1, and run `!git clone https://github.com/<YOUR-USERNAME>/<YOUR-REPO>.git && %cd <YOUR-REPO>` before running the remaining cells.)*

### Option 2: Run Locally (Jupyter / VS Code)
1. Clone the repository and install dependencies (Python 3.9+ required):
   ```bash
   git clone [https://github.com/](https://github.com/)<YOUR-USERNAME>/<YOUR-REPO>.git
   cd <YOUR-REPO>
   pip install -r requirements.txt
   ```
2. Launch Jupyter from the repository root (`jupyter notebook` or open in VS Code) and run all cells from top to bottom. Cell 1 automatically detects a local environment and uses the repository root as the working folder.
