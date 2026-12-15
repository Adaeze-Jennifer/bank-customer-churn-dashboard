# Bank Customer Churn Dashboard | Excel 📊
An interactive Excel dashboard that analyses 10,000 bank customers to find who is leaving and why, built with PivotTables, slicers and a country-by-age heatmap.

![Dashboard](images/bank_customer_churn_dashboard.png)

## 📌Highlight
- **Overall churn:** **20.37%**, or **2,037** of 10,000 customers.
- **Germany stands out:** **32.44%** churn, about double France (16.15%) and Spain (16.67%). It is higher in every age band, so age does not explain it.
- **Churn peaks at ages 50-59:** **56.04%**. German customers in this band reach 70.04%.
- **Single-product customers** make up about **69%** of all churn. Customers with 2 products churn at only 7.58%.
- **Inactive members** churn at **26.85%**, against 14.27% for active ones.

## 🛠Tools
**`Microsoft Excel:`** PivotTables, PivotCharts, slicers, conditional formatting, `GetPIVOTDATA`.

## ❓Business Problem
Customer churn costs a bank revenue, and keeping a customer is cheaper than acquiring a new one. This project answers three questions for a retention team:
- How many customers are leaving and at what rate?
- Which customer segment churn the most?
- Where should the bank act first?
 
## Project Scope & Methodology

| Step | Details |
| :--- | :--- |
| **Business&nbsp;Case** | Reduce customer churn and protect deposit and fee revenue. |
| **Stakeholders** | **Retention** (proactive outreach to at-risk accounts), **Marketing** (segmentation & cross-sell campaigns), and **Product** (fixing digital banking & fee friction). |
| **Measurement&nbsp;Plan** | Track overall churn rate, segment churn rate, churned customer count, and segment size. |
| **Data&nbsp;Preparation** | Checked for duplicates, blanks, and impossible values; created helper columns (`AgeBand`, `BalanceStatus`, `CreditBand`, `ChurnStatus`, `ProductsHeld`, `MemberStatus`, `CardStatus`). |
| **Data&nbsp;Structure** | One row per customer covering demographic, financial, and behavioral fields; churn rate is calculated as the average of `Exited`. |
| **Analysis&nbsp;&&nbsp;Visuals** | PivotTables feed the dynamic KPI cards, charts, heatmap, and interactive slicers. |

## 📚Dataset
- 10,000 customers, one row per customer
- **Fields:** `CustomerId`, `Surname`, `CreditScore`, `Geography`, `Gender`, `Age`, `Tenure`, `Balance`, `NumOfProducts`, `HasCrCard`, `IsActiveMember`, `EstimatedSalary`, `Exited`
- **Target:** `Exited` (1=left, 0=stayed)
- **Source:** Add the source link here.

## 📈Key Analytical Insights
- Overall churn is **20.37%** (2,037 of 10,000 customers).
- Germany churns at **32.44%**, about double France (16.15%) and Spain (16.67%). It is higher in every age band, so this is not an age effect.
- Churn peaks at **56.04%** for customers aged **50-59**. The highest-risk cell is German customers aged 50-59 at 70.04%.
- Single-product customers churn at **27.71%** and account for about **69%** of all churn. Customers with 2 products churn at only 7.58%.
- **Inactive members** churn at 26.85%, against 14.27% for active members.
- **Women** churn at 25.07%, against 16.46% for men.
- Customers with **a balance** churn more (24.08%) than those with zero balance (13.82%), so money leaves with them.
- **Credit score is not a driver**. Churn sits between 18.6% and 22.0% across all credit bands.

## 💡Recommendations
- Target **single-product customers** with a second-product offer, starting with Germany and ages 40-59.
- Run a **re-engagement campaign** for inactive members.
- Investigate why **Germany** churns more (service, pricing or competition), since the pattern holds across age groups.

## ⚠️Limitations
> [!NOTE]
> **Product granularity:** The dataset tracks product count rather than specific product types, so product recommendations should be validated with internal banking data.
> 
> **Sample size caveat:** Customers with 3–4 products churn at 82.71%–100%, but represent a small group (326 customers), so treat it as a secondary signal rather than a primary target.
> 
> **Correlation vs. causation:** This is a practice dataset; findings highlight statistical associations rather than proven causes.
  
## 📊Dashboard features
- KPI cards linked to a PivotTable, so they respond to slicers
- Churn rate by country, age group, products held, gender and membership status
- Donut of churned customers by products held
- Country by age-group heatmap built with conditional formatting
- Button slicers for card status, credit band and balance status
- Custom slicer styling to match the dashboard theme

## 📂 Repository Structure

```text
├── images/
│   └── bank_customer_churn_dashboard.png
├── project files/
│   └── bank_customer_churn_analysis.xlsx
├── data_dictionary.md
└── README.md
```

## 📒 Project Files

| File / Folder | Description |
| :--- | :--- |
| [**bank_customer_churn_analysis.xlsx**](https://github.com/Adaeze-Jennifer/bank-customer-churn-excel-dashboard/blob/main/project%20files/bank_customer_churn_analysis.xlsx) | Complete Excel workbook containing the cleaned data, engineered helper columns, PivotTables, and interactive dashboard. |
| [**bank_customer_churn_dashboard.png**](https://github.com/Adaeze-Jennifer/bank-customer-churn-excel-dashboard/blob/main/images/bank_customer_churn_dashboard.png) | High-resolution snapshot of the final interactive Excel dashboard. |
| [**data_dictionary.md**](https://github.com/Adaeze-Jennifer/bank-customer-churn-excel-dashboard/blob/main/data_dictionary.md) | Documentation of all 13 original dataset fields and 7 engineered helper columns. |
| [**README.md**](https://github.com/Adaeze-Jennifer/bank-customer-churn-excel-dashboard/blob/main/README.md) | Executive summary, methodology, key findings, business implications, and recommendations. |

### 👤 Contact & Connection
> **Name** Adaeze Jennifer Onuigbo
> 
> **Role** Data Analyst & Business Intelligence Analyst
> 
> **Connect** [Email](mailto:adaezeonuigbo15@gmail.com) | [LinkedIn](https://www.linkedin.com/in/adaezeonuigbo) | [GitHub](https://github.com/Adaeze-Jennifer) |


[↑ Back to Top](#top)
