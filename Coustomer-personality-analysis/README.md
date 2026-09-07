# Project 2: Customer Data Cleanup & Analysis (Power Query)

Cleaning and analyzing a real-world customer marketing dataset using Power Query in Excel — from a raw, tab-delimited export to a structured dataset with a supporting dashboard.

## Dataset

**Source:** [Customer Personality Analysis](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis) (Kaggle)

2,240 customer records from a company's marketing campaign data, including demographics, purchase history across six product categories, and campaign response history.

## The Problem

The raw file (`marketing_campaign.csv`) is **tab-separated**, not comma-separated — opening it directly in Excel collapses all 29 fields into a single column. Beyond the delimiter issue, the dataset carried several real data-quality problems typical of a CRM export:

- 29 missing `Income` values
- Inconsistent categorical labels in `Marital_Status` (joke/junk entries: `"YOLO"`, `"Absurd"`, `"Alone"`)
- A non-standard education label (`"2n Cycle"`) sitting alongside standard levels
- `Dt_Customer` stored as text in day-month-year format, which Power Query's default locale misreads
- Two constant-value columns (`Z_CostContact`, `Z_Revenue`) carrying no analytical signal
- Two related columns (`Kidhome`, `Teenhome`) that are more useful combined

## Cleaning Steps (Power Query)

| Step | Action | Rationale |
|---|---|---|
| Import | Set delimiter to Tab | Raw file uses tabs, not commas |
| `Marital_Status` | Merged `"YOLO"` → `"Single"`; mapped `"Absurd"` → `"Other"` | Preserve unusual entries as a distinct, honest category rather than silently deleting them |
| `Income` | Filled 29 nulls with the column **median** (51,381.5) | Median avoids distortion from high-income outliers; filling (vs. dropping) keeps those 29 customers usable in later groupings |
| `Dt_Customer` | Changed type using **Locale: English (UK)** | Source dates are day-month-year; default locale misparses them as month-day-year |
| `Education` | Merged `"2n Cycle"` → `"Master"` | European "2nd cycle" study roughly maps to Master's-level education |
| `Kidhome` + `Teenhome` | Combined into new `Children` column | Simplifies household-size analysis; originals retained |
| `Z_CostContact`, `Z_Revenue` | Removed | Identical value across all 2,240 rows — no analytical value |
| `Mnt*` columns | Renamed to `Spend*` (e.g. `MntWines` → `SpendWines`) | Clearer, consistent naming convention |
| `Income` | Added conditional `IncomeTier` column (Low / Mid / High) | Enables tiered customer segmentation |

## Additional Transformations

- **Group By** — average income and customer count by education level (verifies cleanup and reveals income-by-education patterns)
- **Unpivot** — reshaped the six `Spend*` columns into a long `Category` / `Amount` format (2,240 → 13,440 rows) to support category-level charting

## Dashboard

Three charts built from PivotTables on the cleaned data:

1. **Total Spend by Category** (bar) — Wine leads at ₦680,816 in total spend, more than 1.8× the next-highest category (Meat, ₦373,968)
2. **Average Income by Education** (column) — PhD holders average the highest income (₦56,096); Basic education sits well below the other tiers (₦20,306)
3. **Customer Count by Income Tier** (pie) — Mid-tier dominates (1,183 customers), with Low (549) and High (508) roughly split for the remainder

## Tools

Excel · Power Query · PivotTables · PivotCharts

## Key Takeaways

- Real exports rarely fail loudly — a tab-delimited file that "looks broken" is a more common failure mode than a corrupted file
- Deciding *how* to handle missing/odd values (fill vs. drop vs. relabel) is a judgment call that should be documented, not just executed
- Reshaping data (unpivot) is often a prerequisite step for charting, not just a cleanup technique

---
*Part of an ongoing data analytics portfolio. See also: [Project 1 — Excel Retail Analysis](#), [BlinkIT Power BI Dashboard](#)*
