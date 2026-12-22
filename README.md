# Retail Profitability: Management KPI Dashboard

A Power BI dashboard for a **simulated** retail profitability project. All data is synthetic practice data and does not describe a real business or customer.

![Dashboard (an earlier version of the page)](Screenshot%202026-12-22%20152515.png)

*The screenshot shows an earlier layout: month order and filters have since changed.*

## Files
| File | What it is |
|---|---|
| [Retail profitability dashbord.pbix](Retail%20profitability%20dashbord.pbix) | Power BI dashboard (output) |
| [retail-sales-raw.csv](retail-sales-raw.csv) | Supplied practice data (input) |
| [dashboard-validation.xlsx](dashboard-validation.xlsx) | Net sales reconciliation |
| [validation-results.csv](validation-results.csv) | Test log for a companion web version (see Validation) |
| `Screenshot ...png` | Dashboard and reconciliation screenshots |

## How to use
1. Download the `.pbix` file and open it in Power BI Desktop.
2. Filter with the **Month** and **Region** slicers.
3. Use **Clear all slicers** to reset.

The data is stored in the file. To refresh it, set the path to the CSV under **Home > Transform data > Sales > Source**.

## Key results (all months and regions)
| KPI | Value |
|---|---|
| Net sales | 716,540.00 |
| Gross profit | 251,428.17 |
| Gross margin | 35.09% |
| Return rate | 8.00% (40 of 500 orders) |

Amounts are in currency units; the data names no currency. Dated orders run from 1 January to 30 May 2026.

## Steps
Raw CSV (525 rows) → remove identical duplicates → tidy category names → mark invalid dates as `Undated` → calculate measures → reconcile totals.

## Definitions
- **Net sales:** quantity × unit price, for orders not returned.
- **Gross profit:** net sales minus quantity × unit cost, for orders not returned.
- **Gross margin:** gross profit ÷ net sales.
- **Return rate:** returned orders ÷ all orders.

## Assumptions and data decisions
| Issue | Decision |
|---|---|
| 25 identical repeated rows | Counted once |
| Category names with extra spaces or different case | Combined into four categories |
| 8 orders without a unit price | Counted in orders and return rate, not in money |
| 10 orders with an invalid date | Kept in totals, shown as `Undated` |
| Returned orders | Assumed refunded and put back in stock |

## Validation
`dashboard-validation.xlsx` compares net sales calculated by spreadsheet formulas with values from a companion web version of the dashboard, for all data, each region, each month and March 2026 + North. All 12 rows pass.

`validation-results.csv` records tests run on that web version, which is not in this repository. Its evidence paths refer to files that are not included. These tests were not run on the Power BI file.

## Limitations
- Not reconciled to Task 02, because no Task 02 output was supplied.
- If returned goods were written off instead of restocked, gross margin would be 30.00%.
- Gross profit excludes overheads, shipping and return handling.
- Five months of data is not enough to judge seasonality.
