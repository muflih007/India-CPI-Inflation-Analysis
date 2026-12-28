# Data dictionary

This guide explains the main files and columns used in the analysis. The workbook contains the raw data, the cleaned monthly model, the category mapping and the calculations for the five questions.

## 1. Original CPI file

**File:** `data/raw/All_India_Index_Upto_April2023.csv`

The CSV has 372 records and 30 columns. It covers Rural, Urban and Rural + Urban CPI series from January 2013 to May 2023. The filename says “Upto April 2023”, but May 2023 rows are present in the file.

### Identifier columns

| Column | What it contains |
|---|---|
| `Sector` | Rural, Urban or Rural+Urban |
| `Year` | Calendar year |
| `Month` | Month name |

### CPI index columns

The remaining columns contain CPI index values. They are not rupee prices and are not inflation rates.

| CPI column | Group used in this project |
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
| `Food and beverages` | Aggregate subtotal; not included in the custom item-level sum |
| `Pan, tobacco and intoxicants` | Pan, Tobacco & Intoxicants |
| `Clothing` | Apparel & Footwear |
| `Footwear` | Apparel & Footwear |
| `Clothing and footwear` | Aggregate subtotal; not included in the custom item-level sum |
| `Housing` | Housing; available for Urban and Rural + Urban in the mapping |
| `Fuel and light` | Energy (Fuel & Light) |
| `Household goods and services` | Household Goods & Services |
| `Health` | Healthcare |
| `Transport and communication` | Transport & Communication |
| `Recreation and amusement` | Recreation & Personal Care |
| `Education` | Education |
| `Personal care and effects` | Recreation & Personal Care |
| `Miscellaneous` | Aggregate subtotal; not included in the custom item-level sum |
| `General index` | Headline CPI index; not included in the category-share calculation |

## 2. Cleaned model

**File:** `data/processed/cpi_cleaned_model.csv`

The cleaned file has 375 sector-month rows and 38 columns. It contains the CPI fields from the source file plus date fields, imputation status and the custom category indices used in the analysis.

| Added column | Description |
|---|---|
| `Date` | First day of the observation month |
| `YearMonth` | Month key used for time-series calculations |
| `Imputation_Status` | Shows whether a row is actual, imputed or partly imputed |
| `Food & Beverages (Bucket)` | Average of 12 granular food-related CPI indices |
| `Healthcare (Bucket)` | Uses the Health index |
| `Essential Services (Bucket)` | Average of Fuel and Light, Household Goods and Services, Transport and Communication, and Education |
| `Apparel & Footwear (Bucket)` | Average of Clothing and Footwear |
| `Recreation & Personal Care (Bucket)` | Average of Recreation and Amusement and Personal Care and Effects |

## 3. Other processed files

| File | What it is used for |
|---|---|
| `annual_inflation_summary.csv` | Annual-average General Index values and changes, including the matched Jan–May 2023 comparison |
| `food_monthly_movement_jun2022_may2023.csv` | Monthly values and changes for the custom Food & Beverages index |
| `food_category_change_may2022_may2023.csv` | May 2022 and May 2023 index values for the 12 food items, with changes |
| `covid_monthly_movements_feb2019_dec2021.csv` | Monthly changes used in the pre/post-COVID comparison |
| `oil_cpi_monthly_input_jan2021_may2023.csv` | EIA Brent monthly values and the CPI monthly-change inputs |
| `oil_cpi_correlation_results.csv` | Pearson correlations ranked across the 25 CPI series |

## 4. A couple of things to remember

CPI index values are relative index numbers with a base year of 2012 = 100. They should not be described as actual market prices. The percentage changes in this project are calculated from changes in those index values.

The broader categories are built for this analysis. They do not replace the official CPI category weights. In particular, the custom Food & Beverages average is not the official CFPI.
