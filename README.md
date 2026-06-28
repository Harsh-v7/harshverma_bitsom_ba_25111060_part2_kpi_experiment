# Part 2: KPI Framework, Business Experiment Analysis & Decision Recommendation
**Student:** Harsh Verma | **ID:** bitsom_ba_25111060 | **Module:** 6
 
---
## Business Context
A subscription-based digital product company conducted an A/B test on its onboarding campaign to evaluate the impact of a redesigned user experience.
- **Control:** Existing onboarding flow
- **Treatment:** Newly designed onboarding campaign
- **Objective:** Decide whether the new campaign should be rolled out to the entire user base
## Tools Used
Python (pandas, scipy, openpyxl, matplotlib), Excel, Claude AI
 
## Dataset
- **File:** campaign_experiment_data.xlsx | **Rows:** 1408 | **Columns:** 16
- Key fields: user_id, experiment_group, visited_landing_page, started_trial, completed_onboarding, converted_to_paid, revenue_30d, refund_requested, support_tickets_30d, engagement_score, days_to_convert
## Data Quality Checks
- No duplicate user IDs were found
- `days_to_convert` contains NaN values for users who did not convert (expected behavior)
- Group sizes are well balanced: Control = 693, Treatment = 715
- Revenue values were clipped at the 99th percentile to control for outliers in the analysis
## North Star Metric
**Paid Conversion Rate** — chosen because it most directly links campaign performance to revenue outcomes.
 
## KPI Tree Summary
- Core drivers: Funnel Engagement, Onboarding Quality, Revenue Quality
- Guardrail metrics: Refund Rate, Support Ticket Rate, Days to Convert
- Refer to `outputs/kpi_tree.png` for the full diagram
## Hypothesis Test Summary
- **Test Used:** One-tailed two-proportion Z-test (α = 0.05)
- **Metric Evaluated:** Paid Conversion Rate
- **Control:** 0.0317 | **Treatment:** 0.0699 | **Lift:** +120.28%
- **Z-statistic:** 3.2519 | **P-value:** 0.0006
- **Conclusion:** Null hypothesis rejected — the improvement is statistically significant
## Guardrail Metrics
| Metric | Control | Treatment | Risk |
|--------|---------|-----------|------|
| Refund Rate | 0.000 | 0.004 | ⚠ Monitor |
| Support Tickets | 0.219 | 0.372 | ⚠ Monitor |
| Engagement Score | 57.03 | 62.93 | ✅ Improved |
 
## Final Recommendation
**LAUNCH** — The treatment delivers a meaningful and statistically significant lift in conversion, while guardrail metrics remain within acceptable limits.
 
## Assumptions & Limitations
- A 30-day revenue window may not fully capture long-term customer lifetime value
- Potential novelty effects were not accounted for
- Significance was not separately verified at the segment level
## Screenshots
- `screenshots/summary_metrics.png` — Control vs Treatment metrics comparison table
- `screenshots/hypothesis_test_output.png` — Output of the Z-test
- `screenshots/kpi_tree_preview.png` — KPI tree diagram preview
