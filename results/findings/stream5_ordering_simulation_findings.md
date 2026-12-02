# Stream 5: Ordering Simulation Findings

Notebook: `notebooks/stream5_ordering_simulation.ipynb` · Tables: `results/tables/results_stream5_*.csv` · Charts: `figures/stream5_*.png`

## Question

What is correcting for hidden demand worth in dollars when forecasts are turned into daily orders?

## Setup

- 2,000 products, the same five test weeks as Stream 4's backtest.
- Assumed economics (the data has no prices): $1 per unit, 30% margin (also 20% and 40%), so a missed sale loses $0.30 and an unsold unit spoils overnight at its $0.70 cost.
- Newsvendor ordering: order the forecast quantile margin / (margin + cost), the 30th percentile at a 30% margin, using Chronos-2 quantiles (q05 to q95) and LightGBM quantile models. A point-forecast policy (order the median) is shown for comparison.
- True demand: corrected demand (`daily_demand_v1`), with two alternatives as bounds: recorded sales (assumes stockouts hid no demand) and sales scaled up for empty hours.

## Findings

| 5 weeks, 30% margin, newsvendor | Lost sales | Spoilage | Total cost | Fill rate |
|---|---|---|---|---|
| Chronos-2, raw | $10,242 | $1,993 | $12,236 | 58.7% |
| Chronos-2, corrected | $7,031 | $3,487 | $10,518 | 71.7% |
| LightGBM, raw | $11,091 | $1,758 | $12,849 | 55.3% |
| LightGBM, corrected | $7,682 | $3,394 | $11,076 | 69.0% |
| Seasonal naive, raw | $9,909 | $4,439 | $14,348 | 60.1% |
| Seasonal naive, corrected | $7,602 | $6,212 | $13,814 | 69.4% |

1. **Corrected forecasts cut total cost by about 14%** for Chronos-2 ($1,718 saved, 95% CI $1,412 to $2,061) and LightGBM ($1,773, CI $1,411 to $2,192), winning 5 of 5 weeks (p = 0.031). They spoil more but lose far fewer sales.
2. **Chronos-2 on corrected demand is the cheapest setup in every week.**
3. **The order level matters as much as the forecast.** Corrected forecasts are cheapest at the 30th percentile, as theory predicts; raw forecasts drift to the 40th and still cost about 11% more there. Ordering the median makes corrected forecasts look worse, because they over-order perishables.
4. **Sensitivity (Chronos-2, 30% margin):** -4.8% if stockouts hid no demand at all (a deliberate worst case), +14.0% with corrected demand, +4.2% with sales scaled up for empty hours. Under the main truth the gain stays at 12 to 15% across 20%, 30% and 40% margins.

## Limitations

- Prices and margins are assumed, the same for every product.
- Using corrected demand as the truth favors corrected forecasts, hence the alternative truths.
- Orders do not feed back into future stockouts (a single-period simulation per day).
