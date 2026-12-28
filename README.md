# Olist E-commerce Business Performance Analysis

An end-to-end e-commerce business intelligence project analysing sales performance, product categories, seller contribution, delivery operations and customer satisfaction using Microsoft Power BI.

---

## Project Overview

This project analyses the business performance of Olist, a Brazilian e-commerce marketplace, using the Olist Brazilian E-Commerce Public Dataset.

The objective is to transform raw transactional data into actionable business insights by examining revenue performance, customer purchasing behaviour, product categories, seller contribution, geographical sales distribution, delivery efficiency and customer satisfaction.

The analysis covers September 2016 to October 2018, providing insights into the marketplace's commercial and operational performance.

## Business Objectives

The project aims to:

- Evaluate overall revenue and order performance.
- Identify high-performing product categories and sellers.
- Analyse seller revenue concentration and marketplace dependency.
- Examine geographical sales distribution.
- Evaluate delivery efficiency and late-delivery patterns.
- Understand the relationship between delivery performance and customer satisfaction.
- Identify operational weaknesses and opportunities for business improvement.

## Tools & Technologies

| Tool | Application |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Power Query | Data cleaning and transformation |
| DAX | KPI calculations and analytical measures |
| Data Modelling | Relationship management and analytical modelling |
| Excel / CSV | Source data |

## Dataset

**Source:** Olist Brazilian E-Commerce Public Dataset.

The dataset consists of multiple interconnected CSV files containing information about orders, customers, sellers, products, payments, reviews and geographical locations.

### Dataset Files

- `olist_customers_dataset.csv`
- `olist_geolocation_dataset.csv`
- `olist_order_items_dataset.csv`
- `olist_order_payments_dataset.csv`
- `olist_order_reviews_dataset.csv`
- `olist_orders_dataset.csv`
- `olist_products_dataset.csv`
- `olist_sellers_dataset.csv`
- `product_category_name_translation.csv`

The datasets were integrated and modelled in Power BI to support the different areas of analysis.

## Dashboard Overview

The interactive dashboard consists of three analytical pages.

### 1. Business Overview

Examines the marketplace's overall commercial performance.

**Key Performance Indicators:**
- Total Revenue
- Total Orders
- Average Order Value
- Total Customers
- Average Review Score
- On-Time Delivery Rate

**Key Analyses:**
- Monthly revenue and order trends.
- Order distribution by weekday.
- Revenue contribution by state.
- Total orders by year.
- Payment value by payment type.

### 2. Products & Sellers

Evaluates product category performance and seller contribution.

**Key Performance Indicators:**
- Total Sellers
- Total Payment Value
- Unique Products Sold
- Low-Rated Sellers
- Top 10 Categories Revenue Share
- Top 10% Sellers Revenue Share

**Key Analyses:**
- Top and bottom five product categories by revenue.
- Seller revenue contribution by decile.
- Seller concentration and revenue dependency.
- Seller-level revenue, review scores and late-delivery rates.

### 3. Delivery & Satisfaction

Evaluates operational efficiency and its relationship with customer experience.

**Key Performance Indicators:**
- On-Time Delivery Rate
- Late Delivery Rate
- Negative Review Rate
- Cancellation Rate
- Average Delivery Days
- Average Review Score When Late

**Key Analyses:**
- Average delivery days by region.
- Monthly cancelled orders.
- Monthly on-time delivery trends.
- Negative reviews by delivery outcome.
- Average review scores by delivery outcome.
- States with the highest late-delivery rates.

---

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Revenue | R$13.59M |
| Total Orders | 99,441 |
| Average Order Value | R$161 |
| Total Customers | 96,096 |
| Average Review Score | 4.09 |
| On-Time Delivery Rate | 93.2% |
| Total Sellers | 3,095 |
| Unique Products Sold | 32,951 |

*Note: Headline KPIs use all available data from September 2016 to October 2018. Monthly trends use January 2017 to August 2018.*

## Key Business Insights

### 1. Revenue and Geographical Performance

- The marketplace generated approximately R$13.59M in total revenue.
- São Paulo leads geographical revenue contribution with approximately R$5.2M.
- Credit card payments account for the largest payment value.

### 2. Seller Concentration

- The top 10% of sellers contribute approximately 67.5% of total revenue.
- The top 10 product categories account for 62% of revenue.
- 25 sellers are classified as low-rated and require monitoring.
- Health & Beauty leads category revenue at approximately R$1.26M.

### 3. Delivery Performance

- The marketplace achieves a 93.2% on-time delivery rate.
- Average delivery time is 12.5 days.
- The North region records the longest average delivery time at 22.5 days.
- Alagoas records the highest late-delivery rate at 21.4%.

### 4. Customer Satisfaction

- Negative reviews increase significantly with delivery delays.
- The proportion of 1–2-star reviews rises from 9.3% for on-time deliveries to 79.2% for deliveries delayed by eight or more days.
- Average review scores decline as delivery delays increase.

## Business Recommendations

**1. Reduce Seller Concentration Risk**

Monitor high-revenue sellers and develop strategies to strengthen the contribution of smaller sellers to reduce marketplace dependency.

**2. Improve Delivery Operations**

Prioritise logistics improvements in the North and Northeast regions, where delivery performance requires attention.

**3. Strengthen Customer Experience**

Investigate the causes of delivery delays and introduce proactive customer communication to minimise dissatisfaction.

**4. Monitor Seller Quality**

Develop performance monitoring processes for low-rated sellers using customer reviews and delivery metrics.

**5. Optimise Product Category Performance**

Leverage high-performing categories such as Health & Beauty while identifying opportunities to improve low-performing categories.

**6. Improve Delivery Accountability**

Track delivery performance by region and seller to identify operational bottlenecks and support targeted interventions.

---

## Interactive Power BI Dashboard

The complete interactive Power BI dashboard is available for download.

**[Download Olist Business Performance Dashboard (.pbix)](https://github.com/kehindekilanko/olist-ecommerce-business-performance/releases/download/v1.0.0/Olist.Business.Performance.Dashboard.pbix)**

**Dashboard Report:** See the `Reports` folder for the PDF version.

**Release:** v1.0.0

## Project Deliverables

- Interactive Power BI dashboard.
- Three-page dashboard report.
- Multiple integrated source datasets.
- Business insights and recommendations.
- Data-driven performance analysis.

## Author

**Kehinde Kilanko**

Data Analyst | Business Intelligence | Power BI

[GitHub](https://github.com/kehindekilanko)

---

*This project demonstrates the application of business intelligence, data modelling, analytical thinking and data visualization to real-world e-commerce business problems.*
