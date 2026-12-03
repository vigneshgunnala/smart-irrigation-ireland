# Model results - next-day net irrigation requirement (mm)

Test period: 2022-01-01 to 2024-12-30 (7,665 county-days)

|                       |   MAE |   RMSE |    R2 |
|:----------------------|------:|-------:|------:|
| Ridge                 | 0.733 |  0.98  | 0.437 |
| Baseline: persistence | 0.737 |  1.193 | 0.166 |
| RandomForest          | 0.749 |  0.988 | 0.428 |
| XGBoost               | 0.759 |  1.015 | 0.396 |
| Baseline: climatology | 0.833 |  1.099 | 0.293 |

Best model: **Ridge** - 0.5% lower MAE than a persistence baseline.

## Irrigate / skip decision (threshold 1.0 mm)

- precision: 0.636
- recall: 0.795
- F1: 0.706
- correct skips: 3,681
- water correctly not applied: 642 mm across the test period

## LSTM (14-day sequences, same test period)

MAE 0.868 | RMSE 1.179 | R2 0.192 (7,567 test sequences)
