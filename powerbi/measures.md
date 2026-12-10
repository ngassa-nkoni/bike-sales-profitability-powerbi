# DAX measures

All measures live in a separate `Measure Table`.

| Measure | What it does |
| --- | --- |
| `Total Sales` | Adds up sales revenue: `SUM(Sales[Sales])` |
| `Units Sold` | Adds up units sold: `SUM(Sales[Quantity])` |
| `Profit (Measure)` | Total sales minus total cost: `SUM(Sales[Sales]) - SUM(Sales[Cost])` |
| `Profit Margin` | Profit as a share of sales, using DIVIDE so an empty filter returns blank instead of an error |
| `Sales Prior Year` | Total Sales for the same period one year earlier (`SAMEPERIODLASTYEAR` on `Filter Date`) |
| `Profit Prior Year` | Profit for the same period one year earlier |
| `% of All Categories` | A category's sales divided by sales across all categories (`REMOVEFILTERS` on Category) |
| `Running Sales (GER + AUS)` | Cumulative sales for Germany and Australia up to each date |
| `Running Cost (GER + AUS)` | Cumulative cost for Germany and Australia up to each date |
| `Running Profit (GER + AUS)` | Cumulative profit for Germany and Australia up to each date, used to show the two losing countries over time |

Running totals use this pattern:

```DAX
Running Profit (GER + AUS) =
VAR MaxDate = MAX('Filter Date'[Date])
RETURN
CALCULATE(
    [Profit (Measure)],
    Region[Region] IN {"Germany", "Australia"},
    FILTER(ALL('Filter Date'), 'Filter Date'[Date] <= MaxDate)
)
```

## Calculated columns and tables

| Name | What it does |
| --- | --- |
| `Product[Model]` | Product name without the frame size, so "Touring-1000 Yellow, 60" becomes "Touring-1000 Yellow" |
| `Sales[Profit (Column)]` | Row-level profit (Sales - Cost), kept to compare with the measure |
| `Filter Date` | Date table from `CALENDARAUTO()` with Year, Month Name, Month Year and sort columns |
| `Metric Selector` | Field parameter that switches visuals between Total Sales, Total Profit, Profit Margin and Units Sold |
