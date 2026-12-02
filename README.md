# Stockout-Aware Demand Forecasting for Grocery Retail

MIS 382N Advanced Machine Learning (UT Austin, Fall 2026) term project by Yash Shrivastava, John Young, Hemanth Katragadda, Danny Rashid and Melisa Bulut.

**Blog:** [bulut19.github.io/stockout-aware-forecasting](https://bulut19.github.io/stockout-aware-forecasting/) · **Data:** [FreshRetailNet-50K](https://huggingface.co/datasets/Dingdong-Inc/FreshRetailNet-50K) (Dingdong-Inc, CC BY 4.0) and the [Rohlik Sales Forecasting Challenge V2](https://www.kaggle.com/competitions/rohlik-sales-forecasting-challenge-v2)

When a shelf runs empty, recorded sales stop counting demand. We estimate the demand stockouts hide, retrain forecasts on corrected demand, check how forecasts should be scored when demand is hidden, and measure the value in an ordering simulation.

## Key results

- True demand is about **21% above recorded sales**, and **81%** of missed demand falls on days that still show sales.
- Correcting demand improves **every model in all 5 test weeks** (sign test p = 0.031), and cuts under-forecasting from 12 to 22% to a few percent.
- Scoring only stockout-free days is **biased against correction**; a semi-synthetic test with known demand confirms it, and our every-day scores with lower and upper bounds pick the right forecast.
- **Zero-shot Chronos-2 on corrected demand** is the best setup: 14% better than LightGBM on raw sales, 8% better than TFT (the benchmark paper's best model) in the same setup.
- Ordering the 30th percentile of corrected forecasts cuts **lost sales plus spoilage by about 14%**.
- The direction holds at a second retailer (Rohlik).

## Repository layout

| Folder | Contents |
|---|---|
| `notebooks/` | One notebook per stream, in run order (see `notebooks/README.md`) |
| `src/` | Shared data loader (`load_data.py`) and metrics (`metrics.py`) |
| `results/tables/` | Result tables (CSV) for streams 3, 4 and 5 |
| `results/findings/` | Written findings for streams 1, 3, 4 and 5 |
| `figures/` | Charts from every stream |
| `presentation/` | Final slides and the charts made for them |
| `reports/` | Project plan and setup / missed-demand findings |
| `docs/` | The blog website (GitHub Pages); see `docs/EDITING.md` |

## Streams

| Stream | Owner | Question | Notebook |
|---|---|---|---|
| Setup + missed demand | Melisa | How much demand do stockouts hide? | `stream1_setup_eda.ipynb`, `missed_demand.ipynb` |
| 1. Daily vs. hourly | Hemanth | How much does a daily view miss? Which gap-filler and loss? | `stream1_daily_vs_hourly.ipynb` |
| 2. Forecasting | John | Does correction help trained models (naive, LightGBM, TFT)? | `stream2_forecasting.ipynb`, `stream2_tft.ipynb` |
| 3. Second retailer | Yash | Does it hold on Rohlik? | `stream3_second_retailer.ipynb` |
| 4. Foundation models | Melisa | Do pretrained models help, and how should forecasts be scored? | `stream4_foundation_models.ipynb` |
| 5. Ordering simulation | Danny | What is it worth in dollars? | `stream5_ordering_simulation.ipynb` |

## Reused code and pretrained models

Chronos-2 (`amazon/chronos-2`, `chronos-forecasting`), TimesFM-3 (`google/timesfm-3.0-pytorch`, `timesfm`), TFT (`pytorch-forecasting`), LightGBM and PyTorch. Everything else (pipeline, missed-demand filler, backtest, fair scoring, semi-synthetic test, censored loss, simulation) was written by the team, with AI coding assistance as described on the blog's References tab.

## Getting started (each person, once)
1. Create a GitHub fine-grained token for this repo (Contents: read and write).
2. In Colab, add it as a secret named `GITHUB_TOKEN` (key icon) and turn on Notebook access.
3. Add a shortcut to the shared **Final Project** folder directly in your My Drive.
4. Start every notebook with the setup cell (mount Drive, clone or pull this repo), then:
   ```python
   from src.load_data import DRIVE_DIR, load_daily, load_hourly
   ```

## Data files (in `Stockout Project Data/processed/`)
| File | What it is |
|---|---|
| `daily_model.parquet` | One row per product per day (4.85M rows). **Use this for modeling.** |
| `sample_ids.csv` | The 2,000 products used for heavy models |
| `daily_demand_v1.parquet` | Corrected daily demand for the 2,000-product sample: `sales`, estimated `demand`, `lost_demand`, `oos_hours`, `set`. **Use this for forecasting on corrected demand and for the simulator.** |
| `hourly_demand_v1.parquet` | Same, by hour (selling hours 6:00 to 22:00): `sales`, `out_of_stock`, `demand_est`, `demand`, `lost_demand` |
| `daily.parquet` | Cleaned daily table without the modeling columns |

Hourly data: `load_hourly(series_ids)`. Load only the products you need (all 50,000 is about 116M rows).

## Key columns
- `series_id`: store + product. `sale_amount`: daily sales (scaled units, no prices).
- `stock_hour6_22_cnt`: empty-shelf hours between 6:00 and 22:00. `any_stockout`: at least one empty hour. `zero_sales_day`: zero sales (what a daily system sees).
- `discount`: 1.0 = no discount, 0.9 = 10% off. Missing when `discount_missing` = 1.
- `set`: train / valid / test. `in_sample`: 1 if in the 2,000-product sample.

## Frozen splits
| Set | Dates (2024) | Days |
|---|---|---|
| Train | Mar 28 to Jun 11 | 76 |
| Validation | Jun 12 to Jun 25 | 14 |
| Test | Jun 26 to Jul 2 | 7 |
Never train on validation or test dates.

## Rules and notes
- **Selling hours are 6:00 to 22:00.** Overnight out-of-stock flags are evening stockouts lasting until the morning restock.
- **Score with `src/metrics.py`** (WAPE, MAE, bias, pinball, recovery error) so results are comparable.
- **Only edit your own notebooks.** Ask before changing files in `src/`.
- Sales in the 2 hours before a stockout run **1.79x** normal, so a plain historical average underestimates missed demand (relevant for Stream 2).
- List any pretrained model or borrowed code you use, for the report's disclosure section.
- **Corrected demand v1:** empty-shelf hours are filled with the average of a LightGBM and an LSTM model (62% error, no bias on the masking test). True demand is about 21% above recorded sales; on stockout days, true demand is about 45% above recorded sales. Details in `notebooks/missed_demand.ipynb`.
