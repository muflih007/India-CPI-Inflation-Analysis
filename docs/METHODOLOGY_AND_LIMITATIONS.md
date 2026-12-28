# Method and limitations

This file describes how I prepared the CPI data and calculated the measures used in the workbook. It also records the main limitations so the charts and findings are read in the right context.

## 1. Data used

- CPI sectors: Rural, Urban and Rural + Urban.
- Base year: 2012 = 100.
- Period covered: January 2013 to May 2023.
- Original CSV: 372 rows and 30 columns.
- Cleaned model: 375 rows (125 months for each of three sectors) and 38 columns.

The CSV filename includes `Upto_April2023`, although the file itself contains May 2023 observations. The analysis therefore runs through May 2023.

## 2. Preparing the monthly data

The workbook creates a complete monthly series for each of the three sectors. It adds a date and year-month key, then records whether each observation is original, imputed or partly imputed.

The workbook notes linear interpolation for missing NSO records around March 2014, April 2019 and April–May 2020. The cleaned model contains these status labels:

| Status | Rows |
|---|---:|
| Actual NSO Data | 363 |
| Imputed (Missing Month in Raw) | 6 |
| Partially Imputed (COVID Lockdown) | 3 |
| Imputed (COVID Lockdown) | 3 |
| **Total** | **375** |

Keep the `Imputation_Status` field when using the cleaned data. It helps distinguish reported observations from values filled in to complete the monthly series.

## 3. Grouping CPI categories

The source file has 27 CPI category or aggregate columns. For the custom category calculations, I grouped the 23 granular series into 10 broader buckets and left out four aggregate/subtotal fields:

- `Food and beverages`
- `Clothing and footwear`
- `Miscellaneous`
- `General index`

The category groups are:

- Food & Beverages: 12 items
- Apparel & Footwear: 2 items
- Recreation & Personal Care: 2 items
- Pan, Tobacco & Intoxicants: 1 item
- Housing: 1 item (Urban and Rural + Urban only in the mapping)
- Energy (Fuel & Light): 1 item
- Household Goods & Services: 1 item
- Healthcare: 1 item
- Transport & Communication: 1 item
- Education: 1 item

Each granular series is treated equally when calculating the custom bucket indices. The May 2023 category-share chart then divides the sum of the item index values in each bucket by the sum across all included items.

**This is a custom view of the data, not the official CPI weighting method.** It should not be used as a household expenditure share or an official contribution to inflation. Food & Beverages has 12 items in the model, which is one reason its calculated share is much larger than categories containing one item.

### Formula used for the category-share chart

`Modelled share (%) = (Sum of included item-index values in the category / Sum of included item-index values across all categories) × 100`

## 4. Calculations

### Annual-average index change

For each full calendar year, I averaged the monthly Rural + Urban General Index and compared it with the previous full year's average:

`Annual-average change (%) = (Current-year average / Previous-year average − 1) × 100`

This is a change in annual-average index level. It is different from the monthly year-on-year inflation rate, which compares one month with the same month a year earlier.

### Matched January–May 2023 comparison

The original workbook's 3.18% value compares the January–May 2023 average with the full-year 2022 average. Since those periods are not the same length, the revised comparison uses January–May in both years:

`Matched change (%) = (Average Jan–May 2023 / Average Jan–May 2022 − 1) × 100`

This gives 5.56% for Rural + Urban, 5.60% for Rural and 5.51% for Urban.

### Month-on-month index change

`MoM change (%) = (Current month index / Previous month index − 1) × 100`

### Food index change over 12 months

`12-month change (%) = (May 2023 Food bucket index / May 2022 Food bucket index − 1) × 100`

The plotted Food & Beverages index is the average of 12 granular food-related series. It is not the official CFPI.

### Pre- and post-COVID comparison

I calculated each month's percentage change and then averaged the monthly changes within these windows:

- Pre-COVID: February 2019–February 2020 (13 observations)
- Post-onset Year 1: March 2020–February 2021 (12 observations)
- Full post-onset window: March 2020–December 2021 (22 observations)

The periods have different lengths, so the table compares average monthly changes within each window. It does not estimate the causal effect of the pandemic.

### Crude-oil correlation

The revised analysis uses the EIA Europe Brent Spot Price FOB monthly series (RBRTE), in USD per barrel. I calculated the monthly percentage change in Brent and compared it with the monthly percentage change in each CPI series using Pearson correlation.

There are 28 paired monthly observations from February 2021 to May 2023 and 25 CPI series in the ranking. Correlation describes how the series moved together in this sample. It is not proof of causation and is not an estimate of oil-price pass-through.

## 5. Main limitations

1. **Custom category shares:** These are based on sums of granular index values, not official CPI weights or official inflation contributions.
2. **Custom food index:** The 12-item average is not the official Consumer Food Price Index.
3. **Imputed observations:** Some monthly observations are interpolated or partly imputed. A sensitivity check excluding them has not been included.
4. **2023 comparison:** The revised chart uses the matched Jan–May comparison. The original 3.18% result is retained only as an audit value.
5. **COVID-period comparison:** This is descriptive. It does not isolate COVID from other events during the same period.
6. **Oil-price relationship:** The correlation uses 28 monthly pairs and does not include lag tests, control variables, confidence intervals or a causal identification method.
7. **May 2023 source vintage:** The workbook's Rural + Urban General Index is 179.1, while the cited provisional MoSPI release gives 179.0. The exact source vintage or revision has not yet been confirmed.
8. **Source-file provenance:** The CPI CSV was supplied with the project, but its exact download URL and retrieval date were not included.
9. **Housing:** The mapping only treats Housing as available for Urban and Rural + Urban. A zero in the Rural calculation is not an observed price index.

## 6. What could be improved next

- Use official CPI weights if the aim is to calculate official category contributions.
- Compare results with and without imputed observations.
- Confirm the exact CPI source-file vintage and download details.
- Extend the crude-oil analysis and test lags and control variables before making any pass-through claim.
- Keep the observed and imputed series visibly distinct in future charts.
