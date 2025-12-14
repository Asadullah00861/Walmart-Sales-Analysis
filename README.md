# Walmart Sales Analysis

## 📌 Project Overview

This project includes data cleaning using python and focuses on "Exploratory Data Analysis" (EDA) and "business-driven SQL queries" performed on a Walmart sales dataset using PostgreSQL. The goal is to extract meaningful insights related to sales performance, customer behavior, payment methods, profitability, and branch-level trends.

The analysis answers real-world business questions using SQL, making it suitable for **data analyst portfolios**, **SQL practice**, and **academic projects**.

---

## 🗂 Dataset Description

The dataset contains Walmart transaction-level sales data with the following key attributes:

* `invoice_id`
* `branch`
* `city`
* `category`
* `unit_price`
* `quantity`
* `payment_method`
* `rating`
* `date`
* `time`
* `profit_margin`

---

## 🛠 Tools & Technologies

* SQL (PostgreSQL compatible syntax)
* Relational Database (Table name: `walmart`)
* PGAdmin4
* Visual Studio Code (Python)


---

## 🔍 Exploratory Data Analysis (EDA)

Key initial checks performed:

* Total number of records in the dataset
* Number of transactions by payment method
* Number of distinct branches
* Maximum quantity sold in a single transaction

---

## 📊 Business Problems & SQL Queries

### 1️⃣ Payment Method Analysis

* Identified different payment methods
* Calculated total transactions and quantity sold per method

### 2️⃣ Highest Rated Category

* Determined the category with the highest average customer rating

### 3️⃣ Busiest Day per Branch

* Found the day with the highest number of transactions for each branch

### 4️⃣ Quantity Sold by Payment Method

* Calculated total quantity sold for each payment method

### 5️⃣ Rating Analysis by City & Category

* Computed average, minimum, and maximum ratings for each category within each city

### 6️⃣ Profit Analysis

* Calculated total profit per category using:

  ```
  total_profit = unit_price × quantity × profit_margin
  ```
Ranked categories from highest to lowest profit

 7️⃣ Preferred Payment Method per Branch

* Identified the most commonly used payment method for each branch

### 8️⃣ Sales Shift Classification

* Categorized sales into:

  * Morning
  * Afternoon
  * Evening
* Counted total invoices per shift

### 9️⃣ Year-over-Year Revenue Decrease

* Compared revenue between **2022 and 2023**
* Identified **top 5 branches** with the highest revenue decrease ratio

---

## 📈 Key Insights

* Customer payment preferences vary significantly across branches
* Certain product categories consistently outperform others in profitability
* Sales volume is highly influenced by time-of-day and branch location
* Some branches experienced a notable revenue decline year-over-year

---

## 📁 Project Structure

```
📦 Walmart-Sales-SQL-Analysis
 ┣ 📜 README.md
 ┣ 📄 Walmart Sales project.docx
 ┗ 📄 SQL Queries.sql (optional)
```

---

## 🚀 How to Use

1. Import the dataset into your SQL database
2. Create a table named `walmart`
3. Run the SQL queries provided in the project file
4. Analyze the results for insights

---

## 📌 Future Improvements

* Add visualizations using Power BI / Tableau
* Optimize queries for large datasets
* Perform customer segmentation analysis
* Add stored procedures and views

---

 👤 Muhammad Arslan Arshad
Aspiring Data Analyst | SQL | Data Analytics | Python | Data Science




