# Methodology and Limitations

## 1. Dataset scope

- CPI series: Rural, Urban and Rural + Urban.
- Base year: 2012 = 100.
- Period: January 2013–May 2023.
- Supplied source CSV: 372 data rows and 30 columns.
- Cleaned model in the Excel workbook: 375 rows (125 monthly observations for each of three sectors) and 38 columns.

The supplied CSV filename contains `Upto_April2023`, but the file itself includes May 2023 rows. The period used in the analysis is therefore January 2013–May 2023.

## 2. Data preparation

The workbook's `Cleaned_Model` sheet creates a complete monthly grid for the three sectors, adds a date/YearMonth key and an imputation status, and derives broader-bucket indices.

The workbook describes linear interpolation for missing NSO records around March 2014, April 2019 and April–May 2020. Its status column contains:

| Status | Rows |
|---|---:|
| Actual NSO Data | 363 |
| Imputed (Missing Month in Raw) | 6 |
| Partially Imputed (COVID Lockdown) | 3 |
| Imputed (COVID Lockdown) | 3 |
| **Total** | **375** |

Do not remove the status field when reusing the cleaned model. It identifies observations that need additional caution.

## 3. Category mapping and custom basket model

The workbook maps 27 CPI columns into 10 broader analytical buckets. Four aggregate/subtotal columns are excluded from bucket calculations: `Food and beverages`, `Clothing and footwear`, `Miscellaneous`, and `General index`.

The 23 remaining granular series are grouped into:

- Food & Beverages (12 granular items)
- Apparel & Footwear (2)
- Recreation & Personal Care (2)
- Pan, Tobacco & Intoxicants (1)
- Housing (1; available for Urban and Rural + Urban in the mapping)
- Energy (Fuel & Light) (1)
- Household Goods & Services (1)
- Healthcare (1)
- Transport & Communication (1)
- Education (1)

The custom model treats granular items equally when constructing broader bucket indices. The May 2023 basket-share chart then calculates a bucket's share of the total sum of included granular index values. Because Food & Beverages includes 12 items, its share is much larger than a bucket containing one item.

**This is not the official CPI weighting system.** MoSPI describes the official CPI basket as weighted and based on household expenditure; the custom equal-item approach in this workbook should not be used to report official expenditure weights or official inflation contributions.

### Basket-share formula used in the workbook

`Bucket share (%) = (Sum of included granular index values in the bucket / Sum of included granular index values across all buckets) × 100`

This should be labelled “modelled share of summed granular index values”. It should not be labelled “official CPI contribution”.

## 4. Analytical calculations

### Annual-average index change

For year `t`:

`Annual-average change (%) = (Average General Index in year t / Average General Index in year t−1 − 1) × 100`

This is the change in annual-average index level. It differs from the monthly year-on-year rate commonly calculated by comparing a month with the same month in the previous year.

### Like-for-like 2023 validation

The workbook's original 2023 figure uses Jan–May 2023 average compared with full-year 2022 average. A like-for-like validation instead compares the same five months:

`Jan–May 2023 change (%) = (Average General Index Jan–May 2023 / Average General Index Jan–May 2022 − 1) × 100`

For Rural + Urban, this produces 5.56%; Rural 5.60%; Urban 5.51%.

### Month-on-month index change

`MoM change (%) = (Current month index / Previous month index − 1) × 100`

### Twelve-month food-bucket change

`12-month change (%) = (May 2023 Food bucket index / May 2022 Food bucket index − 1) × 100`

The modelled Food & Beverages bucket is an average of 12 granular food-related indices. It is not the official CFPI.

### COVID-period comparison

The workbook calculates monthly percentage changes, then averages the monthly changes within each period:

- Pre-COVID: February 2019–February 2020 (13 observations)
- Post-COVID Year 1: March 2020–February 2021 (12 observations)
- Post-COVID full period: March 2020–December 2021 (22 observations)

Because the period lengths differ, comparisons should be described as average monthly index changes within the specified windows.

### Crude-oil correlation

Pearson correlation compares monthly crude-oil price percentage changes with monthly CPI category-index percentage changes. The workbook uses 28 paired month-on-month observations from February 2021 to May 2023.

`r = PearsonCorrelation(oil-price MoM %, CPI-category MoM %)`

Correlation is not causation and is not a pass-through elasticity. No controls, lags, confidence intervals or causal identification strategy are included in the supplied analysis.

## 5. Key limitations

1. **Non-official weights:** The custom item-level equal-weighted model differs from the official CPI basket and its expenditure weights.
2. **Basket-share interpretation:** The share metric is based on sums of index values. It is not a contribution-to-inflation decomposition.
3. **Imputed observations:** Some dates and COVID-period values are interpolated or partially imputed. Sensitivity analysis excluding these observations has not been included.
4. **2023 annual comparison:** The original 3.18% YTD value is not comparable with the full-year 2022 average. Use the like-for-like Jan–May check when showing a comparable period.
5. **COVID interpretation:** The before/after comparison is descriptive. It does not isolate the causal effect of COVID from all other changes occurring at the same time.
6. **Food bucket vs CFPI:** The custom 12-item Food & Beverages average is not the official Consumer Food Price Index. MoSPI's FAQ describes CFPI's coverage separately.
7. **Crude-oil source:** The workbook does not include the original provider/benchmark and documentation for the oil-price series. Do not attribute it to Brent, WTI or the Indian Basket until verified.
8. **Correlation sample:** The oil analysis has 28 monthly pairs and no lag/control testing. The workbook correlation table reports 25 series, while the presentation says 24.
9. **Housing:** The category-mapping sheet marks Housing as available for Urban and Rural + Urban only. Do not treat a displayed Rural zero as an observed zero price index.
10. **Source vintage:** The official May 2023 MoSPI release reports the provisional Combined General CPI as 179.0, while the workbook's May 2023 Rural + Urban General Index is 179.1. Confirm the exact source vintage/revision used in the file before attempting exact replication.

## 6. Recommended next analytical improvements

- Rebuild basket contributions using official CPI weights where a contribution analysis is required.
- Separate observed, interpolated and partially imputed records in all charts.
- Reconcile the 2023 annual summary and the crude-oil correlation series count.
- Document the exact crude-oil benchmark, provider, units, date convention and retrieval date.
- Test robustness with and without imputed observations.
- Consider lagged correlations and multivariable regression with controls; report uncertainty and avoid causal claims unless the design supports them.
