# Customer Churn Analysis

**Tools:** Python, SQL, Pandas, Matplotlib  
**Data:** IBM Telco dataset — 7,043 customers

## Summary
Analyzed customer churn to identify key drivers and quantify revenue impact. Found that **26.5% of customers churn**, costing an estimated **$1.67M per year**.

## Top Findings
- Month-to-month contracts churn at **42.7%** and drive **87% of revenue loss**
- New customers (0–12 months) churn at **47.4%** — nearly 3x the rate of long-term customers
- Electronic check users churn at **45.3%** vs. ~15% for auto-pay

## Recommendations
Three targeted interventions estimated to recover **$329K/year** (10% improvement assumption):
1. Convert month-to-month customers to annual contracts
2. Proactive onboarding program for first-year customers
3. Auto-pay migration incentive for electronic check users

## Notebooks
`01_explore` → `02_clean` → `03_segment` → `04_retention_revenue` → `05_recommendation`

![Recommendation Impact](outputs/recommendations.png)
