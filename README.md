# 🛒 E-Commerce Relational Data Analysis & Customer Intelligence

An end-to-end Exploratory Data Analysis (EDA) and business intelligence visualization suite built on a multi-table relational dataset (`customers.csv`, `products.csv`, and `sales.csv`) using Python, Seaborn, and Plotly in Google Colab.

---

## 📌 Project Overview

This project unifies relational transaction tables to model customer purchasing patterns, category performance, price elasticity, and revenue drivers. It goes beyond basic descriptive statistics by incorporating advanced business frameworks including **RFM Customer Segmentation**, **Monthly Cohort Retention**, **Pareto Analysis (80/20 Rule)**, and **Cross-Selling Co-Occurrence Matrices**.

---

## 🎯 Objective

* Perform relational SQL-style left joins across transactional, customer, and product datasets
* Analyze temporal sales seasonality across monthly trends and day-of-week buying behaviors
* Execute RFM (Recency, Frequency, Monetary) modeling to segment high-value VIP vs. at-risk buyers
* Quantify revenue concentration (Pareto 80/20 rule) and product price sensitivity
* Map category co-occurrences and build interactive 3-tier hierarchical sales visualizations

---

## 📊 Relational Dataset Architecture

* **`sales.csv`**: Transaction IDs, Customer Keys, Product Keys, Order Dates, Quantities, Unit Revenues
* **`customers.csv`**: Customer Keys, Demographics (Age/Gender), Geographic Locations (City/Region)
* **`products.csv`**: Product Keys, Item Names, Category / Sub-Category Hierarchy, Unit Costs

---

## 📈 Exploratory Data Analysis (EDA) Suite

* **Time-Series Performance:** Monthly Revenue Growth & Day-of-Week Seasonality (Line & Bar Charts)
* **Product & Pricing Elasticity:** Pareto 80/20 Cumulative Revenue Share & Price vs. Quantity Scatter (Dual-Axis & Bubble Plots)
* **Customer Intelligence & RFM:** RFM Quantile Segmentation Breakdown & Customer Recency vs. Spend (Bar & Scatter Plots)
* **Cohort Retention:** Monthly Customer Retention Matrix over Career Lifespan (Heatmap)
* **Market Basket Analysis:** Category Co-Occurrence Matrix across Customer Buying Histories (Heatmap)
* **Interactive Hierarchy:** Region ➔ Category ➔ Product Revenue Distribution (Plotly Sunburst Chart)

---

## 🛠 Tech Stack

* **Language:** Python
* **Environment:** Google Colab
* **Data Processing:** Pandas, NumPy, Collections (Counter, Combinations)
* **Static Visualizations:** Matplotlib, Seaborn
* **Interactive Visualizations:** Plotly Express

---

## 🚀 Workflow

1. Load relational tables (`sales`, `customers`, `products`) and execute key-based left merges
2. Clean data headers, parse timestamp objects, and calculate aggregated financial metrics (AOV, Recency, Lifetime Spend)
3. Compute RFM quantile scores (1–4) and assign behavioral customer segment labels
4. Construct co-occurrence basket matrices and cohort retention percentages
5. Render a 16-cell visualization pipeline highlighting operational and executive sales insights

---

## 🤖 Key Insights

* **Revenue Concentration:** ~20% of catalog SKUs generate nearly 80% of total revenue volume (Pareto Principle verified).
* **Customer Segmentation:** VIP/Champion segments account for over 50% of total monetary value despite comprising a smaller share of overall customer count.
* **Cross-Selling Dynamics:** High co-occurrence rates exist between core electronics and accessory categories, signaling key cross-selling bundles.
* **Seasonality:** Order volume and Average Order Value (AOV) show clear day-of-week peaks toward mid-week and weekend shopping windows.

---

## 📊 Results

* Unified 3 relational CSV files into a master analytical dataset without record loss
* Computed RFM scores and monthly customer retention matrices across multi-year purchase windows
* Built 16 distinct static and interactive visualizations ready for executive reporting

---

## 🔮 Future Improvements

* Train predictive machine learning models (XGBoost) to forecast future customer lifetime value (CLV)
* Implement Association Rule Mining (Apriori Algorithm) for market basket support/confidence scoring
* Deploy an interactive executive dashboard using Streamlit
