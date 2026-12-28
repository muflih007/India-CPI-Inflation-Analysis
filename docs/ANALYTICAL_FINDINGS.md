# What the CPI analysis shows

This note brings together the results from the five questions in the Excel workbook. I have kept the calculations descriptive and included caveats where the data or method limits what can be concluded.

## 1. How the May 2023 category shares were calculated

The model groups 23 granular CPI index series into 10 broader categories. Four aggregate or subtotal fields — `Food and beverages`, `Clothing and footwear`, `Miscellaneous` and `General index` — are left out of the category calculation so the same items are not counted twice.

Each included item is treated equally. For each broader category, the model adds its item-index values and divides that total by the sum for all 23 included items.

| Broader category | Included items | Rural + Urban index sum | Modelled share |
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

Food & Beverages has the largest modelled share, but it also contains 12 items. Most of the other categories contain only one or two. This measure is therefore useful for describing how the custom model is grouped, but it is not an official CPI expenditure weight, a household budget share or a contribution to headline inflation.

## 2. How the annual-average General Index changed

For each full calendar year, I calculated the average of the monthly Rural + Urban General Index values and compared it with the previous full year's average.

`Annual-average change (%) = (Current-year average index / Previous-year average index − 1) × 100`

| Year / period | Months | Average General Index | Comparison average | Change |
|---|---:|---:|---:|---:|
| 2017 | 12 | 133.50 | 129.20 (2016) | 3.33% |
| 2018 | 12 | 138.78 | 133.50 | 3.95% |
| 2019 | 12 | 143.93 | 138.78 | 3.72% |
| 2020 | 12 | 152.85 | 143.93 | **6.19%** |
| 2021 | 12 | 161.46 | 152.85 | 5.63% |
| 2022 | 12 | 172.15 | 161.46 | **6.62%** |
| Jan–May 2023 | 5 | 177.62 | 168.26 (Jan–May 2022) | **5.56%** |

For 2023, the comparison uses the same five months in both years:

`(177.62 / 168.26 − 1) × 100 = 5.56%`

The equivalent results are Rural **5.60%** and Urban **5.51%**. The original 3.18% value is still kept in the workbook for reference, but it compares five months of 2023 with all twelve months of 2022, so it should not be presented as a like-for-like result.

Among the complete calendar years, 2022 had the highest annual-average change (6.62%), followed by 2020 (6.19%). These are changes in annual-average index levels, not monthly year-on-year inflation rates. The calculation also does not tell us what caused the changes.

## 3. What changed in the food categories

The Food & Beverages line in the workbook is the average of 12 granular food-related CPI index series. It is a custom measure, not the official Consumer Food Price Index (CFPI).

| Measure | Value |
|---|---:|
| May 2022 modelled food index | 172.13 |
| May 2023 modelled food index | 177.32 |
| Change in index points | +5.18 |
| Change over 12 months | +3.01% |
| Highest monthly change | June 2022: +1.04% |
| Lowest monthly change | February 2023: −0.66% |

The item-level changes between May 2022 and May 2023 were:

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

Spices and cereals had the largest increases in index points. Oils and fats had the largest fall, followed by vegetables. These movements describe the individual index series; they are not weighted contributions to official food inflation.

## 4. What the pre- and post-COVID comparison shows

I compared average monthly index changes across three windows:

- Pre-COVID: February 2019–February 2020 (13 monthly observations).
- Post-onset Year 1: March 2020–February 2021 (12 observations).
- Full post-onset period: March 2020–December 2021 (22 observations).

| Series | Pre-COVID | Post-onset Year 1 | Post-onset through Dec 2021 |
|---|---:|---:|---:|
| Food & Beverages | 0.67% | 0.57% | 0.62% |
| Healthcare | 0.34% | 0.51% | 0.54% |
| Essential Services | 0.32% | 0.39% | 0.48% |
| General Index | 0.51% | 0.41% | 0.50% |

Healthcare and Essential Services had higher average monthly changes in the two post-onset windows than in the pre-COVID window. Food was lower in the first post-onset year, while the General Index also averaged less than in the pre-COVID window during that first year.

There is an important data-quality note here. April 2020's Food movement is about +3.48%, but April is flagged as partially imputed and May 2020 is flagged as imputed. The comparison is descriptive; it does not isolate the pandemic's effect and is not a formal structural-break test.

## 5. How Brent price changes lined up with CPI changes

For the revised analysis, I used the U.S. Energy Information Administration's **Europe Brent Spot Price FOB** monthly series (RBRTE), measured in USD per barrel. I compared monthly percentage changes in Brent with monthly percentage changes in the CPI category indices.

The analysis covers 28 paired monthly observations from February 2021 to May 2023.

| Rank | CPI series | Pearson r | Paired months |
|---:|---|---:|---:|
| 1 | Meat and fish | +0.398 | 28 |
| 2 | Oils and fats | +0.384 | 28 |
| 3 | Non-alcoholic beverages | +0.187 | 28 |
| 4 | Footwear | +0.178 | 28 |
| 5 | Pan, tobacco and intoxicants | +0.148 | 28 |
| 6 | Housing | +0.126 | 28 |
| 7 | Fuel and light | +0.126 | 28 |
| 11 | General Index | +0.079 | 28 |

The ranking includes 25 CPI series, including the custom Food & Beverages bucket. Meat and fish and Oils and fats had the largest positive correlations in this sample. The General Index correlation was close to zero.

These results show whether the two monthly series moved together during the period studied. They do not show that Brent price changes caused a change in CPI, and they are not estimates of price pass-through. Other factors — including weather, feed prices, supply conditions, exchange rates and seasonality — may also affect food prices.

The original crude-oil values in the supplied workbook are retained separately for audit, but their benchmark was not identified. They were not used for the revised EIA Brent correlations.

## 6. Practical takeaways

1. Check the individual food categories as well as the overall food index. The larger movements in spices, cereals, oils and vegetables would be worth discussing with suppliers and category managers.
2. For procurement planning, compare CPI movements with actual supplier quotes, freight costs and currency changes. The CPI series is a useful reference, but it is not a company's own cost data.
3. Use the healthcare and essential-services results as a prompt to review supplier concentration, stock cover and logistics continuity. Keep the imputation flags in view.
4. Look at Rural and Urban series separately when the location of customers or suppliers matters.
5. Track a clearly identified crude-oil benchmark alongside the fuel and freight costs that matter to the business. Do not treat correlation as proof of a direct relationship.
6. If the goal is to calculate official CPI contributions, use the official CPI weights. A study of oil-price pass-through would also need a longer series, a defined lag structure, relevant control variables and statistical uncertainty.
