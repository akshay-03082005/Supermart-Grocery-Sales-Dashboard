# Supermart Grocery Sales Dashboard

## Project overview

This project analyses the Supermart grocery sales dataset and presents the results in an interactive Microsoft Power BI dashboard.

The project brief identifies four analysis objectives:

1. Understand overall sales performance.
2. Understand product performance.
3. Understand profit and discount.
4. Understand geographic performance.

## Dataset

* File: `Supermart Grocery Sales - Retail Analytics Dataset.csv`
* Source: Dataset supplied for this student project.
* Fields used in the analysis include Order ID, Order Date, Category, Sub Category, City, Region, State, Sales, Discount and Profit.

## Recommended Power BI measures

Create these measures after importing the CSV into Power BI. The table name below assumes the imported table is named `Supermart`.

```dax
Total Sales = SUM('Supermart'\[Sales])

Total Profit = SUM('Supermart'\[Profit])

Total Orders = DISTINCTCOUNT('Supermart'\[Order ID])

Average Discount = AVERAGE('Supermart'\[Discount])

Profit Margin = DIVIDE(\[Total Profit], \[Total Sales], 0)
```

## Dashboard contents

* KPI cards: Total Sales, Total Profit, Total Orders and Profit Margin
* Monthly Sales Trend
* Sales by Category
* Profit by Region
* Sales by Sub-Category
* Discount vs Profit Analysis
* Sales by City
* Profit by Category
* Slicers: Category, Region and Order Date

## Important data limitation

The supplied project dataset contains Tamil Nadu in the State field and does not include a Quantity field. Therefore, geographic comparisons should focus on City/Region, and the dashboard should not report Units Sold or comparisons across multiple states.

## 

