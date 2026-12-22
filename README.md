# Electricity Demand Forecasting with a Heterogeneous Ensemble

Four-person UPF machine-learning project by Didac Bustamante, Nil Castaño, Taiki Causton and Joan Garcia Almenara.

We forecast Spain's hourly electricity demand from historical electricity and weather data covering 2015–2018. At each forecast origin, we use only load and weather observations available through the preceding hour.

[Main notebook](electricity_demand_forecasting.ipynb)

## Method

- Merge hourly electricity and historical weather observations, retaining the time-zone information and treating missing observations using past information.
- Construct load lags, shifted rolling statistics, calendar features, holidays, previous-day prices and lagged weather features.
- Use chronological 70/15/15 training, validation and test splits and time-series cross-validation for hyperparameter tuning.
- Compare last-hour, previous-day and previous-week naive baselines with regularised regression, KNN, linear SVR, Random Forest, Gradient Boosting, XGBoost, MLP and weighted ensembles.
- Select the forecasting strategy and ensemble weights using validation results. Refit the base models on the combined development period before evaluating the held-out test period.

## Results

| Model | Test RMSE (MWh) | Test MAE (MWh) | Test MAPE | Test R² |
|---|---:|---:|---:|---:|
| Optimised ensemble | **512.3** | **331.8** | **1.14%** | **0.9875** |
| Random Forest | 528.5 | 341.8 | 1.18% | 0.9867 |
| XGBoost | 534.2 | 354.7 | 1.22% | 0.9864 |
| Last-hour naive | 1,390.0 | 1,048.8 | 3.69% | 0.9080 |
| Previous-day naive | 3,623.9 | 2,532.5 | 8.75% | 0.3744 |

The validation-selected optimised ensemble attained the lowest reported test RMSE. The evaluation is rolling one-step-ahead, so realised load becomes available before the next forecast is made.

## Data and reproduction

The dataset files `energy_dataset.csv` and `weather_features.csv` are expected in `data/raw/`. See [the data instructions](data/README.md).

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
DEMAND_DATA_DIR=data/raw jupyter lab
```

Open `electricity_demand_forecasting.ipynb` and run the cells in order. The full model search may take time on a laptop.

## Limitations

- Weather observations from five cities approximate national weather conditions, and are lagged because genuine weather forecasts are unavailable.
- Later population weights are used to aggregate weather measurements.
- The test set covers one historical period, and performance may change under structural shifts.
- The analysis evaluates rolling one-hour-ahead forecasts.
