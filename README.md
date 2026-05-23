# DVD Rental Business Analysis — SQL

## Project Overview
A business intelligence analysis of a DVD rental store database using 
advanced SQL queries. This project demonstrates real-world SQL skills 
including multi-table JOINs, CTEs, Window Functions, and aggregations.

## Database
PostgreSQL dvdrental database — a classic relational database with 15 
tables covering films, customers, rentals, payments, staff, and inventory.

## Business Questions Answered

### 1. Top 10 Most Rented Films
Identified the highest demand titles to support inventory decisions.
- Finding: Bucket Brotherhood (Travel) leads with 34 rentals

### 2. Revenue by Film Category
Analysed which categories generate the most revenue.
- Finding: Sports is the top revenue-generating category

### 3. Top 10 Customers by Spending
Identified most valuable customers for retention targeting.
- Finding: Eleanor Hunt — 45 rentals, $211.55 total spend

### 4. Films Never Rented
Found 43 films that have never been rented — inventory optimization opportunity.
- These are candidates for discounting or removal from inventory

### 5. Monthly Revenue Trend
Tracked revenue growth month over month using CTE and Window Functions.
- Finding: Peak revenue in April 2007 ($28,559)
- Sharp decline in May 2007 (-$28,045) — end of business period

## SQL Concepts Used
- Multi-table JOINs (up to 5 tables in one query)
- LEFT JOIN with NULL filtering
- CTEs (Common Table Expressions)
- Window Functions (LAG)
- Aggregations (SUM, COUNT, AVG, ROUND)
- Date functions (DATE_TRUNC, TO_CHAR)
- String concatenation

## Files
- `dvd_rental_analysis.sql` — all 5 queries with comments
- `top_10_rented_films.csv` — query 1 results
- `revenue_by_category.csv` — query 2 results
- `top_10_customers.csv` — query 3 results
- `films_never_rented.csv` — query 4 results
- `monthly_revenue_trend.csv` — query 5 results

## Tools Used
- PostgreSQL 18
- pgAdmin 4