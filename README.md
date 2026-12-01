# Denis Retail Sales Analysis — Power BI Dashboard

A Business Intelligence project in Microsoft Power BI that turns four years of raw retail sales files into one interactive Quarterly Business Review (QBR) dashboard.

**Course:** Business Intelligence · **University:** City University of Science and Information Technology (CUSIT), Peshawar · **Author:** Fahad

| Revenue (2014–2017) | Gross profit | Margin | Units sold | Transactions |
| --- | --- | --- | --- | --- |
| 126.0M | 86.9M | 69.0% | 4.03M | 54,530 |

📄 **Full project report:** [PDF](Report/Denis_Retail_Sales_Analysis_Final_Report.pdf) · [Word](Report/Denis_Retail_Sales_Analysis_Final_Report.docx)

---

## Dashboard

![Power BI dashboard filtered to Denmark, 2017](images/dashboard_denmark_2017.png)

*The dashboard in Power BI Desktop, filtered to Denmark and showing its 2017 sales.*

One page with 13 visuals: Country, Year and Month slicers; KPI cards for revenue, gross profit and units; a scrolling revenue ticker; revenue by product (stacked by sub-category); a Top 5 sales reps card; average sale value by date; a waterfall of revenue by year and product; and line charts of revenue by quarter and gross profit by month with QoQ and MoM growth tooltips.

<details>
<summary>Dashboard layout</summary>

![Dashboard layout](images/dashboard_layout.png)

</details>

## Business questions

1. How much revenue, profit and volume did Denis generate, and how did it change each year?
2. Is revenue growing quarter on quarter, and is profit growing month on month?
3. Which products and sub-categories contribute the most revenue?
4. Which countries and cities sell the most?
5. Who are the top 5 sales representatives?
6. Which products caused revenue to rise or fall between years?

## Repository structure

```
├── Denis_Retail_Sales_Dashboard.pbix      Power BI file (data model + dashboard)
├── Dataset/
│   ├── sales/                             4 yearly sales files (fact table)
│   │   ├── Sales 2014.csv
│   │   ├── sales 2015.csv
│   │   ├── sales 2016.csv
│   │   └── sales 2017.csv
│   ├── dimension/                         lookup tables
│   │   ├── Product.csv
│   │   ├── SubCategories.xlsx
│   │   ├── Categories.xlsx
│   │   ├── SalesRep.xlsx
│   │   └── Geography.xlsx
│   └── Denis_BRD-FRD.docx                 business requirements document
├── Report/
│   ├── Denis_Retail_Sales_Analysis_Final_Report.pdf
│   └── Denis_Retail_Sales_Analysis_Final_Report.docx
└── images/                                screenshots and charts used in this README
```

## Dataset

A practice dataset for a fictional retail company, **Denis**: 54,530 sales transactions from 2 Jan 2014 to 31 Dec 2017 across 3 countries (Germany, Czech Republic, Denmark), 7 cities, 7 sales reps and 11 products.

| File | Rows | Role |
| --- | --- | --- |
| `sales/*.csv` (4 files) | 54,530 | Fact table: product, rep, location, date, units, discount |
| `Product.csv` | 13 (11 unique) | Product name, colour, retail price, standard cost |
| `SubCategories.xlsx` | 4 | Sub-category and its category |
| `Categories.xlsx` | 2 | Special, General |
| `SalesRep.xlsx` | 7 | Sales rep names |
| `Geography.xlsx` | 7 | Country and town |

**Source:** [yogeshkasar778/Denis-Retail_sales_report_and_dashboard](https://github.com/yogeshkasar778/Denis-Retail_sales_report_and_dashboard) on GitHub (see [Credits](#credits)).

## How to open it

1. Install the latest Power BI Desktop (free for Windows, from the Microsoft Store).
2. Download or clone this repository and open `Denis_Retail_Sales_Dashboard.pbix`. The data is already stored inside the file, so the dashboard works straight away.
3. To refresh the data or view the Power Query steps, point the queries at your copy of the dataset: **Transform data → Data source settings → Change Source**. Select the `Dataset/sales` folder and each file in `Dataset/dimension`, then click **Refresh**.

> **Date format:** the sales files store dates as day.month.year (for example `13.1.2014`). If your Windows region uses month/day/year, set the `Date` column type with **Change Type → Using Locale → Date → English (United Kingdom)**.

## Data cleaning (Power Query)

- **Folder load:** all yearly CSVs in `Dataset/sales` are combined into one fact table. A new yearly file is picked up on refresh, and removing a file causes no error.
- **Location split:** `Location` (`Germany;Berlin`) is split into Country and Town, then merged with Geography to fetch a numeric **GeoKey**.
- **Duplicates removed:** Product IDs 7 and 10 appeared twice in `Product.csv` (13 rows → 11).
- **IDs cleaned:** the `ID - ` prefix was removed from sales rep and category keys so they match the other tables.
- **Types set:** dates, whole numbers and decimals typed correctly.

## Data model

![Data model](images/data_model.png)

A snowflake schema: one fact table (`sales`) and six dimensions, linked by six many-to-one relationships with single-direction filtering. `DateMaster` is a DAX calendar table built with `CALENDAR(FIRSTDATE(sales[Date]), LASTDATE(sales[Date]))`.

## DAX

```dax
-- Calculated columns (sales)
Total Revenue = sales[Units] * RELATED('Product'[RetailPrice])
Total Cost    = sales[Units] * RELATED('Product'[StandardCost])
Gross Profit  = sales[Total Revenue] - sales[Total Cost]

-- Measures
Tot Revenue       = SUM(sales[Total Revenue])
Total Profit      = SUM(sales[Gross Profit])
Prev Qtr          = CALCULATE([Tot Revenue], PREVIOUSQUARTER(DateMaster[Date]))
QoQ growth        = ([Tot Revenue] - [Prev Qtr]) / [Prev Qtr]
Prev Month profit = CALCULATE([Total Profit], PREVIOUSMONTH(DateMaster[Date]))
MoM growth        = ([Total Profit] - [Prev Month profit]) / [Prev Month profit]
```

## Key findings

![Revenue bridge 2016 to 2017](images/revenue_bridge_2016_2017.png)

![Quarterly revenue](images/quarterly_revenue.png)

- **Flat, then a jump.** Revenue held at about 29M a year from 2014 to 2016, then rose 36% to 39.0M in 2017. The rise came in one step: Q1 2017 was 36.7% above Q4 2016.
- **Growth came from the smaller markets.** The Czech Republic (+137%) and Denmark (+141%) delivered 95% of 2017's growth. Germany grew only 2% because Berlin fell 43%.
- **More selling days, not stronger days.** 2017 recorded sales on all 365 days, against about 258 in earlier years, and revenue per selling day fell 4.9%.
- **Concentration.** Germany earns 69.4% of revenue; the Extra sub-category earns 49.9%; the two Quad products earn 25.7%.
- **Seasonality is mild.** July is the strongest month; February and November are the weakest.

## Recommendations

1. Investigate Berlin's 43% decline in 2017.
2. Keep investing in the Czech Republic and Denmark.
3. Track revenue per selling day as a KPI alongside total revenue.
4. Protect stock and pricing for the Extra sub-category and Quad products.
5. Plan promotions for February and November.
6. Report net revenue after discounts (the `RevenueDiscount` column is not yet used).

The full analysis, limitations and future work are in the [project report](Report/Denis_Retail_Sales_Analysis_Final_Report.pdf).

## Tools

Microsoft Power BI Desktop · Power Query (M) · DAX · Excel

## Credits

The dataset, the business requirements document and the base dashboard file come from **Yogesh Kasar's** public repository [Denis-Retail_sales_report_and_dashboard](https://github.com/yogeshkasar778/Denis-Retail_sales_report_and_dashboard). This project uses them for coursework and adds the project report, the data analysis and this documentation.
