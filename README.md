# ASX Company Performance: SQL Analysis

A PostgreSQL project comparing the profitability, growth and dividends of 12 large ASX-listed companies over five financial years.

## Questions
1. Which companies turn the most revenue into profit?
2. Which earn the best return on shareholders' equity?
3. Who has grown revenue fastest?
4. How much of their profit do they pay out as dividends?

## Data
- **Source:** LSEG [and any other source, e.g. company annual reports]
- **Coverage:** 12 companies, 8 sectors, 60 company-year rows
- **Units:** A$ millions
- **Years:** financial years 2022 to 2026, except Rio Tinto and Woodside (2021 to 2025)


## Tables
| Table | One row per | Key |
|---|---|---|
| `companies` | company | `ticker` |
| `financials` | company and year | `ticker`, `year` |
| `grouped_data` | company and year, with name and sector | `ticker`, `year` |

## Data cleaning
- Removed empty columns and tidied column and company names
- Checked for duplicate company-year rows
- Replaced dividend figures that were inconsistent with company profits
- Excluded companies with missing values in any year (ANZ, NAB, Transurban, Westpac), leaving five complete years for each company
- Kept genuine losses (Goodman Group 2024, CSL 2026)

## Key findings
1. Woodside Energy had the highest growth YoY percentage in the last 5 years, at +161.48% from 2021 to 2022. 
2. Woolworths had the highest payout percentage in the last 5 years, in 2024 the payout being 1628.7%.
3. Goodman Group having the highest net margin in the last 5 years, in 2022 at 163.21%. 

<img width="1183" height="320" alt="image" src="https://github.com/user-attachments/assets/d3ee6f4e-9272-46a9-a8aa-98a31e6f0eac" />

## Limitations
- Five of the eight sectors contain only one company, so results describe companies, not sectors.
- Financial year-ends differ, so the same year can cover different months.
- Bank revenue is not directly comparable with other companies' revenue.
- Only large companies are included, so this does not represent the whole ASX.


## Skills used
Joins, aggregation, data validation, [window functions, CTEs]

## Author
Ali Ghareebdost| www.linkedin.com/in/ali-seraj-ghareebdost

*For educational purposes only. Not financial advice.*
