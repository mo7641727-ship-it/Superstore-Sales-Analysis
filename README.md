# Superstore Sales & Profit Performance Analysis

## Overview

An interactive Power BI dashboard built to analyze sales, profit, shipping costs, regional performance, and product performance using the Superstore dataset.

The project provides a comprehensive view of business performance across 2011–2014, helping identify key trends, high-performing segments, and major cost drivers.

## Tools & Technologies

* Power BI
* DAX
* Data Modeling
* Data Visualization

## Key Performance Indicators

| Metric                 |   Value |
| ---------------------- | ------: |
| Total Sales            | $12.64M |
| Total Profit           |  $1.47M |
| Profit Margin          |   11.6% |
| Total Orders           |     25K |
| Average Order Value    |    $505 |
| Total Shipping Cost    |  $1.35M |
| Shipping Cost of Sales |   10.7% |

## Dashboard Pages

### 1. Sales & Profit Performance Overview

Provides an executive-level overview of sales and profitability, including:

* Sales and profit trends from 2011–2014
* Profit margin trends
* Sales and profit by category
* Average discount by category
* Relationship between discount and profit
* Dynamic filtering by year, category, region, and order priority

![Sales & Profit Performance Overview](Dashboard/Sales_Profit_Overview.png)

### 2. Shipping & Regional Analysis

Analyzes shipping costs across different shipping modes and regions.

Key areas include:

* Total shipping cost
* Average shipping cost
* Shipping cost as a percentage of sales
* Shipping cost by shipping mode
* Shipping cost by region
* Regional sales and profit comparison

![Shipping & Regional Analysis](Dashboard/Shipping_Regional_Analysis.png)

### 3. Product Performance Analysis

Analyzes product-level and sub-category performance to identify top-selling and most profitable products.

Key areas include:

* Top 10 products by quantity sold
* Top 10 products by sales
* Top 10 products by profit
* Sales and profit by sub-category
* Category-level performance comparison

![Product Performance Analysis](Dashboard/Product_Performance_Analysis.png)

## Key Insights

* Generated $12.64M in total sales and $1.47M in total profit, resulting in an overall 11.6% profit margin.
* Technology generated the highest sales among the three major categories.
* Standard Class was the largest contributor to total shipping costs.
* The Central region recorded the highest shipping cost among the analyzed regions.
* Phones generated the highest sales among the analyzed sub-categories.
* Discount levels showed a noticeable relationship with profitability, with higher discounts associated with weaker profit performance in several segments.

## Dataset

The project uses the Superstore dataset, a widely used retail dataset for business intelligence and data analysis projects.

## Project Structure

```text
Superstore-Sales-Analysis/
│
├── Dashboard/
│   ├── Sales_Profit_Overview.png
│   ├── Shipping_Regional_Analysis.png
│   └── Product_Performance_Analysis.png
│
├── Superstore_Sales_Analysis.pbix
│
└── README.md
```

## Project Objective

The objective of this project was to transform raw retail data into an interactive business intelligence dashboard that provides actionable insights into sales, profitability, shipping costs, regional performance, and product performance.
