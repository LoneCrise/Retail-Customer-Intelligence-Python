# Retail Customer Intelligence & Revenue Analytics Using Python

## Project Overview

This project explores retail business performance through an end-to-end data analytics approach using Python. It focuses on understanding sales performance, customer purchasing behaviour, customer value, retention, revenue concentration and product returns.

The project uses more than 499,000 records across seven interconnected datasets to generate meaningful business insights and support data-driven decision-making.

## Project Objectives

- Analyse monthly sales and product category performance.
- Understand customer purchasing behaviour.
- Identify high-value customers through CVE segmentation.
- Measure repeat purchasing and customer retention.
- Analyse customer acquisition cohorts.
- Evaluate revenue concentration using Pareto analysis.
- Understand product return reasons and refund patterns.
- Generate actionable business recommendations.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and processing |
| Pandas | Data cleaning, transformation and analysis |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Analysis and documentation |
| Pathlib | File and directory management |

## Dataset Description

The project uses seven interconnected synthetic retail datasets.

| Dataset | Records |
|---|---:|
| Customers | 26,000 |
| Orders | 90,000 |
| Order Items | 200,000 |
| Products | 1,500 |
| Payments | 90,000 |
| Shipments | 83,885 |
| Returns | 8,000 |
| Total | 499,385 |

## Project Workflow

### 1. Data Preparation

- Data loading and exploration.
- Missing value and duplicate analysis.
- Data quality and consistency checks.
- Data cleaning and transformation.
- Dataset merging and relationship validation.
- Creation of analysis-ready datasets.

### 2. Sales and Customer Analysis

- Eligible sales identification.
- Monthly revenue analysis.
- Product category performance.
- Sales trend visualization.
- Business performance interpretation.

Only delivered orders with captured payments are considered eligible completed sales.

### 3. Customer Retention Analysis

- Historical customer value analysis.
- Customer Value Evaluation (CVE) segmentation.
- Customer purchase frequency analysis.
- Repeat purchase rate calculation.
- Customer acquisition cohort analysis.
- Cohort retention heatmap.

Customers are classified into four segments:

- High Value Frequent
- High Value Occasional
- Regular
- One-time

### 4. Revenue Concentration Analysis

- Customer-wise revenue contribution.
- Top 20% customer revenue analysis.
- Cumulative revenue distribution.
- Pareto principle evaluation.
- Revenue concentration visualization.

### 5. Returns and Refund Analysis

- Return transaction tracing.
- Completed refund identification.
- Category-wise refund analysis.
- Refund KPI calculation.
- Return reason analysis.
- Refund amount visualization.

### 6. Final Project Summary

- Executive KPI summary.
- Consolidation of analytical findings.
- Validation of key business metrics.
- Business interpretation and recommendations.

## Key Performance Indicators

| Business Metric | Result |
|---|---:|
| Eligible Purchasing Customers | 25,258 |
| Eligible Customer Revenue | $43,819,055.79 |
| Repeat Purchasing Customers | 20,092 |
| Repeat Purchase Rate | 79.55% |
| High-Value Customer Share | 24.66% |
| High-Value Customer Revenue Share | 55.42% |
| Top 20% Customer Revenue Share | 48.96% |
| Customer Share Required for 80% Revenue | 48.38% |
| Completed Refund Records | 5,643 |
| Total Refunded Amount | $1,012,878.51 |
| Average Refund Amount | $179.49 |
| Order-Level Refund Rate | 4.46% |

## Key Business Findings

### Sales Performance

- Eligible customer revenue reached approximately $43.82 million.
- November 2025 recorded the highest monthly revenue at $2.45 million.
- Tents emerged as the highest-revenue product category.

### Customer Value

- High-value customer segments represented 24.66% of eligible purchasing customers.
- These segments contributed 55.42% of eligible customer revenue.

### Customer Retention

- Approximately 79.55% of eligible purchasing customers made repeat purchases.
- Cohort analysis identified differences in retention patterns across customer acquisition periods.

### Revenue Concentration

- The top 20% of customers contributed 48.96% of eligible customer revenue.
- Approximately 48.38% of customers were required to generate 80% of cumulative revenue.
- The traditional 80/20 Pareto principle was not observed in this dataset.

### Returns and Refunds

- A total of 5,643 completed refund records were identified.
- Completed refunds amounted to approximately $1.01 million.
- Wrong size was the most common return reason, accounting for 29.55% of all return records.
- Wrong-size returns generated approximately $300,176 in completed refunds.

## Business Recommendations

- Develop targeted retention strategies for high-value customers.
- Encourage one-time customers to make repeat purchases.
- Improve product sizing information and product descriptions.
- Monitor category-level refund performance.
- Review inventory and marketing strategies for high-performing categories.
- Use cohort analysis to monitor long-term customer retention.
- Evaluate customer revenue concentration regularly.

## Repository Structure

retail-customer-intelligence-python/
    README.md
    requirements.txt
    notebooks/
        1_Data_Preparation.ipynb
        2_Sales_Customer_Analysis.ipynb
        3_Customer_Retention_Analysis.ipynb
        4_Revenue_Concentration_Analysis.ipynb
        5_Returns_Refund_Analysis.ipynb
        6_Final_Project_Summary.ipynb
    Project_data/
    data/
        processed/
    outputs/
        charts/
        tables/

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Place the seven source CSV datasets in the Project_data folder.
4. Update the project root path in the notebooks.
5. Open Jupyter Notebook or JupyterLab.
6. Execute the six notebooks in numerical order.
7. Review the generated charts, tables and executive KPI summary.

## Project Limitations

- The project uses synthetic retail data.
- Customer value is based on historical purchasing behaviour rather than predicted lifetime value.
- Customer segmentation uses spending and purchase frequency.
- Recent acquisition cohorts have shorter observation periods.
- Completed refunds are reported separately from eligible sales.
- The findings represent observed patterns and do not establish causal relationships.

## Future Scope

- Predictive customer lifetime value modelling.
- Customer churn prediction.
- Sales and revenue forecasting.
- Product recommendation systems.
- Interactive Power BI dashboards.
- Customer retention strategy evaluation.

## Conclusion

This project demonstrates how Python can be used to transform raw retail data into meaningful business insights. By combining data preparation, customer analytics, retention analysis, revenue concentration and refund analysis, the project provides a structured approach to understanding retail business performance.
