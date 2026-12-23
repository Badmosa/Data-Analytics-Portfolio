# Quant Edge Business Sales Analytics

An interactive Power BI dashboard that shows how a retail business is performing across products, customers and locations, from 2022 to 2025.

![Overview page](Screenshot%202026-04-14%20163845.png)

## Key numbers

| Total sales | Total profit | Profit margin | Average discount | Orders | Average ship time |
|---|---|---|---|---|---|
| $2.07M | $262.85K | 12.71% | 15.62% | 9K | 4 days |

## What the data shows

- **2024 was the best year**, with $0.61M in sales. 2025 followed with $0.50M.
- **The West leads** with $662K in sales, and the South is lowest with $346K.
- **California is the top state** with $422K, ahead of New York with $272K.
- **Consumers bring in half of sales** (50.88%), but they have the lowest profit margin of the three segments.
- **Technology is the largest category** with $747K (36%), ahead of Furniture and Office Supplies.
- **Big discounts lose money.** The dashboard shows no profitable sales at discounts above 40%.

## Dashboard pages

### Product

Discounts and margins by sub-category, profit by discount level, and sales by category.

![Product page](Screenshot%202026-04-14%20163957.png)

### Customer

Margin and discount by segment, sales by state, and the top customers.

![Customer page](Screenshot%202026-04-14%20164225.png)

### Location

Sales by region, with the top and bottom five states.

![Location page](Screenshot%202026-04-14%20164257.png)

The file also has working pages with a decomposition tree, key influencers, Q&A and time series visuals.

## How it is built

- **Data model:** a `factSales` table with `dimproduct`, `dimcustomer`, `dimlocation` and `calendar` tables
- **DAX:** measures for sales, profit, margin, year-over-year growth, month to date and the last 6 months
- **Interaction:** page navigation, and buttons that switch the charts between sales, profit and profit margin

## How to open it

1. Download `Quant Edge Business Sales Analytics.pbix`.
2. Open it in [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (free, Windows only).

The data is stored inside the file, so you can explore it without connecting to anything.

## Author

**Badmos Adesola Ayomide**, Data Engineer
[LinkedIn](https://linkedin.com/in/badmosayomide) · [Portfolio](https://datascienceportfol.io/badmosayomide02)
