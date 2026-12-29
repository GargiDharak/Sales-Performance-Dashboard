# Sales Performance Dashboard \| Power BI

An interactive sales analytics dashboard built in **Microsoft Power BI**
to explore sales performance, profitability, regional contribution,
product performance, and monthly trends.

## Project Overview

This project transforms raw sales data into an interactive dashboard
that helps answer practical business questions:

-   How much revenue and profit did the business generate?
-   Which regions and products contribute the most profit?
-   How do sales change over time?
-   What is the overall profit margin?

The report includes KPI cards, a monthly sales trend, profit analysis by
region and product, and slicers for interactive exploration.

## Dashboard Features

-   **KPI cards:** Total Sales, Total Profit, Total Orders, and Profit
    Margin.
-   **Monthly Sales Trend:** Tracks sales across the reporting period.
-   **Profit by Region:** Compares profit contribution across regions.
-   **Profit by Product:** Identifies the products contributing the most
    profit.
-   **Interactive slicers:** Filter the report by Region, Year, and
    Category.

## Tools & Technologies

-   Microsoft Power BI Desktop
-   Power Query for data preparation
-   DAX for calculated measures
-   Data modeling and table relationships
-   CSV files as the source data

## Data Model

The report uses three source tables and a calendar table:

  -----------------------------------------------------------------------
  Table                               Purpose
  ----------------------------------- -----------------------------------
  `sales`                             Transaction-level order, product,
                                      date, city, and quantity data

  `products`                          Product details, including
                                      category, unit price, and unit cost

  `cities`                            City-to-region mapping

  `Calendar`                          Date dimension used for time-based
                                      analysis
  -----------------------------------------------------------------------

Relationships are configured from the lookup tables to the `sales` fact
table:

-   `products[ProductID]` → `sales[ProductID]`
-   `cities[City]` → `sales[City]`
-   `Calendar[Date]` → `sales[OrderDate]`

## Data Preparation

The source data was prepared before building the report. Key preparation
steps included:

-   Standardizing city names.
-   Removing duplicate order IDs.
-   Removing rows with missing quantity values.
-   Removing duplicate product IDs from the product lookup.
-   Promoting the city table headers.
-   Creating a calendar table for date-based analysis.

The cleaned sales table contains **1,463 orders/records** used in the
report.

## Key DAX Measures

### Total Sales

``` dax
Total Sales =
SUMX(
    sales,
    sales[Quantity] * RELATED(products[UnitPrice])
)
```

### Total Profit

``` dax
Total Profit =
SUMX(
    sales,
    sales[Quantity] *
    (RELATED(products[UnitPrice]) - RELATED(products[UnitCost]))
)
```

### Profit Margin

``` dax
Profit Margin % =
DIVIDE([Total Profit], [Total Sales], 0)
```

### Total Orders

``` dax
Total Orders =
DISTINCTCOUNT(sales[OrderID])
```

### Sales Last Year

``` dax
Sales LY =
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR('Calendar'[Date])
)
```

### Year-over-Year Growth

``` dax
YoY Growth % =
DIVIDE([Total Sales] - [Sales LY], [Sales LY], 0)
```

## Validation Snapshot

The report's headline values were checked against the prepared dataset:

  Metric                 Value
  --------------- ------------
  Total Orders           1,463
  Total Sales       66,508,300
  Total Profit      13,006,430
  Profit Margin         19.56%

*Values are shown in the dataset's original currency units.*

## Repository Structure

``` text
Sales-Performance-Dashboard/
│
├── data/
│   ├── sales_cleaned.csv
│   ├── products.csv
│   └── cities.csv
│
├── PowerBI/
│   └── Sales_Performance_Dashboard.pbix
│
├── screenshots/
│   └── dashboard.png
│
├── DAX/
│   └── measures.dax
│
└── README.md
```

## How to View the Project

1.  Download the `.pbix` report from the `PowerBI` folder.
2.  Open it using **Microsoft Power BI Desktop**.
3.  If Power BI prompts for data source paths, update them to point to
    the CSV files in the `data` folder.
4.  Use the Region, Year, and Category slicers to explore the report.

## Business Value

The dashboard brings key sales and profitability indicators into one
interactive view. It helps users compare product and regional
performance, identify sales trends, and explore results using report
filters.

## Author

**Gargi Dharak**\
2026 Electrical Engineering Graduate \| Aspiring Data Analyst / Data
Engineer

-   GitHub: \[Add your GitHub profile URL\]
-   LinkedIn: \[Add your LinkedIn profile URL\]

------------------------------------------------------------------------

*This project was created for learning and portfolio demonstration.
Dataset values and business results should be interpreted within the
context of the supplied sample data.*
