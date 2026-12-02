# **Stockout-Aware Forecasting: Project Plan** 

## **Goal and design choices**

We measure how much demand stockouts hide in grocery sales, whether correcting for it improves forecasts, and what it costs in lost sales and waste. We also test whether open-source time series foundation models (TimesFM-3, Chronos-2) are useful for this problem.

**Research question:** Does accounting for unmet demand during stockouts improve forecasting performance compared with training models on recorded sales alone?

| Design choice | What we chose | Why |
| :---- | :---- | :---- |
| Forecast target | Daily totals, 7-day horizon | Stores order daily; matches the 7-day test set. Hourly data is used for missed demand |
| Model comparison sample | 2,000 products, stratified by category and stockout rate | Stable results while keeping heavy models fast |
| Missed demand method | Average of LightGBM and LSTM | Lowest error (62%), no bias |
| Compute | Colab Pro | Covers TFT training and fine-tuning |
| Second retailer | Other retailer data (maybe Rohlik) | Tests whether the approach generalizes; needs stockout labels and prices |

## **Progress so far**

The groundwork and the first version of corrected demand are done, so every remaining stream can start now. Everything is in the shared GitHub repo and the Final Project Drive folder; the README explains how to load it.

| Work | Output | Key result |
| :---- | :---- | :---- |
| Shared setup | GitHub repo, data loader (src/load\_data.py), shared metrics (src/metrics.py), README | Anyone can load the data and score a model in two lines |
| Data checks | Cleaned daily table | Data is complete and consistent; selling hours are 6:00 to 22:00; discount \= 0 treated as missing |
| Stockout exploration | 8 charts in figures/ | 44% of product-days have an empty-shelf hour but only 4.4% show zero sales; sales run 1.79x normal just before a stockout |
| Modeling table, sample and splits | daily\_model.parquet, sample\_ids.csv | Splits frozen (train to Jun 11, validation Jun 12 to 25, test Jun 26 to Jul 2); 2,000-product sample matches the full data |
| Missed demand v1 | daily\_demand\_v1.parquet, hourly\_demand\_v1.parquet, notebooks/missed\_demand.ipynb | LightGBM \+ LSTM average fills hidden hours best (62% error, no bias). Stockouts hide about 21% of demand; on stockout days true demand is about 45% above recorded sales; 81% of missed demand is on days that still show sales |
| Stream 2 forecasting (done) | forecasts\_stream2\_v1.parquet, stream2\_forecasting.ipynb, stream2\_tft.ipynb | Correction makes LightGBM and TFT about 10% more accurate (LightGBM 0.389 to 0.350 test WAPE), in all 2,000 re-draws; gain largest for high-stockout products |
| Stream 4 foundation models (done, write-up left) | forecasts\_stream4\_v1.parquet, stream4\_foundation\_models.ipynb | Zero-shot Chronos-2 beats every stream 2 model (0.332 raw, 0.316 corrected); correction helps it in 100% of 2,000 re-draws; 5-week backtest with fair scoring (every day, not only in-stock days): correction beats raw in all 5 weeks for all four models (Chronos-2 0.369 to 0.339, LightGBM 0.395 to 0.356 observed-hours WAPE); raw-trained models under-forecast real demand by 12 to 22%; a censored network trained on raw sales recovers most of the gain but does not beat correction, even with all 50,000 products; a semi-synthetic test with known true demand shows in-stock-only scoring picks the wrong winner while our fair scores pick the right one, and on real data correction wins all 5 weeks under both a lower and an upper error bound (sign test p \= 0.031) |
| Stream 1 daily vs. hourly (done) | stream1\_daily\_vs\_hourly.ipynb | Daily zero-sales detection misses 80.9% of missed demand because those days still show sales; the day-adjusted baseline changes this by 0.1 points. Gap-filling comparison: MAE loss makes the networks predict near zero, so the filler is chosen by bias and gap-total error (dilated 1-D CNN with Poisson loss, gap-total WAPE 53.7%, bias \-10%). Missed demand v1 stays the shared file |
| Stream 3 second retailer (done) | forecasts\_stream3\_v1.parquet, stream3\_second\_retailer.ipynb | On Rohlik, with censored sales built as adjusted sales x availability, correction improves test WAPE for seasonal naive (0.282 to 0.272) and LightGBM (0.288 to 0.281), most for high-stockout products. Chronos-2 (stream 4\) beats both on the same products and weeks (0.232 raw to 0.222 corrected), and correction wins 3 of 3 weeks for all three models. Uses Rohlik's own adjusted sales, not our missed demand method |
| Stream 5 ordering simulation (done) | stream5\_ordering\_simulation.ipynb, results\_stream5\_v1.csv | Ordering at the 0.30 quantile from corrected forecasts cuts total cost by about 14% for Chronos-2 and LightGBM (5 of 5 weeks, p \= 0.031), and Chronos-2 corrected is the cheapest setup every week. At a 30% margin the gain ranges from \-1 to \-5% if stockouts hid no demand at all to \+4 to 6% under the upper demand estimate. Ordering at the median instead makes corrected forecasts look worse, so the order quantile matters |

## **How the work flows**


## **Workstreams**

### **Stream 1: Daily vs. hourly analysis and demand checks**

1. Daily view: count a stockout only on zero-sales days and estimate its missed demand from the product's normal daily sales.  
2. Compare with the hourly corrected demand: share of missed demand the daily view misses, overall and by category and stockout level.  
3. One example product-day chart: actual sales, empty hours and the filled-in estimate.  
4. Sensitivity check: how much the headline numbers change if missed demand uses the day-adjusted average instead of LightGBM \+ LSTM.

5. Gap-filling comparison from stream 4's experiments: LSTM vs. transformer vs. dilated 1-D CNN, with last week's same-hour sales as context, as a sensitivity check on missed demand v1.

**Waits on:** nothing. **Hands off:** the headline "daily data misses X% of missed demand" and charts.

### **Stream 2: Forecasting models**

1. Build daily features from daily\_model.parquet (recent sales, day of week, discount, flags, weather).  
2. Train seasonal naive, LightGBM and TFT on **raw sales**; score on the validation set.  
3. Retrain the same models on **corrected demand** (daily\_demand\_v1.parquet).  
4. Compare raw vs. corrected on the test week: accuracy on in-stock days and bias, broken down by stockout level and category.  
5. Output forecast ranges (quantiles) for the simulator.

**Waits on:** nothing. **Hands off:** baseline scores to stream 4; forecasts to stream 5; forecasting code to stream 3\.

### **Stream 3: Second retailer**

1. Pick the dataset: other retailer data with stockout labels and prices (maybe Rohlik, a European online grocer with daily availability and real prices). Check its usage rules.  
2. Explore stockouts: how often products are partly or fully unavailable; compare with FreshRetailNet.  
3. Correct sales for partial availability (start simple: sales divided by the share of the day available, capped).  
4. Forecast raw vs. corrected sales with the same setup as stream 2 (reusing its code), so both retailers are compared on equal terms, and check whether correcting removes under-forecasting.  
5. Prepare clean files for streams 4 and 5: longer history for the foundation models and real prices for the simulator.

**Waits on:** stream 2's forecasting code for step 4 (steps 1 to 3 can start now). **Hands off:** the second dataset and its results to streams 4 and 5\. If results are unclear, it becomes one paragraph in the limitations.

### **Stream 4: Foundation models**

1. Rolling backtest: repeat the forecasts for four earlier weeks (May 15 to Jun 11\) plus the official test week, each 7 days ahead with data up to its own cutoff; report the average, the spread and how often correction wins. Stream 4 runs stream 2's LightGBM code for these weeks, so stream 2 needs no rework. First result: on in-stock scoring, correction beats raw for Chronos-2 in only 3 of 5 weeks (average 0.352 vs. 0.356).  
2. Fair evaluation: in-stock days run 15 to 17% below each product's average in four of five weeks, so in-stock scoring is biased against correction. Add two scores that use every day: observed-hours error (each day's in-stock hours, including the busy hours before a stockout) and censored-aware error (on stockout days, only forecasts below recorded sales count as errors). Rescore every model with them. Done: on both scores, correction wins 5 of 5 weeks for Chronos-2, LightGBM, GRU and seasonal naive, and Chronos-2 on corrected demand is the best model every week. Proven on Nov 24: in a semi-synthetic test with known true demand, in-stock scoring says raw wins in 5 of 5 weeks while the true error and both error bounds say correction wins 5 of 5\. On real data every score now has a range (lower and upper bound), and correction wins on both for all four models (p \= 0.031). John's TFT, rescored on the test week: 0.406 raw to 0.368 corrected.  
3. Hand Stream 5 the Chronos-2 and LightGBM forecasts (with ranges) for all 5 backtest weeks. Done: forecasts\_stream4\_backtest\_v1.parquet. Finer quantiles (0.05 to 0.95) for ordering at the 0.30 quantile: forecasts\_stream4\_quantiles\_v1.parquet, used by Stream 5\.  
4. Censored network on all 50,000 products (scored on the same 2,000). Done: 25 times more data helps the censored network slightly (observed-hours 0.391 to 0.385) but it still trails the corrected network (0.371), corrected LightGBM (0.356) and Chronos-2 (0.339); more raw-sales data makes the plain network worse (0.414 to 0.444).  
5. Censored fine-tuning of Chronos-2: dropped. Three experiments agree that end-to-end learning recovers most but not all of correction's benefit.  
6. Rerun the best setup on the second retailer's longer history if stream 3 delivers data. Done (Nov 25): on Rohlik, with Stream 3's products, weeks and truth, Chronos-2 beats seasonal naive and LightGBM (test WAPE 0.222 corrected vs. 0.272 for the best Stream 3 model), and correction helps all three models in 3 of 3 weeks.  
7. Write the verdict: report section, slides, and the list of pretrained models and libraries used.

**Done (Nov 15 to 19):** zero-shot Chronos-2 and TimesFM-3 on raw and corrected history, covariates, stockout groups, stability check, LoRA fine-tuning and a censored end-to-end network; results are in the Stream 4 Key Findings doc. **Dropped:** weighted ensemble and more LoRA tuning (gains within noise), cross-learning and covariates; the gap-filling test moves to stream 1\.

**Waits on:** stream 3's data for step 5 only. **Hands off:** forecasts and forecast ranges for every backtest week to stream 5; the verdict.

### **Stream 5: Ordering simulation**

1. Cost assumptions: each sales unit valued at \$1 with a 30% margin (tested at 20% and 40%); unsold perishables spoil the next day at their \$0.70 cost.  
2. Build the simulator: each day, order the forecast quantile that balances lost margin against spoilage (at a 30% margin and \$0.70 spoilage this is the 0.30 quantile, 0.30 / (0.30 \+ 0.70), not the median; Stream 4 supplies finer quantiles); true demand comes from daily\_demand\_v1.parquet. Test it on seasonal naive forecasts first.  
3. Run every model's raw and corrected forecasts through it.  
4. Report lost sales, waste and total cost, and the dollar gain from correcting for stockouts. Run it with three versions of true demand: recorded sales (lower bound), corrected demand, and sales scaled up by the in-stock share of the day (upper bound), because using corrected demand alone automatically favors corrected forecasts. Use the Chronos-2 forecast ranges (80% coverage vs. 70% for LightGBM).  
5. If stream 3 delivers, rerun with the second retailer's real prices.

6. Run the simulator for each of stream 4's backtest weeks, so the dollar gain comes with a range, and include the Chronos-2 and censored-network forecast ranges.

**Waits on:** forecasts from streams 2 and 4 for step 3\. **Hands off:** the dollar results.

## **Report and slides**

| Stream | Report sections | Slides |
| :---- | :---- | :---- |
| 1\. Daily vs. hourly | Data and stockout exploration; missed demand method and results; daily vs. hourly | Data, the under-ordering loop, missed demand |
| 2\. Forecasting | Forecasting methods and raw vs. corrected results | Forecast results |
| 3\. Second retailer | Introduction and business problem; second retailer results; limitations | Problem and why it matters; does it generalize |
| 4\. Foundation models | Foundation model tests, censored network and verdict; list of pretrained models and outside code used (required by the course policy) | Are foundation models useful here |
| 5\. Simulation | Business impact in dollars; conclusion and recommendations | The dollar figure and takeaways |

## 

## **Evaluation and metrics**

Every model is scored with the same shared metric functions, on the same series and splits.

| What we measure | Metric | Stream |
| :---- | :---- | :---- |
| Recovery accuracy | Error on hidden in-stock hours (MAE, WAPE) | Done; sensitivity check in 1 |
| Forecast accuracy | WAPE and MAE on the test week and 4 earlier backtest weeks | 2, 3 and 4 |
| Forecast bias | Average over- or under-forecast; negative means under-forecasting | 2, 3 and 4 |
| Forecast ranges | Quantile (pinball) loss, for models that output ranges | 2 and 4, feeds 5 |
| Hidden demand | Share of lost demand the daily view misses | 1 |
| Business cost | Lost sales, waste and total cost in dollars, under assumed prices and margins | 5 |

**Evaluation principles:**

* Train, validation and test sets are split by date, and no model sees future data.  
* Forecast accuracy is scored on in-stock periods, since true demand is unknown while shelves are empty. Caveat found in the backtest: fully in-stock days are 15 to 17% quieter than average in four of five weeks, which biases this score against correction, so stream 4 adds observed-hours and censored-aware scores that use every day. A semi-synthetic test with known true demand confirmed this: in-stock scoring picked the wrong winner in 5 of 5 weeks.  
* Corrected demand is treated as an estimate, not as the truth.  
* Results show how they vary across products, not only the average.

## **Setup and conventions**

| Item | Plan |
| :---- | :---- |
| Code | One shared GitHub repo; one branch per stream, merged weekly |
| Compute | Google Colab Pro (confirmed). The free tier is enough for EDA, LightGBM and zero-shot foundation models; Pro covers TFT and fine-tuning |
| Data | [FreshRetailNet-50K](https://huggingface.co/datasets/Dingdong-Inc/FreshRetailNet-50K) (115 MB, CC BY 4.0); load once into shared Parquet files |
| Memory tip | Load only the columns you need; loading the hourly arrays for all 4.5M rows at once crashed a 7 GB machine in our check |
| Models | [TimesFM-3](https://huggingface.co/google/timesfm-3.0-pytorch), [Chronos-2](https://huggingface.co/amazon/chronos-2), LightGBM, TFT, LSTM |
| Reuse disclosure | Keep a running list of every pretrained model and borrowed code (including the study's [baseline code](https://github.com/Dingdong-Inc/frn-50k-baseline)) for the report |
