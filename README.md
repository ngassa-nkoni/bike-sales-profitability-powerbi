# Bike Sales Profitability Analysis (Power BI)

**Business question:** Which bike models are dragging profit down, and which should the business reprice or stop selling?

## Recommendation

Reprice or cut the Road and Touring bike lines. All 14 Road and Touring models lose money, a combined $2.0M loss on $38.2M of sales, while all 8 Mountain models are profitable. Dropping Touring-1000 Yellow alone (-$494K) would more than cover the whole Bikes category's $436K loss. If volume held, a 4.3% price rise on the other 13 Road and Touring models would bring them to break-even.

![Bike Sales Profitability Dashboard](images/dashboard.png)

[Full report (PDF)](powerbi/Bike_Sales_Profitability.pdf)

## Key findings

- **Bikes are 82.6% of sales ($64.1M) but lose $436K, while Components earn $1.0M on just 14.5% of sales.** I calculated profit as sales minus cost and split it by product category. The company keeps only 1.3% of its $77.5M in sales, and the biggest category is the reason.
- **Mountain Bikes earn $1.56M (6.0% margin), while Road Bikes lose $1.05M (-3.7%) and Touring Bikes lose $945K (-9.9%).** I grouped the bike products into 22 models by removing the frame size from each name. Every Road and Touring model is in the red, so the problem is the product line, not one bad item.
- **Touring-1000 Yellow loses $494K (-17.2% margin), twice as much as the next-worst model, Road-350-W Yellow (-$241K).** I checked it by country and by reseller. It loses money in all 6 countries (-14.8% to -18.6%) and at all 110 resellers that sold it, so the cause is its price against its cost, not where or how it is sold.
- **Margin fell from 2.1% in 2018 to 0.4% in 2019, even though sales grew 34% ($24.3M to $32.5M).** I compared the two full years in the data. Touring Bikes first appear in 2019 and lost $798K that year, so the extra sales cost the business profit.
- **Germany (-4.3%) and Australia (-5.8%) are the only countries that lose money; the best region, the US Northwest, earns 2.5%.** I ranked profit margin by region and built a running-profit view for the two losing countries. Region adds to the loss but does not explain it, because Touring-1000 Yellow loses money everywhere.

| Profit by bike model | Summary page |
| --- | --- |
| ![Profit by bike model](images/profit-by-model.png) | ![Summary page](images/summary.png) |

## How I built it

1. **Data source:** Bike sales from Microsoft's AdventureWorks sample data, 5 CSV files. The Sales table has 57,851 order lines (3,616 orders) from July 2017 to May 2020. See [`data/README.md`](data/README.md).
2. **Cleaning (Power Query):** set data types so the text dates ("Friday, August 25, 2017") load as dates and the dollar-formatted text loads as currency. I promoted the headers and kept all rows.
3. **Model:** a star schema. `Sales` is the fact table, joined one-to-many to `Product`, `Reseller`, `Salesperson` and `Region`, plus a `Filter Date` table built with CALENDARAUTO for time comparisons.
4. **Measures:** a separate Measure Table holds Total Sales, Profit, Profit Margin (DIVIDE), prior-year sales and profit (SAMEPERIODLASTYEAR), share of all categories (REMOVEFILTERS) and running totals for Germany and Australia. A field parameter lets the user switch the metric. See [`powerbi/measures.md`](powerbi/measures.md).
5. **Report:** 8 pages. A summary, three drill-downs (product, region, reseller), a profit story page and three dashboard layouts. Clicking a bar filters the rest of the page.

## Data-quality notes and limitations

- **Dates stored as text:** `OrderDate` is a long text string with the weekday, so it had to be typed as a date before any time analysis.
- **Currency stored as text:** `Unit Price`, `Sales` and `Cost` come in as text like `"$2,024.99 "`, with dollar signs, commas and a trailing space.
- **File format:** the original Kaggle files are tab-separated even though they end in `.csv`. The copies here are true comma-separated files.
- **Partial years:** 2017 starts in July and 2020 ends in May, so year-over-year comparisons use 2018 vs 2019 only.
- **Profit is sales minus cost of goods.** The data has no returns, freight or overhead, so these figures are gross profit, not net profit.
- **Product sizes:** each frame size is a separate product (for example "Touring-1000 Yellow, 60"). I added a `Model` column that drops the size, so each bike is judged as one model.
- AdventureWorks is sample data, so this shows the method rather than a live business.

## Repo contents

| Folder | What's inside |
| --- | --- |
| [`powerbi/`](powerbi) | The `.pbix` report, a PDF export and the DAX measures |
| [`images/`](images) | Dashboard screenshots |
| [`data/`](data) | The 5 CSV files and where the data comes from |

To open the report, download the repo, open the `.pbix` in Power BI Desktop, and if prompted point the data source to the `data/` folder (Transform data > Data source settings).

Built for a Newman University course.

**Tools:** Power BI Desktop · Power Query · DAX
