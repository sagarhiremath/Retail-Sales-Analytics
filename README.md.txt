# Retail Sales & Customer Performance Analytics

## 📌 Project Overview
This project demonstrates an end-to-end retail analytics pipeline using Python, MySQL, and Power BI.

The objective was to analyze sales performance, profitability, customer behavior, and discount impact using a structured relational database and interactive dashboard.

---

## 🛠 Tech Stack
- Python (Pandas) – Data Cleaning & Transformation
- MySQL – Relational Database Design
- SQL – Analytical Queries
- Power BI – Dashboard Visualization

---

## 🗄 Database Schema
The project follows a normalized relational schema:

- customers
- products
- orders
- sales (fact table)

Relationships:
- customers → orders
- orders → sales
- products → sales

---

## 📊 Key KPIs
- Total Revenue: 2.30M
- Total Profit: 286K
- Profit Margin: 12.47%
- Total Orders: 5009
- Total Customers: 793

---

## 📈 Insights
- Sales steadily increased from 2014 to 2017.
- Technology is the highest revenue-generating category.
- Higher discounts significantly reduce profitability.
- A small group of products drives majority of profits.

---

## 🚀 How to Run

1. Create database using schema.sql
2. Load data using load_data.sql
3. Run analysis queries
4. Open Power BI file to explore dashboard

---

## 💡 Author
Sagar Hiremath