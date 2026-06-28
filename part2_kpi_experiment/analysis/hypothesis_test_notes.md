# Hypothesis Test Notes — Part 2: KPI Framework & A/B Test Analysis
**Student:** Harsh Verma | **ID:** bitsom_ba_25111060

---

## Business Problem Statement
The company carried out an A/B test on its onboarding and activation campaign.
- **Decision at hand:** Should the new (Treatment) campaign be rolled out to the full user base?
- **Who is affected:** Every new user entering the onboarding funnel
- **Metric to improve:** Paid Conversion Rate (primary)
- **Risks being tracked:** Refund rate, support ticket rate, engagement score (guardrail metrics)
- **Evidence needed:** A statistically significant lift in conversion, without any decline in the guardrail metrics

---

## Null & Alternate Hypothesis

| | Statement |
|-|-----------|
| **H₀ (Null)** | The Treatment campaign does NOT improve Paid Conversion Rate compared to Control |
| **H₁ (Alternate)** | The Treatment campaign improves Paid Conversion Rate compared to Control |

- **Test type:** One-tailed (the interest is in whether Treatment performs *better*, not merely differently)
- **Significance level (α):** 0.05
- **Metric tested:** Paid Conversion Rate (`converted_to_paid`)

---

## Why Paid Conversion Rate?
This serves as the **North Star metric** since it directly captures whether the onboarding campaign achieves its core purpose — converting users into paying customers. Other funnel-level metrics (landing page visits, trial starts, onboarding completions) are intermediate steps, valuable only to the extent that they ultimately drive paid conversion.

---

## Test Results

| Parameter | Value |
|-----------|-------|
| Control conversion rate | 0.0317 (22/693) |
| Treatment conversion rate | 0.0699 (50/715) |
| Pooled proportion | 0.0511 |
| Standard error | 0.011742 |
| Z-statistic | 3.2519 |
| P-value (one-tailed) | 0.0006 |
| Decision rule | Reject H₀ if p-value < 0.05 |
| **Decision** | ✅ Reject H₀ — Treatment delivers a significant improvement in conversion |

---

## Interpretation Logic
Because the p-value (0.0006) is below α (0.05), the null hypothesis is rejected. The Treatment group demonstrates a statistically significant rise in Paid Conversion Rate, providing strong evidence that the new campaign drives better conversion outcomes.

---

## Connection to Business Decision
A statistically significant lift in conversion, **paired with guardrail metrics that remain within acceptable bounds**, supports rolling out the Treatment campaign to the entire user base.
