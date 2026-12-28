# India CPI Inflation Analysis (2013–May 2023)

An Excel-based analysis of India's Consumer Price Index (CPI), using Rural, Urban and Rural + Urban series to explore basket composition, annual inflation patterns, food-price movements, COVID-era changes and monthly co-movement between crude-oil prices and CPI categories.

> **Important interpretation note:** The workbook builds a custom equal-weighted model from granular CPI index series. Its category-share percentages are *modelled shares of summed index values*, not official CPI expenditure weights and not official weighted contributions to headline inflation. The results should be interpreted as exploratory analysis, not as a substitute for the official CPI methodology.

## Project at a glance

| Item | Description |
|---|---|
| Domain | Economic and inflation analysis |
| Main tool | Microsoft Excel |
| CPI series | Rural, Urban and Rural + Urban |
| CPI base | 2012 = 100 |
| CPI observation window | January 2013 – May 2023 |
| Source CSV | 372 records × 30 columns |
| Cleaned analytical model | 375 sector-month rows × 38 columns |
| Business questions | 5 |
| Main outputs | Excel model, dashboard screenshots, stakeholder presentation, analysis-ready CSV extracts |

## Business problem

How did consumer price levels change across India from 2013 to May 2023, which broad groups and food sub-categories showed the largest movements, and how did inflation patterns differ across Rural and Urban series and around major shocks?

The analysis was structured around five questions:

1. How are granular CPI index values distributed across broader analytical buckets in the May 2023 Rural + Urban series?
2. How did the annual-average General Index change year over year from 2017 onward?
3. How did the modelled Food & Beverages bucket move from June 2022 to May 2023, and which food items had the largest index increases or decreases?
4. How did average monthly index changes differ between the pre-COVID period and post-March-2020 periods?
5. How were monthly crude-oil price changes correlated with monthly CPI category-index changes from February 2021 to May 2023?

## Executive findings

### 1. Modelled May 2023 basket shares

The workbook maps 23 granular CPI index series into 10 broader buckets, excludes aggregate/subtotal fields to avoid double counting, and calculates each bucket's share of the total sum of included index values.

| Broader bucket | Modelled share |
|---|---:|
| Food & Beverages | 51.73% |
| Apparel & Footwear | 8.92% |
| Recreation & Personal Care | 8.66% |
| Pan, Tobacco & Intoxicants | 4.89% |
| Healthcare | 4.51% |
| Energy (Fuel & Light) | 4.44% |
| Education | 4.31% |
| Housing | 4.27% |
| Household Goods & Services | 4.26% |
| Transport & Communication | 4.01% |

Food & Beverages is the largest modelled bucket, in part because it contains 12 granular items. This is a feature of the custom item-level aggregation and must not be described as the official expenditure weight or inflation contribution of food.

![May 2023 modelled CPI basket shares](assets/dashboard/q1_cpi_basket_share.webp)

### 2. Annual-average headline CPI trend

The annual rate below is calculated as the year-over-year change in the *calendar-year average* Rural + Urban General Index.

| Calendar year | Change in annual-average General Index |
|---|---:|
| 2017 | 3.33% |
| 2018 | 3.95% |
| 2019 | 3.72% |
| 2020 | 6.19% |
| 2021 | 5.63% |
| 2022 | 6.62% |

The highest annual-average change in this series was 6.62% in 2022. The workbook also reports 3.18% for January–May 2023, but this compares a five-month 2023 average with the full-year 2022 average and is not a like-for-like year-over-year comparison. A separate like-for-like check using January–May 2023 versus January–May 2022 gives **5.56% for Rural + Urban** (Rural 5.60%; Urban 5.51%). See [validation notes](docs/VALIDATION_NOTES.md).

![Annual CPI inflation trend](assets/dashboard/q2_annual_inflation.webp)

### 3. Food-price movement, June 2022–May 2023

| Measure | Result |
|---|---:|
| May 2022 modelled Food & Beverages bucket index | 172.13 |
| May 2023 modelled Food & Beverages bucket index | 177.32 |
| 12-month index increase | 5.18 points |
| 12-month percentage increase | 3.01% |
| Highest monthly change | June 2022: +1.04% |
| Lowest monthly change | February 2023: −0.66% |

Largest individual food-category index movements between May 2022 and May 2023:

| Food category | Index-point change | Percentage change |
|---|---:|---:|
| Spices | +33.1 | +17.90% |
| Cereals and products | +19.6 | +12.72% |
| Milk and products | +14.6 | +8.85% |
| Prepared meals, snacks, sweets etc. | +11.7 | +6.41% |
| Pulses and products | +10.9 | +6.62% |
| Oils and fats | −32.4 | −16.01% |
| Vegetables | −13.9 | −7.95% |

These are changes in individual index levels, not weighted contributions to official food inflation.

![Food bucket monthly movement](assets/dashboard/q3_food_inflation.webp)

### 4. Pre-COVID and post-COVID monthly movement

The workbook averages month-on-month changes over three windows. The pre-COVID window contains 13 observations (February 2019–February 2020), post-COVID Year 1 contains 12 (March 2020–February 2021), and the full post-onset window contains 22 (March 2020–December 2021).

| Analytical bucket | Pre-COVID average MoM | Post-COVID Year 1 average MoM | Post-COVID through Dec 2021 average MoM |
|---|---:|---:|---:|
| Food & Beverages | 0.67% | 0.57% | 0.62% |
| Healthcare | 0.34% | 0.51% | 0.54% |
| Essential Services | 0.32% | 0.39% | 0.48% |
| General Index | 0.51% | 0.41% | 0.50% |

Healthcare and Essential Services show higher average monthly changes in the post-COVID windows. Food and the headline General Index do not show the same pattern across all windows. April 2020 includes partial imputation in the workbook and May 2020 is flagged as imputed; the COVID-period results therefore require this data-quality caveat.

![Pre-COVID vs post-COVID comparison](assets/dashboard/q4_covid_impact.webp)

### 5. Crude-oil and CPI monthly-change correlation

The workbook calculates Pearson correlation between monthly crude-oil price percentage changes and monthly CPI category-index percentage changes, using 28 paired monthly observations (February 2021–May 2023).

| CPI series | Pearson correlation (r) |
|---|---:|
| Meat and fish | +0.475 |
| Oils and fats | +0.391 |
| Non-alcoholic beverages | +0.164 |
| Footwear | +0.133 |
| Fuel and light | +0.118 |
| General Index | +0.066 |

The correlations indicate co-movement in this sample; they do not establish that crude-oil movements caused CPI category changes. The original workbook's correlation ranking contains 25 rows, while the presentation says 24 series were tested. The exact crude-oil benchmark/provider is also not identified in the supplied workbook; confirm it before treating the price series as Brent, WTI or the Indian Basket.

![Crude oil and meat & fish monthly movements](assets/dashboard/q5_crude_oil_meat_fish_correlation.png)

## Business takeaways and recommendations

- **Monitor food sub-categories, not only the aggregate food index.** Spices, cereals and milk recorded the largest positive index movements in the period compared, while oils and fats and vegetables declined.
- **Use scenario-based procurement and pricing plans.** Stress-test input, freight and energy assumptions rather than relying on one headline inflation number.
- **Plan continuity for healthcare and essential-service supply chains.** The model shows higher average monthly index changes for these buckets after March 2020; the imputed observations should be considered when using this result.
- **Track Rural and Urban series separately.** The workbook's annual-average comparison shows different rates by sector in several years; see the detailed findings.
- **Improve the analytical model before making policy or causal claims.** Use official CPI weights for official contribution analysis, verify the crude-oil source, and test lagged relationships or multivariable models before interpreting oil-price pass-through.

## Methodology summary

1. Load the All-India CPI dataset containing sector, year, month and item/group index fields.
2. Create a complete monthly grid for Rural, Urban and Rural + Urban and flag imputed or partially imputed records.
3. Map granular series into 10 broader analytical buckets; exclude subtotal/aggregate fields to prevent double counting.
4. Calculate annual-average index changes, monthly percentage changes, 12-month food-bucket movement and Pearson correlations.
5. Present findings in an Executive Dashboard and a six-slide stakeholder briefing.

Formula definitions, assumptions and known limitations are documented in [Methodology & limitations](docs/METHODOLOGY_AND_LIMITATIONS.md). The source columns are listed in the [Data dictionary](docs/DATA_DICTIONARY.md).

## Repository structure

```text
India-CPI-Inflation-Analysis/
├── README.md
├── data/
│   ├── raw/
│   │   └── All_India_Index_Upto_April2023.csv
│   └── processed/
│       ├── cpi_cleaned_model.csv
│       ├── annual_inflation_summary.csv
│       ├── food_monthly_movement_jun2022_may2023.csv
│       ├── food_category_change_may2022_may2023.csv
│       ├── covid_monthly_movements_feb2019_dec2021.csv
│       ├── oil_cpi_monthly_input_jan2021_may2023.csv
│       └── oil_cpi_correlation_results.csv
├── workbook/
│   └── India_CPI_Inflation_Analysis.xlsx
├── presentation/
│   └── India_CPI_Inflation_Presentation.pptx
├── assets/
│   └── dashboard/                 # Q1–Q5 chart images
└── docs/
    ├── ANALYTICAL_FINDINGS.md
    ├── DATA_DICTIONARY.md
    ├── METHODOLOGY_AND_LIMITATIONS.md
    ├── SOURCES.md
    └── VALIDATION_NOTES.md
```

## How to explore the project

- Open `workbook/India_CPI_Inflation_Analysis.xlsx` to review the raw data, cleaned model, category mapping, five problem solutions and executive dashboard.
- Open `presentation/India_CPI_Inflation_Presentation.pptx` for the stakeholder briefing.
- Use `data/processed/` for analysis-ready tables extracted from the workbook.
- Review `docs/` for the detailed findings, calculations, data dictionary and validation caveats.

## Data sources and references

- The CPI series is identified in the workbook as National Statistical Office (NSO) data. The official [MoSPI May 2023 CPI release (Base 2012=100)](https://mospi.gov.in/sites/default/files/press_release/CPI_PR_12jun23.pdf) is a reference for the period and official Rural, Urban and Combined release.
- MoSPI's [CPI data-dissemination FAQ](https://mospi.gov.in/file_downloads/FAQ/FAQ-CC05072023.pdf) explains the CPI definition, base year, official item basket and access routes.
- The presentation cites the [RBI Annual Report](https://www.rbi.org.in/Scripts/AnnualReportPublications.aspx?Id=1373), [RBI Bulletin](https://www.rbi.org.in/Scripts/BS_ViewBulletin.aspx?Id=23516) and [Economic Survey](https://www.indiabudget.gov.in/budget2024-25%28I%29/economicsurvey/doc/echapter.pdf) for contextual reading.
- The exact provider and benchmark for the workbook's monthly crude-oil price series were not included in the supplied files. The [PPAC Indian Basket crude-oil page](https://ppac.gov.in/index.php/prices/international-prices-of-crude-oil) is an official reference for checking the Indian Basket series, but this project does **not** claim the embedded series is that benchmark until the source is confirmed.

## Limitations

- The modelled bucket shares are not official CPI weights or inflation contributions.
- Some monthly observations are interpolated or partially imputed, including COVID-period observations.
- The 2023 value shown in the original annual summary is not a like-for-like year-over-year comparison; a matched Jan–May check is provided separately.
- The food-bucket model is a custom average of 12 granular food-related series and should not be labelled as the official Consumer Food Price Index (CFPI).
- The crude-oil correlation is descriptive, has 28 monthly pairs, and does not establish causality or pass-through.
- The correlation-series count and the precise crude-oil benchmark need confirmation.

---

*This repository documents an exploratory academic/portfolio project. It is not an official inflation estimate, policy recommendation or causal econometric study.*
