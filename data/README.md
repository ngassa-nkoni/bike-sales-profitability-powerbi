# Data

The data is bike sales from **AdventureWorks**, Microsoft's sample company used for learning SQL Server and Power BI. These files come from the Kaggle dataset [Adventure Works 2022 CSVs](https://www.kaggle.com/datasets/algorismus/adventure-works-in-excel-tables). The original Kaggle files are tab-separated; these copies are comma-separated.

All 5 files are included (4.6 MB in total).

| File | Rows | What it holds |
| --- | --- | --- |
| `Sales.csv` | 57,851 | One row per product per order: order number, order date, product, reseller, salesperson, territory, quantity, unit price, sales and cost. 3,616 orders from July 2017 to May 2020 |
| `Product.csv` | 397 | Product name, standard cost, color, subcategory and category |
| `Reseller.csv` | 701 | Reseller name, business type and location |
| `Salesperson.csv` | 18 | Salesperson name and title (fictional sample employees) |
| `Region.csv` | 10 | Sales territory, country and group (North America, Europe, Pacific) |

Notes:
- `OrderDate` is stored as text, for example `"Friday, August 25, 2017"`.
- `Unit Price`, `Sales` and `Cost` are stored as text with a dollar sign, commas and a trailing space, for example `"$2,024.99 "`.
