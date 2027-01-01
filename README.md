# E-Commerce Sales and Customer Analysis

## Project Overview

This project focuses on analysing an e-commerce database using SQL to understand sales performance, customer purchasing behaviour, and product performance.

The project uses MySQL to explore business data and answer practical questions related to revenue, customer spending, order trends, and product performance.


## Database Structure

The project consists of four main tables:

1. **customers** – Stores customer details such as customer ID, name, city, and registration date.
2. **product** – Stores product information, including product ID, name, price, and category.
3. **orders** – Stores order details such as order ID, customer ID, order date, and status.
4. **order_items** – Stores product details associated with each order, including quantity and unit price.

### Table Relationships

- customers → orders (customer_id)
- orders → order_items (order_id)
- product → order_items (product_id)


### Entity Relationship Diagram
![E-Commerce Database ER Diagram](ER_Diagram.svg)


## SQL Concepts Used

- Basic SQL commands: SELECT, WHERE, ORDER BY
- Aggregate functions: SUM(), AVG(), COUNT(), MAX()
- GROUP BY and HAVING
- INNER JOIN and LEFT JOIN
- Subqueries
- Date functions: DATE_FORMAT()
- Window functions: RANK()
- LIMIT and OFFSET
- DISTINCT


## Business Questions Analysed

### Sales and Revenue Analysis
- Calculate total revenue per order and per product.
- Analyse revenue by product category.
- Calculate Average Order Value (AOV).
- Analyse monthly sales revenue.
- Rank products based on revenue.

### Customer Analysis
- Calculate total spending per customer.
- Identify customers with above-average spending.
- Find the top 3 customers by spending.
- Analyse customer order frequency and repeat purchases.
- Identify customers who have never placed an order.
- Rank customers by lifetime spending.

### Product Analysis
- Identify best-selling products by quantity.
- Find products priced above average.
- Identify the second most expensive product.
- Find products that have never been ordered.

### Category Analysis
- Compare categories by revenue and quantity sold.


## Key Findings

- Total revenue generated: ₹2,10,500.
- Electronics was the highest-revenue category, generating ₹1,85,000.
- Laptop was the highest-revenue product, generating ₹1,10,000.
- Aarav was the highest-spending customer, with total spending of ₹69,500.
- Average Order Value (AOV): ₹30,071.43.
- A total of 7 orders were placed in June 2025.
- Aarav and Priya were identified as repeat customers.
- One customer had not placed any orders.


## Tools Used

- MySQL
- MySQL Workbench
- Notepad (for README documentation)


## How to Run the Project

1. Install MySQL Server and MySQL Workbench.
2. Open the provided SQL file in MySQL Workbench.
3. Execute the SQL script to create the database and tables.
4. Run the analysis queries to explore sales and customer data.


##  Author 

- B.Tech E&TC Student
