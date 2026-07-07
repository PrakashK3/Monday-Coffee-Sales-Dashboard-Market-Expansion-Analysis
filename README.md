# Monday-Coffee-Sales-Dashboard-Market-Expansion-Analysis
End-to-End Data Analytics Project | SQL • Power BI • Excel
Monday Coffee is a fictional coffee company selling a wide range of coffee products across major Indian cities. This project performs an end-to-end data analysis on their sales data to uncover business insights and recommend the best cities for market expansion.

📌 Project Overview

Objective

Analyze sales performance across all cities and products
Identify high-revenue and high-growth markets
Understand customer behavior and purchasing patterns
Recommend the Top 3 cities for new store expansion

Dataset

Sales transactions with product, customer, city, and date info
City-level data including population and estimated rent
Product catalog with pricing
Customer master data

Tools & Technologies

ToolPurposePostgreSQLSQL queries for data extraction and analysisPower BIInteractive dashboard and data visualizationExcelRaw data storage and preprocessing

📊 KPI Summary

KPI MetricValueDescription☕ Total Revenue₹6.07MAcross all cities and products📦 Total Orders10.39KSales transactions recorded👥 Total Customers497Unique customers in dataset🛒 Total Products28Coffee products in catalog⭐ Avg Order Value₹584.35Per transaction average🌟 Avg Rating3.99 / 8Customer satisfaction score

Key Observations:

Total revenue of ₹6.07M demonstrates strong market presence across Indian cities.
With 497 unique customers and 10,390 orders, the average customer placed ~21 orders.
An average order value of ₹584 indicates a premium positioning in the coffee market.
Average rating of 3.99 out of 8 suggests room for product/service quality improvement.

🏙️ City-wise Performance Analysis

CityRevenueOrdersUnique CxGrowth PotentialPune₹12,58,2902,13552HighChennai₹9,44,1201,60145HighBangalore₹8,60,1101,46440MediumJaipur₹5,20,0001,10069HighDelhi₹4,80,0001,05068HighMumbai₹3,20,00085038Medium

Pune leads with ₹12,58,290 — contributing 20.78% of total revenue.
Chennai and Bangalore are strong second and third performers.
Jaipur and Delhi show moderate revenue but stand out on customer acquisition metrics.
Jaipur leads with 69 unique customers — the highest in the dataset.

🛍️ Product Performance

Top Selling Products by Revenue:

Cold Brew Coffee — ₹11,93,000 (highest revenue product)
Coffee Beans (500g) — ₹7,31,000
Coffee Gift Set — ₹4,86,000
Ground Espresso — ₹4,45,000
Tote Bag with Coffee — ₹3,88,000

A SQL window function (RANK() OVER (PARTITION BY city)) was used to identify the #1 selling product in each city. Cold Brew Coffee consistently appears as the top product across most cities.

📈 Monthly Sales Trend

MonthRevenueNoteJanuary₹5,68,000Moderate startFebruary₹6,27,000Steady growthMarch₹7,24,000Peak Q1 performanceApril₹3,15,000Significant dipMay–Aug—Recovery phaseSeptember₹5,59,000Mid-year stabilizationOctober₹6,87,000Pre-festive spikeNovember₹7,09,000Festive season peakDecember₹5,72,000Year-end close

Insight: March and November are the strongest sales months — ideal timing for marketing campaigns and new product launches.

👥 Customer Analysis

Repeat Customers: Pune and Chennai have the highest repeat customer counts; Jaipur shows surprising loyalty despite lower revenue.
Coffee Consumer Estimates (25% of population assumed to consume coffee):

Delhi — 7.75M estimated consumers (highest potential)
Mumbai — 5.1M consumers
Kolkata — 3.7M consumers

Avg Sale per Customer: Ahmedabad (₹611) > Chennai (₹589) > Bangalore (₹587)

🎯 Market Expansion Recommendation

RankCityAvg Sale/CxAvg Rent/CxKey MetricReason🥇Pune₹24,197₹2942,135 ordersHighest sales, lowest rent-to-revenue ratio🥈Delhi₹11,035₹3307.75M consumersHighest coffee consumer base, low rent🥉Jaipur₹11,644₹15669 unique cxMost unique customers, lowest rent

🥇 Pune — Best Overall Market

Highest revenue (₹12,58,290) and order count (2,135)
Moderate estimated rent (₹294/customer) — strong ROI
Proven customer base with high repeat purchase rate

🥈 Delhi — Highest Growth Potential

7.75M estimated coffee consumers — largest untapped market
68 unique customers already show product-market fit
Revenue and orders expected to scale significantly with store presence

🥉 Jaipur — Best Efficiency Market

Highest number of unique customers (69) in the entire dataset
Lowest rent per customer (₹156) — most cost-efficient expansion
Ideal for a low-investment, high-loyalty store model

🧮 SQL Analysis — Key Queries

All analysis was performed using PostgreSQL.

Top 5 Revenue Generating Cities

sqlSELECT c.city_name, SUM(s.total) AS revenue
FROM city AS c
JOIN customers AS cs ON c.city_id = cs.city_id
JOIN sales AS s ON s.customer_id = cs.customer_id
GROUP BY c.city_name
ORDER BY revenue DESC
LIMIT 5;

Average Sale vs Rent per City

sqlSELECT c.city_name,
       SUM(s.total) / COUNT(DISTINCT s.customer_id) AS avg_sale_per_cx,
       MAX(c.estimated_rent) / COUNT(DISTINCT s.customer_id) AS avg_rent_per_unique_cx
FROM city AS c
JOIN customers AS cs ON c.city_id = cs.city_id
JOIN sales AS s ON cs.customer_id = s.customer_id
GROUP BY 1
ORDER BY 2 DESC;

Repeat Customer Analysis

sqlSELECT city_name, COUNT(*) AS repeat_customers
FROM (
    SELECT s.customer_id, c.city_name, COUNT(sale_id)
    FROM city AS c
    JOIN customers AS cs ON c.city_id = cs.city_id
    JOIN sales AS s ON s.customer_id = cs.customer_id
    GROUP BY 1, 2
    HAVING COUNT(sale_id) > 1
) AS sub
GROUP BY 1
ORDER BY 2 DESC;

Best Selling Product per City (Window Function)

sqlSELECT city_name, product_name, qty
FROM (
    SELECT c.city_name, p.product_name,
           COUNT(s.product_id) AS qty,
           RANK() OVER (
               PARTITION BY c.city_name
               ORDER BY COUNT(s.product_id) DESC
           ) AS rnk
    FROM city AS c
    JOIN customers AS cs ON c.city_id = cs.city_id
    JOIN sales AS s ON s.customer_id = cs.customer_id
    JOIN products AS p ON s.product_id = p.product_id
    GROUP BY 1, 2
) AS ranked
WHERE rnk = 1;

📉 Power BI Dashboard

An interactive Power BI dashboard was built to visualize all insights.

Dashboard Components:

6 KPI Cards — Revenue, Orders, Customers, Products, Avg Order Value, Avg Rating
Revenue by City — Bar chart showing city-wise revenue ranking
Revenue by Product — Horizontal bar chart for product performance
Month-wise Sales Trend — Line chart showing seasonality
Order Count by City — Horizontal bar chart
Top 10 Customers Table — Scrollable customer detail view
Revenue Contribution % — Donut chart with city-wise share
Filter Panel — City, Month, and Product slicers for dynamic filtering

Design Theme: A custom dark espresso theme with amber gold accents, reflecting the Monday Coffee brand identity. Built on a 16:9 wide canvas layout optimized for presentation.

✅ Conclusion

This end-to-end data analytics project demonstrates the full data analysis workflow — from raw CSV data through SQL-based analysis to interactive Power BI dashboards.

Key Takeaways:

🥇 Pune is the strongest performing market and the #1 expansion priority.
🥈 Delhi offers the largest consumer potential with manageable rent costs.
🥉 Jaipur is the most cost-efficient market with excellent customer loyalty metrics.
Cold Brew Coffee is the top revenue-generating product across all cities.
November and March are peak sales months — ideal for promotional campaigns.
SQL window functions (RANK, PARTITION BY) are powerful tools for city-level product ranking.
