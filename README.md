#Sales Data Analysis using MySQL Workbench & Power BI

** Project Overview**
    This project focuses on analyzing sales data using **MySQL Workbench** and building an interactive **Power BI dashboard** to generate business insights.
    The goal of this project is to convert raw sales transaction data into meaningful business insights through SQL analysis and visual reporting.



** Tools & Technologies**
  MySQL Workbench** – Database management and SQL analysis
  SQL – Data extraction and querying
  Power BI Desktop – Dashboard creation and visualization



 **Project Workflow**
1. Import sales dataset into MySQL Workbench.
2. Perform data analysis using SQL queries.
3. Extract customer and revenue insights.
4. Connect processed data to Power BI.
5. Create interactive dashboards for reporting.



** Dashboard Features**
- Revenue Overview
- Total Sales Quantity
- Revenue by Market
- Sales Quantity by Customer
- Revenue Trend Analysis
- Top 5 Customers
- Year & Date Filters



# SQL Analysis

1. Show all customer records

```sql
SELECT * FROM customers;
```

2. Show total number of customers

```sql
SELECT COUNT(*) FROM customers;
```

 3. Show transactions for Chennai market

```sql
SELECT *
FROM transactions
WHERE market_code='Mark001';
```

4. Show distinct product codes sold in Chennai

```sql
SELECT DISTINCT product_code
FROM transactions
WHERE market_code='Mark001';
```

5. Show transactions where currency is USD

```sql
SELECT *
FROM transactions
WHERE currency='USD';
```

6. Show transactions in 2020 (Join with Date Table)

```sql
SELECT transactions.*, date.*
FROM transactions
INNER JOIN date
ON transactions.order_date = date.date
WHERE date.year = 2020;
```

7. Show total revenue in 2020

```sql
SELECT SUM(transactions.sales_amount) AS total_revenue
FROM transactions
INNER JOIN date
ON transactions.order_date = date.date
WHERE date.year = 2020
AND (
transactions.currency='INR'
OR transactions.currency='USD'
);
```

8. Show total revenue in January 2020

```sql
SELECT SUM(transactions.sales_amount) AS january_revenue
FROM transactions
INNER JOIN date
ON transactions.order_date = date.date
WHERE date.year=2020
AND date.month_name='January'
AND (
transactions.currency='INR'
OR transactions.currency='USD'
);
```

 9. Show total revenue in Chennai (2020_)
```sql
SELECT SUM(transactions.sales_amount) AS chennai_revenue
FROM transactions
INNER JOIN date
ON transactions.order_date=date.date
WHERE date.year=2020
AND transactions.market_code='Mark001';
```



** Key Insights**
 
- Identified highest revenue-generating markets.
- Analyzed customer purchasing behavior.
- Evaluated yearly and monthly sales trends.
- Determined top-performing customers.
- Built an interactive dashboard for business reporting.

** How to Run**

 **MySQL Workbench**
1. Open MySQL Workbench.
2. Import the dataset.
3. Execute SQL queries.

 **Power BI**
1. Open Power BI Desktop.
2. Connect to MySQL database.
3. Open `.pbix` file.
4. Refresh and explore dashboard._






