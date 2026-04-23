
# Banking Customer Analytics & Exploratory Data Analysis

## Project Overview

This project performs an in-depth Exploratory Data Analysis (EDA) on banking customer data to uncover customer behavior, financial patterns, risk profiles, and relationships between banking products.

The objective is to transform raw banking data into actionable business insights that can help financial institutions improve customer segmentation, risk assessment, product targeting, and retention strategies.

---

## Business Objectives

* Understand customer demographics and financial behavior.
* Analyze income distribution and customer segmentation.
* Identify relationships between banking products and customer accounts.
* Discover factors associated with deposits, savings, loans, and investments.
* Generate insights that can support business decision-making.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

##  Dataset Features

The dataset contains customer-related banking information, including:

### Customer Information

* Age
* Nationality
* Occupation
* Loyalty Classification

### Financial Information

* Estimated Income
* Bank Deposits
* Saving Accounts
* Checking Accounts
* Credit Card Balance
* Bank Loans
* Superannuation Savings
* Foreign Currency Account
* Business Lending

### Risk & Product Information

* Risk Weighting
* Fee Structure
* Properties Owned

---

## Data Analysis Workflow

### 1. Data Understanding

* Loaded and inspected dataset structure.
* Examined data types and feature distributions.
* Verified dataset dimensions.

### 2. Data Cleaning

* Checked for missing values.
* Converted date fields into proper datetime format.
* Validated categorical and numerical columns.

### 3. Feature Engineering

Created customer income segments:

| Income Range      | Category |
| ----------------- | -------- |
| 0 - 100,000       | Low      |
| 100,000 - 300,000 | Mid      |
| 300,000+          | High     |

This segmentation enables more meaningful customer analysis.

### 4. Exploratory Data Analysis

Performed:

* Descriptive statistical analysis
* Distribution analysis
* Category-wise customer profiling
* Correlation analysis
* Pairwise relationship analysis
* Financial product behavior analysis

### 5. Visualization

Created visualizations to explore:

* Income distribution
* Customer age distribution
* Product usage patterns
* Correlation heatmaps
* Feature relationships
* Banking product interactions

---

## Key Insights

### Deposits & Savings Relationship

A strong positive relationship exists between:

* Bank Deposits
* Saving Accounts

This indicates that customers maintaining larger deposits also tend to keep higher savings balances.

### Checking & Savings Accounts

Customers with active checking accounts frequently maintain larger savings accounts, suggesting higher overall engagement with banking products.

### Income & Account Balances

Higher estimated income is associated with increased balances across multiple account types.

### Age & Retirement Savings

Older customers generally maintain larger superannuation savings, reflecting long-term financial planning behavior.

### Lending Relationships

Customers with larger business lending exposure often exhibit stronger overall banking relationships.

---

## Business Recommendations

### Customer Segmentation

Use income bands and financial behavior to create targeted customer segments.

### Cross-Selling Opportunities

Customers with strong deposit balances can be targeted for:

* Investment products
* Wealth management services
* Premium banking offerings

### Risk Management

Combine risk weighting, income level, and lending behavior to improve credit assessment strategies.

### Customer Retention

Highly engaged customers with multiple products should receive loyalty-focused retention programs.

---

## Project Structure

```text
Banking-Customer-EDA/
│
├── BankEDA.ipynb
├── Banking.csv
├── README.md
└── visualizations/
```

---

## Sample Analysis

* Correlation Heatmap
* Income Band Distribution
* Banking Product Relationships
* Customer Financial Profile Analysis

---

## Skills Demonstrated

* Data Cleaning
* Exploratory Data Analysis (EDA)
* Feature Engineering
* Data Visualization
* Statistical Analysis
* Business Insight Generation
* Customer Segmentation
* Banking Domain Analytics

