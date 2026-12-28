# Data Dictionary

## 1. Original CSV

File: `data/raw/All_India_Index_Upto_April2023.csv`

The file contains 372 records and 30 columns. It covers Rural, Urban and Rural + Urban CPI index series from January 2013 through May 2023. The file name says “Upto April 2023”, but May 2023 observations are present.

### Identifier fields

| Field | Description |
|---|---|
| `Sector` | Sector series: Rural, Urban or Rural+Urban. |
| `Year` | Calendar year of the observation. |
| `Month` | Month name. |

### CPI index fields

These are CPI index values, not raw prices or percentage inflation rates.

| Field | Analytical grouping |
|---|---|
| `Cereals and products` | Food & Beverages |
| `Meat and fish` | Food & Beverages |
| `Egg` | Food & Beverages |
| `Milk and products` | Food & Beverages |
| `Oils and fats` | Food & Beverages |
| `Fruits` | Food & Beverages |
| `Vegetables` | Food & Beverages |
| `Pulses and products` | Food & Beverages |
| `Sugar and Confectionery` | Food & Beverages |
| `Spices` | Food & Beverages |
| `Non-alcoholic beverages` | Food & Beverages |
| `Prepared meals, snacks, sweets etc.` | Food & Beverages |
| `Food and beverages` | Aggregate subtotal; excluded from custom bucket sum. |
| `Pan, tobacco and intoxicants` | Pan, Tobacco & Intoxicants |
| `Clothing` | Apparel & Footwear |
| `Footwear` | Apparel & Footwear |
| `Clothing and footwear` | Aggregate subtotal; excluded from custom bucket sum. |
| `Housing` | Housing; workbook mapping marks it Urban and Rural + Urban only. |
| `Fuel and light` | Energy (Fuel & Light) |
| `Household goods and services` | Household Goods & Services |
| `Health` | Healthcare |
| `Transport and communication` | Transport & Communication |
| `Recreation and amusement` | Recreation & Personal Care |
| `Education` | Education |
| `Personal care and effects` | Recreation & Personal Care |
| `Miscellaneous` | Aggregate subtotal; excluded from custom bucket sum. |
| `General index` | Headline CPI index; excluded from bucket composition calculation. |

## 2. Cleaned model

File: `data/processed/cpi_cleaned_model.csv`

The cleaned model has 375 sector-month rows and 38 fields. It retains the raw CPI fields and adds time identifiers, an imputation flag and custom analytical buckets.

### Added fields

| Field | Description |
|---|---|
| `Date` | First day of the observation month; exported as ISO date. |
| `YearMonth` | Year-month key used for time-series analysis. |
| `Imputation_Status` | Flags actual, imputed, partially imputed or COVID-imputed rows. |
| `Food & Beverages (Bucket)` | Custom average of 12 granular food-related indices. |
| `Healthcare (Bucket)` | Custom bucket derived from the Health index. |
| `Essential Services (Bucket)` | Custom average of Fuel and Light, Household Goods and Services, Transport and Communication, and Education. |
| `Apparel & Footwear (Bucket)` | Custom average of Clothing and Footwear. |
| `Recreation & Personal Care (Bucket)` | Custom average of Recreation and Amusement and Personal Care and Effects. |

## 3. Derived output files

| File | Contents |
|---|---|
| `annual_inflation_summary.csv` | Annual-average General Index and workbook-calculated annual changes for 2016–2023 YTD. |
| `food_monthly_movement_jun2022_may2023.csv` | Modelled Food bucket monthly index and MoM percentage changes. |
| `food_category_change_may2022_may2023.csv` | May 2022 vs May 2023 index values and changes for 12 food items. |
| `covid_monthly_movements_feb2019_dec2021.csv` | Monthly movement series used in the pre/post-COVID comparison. |
| `oil_cpi_monthly_input_jan2021_may2023.csv` | Monthly crude-oil values and CPI category index-change inputs used for correlation. |
| `oil_cpi_correlation_results.csv` | Workbook's ranked Pearson correlation outputs. |

## 4. Important interpretation

CPI index values are relative index numbers with base 2012=100. They should not be described as rupee prices. Inflation rates in the analysis are calculated percentage changes in index values. The custom bucket fields are analytical constructs and are not equivalent to official MoSPI group weights or the official Consumer Food Price Index.
