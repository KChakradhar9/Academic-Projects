# Customer Retention & Purchase Frequency Analysis

## Project Overview
Analyzed customer purchasing behavior using the Superstore Sales Dataset to understand repeat purchases, customer retention patterns and purchase frequency.

The project focuses on evaluating customer engagement and loyalty through customer-level analysis, time-based trends and an interactive Power BI dashboard.

## Business Objectives
- Measure the size of the customer base and identify repeat customers.
- Understand how frequently customers place orders.
- Track monthly new and repeat customer patterns.
- Identify customers with the highest purchase frequency.
- Generate insights that can support customer engagement and retention strategies.

## Tools & Technologies
- Python
- Pandas
- Power BI
- Jupyter Notebook
- CSV datasets

## Analysis Workflow

1. **Customer Purchase Analysis**
   - Grouped transactions by Customer ID.
   - Counted unique orders placed by each customer.
   - Classified customers as one-time or repeat customers.

2. **Retention KPI Calculation**
   - Calculated total customers, repeat customers and average orders per customer.
   - Evaluated repeat purchasing behavior.

3. **Purchase Frequency Analysis**
   - Created a distribution of customers based on their number of orders.
   - Identified common purchase-frequency patterns.

4. **Time-Based Analysis**
   - Extracted order month and identified each customer's first purchase month.
   - Classified monthly customer activity as new or repeat.
   - Prepared monthly trends for dashboard reporting.

## Key Dashboard Metrics

| KPI | Result |
|---|---:|
| Total Customers | 793 |
| Repeat Customers | 780 |
| Average Orders per Customer | 6.21 |
| Repeat-Customer Share | 98.36% |

*Repeat-customer share represents customers with more than one order as a proportion of all customers. It is not a cohort-based retention rate.*

## Dashboard Visualizations
- **KPI Cards:** Customer base, repeat customers and average orders per customer.
- **Monthly New vs Repeat Customers:** Tracks customer purchasing activity over time.
- **Purchase Frequency Distribution:** Shows how many customers fall into each order-count category.
- **Top Loyal Customers:** Highlights customers with the highest number of orders.

## Key Business Insights
- Most customers placed multiple orders rather than purchasing only once.
- Repeat customers accounted for approximately 98.36% of the analyzed customer base.
- The purchase-frequency distribution showed recurring purchasing activity, with a concentration around 4–7 orders.
- Monthly new-versus-repeat customer trends provided visibility into customer engagement over time.
- High-frequency customers represent potential opportunities for loyalty and personalized engagement initiatives.

## Project Files
- `customer_retention_analysis.ipynb` – Python analysis and customer-level data preparation.
- `customer_orders.csv` – Customer-level
