# Final-Project-EDW-Kelompok-6
# Do Transfer Functions Improve Deep Learning Forecasts of Weekly Gasoline Prices?
Final project of Group 6, Time Series Econometrics.

This project tests whether combining a transfer function (TF) with machine
learning improves ex-ante forecasts of weekly U.S. regular retail gasoline
prices from West Texas Intermediate (WTI) crude oil prices.

## Models

- **Benchmarks:** no-change forecast, ARIMA(1,1,0), and the transfer function
- **Learners on raw lag windows:** LightGBM, NBEATSx, TimeXer
- **Combinations:**
  - C1: the TF sets the lag window and adds its output as an input
  - C2: a network forecasts future shocks from TF residuals
  - C3: a weighted average of TF and deep learning price forecasts
  - C4: LightGBM using the TF forecast as a feature

## Data

| File | Content | Source |
|---|---|---|
| `GASREGW.csv` | Weekly U.S. regular gasoline price (USD/gallon) | [FRED](https://fred.stlouisfed.org/series/GASREGW) |
| `DCOILWTICO.csv` | Daily WTI spot price (USD/barrel) | [FRED](https://fred.stlouisfed.org/series/DCOILWTICO) |

| Split | Period |
|---|---|
| Training | up to 26 December 2022 |
| Validation | 2 January 2023 to 30 December 2024 |
| Test | 6 January 2025 to 30 November 2026 |

Forecast horizons are 1, 4, and 8 weeks.

## Repository files

Keep all files in the same folder.

| File | Purpose |
|---|---|
| `FP_Kelompok6_TF_DeepLearning.ipynb` | The complete analysis |
| `GASREGW.csv`, `DCOILWTICO.csv` | Input data |
| `locked_results.npz` | Stored ML and deep learning forecasts |
| `README.md` | This guide |

## How to run

There is a single notebook. Run its cells from top to bottom.

### Option A: reproduce the reported results (default)

This uses the stored forecasts in `locked_results.npz`, so the
LightGBM, NBEATSx, and TimeXer models are not retrained.

1. Open the notebook in Google Colab or Jupyter.
2. Place the two CSV files and `locked_results.npz` beside the notebook. In
   Colab, the notebook asks you to upload any missing file.
3. Keep `RETRAIN = False` in the first code cell.
4. Select **Run all**.

For a local run, install the dependencies first:

```bash
pip install numpy pandas scipy statsmodels matplotlib openpyxl jinja2 jupyter
```

### Option B: retrain all models

1. Set `RETRAIN = True` in the first code cell.
2. Select **Run all**. The notebook installs `neuralforecast==3.4.1`,
   `lightgbm==4.7.0`, and a compatible version of `pandas`.
3. If it asks for a restart, restart the session and select **Run all** again.

Retraining runs on the CPU.

## Notebook sections

0. Task and pre-specified choices
1. Data, descriptive statistics, and stationarity tests
2. Transfer function identification and estimation
3. Asymmetry analysis
4. Ex-ante forecasting and model combinations
5. Hyperparameter tuning on the validation data
6. Test-period forecasting
7. Accuracy, statistical tests, and results around the 2026 conflict
8. Robustness checks
9. Answers to the research questions
10. Saving results and checking reproducibility

## Outputs

The notebook creates `results_group6/` and `results_group6.zip`, containing the
figures (PNG), `all_tables.xlsx`, `test_forecasts.csv`, and `weekly_data.csv`.
The `results_group6/` folder is replaced on every run.

## Authors

- Andra Eka Wijayanti (5003231012)
- Victoria Nicole Vanesa (5003231131)
- Azzahra Ayungga Sukma (5003231132)
- Azzahra Tabina Aramirta (5003231196)
- Nayara Deandra Nadine (5003231198)
- Dhea Ary Shofyan (5003231210)
