# Stream 4: Foundation Models and Fair Evaluation

Notebook: `notebooks/stream4_foundation_models.ipynb` · Tables: `results/tables/results_stream4_*.csv`

## Question

Are pretrained time series foundation models (Chronos-2, TimesFM-3) useful for stockout-aware forecasting, and does demand correction still help them?

## Setup

- 2,000-product sample, daily totals, every day forecast exactly 7 days ahead.
- Each model run on raw recorded sales and on corrected demand (`daily_demand_v1`).
- Rolling backtest: four earlier weeks (May 15 to Jun 11) plus the official test week (Jun 26 to Jul 2). Trained models are retrained per week with data up to each cutoff.

## Findings

1. **Zero-shot Chronos-2 beats every trained model.** Test week (in-stock scoring): Chronos-2 0.332 raw / 0.316 corrected, TimesFM-3 0.331 / 0.317 (a tie; forecasts correlate at 0.992), TFT 0.377 / 0.344, LightGBM 0.389 / 0.350. Chronos-2's pretraining data contains no retail datasets.
2. **In-stock-only scoring is biased against correction.** Stockout-free days are 7 to 9% quieter than the rest of their week in every week, so scoring only those days rewards under-forecasting. The test week hid this because its demand ran 13% above the prior four weeks (`results_stream4_quiet_weeks_v1.csv`).
3. **Fair scores.** Observed-hours WAPE (each day's in-stock hours, split by the product's hourly profile) plus a lower bound (on stockout days only forecasts below sales count) and an upper bound (stockout-day sales scaled up by the in-stock share of the day).
4. **Correction wins 5 of 5 weeks for all four backtested models on both bounds** (sign test p = 0.031 each). Chronos-2 corrected is best every week: observed-hours 0.369 to 0.339, lower 0.303 to 0.262, upper 0.411 to 0.383; bias -16% to -3% (`results_stream4_backtest_5week_v1.csv`).
5. **Semi-synthetic test confirms the scoring finding.** With corrected demand as a known truth and simulated stockouts (about 41% of days), the true error picks correction 5 of 5 weeks, in-stock scoring picks raw 5 of 5 weeks, and both bounds pick correction 5 of 5. The v1 filler recovers about 60% of hidden demand, yet corrected forecasts match the perfect-correction forecasts (0.308 vs. 0.308) (`results_stream4_semisynthetic_v1.csv`).
6. **Explicit correction beats learning around stockouts.** A GRU with a censored loss recovers about three quarters of the gain (0.391; 0.385 with all 50,000 products) but trails the corrected GRU (0.371). More raw-sales data makes a plain GRU worse (0.414 to 0.444) (`results_stream4_censored_network_v1.csv`).
7. **TFT on fair scores (test week only):** 0.406 raw to 0.368 corrected observed-hours; corrected Chronos-2 0.328 (`results_stream4_test_week_fair_v1.csv`).
8. **Second retailer (Rohlik):** with Stream 3's products, weeks and truth, Chronos-2 corrected 0.222 vs. 0.272 for the best Stream 3 model, and correction helps all three models in 3 of 3 weeks (`results_stream4_rohlik_v1.csv`).
9. **Not worth it:** LoRA fine-tuning (0.316 to 0.314, beats zero-shot in 88% of resamples), covariates, cross-learning and ensembles (all within noise).
10. **Forecast ranges for Stream 5:** Chronos-2 corrected 10th to 90th percentile coverage 80% (LightGBM 70%); finer quantiles (q05 to q95) saved as `forecasts_stream4_quantiles_v1.parquet`.

## Limitations

- The missed-demand filler was trained once on all training days, so the earliest backtest weeks use a filler that saw slightly later data (affects filled hours only).
- TFT was not backtested over five weeks.
- TimesFM-3's pretraining data is not published, so overlap cannot be ruled out (Chronos-2 is the final model).
