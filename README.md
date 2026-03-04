# zepto-sql-data-analysis
SQL Data Analysis Project on Zepto E-commerce Inventory Dataset using PostgreSQL.
# 🛒 Zepto E-commerce SQL Data Analyst Project

## Project Overview

This project analyzes an **e-commerce inventory dataset scraped from Zepto**, one of India’s fastest-growing quick-commerce platforms.
The goal of this project is to simulate a **real-world data analyst workflow** using SQL, starting from raw data exploration to generating business insights.

## Tools & Technologies

* PostgreSQL
* SQL
* Data Analysis
* GitHub (Project Documentation)

## Dataset Description

The dataset contains product-level inventory information from Zepto including:

* Product Name
* Category
* MRP (Maximum Retail Price)
* Discount Percentage
* Discounted Selling Price
* Available Quantity
* Product Weight
* Out of Stock Status

## Key Analysis Performed

The project answers several business-relevant questions using SQL:

* Product pricing analysis
* Discount trends across products
* Category-wise product distribution
* Out-of-stock product analysis
* Inventory quantity insights
* Price comparison between MRP and selling price

## Example SQL Analysis

Example query used in the project:

```sql
SELECT category, COUNT(*) AS total_products
FROM zepto
GROUP BY category
ORDER BY total_products DESC;
```

## Project Objective

The objective of this project is to **demonstrate practical SQL skills for data analysis**, including:

* Data exploration
* Data aggregation
* Business-driven SQL queries
* Extracting insights from raw datasets

## Skills Demonstrated

* SQL Data Analysis
* Data Exploration
* Business Insight Generation
* Relational Database Querying
