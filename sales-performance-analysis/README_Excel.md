# Sales Performance Analysis — Excel

Part of the **Sales Performance Analysis** portfolio project (Phase 1: Data Analysis Foundations).
Built from `superstore_flat.xlsx` — a flat, joined export of the normalized SQL tables (`orders` + `customers` + `products`).

## Workbook structure

| Sheet | Contents |
| --- | --- |
| `KPI Summary` | 5 headline KPIs (see below) |
| `Data` | Raw flat data as an Excel Table (`SalesData`), with an added Profit Margin column |
| `By Region` | Sales, profit, and margin by region |
| `By Category` | Sales, profit, and margin by category/sub-category, plus category rollup for charting |
| `Monthly Trend` | Sales and profit by month, plus line chart |
| `Top Customers` | Top 10 customers by total sales |

## KPIs

| Metric | Value |
| --- | --- |
| Total Revenue | $2,297,354 |
| Total Profit | $286,398 |
| Order Count | 5,009 |
| Average Order Value | $458.65 |
| Overall Profit Margin | 12.47% |

All KPIs are formulas referencing the `SalesData` table, so they recalculate automatically if the source data changes.

## Key design choices

- **Data kept as an Excel Table** (not a plain range) — this makes structured references (`SalesData[sales]`) possible and keeps pivot/formula sources dynamic as rows are added.
- **Order Count uses a distinct count**, not a plain row count, since each order can have multiple product line items (`COUNTA(UNIQUE(...))` or `SUMPRODUCT(1/COUNTIF(...))` depending on Excel version).
- **Profit Margin calculated at the row level** (`=Profit/Sales`) as well as summarized at the region/category level, so it's available for both granular and aggregate views.

## Charts

- **Line chart** — monthly sales trend (`Monthly Trend` sheet)
- **Bar chart** — sales by category (`By Category` sheet)

## Lesson learned (worth noting for future projects)

Early versions of this workbook were repeatedly saved as `.csv` instead of `.xlsx`, which silently stripped all sheets, pivot tables, and charts down to a single flat sheet on every save — since CSV can only hold one sheet and no formatting/objects. Always confirm the file extension is `.xlsx` (via **Save As**) before building out multi-sheet work.

## Files

- `Sales_Performance_Analysis.xlsx` — the workbook described above
