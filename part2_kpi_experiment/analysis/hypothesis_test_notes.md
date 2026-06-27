# Hypothesis Test Notes: Paid Conversion Rate Analysis

This document details the statistical hypothesis testing conducted to evaluate the impact of the new onboarding and activation campaign (Treatment) on user paid conversion rates.

---

## 1. Test Formulation & Parameters

*   **Primary Success Metric**: Paid Conversion Rate (`converted_to_paid`)
    *   **Definition**: Number of users who converted to a paid plan / Total number of users signed up.
    *   **Rationale for Selection**: This is the ultimate monetization success metric that directly impacts business growth and Monthly Recurring Revenue (MRR). While landing page visits, trial starts, and onboarding completion rates are leading indicators of engagement, paid conversion measures the bottom-of-funnel business impact.
*   **Significance Level (\(\alpha\))**: 5% (0.05)
*   **Test Type**: Two-Sample Z-Test for Two Independent Proportions
    *   A two-tailed test was performed to check for any significant difference in either direction (positive or negative).
    *   A one-tailed test (Treatment > Control) was also analyzed to specifically evaluate conversion improvement.

### Hypotheses:
*   **Null Hypothesis (\(H_0\))**: There is no difference in the paid conversion rates between the Treatment group (new onboarding campaign) and the Control group (existing onboarding experience).
    \[H_0: p_{\text{Treatment}} = p_{\text{Control}}\]
*   **Alternative Hypothesis (\(H_1\))**: There is a statistically significant difference in the paid conversion rates between the Treatment group and the Control group.
    \[H_1: p_{\text{Treatment}} \neq p_{\text{Control}}\]
    *(For the one-tailed test: \(H_1: p_{\text{Treatment}} > p_{\text{Control}}\))*

---

## 2. Dataset Inputs

Following data cleaning (removing 8 duplicate records and getting 1,400 unique users), the inputs are:

| Parameter | Control Group (Control) | Treatment Group (Treatment) | Combined / Pooled |
| :--- | :---: | :---: | :---: |
| **Sample Size (\(n\))** | 690 | 710 | 1,400 |
| **Paid Conversions (\(x\))** | 22 | 50 | 72 |
| **Conversion Rate (\(p\))** | **3.19%** (0.031884) | **7.04%** (0.070423) | **5.14%** (0.051429) |
| **Absolute Conversion Lift** | — | **+3.85%** | — |
| **Relative Conversion Lift** | — | **+120.9%** | — |

---

## 3. Statistical Calculations

### Pooled Proportion (\(p_{\text{pool}}\)):
\[p_{\text{pool}} = \frac{x_1 + x_2}{n_1 + n_2} = \frac{22 + 50}{690 + 710} = \frac{72}{1400} \approx 0.051429\]

### Standard Error (\(SE\)):
\[SE = \sqrt{p_{\text{pool}} \times (1 - p_{\text{pool}}) \times \left(\frac{1}{n_1} + \frac{1}{n_2}\right)}\]
\[SE = \sqrt{0.051429 \times (1 - 0.051429) \times \left(\frac{1}{690} + \frac{1}{710}\right)} \approx 0.011807\]

### Z-Statistic:
\[Z = \frac{p_2 - p_1}{SE} = \frac{0.070423 - 0.031884}{0.011807} \approx 3.2640\]

### P-Value:
*   **Two-tailed P-Value**: **0.001099** (0.11%)
*   **One-tailed P-Value**: **0.000549** (0.05%)

---

## 4. Decision Rule & Statistical Conclusion

*   **Decision Rule**: Reject \(H_0\) if P-Value < \(\alpha\) (0.05).
*   **Comparison**: \(P\text{-Value } (0.001099) < 0.05\).
*   **Decision**: **Reject the Null Hypothesis (\(H_0\))**.
*   **Conclusion**: There is a highly statistically significant difference in paid conversion rates between the Control and Treatment groups. The Treatment group shows a significant, positive improvement in the conversion rate.

---

## 5. Supporting Metrics Hypothesis Tests

To build confidence and examine the full funnel, additional hypothesis tests were run:

1.  **Onboarding Completion Rate** (Z-test for Proportions):
    *   *Control*: 15.65% | *Treatment*: 21.13%
    *   *Z-Statistic*: 2.6414 | *P-Value*: **0.0083**
    *   *Result*: **Statistically Significant**. Onboarding completion is significantly higher under the new campaign.
2.  **Average Engagement Score** (Two-Sample T-test, unequal variance):
    *   *Control*: 57.03 | *Treatment*: 62.94
    *   *T-Statistic*: 7.9282 | *P-Value*: **< 0.000001**
    *   *Result*: **Statistically Significant**. Early product engagement is significantly higher in the Treatment group.
3.  **Average Days to Convert** (Two-Sample T-test, unequal variance):
    *   *Control*: 8.86 days | *Treatment*: 6.40 days
    *   *T-Statistic*: -2.8004 | *P-Value*: **0.0083**
    *   *Result*: **Statistically Significant**. Treatment users convert ~2.5 days faster on average.
4.  **Support Ticket Submission Rate** (Z-test for Proportions, user-level):
    *   *Control*: 14.78% | *Treatment*: 24.79%
    *   *Z-Statistic*: 4.6921 | *P-Value*: **< 0.00001**
    *   *Result*: **Statistically Significant increase (Risk Alert!)**. Treatment users have a significantly higher support ticket rate.
5.  **Average Revenue Per User (ARPU)** (Two-Sample T-test):
    *   *Control*: $51.97 | *Treatment*: $54.25
    *   *T-Statistic*: 0.1122 | *P-Value*: **0.9107**
    *   *Result*: **Not Statistically Significant**. The overall average revenue generated per user does not show a statistically significant difference due to high variance and dilution of conversion quality.

---

## 6. Business Interpretation

The statistical analysis shows that the new onboarding and activation campaign successfully drives early engagement and conversion:
1.  **Funnel Improvement**: Users are converting to paid subscriptions at more than double the rate (7.04% vs 3.19%).
2.  **Conversion Speed**: Users who convert do so 28% faster under the Treatment (6.4 days vs 8.9 days), increasing cash flow velocity.
3.  **Monetization Dilution**: Although conversion rate doubled, ARPU is flat and not statistically different. The average revenue per converted user (ARPPU) dropped from $1,630 to $770. This implies the Treatment campaign converted lower-spending "Basic" and "Free" users at a higher rate, while failing to secure or upsell high-spending users.
4.  **Support Load Warning**: The support ticket submission rate increased from 14.8% to 24.8% (a 67.7% relative increase). This indicates that while the new onboarding campaign is persuasive enough to convert users, it introduces confusion or issues that require support intervention.
