# Customer Retention & Cohort Analysis Using MySQL

**A Data Analytics Project | SQL | Customer Behavior | Revenue Analysis | Cohort Retention**

### 📌 Project Overview

This project analyzes e-commerce customer purchasing behavior, revenue, repeat purchases, and customer retention using **MySQL**.

Using four datasets — Customers, Orders, Products, and Order Items — the project explores purchasing patterns, identifies repeat customers, analyzes product and category revenue, and measures monthly customer retention through cohort analysis.

The objective is to transform transactional data into meaningful business insights using SQL.

### 🎯 Business Problem

Understanding customer retention is essential for e-commerce businesses. Acquiring new customers is important, but understanding whether existing customers return and continue purchasing is equally valuable.

This project uses SQL to investigate customer purchasing patterns, repeat purchase behavior, revenue contribution, and monthly retention trends.

### 🎯 Project Objectives

- Analyze customer purchasing behavior and transaction performance.
- Calculate revenue from completed orders.
- Identify repeat customers and one-time customers.
- Measure the repeat customer rate.
- Identify top customers based on revenue.
- Analyze product and category revenue.
- Examine monthly customer activity.
- Perform cohort-based customer retention analysis.
- Identify customer retention trends and business improvement opportunities.

### 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| MySQL 8.0+ | Database management and analysis |
| MySQL Workbench | SQL query execution |
| SQL | Data analysis and business insights |

**SQL Concepts Used:**

- SELECT, WHERE, ORDER BY
- Aggregate Functions
- GROUP BY and HAVING
- INNER JOIN and LEFT JOIN
- Subqueries
- Common Table Expressions (CTEs)
- CASE Statements
- Window Functions
- DENSE_RANK()
- LAG()
- Date and Time Functions
- Cohort Analysis

### 📂 Dataset Description

The project uses four CSV datasets:

| Dataset | Description |
|---|---|
| customers.csv | Customer details and identifiers |
| orders.csv | Order dates, customer relationships, and order statuses |
| products.csv | Product information and categories |
| order_items.csv | Product-level order details, quantities, and prices |

### 🔍 Analysis Performed

**1. Data Quality Analysis**

- Checked missing values and duplicate records.
- Examined order statuses.
- Reviewed data consistency and table relationships.

**2. Business Performance Analysis**

- Analyzed total customers and completed orders.
- Calculated revenue from completed orders.
- Examined monthly revenue trends.
- Analyzed product and category performance.

**3. Customer Behavior Analysis**

- Identified repeat and one-time customers.
- Calculated repeat customer percentage.
- Analyzed customer purchase frequency.
- Identified high-value customers using revenue ranking.
- Examined first and most recent purchase dates.

**4. Cohort Retention Analysis**

- Identified each customer's first completed purchase month.
- Grouped customers into monthly cohorts.
- Tracked customer activity across subsequent months.
- Calculated monthly customer retention percentages.
- Created a cohort retention table for comparison.

**5. Advanced SQL Analysis**

- Used CTEs to organize complex queries.
- Applied DENSE_RANK() to rank customers by revenue.
- Used LAG() to compare consecutive customer purchases.
- Calculated running monthly revenue using window functions.

### 📊 SQL Analysis Screenshots

The following screenshots demonstrate the SQL queries and their corresponding outputs.

**1. Best-Selling Product Analysis**

![Best-Selling Product Analysis](screenshots/01_best_selling_product.png)

**2. Order Status Analysis**

![Order Status Analysis](screenshots/02_order_status.png)

**3. Category Revenue Analysis**

![Category Revenue Analysis](screenshots/03_catagory_revenue.png)

**4. Repeat Customer Rate Analysis**

![Repeat Customer Rate](screenshots/04_repeat_customer_rate.png)

**5. Cohort Retention Analysis**

![Cohort Retention Analysis](screenshots/05_cohort_retention.png)

**6. Final SQL Analysis Summary**

![Final SQL Analysis Summary](screenshots/06_final_summary.png)

### 📈 Key Business Findings

Based on the SQL query outputs:

| Metric | Result |
|---|---:|
| Customers with at least one completed order | 544 |
| Repeat Customers | 369 |
| Repeat Customer Rate | 67.83% |

**Key Observations**

- Repeat customers represent 67.83% of customers with at least one completed order.
- Customer purchase frequency helps distinguish one-time buyers from returning customers.
- Revenue ranking helps identify customers contributing higher revenue.
- Cohort analysis provides a month-by-month view of customer retention.
- Monthly revenue analysis helps identify changes in business performance.

### 💡 Business Recommendations

- **Encourage Repeat Purchases:** Develop customer engagement strategies to encourage returning purchases.
- **Improve Customer Retention:** Investigate cohorts with lower retention rates.
- **Focus on High-Value Customers:** Identify and understand customers contributing higher revenue.
- **Optimize Product Performance:** Monitor top-performing products and categories.
- **Track Customer Engagement:** Regularly analyze purchasing frequency and monthly retention trends.

### 📁 Project Structure

```text
Customer-Retention-Cohort-Analysis/
│
├── data/
│   ├── customers.csv
│   ├── orders.csv
│   ├── products.csv
│   └── order_items.csv
│
├── screenshots/
│   ├── 01_best_selling_product.png
│   ├── 02_order_status.png
│   ├── 03_catagory_revenue.png
│   ├── 04_repeat_customer_rate.png
│   ├── 05_cohort_retention.png
│   └── 06_final_summary.png
│
├── customer_retention_analysis.sql
│
└── README.md
```

### ▶️ How to Run the Project

1. Install MySQL Server 8.0 or later and MySQL Workbench.
2. Download or clone this repository.
3. Create or select the project database.
4. Import the four CSV datasets into MySQL.
5. Ensure the imported table and column names match the SQL script.
6. Open `customer_retention_analysis.sql` in MySQL Workbench.
7. Execute the SQL queries in the documented order.
8. Review the outputs for customer behavior, revenue analysis, and cohort retention.

### ⚠️ Limitations

- Analysis depends on the quality and completeness of the source datasets.
- Revenue calculations may not include discounts, refunds, or other adjustments not represented in the queries.
- Recent cohorts may have shorter observation periods than older cohorts.
- Historical retention patterns do not guarantee future customer behavior.

### 🚀 Future Improvements

- Develop a cohort retention heatmap.
- Build an interactive customer analytics dashboard using Power BI.
- Expand customer segmentation analysis.
- Explore additional customer purchasing patterns.

### 👩‍💻 Author

**M. S. Madhumitha**

Aspiring Data Analyst

**GitHub:** [msmadhumitha11](https://github.com/msmadhumitha11)

**Project Repository:** [Customer Retention & Cohort Analysis](https://github.com/msmadhumitha11/customer-retention-cohort-analysis)
