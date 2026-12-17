# 🏦 Banking Dashboard

An interactive Power BI dashboard for analyzing retail banking client data — covering loans, deposits, credit cards, and client demographics — supported by a Python EDA notebook that surfaces the key patterns behind the numbers.

![Home Page](powerbi/page1_home.png)

## 📋 Overview

This project explores a banking client dataset (~3,000 clients) to answer core business questions:

- How much loan, deposit, and credit card exposure does the bank hold?
- How do loans and deposits break down by nationality, income band, and relationship tenure?
- Which client segments (gender, banking relationship, investment advisor) drive the numbers?
- What correlations exist between income, age, and account balances?

The result is a 4-page Power BI report plus a supporting exploratory data analysis notebook.

## 📊 Dashboard Pages

| Page | Description |
|---|---|
| **Home** | High-level KPIs — total clients, total loans, total deposits, total fees, credit card amount, and savings — with navigation buttons to each report page |
| **Loan Analysis** | Total loan, bank loan, business lending, and credit card balances broken down by banking relationship, nationality, income band, and client engagement tenure |
| **Deposit Analysis** | Total deposit, bank deposit, checking/savings/foreign currency balances broken down by nationality, income band, and engagement tenure |
| **Summary** | A consolidated view of all key metrics filtered by banking relationship, gender, and investment advisor |

All pages share slicers for **Banking Relationship**, **Gender**, and **Investment Advisor**, plus a time-period filter (All Time, Last 30D/90D/3M/6M/12M/24M, CM/CQ/CY).

<table>
<tr>
<td><img src="powerbi/page2_loan_analysis.png" alt="Loan Analysis" width="400"/></td>
<td><img src="powerbi/page3_deposit_analysis.png" alt="Deposit Analysis" width="400"/></td>
</tr>
<tr>
<td align="center"><em>Loan Analysis</em></td>
<td align="center"><em>Deposit Analysis</em></td>
</tr>
</table>

## 🗂️ Repository Structure

```
Banking-Dashboard-main/
├── data/
│   └── Banking.csv              # Raw client-level banking dataset (~3,000 rows, 25 columns)
├── eda/
│   └── BankEDA.ipynb            # Python exploratory data analysis (pandas, seaborn, matplotlib)
├── powerbi/
│   ├── Banking Dashboard.pbix   # Power BI report file
│   ├── page1_home.png
│   ├── page2_loan_analysis.png
│   ├── page3_deposit_analysis.png
│   └── page4_summary.png
└── README.md
```

## 📁 Dataset

`data/Banking.csv` contains one row per client, with fields including:

- **Client info**: Client ID, Name, Age, Nationality, Occupation, Location ID, Joined Bank date
- **Relationship**: Banking Contact, Fee Structure, Loyalty Classification, Banking Relationship (BRId), Investment Advisor (IAId), Gender (GenderId)
- **Financials**: Estimated Income, Superannuation Savings, Credit Card Balance & Count, Bank Loans, Bank Deposits, Checking Accounts, Saving Accounts, Foreign Currency Account, Business Lending, Properties Owned
- **Risk**: Risk Weighting

## 🔍 Exploratory Data Analysis

`eda/BankEDA.ipynb` walks through:

1. Loading and inspecting the dataset (shape, dtypes, missing values)
2. Binning `Estimated Income` into Low / Mid / High income bands
3. Reviewing category distributions (Nationality, Occupation, Risk Weighting, etc.)
4. Descriptive statistics for numerical fields
5. Parsing `Joined Bank` into a proper datetime
6. Distribution and correlation analysis across financial variables, with scatter plots for key variable pairs

**Key insights from the notebook:**

- **Deposits & Savings** — Bank Deposits and Saving Accounts are highly correlated, suggesting they largely capture overlapping financial behavior (total funds held with the bank).
- **Income, Age & Accumulation** — Age and Estimated Income show moderate correlation with Superannuation, Savings, and Checking balances, consistent with typical financial lifecycle patterns.
- **Properties Owned** — Shows weak correlation with banking variables, implying property ownership is driven more by external factors (location, market conditions, inheritance) than by banking behavior.
- **Business vs. Personal Banking** — Business Lending correlates moderately with Bank Loans but weakly with deposit/property metrics, suggesting it serves a distinct client segment.

## 🛠️ Tools Used

- **Power BI** — dashboard design and DAX measures
- **Python** (pandas, numpy, matplotlib, seaborn) — data cleaning and exploratory analysis

## 🚀 Getting Started

### View the dashboard
Open `powerbi/Banking Dashboard.pbix` in [Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/desktop) (Windows only).

### Run the EDA notebook
```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook eda/BankEDA.ipynb
```
Make sure `data/Banking.csv` is accessible from the notebook's working directory (or update the file path in the first cell).

## 📄 License

No license specified. Add a `LICENSE` file if you intend to make usage terms explicit.

## Author - Pratik Thombre
