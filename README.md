# MetroMart Nairobi — Retail Sales & Profitability Dashboard (Power BI)

![MetroMart Dashboard](dashboard.png)

## Project Overview
An interactive Power BI Desktop executive dashboard built on the cleaned MetroMart Nairobi dataset (January 2025 – November 2026). This report turns raw transaction logs across five Nairobi branches (Westlands, CBD, Kilimani, Thika Road, and Ruaka) into a clear operational view for retail management.

## Key Business Findings
* **Headline Performance:** Generated **KES 10.12M** in total revenue and **KES 1.50M** in profit (**14.78%** profit margin) across **11K** total transactions, with an average spend of **KES 950** per transaction.
* **Payday Revenue Surge:** Average daily revenue spikes to **KES 26K** during the payday window (28th–5th of the month) compared to **KES 10K** on regular days.
* **Top Branches & Categories:** Westlands leads branch performance (**KES 2.47M** revenue / **KES 0.36M** profit), while Household and Beverages drive the highest product category profit.
* **Payment Method Split:** **M-PESA** dominates transactions at **65.06%**, followed by Card (**20.3%**) and Cash (**14.64%**).

## Data Model & Schema
Built using a **snowflake schema** across six relational tables plus a custom DAX calendar table:
* **Fact tables:** `transactions_table` (order headers) linked 1-to-many to `transaction_item_table` (line items).
* **Dimension tables:** `branches_table`, `customers_table`, `product_table`, and a custom `Date_Table` flagging payday windows (28th–5th).
* **Historical Pricing:** `product_price_history_table` is connected to `product_table` rather than directly to sales to avoid many-to-many loops. A calculated column (`unit_cost_kes`) uses `FILTER()` and `CALCULATE()` to pull the exact supplier cost active on each transaction date.

## Key DAX Measures
* **Total Revenue:** `SUMX(transaction_item_table, transaction_item_table[quantity] * transaction_item_table[unit_price_kes])`
* **Total Cost:** `SUMX(transaction_item_table, transaction_item_table[quantity] * transaction_item_table[unit_cost_kes])`
* **Total Profit:** `[Total Revenue] - [Total Cost]`
* **Profit Margin %:** `DIVIDE([Total Profit], [Total Revenue], 0)`
* **Total Transactions:** `COUNTROWS(transactions_table)`
* **Avg Spend per Transaction:** `DIVIDE([Total Revenue], [Total Transactions], 0)`
* **Avg Daily Revenue:** `DIVIDE([Total Revenue], DISTINCTCOUNT(transactions_table[sale_date]), 0)`

## Files Included
* `metromart.pbix` — Interactive Power BI Desktop report
* `dashboard.png` — Static snapshot of the main executive dashboard
* `metromart_dashboard.pdf` — PDF export for quick viewing without Power BI Desktop

## Related SQL Project
Data cleaning, relational schema setup, and initial SQL queries are available in the [MetroMart SQL Project](https://github.com/abdi489-1/metromart-sql-project) repository.
