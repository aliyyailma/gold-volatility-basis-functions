# Forecasting gold market volatility with linear basis function models

> Individual project for BUSS6002 Data Science, University of Sydney, 2025.

## The problem

The CBOE Gold ETF Volatility Index (GVZ) measures how much short-term movement the market expects in gold prices. The project asks which family of basis functions best models GVZ over time. It then uses the best model to forecast October to December 2025.

## Approach

- **Models from scratch.** I built the design matrices for four basis function families in NumPy: piecewise constant, piecewise linear, radial (Gaussian) and Laplace. Each was then fitted by ordinary least squares.
- **Time-ordered split.** The data was split by time: training from June 2008 to June 2020, validation from July 2020 to December 2022, and test from January 2023 to September 2025.
- **Tuning.** A grid search over k = 1 to 30 basis functions picked the k with the lowest validation MSE. Each model was then refitted and scored once on the test set.

## Results

| Basis family | Optimal k | Test MSE |
| --- | --- | --- |
| **Laplace** | 1 | **11.94** |
| Radial | 2 | 32.64 |
| Piecewise constant | 1 | 36.39 |
| Piecewise linear | 15 | 15,912.08 |

- **Laplace won with the simplest model.** Its sharp peak and slow decay matched how volatility behaves.
- **Piecewise linear overfit badly.** It looked reasonable on validation (MSE 16.4), but its test error was more than 1,300 times higher than Laplace's.
- **The forecast is calm.** It predicts low, stable gold volatility for October to December 2025 (GVZ about 10.2 to 11.3).

![Test-set predictions by basis family](figures/test_predictions_by_family.png)

![GVZ history and forecast](figures/gvz_forecast.png)

## Repository contents

```
notebooks/gvz_basis_function_models.ipynb
report/gvz_report.pdf
figures/
```

## Data

GVZ daily closes, June 2008 to September 2025, from [FRED series GVZCLS](https://fred.stlouisfed.org/series/GVZCLS). To run the notebook, save the data as `GVZ.csv` next to it.

## Tools

Python, NumPy, pandas, scikit-learn, Matplotlib
