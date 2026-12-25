# Customer Segmentation & Churn Analytics

Segments the customers of an online retailer by purchasing behaviour, and flags the ones who have stopped buying. Built with SQL Server, Python and Power BI.

## Key findings

- 5,881 customers grouped into six segments
- The top 22% of customers contribute about 68% of revenue
- Customers with no purchase in the last 90 days are flagged as churned

## Dataset

[Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) from the UCI Machine Learning Repository: transactions from a UK-based online retailer, December 2009 to December 2011.

The cleaned table has 1,033,036 rows. The data files are not included in this repository because of their size.

## How it works

### 1. Cleaning (SQL Server)

- Combines the 2009-2010 and 2010-2011 tables
- Converts dates and prices to the correct types, handling two date formats
- Checks for failed conversions, missing customer IDs, missing descriptions and negative quantities
- Removes exact duplicate rows using `ROW_NUMBER()`

### 2. Segmentation (Python)

Rows without a customer ID (about 23%) and rows with zero or negative quantity, such as returns, are excluded. Each remaining customer is measured on:

| Metric | Meaning |
|---|---|
| Recency | Days since last purchase, counted from 10 December 2011 |
| Frequency | Number of unique invoices |
| Monetary | Total spend |

Each metric is scored from 1 to 5 by quintile. Segments are assigned in this order:

| Segment | Rule |
|---|---|
| Champions | R, F and M all 4 or higher |
| Loyal | R 3 or higher, F 3 or higher |
| At Risk | R 2 or lower, F 3 or higher |
| New | R 4 or higher, F 2 or lower |
| Needs Attention | R of 3, F 2 or lower |
| Lost | Everyone else |

A customer is flagged as churned if their last purchase was more than 90 days before the snapshot date.

### 3. Dashboard (Power BI)

- Revenue by customer segment
- Share of revenue from top customers
- Monthly revenue and seasonal trends
- Churned customers, filterable by segment

## Running it

1. Download the dataset and import both years into SQL Server as `[2009-2010]` and `[2010-2011]`.
2. Run `SQLQuery1.sql`, then export `dbo.RetailCleaned` as `RetailCleaned.csv` without headers.
3. Update the file path in the notebook and run all cells. This creates `EcommerceDashboardData.xlsx`.
4. Open the Power BI file and point it to the Excel file.
