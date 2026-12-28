# Validation Notes and Publication Checklist

The supplied workbook and presentation are retained unchanged in this repository. The items below document inconsistencies or qualifications found during review so that the README does not overstate the results.

## 1. 2023 annual inflation comparison

- Original workbook: 3.18% for Jan–May 2023 compared with the full-year 2022 annual-average index.
- Issue: the two averaging windows have different lengths and calendar coverage.
- Like-for-like recheck using Jan–May 2023 against Jan–May 2022: Rural + Urban 5.56%; Rural 5.60%; Urban 5.51%.
- Publication treatment: show 3.18% only as the original workbook's non-comparable output, with a visible caveat. Use 5.56% for a matched Jan–May comparison.

## 2. Category share terminology

- The workbook calculates a share of summed granular index values for a custom basket of 23 items.
- Food & Beverages contains 12 items, so the group has a large share (51.73%).
- Publication treatment: label the result “modelled share of summed granular index values”. Do not call it the official CPI weight, household expenditure share or official contribution to headline inflation.

## 3. Official CPI and custom food bucket are different

- The workbook's Food & Beverages bucket averages 12 granular food-related indices.
- The official CPI framework and Consumer Food Price Index have their own defined category coverage and weights.
- Publication treatment: use “modelled Food & Beverages bucket”, not “official CFPI”.

## 4. May 2023 headline index vintage

- Workbook: Rural + Urban General Index = 179.1 for May 2023.
- MoSPI May 2023 provisional press release: Combined General CPI = 179.0.
- Publication treatment: keep workbook value when describing the workbook output, but note the mismatch and verify the original data vintage/revision before claiming exact replication of the official release.

## 5. COVID monthly averages and imputed values

The monthly series in the workbook gives the following averages when its monthly changes are grouped by the stated regimes:

| Series | Pre-COVID | Post-COVID Year 1 | Post-COVID through Dec 2021 |
|---|---:|---:|---:|
| Food & Beverages | 0.67% | 0.57% | 0.62% |
| Healthcare | 0.34% | 0.51% | 0.54% |
| Essential Services | 0.32% | 0.39% | 0.48% |
| General Index | 0.51% | 0.41% | 0.50% |

- The Executive Dashboard text in the workbook includes different pre/post figures for Healthcare and Essential Services. The detailed month-level calculation above is used in the documentation.
- April 2020 Food monthly movement is approximately +3.48%; April 2020 is flagged as partially imputed and May 2020 as imputed.
- Publication treatment: disclose imputation and avoid causal claims about the pandemic based only on these descriptive windows.

## 6. Crude-oil data provenance and correlation count

- The workbook includes monthly crude-oil prices in USD per barrel, but the original data provider and benchmark are not identified in the supplied files.
- The presentation cites RBI Annual Report, RBI Bulletin and Economic Survey as contextual references; these do not identify the crude-oil series provider.
- The workbook's ranked correlation table contains 25 series (rank 1 through 25), while the PPT says 24 CPI series were tested.
- The correlation uses 28 paired month-on-month observations, February 2021–May 2023.
- Publication treatment: disclose 28 paired observations and avoid a total-series count until reconciled. Confirm whether the series is Indian Basket, Brent, WTI or another benchmark before naming the provider or benchmark.

## 7. Source CSV filename and coverage

- File name: `All_India_Index_Upto_April2023.csv`.
- Observed contents: includes May 2023 rows.
- Publication treatment: retain original filename for provenance, but document coverage as January 2013–May 2023.

## 8. Housing field

- The workbook's mapping labels Housing as available for Urban and Rural + Urban only.
- A zero shown in a Rural calculation should not be described as a measured zero index.
- Publication treatment: do not use the Rural Housing zero as an observed data point; the Q1 share chart uses Rural + Urban.

## Pre-publication checklist

- [x] Preserve original CSV, workbook and PPT without modification.
- [x] Export the cleaned model and analysis tables used by the workbook.
- [x] Include Q1–Q5 chart images.
- [x] Document the custom equal-item modelling approach.
- [x] Document 2023 like-for-like validation.
- [x] Flag data imputation and source-vintage issues.
- [ ] Confirm the crude-oil benchmark and source URL.
- [ ] Reconcile why the workbook has 25 ranked correlation rows while the PPT reports 24.
- [ ] Optionally update the workbook/dashboard itself after deciding whether to preserve a separate corrected version.
