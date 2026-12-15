# SaaS Subscription Metrics & Churn Analysis

![Dashboard](dashboard.png)

## 📌 Executive Summary
I analysed a SaaS subscription business in Power BI to answer one question: **which plan creates the most value once acquisition cost and churn are counted?** The data covers 1,000 customers on three plans (Basic, Pro and Enterprise) who signed up between January 2024 and June 2025. The biggest takeaway: Enterprise is the most valuable plan, Pro keeps its customers the longest, and churn jumped from about 5 customers a month to 41 between March and June 2025 while sign-ups stayed steady.

## ✨ Key Highlights
- **Enterprise carries the business:** 273 active Enterprise customers bring in 136,500 of the 207,950 monthly recurring revenue (about 66%), and each one is worth about 22K over their lifetime.
- **Pro retains best:** the lowest monthly churn (1.96%), and the customers who left stayed longest (5.72 months on average).
- **Churn spike:** from March 2025, 23 to 41 customers left every month across all three plans, against 1 to 8 before. Sign-ups stayed between 50 and 65 a month.

## 🗂️ Dataset & Methodology
- **Source & Scope:** a SaaS subscription dataset with three tables: customers (plan, monthly fee, acquisition cost, sign-up date, churn date), subscriptions and revenue. 1,000 customers signed up from 1 January 2024 to 30 June 2025.
- **Tools Used:** Power BI Desktop, with DAX (CALCULATE, DIVIDE, DATEDIFF, ISBLANK, USERELATIONSHIP, AVERAGE).
- **Metric Definitions:** MRR is the monthly fees of active customers, ARR is MRR × 12 and ARPU is MRR ÷ active customers. CAC is the average acquisition cost. LTV is the average monthly fee × lifetime, where lifetime is 1 ÷ monthly churn.
- **Data Preparation:**
    - A blank `churn_date` means the customer is still active, so I did not fill it in. I created a `customer_activity` column (Active or Churned) from it.
    - Built a Date table covering January 2024 to June 2025, with a sort column so months appear in the right order.
    - **The revenue table only holds billing for the 168 churned customers, none of the 832 active ones.** Revenue-based MRR, ARPU and churn would have been wrong, so I rebuilt them from the customers table.
    - Added a `Months_Active` column with DATEDIFF, counting to 30 June 2025 for active customers. Monthly churn is churned customers ÷ total customer-months. The 16.8% overall churn is cumulative over 18 months, not a monthly rate.
    - Linked sign-up and churn dates to the Date table with inactive relationships and USERELATIONSHIP, and used Edit interactions so the plan slicer does not filter the plan comparison table.
- **Limits:** results show links, not causes. LTV uses revenue, not profit, and assumes churn stays constant. Lifetimes of 44 to 51 months are longer than the 18 months of data, so they are estimates. LTV:CAC ratios above 70 are far above the usual benchmark of about 3, so the acquisition costs in this dataset look low.

## 🔍 Key Insights & Findings

### 1. Enterprise creates the most value, and most of the revenue
- **Finding:** Enterprise has the highest LTV (21,991) and best LTV:CAC (110.0), with about 66% of MRR from 33% of active customers. Pro is second, and Basic is last at about 6% of MRR.
- **Query Output / Chart:**

| Plan | Active customers | MRR | Share of MRR | LTV | LTV:CAC |
|---|---|---|---|---|---|
| Basic | 269 | 13,450 | 6.5% | 2,231 | 74.4 |
| Enterprise | 273 | 136,500 | 65.6% | 21,991 | 110.0 |
| Pro | 290 | 58,000 | 27.9% | 10,181 | 101.8 |
| Total | 832 | 207,950 | 100% | 11,594 | 105.3 |

- **Business Impact:** losing one Enterprise customer costs ten times the monthly revenue of losing a Basic one, so keeping them matters most.

### 2. Pro keeps customers the longest
- **Finding:** Pro has the lowest monthly churn (1.96%) and the longest estimated lifetime (about 51 months). Customers who left Pro stayed 5.72 months on average, against 4.97 for Basic. Across all plans, customers who leave do so after about 5 months.
- **Query Output / Chart:**

| Plan | Monthly churn | Estimated lifetime (months) | Avg months before churn |
|---|---|---|---|
| Basic | 2.24% | 44.6 | 4.97 |
| Enterprise | 2.27% | 44.0 | 5.30 |
| Pro | 1.96% | 50.9 | 5.72 |
| All plans | 2.16% | 46.4 | 5.32 |

- **Business Impact:** the gap is small, but Pro is where customers are most likely to stay. Most churn happens around month 5, which is when retention effort should start.

### 3. Churn jumped from March 2025 across every plan
- **Finding:** before March 2025, between 1 and 8 customers left each month. In March 26 left, then 23 in April, 23 in May and 41 in June. Sign-ups stayed steady, so more customers are leaving, not just more customers existing.
- **Query Output / Chart:**

| Month | Basic | Enterprise | Pro | Total churned | Sign-ups |
|---|---|---|---|---|---|
| Mar 2025 | 7 | 12 | 7 | 26 | 65 |
| Apr 2025 | 12 | 4 | 7 | 23 | 57 |
| May 2025 | 7 | 9 | 7 | 23 | 60 |
| Jun 2025 | 16 | 12 | 13 | 41 | 50 |

- **Business Impact:** the 41 customers who left in June alone were worth roughly 9,400 in monthly revenue (about 4.5% of current MRR), and 6,000 of that came from 12 Enterprise customers. The data cannot say what caused it, so it needs investigating.

## 💡 Strategic Recommendations
1. **Investigate the March 2025 churn spike first:** find out what changed that month, such as pricing, a product release, billing problems or a competitor. Every plan was hit, so the cause is probably company-wide. → Expected impact: churn back towards the 1 to 8 a month seen before March
2. **Protect Enterprise accounts:** with 66% of MRR from 273 customers, give them regular check-ins and early warning when usage drops. → Expected impact: protects the largest share of revenue
3. **Act before month 5 and grow Pro:** most customers who leave do so after about 5 months, so run onboarding and check-ins at months 3 to 5, and encourage Basic customers to upgrade to Pro. → Expected impact: longer customer lifetime and higher LTV per customer

## 📂 Repository Structure
- `SaaS Subscription Metrics & Churn Analysis.pbix`: the Power BI report with the data model, DAX measures and dashboard
- `dashboard.png`: screenshot of the final dashboard
- `README.md`: this file
