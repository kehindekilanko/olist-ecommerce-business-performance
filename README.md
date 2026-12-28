# Olist E-commerce Business Performance Analysis

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow?logo=powerbi)
![Dataset](https://img.shields.io/badge/Dataset-Kaggle-blue)
![Project](https://img.shields.io/badge/Project-E--commerce%20Analytics-green)

## Project Overview

This project analyzes the Brazilian E-Commerce Public Dataset by Olist to evaluate business performance across sales, customers, products, sellers, delivery operations, and customer satisfaction.

Using Microsoft Power BI, I developed an interactive three-page dashboard to transform raw e-commerce data into actionable business insights. The analysis focuses on identifying revenue drivers, evaluating seller performance, understanding delivery efficiency, and investigating factors influencing customer satisfaction.

The goal is to provide stakeholders with insights that can support better operational decisions, improve customer experience, and drive sustainable business growth.

## Project Objectives

- Evaluate overall e-commerce sales and revenue performance.
- Identify top-performing product categories and sellers.
- Analyze customer purchasing and payment behaviour.
- Measure delivery performance and identify operational bottlenecks.
- Investigate the relationship between delivery delays and customer satisfaction.
- Develop actionable recommendations to improve business performance.

## Tools and Technologies

| Tool | Application |
|---|---|
| Microsoft Power BI | Data transformation, data modelling, DAX, and visualization |
| Power Query | Data cleaning and preparation |
| DAX | KPI calculations and analytical measures |
| Microsoft Excel | Initial data inspection |

## Dataset

**Source:** [Brazilian E-Commerce Public Dataset by Olist – Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The dataset contains approximately 100,000 orders from 2016 to 2018 and provides information on:

- Customers
- Orders
- Order items
- Payments
- Reviews
- Products
- Sellers
- Geolocation
- Product category translations

The raw dataset files are not included in this repository due to their size. They can be downloaded directly from the original Kaggle source.

## Dashboard Overview

The dashboard consists of three analytical pages.

### 1. Business Overview

Provides an executive-level summary of business performance, highlighting revenue, order volume, customer activity, payment methods, and geographic sales distribution.

**Key Performance Indicators**

| KPI | Result |
|---|---:|
| Total Revenue | R$13.59M |
| Total Orders | 99,441 |
| Average Order Value | R$161 |
| Total Customers | 96,096 |
| Average Review Score | 4.09 |
| On-Time Delivery Rate | 93.2% |

**Key Insights**

- São Paulo generated the highest revenue, contributing approximately R$5.2M.
- Rio de Janeiro and Minas Gerais were the next-largest state contributors.
- Credit cards accounted for the largest share of recorded payment value.
- The dashboard provides visibility into monthly revenue trends and weekday sales patterns.

### 2. Products & Sellers

Evaluates product category performance and seller contribution to overall business revenue.

**Key Performance Indicators**

| KPI | Result |
|---|---:|
| Total Sellers | 3,095 |
| Total Payment Value | R$16.01M |
| Unique Products Sold | 32,951 |
| Low-Rated Sellers | 25 |
| Top 10 Categories Revenue Share | 62% |
| Top 10% Sellers Revenue Share | 67.5% |

**Key Insights**

- Health & Beauty was the highest-revenue product category, generating approximately R$1.26M.
- Watches & Gifts and Bed Bath & Table were also major revenue contributors.
- The top 10 product categories generated 62% of total revenue.
- The top 10% of sellers contributed approximately 67.5% of revenue.
- A small group of low-rated sellers presents an opportunity for targeted performance improvement.

### 3. Delivery & Satisfaction

Examines delivery efficiency, late deliveries, cancellation patterns, and customer satisfaction.

**Key Performance Indicators**

| KPI | Result |
|---|---:|
| On-Time Delivery Rate | 93.2% |
| Late Delivery Rate | 6.8% |
| Negative Review Rate | 14.6% |
| Cancellation Rate | 0.6% |
| Average Delivery Time | 12.5 Days |
| Average Review Score When Late | 2.27 |

**Key Insights**

- Delivery performance varied considerably across geographic regions.
- The North recorded the longest average delivery time at 22.5 days, followed by the Northeast at 19.9 days.
- Alagoas recorded the highest late delivery rate at 21.4%.
- Negative reviews increased significantly with delivery delays.
- Orders delivered at least eight days late had a negative review rate of 79.2%, compared with 9.3% for on-time deliveries.

## Key Business Recommendations

Based on the analysis, the following recommendations were identified:

**1. Improve Delivery Operations**
- Prioritize logistics improvements in the North and Northeast regions.
- Investigate states with consistently high late delivery rates.
- Monitor delivery performance by region and logistics partner.

**2. Strengthen Seller Performance Management**
- Introduce targeted performance monitoring for low-rated sellers.
- Establish service quality benchmarks.
- Encourage high-performing sellers to maintain their standards.

**3. Optimize Product Category Strategy**
- Maintain inventory availability for high-performing categories.
- Investigate opportunities to grow categories with lower revenue contributions.
- Monitor category-level revenue concentration to manage dependency risks.

**4. Improve Customer Experience**
- Prioritize proactive communication when deliveries are delayed.
- Investigate the causes of negative reviews.
- Use customer feedback to identify recurring service and fulfillment issues.

## Project Deliverables

| Deliverable | Description |
|---|---|
| Interactive Power BI Dashboard | Three-page business performance dashboard |
| PDF Dashboard Report | Exported report for viewing and review |
| Project Documentation | Methodology, KPIs, findings, and recommendations |

## Access the Dashboard

**Power BI Dashboard (.pbix)**

[Download the Olist Business Performance Dashboard](https://github.com/kehindekilanko/olist-ecommerce-business-performance/releases/download/v1.0.0/Olist.Business.Performance.Dashboard.pbix)

**Dataset**

[Download the original dataset from Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)


## Skills Demonstrated

- Data Cleaning and Transformation
- Exploratory Data Analysis
- Data Modelling
- DAX Measures and Calculated Columns
- KPI Development
- Interactive Dashboard Design
- Business Intelligence
- Data Storytelling
- Business Performance Analysis
- Insight Generation and Recommendations

## Author

**Kehinde Kilanko**

Data Analyst | Business Intelligence | Data Analytics

---

*This project was developed as part of my data analytics portfolio to demonstrate how business data can be transformed into actionable insights using Power BI.*
