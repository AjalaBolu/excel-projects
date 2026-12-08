# US Regional Sales Team Performance Dashboard

An Excel analytics project that cleans a US regional sales dataset in Power Query, models revenue and profit, and presents team, channel, warehouse and fulfilment performance in an interactive PivotTable dashboard with slicers.

![Dashboard](docs/dashboard.png)

## Project at a glance

| | |
|---|---|
| **Tools** | Excel, Power Query, PivotTables, PivotCharts, Slicers |
| **Dataset** | *US Regional Sales Data* (Kaggle, by talhabu), single orders table |
| **Size** | 7,991 orders, 28 sales teams, 6 warehouses, 4 sales channels |
| **Period** | 31 May 2018 to 30 Dec 2020 |
| **Currency** | USD (single currency, no conversion needed) |

## Business questions

1. Which sales teams generate the most revenue and profit?
2. How does revenue trend by month and year?
3. Which sales channels (In-Store, Online, Distributor, Wholesale) perform best?
4. Which warehouses handle the most orders, and how fast do they fulfil them?
5. How do discounts affect profit?

## Dataset and limitations

The download is a single orders table with these columns: `OrderNumber`, `Sales Channel`, `WarehouseCode`, `ProcuredDate`, `OrderDate`, `ShipDate`, `DeliveryDate`, `CurrencyCode`, `_SalesTeamID`, `_CustomerID`, `_StoreID`, `_ProductID`, `Order Quantity`, `Discount Applied`, `Unit Cost`, `Unit Price`.

- **IDs only.** Teams, customers, stores and products are identified by ID, with no lookup tables, so sales teams appear as numbers (Team 1 to Team 28) and there is **no regional analysis** despite the dataset's name. Warehouse code is used as the geographic proxy.
- **Partial first month.** Data starts on 31 May 2018, so May 2018 holds only 8 orders. It is not comparable to full months.
- **Synthetic-looking data.** Discounts take only seven values (5% to 40%) and teams are tied to channels, so treat the findings as a demonstration of method rather than real business conclusions.

## Data cleaning (Power Query)

| Step | Decision |
|---|---|
| Date columns | `ProcuredDate`, `OrderDate`, `ShipDate` and `DeliveryDate` failed to parse under the default locale. Values are day-first (d/m/yy), so they were converted with **Change Type, Using Locale, English (United Kingdom)**. Dates that "worked" under a month-first read would have been silently misread. |
| Data types | Numeric columns (`Order Quantity`, `Unit Cost`, `Unit Price`, `Discount Applied`) set to numbers. `Discount Applied` is stored as a fraction (0.05 = 5%). |
| Currency | One distinct value (USD), so no conversion. |
| Duplicates | No duplicate `OrderNumber` values. |
| Quality checks | No nulls; no zero or negative quantities or prices; unit cost never exceeds unit price; dates always in order (procured, ordered, shipped, delivered). |

### Calculated columns

| Column | Logic |
|---|---|
| `Revenue` | `Order Quantity * Unit Price * (1 - Discount Applied)` |
| `Profit` | `Revenue - (Order Quantity * Unit Cost)` |
| `Orderyear`, `ordermonth`, `Month Name` | Derived from `OrderDate` (month number kept so month names sort in calendar order) |
| `Days_to_ship` | `ShipDate - OrderDate`, in whole days |
| `Days_to_deliver` | `DeliveryDate - ShipDate`, in whole days (transit time after shipping, not time from order) |

## Dashboard

Seven PivotTables (one shared data cache) feed four PivotCharts, with slicers for **Sales Channel**, **WarehouseCode** and **Sales Team ID** connected to all of them.

PivotTables: profit by team, revenue by team and channel, revenue by channel, revenue by month and year, revenue and order count by warehouse, average discount and profit by channel, and average days to ship and deliver by warehouse.

## Key findings

**Overall:** 7,991 orders generated **$73.1M revenue** and **$21.3M profit** (29.2% margin), with an average order value of **$9,153**.

1. **Revenue is spread evenly across teams.** Team 26 leads at $2.98M and Team 28 trails at $2.20M, a 1.36x gap. The top and bottom teams are both Wholesale teams.
2. **Teams are tied to channels.** 25 of 28 teams sell through a single channel (In-Store 12 teams, Online 9, Distributor 6, Wholesale 4, with teams 12, 20 and 25 spanning two), so team rankings partly reflect channel rather than individual performance.
3. **In-Store dominates.** In-Store brings in **41.2%** of revenue ($30.1M), then Online (29.7%), Distributor (18.0%) and Wholesale (11.2%). Margins are similar everywhere (28% to 30%), and average order values range only from $8,948 (Online) to $9,578 (Distributor).
4. **Revenue grew, then flattened.** 2019 revenue was $27.9M and 2020 was $28.2M (+1.2%). 2018 ($17.1M) covers only seven months. Excluding the partial first month, the best month was **January 2020** ($2.81M) and the weakest was **March 2019** ($1.94M).
5. **One warehouse carries a third of the business.** `WARE-NMK1003` handles 2,505 orders and 31.6% of revenue. `WARE-NBV1002` is smallest at 8.3%.
6. **Fulfilment is uniform.** Average time to ship is 14.8 to 15.5 days and average delivery time after shipping is 5.3 to 5.6 days across all warehouses, so no warehouse is a clear outlier.
7. **Heavy discounts erase profit.** Profit margin falls from **34.1%** at a 5% discount to **11.0%** at 30% and **-2.0%** at 40%. 366 orders (4.6%) lost money, with an average discount of 32.7% versus 10.4% on profitable orders. Discounts of 30% or more apply to 667 orders (8.3%).

## Recommendations

- Cap discounts below 30%, or require approval above that level, since the 30% and 40% tiers have little or no margin.
- Compare teams within the same channel rather than across channels.
- Investigate why shipping takes about 15 days on average, since the carrier leg itself takes only about 5.

## Repository structure

```
├── raw/        original Kaggle download (untouched)
├── cleaned/    US_Regional_Sales_Dashboard.xlsx (queries, tables, PivotTables, dashboard)
├── docs/       dashboard.png, Power Query screenshots, Word write-up
└── README.md
```

## How to use

Open `cleaned/US_Regional_Sales_Dashboard.xlsx`, go to the **Dashboards** sheet, and use the slicers to filter by channel, warehouse or team. Use **Data, Refresh All** after changing any source data.
