# ENEL 525 Final Project — Battery State of Health Estimation

**Authors:** Muskan Fatima and Stuti Garg  
**Course:** ENEL 525, University of Calgary  
**Main notebook:** `ENEL525_Battery_SOH(4).ipynb`

## Project overview

This notebook investigates whether measurements taken during the first 300 seconds of a lithium-ion battery discharge can be used to estimate state of health (SOH) on a different battery from those used for model training. The reference model predicts SOH from discharge cycle number alone. It is compared with Ridge Regression and Random Forest models using early voltage and temperature measurements.

SOH is defined relative to each cell's first recorded discharge capacity:

`SOH (%) = 100 × Q(current cycle) / Q(first recorded cycle)`

The first capacity measurement is assumed to be available for calibration; it is not included as a predictor of the current cycle's SOH.

## Dataset

The notebook uses the NASA Ames Battery Data Set, specifically the **BatteryAgingARC-FY08Q4** subset containing four cells: **B0005, B0006, B0007, and B0018**.

- The notebook extracts **636 discharge records** (168, 168, 168, and 132, respectively).
- Each discharge supplies recorded capacity, time, voltage, and temperature data.
- After removing the first discharge from each cell to allow comparison with the previous-cycle feature, there are **632 modelling rows**.
- The experiments use the first **300 seconds measured from the first recorded sample**, not necessarily from the instant the load is applied.

**Data source:** B. Saha and K. Goebel, *Battery Data Set*, NASA Ames Prognostics Data Repository (2007). The notebook downloads the archive from:

https://phm-datasets.s3.amazonaws.com/NASA/5.+Battery+Data+Set.zip

## Running the notebook

1. Open `ENEL525_Battery_SOH(4).ipynb` in **Google Colab**.
2. Use a Python runtime and make sure the runtime has internet access for the initial dataset download. No GPU is required by the code.
3. Choose **Runtime > Run all**. The notebook is intended to run from top to bottom in a fresh runtime. Do not run the later analysis cells before the model-training cell has completed.
4. The first code cell downloads the NASA archive to `/content/nasa_battery_data.zip` if that file is not already present. The archive is approximately 210 MB, so the first download and nested model searches may take some time.
5. Check that the final cell prints **`Model comparison checks passed.`** It checks the number of model rows, the number of cells, predictions without missing values, and the expected number of evaluation results.

The notebook reads the four MATLAB files directly from the downloaded nested ZIP archive. No manual extraction, Google Drive mounting, or local data path changes are necessary in Colab. Outputs are displayed as tables and Matplotlib plots inside the notebook; it does not automatically export results to separate files.

## Python packages

The notebook uses Python's standard library (`io`, `pathlib`, `urllib.request`, and `zipfile`) together with:

- NumPy
- pandas
- SciPy (`scipy.io.loadmat`, with `simplify_cells=True`)
- Matplotlib
- scikit-learn

These packages are normally present in Google Colab. If needed, install them in a code cell before running the notebook:

```python
%pip install numpy pandas scipy matplotlib scikit-learn
```

The last notebook cell prints the installed Python, NumPy, pandas, SciPy, and scikit-learn versions. One saved run records Python 3.13.18, NumPy 2.4.6, pandas 2.2.3, SciPy 1.16.3, and scikit-learn 1.6.1. Matplotlib's version is not printed in the notebook. Colab package versions can change; these values describe the saved run rather than a required pinned environment.

## Notebook contents

The notebook proceeds through these steps:

1. **Data loading and inspection:** Downloads the NASA archive, extracts discharge operations and checks the four cell records.
2. **Target construction and exploration:** Computes capacity-relative SOH, reports battery inventory and plots SOH versus discharge cycle.
3. **Feature extraction:** Interpolates voltage at 60 and 180 seconds, voltage drop between 60 and 240 seconds, and temperature rise between 0 and 240 seconds. Cycle number is also included. An optional history feature is the change in 180-second voltage from the previous cycle.
4. **Model comparison:** Evaluates a cycle-count Linear Regression baseline, Ridge Regression with and without the history feature, and Random Forest with and without the history feature.
5. **Validation and tuning:** Uses nested leave-one-battery-out validation. Each outer test battery is excluded from model fitting and hyperparameter tuning. Scaling for Ridge is fitted inside its training pipeline. Random Forest uses 300 trees with `random_state=525`.
6. **Results and diagnostics:** Reports battery-level and pooled MAE, RMSE and R², the last 20% of recorded cycles, selected hyperparameters, prediction plots, permutation importance, Ridge coefficient analysis, and error near 70–80% SOH and across other SOH intervals.
7. **Reproducibility checks:** Prints library versions and verifies the main modelling tables.

The headline results in the saved notebook are **5.91 SOH percentage points mean RMSE** for the cycle-count baseline, **3.94** for Ridge with early features, and **2.61** for Random Forest with early features. These are unweighted averages of the four held-out battery-level RMSE values, not a single RMSE over all discharge rows.

## Notes and limitations

- There are only **four physical batteries**; the hundreds of discharge records are not hundreds of independent cells.
- The cells have different discharge cutoff voltages and were measured under controlled conditions. Results should not be assumed to transfer directly to other chemistries, variable loads, or operational battery management systems.
- The 70–80% SOH analysis is a retrospective error check using measured SOH. The final 20% of recorded discharge cycles is not necessarily the final 20% before physical end of life.
- The notebook includes the **main baseline/Ridge/Random Forest experiments** and diagnostic analyses. The exploratory **hybrid, gradient-boosting, measurement-window ablations, and periodic capacity-test comparison** described in the accompanying report are **not implemented in this attached notebook**. Those results require their separate code if they are part of the required reproducibility submission.
- The uploaded notebook retains an old error output in the optional *near-EOL by cell* cell (`NameError: predictions is not defined`). This reflects an out-of-order execution in the saved outputs. The variable `predictions` is created in the earlier nested-training cell. Running the notebook in order should avoid that particular error; a fresh full run has not been independently verified for this README.

## Submitted files

This README documents the notebook named above. The final report and presentation provide the broader discussion and additional exploratory results. If submitting those extension results for code reproducibility, include the corresponding implementation separately.
