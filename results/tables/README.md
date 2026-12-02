# Result tables

| Files | Stream | Contents |
|---|---|---|
| `results_stream3_*.csv` | 3 | Rohlik raw vs. corrected WAPE and bias, by stockout group and warehouse |
| `results_stream4_test_week_v1.csv` | 4 | Test-week WAPE (in-stock days) for Chronos-2, TimesFM-3, LoRA and GRU variants |
| `results_stream4_test_week_fair_v1.csv` | 4 | Test week rescored on every day, incl. TFT and LightGBM |
| `results_stream4_backtest_5week_v1.csv` | 4 | 5-week averages: observed-hours WAPE, bias, lower and upper bounds, sign test |
| `results_stream4_quiet_weeks_v1.csv` | 4 | How much quieter full-shelf days are, per week |
| `results_stream4_semisynthetic_v1.csv` | 4 | Simulated stockouts with known demand: true error vs. each score |
| `results_stream4_censored_network_v1.csv` | 4 | Censored-loss GRU on 2,000 and 50,000 products |
| `results_stream4_rohlik_v1.csv` | 4 | Chronos-2 added to the Rohlik comparison |
| `results_stream5_*.csv` | 5 | Ordering costs by model, week, percentile, margin and truth version |

WAPE: lower is better. Bias: negative means forecasts are too low.
