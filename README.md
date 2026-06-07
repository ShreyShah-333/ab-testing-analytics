# A/B Testing Analytics — Landing Page Experiment

## Overview
End-to-end statistical analysis of a real A/B test with 290,000+ users testing whether a new landing page improves conversion rates.

## Key Finding
**Do not launch the new page.** The new page shows no statistically significant improvement over the old page (p=0.19, well above the 0.05 threshold). Launching it would risk losing ~1,600 conversions per month.

## Results Summary
| Metric | Control (A) | Treatment (B) |
|--------|-------------|---------------|
| Users | 145,274 | 145,311 |
| Conversions | ~17,489 | ~17,264 |
| Conversion Rate | 12.04% | 11.88% |
| Difference | — | -0.16% |
| P-value | — | 0.19 (not significant) |
| Verdict | ✅ Keep | ❌ Do not launch |

## Statistical Tests Run
- Z-test for proportions (p=0.19)
- Chi-square test (p=0.19)
- 95% Confidence Interval: [-0.39%, +0.08%]
- Effect size: 0.0049 (very small)
- Power analysis: 663,576 users required per group (underpowered)

## What This Means For Business
Without testing: company launches new page → risks losing money
With testing: company keeps old page → saves ~$80,000/month (at $50 avg order)

This is exactly what A/B testing is for — making data-driven decisions instead of gut feel.

## Files
| File | Description |
|------|-------------|
| ab_testing_analysis.ipynb | Full statistical analysis notebook |
| ab_dashboard.png | Visual results dashboard |
| ab_data.csv | Raw experiment data (290K users) |

## Tech Stack
Python · pandas · scipy · statsmodels · matplotlib · seaborn

## Key Concepts Demonstrated
- Hypothesis testing (H0 vs H1)
- Z-test and Chi-square test for proportions
- P-value interpretation
- Confidence intervals
- Statistical power and sample size calculation
- Effect size measurement
- Business impact quantification

## Dataset
Real A/B test data from Kaggle — 290,000+ users, 2017
Control group saw old landing page, treatment group saw new landing page
Metric: Binary conversion (1=converted, 0=did not convert)
