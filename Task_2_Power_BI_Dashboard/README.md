# Task 2: Power BI Sales & Profit Dashboard

## Project Overview

This project presents an interactive Power BI dashboard
developed to analyse Superstore sales performance,
profitability, customer segments, and product categories.

The dashboard transforms retail sales data into visual
business insights, enabling users to explore revenue
trends, profitability, and performance across different
business dimensions.

## Project Objectives

- Develop an interactive sales and profitability dashboard.
- Design a star schema for efficient data modelling.
- Analyse monthly sales and profit trends.
- Evaluate year-over-year sales growth.
- Compare profitability across customer segments.
- Analyse product category and subcategory performance.
- Enable dynamic filtering by region and year.

## Tools and Technologies

- Microsoft Power BI
- Power Query
- DAX
- Data Modelling
- Data Visualisation

## Data Modelling

A star schema was implemented to organise the dataset
and support analysis across multiple business dimensions.

### Fact Table
Fact_Orders
- Sales
- Profit
- Quantity
- Customer and product identifiers

### Dimension Tables

Dim_Customer
- Customer ID
- Customer Name
- Customer Segment

Dim_Product
- Product ID
- Product Name
- Category
- Subcategory

Dim_Date
- Date
- Day
- Day Name

The dimension tables are connected to the fact table
through one-to-many relationships.

## Dashboard Features

### 1. Sales Performance
- Monthly sales trend analysis.
- Sales comparison across product categories.
- Year-over-year sales growth monitoring.

### 2. Profitability Analysis
- Monthly profit performance.
- Profit contribution by customer segment.
- Profit distribution across product categories.

### 3. Product Performance
- Sales performance by product category.
- Subcategory-level sales analysis.
- Product contribution to overall revenue.

### 4. Interactive Filtering
- Regional performance filtering.
- Year-based analysis.
- Dynamic dashboard interactions.

## Key Dashboard Observation

The dashboard displays a year-over-year sales
growth rate of 46.88% in the captured view.

Technology records the highest category sales
among the three categories displayed.

## Project Deliverables

- Interactive Power BI dashboard
- Star schema data model
- Sales and profitability visualisations
- Business performance analysis
  
  ## Project Screenshots

### Power BI Sales Dashboard

![Superstore Sales Dashboard](Dashboard.png)

### Star Schema Data Model

![Star Schema](Star%20Schema.png)

## Project Note

This repository contains screenshots and documentation
of the Power BI project.

The original Power BI report file (.pbix) is not
included in this repository.

## Author

Margaret Wanjiko

Data Analytics | Power BI | Python | SQL | Excel<img width="880" height="346" alt="Star Schema" src="https://github.com/user-attachments/assets/2a9beee3-ca84-4444-aa93-d15e7e1f0a5b" />
<img width="960" height="540" alt="Screenshot 2026-11-26 164010" src="https://github.com/user-attachments/assets/009321bd-6f91-425b-8fc2-7d43e5248d4c" />

