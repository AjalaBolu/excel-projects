# UK Police Crime Data Merge

Project 5 of my Excel analytics curriculum: **Multi-Source Data Merge**.

13 monthly street-level crime files from [data.police.uk](https://data.police.uk/) (Sussex Police, September 2025 to September 2026) are appended into one clean table with Power Query, then summarized with PivotTables, charts and slicers.

**Result:** 184,709 records, 11 columns, one refreshable query.

## What this project shows

- Appending many files at once with Power Query's **From Folder** connector, so a new month is picked up by dropping a CSV into a folder and refreshing
- Cleaning inside Power Query: removing columns, setting types, relabelling categories, adding derived columns
- Checking the merge afterwards: row counts per month, nulls, outliers and repeated rows
- Summarizing with PivotTables, charts and slicers

## Data

- **Source:** [data.police.uk](https://data.police.uk/data/), street-level crime
- **Licence:** [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/)
- **Coverage:** Sussex Police only, 13 monthly CSVs, September 2025 to September 2026
- **Raw size:** 12 columns per file; between about 12,000 and 17,300 rows per month

## Files

```
uk_crime_merge/
├── raw/            13 monthly CSVs, exactly as downloaded
├── cleaned.xlsx    merged table, PivotTables, charts and slicers
├── Findings.docx   write-up of the merge, data quality notes and findings
└── README.md
```

`cleaned.xlsx` has three sheets: `Combined` (the merged table), `pivot-table` and `pivot-charts`.

## What the Power Query does

1. Reads every CSV in `raw` and applies the same transformation to each file
2. Removes `Source.Name`, `Crime ID`, `Falls within` and `Context`
3. Sets `Month` as a date. The source only holds a year and month, so every value shows as the first of the month
4. Renames `Last outcome category` to `Outcome` and relabels "Investigation complete; no suspect identified" as "No suspect identified"
5. Adds `Year` and `Month Name` from `Month`

## Columns in the final table

| Column | Description |
| --- | --- |
| Month | Month of the record, as a date (first of the month) |
| Reported by | Police force that reported the record |
| Longitude, Latitude | Anonymised coordinates; blank when the location is "No Location" |
| Location | Approximate place, e.g. "On or near Supermarket" |
| LSOA code, LSOA name | Census small area (Lower layer Super Output Area) |
| Crime type | One of 14 categories |
| Outcome | Last recorded outcome. Blank for all anti-social behaviour records |
| Year | Year taken from Month |
| Month Name | Month name taken from Month |

## How to refresh with a new month

1. Download the new month's CSV from [data.police.uk](https://data.police.uk/data/) for the same force
2. Drop it into `raw`
3. In Excel, go to **Data → Refresh All**

The query currently points at a folder on my computer. If you clone this project, update the path first: **Data → Queries & Connections**, right-click the `raw` query, choose **Edit**, and change the folder path in the `Source` step.

## Data quality notes

- **Blank outcomes:** all 38,791 are anti-social behaviour records, so they reflect the category and are not missing data
- **No location:** 6,910 records (3.7%) have "No Location" and blank coordinates
- **Outside Sussex:** around 120 records sit at coordinates elsewhere in England; they are left in
- **Repeated rows:** 48,784 rows repeat an earlier row. With `Crime ID` removed they cannot be told apart from separate incidents, and they are treated as separate incidents

## Key findings

- 184,709 records in 13 months, about 14,200 a month. Lowest month December 2025 (12,008), highest July 2026 (17,308)
- Violence and sexual offences (31.6%), anti-social behaviour (21.0%) and shoplifting (11.4%) are the three largest categories
- Anti-social behaviour more than doubles from winter to summer; shoplifting stays flat
- 74.6% of records with an outcome are "No suspect identified" or "Unable to prosecute suspect"

The full write-up is in [`Findings.docx`](Findings.docx).

## Tools

Excel, Power Query, PivotTables, slicers

## Author

Ajala Boluwatife
[LinkedIn](https://linkedin.com/in/ajala-boluwatife) | [GitHub](https://github.com/AjalaBolu)
