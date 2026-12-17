# Data anomalies in Maryland Comptrollers Reports

Dec 10, 2026 · @David

## Several anomalies were identified in the comptrollers reports on the allocation of the Marijuana tax revenue. These anomalies were brought to the attention of the State Comptroller’s office for correction or clarification. The comptrollers office responded with by citing the proper numbers and substantiating them with raw data available publicly on the open data portal.

## CNS reviewed the datasets on the open data portal and the only changes identified were the anomalous numbers except corrected. This supports the theory that the 3 anomalous values on the on the comptrollers reports/press releases were indeed errors.

## According to a statement from the comptrollers office, the press release and two reports are currently being updated with the correct figures. \
\
These anomalies pertain to the graphic detailing where Marijuana tax funds have been allocated to.

## \
PART 1: Q1 2026\
The two documents

- **The report:** [Maryland Quarterly Cannabis Update Q1 January - March 2026](https://www.marylandcomptroller.gov/content/dam/mdcomp/md/cannabis/reports/cannabis-update-q1-2026.pdf), Comptroller of Maryland, dated June 15, 2026
- **The press release:** [Comptroller of Maryland press release on January-March 2026 cannabis tax revenue](https://www.marylandcomptroller.gov/content/dam/mdcomp/md/media/2026/06-16-2026-maryland-collects-26-million-in-cannabis-tax-revenue-from-january-to-march.pdf), June 16, 2026

All amounts are rounded to the nearest dollar.

## How the money is split up, step by step

**Step 1: the money that came in**

- Cannabis tax collected, January to March 2026: **[$26,196,646](https://www.marylandcomptroller.gov/content/dam/mdcomp/md/cannabis/reports/cannabis-update-q1-2026.pdf)**

**Step 2: take out the General Fund's first share**

- The tax is 12%. 3 of those 12 points go to the state's General Fund. 3 ÷ 12 = one quarter.
- $26,196,646 × 1/4 = **$6,549,162** to the General Fund

**Step 3: take out the two fixed budgets**

- Maryland Cannabis Administration: **$7,476,323**
- Department of Social and Economic Mobility: **$5,331,359**

**Step 4: what's left to split up ("net to distribute")**

```
  $26,196,646   money that came in
-  $6,549,162   General Fund's first share
-  $7,476,323   Maryland Cannabis Administration
-  $5,331,359   Social and Economic Mobility
-------------
   $6,839,802   left to split up
```

However instead of **$6,839,802, **the number listed is** [$9,969,063](https://www.marylandcomptroller.gov/content/dam/mdcomp/md/cannabis/reports/cannabis-update-q1-2026.pdf).**

All the proceeding numbers are supposed to be percentages of this leftover number. Taking percentages of the incorrect number, [$9,969,063](https://www.marylandcomptroller.gov/content/dam/mdcomp/md/cannabis/reports/cannabis-update-q1-2026.pdf), does not mathematically equal the numbers listed in the report. This could be due to an error or a budgetary anomaly. Given the numbers in the graphics are simply based on the summation of the reported allocated numbers, this error does not affect the report.

**Step 5: split what's left by percentage**

- Community Reinvestment and Repair Fund, 35%: $6,839,802 × 0.35 = **$2,393,931 (the number that is listed in the report)**
- Counties and municipalities, 5%: $6,839,802 × 0.05 = **$341,990 (the number that is listed in the report)**
- Cannabis Public Health Fund, 5%: $6,839,802 × 0.05 = **$341,990 (the number that is listed in the report)**
- Cannabis Business Assistance Fund, 5%: $6,839,802 × 0.05 = **$341,990 (the number that is listed in the report)**
- The rest back to the General Fund, 50%: $6,839,802 × 0.50 = **$3,419,901 (the number that is listed in the report)**

**Step 6: check that everything adds back up**

- That matches the money that came in.

```
   $6,549,162   General Fund's first share
   $7,476,323   Maryland Cannabis Administration
   $5,331,359   Social and Economic Mobility
   $2,393,931   Community Reinvestment and Repair Fund
     $341,990   Counties and municipalities
     $341,990   Cannabis Public Health Fund
     $341,990   Cannabis Business Assistance Fund
+  $3,419,901   the rest back to the General Fund
-------------
  $26,196,646   same as the money that came in
```

If the funds had been allocated from the report's listed $9,969,063:

- 35% to the Community Reinvestment and Repair Fund: $9,969,063 × 0.35 = $3,489,172 (report says $2,393,931)
- 5% to counties: $9,969,063 × 0.05 = $498,453 (report says $341,990)
- 50% back to the General Fund: $9,969,063 × 0.50 = $4,984,532 (report says $3,419,901)

Every fund amount the report prints matches $6,839,802, not $9,969,063. So the money was split correctly, and only the "net to distribute" line is wrong.

From the Comptroller’s office: “The correct figure for the Q1 January to March 2026 “Net to Distribute” is $6,839,803 (or $6,839,802.84 to be exact).”

**Where to find it in the Comptroller’s open data**

- **File:** [FY2026 Cannabis Tax Summary](https://www.marylandcomptroller.gov/content/dam/mdcomp/md/open-data/cannabis/fy2026-cannabis-tax-summary.csv), Comptroller of Maryland open data
- **On GitHub:** `Input/comptroller open data/03. fy2026-cannabis-tax-summary.csv`
- **Cell:** H36 (row 36: “Net to Distribute”, Sub-Total, January to March 2026) = **$6,839,802.84**, which rounds to $6,839,803

## Problem 2: the press release and the report disagree by $1,000

- Department of Social and Economic Mobility in the report: **$5,331,359**
- Department of Social and Economic Mobility in the press release: **$5,332,359**
- Difference: **$1,000**

If the press release's number were right, step 4 would change:

- $26,196,646 − $6,549,162 − $7,476,323 − $5,332,359 = **$6,838,802**

And so would every fund in step 5:

- 35% to the Community Reinvestment and Repair Fund: $6,838,802 × 0.35 = $2,393,581 (both documents say $2,393,931, $350 more)
- 5% to counties: $6,838,802 × 0.05 = $341,940 (both documents say $341,990, $50 more)
- 50% back to the General Fund: $6,838,802 × 0.50 = $3,419,401 (both documents say $3,419,901, $500 more)

Adding up everything the press release says went out:

- $6,549,162 + $7,476,323 + $5,332,359 + $2,393,931 + $341,990 + $341,990 + $341,990 + $3,419,901 = **$26,197,646**
- That's $1,000 more than came in ($26,196,646). So the press release's $5,332,359 doesn't fit its own numbers, and the report's $5,331,359 does.
- Whether this press release's number was accurate or not, this reporting is based on the comptrollers reports.

From the Comptroller’s office: “The correct figure for Q1 January to March 2026 for the Maryland Department of Social and Economic Mobility is $5,331,359.”

This number was not listed in the open dataset for FY 2026

## PART 3:\
Problem 3: a potential typo in the Q4 2025 report

- **The report:** [Maryland Quarterly Cannabis Update Q4 2025](https://www.marylandcomptroller.gov/content/dam/mdcomp/md/cannabis/reports/cannabis-update-q4-2025.pdf), Comptroller of Maryland

What's left to split up ("net to distribute"), as printed in the report: **$13,252,533**

Split by percentage:

- Community Reinvestment and Repair Fund, 35%: $13,252,533 × 0.35 = **$4,638,387** (the number listed in the report)
- Counties and municipalities, 5%: $13,252,533 × 0.05 = **$662,627** (the number listed in the report)
- Cannabis Public Health Fund, 5%: $13,252,533 × 0.05 = **$662,627** (the number listed in the report)
- Cannabis Business Assistance Fund, 5%: $13,252,533 × 0.05 = **$662,627** (the report instead lists **$626,267**)
- The rest back to the General Fund, 50%: $13,252,533 × 0.50 = **$6,626,267** (the number listed in the report)

The three 5% funds should all be the same. The Business Assistance Fund's allocated amount happens to have the same digits as its expected allocation except two digits are swapped.\
It is unclear if this is an error however this article will use the reported number as if it were correct.

```
   $662,627   what it should be
-  $626,267   what the report lists
-----------
    $36,360   missing from the report
```

From the Comptroller’s office: “The correct figure for Q4 October to December 2025 for the Cannabis Business Assistance Fund is $662,627.”

**Where to find it in the Comptroller’s open data**

- **File:** [FY2026 Cannabis Tax Summary](https://www.marylandcomptroller.gov/content/dam/mdcomp/md/open-data/cannabis/fy2026-cannabis-tax-summary.csv), Comptroller of Maryland open data
- **On GitHub:** `Input/comptroller open data/03. fy2026-cannabis-tax-summary.csv`
- **Cell:** H51 (row 51: “5% To Cannabis Business Assistance Fund”, Allocation, October to December 2025) = **$662,626.65**, which rounds to $662,627

## PART 4:\
Problem 4: Net to General Fund in the Q3 2026 report

- **The report:** [Maryland Quarterly Cannabis Update Q3 2026](https://www.marylandcomptroller.gov/content/dam/mdcomp/md/cannabis/reports/cannabis-update-q3-2026.pdf), Comptroller of Maryland, dated 12/2026

Cannabis tax collected, July to September 2026: **$29,249,933**

Split up, as printed in the report:

- 3% General Fund distribution: $29,249,933 × 1/4 = **$7,312,483** (the number listed in the report)
- Maryland Cannabis Administration: **$7,334,547** (the number listed in the report)
- Department of Social and Economic Mobility: **$2,228,451** (the number listed in the report)
- Net to distribute: $29,249,933 − $7,312,483 − $7,334,547 − $2,228,451 = **$12,374,452** (the number listed in the report)
- Community Reinvestment and Repair Fund, 35%: $12,374,452 × 0.35 = **$4,331,058** (the number listed in the report)
- Comptroller Administration Cost: **$0** (the number listed in the report)
- Counties and municipalities, 5%: $12,374,452 × 0.05 = **$618,723** (the number listed in the report)
- Cannabis Public Health Fund, 5%: $12,374,452 × 0.05 = **$618,723** (the number listed in the report)
- Cannabis Business Assistance Fund, 5%: $12,374,452 × 0.05 = **$618,723** (the number listed in the report)
- The rest back to the General Fund, 50%: $12,374,452 × 0.50 = **$6,187,226** (the report instead lists **$13,499,709**)

The listed $13,499,709 is the 50% share plus the 3% share, which the report already lists on its own line:

```
   $6,187,226   the rest back to the General Fund (50%)
+  $7,312,483   3% General Fund distribution
-------------
  $13,499,709   what the report lists
```

Adding up everything the report lists:

```
   $7,312,483   3% General Fund distribution
   $7,334,547   Maryland Cannabis Administration
   $2,228,451   Social and Economic Mobility
   $4,331,058   Community Reinvestment and Repair Fund
           $0   Comptroller Administration Cost
     $618,723   Counties and municipalities
     $618,723   Cannabis Public Health Fund
     $618,723   Cannabis Business Assistance Fund
+ $13,499,709   Net to General Fund, as listed
-------------
  $36,562,417   $7,312,484 more than came in ($29,249,933)
```

With $6,187,226 on the last line instead, the lines add up to $29,249,934, $1 over from rounding.

This reflects a change in how the last number is calculated. In previous reports the “net to general fund” line was the leftover from the money to be distributed after the other percentages were removed. The 3% (or 1/4 of the 12% tax revenue) off the top was listed on its own line; in this report it is listed on its own line and also added into the “net to general fund” line. The Comptroller’s open data for this quarter still uses the earlier calculation: $6,187,225.93, the 50% share alone

**Where to find it in the Comptroller’s open data**

- **File:** [FY2027 Cannabis Tax Summary](https://www.marylandcomptroller.gov/content/dam/mdcomp/md/open-data/cannabis/fy2027-cannabis-tax-summary.csv), Comptroller of Maryland open data
- **On GitHub:** `Input/comptroller open data/04. fy2027-cannabis-tax-summary.csv`
- **Cell:** H16 (row 16: “Net to General Fund”, Allocation, July to September 2026) = **$6,187,225.93**, which rounds to $6,187,226

These numbers were published after the Comptroller’s office was contacted. Given the Comptroller’s office identified the open data sheets as “the actual data sets on the cannabis tax” this number was assumed to be an inconsistency and the open data set number was used.

## How these anomalies are handled in the repo:

The numbers from the comptroller reports are input into [maryland_quarterly_cannabis_update.xlsx](https://github.com/dlanderm-dal/marijuana_md/blob/main/Input/maryland_quarterly_cannabis_update.xlsx). The anomalous numbers were highlighted in red, then corrected on a separate sheet within the xlsx, Corrected_maryland, and highlighted in blue. This sheet was what was brought into the R code.
