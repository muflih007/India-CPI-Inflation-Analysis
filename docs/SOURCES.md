# Sources and references

I have listed the sources used in the analysis and the references that help explain the CPI series. Where the original project files did not include a source URL or download date, I have said so rather than guessing.

## CPI data

1. **National Statistical Office (NSO), Ministry of Statistics and Programme Implementation (MoSPI) — May 2023 CPI press release, base 2012 = 100.** This release provides the official Rural, Urban and Combined CPI figures for May 2023 (provisional).  
   https://mospi.gov.in/sites/default/files/press_release/CPI_PR_12jun23.pdf
2. **MoSPI — FAQs on Consumer Price Indices for Rural, Urban and Combined.** Useful background on the CPI, the 2012 base year, the official basket and data access.  
   https://mospi.gov.in/file_downloads/FAQ/FAQ-CC05072023.pdf
3. **MoSPI — Consumer Price Index portal.**  
   https://www.mospi.gov.in/

The CPI CSV was supplied with the project. It contains NSO-style Rural, Urban and Rural + Urban fields. The exact URL and date on which that CSV was downloaded were not included in the supplied materials.

## Crude-oil price series used in the revised analysis

4. **U.S. Energy Information Administration (EIA) — Europe Brent Spot Price FOB, monthly, dollars per barrel.** Series code: `RBRTE`. The January 2021–May 2023 monthly values are used to calculate Brent month-on-month changes. The correlations use 28 paired months from February 2021 to May 2023.  
   https://www.eia.gov/dnav/pet/hist/LeafHandler.ashx?f=M&n=PET&s=RBRTE

The original crude-oil values in the supplied workbook are still retained in a separate audit column. Their benchmark and provider were not identified, so they are not used for the revised correlations.

5. **Petroleum Planning & Analysis Cell (PPAC), Ministry of Petroleum & Natural Gas — International Prices of Crude Oil (Indian Basket).** This is a useful official reference for the Indian Basket, but it is not the benchmark used in the revised analysis.  
   https://ppac.gov.in/index.php/prices/international-prices-of-crude-oil

## Background reading mentioned in the presentation

6. **Reserve Bank of India — Annual Report publications.**  
   https://www.rbi.org.in/Scripts/AnnualReportPublications.aspx?Id=1373
7. **Reserve Bank of India — Bulletin.**  
   https://www.rbi.org.in/Scripts/BS_ViewBulletin.aspx?Id=23516
8. **Government of India — Economic Survey chapter linked from the original presentation.**  
   https://www.indiabudget.gov.in/budget2024-25%28I%29/economicsurvey/doc/echapter.pdf

## How these sources are used

The MoSPI material provides official CPI context. The EIA Brent series is the oil benchmark used in the revised correlation. The RBI and Economic Survey publications are background reading only; the analysis does not use them to estimate the causes of inflation.

The project reports correlation, not causation. It also keeps the custom category-share measure separate from official CPI weights and the custom food index separate from the official CFPI.
