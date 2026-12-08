# Employee Attendance Summary (Project 3)

Excel project analyzing employee absenteeism patterns using COUNTIFS, SUMIFS, and conditional formatting — part of a 15-project Excel analytics curriculum moving from foundational functions to portfolio-grade deliverables.

## Dataset

**Source:** [UCI Machine Learning Repository — Absenteeism at Work](https://archive.ics.uci.edu/dataset/445/absenteeism+at+work)

Real records of employee absences from a courier company in Brazil, covering July 2007–July 2010.

- 740 individual absence records
- 36 unique employees
- 28 distinct reasons for absence (mapped from ICD medical categories, plus non-medical reasons like blood donation and unjustified absence)
- Fields used: `Employee ID`, `Reason for Absence`, `Month`, `Day of Week`, `Season`, `Absenteeism Hours`

> Note: this real dataset does not include a Department field, so `Season` was used as the secondary grouping dimension in place of department for the COUNTIFS/SUMIFS work.

## What's in the workbook

| Component | Function(s) used | What it does |
|---|---|---|
| Reason × Season count matrix | `COUNTIFS` | Counts absence instances for every Reason/Season combination (28 × 4 grid) |
| Reason × Season hours matrix | `SUMIFS` | Sums `Absenteeism Hours` for the same grid |
| Outlier flagging | Conditional formatting (color scale) | Highlights employees with the highest cumulative absence hours |
| Per-employee summary | `AVERAGEIF` | Average hours per absence instance, per employee |

## Validation

Every derived table was cross-checked against the raw data before being trusted:

- COUNTIFS matrix total = **740** (matches total record count)
- SUMIFS matrix total = **5,124** (matches total absenteeism hours)
- AVERAGEIF spot-check (Employee ID 21): 16 hrs ÷ 3 instances = **5.33**, confirmed against manual calculation

## Key findings

- **5,124** total absenteeism hours across 740 instances (avg **6.92** hrs/instance)
- **Winter** had the highest total absence hours (1,492 hrs); **Autumn** the lowest (1,152 hrs)
- **Musculoskeletal/connective tissue disorders** accounted for the most total hours lost (842 hrs)
- **Medical consultation** was the most frequent reason by instance count (149 of 740 records)
- Employee ID **3** had the highest cumulative absence hours (482 hrs)

## Files

- `Employee_Absenteeism.xlsx` — full workbook (raw data, COUNTIFS/SUMIFS matrices, conditional formatting, employee summary table)
- `Project3_Employee_Attendance_Summary.docx` — project write-up

## Skills practiced

`COUNTIFS` · `SUMIFS` · `AVERAGEIF` · Conditional formatting · Dynamic arrays (`UNIQUE`) · Absolute/relative cell referencing · Paste Special (Values)
