# Retail Sales Summary — February 2011

Excel analytics project using **SUMIF, COUNTIF, and SUMIFS** on a real, unmodified slice of transaction data — no synthetic or pre-cleaned data used.

## Data Source

- **Dataset:** [Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail) — UCI Machine Learning Repository (Chen, 2015), licensed CC BY 4.0
- **Scope:** February 2011, one full calendar month
- **Rows:** 27,707 real transaction line items
- **Columns:** InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country, Revenue *(calculated: Quantity × UnitPrice)*

## What This Covers

**1. Country Summary** — Total Revenue, Line Item Count, Average Revenue per Line, and % of Total, for each of 24 countries.

**2. Data Quality Metrics** — auditing the raw export for real issues:
| Metric | Value |
|---|---|
| Rows missing CustomerID | 7,344 |
| Cancelled orders (InvoiceNo starts with "C") | 475 |
| Total value of returns (Quantity < 0) | –£25,569.24 |

**3. SUMIFS (multi-condition aggregation)**
```
UK revenue, excluding returns:
=SUMIFS(Transactions[Revenue], Transactions[Country], "United Kingdom", Transactions[Quantity], ">0")
→ £430,027.95
```

**4. Visualization** — revenue by country, and a second chart with the UK excluded so the rest of the distribution is visible.

![Total revenue by country](chart_all_countries.png)
![Total revenue by country, excluding UK](chart_excl_uk.png)

## Key Findings

- UK accounts for **81.97%** of February revenue (£408,247.91 of £498,062.65)
- **Netherlands** is the largest non-UK market (£22,932.11) — more than double the next closest
- Returns are concentrated in the UK, EIRE, and Germany; several countries had zero returns for the month
- **26.5%** of rows are missing a CustomerID — would need resolving before any customer-level (e.g. cohort/retention) analysis

## Skills Demonstrated

- `SUMIF` / `COUNTIF` — single-condition aggregation
- `SUMIFS` — multi-condition aggregation across columns
- `COUNTBLANK` — data quality auditing
- Wildcard criteria (`"C*"`) for pattern matching on encoded identifiers
- Structured Table references, and diagnosing `[#All]` row-misalignment errors
- Chart construction with a deliberate second view to correct for outlier skew

---
Part of a 15-project Excel/Power Query/Power Pivot curriculum. Portfolio: [github.com/AjalaBolu](https://github.com/AjalaBolu)
