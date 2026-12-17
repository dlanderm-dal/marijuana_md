# Medical marijuana sales take a hit as recreational sales rise

Dec 10, 2026 · @David

## About the story

This github is aimed at ensuring reproducibility in the data claims made in this story

- **Story:** [Medical marijuana sales take a hit as recreational sales rise](https://cnsmaryland.org/2026/12/17/medical-marijuana-sales-take-a-hit-as-recreational-sales-rise/) (Capital News Service, Dec. 17, 2026)
- **Reporter and data analysis:** David Landerman

## Graphics

Each graphic was made in Flourish from a CSV written by `marijuanamaryland.rmd`. Graphics 1, 2 and 3 have a separate mobile version.

| Graphic | Shows | Flourish | R chunks | Data file (in `Output/`) |
| --- | --- | --- | --- | --- |
| 1 | Monthly medical vs. recreational cannabis sales, Jan. 2023 to Oct. 2026 | [desktop](https://public.flourish.studio/visualisation/30951836/) · [mobile](https://public.flourish.studio/visualisation/31212919/) | 3, 3B | `FCG1_monthly_sales.csv`, `FCG1_monthly_sales_flourish.csv` |
| 2 | Cannabis tax collected each quarter, Q3 2023 to Q3 2026 | [desktop](https://public.flourish.studio/visualisation/30953321/) · [mobile](https://public.flourish.studio/visualisation/31212920/) | 6, 6B, 6C | `FCG2_tax_graph.csv`, `FCG2_tax_graph_flourish.csv`, `FCG2M_tax_graph_flourish_mobile.csv` |
| 3 | Where the tax money went, by fund, Q3 2023 to Q3 2026 | [desktop](https://public.flourish.studio/visualisation/31190700/) · [mobile](https://public.flourish.studio/visualisation/31213029/) | 7, 8, 8B | `FCG3_allocation_totals.csv`, `FCG3_allocation_treemap.csv`, `FCG3M_allocation_table_mobile.csv` |
| 4 | Social Equity licensees' share of dispensary sales, Sept. 2025 to Oct. 2026 | [desktop](https://public.flourish.studio/visualisation/31190978/) | 10, 11 | `se_sales_monthly.csv`, `FCG4_se_sales_share.csv` |

Files ending in `_flourish` or `_mobile` hold the same numbers as the plain export, plus text columns for the Flourish popups. Each one was checked against its plain export by hand.

## Fact checks

The Rmd checks each number in the story's copy against the data.

| Claim | What it checks | R chunks |
| --- | --- | --- |
| FC1 | Medical sales from the June 2023 peak to Oct. 2026; recreational sales from July 2023 to Oct. 2026; both % changes | 3, 4 |
| FC2 | Total cannabis tax collected, about $274 million | 5, 6, 6D |
| FC3 | Certified patients at the peak vs. now | 9 |
| FC4 | Medical dispensaries licensed for recreational sales the day those sales began, July 1, 2023 | 12, 13, 14 |

## Data sources

Every source file is saved in `Input/` and listed, with its link, in `Input/source_list.csv`.

| Source | Covers | Used for |
| --- | --- | --- |
| [Maryland Cannabis Administration data dashboard](https://cannabis.maryland.gov/industry-licensees/data-dashboard) (download, Nov. 16, 2026) | Monthly sales by customer type, Jan. 2023 to Oct. 2026; certified patients from Dec. 2023 | Graphic 1, FC1, FC3, FC4 |
| Comptroller of Maryland, Maryland Quarterly Cannabis Update reports, [Q3 2023 report](https://web.archive.org/web/20250402070724/https://www.marylandcomptroller.gov/content/dam/mdcomp/md/cannabis/reports/Cannabis-Update-q3-2023.pdf) and [Q4 2023 report](https://web.archive.org/web/20250402064519/https://www.marylandcomptroller.gov/content/dam/mdcomp/md/cannabis/reports/Cannabis-Update-q4-2023.pdf) (2 PDFs, Internet Archive copies) | Tax collected by region and how it was split among funds, Q3 and Q4 2023 | Graphics 2 and 3, FC2 |
| [Comptroller of Maryland, Maryland Quarterly Cannabis Update reports](https://www.marylandcomptroller.gov/cannabis/tax-reports.html), Q1 2024 to Q3 2026 (11 PDFs, from the Comptroller's website) | Tax collected by region and how it was split among funds, Q1 2024 to Q3 2026 | Graphics 2 and 3, FC2 |
| Comptroller of Maryland open data, [Cannabis Tax data set](https://www.marylandcomptroller.gov/reports/open-data/data-sets/cannabis-tax.html), FY2024 to FY2027 (4 CSVs) | Tax collected by region and how it was split among funds, to the cent, Q3 2023 to Q3 2026 (no April to June 2025) | Corrections to three numbers in the reports (see Data anomalies); graphic 3 |
| Maryland Cannabis Administration, Public Information Act response REQ-2026-0202 (emailed Dec. 4, 2026) | Monthly sales at Social Equity vs. other dispensaries, Sept. 2025 to Oct. 2026 | Graphic 4 |
| Maryland Cannabis Administration bi-weekly certified patient charts, 2021 to Jan. 2024 (Internet Archive copies: [2021 chart](<https://web.archive.org/web/20240704170045/https://cannabis.maryland.gov/Documents/2021_PDF_Files_/Certified%20Patient%20Count%20(bi-weekly)/commision_stats_patients%20(mid-Dec).pdf>), [2022 chart](https://web.archive.org/web/20240709145532/https://cannabis.maryland.gov/Documents/2022_PDF_Files/Patient%20Stats/commision_stats_patients_Bi-weekly_Dec15.pdf), [2023 chart](https://web.archive.org/web/20240709145529/https://cannabis.maryland.gov/Documents/2023%20_PDF_Files/Retail%20Sales%20Data/December%202023/Patient_Bi-weekly_count-12-15-2023.pdf), [Jan. 1, 2024 chart](https://web.archive.org/web/20240709145526/https://cannabis.maryland.gov/Documents/2024_PDF_Files/certified_patient_count/Patient_Bi-weekly_count-01-01-2024.pdf)) | Certified patients, July 2021 to Jan. 2024 | FC3 |
| [Medical Cannabis Commission licensed dispensary list, Jan. 31, 2022](https://web.archive.org/web/20220211153415/https://mmcc.maryland.gov/Documents/2022_PDF_Files/Industry%20Directory/dispensary_lists20220131.pdf) (Internet Archive copy) | Medical dispensaries before legalization | FC4 |

The Q3 and Q4 2023 Comptroller reports were downloaded from the Internet Archive. The PIA response has no public link.

## How to rerun the analysis

1. Analysis was run in R, the following packages are required: `"tidyverse", "janitor", "readxl", "lubridate", "scales"`
2. Open `marijuanamaryland.rmd` in RStudio. The file reads from `Input/` and writes to `Output/`.
3. Run the chunks in order, 1 through 14 (Run All works).
4. The graphics' data files appear as CSVs in `Output/`.

## What's in each folder

| Path | What it is |
| --- | --- |
| `marijuanamaryland.rmd` | The whole analysis: reads the sources, checks the story's numbers, writes the graphics' data |
| `Input/source_list.csv` | Every source file, with its dates, link and where it's saved |
| `Input/MCA Dashboard Data Download - OCT 2026.xlsx` | Maryland Cannabis Administration dashboard download |
| `Input/maryland quarterly cannabis update/` | The 13 Comptroller reports, numbered 01 to 13 by quarter |
| `Input/maryland_quarterly_cannabis_update.xlsx` | Every number from the 13 reports, typed out and checked by hand, in three sheets: "maryland_quarterly_cannabis_upd" (as printed; the three wrong numbers in red), "Corrected_maryland" (the same, with those three replaced from the open data, in blue; this is the sheet the Rmd reads) and "Data inconsistencies recheck" (works through the Q1 2026 math) |
| `Input/comptroller open data/` | The Comptroller's open data CSVs, FY2024 to FY2027, numbered 01 to 04 |
| `Input/email_from_mca_12.4.26/` | The Public Information Act response: cover letter, sales PDF and an exact CSV copy of its table |
| `Input/mca certified patient counts/` | The four bi-weekly certified patient charts |
| `Input/certified patient totals.xlsx` | The patient counts from those charts, typed out by hand |
| `Input/archived dispensary list/` | The Jan. 31, 2022 dispensary list (PDF) and a CSV made from it. This list is notably from before recreational marijuana was legalized in Maryland. This list, maintained by the Maryland Medical Cannabis Commission, shows all licensed dispensaries at the time. This was compared to the current dispensary data file which shows its earliest dispensaries licensed the day that recreational cannabis was legalized, July 1, 2023. This comparison by business name was a computational way of getting a rough number of how many licensees immediately were licensed to sell recreational cannabis on day 1. |
| `Output/` | Everything the Rmd writes: the graphics' data files |

## Data anomalies

The Comptroller's reports contain a few numbers that don't add up. The graphics use the numbers as printed in the reports, except three that were corrected with the Comptroller's open data. Further detail is fully broken down in the Data Anomalies Write Up.

&#32;Data anomalies write-up: [`data_anomalies.md`](https://github.com/dlanderm-dal/marijuana_md/blob/main/data_anomalies.md)
