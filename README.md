# Driver Signup Funnel Analysis

An end-to-end funnel analysis of driver onboarding data, identifying key drop-off points and activation drivers to improve signup-to-first-trip conversion.

## Overview

| Metric | Value |
|--------|-------|
| Total driver signups | 54,681 |
| Drivers completing first trip | 6,137 |
| Signup-to-first-trip conversion rate | **11.22%** |
| Median time to first trip | 11 days |

## Tools & Technologies
- **Python**: Pandas, Matplotlib, Seaborn
- **Analysis**: Funnel analysis, segmentation by city and acquisition channel

## Key Findings

**Funnel drop-off**
- Only 60.16% of signups reach the background consent (BGC) stage
- The sharpest drop-off occurs between BGC and vehicle upload — only 24.02% of signups add a vehicle
- Drivers who complete vehicle upload convert at 44.71%; those who don't convert at only 0.64%

**Acquisition channel matters more than city**
- Referral outperforms all channels at every funnel stage (19.89% conversion)
- Organic converts at 9.01%, Paid at just 6.19%
- Channel differences are substantially larger than city-level differences

**City-level variation**
- Berton has the highest conversion rate (12.11%)
- Wrouver has the lowest (9.21%) with weaker BGC and vehicle upload rates throughout

## Recommendations
- **Simplify the vehicle upload step** — it is the single biggest bottleneck
- **Add nudges/reminders** after signup and after BGC completion to reduce drop-off
- **Shift acquisition budget toward referral** — highest quality channel by far
- **Investigate Paid channel drop-off** — poor BGC and vehicle upload rates suggest intent mismatch
- **Provide localized support in Wrouver** — weakest funnel performance across all stages

## Key Metrics Defined
- **Signup-to-First-Trip Conversion Rate** — primary metric; directly measures onboarding success
- **Vehicle Upload Rate** — monitors the key funnel bottleneck
- **Median Time to First Trip** — tracks activation speed among converted drivers

## Code
[Jupyter Notebook](https://github.com/3463810689-cloud/driver-signup-analysis/blob/main/Driver%20Signup%20Analysis.ipynb)
