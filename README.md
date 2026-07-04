# E-Commerce Customer Segmentation & Sales Analytics Dashboard

An interactive Power BI dashboard analyzing UK-based e-commerce transaction data to segment customers using RFM analysis and identify key sales and product trends.

## Business Problem
Which customer segments and products are actually driving profitable, repeat revenue — and which customers are at risk of churning? This project uses RFM (Recency, Frequency, Monetary) segmentation to distinguish high-value, loyal customers from one-time or lapsing buyers.

## Tools Used
- **Power Query** – data cleaning and transformation
- **Power BI** – data modeling (DAX), RFM scoring, and dashboard visualization
- **Dataset:** Online Retail II (UCI Machine Learning Repository), ~1M transaction line items from a UK-based online retailer, Dec 2009–Dec 2011

## Dashboard Pages
1. **Sales Overview** – Total Revenue, Orders, AOV, and Customers as KPIs; monthly revenue trend; top products by revenue
2. **Customer Segmentation (RFM)** – Customer count and revenue contribution by RFM segment (Champions, Loyal, At Risk, Lost); RFM scatter plot; customer detail table
3. **Product & Country Analysis** – Revenue by country (map), top countries and products, average order value by country

## Methodology
Customers were scored 1–5 on Recency, Frequency, and Monetary dimensions using quintile ranking, then grouped into business-friendly segments (Champions, Loyal Customers, At Risk, Lost) using DAX.

## Key Insights
- Total revenue: **£[X]** across **[X]** orders from **[X]** unique customers
- **Champions** represent **[X]%** of customers but drive **[X]%** of total revenue
- **At Risk** customers represent **£[X]** in historical value — a target for win-back campaigns
- Clear seasonal spike in **November-December**, consistent with holiday shopping behavior
- **[Country]** is the largest market outside the UK

## Files
- `Ecommerce_RFM_Dashboard.pbix` – Power BI dashboard file
- `BRD_Ecommerce_RFM_Dashboard.docx` – Business Requirements Document

## Data Source
[Online Retail II – UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii)
