# 💳 Credit Card Transaction & Customer Insights Dashboard

<div align="center">

---

## 📌 Executive Summary

Financial institutions require real-time visibility into customer spending patterns, credit utilization, transaction channels, and delinquency risks to optimize revenue and mitigate default rates.

This project delivers a **comprehensive Financial & Customer Intelligence Dashboard** engineered in **Power BI** with data ingested and transformed via **SQL**. It empowers business stakeholders, risk officers, and marketing teams to:

- Monitor weekly & quarterly revenue fluctuations and transaction volumes.
- Identify high-value customer segments by income level, age group, education, and job title.
- Track portfolio health, revolving balances, and delinquency rates to safeguard asset quality.
- Uncover expenditure trends across chip, swipe, and online transactions to drive targeted promotional campaigns.

---

## 📊 Interactive Dashboard Showcase

The Power BI solution is structured into specialized analytical views tailored for executive decision-making:

### 1️⃣ Transaction & Revenue Overview (Executive Summary)

> *High-level view of quarterly revenue, transaction volume, expenditure categories, card tier performance, and weekly trend analysis.*

<div align="center">
  <img src="Images/Trasnaction-Home%20Report.png" alt="Transaction Overview Dashboard" width="90%" style="border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);" />
</div>

<br />

### 2️⃣ Customer Demographics & Behavioral Report

> *Deep-dive into customer segmentation by gender, age bracket, education level, marital status, and regional distribution.*

<div align="center">
  <img src="Images/Customer%20Report.png" alt="Customer Demographics Report" width="90%" style="border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);" />
</div>

<br />

### 3️⃣ Income & Revenue Stream Breakdown

> *Granular analysis of revenue generation across customer income groups, credit limit bands, and acquisition costs.*

<div align="center">
  <img src="Images/Income%20Report.png" alt="Income & Revenue Report" width="90%" style="border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);" />
</div>

<br />

### 4️⃣ Customer Detailed KPI Portfolio

> *Tabular drill-down of individual client metrics, satisfaction scores, loan statuses, and risk profiles.*

<div align="center">
  <img src="Images/Customer%20Details%20Report.png" alt="Customer Details Report" width="90%" style="border-radius: 8px; box-shadow: 0 4px 8px rgba(0,0,0,0.1);" />
</div>

---

## 🎯 Key Performance Indicators (KPIs)

| Metric                             | Business Focus        | Impact / Value                                                          |
| :--------------------------------- | :-------------------- | :---------------------------------------------------------------------- |
| **Total Revenue**            | Financial Performance | Aggregate earnings from annual fees, interest, and transaction fees     |
| **Total Transaction Amount** | Customer Spending     | Overall monetary volume processed through credit cards                  |
| **Total Transaction Count**  | Engagement / Velocity | Frequency of card usage across point-of-sale and online channels        |
| **Interest Earned**          | Margin Analysis       | Net interest margin generated from revolving balances                   |
| **Delinquency Rate (%)**     | Risk & Asset Quality  | Proportion of delinquent accounts requiring credit control intervention |
| **Avg Utilization Ratio**    | Credit Health         | Average credit line utilized per customer vs available credit limit     |
| **Customer Acq. Cost (CAC)** | Marketing Efficiency  | Cost per customer onboarding across different acquisition channels      |

---

## 💡 Key Business Insights

### 💰 1. Revenue & Product Performance

- **Card Tier Contribution:** **Blue Card** holders drive the highest aggregate revenue and transaction volume due to sheer market size, while **Platinum & Gold** tiers demonstrate significantly higher average spend per transaction.
- **Top Expense Categories:** Highest customer spending is concentrated in **Bills, Entertainment, Grocery, and Fuel**.
- **Transaction Modes:** **Swipe** and **Chip** transactions account for the majority of point-of-sale activity, with **Online** transactions exhibiting the highest quarter-over-quarter growth.

### 👥 2. Customer Demographics & Behavior

- **Core Age Demographic:** Customers aged **40–50 years** represent the largest revenue-contributing cohort, followed closely by the 30–40 age bracket.
- **Gender Dynamics:** Male and female cardholders demonstrate balanced transaction frequencies, with distinct preferences in expenditure types.
- **Job Profiles:** Business owners, White-collar professionals, and Government employees showcase higher credit limits and lower delinquency rates.

### ⚠️ 3. Risk & Delinquency Management

- **Delinquency Concentration:** Higher default risks are observed among accounts with sustained **credit utilization > 70%** and low customer satisfaction scores.
- **Early Intervention Opportunity:** Weekly monitoring allows proactive credit limit adjustments and personalized repayment plans before 90-day delinquency escalation.

---

## 🏗️ Data Architecture & ETL Pipeline

```mermaid
graph LR
    A[Raw CSV Files<br/>cc_add.csv / customer.csv] -->|ETL Ingestion| B[(SQL Database<br/>PostgreSQL / SQL Server)]
    B -->|Cleaned & Structured Queries| C[Power BI Power Query<br/>Data Transformation]
    C -->|Star Schema Modeling| D[Semantic Data Model<br/>Relationships & DAX Measures]
    D -->|Interactive Visualizations| E[Executive Dashboard Reports<br/>Transaction, Customer, Income Views]
```

### Pipeline Workflow:

1. **Raw Data Ingestion:** Stored in partitioned CSV formats (`credit_card.csv`, `customer.csv`).
2. **Database Staging:** Relational schema creation and bulk loading via SQL `COPY` command.
3. **Incremental Refresh Simulation:** Appending week-53 updates (`cc_add.csv`, `cust_add.csv`) directly into the pipeline to validate dynamic dashboard refreshes.
4. **Data Modeling:** Creation of a multi-table Star Schema establishing one-to-many relationships across `Client_Num`.
5. **DAX Calculations:** Implementation of measures for time-intelligence, running totals, and performance KPIs.

---

## 📐 Data Modeling & DAX Measures

### Data Schema Overview

The model connects the **Credit Card Fact Table** with the **Customer Dimension Table** using `Client_Num` as the primary key relationship.

```
┌─────────────────────────────────┐           ┌─────────────────────────────────┐
│           credit_card           │           │            customer             │
├─────────────────────────────────┤           ├─────────────────────────────────┤
│ PK/FK: Client_Num               │ ◄───────► │ PK: Client_Num                  │
│ Card_Category                   │   (1:1)   │ Customer_Age                    │
│ Annual_Fees                     │           │ Gender, Dependent_Count         │
│ Activation_30_Days              │           │ Education_Level, Marital_Status │
│ Customer_Acq_Cost               │           │ State_cd, Zipcode               │
│ Week_Start_Date, Week_Num       │           │ Car_Owner, House_Owner          │
│ Qtr, current_year               │           │ Personal_Loan, Contact          │
│ Credit_Limit, Total_Revolving_Bal│          │ Customer_Job                    │
│ Total_Trans_Amt, Total_Trans_Ct │           │ Income                          │
│ Avg_Utilization_Ratio           │           │ Cust_Satisfaction_Score         │
│ Use_Chip, Exp_Type              │           └─────────────────────────────────┘
│ Interest_Earned, Delinquent_Acc │
└─────────────────────────────────┘
```

### Sample DAX Calculations

```dax
// 1. Total Revenue Calculation
Total_Revenue = 
    SUM(credit_card[Annual_Fees]) + 
    SUM(credit_card[Total_Trans_Amt]) + 
    SUM(credit_card[Interest_Earned])

// 2. Total Transaction Count
Total_Transaction_Count = 
    SUM(credit_card[Total_Trans_Ct])

// 3. Delinquency Rate Percentage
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

---

## 💻 SQL Database Setup

The relational database layer ensures data integrity and high-performance querying prior to BI ingestion:

```sql
-- 1. Create Database
CREATE DATABASE project;

-- 2. Create Credit Card Fact Table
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

-- 3. Create Customer Dimension Table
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

-- 4. Bulk Ingest Initial & Incremental CSV Datasets
COPY credit_card FROM '.../Dataset/credit_card.csv' DELIMITER ',' CSV HEADER;
COPY customer FROM '.../Dataset/customer.csv' DELIMITER ',' CSV HEADER;
COPY credit_card FROM '.../Dataset/cc_add.csv' DELIMITER ',' CSV HEADER;
COPY customer FROM '.../Dataset/cust_add.csv' DELIMITER ',' CSV HEADER;
```

---

## 📁 Repository Structure

```plaintext
Credit-Card-Transaction-Report/
│
├── Dataset/                               # Raw & Incremental Data Files
│   ├── credit_card.csv                   # Core credit card transaction dataset
│   ├── customer.csv                      # Core customer demographic dataset
│   ├── cc_add.csv                        # Incremental credit card batch (Week-53)
│   └── cust_add.csv                      # Incremental customer batch (Week-53)
│
├── Images/                               # High-Resolution Dashboard Screenshots
│   ├── Trasnaction-Home Report.png       # Executive Transaction Report
│   ├── Customer Report.png               # Customer Demographics Report
│   ├── Income Report.png                 # Income & Revenue Breakdown Report
│   └── Customer Details Report.png       # Customer Drill-down & Scorecard
│
├── Credit Card SQL Query.sql             # SQL Schema, Tables & ETL Ingestion Scripts
├── Credit Card Transaction Dashboard.pbix# Interactive Power BI Dashboard File
├── Credit Card Transaction Dashboard.pdf # Exported High-Quality Report PDF
└── README.md                             # Comprehensive Project Documentation
```

---

## 🚀 Getting Started / Reproduction

### Prerequisites

- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Latest Version)
- [PostgreSQL](https://www.postgresql.org/) / [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms)

### Steps to Run:

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/<your-username>/Credit-Card-Transaction-Report.git
   cd Credit-Card-Transaction-Report
   ```
2. **Execute Database Script:**
   - Open `Credit Card SQL Query.sql` in your SQL tool.
   - Run the script to create tables and import data from the `Dataset/` folder.
3. **Open Power BI Dashboard:**
   - Launch `Credit Card Transaction Dashboard.pbix` in Power BI Desktop.
   - Refresh data sources or explore the pre-loaded interactive dashboard reports.

---

## 👨‍💻 Author & Contact

**Data Analyst / Business Intelligence Engineer**

- 💼 **LinkedIn:** [Your LinkedIn Profile](https://www.linkedin.com/in/abhishek-maurya-3aa00223b)
- 🐙 **GitHub:** [Your GitHub Profile](https://github.com/)
- 📧 **Email:** [your.email@example.com](am6007965@gmail.com)
- 🌐 **Portfolio:** [Your Portfolio Website](https://github.com/Abhi956967/IntelliCore_Intelligent-RAG-Based-AI-Assistant)

---

<div align="center">
⭐ <i>If you found this project insightful or useful for your own work, please consider giving it a star!</i> ⭐
</div>
