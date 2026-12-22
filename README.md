# Retail profitability: management KPI dashboard (simulated)

All data is synthetic practice data. It does not describe a real business or customer.

## Open it
Double-click `output/dashboard.html` (any current browser; no install, server or internet needed).
Choose a Month and Region; **Reset filters** returns to all data. **Load another CSV** tests a different file with the same eight columns.

## Files
| Path | What it is |
|---|---|
| `input/` | Supplied data, data dictionary and the two supplied validation templates (unchanged copies) |
| `src/template.html`, `src/build.py` | Dashboard source; the build embeds the raw CSV |
| `src/validate.py` | Independent pandas recalculation, browser tests, evidence files |
| `output/dashboard.html` | The dashboard |
| `output/clean_orders.csv` | The 500 orders after de-duplication and category clean-up |
| `output/data_exceptions.csv` | Each duplicate, blank price and invalid date, with line number |
| `evidence/` | `validation-results.csv`, `dashboard-validation.xlsx`, `test-log.txt`, screenshots, test input files |

## Power BI version
`Retail_profitability_dashbord.pbix` (Power BI Desktop) uses the same cleaning steps and KPI definitions, with a `Sales` table of 500 orders.
The data is stored in the file. To refresh it, set the CSV path under Home > Transform data > Sales > Source.
The tests in `evidence/` were run on the web dashboard, not on the Power BI file.

## Reproduce
Python 3 with `pandas`, `openpyxl`, `playwright`; then `playwright install chromium`.

    python3 src/build.py
    python3 src/validate.py

Original to output: raw CSV → identical rows removed → categories trimmed and capitalised → invalid dates marked Undated → KPIs calculated in the browser → compared with pandas and spreadsheet formulas.

## Results (all months, all regions; 2026-01-01 to 2026-05-30 for dated orders)
| KPI | Value |
|---|---|
| Net sales | 716,540.00 CU |
| Gross profit | 251,428.17 CU |
| Gross margin | 35.09% |
| Return rate | 8.00% (40 of 500 orders) |

## Definitions and assumptions
These are my choices; the supplied files do not define them.

- **Net sales** = quantity × unit price, for orders not returned. There is no discount or tax field.
- **Gross profit** = net sales − quantity × unit cost, for orders not returned.
- **Gross margin** = gross profit ÷ net sales, calculated from totals (not an average of order margins).
- **Return rate** = returned orders ÷ all orders (by order count, not units or value).
- A return is assumed to refund the sale and put the goods back in stock.
- Currency is not named, so amounts are shown as currency units (CU). "Units" on the first card means units sold and not returned.

## Data decisions
| Issue | Found | Decision |
|---|---|---|
| Identical repeated rows | 25 | Counted once. Without this, net sales would read 753,460.00 |
| Category spelling (`home `, `office `, etc.) | some rows | Trimmed and capitalised into four categories |
| Blank unit price | 8 orders | Not guessed. Counted in orders and return rate, left out of money and units |
| Date `invalid-date` | 10 orders | Kept in All months and under Undated; not on the trend line |

## Filter behaviour
KPI cards and category margin follow both filters. The monthly trend follows Region and shades the chosen month. The regional comparison follows Month and highlights the chosen region.

## Validation
See `evidence/validation-results.csv` (8 cases with expected, observed and evidence). All 35 Month × Region combinations were compared for net sales, gross profit, margin, return rate and order count, with a 0.01 tolerance.
The workbook's `Template` sheet calculates expected net sales with live `SUMIFS` formulas over `CleanData`.

## Limitations
- **Not reconciled to Task 02:** the brief asks for this, but no Task 02 output was supplied. The reconciliation is against a separate recalculation from the same raw file. It confirms the arithmetic and filters, not that the definitions match Task 02's.
- The pandas check and the dashboard were written by the same author with the same rules, so a wrong assumption would appear in both.
- If returned goods were written off instead of restocked, gross profit would be 214,994.48 CU (30.00% margin), 36,433.69 lower.
- Gross profit excludes overheads, shipping and return handling.
- Five months of data: not enough to judge seasonality.
- The CSV loader handles simple comma-separated files only (no quoted fields containing commas).
- "Month and region slicers" are drop-down filters in the web dashboard and slicers in Power BI.
- Tested in headless Chromium only.
