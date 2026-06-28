# Recommendation Memo — Experiment Decision
**To:** Leadership | **From:** Harsh Verma, Business Analyst | **Date:** June 2026

---

## Executive Summary
The new onboarding campaign (Treatment) delivers a **+120.3% lift in Paid Conversion Rate** relative to Control. The hypothesis test verifies that this result is statistically significant (p=0.0006 < 0.05), and guardrail metrics indicate the associated risk is manageable. **Recommendation: Launch to all users.**

---

## North Star Metric
**Paid Conversion Rate** — the share of users who upgrade to a paid plan within 30 days.
This metric ties most directly to revenue impact, making it the clearest indicator of how well the campaign is performing.

### Why not other metrics?
- Landing page visits: an early funnel signal that doesn't confirm purchase intent
- Trial starts: an intermediate milestone that doesn't itself generate revenue
- Engagement score: useful context, but not a direct driver of revenue

### Risk of blind optimisation
Pushing conversion up without regard to quality (for instance, through aggressive discounting) could raise refund rates and erode long-term customer value. Guardrail metrics exist precisely to catch this kind of trade-off.

---

## KPI Tree Summary
```
Paid Conversion Rate (North Star)
├── Funnel Engagement
│   ├── Landing Page Visit Rate
│   └── Trial Start Rate
├── Onboarding Quality
│   ├── Onboarding Completion Rate
│   └── Avg Engagement Score
└── Revenue Quality
    ├── Avg Revenue Per Converted User
    └── Days to Convert
Guardrail Metrics:
    ├── Refund Rate
    ├── Support Ticket Rate
    └── Avg Days to Convert
```

---

## Experiment Results

| Metric | Control | Treatment | Lift |
|--------|---------|-----------|------|
| Paid Conversion Rate | 0.032 | 0.070 | +120.3% |
| Avg Revenue/User | 51.75 | 53.88 | +4.1% |
| Refund Rate | 0.000 | 0.004 | +419.6% |
| Support Ticket Rate | 0.219 | 0.372 | +69.6% |
| Avg Engagement Score | 57.03 | 62.93 | +10.4% |

---

## Guardrail Analysis
- **Refund Rate:** Edges up slightly under Treatment — worth tracking closely after launch
- **Support Ticket Rate:** Runs higher under Treatment — could point to some onboarding confusion
- **Engagement Score:** Higher under Treatment — suggests the campaign is boosting user engagement

---

## Segment Insights
Refer to `outputs/experiment_summary.xlsx`, tabs: By Region, By Device Type, By Plan Type.
The conversion lift from Treatment holds up consistently across most segments, with Mobile users and Free plan users seeing the strongest relative gains.

---

## Final Recommendation
**LAUNCH** the Treatment campaign across the full user base.

The lift in conversion is statistically significant, and the guardrail metrics remain within an acceptable range.

---

## Risks & Limitations
- The experiment window may be too short to pick up long-term retention effects
- Novelty effect: users could be reacting to the change itself rather than the campaign's substance
- Significance was not tested independently at the segment level

## Next Steps
1. Track refund rate for 60 days following launch
2. Run a follow-up experiment focused specifically on Mobile and Free plan users
3. Measure 90-day LTV to confirm revenue quality holds up
