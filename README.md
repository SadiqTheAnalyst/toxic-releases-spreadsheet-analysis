# Toxic Releases Analysis in Google Sheets

## Overview
An analysis of 21 industrial facility records of toxic releases, built in Google Sheets.
The key finding is about data quality: more than half of the release values were stored as text, so standard totals and averages understated the real releases.

## Dataset
- 21 facility records, 8 columns: YEAR, FACILITY_NAME, CITY, COUNTY, STATE, CHEMICAL, UNIT_OF_MEASURE, TOTAL_RELEASES
- Format: Toxics Release Inventory style, releases in pounds

## Data quality issues found
| Issue | Detail |
|---|---|
| Text in a numeric column | 11 of 21 TOTAL_RELEASES cells: nine "##", "three thousand", "zero" |
| Unusable YEAR column | 19 cells hold "#", one is 0, one is blank |
| Wrong data type | One CHEMICAL entry is the number 7 |
| Missing value | One blank COUNTY |
| Duplicate record | ZINPRO CORP appears twice |
| Merged cells | Header cells merged, hiding a column header |

## Method
1. Checked each column's data type with TYPE, ISNUMBER, ISTEXT and COUNT vs COUNTA
2. Highlighted non-numeric cells with conditional formatting
3. Filtered California facilities with COUNTIF and a row-highlighting rule
4. Formatted for readability: wrapped text, resized columns, frozen header row
5. Calculated totals and statistics with SUM, AVERAGE, COUNTA, MAX, MIN and INDEX/MATCH
6. Estimated cleanup cost at $0.50 per lb, using an assumption cell

## Results
| Measure | Value |
|---|---|
| Reporting points | 21 |
| California facilities | 1 (57 lb of aluminium) |
| Recorded total release | 184 lb |
| Average per numeric record | 18.40 lb |
| Total ÷ all records | 8.76 lb |
| Estimated cleanup cost | $92 |
| Highest recorded release | 93 lb |
| Lowest recorded release | 0 lb (4 records) |

## Key insight
These figures only cover the 10 numeric entries. "Three thousand" alone is 3,000 lb, so the real total is far higher than 184 lb and the cleanup cost far above $92.
Mixed data types do not produce errors, only wrong answers.

## Files
- `Using_data_in_spreadsheets_completed.xlsx`: completed workbook with live formulas
- `images/`: before and after screenshots

## Skills demonstrated
Data type validation, data quality checks, conditional formatting, spreadsheet formulas, data storytelling, Google Sheets
