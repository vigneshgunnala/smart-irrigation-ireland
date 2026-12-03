# Sensor-free smart irrigation for Ireland

Forecasts tomorrow's net irrigation requirement (NIR) for seven Irish counties from freely available weather data. No soil sensors, no field hardware.

MSc Data Analytics thesis, Technological University of the Shannon (TUS), Limerick · Author: Vignesh Gunnala · Supervisor: Dr Eric McNamara

## The question

Irish farms are mostly rain-fed, so irrigation is a marginal decision until a dry spell lands on a crop's most sensitive growth stage. The practical question is not "how much water this season" but:

> Should I irrigate tomorrow, or wait for the rain?

## Data

Daily weather for **Cork, Dublin, Galway, Kerry, Limerick, Mayo and Waterford, 2010–2024** (5,479 days per county, 38,353 county-days, no gaps). It comes from the [Open-Meteo historical weather archive](https://open-meteo.com/en/docs/historical-weather-api), which is built on ECMWF ERA5 / ERA5-Land reanalysis. There is one grid point per county, at a Met Éireann synoptic station where one exists (Cork Airport, Dublin Airport, Athenry, Valentia, Belmullet) and at the city centre for Limerick and Waterford.

| Variable | Unit |
|---|---|
| Max, min and mean air temperature | °C |
| Precipitation | mm |
| Mean relative humidity | % |
| Mean wind speed | km/h |
| Shortwave radiation | MJ m⁻² |
| FAO-56 Penman-Monteith reference ET₀ | mm |

File: [`data/irish_weather_openmeteo_2010_2024.csv`](data/irish_weather_openmeteo_2010_2024.csv). Reanalysis is smoother than a single rain gauge, so local downpours are under-represented; see Limitations.

## Method

```
daily weather, 7 counties, 2010–2024
        │
FAO-56:  ET0 (Penman-Monteith) → ETc = ET0 × Kc → effective rainfall Pe
        │
label:  NIR = max(0, ETc − Pe)
        │
features known on day t: today's weather and agronomy, lags (1/2/3/7 d),
rolling sums and means (3/7/14/30 d), days since rain, seasonality
        │
target: NIR on day t+1        ← tomorrow's weather is never used
        │
Ridge · Random Forest · XGBoost · LSTM
chronological split: train 2010–2018 · validate 2019–2021 · test 2022–2024
```

## Results

Test period 2022–2024 (7,665 county-days), held out and evaluated once.

| Model | MAE (mm) | RMSE (mm) | R² |
|---|---|---|---|
| **Ridge regression** | **0.733** | **0.980** | **0.437** |
| Random Forest | 0.749 | 0.988 | 0.428 |
| XGBoost | 0.759 | 1.015 | 0.396 |
| LSTM (14-day sequences) | 0.868 | 1.179 | 0.192 |
| Baseline: persistence (tomorrow = today) | 0.737 | 1.193 | 0.166 |
| Baseline: day-of-year climatology | 0.833 | 1.099 | 0.293 |

**Irrigate / skip decision** at a 1 mm threshold (best model): precision 0.636, recall 0.795, **F1 0.706**, against 0.654 for persistence. That is 3,681 correct skip days and 642 mm of water correctly not applied over the test period.

What this shows:

- **The models beat both baselines on RMSE and R².** The best model cuts RMSE by 18% against persistence and 11% against climatology, and lifts R² from 0.17 to 0.44. On MAE it only ties persistence, because on most dry-weather days tomorrow really does look like today.
- **A linear model is enough.** Ridge matches or beats the tree models, and the LSTM underperforms without tuning. More complexity does not buy accuracy on this problem.
- **Tomorrow's rain is the hard part.** NIR depends on tomorrow's rainfall, which today's weather cannot fully predict. Adding a numerical weather forecast as an input is the obvious next step.

## What drives the prediction

SHAP on the Random Forest. The top drivers are evaporative demand over the past week (`et0_sum_7d`), today's irrigation requirement (`nir_mm`) and season (`doy_cos`). That matches the agronomy: dry, high-demand spells in summer persist.

![SHAP summary](outputs/figures/shap_summary.png)

![Predicted vs actual next-day NIR, Cork, 2022–2024](outputs/figures/pred_vs_actual_Cork.png)

## A correction worth recording

An earlier version predicted NIR for the same day while ETc and Pe were in the feature list. Since NIR = max(0, ETc − Pe), the model was handed the two numbers the answer is computed from, and it scored R² = 1.000. That is target leakage, not accuracy. Restating the task as a t+1 forecast removed it, and the current numbers are lower but genuine.

## Run it

Open [`smart_irrigation_v2_leakage_free.ipynb`](smart_irrigation_v2_leakage_free.ipynb) in Colab and choose **Runtime → Run all**. The dataset downloads itself from this repository. Outputs go to `results/` (metrics, summary, sample predictions) and `outputs/figures/`. The SHAP step takes several minutes on a CPU.

```
pip install -r requirements.txt
```

## Known limitations

- Reanalysis data, not station gauges: convective rain and local extremes are smoothed.
- Soil is a constant available-water term, not a running water balance. My follow-up study, [smd-heldout-validation](https://github.com/vigneshgunnala/smd-heldout-validation), models soil moisture deficit directly from Met Éireann station data.
- Monthly crop coefficients (Kc) approximate regional growth stages, not field-level ones.
- Effective rainfall uses a fixed 70% fraction rather than an intensity-aware method.
- Labels are agronomic estimates, not measured irrigation, so the system is validated against a model of reality.
- The LSTM is untuned and varies slightly between runs.

## Related

[smart-agri-rag](https://github.com/vigneshgunnala/smart-agri-rag) is a retrieval-augmented assistant that explains these recommendations in plain English, grounded in the same FAO-56 agronomy.

## Author

Vignesh Gunnala, Limerick, Ireland · [research site](https://vigneshgunnala.github.io/) · [LinkedIn](https://www.linkedin.com/in/vigneshgunnala/) · vigneshgunnala440@gmail.com

Weather data: Open-Meteo.com (CC BY 4.0), based on Copernicus Climate Change Service ERA5 / ERA5-Land reanalysis. Code: MIT licence.
