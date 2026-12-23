# Retail Store Sales Analysis | Microsoft Excel

## Project Overview

This project explores retail transaction data using **Microsoft Excel** to identify spending patterns, purchasing behaviour and sales performance across different product categories, payment methods and purchasing locations.

Completed as part of my ALX Data Analytics learning journey, this project demonstrates practical skills in data preparation, data cleaning, descriptive analysis, PivotTables and data visualisation.

The analysis transforms raw retail transaction data into meaningful business insights through an Excel dashboard.

## Project Objectives

The main objectives were to:

- Prepare and clean retail transaction data.
- Assess data quality and consistency.
- Perform descriptive analysis on transaction records.
- Analyse total customer spending and transaction patterns.
- Identify monthly spending trends.
- Compare online and in-store purchasing activity.
- Evaluate spending across different payment methods.
- Compare spending across product categories.
- Create visualisations to communicate findings.
- Develop an interactive Excel dashboard.

## Dataset Overview

The dataset contains **12,575 retail transaction records** covering January 2022 to January 2025.

The main fields include:

| Field | Description |
|---|---|
| Transaction ID | Unique transaction identifier |
| Customer ID | Customer identifier |
| Category | Product category |
| Item | Product name |
| Price Per Unit | Individual product price |
| Quantity | Number of units purchased |
| Total Spent | Recorded transaction spending |
| Payment Method | Payment method used |
| Location | Online or in-store purchasing channel |
| Transaction Date | Date of transaction |
| Discount Applied | Discount information |

## Data Preparation and Cleaning

Data preparation was performed in Microsoft Excel before conducting the analysis.

The workflow involved reviewing the dataset, preparing a separate cleaned dataset, checking data consistency and ensuring the fields were suitable for calculations and PivotTable analysis.

The original dataset was retained separately from the cleaned version.

For more information, see [Data Cleaning Documentation](documentation/data_cleaning.md).

## Analysis Performed

PivotTables and Excel calculations were used to investigate four main areas.

### 1. Monthly Spending Trends

Analysed monthly spending patterns from January 2022 to January 2025.

**Total recorded spending: 1,552,071**

### 2. Purchasing Location Analysis

Compared spending across the two purchasing channels:

- Online: 791,401
- In-store: 760,670

Online purchasing recorded slightly higher total spending.

### 3. Payment Method Analysis

Compared spending across three payment methods:

- Cash: 537,710
- Digital Wallet: 507,279
- Credit Card: 507,082

Cash recorded the highest total spending, while digital wallet and credit card spending were relatively similar.

### 4. Product Category Analysis

Compared spending across eight product categories.

Butchers recorded the highest spending at 208,118, while Milk Products recorded the lowest at 180,112.

## Dashboard and Data Visualisations

The Excel dashboard contains four visualisations designed to communicate the findings clearly.

### Monthly Spending Trends

![Monthly Spending Trends](images/monthly_total_spendings.png)

### Spending by Purchasing Location

![Spending by Location](images/total_spending_by_location.png)

### Payment Method Distribution

![Payment Methods](images/Payment_methods.png)

### Spending by Product Category

![Spending by Category](images/total_spending_by_category.png)

## Key Business Insights

- Online purchasing generated slightly more recorded spending than in-store purchasing.
- Cash was the leading payment method by total spending.
- Butchers recorded the highest spending among the eight product categories.
- 2024 recorded the highest annual spending among the three complete calendar years analysed.
- Spending was distributed relatively evenly across the eight product categories.

These findings can help businesses understand purchasing patterns, monitor category performance and evaluate customer payment preferences.

For a detailed discussion, see [Business Insights Documentation](documentation/business_insights.md).

## Tools and Technologies

- Microsoft Excel
- Excel Tables
- PivotTables
- Excel Charts
- Data Cleaning and Preparation
- Descriptive Data Analysis
- Data Visualisation
- Git and GitHub

## Learning Outcomes

Through this project, I strengthened my practical understanding of:

- Data preparation and quality assessment.
- Cleaning and structuring datasets.
- Descriptive data analysis.
- PivotTable analysis.
- Identifying business trends and patterns.
- Communicating insights through visualisations.
- Building Excel dashboards.

## Project Structure

```text
Microsoft-Excel-Retail-Store-Analysis/
│
├── documentation/
│   ├── business_insights.md
│   └── data_cleaning.md
│
├── excel/
│   └── Retail_Store_Sales_Analysis.xlsx
│
├── images/
│   ├── monthly_total_spendings.png
│   ├── total_spending_by_location.png
│   ├── Payment_Methods.png
│   └── total_spending_by_category.png
│
└── README.md
```

## Conclusion

This project demonstrates how Microsoft Excel can be used to prepare, analyse and visualise retail transaction data.

By combining data preparation, descriptive analysis, PivotTables and dashboard development, I translated transaction records into business insights that can support informed decision-making.

