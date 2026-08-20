# Netflix Customer Churn Analysis | Engagement, Revenue & Retention Drivers

## Executive Summary

This project analyses a dataset of **5,000 Netflix customers** to understand why customers churn, how churn affects revenue, and which customer behaviours and subscription plans contribute most to these losses.

The analysis evaluates churn through two complementary lenses:

**1. Customer Engagement Churn** — How many customers are leaving?

**2. Revenue Churn** — How much revenue is lost when they leave?

The findings show that **engagement-driven churn and revenue-driven churn are not driven by the same customer groups**, suggesting that retention strategy should address both customer volume and financial value separately.

### Key takeaway

- Low-watch-time users drive a large share of **customer churn**
- High-watch-time users, particularly Premium and Standard subscribers, drive a larger share of **revenue loss**
- Basic-plan customers have the highest churn rate
- Premium customers create the highest financial impact when they churn

## Tableau Dashboard

The interactive Tableau analysis is included in this repository as a packaged workbook:

**[Open Tableau Workbook](Netflix%20Customer%20Churn%20Analysis.twbx)**

The workbook contains interactive views covering overall churn KPIs, engagement-driven churn, revenue loss, subscription-tier analysis and customer segmentation.

---

## Data and Scope

The project uses a sample dataset containing **5,000 Netflix users** and includes:

- Customer demographics
- Average daily watch time
- Subscription type
- Monthly subscription fee
- Churn status

The analysis focuses on:

- Watch time vs. churn likelihood
- Watch time vs. revenue lost from churn
- Churn by subscription plan
- Customer churn vs. churned revenue
- Age, gender, geographic region and genre preference

---

## Key Findings

### Overall Metrics

| Metric | Value |
|---|---:|
| Churn Rate | **50.3%** |
| Churned Customers | **2,515** |
| Total Revenue | **€63,467** |
| Churned Revenue | **€30,520** |
| Revenue Loss from Churn | **48%** |

---

### 1. Watch Time vs. Customer Churn

**57% of customers watching under 1 hour/day churned.**

Low watch time represents the strongest engagement-related churn signal in the analysis, indicating that customers with weak platform engagement are more likely to cancel.

---

### 2. Watch Time vs. Revenue Loss

Customers watching **over 5 hours/day generated €22,174 in monthly churned revenue**.

Although these customers churn at a lower rate than low-engagement users, they represent a substantially greater financial loss when they leave because high-watch-time users are concentrated in higher-value subscription tiers.

---

### 3. Subscription Plan vs. Customer Churn

| Plan | Monthly Fee | Churned | Active |
|---|---:|---:|---:|
| Basic | €8.99 | 1,027 | 634 |
| Standard | €13.99 | 748 | 898 |
| Premium | €17.99 | 740 | 953 |

The **Basic plan has the highest churn rate at 61.83%**, indicating a greater risk of customer-volume loss within the entry-level segment.

---

### 4. Subscription Plan vs. Revenue Loss

Premium subscribers generate the largest revenue impact when they churn.

**Premium churned revenue: €12,580**

This indicates that customer count alone is not sufficient for retention planning: losing fewer Premium customers can have a larger financial consequence than losing more Basic customers.

---

### 5. Low-Engagement Risk Group

Among customers watching **under 1 hour/day**:

| Plan | Churn Rate |
|---|---:|
| Basic | **66.67%** |
| Standard | **44.68%** |
| Premium | **57.69%** |

The Basic segment is again the most vulnerable, reinforcing the relationship between low engagement and churn.

---

### 6. High-Value Risk Group

Among customers watching **over 5 hours/day**, churned revenue was:

| Plan | Churned Revenue |
|---|---:|
| Basic | **€6,040** |
| Standard | **€7,124** |
| Premium | **€9,010** |

Premium customers therefore represent the largest revenue exposure within the high-engagement churn segment.

---

## Key Insights

### Engagement and revenue churn behave differently

**Low watch time drives customer-count loss, while high watch time drives larger revenue loss.**

These are two different retention problems and should not be evaluated using a single churn metric.

### Two distinct churn-risk groups emerge

**Engagement-risk users**
- Lower watch time
- Higher probability of cancellation
- Strongest impact on customer retention

**Revenue-risk users**
- Higher watch time
- More concentrated in Standard and Premium tiers
- Larger financial impact when churn occurs

### Basic customers drive churn volume

The Basic tier records the highest churn rate at **61.83%**, suggesting a potential issue with perceived value, engagement or content alignment.

### Premium customers drive financial exposure

Premium customers produce the greatest churned revenue despite having fewer churned customers than the Basic tier.

### Other customer characteristics show limited actionable signal

The analysis also examined:

- Age
- Gender
- Geographic region
- Genre preference
- Average age

No strong or actionable relationship with churn was identified for these variables in this dataset.

This reinforces the importance of **engagement level and subscription tier** as the primary signals identified in the analysis.

---

## Recommendations

### Product & Engagement

- Strengthen onboarding and early-stage engagement for low-watch-time users
- Trigger retention workflows when customer watch time begins to decline
- Improve recommendation and content-discovery experiences for weakly engaged users

### Business & Strategy

- Reassess the **Basic plan value proposition** given its 61.83% churn rate
- Develop dedicated retention strategies for **Premium subscribers**
- Prioritise high-value customers when designing save and win-back programmes

### Marketing

- Segment retention campaigns using both **watch time and subscription tier**
- Tailor win-back offers toward high-value churned customers
- Use engagement decline as an early warning indicator rather than waiting for cancellation

---

## Analytical Framework

The project deliberately separates churn into two dimensions:

```text
                 Customer Churn
                       │
          ┌────────────┴────────────┐
          │                         │
   Engagement Churn          Revenue Churn
          │                         │
    Customer volume            Financial impact
          │                         │
   Low-watch users          High-value users
          │                         │
    Retention focus          Revenue retention
```

This framework prevents a high-volume, low-value churn segment from being treated the same way as a lower-volume, high-value churn segment.

---

## Files in this Repository

| File | Description |
|---|---|
| [`netflix_customer_churn(1).sql`](netflix_customer_churn%281%29.sql) | SQL analysis covering churn, revenue, watch time, subscription tiers and customer segmentation |
| [`streaming_company_churn_cleaned(1).xlsx`](streaming_company_churn_cleaned%281%29.xlsx) | Cleaned customer dataset used for the analysis |
| [`Netflix Customer Churn Analysis.twbx`](Netflix%20Customer%20Churn%20Analysis.twbx) | Packaged Tableau workbook containing the interactive dashboard |

---

## Tools Used

- **SQL** — Data analysis, segmentation, churn and revenue calculations
- **Excel** — Data preparation and cleaned analytical dataset
- **Tableau** — Interactive dashboarding and visual analysis

---

## Limitations

- Dataset contains **5,000 customers** and may not represent Netflix's full customer population
- Watch time is the primary behavioural measure available
- No qualitative information such as customer satisfaction, support interactions or cancellation reasons is included
- Demographic and genre variables did not show strong actionable relationships with churn in this dataset

---

## Next Steps

Potential extensions of the analysis include:

- Building a **machine-learning churn prediction model**
- Analysing month-to-month changes in customer watch time
- Expanding the dataset with additional behavioural variables
- Developing **Customer Lifetime Value (CLV)** segmentation
- Testing retention strategies through **A/B testing**

---

## Project Conclusion

The analysis shows that **customer churn should not be treated as a single problem**.

Low-engagement customers represent the largest threat to the customer base, while high-value Premium and Standard customers represent a greater threat to recurring revenue when they churn.

A more effective retention strategy would therefore combine:

**engagement-based intervention + subscription-tier prioritisation + targeted high-value win-back campaigns.**
