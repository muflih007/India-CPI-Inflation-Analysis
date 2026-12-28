# Validation notes

I checked the main figures against the cleaned monthly data and the exported result tables before preparing this version. This file records what was changed and what still needs confirmation.

## 1. Annual-average change and the 2023 comparison

- The 2020 annual-average change recalculates to **6.19%**.
- The highest full-calendar-year change in the period is **6.62% in 2022**.
- The original workbook showed 3.18% for Jan–May 2023 compared with the full-year 2022 average. Those are different-length periods.
- The matched Jan–May 2023 vs Jan–May 2022 comparison is **5.56%** for Rural + Urban, **5.60%** for Rural and **5.51%** for Urban.
- The chart and headline use 5.56%. The original 3.18% is kept only as an audit value.

## 2. Category-share wording

- The custom model includes 23 granular CPI series and groups them into 10 broader categories.
- Food & Beverages contains 12 items and has a modelled share of **51.73%**.
- The figure is a share of summed granular index values. It is not an official CPI weight, household expenditure share or contribution to headline inflation.

## 3. Food index wording

- The project’s Food & Beverages series is the equal-item average of 12 granular food-related indices.
- It is not the official Consumer Food Price Index (CFPI).
- The chart and presentation use the terms “custom” or “modelled Food & Beverages index”.

## 4. COVID-period figures

The earlier dashboard text did not match the monthly movement file. The figures below were checked and are used in the revised workbook, charts and presentation.

| Series | Pre-COVID | Post-onset Year 1 | Through Dec 2021 |
|---|---:|---:|---:|
| Food & Beverages | 0.67% | 0.57% | 0.62% |
| Healthcare | 0.34% | 0.51% | 0.54% |
| Essential Services | 0.32% | 0.39% | 0.48% |
| General Index | 0.51% | 0.41% | 0.50% |

April 2020 Food movement is about +3.48%. April is flagged as partly imputed and May 2020 is flagged as imputed. The comparison is descriptive; it is not a formal structural-break test and does not show the causal effect of COVID-19.

## 5. Oil benchmark and series count

- The crude-oil column in the original workbook did not identify its benchmark or provider. Those values remain in a separate audit column, labelled “benchmark unverified”.
- The revised correlation uses the EIA **Europe Brent Spot Price FOB** monthly series, in USD per barrel, series `RBRTE`.
- The source is: https://www.eia.gov/dnav/pet/hist/LeafHandler.ashx?f=M&n=PET&s=RBRTE
- The correlation window is February 2021–May 2023, with **28 paired monthly observations**.
- The ranking contains **25 CPI series**. The earlier reference to 24 was incorrect.
- The highest positive correlations are Meat and fish (**+0.398**) and Oils and fats (**+0.384**). The General Index result is **+0.079**.
- These are correlations only. They do not establish causality or oil-price pass-through.

## 6. May 2023 CPI source-vintage difference

- The workbook's Rural + Urban General Index for May 2023 is **179.1**.
- The cited provisional MoSPI May 2023 release reports **179.0**.
- I have kept the workbook value when describing the workbook output and added this note rather than silently changing the source data.
- The exact source vintage or revision still needs to be confirmed.

## 7. Source file coverage

The source filename is `All_India_Index_Upto_April2023.csv`, but May 2023 rows are present. The project therefore documents the period as January 2013 to May 2023 and retains the original filename.

## 8. Housing

The category mapping treats Housing as available for Urban and Rural + Urban only. A zero shown in the Rural calculation should not be read as an observed zero index. The Q1 chart uses the Rural + Urban series.

## Publication checks

- [x] Keep the original CPI CSV and original unidentified oil values for audit.
- [x] Correct 2020 annual-average change to 6.19%.
- [x] Use the matched Jan–May 2023 comparison (5.56%).
- [x] Label Q1 as a modelled share of summed granular index values.
- [x] Reconcile the COVID-period figures with the monthly movement file.
- [x] Remove chart tooltip artefacts from the static Q3 and Q4 images.
- [x] Use the identified EIA Brent series for the revised oil correlation.
- [x] Report 25 CPI series and 28 paired months.
- [x] Update the workbook, presentation, README and supporting notes.
- [ ] Confirm the May 2023 difference between 179.1 and the provisional release's 179.0.
- [ ] Add the original CPI CSV download URL and retrieval date if that information can be recovered.
