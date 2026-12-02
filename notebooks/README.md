# Notebooks

Run in Google Colab after the setup cell (mount Drive, clone this repo). Each notebook reads the shared files in `Stockout Project Data/processed/` and scores with `src/metrics.py`.

| Order | Notebook | Stream | Owner | What it does | Main outputs |
|---|---|---|---|---|---|
| 0 | `stream1_setup_eda.ipynb` | Setup | Melisa | Data checks, stockout exploration, modeling table, 2,000-product sample, frozen splits | `daily_model.parquet`, `sample_ids.csv`, EDA charts |
| 1 | `missed_demand.ipynb` | Missed demand | Melisa | Masking test and LightGBM + BiLSTM filler for empty-shelf hours | `daily_demand_v1.parquet`, `hourly_demand_v1.parquet` |
| 2 | `stream1_daily_vs_hourly.ipynb` | 1 | Hemanth | How much missed demand a daily view misses; gap-filling comparison (LSTM, transformer, dilated CNN; MAE, MSE, Poisson) | `results/findings/stream1_daily_vs_hourly_findings.md` |
| 3 | `stream2_forecasting.ipynb` | 2 | John | Seasonal naive and LightGBM, raw vs. corrected | `forecasts_stream2_v1.parquet` |
| 4 | `stream2_tft.ipynb` | 2 | John | Temporal Fusion Transformer, raw vs. corrected | `forecasts_stream2_tft_v1.parquet` |
| 5 | `stream3_second_retailer.ipynb` | 3 | Yash | Rohlik second retailer: censored vs. availability-adjusted sales | `results_stream3_*.csv`, `forecasts_stream3_v1.parquet` |
| 6 | `stream4_foundation_models.ipynb` | 4 | Melisa | Chronos-2, TimesFM-3, LoRA, censored GRU, 5-week backtest, fair scores and bounds, semi-synthetic test, Rohlik | `results_stream4_*.csv`, `forecasts_stream4_*.parquet` |
| 7 | `stream5_ordering_simulation.ipynb` | 5 | Danny | Ordering simulation: lost sales, spoilage and total cost | `results_stream5_*.csv` |

Run 0 and 1 first; streams 1 to 5 depend on their files. Stream 5 also reads Stream 2 and Stream 4 forecasts.
