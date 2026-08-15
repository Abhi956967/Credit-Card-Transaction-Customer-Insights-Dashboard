<div align="center">

# 💳 Credit Card Transaction & Customer Insights Dashboard
### *End-to-End Financial Intelligence & Portfolio Analytics Solution*

[![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![SQL Database](https://img.shields.io/badge/SQL-PostgreSQL%20%2F%20SSMS-003B57?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![DAX](https://img.shields.io/badge/DAX-Calculations-orange?style=for-the-badge)](https://learn.microsoft.com/en-us/dax/)
[![Data Modeling](https://img.shields.io/badge/Data_Modeling-Star_Schema-0078D4?style=for-the-badge)]()
[![Status](https://img.shields.io/badge/Status-Complete-success?style=for-the-badge)]()

<br/>

[📸 Dashboard Gallery](#-dashboard-gallery) •
[🎯 Project Overview](#-project-overview) •
[📊 Key Metrics & KPIs](#-key-metrics--kpis) •
[💡 Business Insights](#-business-insights--recommendations) •
[🏗️ Architecture & Pipeline](#️-architecture--data-pipeline) •
[📐 Data Model & DAX](#-data-model--dax-measures) •
[🚀 Quick Start](#-quick-start-guide)

---

</div>

## 📸 Dashboard Gallery

### 1. Executive Transaction & Revenue Report
> **Focus:** Real-time visibility into weekly/quarterly revenue trends, card categories, spending types, and transaction modes.

<p align="center">
  <img src="Images/Trasnaction-Home%20Report.png" alt="Transaction Overview Dashboard" width="95%" />
</p>

---

### 2. Customer Demographics & Segmentation Report
> **Focus:** Portfolio segmentation by customer age group, gender, education level, marital status, and job classification.

<p align="center">
  <img src="Images/Customer%20Report.png" alt="Customer Demographics Report" width="95%" />
</p>

---

### 3. Income & Revenue Stream Breakdown
> **Focus:** Deep-dive into customer income brackets, credit limits, card utilization, and acquisition costs (CAC).

<p align="center">
  <img src="Images/Income%20Report.png" alt="Income and Revenue Breakdown" width="95%" />
</p>

---

### 4. Customer Detailed Portfolio & Risk Analysis
> **Focus:** Granular client-level scorecard assessing satisfaction scores, loan status, revolving balances, and default risks.

<p align="center">
  <img src="Images/Customer%20Details%20Report.png" alt="Customer Details Report" width="95%" />
</p>

---

## 🎯 Project Overview

### ❓ Problem Statement
Financial institutions manage massive streams of transaction data daily. Without an automated, consolidated reporting system, stakeholders face significant challenges:
- **Revenue Blindspots:** Difficulty tracking weekly and quarterly fluctuations across products.
- **Risk Exposure:** Delays in identifying high-utilization accounts and early delinquency indicators.
- **Suboptimal Marketing:** Lack of granular demographic data to target high-lifetime-value customer segments.

### 💡 Solution & Business Value
This project delivers a centralized **Business Intelligence Dashboard** integrating **SQL-based ETL pipelines** with **Power BI interactive reporting**. It enables executive leadership, credit risk managers, and marketing teams to make proactive, data-driven decisions.

---

## 📊 Key Metrics & KPIs

| KPI Metric | Business Focus | Description / Target |
| :--- | :--- | :--- |
| **Total Revenue** | 💰 Financial Health | Combined sum of Annual Fees, Total Transaction Amount, and Interest Earned |
| **Total Transaction Amount** | 💳 Volume & Velocity | Aggregate spending volume processed across all cardholders |
| **Total Transaction Count** | 📈 Usage Frequency | Total number of card transactions across retail and online channels |
| **Total Interest Earned** | 🏦 Margin Driver | Net interest earned from revolving balances |
| **Delinquency Rate (%)** | ⚠️ Risk Monitoring | Percentage of accounts classified as delinquent (`Delinquent_Acc = 1`) |
| **Avg Utilization Ratio** | 📊 Credit Health | Average credit line utilized relative to assigned credit limit |
| **Customer Acq. Cost (CAC)** | 🎯 Efficiency | Cost incurred to acquire and onboard cardholders per segment |

---

## 💡 Business Insights & Recommendations

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                             EXECUTIVE TAKEAWAYS                                  │
├────────────────────────────────┬─────────────────────────────────────────────────┤
│ 💳 Product Performance         │ • Blue Card accounts generate the highest bulk  │
│                                │   revenue due to user volume.                   │
│                                │ • Gold & Platinum cards yield higher margin     │
│                                │   per customer transaction.                     │
├────────────────────────────────┼─────────────────────────────────────────────────┤
│ 🛒 Spending Patterns           │ • Top 4 expense categories: Bills,              │
│                                │   Entertainment, Grocery, and Fuel.             │
│                                │ • Swipe & Chip dominate POS; Online payments    │
│                                │   show rapid QoQ growth.                        │
├────────────────────────────────┼─────────────────────────────────────────────────┤
│ 👥 Customer Cohorts            │ • High-revenue demographic: Age group 40–50.    │
│                                │ • Professionals & Business Owners demonstrate   │
│                                │   lower default risk and higher credit limits.  │
├────────────────────────────────┼─────────────────────────────────────────────────┤
│ 🛡️ Risk Management            │ • Delinquency is concentrated among accounts    │
│                                │   with sustained utilization > 70%.             │
│                                │ • Weekly monitoring provides early warning for  │
│                                │   credit control intervention before 90-day NPAs│
└────────────────────────────────┴─────────────────────────────────────────────────┘
```

---

## 🏗️ Architecture & Data Pipeline

```mermaid
flowchart LR
    A[📁 Raw CSV Data<br/>credit_card.csv<br/>customer.csv] --> B[(🗄️ SQL Database<br/>Staging & Schema Creation)]
    B --> C[⚙️ Incremental Ingestion<br/>Week-53 Batch Simulation<br/>cc_add.csv / cust_add.csv]
    C --> D[🔄 Power BI Power Query<br/>Data Transformation & Cleaning]
    D --> E[📐 Star Schema Model<br/>1:1 & 1:Many Relationships]
    E --> F[📊 Interactive Dashboards<br/>DAX KPIs & Visual Insights]
```

### 🛠️ Tech Stack

| Technology | Role in Project |
| :--- | :--- |
| **Power BI Desktop** | Semantic modeling, interactive visualizations, and executive dashboards |
| **SQL (PostgreSQL / SSMS)** | Relational database schema design, staging, data transformation & bulk ETL |
| **DAX (Data Analysis Expressions)** | Custom measures for KPIs, time-intelligence, and percentage metrics |
| **Power Query (M Engine)** | Data ingestion, typecasting, column profiling, and validation |

---

## 📐 Data Model & DAX Measures

### 🔹 Star Schema Relational Model
The semantic model links the **Credit Card Transaction Fact Table** with the **Customer Demographic Dimension Table** via `Client_Num`:

```
┌──────────────────────────────────────┐             ┌──────────────────────────────────────┐
│       Fact: credit_card              │             │       Dimension: customer            │
├──────────────────────────────────────┤             ├──────────────────────────────────────┤
│ 🔑 PK/FK: Client_Num                 │ ◄─────────► │ 🔑 PK: Client_Num                    │
│ • Card_Category                      │    (1:1)    │ • Customer_Age, Gender               │
│ • Annual_Fees, Customer_Acq_Cost     │             │ • Dependent_Count, Education_Level   │
│ • Week_Start_Date, Week_Num, Qtr     │             │ • Marital_Status, State_cd, Zipcode  │
│ • Credit_Limit, Total_Revolving_Bal  │             │ • Car_Owner, House_Owner             │
│ • Total_Trans_Amt, Total_Trans_Ct    │             │ • Personal_Loan, Customer_Job        │
│ • Avg_Utilization_Ratio, Use_Chip    │             │ • Income, Cust_Satisfaction_Score    │
│ • Exp_Type, Interest_Earned          │             └──────────────────────────────────────┘
│ • Delinquent_Acc                     │
└──────────────────────────────────────┘
```

<br/>

### 🔹 Core DAX Measures

<details>
<summary><b>👉 Click to expand DAX calculations</b></summary>

```dax
// 1. Total Revenue Measure
Total_Revenue = 
    SUM(credit_card[Annual_Fees]) + 
    SUM(credit_card[Total_Trans_Amt]) + 
    SUM(credit_card[Interest_Earned])

// 2. Total Transaction Volume
Total_Transaction_Count = 
    SUM(credit_card[Total_Trans_Ct])

// 3. Delinquency Rate (%)
Delinquency_Rate = 
    DIVIDE(
        CALCULATE(COUNTROWS(credit_card), credit_card[Delinquent_Acc] = "1"),
        COUNTROWS(credit_card),
        0
    )

// 4. Week-over-Week (WoW) Revenue Growth
WoW_Revenue_Growth = 
    VAR CurrentWeekRevenue = [Total_Revenue]
    VAR PreviousWeekRevenue = 
        CALCULATE(
            [Total_Revenue],
            DATEADD(credit_card[Week_Start_Date], -7, DAY)
        )
    RETURN
        DIVIDE(CurrentWeekRevenue - PreviousWeekRevenue, PreviousWeekRevenue, 0)
```
</details>

<br/>

### 🔹 SQL Database Setup & ETL

<details>
<summary><b>👉 Click to expand SQL schema & bulk load scripts</b></summary>

```sql
-- 1. Create Project Database
CREATE DATABASE project;

-- 2. Create Fact Table (Credit Card Transactions)
CREATE TABLE credit_card (
    Client_Num INT,
    Card_Category VARCHAR(20),
    Annual_Fees INT,
    Activation_30_Days INT,
    Customer_Acq_Cost INT,
    Week_Start_Date DATE,
    Week_Num VARCHAR(20),
    Qtr VARCHAR(10),
    current_year INT,
    Credit_Limit DECIMAL(10,2),
    Total_Revolving_Bal INT,
    Total_Trans_Amt INT,
    Total_Trans_Ct INT,
    Avg_Utilization_Ratio DECIMAL(10,3),
    Use_Chip VARCHAR(10),
    Exp_Type VARCHAR(50),
    Interest_Earned DECIMAL(10,3),
    Delinquent_Acc VARCHAR(5)
);

-- 3. Create Dimension Table (Customer Demographics)
CREATE TABLE customer (
    Client_Num INT,
    Customer_Age INT,
    Gender VARCHAR(5),
    Dependent_Count INT,
    Education_Level VARCHAR(50),
    Marital_Status VARCHAR(20),
    State_cd VARCHAR(50),
    Zipcode VARCHAR(20),
    Car_Owner VARCHAR(5),
    House_Owner VARCHAR(5),
    Personal_Loan VARCHAR(5),
    Contact VARCHAR(50),
    Customer_Job VARCHAR(50),
    Income INT,
    Cust_Satisfaction_Score INT
);

-- 4. Bulk Load Initial & Week-53 Incremental Datasets
COPY credit_card FROM 'Dataset/credit_card.csv' DELIMITER ',' CSV HEADER;
COPY customer FROM 'Dataset/customer.csv' DELIMITER ',' CSV HEADER;
COPY credit_card FROM 'Dataset/cc_add.csv' DELIMITER ',' CSV HEADER;
COPY customer FROM 'Dataset/cust_add.csv' DELIMITER ',' CSV HEADER;
```
</details>

---

## 📂 Repository Structure

```plaintext
Credit-Card-Transaction-Report/
│
├── Dataset/                               # Data Source Files
│   ├── credit_card.csv                   # Historical transaction fact data
│   ├── customer.csv                      # Historical customer demographic data
│   ├── cc_add.csv                        # Week-53 transaction batch
│   └── cust_add.csv                      # Week-53 customer batch
│
├── Images/                               # Dashboard Previews
│   ├── Trasnaction-Home Report.png       # View 1: Transaction & Revenue
│   ├── Customer Report.png               # View 2: Customer Demographics
│   ├── Income Report.png                 # View 3: Income & Revenue Breakdown
│   └── Customer Details Report.png       # View 4: Customer Drilldown
│
├── Credit Card SQL Query.sql             # SQL Database & ETL Scripts
├── Credit Card Transaction Dashboard.pbix# Power BI Working File
├── Credit Card Transaction Dashboard.pdf # Exported High-Resolution PDF
└── README.md                             # Project Documentation
```

---

## 🚀 Quick Start Guide

### Step 1: Clone Repository
```bash
git clone https://github.com/<your-username>/Credit-Card-Transaction-Report.git
cd Credit-Card-Transaction-Report
```

### Step 2: Set Up Database & Ingest Data
1. Open your SQL client (e.g., pgAdmin, SSMS).
2. Execute the queries inside `Credit Card SQL Query.sql`.
3. Ingest CSV datasets from the `Dataset/` folder.

### Step 3: Open Dashboard
1. Open `Credit Card Transaction Dashboard.pbix` with **Power BI Desktop**.
2. Click **Refresh** to reload the updated model or inspect the visuals directly.
3. You can also view the pre-rendered PDF report in `Credit Card Transaction Dashboard.pdf`.

---

## 👤 Author & Connect

**Data Analyst / Business Intelligence Developer**

- 💼 **LinkedIn:** [Your LinkedIn Profile](https://www.linkedin.com/in/abhishek-maurya-3aa00223b)
- 🐙 **GitHub:** [Your GitHub Profile](https://github.com/Abhi956967)
- 📧 **Email:** [your.email@example.com](am6007965@gmail.com)
- 🌐 **Portfolio:** [Your Portfolio Website](https://github.com/Abhi956967/IntelliCore_Intelligent-RAG-Based-AI-Assistant)

---

<div align="center">
⭐ <i>If you found this project helpful, feel free to give it a star!</i> ⭐
</div>
