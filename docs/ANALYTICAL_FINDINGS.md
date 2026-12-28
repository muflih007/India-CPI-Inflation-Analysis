# Analytical Findings — India CPI Inflation Analysis

This document records the outputs and interpretation of the five problem statements in the supplied Excel workbook and stakeholder presentation. Values are presented as calculated in the workbook unless a validation calculation is explicitly labelled.

## 1. Category composition — May 2023

### Method used

The workbook maps 27 CPI columns into 10 broader buckets. Four aggregate/subtotal fields are excluded (Food and Beverages, Clothing and Footwear, Miscellaneous and General Index) to avoid double counting. The model uses 23 granular included series. Each included item index enters the item-level model with equal treatment; bucket share is calculated as the sum of the included item index values in that bucket divided by the sum across all included items.

### Results

| Broader bucket | Included granular items | Rural + Urban index sum | Share of total included index sum |
|---|---:|---:|---:|
| Food & Beverages | 12 | 2,127.8 | 51.73% |
| Apparel & Footwear | 2 | 367.0 | 8.92% |
| Recreation & Personal Care | 2 | 356.4 | 8.66% |
| Pan, Tobacco & Intoxicants | 1 | 201.0 | 4.89% |
| Healthcare | 1 | 185.7 | 4.51% |
| Energy (Fuel & Light) | 1 | 182.8 | 4.44% |
| Education | 1 | 177.1 | 4.31% |
| Housing | 1 | 175.6 | 4.27% |
| Household Goods & Services | 1 | 175.2 | 4.26% |
| Transport & Communication | 1 | 164.8 | 4.01% |
| **Total** | **23** | **4,113.4** | **100.00%** |

### Interpretation

Food & Beverages is the largest modelled bucket because it combines 12 granular items. The percentage is an artefact of this custom aggregation and the item count; it is not a CPI expenditure weight, official category weight or official contribution to the headline inflation rate.

## 2. Annual-average headline CPI change

### Method used

For each calendar year, the workbook calculates the average of the monthly Rural + Urban General Index. It then calculates the percentage change from the previous calendar year's average:

`(Current-year average index / Previous-year average index - 1) × 100`

### Results

| Year | Months | Annual-average General Index | Previous-year average | Change |
|---|---:|---:|---:|---:|
| 2017 | 12 | 133.50 | 129.20 (2016) | 3.33% |
| 2018 | 12 | 138.78 | 133.50 | 3.95% |
| 2019 | 12 | 143.93 | 138.78 | 3.72% |
| 2020 | 12 | 152.85 | 143.93 | 6.19% |
| 2021 | 12 | 161.46 | 152.85 | 5.63% |
| 2022 | 12 | 172.15 | 161.46 | 6.62% |
| 2023 YTD | 5 | 177.62 | 172.15 (full-year 2022) | 3.18%* |

`*` The 3.18% result is what the original workbook displays. It compares a five-month average with a twelve-month average and should not be presented as a comparable YoY rate.

### Like-for-like validation calculation for 2023

Using the same Rural + Urban General Index series and comparing January–May 2023 with January–May 2022 gives:

- January–May 2022 average: 168.26
- January–May 2023 average: 177.62
- Like-for-like change: **5.56%**

The equivalent checks are Rural **5.60%** and Urban **5.51%**. This calculation is an additional validation, not the result originally charted in the workbook.

### Interpretation

The highest annual-average change within the complete calendar years analysed occurred in 2022 (6.62%). The 2020 result was 6.19%, followed by 5.63% in 2021. The pattern identifies periods of acceleration but does not by itself prove the causes assigned in the workbook's narrative context.

## 3. Food-price movements — 12 months ending May 2023

### Modelled Food & Beverages bucket

| Measure | Value |
|---|---:|
| May 2022 bucket index | 172.13 |
| May 2023 bucket index | 177.32 |
| Absolute change | +5.18 index points |
| Percentage change | +3.01% |
| Highest month-on-month change | June 2022: +1.04% |
| Lowest month-on-month change | February 2023: −0.66% |

The plotted series is the custom Food & Beverages bucket index, calculated as the mean of 12 granular food-related series in the cleaned model. It is not the official CFPI series.

### Individual food-category index changes

| Food category | May 2022 index | May 2023 index | Point change | 12-month change |
|---|---:|---:|---:|---:|
| Spices | 184.9 | 218.0 | +33.1 | +17.90% |
| Cereals and products | 154.1 | 173.7 | +19.6 | +12.72% |
| Milk and products | 164.9 | 179.5 | +14.6 | +8.85% |
| Prepared meals, snacks, sweets etc. | 182.5 | 194.2 | +11.7 | +6.41% |
| Pulses and products | 164.7 | 175.6 | +10.9 | +6.62% |
| Egg | 162.4 | 173.2 | +10.8 | +6.65% |
| Non-alcoholic beverages | 167.1 | 173.4 | +6.3 | +3.77% |
| Sugar and Confectionery | 119.7 | 122.7 | +3.0 | +2.51% |
| Fruits | 171.0 | 172.2 | +1.2 | +0.70% |
| Meat and fish | 217.0 | 214.3 | −2.7 | −1.24% |
| Vegetables | 174.9 | 161.0 | −13.9 | −7.95% |
| Oils and fats | 202.4 | 170.0 | −32.4 | −16.01% |

### Interpretation

Spices and cereals recorded the largest absolute increases in index points. Oils and fats recorded the largest decline, followed by vegetables. These are changes in index levels, not weighted contributions to the change in official food inflation.

## 4. COVID-period comparison

### Period design

- Pre-COVID: February 2019–February 2020 (13 monthly changes)
- Post-COVID Year 1: March 2020–February 2021 (12 monthly changes)
- Post-COVID full period: March 2020–December 2021 (22 monthly changes)

### Average monthly percentage change in index

| Series | Pre-COVID | Post-COVID Year 1 | Post-COVID through Dec 2021 |
|---|---:|---:|---:|
| Food & Beverages bucket | 0.67% | 0.57% | 0.62% |
| Healthcare bucket | 0.34% | 0.51% | 0.54% |
| Essential Services bucket | 0.32% | 0.39% | 0.48% |
| General Index | 0.51% | 0.41% | 0.50% |

### Interpretation

Healthcare and Essential Services had higher average monthly index changes in the post-COVID windows than in the pre-COVID window. Food's average monthly change was lower in post-COVID Year 1 and returned to approximately the pre-COVID level over the longer period. The General Index average was lower in post-COVID Year 1 and approached its pre-COVID average over the full post-onset window.

The workbook reports an approximately 3.48% Food bucket increase in April 2020. The April 2020 records are flagged as partially imputed in the cleaned model, and May 2020 is flagged as imputed. Those months should not be treated as wholly observed movements.

## 5. Crude-oil / CPI correlation

### Method used

The workbook compares the monthly percentage change in the crude-oil price series with the monthly percentage change in CPI category index series. Pearson correlation is calculated using 28 paired observations from February 2021 to May 2023.

### Highest positive correlations

| Rank in workbook | CPI series | Pearson r |
|---:|---|---:|
| 1 | Meat and fish | +0.475 |
| 2 | Oils and fats | +0.391 |
| 3 | Non-alcoholic beverages | +0.164 |
| 4 | Footwear | +0.133 |
| 5 | Fuel and light | +0.118 |
| 6 | Pan, tobacco and intoxicants | +0.103 |
| 10 | General index | +0.066 |

### Interpretation

Meat and fish and Oils and fats show the largest positive correlations among the reported series. The General Index has a very weak positive correlation in this sample. Correlation does not identify a causal mechanism; weather, supply conditions, feed costs, policy, exchange rates, seasonality and other factors may also affect CPI category changes.

The workbook correlation table contains 25 ranked CPI series, while the presentation states that 24 were tested. Confirm the intended counting convention before publishing the count as a headline metric. The crude-oil benchmark and original provider are not recorded in the supplied assets.

## 6. Business recommendations

1. Monitor granular food-price indices rather than relying only on the broader food bucket.
2. Use flexible procurement, sourcing and promotion plans for food categories with large upward movements.
3. Build continuity plans for healthcare and essential-goods supply chains, while treating interpolated observations cautiously.
4. Review Rural and Urban series separately when evaluating geographical differences in price movements.
5. Use scenario analysis for fuel, freight, foreign-exchange and commodity exposure.
6. For a more rigorous CPI contribution study, replace the custom equal-item model with official expenditure weights and calculate weighted contributions.
7. For the crude-oil question, verify the oil-price series and extend the analysis with lagged variables, controls and statistical significance tests before making pass-through claims.
