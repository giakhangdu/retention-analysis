# retention-analysis# MavenFlix — Subscription Churn & Customer Retention Analysis

**Tools:** SQL Server · Python · pandas · seaborn · Excel · Power BI  
**Reporting period:** September 2022 – August 2023

## Project Overview

MavenFlix is a subscription-based streaming service in this case study. This project analyzes subscription acquisition, cancellations, churn, and customer retention to understand how subscription performance changes over time and identify opportunities to improve retention.

The primary analysis was conducted using SQL and Python. Excel was used to independently validate selected KPIs, while Power BI provides a supporting visual dashboard.

## Business Objectives

The analysis aims to answer four questions:

1. How did new subscriptions and cancellations change over time?
2. Did monthly subscription churn improve or worsen?
3. How quickly do customers become inactive after acquisition?
4. Do newer acquisition cohorts demonstrate stronger retention?

## Dataset Overview

The cleaned dataset contains:

- **3,069** subscription records
- **2,877** unique customers
- **1,065** records without a recorded cancellation date

Customers may have multiple subscription records, including re-subscriptions.

The analysis focuses on 12 complete months, from September 2022 through August 2023. Incomplete September 2023 data is excluded from monthly performance comparisons.

## Methodology

### SQL — Subscription Performance

SQL was used to calculate monthly new subscriptions, cancellations, opening subscription balances, and opening-base churn rates.

Monthly churn measures the proportion of subscriptions active at the beginning of a month that were canceled during that month.

### Python — Customer Cohort Retention

Customers were assigned to acquisition cohorts based on their first observed subscription month.

Retention was measured using active customer status at each month-end. Customers who canceled and later re-subscribed remained assigned to their original cohort.

The results were visualized through a cohort retention heatmap.

## Key Findings

| Finding | Evidence |
|---|---|
| Churn improved overall | Opening-base churn declined from 30.98% in October 2022 to 18.03% in August 2023 |
| Cancellation volume increased | Monthly cancellations rose from 33 in September 2022 to 219 in August 2023 |
| Early customer attrition was substantial | September 2022 cohort retention fell from 86.38% in Month 0 to 44.60% in Month 2 |
| Retention patterns were broadly consistent | Newer cohorts did not consistently outperform older cohorts at comparable ages |

## Business Recommendations

1. Investigate early cancellations by examining onboarding, customer engagement, and cancellation reasons.
2. Monitor cohort retention at consistent ages to identify meaningful changes in customer behavior.
3. Evaluate cancellation volumes alongside churn rates to distinguish increased subscriber volume from deteriorating retention.

These recommendations identify areas for investigation rather than proven causes or tested interventions.

## Validation

Selected SQL and Python metrics were independently verified in Excel.

| Metric | Validated result |
|---|---:|
| Unique customers | 2,877 |
| September 2022 new subscriptions | 217 |
| October 2022 opening subscriptions | 184 |
| October 2022 opening-base cancellations | 57 |
| October 2022 churn rate | 30.98% |

## Tools

- **SQL Server:** Subscription KPIs and churn analysis
- **Python / pandas:** Data preparation and cohort calculations
- **Seaborn / Matplotlib:** Retention visualization
- **Excel:** KPI validation
- **Power BI:** Supporting analytical dashboard

## Analytical Limitations

- Missing cancellation dates indicate no recorded cancellation, not guaranteed ongoing payments.
- Cohort retention allows re-subscribed customers to become active again, so it does not measure uninterrupted retention.
- The dataset does not include customer engagement or cancellation reasons, limiting causal interpretation.
- September 2023 is incomplete and excluded from monthly reporting.

## Conclusion

The MavenFlix analysis identifies substantial early customer attrition alongside an overall improvement in monthly opening-base churn. These findings support further investigation into early customer experience and ongoing cohort-based retention monitoring.
