# Customer-Demographics-and-Sales-Analysis-Python

# Project Overview

This project performs end-to-end Data Cleaning and Exploratory Data Analysis (EDA) on 11,200+ festive retail transactions using Python. The objective is to identify high-value customer segments, top-performing geographical markets, and high-revenue product categories to support data-driven marketing and inventory decisions.

# Tech Stack & Libraries Used

• Language: Python
• Data Manipulation & Cleaning: Pandas, NumPy
• Data Visualization: Matplotlib, Seaborn

# Data Cleaning & Preparation Steps

• Removed irrelevant/empty columns and handled missing values in the Amount column.
• Standardized data types for accurate analysis (e.g., converted User_ID from int to str as a unique key identifier and cast Amount to integer).
• Performed multi-dimensional aggregations (groupby) to analyze order volume and revenue across customer attributes.

# Key Insights & Findings

• Gender & Marital Status: Unmarried female customers are the primary revenue drivers, contributing ~70% of total sales (₹7.43 Cr across 19,548 orders) compared to male customers (₹3.19 Cr across 8,433 orders).
• Age Group: Customers aged 26–35 years generate the highest order volume and revenue, followed by the 36–45 and 18–25 age brackets.
• Top States: Uttar Pradesh, Maharashtra, and Karnataka lead in both total orders and sales revenue.
• Occupation: Buyers working in the IT Sector, Healthcare, and Aviation exhibit the strongest purchasing power.
• Product Categories & Top SKUs: While Clothing & Apparel leads in order count, Food generates the highest overall revenue, followed by Electronics & Gadgets. Top-selling product IDs include P00265242, P00110942, and P00237542.

# Business Recommendations

1. Targeted Marketing: Focus festive ad campaigns and personalized offers on unmarried women aged 26–35 in top-performing states (UP, Maharashtra, Karnataka).
2. Inventory Optimization: Ensure high stock availability for Food, Clothing, and Electronics—especially top SKUs like P00265242—to maximize peak-season revenue.

# Repository Structure

• README.md — Project documentation, methodology, and business insights.
• *.ipynb — Jupyter Notebook containing the complete Python code, data cleaning steps, and visualizations..
