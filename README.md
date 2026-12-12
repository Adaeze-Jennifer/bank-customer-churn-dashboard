# 🏦Bank Customer Churn Dashboard (Excel)
## Project Overview 
An interactive Excel dashboard that analyses 10,000 bank customers to find who is leaving and why, built with PivotTables, slicers and a country-by-age heatmap.

##  Business Problem
Customer churn costs a bank revenue, and keeping a customer is cheaper than acquiring a new one. This project answers three questions for a retention team:
- How many customers are leaving and at what rate?
- Which customer segment churn the most?
- Where should the bank act first?

## Tools
  Microsoft Excel: PivotTables, PivotCharts, slicers, conditional formatting, ```GetPIVOTDATA```.

## Dataset
  - 10,000 customers, one row per customer
  - Fields: CustomerId, Surname, CreditScore, Geography, Gender, Age, Tenure, Balance, NumOfProducts, HasCrCard, IsActiveMember, EstimatedSalary, Exited
  - Target: ```Exited```(1=left, 0=stayed)
  - Source: ...
 
## Approach

| Step | Details |
| :--- | :--- |
| **1. Business Case** | Reduce customer churn and protect deposit and fee revenue. |
| **2. Stakeholders** | **Retention** (proactive outreach to at-risk accounts), **Marketing** (segmentation & cross-sell campaigns), and **Product** (fixing digital banking & fee friction). |
| **3. Measurement Plan** | Track overall churn rate, segment churn rate, churned customer count, and segment size. |
| **4. Data Preparation** | Checked for duplicates, blanks, and impossible values; created helper columns (`AgeBand`, `BalanceStatus`, `CreditBand`, `ChurnStatus`, `ProductsHeld`, `MemberStatus`, `CardStatus`). |
| **5. Data Structure** | One row per customer covering demographic, financial, and behavioral fields; churn rate is calculated as the average of `Exited`. |
| **6. Analysis & Visuals** | PivotTables feed the dynamic KPI cards, charts, heatmap, and interactive slicers. |

**1. Business Case:** reduce churn and protect revenue.
  
**2. Stakeholders:** 
* _Retention:_ Targets at-risk, high-value account holders for proactive outreach.
* _Marketing:_ Improves segmentation and cross-sell campaigns to boost product stickiness.
*  _Product:_ Fixes friction in digital banking features and fee structures driving closures.
  
**3. Measurement plan:** churn rate overall and by segment, churned customer count, and segment size.

**4. Data preparation:** checked for duplicates, blanks and impossible values, then created helper columns:
  ```AgeBand```, ```BalanceStatus```, ```CreditBand```, ```ChurnStatus```, ```ProductsHeld```, ```MemberStatus``` and ```CardStatus```.
  
**5. Understanding the data:** one row per customer, with demographic, financial and behavioural fields. Churn rate is calculated as the average of Exited.

**6. Analysis and visualisation:** PivotTables feed the KPI cards, charts, heatmap and slicers.

## Key Analytical Insights
- Overall churn is **20.37%** (2,037 of 10,000 customers).
- Germany churns at **32.44%**, about double France (16.15%) and Spain (16.67%). It is higher in every age band, so this is not an age effect.
- Churn peaks at **56.04%** for customers aged **50-59**. The highest-risk cell is German customers aged 50-59 at 70.04%.
- Single-product customers churn at **27.71%** and account for about **69%** of all churn. Customers with 2 products churn at only 7.58%.
- **Inactive members** churn at 26.85%, against 14.27% for active members.
- **Women** churn at 25.07%, against 16.46% for men.
- Customers with **a balance** churn more (24.08%) than those with zero balance (13.82%), so money leaves with them.
- **Credit score is not a driver**. Churn sits between 18.6% and 22.0% across all credit bands.

## Recommendations
- Target **single-product customers** with a second-product offer, starting with Germany and ages 40-59.
- Run a **re-engagement campaign** for inactive members.
- Investigate why **Germany** churns more (service, pricing or competition), since the pattern holds across age groups.

## Limitations
- The dataset gives the number of products, not their type, so the product recommendation should be confirmed with the business.
- Customers with 3 or 4 products churn at 82.71% and 100%, but this group is small (326 customers), so treat it as a warning signal, not a main target.
- This is a practice dataset. Findings show associations, not causes.
  
## Dashboard features
- KPI cards linked to a PivotTable, so they respond to slicers
- Churn rate by country, age group, products held, gender and membership status
- Donut of churned customers by products held
- Country by age-group heatmap built with conditional formatting
- Button slicers for card status, credit band and balance status
- Custom slicer styling to match the dashboard theme

  ## Files
|           File           |                     Description                    |
|:-------------------------|:---------------------------------------------------|
| Bank_Churn.xlsx          | Workbook with the data, pivot tables and dashboard |
| bank_churn_dashboard.png | Dashboard screenshot                               |
| Bank_Churn_Summary.pdf   | Dashboard and stakeholder summary                  |














    
    
