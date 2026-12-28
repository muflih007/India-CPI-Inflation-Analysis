# India CPI Inflation Analysis (2013–May 2023)

I used India's Consumer Price Index (CPI) data to look at how index levels changed across Rural, Urban and Rural + Urban series between January 2013 and May 2023. The work is built in Excel and brings together five questions on category patterns, annual-average changes, food prices, the COVID period and crude-oil movements.

The aim was to go beyond making charts. I wanted to check what the data was showing, understand where the comparisons needed care, and turn the results into clear takeaways.

> **A note on the calculations:** Some measures in this project are custom analytical measures. The category shares are shares of summed granular index values, not official CPI expenditure weights or contributions to headline inflation. The Food & Beverages series is an equal-item average of 12 CPI series; it is not the official Consumer Food Price Index (CFPI).

## Contents

- [At a glance](#at-a-glance)
- [Project files](#project-files)
- [What I wanted to find out](#what-i-wanted-to-find-out)
- [What stood out](#what-stood-out)
- [How I would use these findings](#how-i-would-use-these-findings)
- [How I worked through the data](#how-i-worked-through-the-data)
- [My contribution](#my-contribution)
- [Author](#author)
- [Repository structure](#repository-structure)
- [Sources](#sources)
- [Limitations](#limitations-to-keep-in-mind)

## At a glance

| Item | Details |
|---|---|
| Topic | India CPI and price-index movements |
| Main tool | Microsoft Excel |
| CPI series | Rural, Urban and Rural + Urban |
| CPI base | 2012 = 100 |
| Period covered | January 2013 – May 2023 |
| Original CSV | 372 records × 30 columns |
| Cleaned model | 375 sector-month rows × 38 columns |
| Questions explored | 5 |
| Outputs | Excel workbook, dashboard charts, PowerPoint briefing, processed CSV files and project notes |

## Project files

- [Excel workbook and executive dashboard](workbook/India_CPI_Inflation_Analysis.xlsx)
- [Six-slide PowerPoint presentation](presentation/India_CPI_Inflation_Presentation.pptx)
- [Findings from the five questions](docs/ANALYTICAL_FINDINGS.md)
- [How the analysis was done](docs/METHODOLOGY_AND_LIMITATIONS.md)
- [Data dictionary](docs/DATA_DICTIONARY.md)
- [Sources and references](docs/SOURCES.md)
- [Validation notes](docs/VALIDATION_NOTES.md)
- [Project review changelog](docs/PROJECT_REVIEW_CHANGELOG.md)
- [Sources used](docs/SOURCES.md)

The five chart images are also available in [`assets/dashboard/`](assets/dashboard/).

## What I wanted to find out

I organised the analysis around five questions:

1. In May 2023, how were the granular CPI index values distributed across the broader categories used in this workbook?
2. How did the annual-average Rural + Urban General Index change from 2017 onwards? For 2023, what does a fair January–May comparison show?
3. How did the modelled Food & Beverages index move between June 2022 and May 2023, and which food items changed the most?
4. How did average monthly index movements compare across the selected pre-COVID and post-onset periods?
5. How closely did monthly changes in EIA's Europe Brent crude-oil price series move with monthly changes in the CPI categories?

## What stood out

### 1. Food & Beverages is the largest category in the model

For May 2023, Food & Beverages accounts for **51.73%** of the summed index values across the 23 granular series included in the custom model. Apparel & Footwear is next at 8.92%, followed by Recreation & Personal Care at 8.66%.

Food has 12 granular series in the model, while most of the other categories have one or two. So this percentage is affected by how many items are grouped together. It should not be read as food's official share of household spending or its contribution to CPI inflation.

![Modelled share of summed granular CPI index values](assets/dashboard/q1_cpi_basket_share.webp)

### 2. The highest full-year average change was in 2022

The annual-average change in the Rural + Urban General Index reached **6.62% in 2022**. It was 6.19% in 2020 and 5.63% in 2021.

For 2023, I compared January–May 2023 with the same five months in 2022. That gives **5.56%**. This is a fairer comparison than comparing five months of 2023 with the full year of 2022. The original 3.18% calculation is retained in the workbook for reference, but it is not used as the 2023 headline figure.

![Annual-average CPI index change](assets/dashboard/q2_annual_inflation.webp)

### 3. The modelled food index increased by 3.01% over the 12 months

The custom Food & Beverages index moved from 172.13 in May 2022 to 177.32 in May 2023, an increase of **3.01%** or 5.18 index points.

Spices had the largest positive item-level change (+33.1 points), followed by cereals and products (+19.6). Oils and fats fell by 32.4 points, while vegetables fell by 13.9 points.

These are movements in index levels. They are not weighted contributions to official food inflation.

![Modelled Food & Beverages index movement](assets/dashboard/q3_food_inflation.webp)

### 4. The pre- and post-COVID patterns were different by category

Healthcare's average monthly change moved from 0.34% in the pre-COVID period to 0.51% in the first post-onset year. Essential Services moved from 0.32% to 0.39%. Food moved in the other direction, from 0.67% to 0.57%.

The comparison is descriptive. It does not isolate the effect of the pandemic, and April–May 2020 include partially imputed or imputed observations. I have kept those flags in the cleaned dataset so they are not mistaken for fully observed data.

![Descriptive pre- and post-COVID comparison](assets/dashboard/q4_covid_impact.webp)

### 5. Brent and some CPI categories moved together in this sample

I used the U.S. Energy Information Administration's Europe Brent Spot Price FOB monthly series (RBRTE) for the revised comparison. Across 28 paired monthly changes from February 2021 to May 2023, Meat and fish had the strongest positive correlation (**r = +0.398**), followed by Oils and fats (**r = +0.384**). The General Index correlation was +0.079.

This tells us about co-movement in this particular sample. It does not show that crude oil caused the CPI movements or measure how much oil-price changes passed through to consumer prices.

![EIA Brent and Meat & Fish monthly changes](assets/dashboard/q5_crude_oil_meat_fish_correlation.png)

## How I would use these findings

For a retailer or food business, the item-level food movements are a useful prompt to review supplier quotes, product mix and substitution options. For a business exposed to transport or energy costs, the Brent series can be monitored alongside its own fuel and freight costs. The COVID-period results also give a reason to review supplier concentration and stock-cover plans for essential goods.

These are starting points for business discussion, not forecasts or company-specific cost estimates. A business would need its own purchasing, sales and logistics data before making operational decisions.

## How I worked through the data

1. Loaded and checked the CPI source file, including its sector, year, month and index columns.
2. Built a complete monthly grid for Rural, Urban and Rural + Urban, while keeping a flag for imputed observations.
3. Grouped the granular CPI series into broader categories and left subtotal fields out of the custom calculations to avoid double counting.
4. Calculated annual-average changes, the matched January–May 2023 comparison, monthly food-index changes and item-level movements.
5. Added the EIA Brent monthly series, calculated its month-on-month changes and compared them with CPI category changes using Pearson correlation.
6. Put the results into an Excel dashboard and a short presentation, with notes explaining where the analysis has limitations.

The workbook contains the calculations. The [methodology notes](docs/METHODOLOGY_AND_LIMITATIONS.md) explain the formulas and assumptions in more detail.

## My contribution

I prepared the analysis from the supplied CPI data through to the final workbook and presentation. My work included checking the source structure, building the cleaned monthly model, mapping the CPI categories, handling and flagging missing observations, calculating the five sets of results, creating the dashboard charts, and writing up the findings.

For the crude-oil comparison, I used the EIA Europe Brent Spot Price FOB series and kept the original oil-price values in a separate audit column because their benchmark was not identified in the source workbook.

## Author

**Mohammed Muflih PM** — Data Analyst portfolio

- Education: BBA with Computer Applications (2024)
- GitHub: [muflih007](https://github.com/muflih007)

This repository documents an individual portfolio analysis. It does not claim professional work experience or official CPI publication status.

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
│   └── dashboard/
└── docs/
    ├── ANALYTICAL_FINDINGS.md
    ├── DATA_DICTIONARY.md
    ├── METHODOLOGY_AND_LIMITATIONS.md
    ├── SOURCES.md
    ├── VALIDATION_NOTES.md
    └── PROJECT_REVIEW_CHANGELOG.md
```

## Sources

- **CPI:** The supplied CSV contains NSO-style Rural, Urban and Rural + Urban CPI fields. For official context, see the [MoSPI May 2023 CPI release](https://mospi.gov.in/sites/default/files/press_release/CPI_PR_12jun23.pdf) and [MoSPI CPI FAQs](https://mospi.gov.in/file_downloads/FAQ/FAQ-CC05072023.pdf). The exact download URL and date for the supplied CSV were not included with the file.
- **Crude oil:** U.S. Energy Information Administration, [Europe Brent Spot Price FOB, monthly, USD per barrel (RBRTE)](https://www.eia.gov/dnav/pet/hist/LeafHandler.ashx?f=M&n=PET&s=RBRTE). This is the benchmark used in the revised correlation.
- **Reference only:** The [PPAC Indian Basket crude-oil page](https://ppac.gov.in/index.php/prices/international-prices-of-crude-oil) is included as another official benchmark reference. The Indian Basket is not the oil series used in the revised calculation.

## Limitations to keep in mind

- The category shares are based on sums of granular index values, not official CPI weights or inflation contributions.
- The Food & Beverages index is a custom average of 12 series, not the official CFPI.
- Some observations are interpolated or partly imputed, especially around March 2014, April 2019 and April–May 2020.
- The 2023 figure uses a matched five-month comparison. The original non-comparable 3.18% value is kept only for audit.
- The Brent correlation uses 28 monthly pairs and describes association only; it does not establish causation or pass-through.
- The workbook's May 2023 Rural + Urban General Index is 179.1, while the cited provisional MoSPI release reports 179.0. The exact source vintage still needs to be confirmed.
- The exact download URL and retrieval date for the CPI CSV were not available in the supplied project files.

---

This is a portfolio analysis of public CPI data. It is not an official inflation estimate or a causal economic study.
