# 🛍️ Customer Shopping Behavior Analysis

### 📊 End-to-End Data Analytics Project | Python • SQL • PostgreSQL • Power BI

## 📌 1. Project Overview

Customer Shopping Behavior Analysis is an end-to-end data analytics project focused on understanding customer purchasing patterns, spending habits, product preferences and subscription behavior.

The project analyzes approximately **3,900 customer records** to identify meaningful business insights and explore shopping trends using Python, PostgreSQL, SQL and Power BI.

## 🎯 2. Project Objectives

- Analyze customer purchasing and spending patterns.
- Identify top-performing products and categories.
- Understand customer subscription and discount behavior.
- Compare revenue across genders and age groups.
- Analyze customer preferences for different shipping methods.
- Develop an interactive dashboard to present business insights.

## 🛠️ 3. Tools & Technologies

| Technology | Application |
|---|---|
| Python | Data exploration and processing |
| Pandas | Data manipulation and analysis |
| PostgreSQL | Database management |
| SQL | Business analysis and querying |
| SQLAlchemy | Python–PostgreSQL connectivity |
| Power BI | Interactive dashboard development |
| Jupyter Notebook | Python development environment |

## 📂 4. Dataset Description

The dataset contains approximately 3,900 customer records with attributes such as:

- Customer ID, Age and Gender
- Item Purchased and Category
- Purchase Amount and Review Rating
- Subscription Status and Discount Applied
- Shipping Type and Previous Purchases
- Location, Size, Color and Season

## ⚙️ 5. Project Workflow

**Step 1: Data Exploration using Python**
- Imported the CSV dataset using Pandas.
- Explored data structure, columns and customer attributes.

**Step 2: Database Management using PostgreSQL**
- Created a PostgreSQL database.
- Connected Python with PostgreSQL using SQLAlchemy.
- Loaded the customer dataset into the database.

**Step 3: Business Analysis using SQL**
- Performed analysis using aggregate functions, GROUP BY, filtering, CTEs, CASE statements and window functions.

**Step 4: Dashboard Development using Power BI**
- Created KPI cards, charts and interactive slicers.
- Visualized customer distribution, revenue and sales patterns.

## 🔍 6. SQL Business Analysis

The project addresses 10 business questions:

1. Revenue comparison between male and female customers.
2. Discounted customers who spent above the average purchase amount.
3. Top five products based on average review ratings.
4. Average purchase comparison across shipping types.
5. Subscriber vs non-subscriber spending and revenue.
6. Products with the highest percentage of discounted purchases.
7. Customer segmentation into New, Returning and Loyal.
8. Top three most purchased products within each category.
9. Repeat buyer analysis and subscription likelihood.
10. Revenue analysis across different age groups.

## 📊 7. Power BI Dashboard

The interactive dashboard provides a visual overview of customer shopping behavior.

### Dashboard Preview

![Customer Shopping Behavior Dashboard](Dashboard%20Screenshot/customer_dashboard_screenshot.png)

**Key Performance Indicators**

| Metric | Value |
|---|---:|
| Total Customers | 3.9K |
| Average Purchase Amount | $59.76 |
| Average Review Rating | 3.75 |

**Visualizations:**
- Customer distribution by subscription status.
- Revenue by product category.
- Sales by product category.
- Revenue by age group.
- Sales by age group.

**Interactive Filters:**
- Subscription Status
- Gender
- Category
- Shipping Type

## 💡 8. Key Insights

Based on the Power BI dashboard:

- **Subscription Behavior:** 73% of customers are non-subscribers, while 27% are subscribers.
- **Product Categories:** Clothing contributes the highest revenue and sales among the displayed categories.
- **Age Group:** Young Adults contribute the highest revenue and sales among the displayed age groups.
- **Average Spending:** The average purchase amount is $59.76.
- **Customer Satisfaction:** The average review rating is 3.75.

## 📁 9. Repository Structure

The project files are organised into separate folders for easy navigation and accessibility.

```text
Customer-Shopping-Behavior-Analysis/
│
├── 📂 Dashboard Screenshot/
│   └── customer_dashboard_screenshot.png
│
├── 📂 Dataset/
│   └── customer_shopping_behavior.csv
│
├── 📂 Power Bi/
│   └── Customer_Shopping_Dashboard.pbix
│
├── 📂 Python/
│   └── Customer_Shopping_Analysis.ipynb
│
├── 📂 Report/
│   └── Project_Report.pdf
│
├── 📂 SQL/
│   └── Customer_Shopping_Analysis.sql
│
└── 📄 README.md
```

| Folder | Contents |
|---|---|
| Dashboard Screenshot | Power BI dashboard images |
| Dataset | Original CSV dataset |
| Power Bi | Interactive `.pbix` dashboard |
| Python | Jupyter Notebook |
| Report | Project documentation |
| SQL | SQL business analysis queries |

## 🚀 10. How to Run the Project

**Prerequisites:** Python, Jupyter Notebook, PostgreSQL, pgAdmin and Power BI Desktop.

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install pandas sqlalchemy psycopg2-binary
```

3. Open the Jupyter Notebook and load the dataset.
4. Configure your local PostgreSQL database connection.
5. Execute the SQL queries using PostgreSQL.
6. Open the Power BI `.pbix` file in Power BI Desktop.

*Note: Update database connection details according to your local setup. Never upload passwords or credentials to GitHub.*

## 📚 11. Learning Outcomes

- Practical experience with Python and Pandas.
- Database creation and connectivity using PostgreSQL.
- Writing SQL queries for real-world business questions.
- Designing interactive Power BI dashboards.
- Analyzing customer trends and interpreting business insights.
- Understanding an end-to-end data analytics workflow.

## 🔮 12. Future Scope

- Customer segmentation using RFM analysis.
- Customer churn prediction using machine learning.
- Customer lifetime value analysis.
- Purchase behavior prediction.
- Advanced customer analytics and visualization.

---

### 👩‍💻 Project Information

**Project Type:** Data Analytics Portfolio Project

**Technologies:** Python | Pandas | PostgreSQL | SQL | Power BI

**Developed as a hands-on project to apply data analytics concepts to customer shopping behavior.**

⭐ If you find this project interesting, feel free to explore the repository!
