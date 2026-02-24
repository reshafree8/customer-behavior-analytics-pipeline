
# 📊 Customer Behavior Analytics – End-to-End Data Project

## 🚀 Project Overview

This project demonstrates a complete end-to-end data analytics workflow — from raw data processing to SQL querying and interactive Power BI dashboard development.

The objective was to analyze customer shopping behavior, uncover business insights, and present them through an executive-level dashboard.

This project simulates a real-world data analyst workflow including:

* Data Cleaning & Feature Engineering
* Database Integration (PostgreSQL)
* SQL Business Querying
* Interactive Dashboard Development
* Insight Generation & Executive Reporting

---

# 🗂 Dataset

* Format: CSV
* Domain: Customer Shopping Behavior
* Contains: Customer demographics, purchase details, subscription status, discount usage, product categories, review ratings, and purchase frequency.

---

# 🛠 Tools & Technologies

* Python (Pandas, NumPy)
* PostgreSQL
* SQL
* Power BI
* DAX
* Jupyter Notebook
* Git & GitHub

---

# 🔄 End-to-End Workflow

## 1️⃣ Data Cleaning & Feature Engineering (Python)

* Loaded raw CSV dataset using Pandas
* Handled missing values
* Standardized column names
* Created new features:

  * `age_group`
  * `purchase_frequency_days`
  * Customer segmentation logic
* Dropped redundant columns

Cleaned dataset was then pushed directly into PostgreSQL using SQLAlchemy.

---

## 2️⃣ Database Integration (PostgreSQL)

* Created database: `customer_behavior`
* Loaded cleaned dataset into table: `customer`
* Connected via SQLAlchemy engine

PostgreSQL was used to:

* Run aggregation queries
* Perform segmentation logic
* Analyze revenue distribution
* Answer structured business questions

---

## 3️⃣ SQL Business Analysis

Example analysis performed:

* Revenue by gender
* Subscription impact on revenue
* Discount usage analysis
* Customer loyalty segmentation
* Top products by revenue
* Revenue contribution by age group

SQL queries available in:

```
/SQL Queries/
```

---

## 4️⃣ Power BI Dashboard Development

Power BI is connected directly to PostgreSQL (Live Connection),
demonstrating real-world BI integration without intermediate CSV imports.

Dashboard includes:

* KPI Cards (Revenue, Customers, Avg Spend, Discount %)
* Customer Segmentation (Donut Chart)
* Revenue Trend Analysis
* Shipping & Subscription Analysis
* Category Contribution (Treemap)
* Executive Insight Summary
* Interactive slicers

---

# 📊 Dashboard Preview

## Page 1 – Customer Behavior Overview

![Overview](assets/page1.png)

## Page 2 – Customer Insights Deep Dive

![Deep Dive](assets/page2.png)

## Page 3 – Executive Business Insights

![Executive](assets/page3.png)

---

# 📈 Key Insights

* Subscription customers show different revenue behavior compared to non-subscribers.
* Discount strategy contributes ~42% of total revenue.
* Revenue increases with higher purchase frequency.
* Certain categories drive majority of business revenue.
* Loyal customers significantly impact overall revenue.

---

# ▶ How to Run This Project

## Step 1 – Clone Repository

```bash
git clone https://github.com/reshafree8/customer-behavior-analytics-pipeline.git
```

## Step 2 – Run Jupyter Notebook

* Open `Customer_Shopping_Behavior_Analysis.ipynb`
* Execute all cells
* Data will automatically be cleaned and pushed to PostgreSQL

⚠ Ensure PostgreSQL is running and credentials are updated.

---

## Step 3 – Run SQL Queries

* Open PostgreSQL
* Execute queries from `/SQL Queries/`

---

## Step 4 – Open Power BI Dashboard

* Open `.pbix` file
* Refresh data
* Ensure PostgreSQL connection is active

---

# 📂 Project Structure

```
customer-behavior-analytics/
│
├── assets/
├── SQL Queries/
├── Power BI Dashboards/
├── Customer_Shopping_Behavior_Analysis.ipynb
├── customer_shopping_behavior.csv
└── README.md
```

---

## 👩‍💻 Author

**Afreen Sultana**  
Data Analyst | DevOps Enthusiast  

**Tech Stack:**  
SQL • Python • PostgreSQL • Power BI • DAX
  
---
