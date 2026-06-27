# Part 2: KPI Framework, Business Experiment Analysis & Decision Recommendation

This repository contains the analysis and recommendation for a new onboarding and activation campaign launched by a subscription-based digital product company. The objective of the experiment was to evaluate if the new onboarding experience (Treatment) drives higher paid conversion and early engagement compared to the existing experience (Control).

---

## Repository Structure

The project is organized according to the required folder structure:

```
part2_kpi_experiment/
├── data/
│   └── campaign_experiment_data.xlsx          # Raw campaign experiment dataset
├── analysis/
│   ├── experiment_analysis.xlsx               # Data cleaning & hypothesis testing calculations
│   └── hypothesis_test_notes.md               # Statistical formulation and p-value logs
├── outputs/
│   ├── kpi_tree.png                           # Visual KPI tree framework
│   ├── experiment_summary.xlsx                # Control vs Treatment overall & segment comparison
│   └── recommendation_memo.md                 # Executive memo and rollout recommendation
├── screenshots/
│   ├── summary_metrics.png                    # Table of Control vs Treatment comparison metrics
│   ├── hypothesis_test_output.png             # Visual card of Z-test statistics and conclusions
│   └── kpi_tree_preview.png                   # Preview of the KPI tree
└── README.md                                  # Main project documentation
```

---

## 1. Business Context & Problem Statement

### Business Problem Statement:
Leadership needs to decide whether to roll out the new onboarding and activation campaign (Treatment) to 100% of users. The onboarding flow impacts all newly signed-up users. The goal of the new campaign is to improve early engagement and paid conversion rates. However, we must monitor operational risks, specifically customer support overhead and potential refunds, and verify that the campaign does not harm specific user segments. Conclusive statistical evidence of a conversion lift, along with stable guardrail metrics, is required before making a full launch recommendation.

---

## 2. Dataset Description

The dataset `data/campaign_experiment_data.xlsx` consists of **1,408 raw rows** and 16 columns:
*   `user_id`: Unique identifier for each user.
*   `signup_date`: Timestamp of user signup.
*   `experiment_group`: Group assignment (Control vs. Treatment).
*   `region` / `device_type` / `traffic_source` / `plan_type`: User demographics and acquisition metadata.
*   `visited_landing_page` / `started_trial` / `completed_onboarding` / `converted_to_paid` / `refund_requested`: Binary indicators (1 = Yes, 0 = No).
*   `revenue_30d`: Revenue generated within 30 days of signup.
*   `support_tickets_30d`: Count of support tickets submitted.
*   `days_to_convert`: Number of days from signup to paid conversion.
*   `engagement_score`: User activity score (0 to 100).

---

## 3. Data Cleaning & Preparation (Task 4)

We cleaned and prepared the raw dataset for analysis in `analysis/experiment_analysis.xlsx` using the following steps:
1.  **Duplicate User IDs**: Identified 8 duplicate user IDs (representing 16 identical rows). Dropped the 8 duplicate rows to preserve data integrity, leaving **1,400 unique users** (Control: 690, Treatment: 710).
2.  **Missing Values**:
    *   `device_type`: 18 missing values (~1.3%) were imputed as `'Unknown'` to retain the records for analysis.
    *   `traffic_source`: 24 missing values (~1.7%) were imputed as `'Unknown'`.
    *   `engagement_score`: 14 missing values (~1.0%) were imputed using the respective group median (`59.9` for both Control and Treatment).
    *   `days_to_convert`: 1,336 missing values are expected, as they represent non-converted users. These were left as null.
3.  **Invalid Binary Values**: Checked binary columns (`visited_landing_page`, `started_trial`, `completed_onboarding`, `converted_to_paid`, `refund_requested`) and confirmed they contained only valid `0` and `1` values.
4.  **Outliers in Revenue**: Evaluated the revenue of converted users. The upper outlier fence was calculated via the IQR method as **$2,868.49**. We identified 3 converted users with extremely high revenues ($8,610.72, $6,788.95, and $3,887.98). We kept these outliers in the final analysis because they represent genuine business value (whales) and excluding them would artificially underestimate total revenue.
5.  **Selection Bias Check**: Evaluated segment distributions (Region, Device, Traffic Source, Plan Type) between Control and Treatment. The segments were evenly balanced (deviations within ±2%), indicating that randomization was successful and selection bias is absent.

---

## 4. North Star Metric Selection (Task 2)

We selected **Paid Conversion Rate** (the proportion of signup users who become paying customers) as the primary success metric.

*   **Why it is the North Star**: It directly connects onboarding and early engagement to bottom-of-funnel business growth (Monthly Recurring Revenue).
*   **Why other metrics are supporting**: Onboarding completion and engagement scores are leading indicators of product adoption, but they are vain metrics if they do not convert into paid subscriptions.
*   **Blind Optimization Risks**: Optimizing conversion rate blindly might lead to an influx of low-tier paying customers (diluting ARPPU) or cause severe customer support overload due to onboarding confusion.

---

## 5. KPI Tree Summary (Task 3)

The KPI tree breaks down the North Star metric into drivers, sub-drivers, and guardrails:
*   **North Star**: Paid Conversion Rate
*   **Primary Drivers**:
    1.  *Onboarding Engagement*: User progression from signup to onboarding completion.
    2.  *Trial Activation*: Value discovery and activity during the trial period.
    3.  *Monetization Efficiency*: Rate at which trials convert to paid plans.
*   **Sub-Drivers**:
    *   *Onboarding Engagement*: Landing Page Visit Rate, Onboarding Completion Rate.
    *   *Trial Activation*: Trial Start Rate, Average Engagement Score.
    *   *Monetization Efficiency*: Average Days to Convert, ARPU & Plan Tier upgrades.
*   **Guardrail Metrics**:
    1.  *Support Ticket Rate*: Monitors operational burden and user confusion.
    2.  *Refund Rate*: Monitors user dissatisfaction and transaction quality.
    3.  *Segment-level Decline (Social)*: Monitors channel-specific friction.

---

## 6. Hypothesis Test Summary (Task 6 & 7)

We conducted a two-sample Z-test for proportions to evaluate the difference in Paid Conversion Rate:
*   **Null Hypothesis (\(H_0\))**: \(p_{\text{Treatment}} = p_{\text{Control}}\) (No difference in conversion rate).
*   **Alternate Hypothesis (\(H_1\))**: \(p_{\text{Treatment}} \neq p_{\text{Control}}\) (Significant difference).
*   **Significance Level (\(\alpha\))**: 5% (0.05).
*   **Results**:
    *   *Control Conversion Rate*: **3.19%** (22 / 690)
    *   *Treatment Conversion Rate*: **7.04%** (50 / 710)
    *   *Z-Statistic*: **3.2640**
    *   *P-Value (Two-tailed)*: **0.001099**
*   **Statistical Conclusion**: Reject \(H_0\) since \(p = 0.0011 < 0.05\). The Treatment onboarding campaign drives a statistically significant increase in the paid conversion rate.

---

## 7. Guardrail Metrics Evaluation (Task 8)

We evaluated 3 primary guardrail risks:
1.  **Support Ticket Rate (High Risk)**: The user-level support ticket rate rose significantly from **14.78% in Control to 24.79% in Treatment** (\(p < 0.0001\)). This represents a severe operational risk, indicating user friction or confusion in the new onboarding flow.
2.  **Refund Rate (Low Risk)**: The refund rate rose slightly from **0.0% to 0.42%** (3 refunds in Treatment). While not statistically significant (\(p = 0.11\)), it requires ongoing monitoring.
3.  **Monetization Quality (Dilution)**: Average revenue per converted user (ARPPU) fell by **-52.74%** (from $1,630 to $770). Average revenue per user (ARPU) is virtually flat ($51.97 vs $54.25) and not statistically significant. This indicates that the campaign drives conversion volume by bringing in lower-paying users, but fails to upsell or convert high-value tiers.

---

## 8. Final Recommendation (Task 9)

We recommend a **Segmented Rollout & Optimize** strategy:
1.  **Exclude Social Segment**: Do not launch the Treatment experience for "Social" traffic. The Social segment experienced a **-21.82% drop in conversion** and a **-62.12% drop in ARPU** under the Treatment onboarding campaign. Keep Social traffic on the Control onboarding experience.
2.  **Launch for Non-Social Traffic**: Deploy the new onboarding experience to Mobile, Tablet, and other traffic channels, where conversion and engagement lifts are strong and positive.
3.  **Conduct UX Audit**: Initiate a 2-week UX sprint to investigate the causes behind the 67% increase in support tickets and fix confusing elements in the new onboarding flow.
4.  **Introduce Upsell Triggers**: Refine onboarding price communication on Desktop to counteract the drop in Average Revenue Per Converted User (ARPPU).

---

## 9. Assumptions and Limitations

*   **Short Timeframe**: The analysis is restricted to 30 days of data post-signup. We cannot assess long-term churn, customer lifetime value (LTV), or long-term retention.
*   **Sample Size**: A sample of 1,400 users is relatively small, which might lead to high variance in monetization metrics (e.g. ARPU).
*   **Outliers**: Revenue averages are heavily influenced by a few high-value outliers (whales), which skews the ARPPU.

---

## 10. Screenshots Included

1.  `screenshots/summary_metrics.png`: Control vs Treatment summary table comparing all 11 key metrics.
2.  `screenshots/hypothesis_test_output.png`: Test output card showing Z-test inputs, statistics, p-value, and decision rule.
3.  `screenshots/kpi_tree_preview.png`: Visual layout of the KPI tree showing drivers, sub-drivers, and guardrails.
