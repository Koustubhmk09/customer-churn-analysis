# 📊 Customer Churn Analysis & Customer Intelligence

<div align="center">

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Computing-013243?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-4C72B0)

**An end-to-end Data Analytics project that analyzes customer churn behavior, identifies high-risk subscribers, calculates business KPIs, and generates actionable insights to improve customer retention using SQL and Python.**

</div>

---

# 📌 Project Overview

Customer retention is one of the most critical challenges for subscription-based businesses such as Netflix, Amazon Prime, Spotify, Telecom providers, SaaS platforms, and Banking services.

This project simulates a real-world Customer Churn Analysis workflow where customer demographics, subscription details, and support interactions are analyzed to understand customer behavior and identify factors contributing to churn.

The project follows the complete analytics lifecycle—from extracting data using SQL, cleaning and transforming data with Python, performing Exploratory Data Analysis (EDA), calculating business KPIs, and finally generating business recommendations.

---

# ✨ Key Features

- 📊 Customer Churn Analysis
- 🧹 Data Cleaning & Preprocessing
- 🔗 SQL Database Integration
- ⚙️ Feature Engineering
- 📈 Exploratory Data Analysis (EDA)
- 📉 Business KPI Analysis
- 📍 Customer Risk Segmentation
- 💡 Business Insights & Recommendations

---

# 📂 Database Structure

The project uses a relational SQLite database consisting of three interconnected tables.

| Table | Description |
|-------|-------------|
| **Customer** | Customer demographics including gender, location, interests, and date of birth |
| **Subscription** | Subscription plans, contract type, charges, renewal details, churn score, and cancellation information |
| **Support** | Customer complaints, escalations, CSAT score, and support comments |

All three tables are connected using **Customer ID**.

---

# 📈 Business KPIs

The project calculates several business-critical KPIs including:

| KPI |
|------|
| Churn Rate |
| Retention Rate |
| Average Revenue Per User (ARPU) |
| Customer Lifetime Value (CLTV) |
| Revenue at Risk |
| Average Customer Tenure |
| Churn by Plan Type |
| Churn by State |
| Escalation Rate |
| Customer Complaint Analysis |

---

# 📊 Exploratory Data Analysis

The analysis includes:

- 👥 Customer Demographics Analysis
- 💳 Subscription Plan Analysis
- 📅 Contract Type Analysis
- 🌍 State-wise Churn Analysis
- 📈 Revenue Analysis
- ⏳ Customer Tenure Analysis
- 📞 Customer Support Analysis
- ⚠️ Churn Risk Analysis
- 🔥 Correlation Analysis

---

# 💡 Key Business Insights

The analysis revealed several important business findings:

- 📉 Overall Customer Churn Rate: **28.6%**
- 📈 Customer Retention Rate: **71.4%**
- 💳 Monthly subscription customers churn significantly more than annual subscribers.
- 📦 Basic subscription plan contributes the highest churn volume.
- 🌍 Karnataka recorded the highest customer churn.
- 💰 High-risk customers contribute significantly to revenue loss.
- 📞 Customer escalations show a strong relationship with churn probability.

---

# 🎯 Business Recommendations

Based on the analysis, the following recommendations were proposed:

- Improve retention strategies for high-risk customers.
- Encourage migration from monthly to annual subscription plans.
- Prioritize customers with high Customer Lifetime Value (CLTV).
- Reduce customer support escalations through proactive assistance.
- Investigate churn patterns in high-risk regions.
- Optimize pricing strategy for Basic subscription plans.
- Launch targeted customer retention campaigns.

---

# 🛠️ Tech Stack

- **Programming Language:** Python
- **Database:** SQLite
- **Data Analysis:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Environment:** Jupyter Notebook

---

# 📁 Project Structure

```text
customer-churn-analysis/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── customer_churn.db
│   └── exported_churn_data.csv
├── notebooks/
│   └── churn_analysis.ipynb
└── docs/
    └── documentation.pdf
```

---

# 🚀 Getting Started

Clone the repository

```bash
git clone https://github.com/yourusername/customer-churn-analysis.git
```

Install the required libraries

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open

```text
notebooks/churn_analysis.ipynb
```

Run all notebook cells sequentially to reproduce the complete analysis.

---

# 📄 Documentation

Detailed project documentation is available in:

```text
docs/documentation.pdf
```

---

# 👨‍💻 Author

**Koustubh Kulkarni**

Built as an end-to-end Data Analytics project covering SQL integration, data cleaning, feature engineering, exploratory data analysis (EDA), business KPI calculation, customer intelligence, and business recommendation generation.
