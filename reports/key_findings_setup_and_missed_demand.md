# Key Findings: Setup and Missed Demand

**Data**

* FreshRetailNet-50K (Dingdong-Inc, Hugging Face, CC BY 4.0): 50,000 store-product series, 898 stores, 18 cities, 865 perishable products  
* 90 training days \+ 7 evaluation days (Mar 28 to Jul 2, 2024), with hourly sales and hourly stock status  
* Sales are scaled quantities with no prices, so dollar results will need assumed prices and margins

**Data quality**

* Complete: every series has all 97 days, with no duplicates or missing values  
* Hourly sales add up exactly to daily sales, and stockout counts match the hourly flags  
* Selling hours are 6:00 to 22:00. Overnight “out of stock” flags are evening stockouts lasting until the morning restock  
* Discount \= 0 on 17,339 rows (0.36%, 253 products) with high sales. Treated as missing, with a `discount_missing` flag

**Stockout findings**

* 44% of product-days have an empty-shelf hour, but only 4% are empty all day and only 4.4% show zero sales. Daily data hides most stockouts (chart 5.1)  
* 76% of zero-sales days had a stockout  
* Median of 6 empty selling hours on stockout days (chart 5.2)  
* The share of products out of stock rises from about 6% in the morning to about 41% by 9pm, so afternoon and evening demand is lost most often (chart 5.3)  
* 15% of stockout days start with the shelf already empty at opening (chart 5.4)  
* Sales in the 2 hours before a stockout are **1.79x** normal for the same product and hour. A plain historical average would underestimate missed demand (chart 5.5)  
* Category stockout rates range from about 28% to 65%; most stores sit between 42% and 46% (chart 5.6)

**Demand drivers (in-stock days)**

* Deeper discounts raise sales: \+34% vs. the product’s average at more than 30% off (chart 5.7)  
* Activity days and holidays: about 13 to 14% higher sales (chart 5.7)  
* Warmer and rainier days show somewhat higher sales, but this is partly seasonal, since temperature rises from March to July (chart 5.8)

**Modeling setup**

* Frozen splits: train Mar 28 to Jun 11 (76 days), validation Jun 12 to Jun 25 (14 days), test Jun 26 to Jul 2 (7 days)  
* 2,000-product sample for heavy models, matching the full data on stockout rate (44.6% vs. 44.4%) and covering 28 of 32 categories  
* Shared files: `daily_model.parquet` (for modeling) and `sample_ids.csv`

**Missed demand (corrected demand v1)**

* **Method test:** we hid known in-stock hours on fully stocked days (2 to 6 hour blocks, starting at real stockout start times) and checked how well each method filled them back in.  
* **Results (error / bias):**  
  * Raw sales, assuming zero: 100% error, \-100% bias  
  * Historical average: 67.8% error, \+13.5% bias  
  * Day-adjusted average: 65.4% error, \+4.8% bias  
  * LightGBM: 62.2% error, \-0.2% bias  
  * LSTM (deep learning): 62.5% error, \-0.2% bias  
  * **Average of LightGBM \+ LSTM: 62.0% error, \-0.2% bias (chosen method)**  
* **LightGBM had to train on practice blocks** (hours hidden on other days) to beat the simple methods; trained on normal hours, it barely improved.  
* **The historical average overestimates on fully stocked days**, which are quieter than average. This is the mirror image of the 1.79x finding before stockouts.  
* **Stockouts hide about 21% of demand:** true demand is 20.7% higher than recorded sales across the 2,000 products.  
* **On stockout days, true demand is about 45% above recorded sales.**  
* **About 81% of missed demand happens on days that still show some sales**, so daily data would never flag it.  
* **These estimates are likely conservative:** the test used quieter, fully stocked days, while real stockouts happen on busy days. A semi-synthetic test confirmed this (Nov 24): when we created stockouts on data with known demand, the method recovered only about 60% of the hidden demand (25% above recorded sales on stockout days vs. a true 42%). Forecasts built on it still matched forecasts built on the true demand, so the correction is good enough for forecasting even though the headline numbers are low. A second, simpler method (scaling stockout-day sales up by the share of the day that was in stock) gives 42% above recorded sales on test-week stockout days vs. 37% for v1, so the headlines do not depend on one method.  
* **Files for the team:** `daily_demand_v1.parquet` and `hourly_demand_v1.parquet` in `processed/`.
