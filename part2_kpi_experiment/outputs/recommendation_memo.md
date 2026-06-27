# Business Recommendation Memo: Onboarding & Activation Campaign

**TO**: Leadership Team  
**FROM**: Lead Business Analyst  
**DATE**: June 27, 2026  
**SUBJECT**: A/B Test Analysis & Rollout Recommendation: New Onboarding & Activation Campaign  

---

## 1. Executive Summary

We recently completed a comprehensive business experiment to evaluate a new onboarding and activation campaign designed to improve user conversion and early engagement. A sample of **1,400 unique users** was randomized into two groups:
*   **Control Group (690 users)**: Experienced the existing onboarding flow.
*   **Treatment Group (710 users)**: Experienced the new onboarding campaign.

**Core Findings:**
1.  **Monetization**: The paid conversion rate **more than doubled**, rising from **3.19% in Control to 7.04% in Treatment** (Relative Lift: **+120.9%**). This result is highly statistically significant (\(p = 0.0011\)).
2.  **Engagement**: Onboarding completion rates rose by **+34.98%** (relative lift) and average engagement scores increased by **+10.37%**, indicating the campaign successfully hooks early-stage users.
3.  **Friction Alert**: User-level support ticket rates jumped from **14.78% to 24.79%** (Relative Lift: **+67.70%**), indicating substantial user friction.
4.  **Revenue Quality**: Average revenue per converted user (ARPPU) dropped from **$1,630.10 to $770.41** (a **-52.74%** decline). Overall Average Revenue Per User (ARPU) showed a modest, non-significant increase (+4.38%).
5.  **Social Decline**: The "Social" traffic segment performed worse under the new campaign, experiencing a **-21.82%** drop in conversion and a **-62.12%** drop in ARPU.

Based on these mixed signals, **we recommend a Segmented / Conditional Rollout**: launch the campaign to all segments except "Social" traffic, while simultaneously initiating a task force to resolve onboarding usability issues to mitigate support load and revenue dilution.

---

## 2. North Star Metric Selection

We select **Paid Conversion Rate** as the North Star Metric for this experiment. 

### Rationale:
*   **Business Growth Connection**: Paid conversion is the ultimate bottom-of-funnel indicator of customer acquisition cost (CAC) efficiency and Monthly Recurring Revenue (MRR) expansion.
*   **Why other metrics are supporting**:
    *   *Landing Page Visit Rate* and *Trial Start Rate* are top-of-funnel leading indicators but do not guarantee revenue generation.
    *   *Onboarding Completion Rate* and *Engagement Score* measure early utility but are useless if users do not convert to paying customers.
    *   *ARPU* is a critical financial metric, but it is highly sensitive to extreme outliers and plan distributions, making conversion rate a cleaner indicator of product adoption.
*   **Risk of Blind Optimization**: Optimizing paid conversion rate blindly could lead to a massive influx of low-value converted users (diluting average customer value) and place a severe operational burden on customer support. We must monitor guardrails to ensure healthy growth.

---

## 3. KPI Framework & Tree

```
                      [Paid Conversion Rate] <-- (North Star Metric)
                                |
       +------------------------+------------------------+
       |                        |                        |
[Onboarding Engagement]  [Trial Activation]    [Monetization Efficiency] <-- (Primary Drivers)
       |                        |                        |
 +-----+-----+            +-----+-----+            +-----+-----+
 |           |            |           |            |           |
[Landing]   [Onboarding] [Trial]     [Avg. Eng.]  [Days to]   [ARPU & Plan] <-- (Sub-drivers)
[Page Visit] [Completion] [Start]     [Score]      [Convert]   [Upgrades]
 
 Guardrails: [Support Ticket Rate] | [Refund Rate] | [Segment-level Decline (Social)]
```

---

## 4. Experiment Result Summary

The following table summarizes the key metrics across Control and Treatment groups:

| Metric | Control | Treatment | Difference | Relative Lift | Statistical Significance (\(\alpha=0.05\)) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **User Count** | 690 | 710 | +20 | +2.90% | N/A |
| **Landing Page Visit Rate** | 63.62% | 72.39% | +8.77% | +13.78% | Yes (\(p < 0.001\)) |
| **Trial Start Rate** | 25.07% | 29.01% | +3.94% | +15.72% | Yes (\(p = 0.045\)) |
| **Onboarding Completion Rate** | 15.65% | 21.13% | +5.47% | +34.98% | Yes (\(p = 0.0083\)) |
| **Paid Conversion Rate** | **3.19%** | **7.04%** | **+3.85%** | **+120.9%** | **Yes (\(p = 0.0011\))** |
| **Average Revenue Per User (ARPU)** | $51.97 | $54.25 | +$2.28 | +4.38% | No (\(p = 0.9107\)) |
| **Average Revenue Per Converted User (ARPPU)** | $1,630.10 | $770.41 | -$859.69 | -52.74% | Yes (\(p = 0.0068\)) |
| **Refund Rate** | 0.00% | 0.42% | +0.42% | N/A | No (\(p = 0.1102\)) |
| **Support Ticket Rate (User-level)** | 14.78% | 24.79% | +10.01% | +67.70% | **Yes (\(p < 0.0001\))** |
| **Average Engagement Score** | 57.02 | 62.94 | +5.91 | +10.37% | Yes (\(p < 0.001\)) |
| **Average Days to Convert** | 8.86 | 6.40 | -2.46 | -27.81% | Yes (\(p = 0.0083\)) |

---

## 5. Statistical Hypothesis Interpretation

*   **Z-Test Result**: A Z-test comparing the conversion proportions shows a Z-score of **3.264** and a two-tailed p-value of **0.0011**.
*   **Interpretation**: Because \(p = 0.0011 < 0.05\), we reject the null hypothesis. The lift in conversion from 3.19% to 7.04% is highly statistically significant. This represents robust, conclusive evidence that the Treatment campaign drives a higher conversion volume.
*   **Supportive Metrics**: Onboarding completion (\(p = 0.0083\)), trial starts (\(p = 0.045\)), and days to convert (\(p = 0.0083\)) are also statistically significant, indicating that the campaign creates positive behavioral momentum throughout the conversion funnel.

---

## 6. Guardrail Analysis & Risk Evaluation

We must evaluate the guardrail metrics before making a final rollout decision:

1.  **Support Ticket Rate (Critical Risk)**:
    The user-level support ticket rate grew significantly from **14.78% in Control to 24.79% in Treatment** (Z-statistic = 4.69, \(p < 0.0001\)). This represents a severe operational risk. The onboarding campaign is driving conversion, but it is also generating a massive volume of customer queries. This indicates user confusion, technical friction, or lack of clarity in the new flow.
2.  **Refund Rate (Minor Risk)**:
    The refund rate rose from **0.0% to 0.42%** (3 refund requests in Treatment). While this increase is not statistically significant (\(p = 0.11\)), it requires ongoing monitoring to ensure it does not escalate.
3.  **Monetization Quality & ARPPU Drop (Moderate Risk)**:
    ARPPU dropped by **-52.74%** (from $1,630.10 to $770.41). The campaign is highly effective at converting "Free" (+204% conversion lift) and "Premium" (+127% conversion lift) plan users. However, "Basic" plan revenue dropped by **-62.75%** (ARPU fell from $98.69 to $36.76). This indicates that the Treatment campaign converted lower-spending tiers but failed to maintain high-ticket conversions or upsell basic users. 

---

## 7. Segment-Level Analysis

An analysis of user segments shows uneven performance:
*   **Traffic Source (Social Decline)**:
    The "Social" traffic segment performed worse under the Treatment campaign. The conversion rate dropped from **7.75% in Control to 6.06% in Treatment** (-21.82% lift), and ARPU plummeted by **-62.12%** (from $137.14 to $51.94). Social media traffic appears to react negatively to the new onboarding flow.
*   **Device Type (Desktop Revenue Drop)**:
    Desktop conversion increased by +46% (from 4.5% to 6.6%), but Desktop ARPU decreased by **-51.56%** (from $84.94 to $41.15). Mobile and Tablet traffic, conversely, showed significant positive lifts in both conversion rate and ARPU (Tablet ARPU increased from $7.44 to $73.33).

---

## 8. Decision Recommendation: Segmented Rollout & Optimize

### Recommendation: **Launch Only for Selected Segments & Optimize**

We recommend a **segmented launch** rather than a full rollout to 100% of traffic.

1.  **Segmented Rollout Strategy**:
    *   **LAUNCH** the Treatment onboarding campaign for **Mobile and Tablet** traffic, and for **Organic, Paid Search, Email, and Referral** traffic sources. These segments showed strong conversion lifts and positive or stable revenue impacts.
    *   **HOLD BACK (Do Not Launch)** the campaign for **Social** traffic. Keep Social traffic on the Control onboarding experience to protect conversion and revenue.
2.  **Usability and Support Ticket Mitigation**:
    *   Investigate the causes behind the 67% increase in support ticket rates. Run qualitative usability testing on the Treatment flow to identify and fix friction points (e.g., confusing copy, setup errors, or technical bugs).
3.  **Revenue Maximization on Desktop**:
    *   Redesign the pricing and plan upsell messaging in the Treatment onboarding flow, specifically targeted at Desktop and Basic plan users, to combat the ARPPU dilution.

### Next Steps:
1.  Configure the A/B testing router to exclude Social media traffic from the Treatment group.
2.  Deploy the Treatment campaign to 100% of Mobile, Tablet, and non-Social traffic.
3.  Direct the UX Research team to review support tickets from the Treatment group and run a 2-week sprint to resolve common user onboarding friction points.
