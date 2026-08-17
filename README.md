# STTHK3033 Information Visualization — Section B Dashboard

A four-page interactive Power BI dashboard built for the Section B final assignment, exploring a synthetic retail dataset across four visualization themes: temporal/multivariate trends, hierarchical product structure, customer sentiment, and relational network analysis.

🔗 **Public Dashboard Link:** https://app.powerbi.com/view?r=eyJrIjoiOWM4YjhmYTYtYmU4MC00MzAzLTk0ZmMtM2E0NTZkZTJkYTRiIiwidCI6ImQ0OTRlMTEzLTUyOGUtNDBhYi05MGQ5LTE2MmRlMmZjYTNmMyIsImMiOjEwfQ%3D%3D

---

## Overview

The dashboard analyses four related datasets (sales/traffic, product hierarchy, customer reviews, customer network) to demonstrate a range of information visualization techniques required for the assignment — multivariate time series, hierarchical treemaps, sentiment/text visualization, and network graphs — then ties them together into a single four-page Power BI report.

**Headline figures (2021–2022):**
- 3,650 daily sales/traffic records across 27 products, 3 categories, and 9 sub-categories
- Total revenue of 27,913,383.19 and total profit of 6,441,549.85 across 91,279 units sold
- 200 customer reviews with an average sentiment score of ~0.02 (near-neutral overall)
- 150 "bought-together" relationships mapped across 50 customers

---

## Repository Contents

| File | Description |
|---|---|
| `STTHK3033_FA_SectionB.xlsx` | Source dataset (4 sheets: Sales_Traffic, Product_Hierarchy, Customer_Reviews, Customer_Network) |
| `STTHK3033_299403_FA_SectionB.pbix` | Power BI dashboard file — data model, DAX measures, and visualisations |
| `README.md` | This file |

---

## Dataset

| Sheet | Rows | Description |
|---|---|---|
| `Sales_Traffic` | 3,650 | Daily Date, Product_ID, Revenue, Volume, Profit, Web_Traffic, and Conversion_Rate — the temporal/multivariate data |
| `Product_Hierarchy` | 27 | Product_ID mapped to Product_Name, Category, Sub_Category, SKU, and Unit_Cost — the hierarchical data |
| `Customer_Reviews` | 200 | Review_ID, Product_ID, Customer_ID, free-text Review_Text, Sentiment_Score, and Date — the sentiment/text data |
| `Customer_Network` | 150 | Source_Customer_ID, Target_Customer_ID, Relationship_Type ("Bought_Together"), and Frequency — the network/relational data |

---

## Dashboard Pages

1. **Overview** — KPI cards, Revenue and Profit Trend (line chart), Web Traffic vs. Conversion Rate (scatter), Revenue by Category (clustered bar), with year/category slicers
2. **Product and Sales** — Revenue by Sub-Category, Total Cost by Category treemap (coloured by profit margin), and a Product-Level Cost & Revenue breakdown table
3. **Customer Sentiment and Feedback** — Average Sentiment Score by Category, a customer feedback word cloud, and Sentiment Trend Over Time
4. **Supply Chain and Network** — Top 10 Most Frequent Customer Connections, a Customer Network Details table, and a network graph visualising customer purchase relationships

---

## Methodology

- **Data preparation** — Power Query transformations to clean and shape the four source sheets ahead of modelling
- **Data modelling** — relationships built across Sales_Traffic, Product_Hierarchy, Customer_Reviews, and Customer_Network to support cross-filtering between pages
- **DAX measures** — custom measures for revenue, profit, profit margin, and traffic/conversion metrics
- **Custom visuals** — Word Cloud and Network Graph custom visuals used for the sentiment and network analysis pages, alongside a treemap with conditional formatting and synced slicers across pages

---

## Limitations

- Sentiment scores are synthetically generated and don't consistently align with the polarity of the review text (e.g. a positive-sounding review can carry a negative score) — a known characteristic of this coursework dataset rather than a real-world signal
- Product, customer, and review data are synthetic/simulated for the purposes of the assignment and don't represent a real business
- Dataset is static — no modelling of seasonality drivers, inflation, or external market factors beyond what's captured in the two-year date range
