# CareBridge Health Data Notes & Methodology

## Project Context

CareBridge Health uses multiple marketing campaign categories and needs a consistent way to evaluate how each category contributes to awareness, engagement, signups, and post-signup quality.

This project evaluates campaign performance across the full marketing funnel:

**Reach → Engagement → Acquisition → Post-signup Quality → Campaign Instances to Review**

The goal is to support marketing budget decisions, recurring performance monitoring, and campaign-level diagnostic review.

---

## Dataset Profile

- **Dataset scope:** Health insurance marketing campaign, customer signup, and claims data
- **Primary analytical domains:** campaign performance, attributed signups, acquisition efficiency, downstream claim activity, and campaign-instance diagnostics
- **Source workbook:** `CareBridge Health Data.xlsx`

---

## Dataset Overview

The project uses three connected datasets:

| Dataset | Rows | Grain | Main Purpose |
|---|---:|---|---|
| Campaigns | 57 | Campaign instance level | Evaluate marketing spend, impressions, clicks, campaign category, campaign type, and attributed signups |
| Customers | 16,338 | Customer/signup level | Evaluate attributed customer signups and related customer attributes |
| Claims | 49,998 | Claim level | Evaluate downstream claim activity after signup |

The analysis is organized around the primary campaign hierarchy:

**Campaign Category → Campaign Type → Campaign ID**

Campaign ID is treated as a campaign instance identifier, not as a time sequence.

---

## Dataset Time Scope

The customer signup and claim records support analysis across the available historical dataset period.

Campaign-level start and end dates are not available. Because of this, campaign IDs should not be interpreted as chronological order, campaign recency, or campaign flight timing.

---

## Core Analysis Scope

The dashboard and presentation use four main analysis areas:

### 1. Reach

Reach metrics evaluate how much exposure campaigns generated and how much that exposure cost.

Reach includes all campaign records, including campaigns that did not generate attributed signups.

Key metrics:
- Impressions
- Spend
- CPM
- Campaign instances
- Impression share
- Spend share

### 2. Engagement

Engagement metrics evaluate whether campaigns generated measurable audience interaction.

CTR and CPC use only campaign records with available click data. Missing click values are treated as unknown, not as zero.

Key metrics:
- Clicks
- CTR
- CPC
- Campaigns with missing clicks
- Campaigns with zero clicks

### 3. Acquisition

Acquisition metrics evaluate whether campaigns converted exposure into attributed signups.

Campaigns with no attributed signups remain visible in the analysis because they are important for monitoring cost efficiency and identifying non-converting campaign instances.

Key metrics:
- Attributed signups
- Signup rate
- Cost / signup
- Campaigns with signups
- Campaigns with no attributed signups

### 4. Post-signup Quality

Post-signup quality metrics evaluate claim activity associated with acquired members after signup.

These metrics use valid attributed customers and post-signup claims only.

Key metrics:
- Post-signup claim count
- Post-signup claim amount
- Average claim amount
- Claim $ / signup
- Claims / signup

---

## Data Notes & Methodology

### Campaign-Level Metrics

Campaign spend, impressions, clicks, and attributed signups are campaign-level measures.

Spend should not be interpreted as plan-level, state-level, or customer-level spend unless the data model explicitly supports that allocation.

### Valid Attribution Logic

Acquisition and quality metrics depend on campaign attribution.

A signup is considered attributed when it is linked to a campaign category, campaign type, or campaign ID in the cleaned data model.

### Post-signup Claim Logic

Post-signup quality metrics use claims linked to attributed customers after signup.

Claims before signup are excluded from post-signup quality calculations because they do not represent downstream activity after acquisition.

### Click Data Logic

Missing click data is not the same as zero clicks.

- Missing clicks mean engagement data is unavailable.
- Zero clicks mean click activity was recorded as zero.

CTR and CPC calculations exclude records where click data is missing.

### Campaign ID Interpretation

Campaign IDs are identifiers only.

Because campaign start/end dates are unavailable, Campaign ID should not be used to infer:
- campaign sequence,
- campaign recency,
- campaign duration,
- campaign flight timing.

---

## Key Metric Definitions

| Metric | Definition |
|---|---|
| Impressions | Number of times campaigns were shown |
| Spend | Campaign cost |
| CPM | Spend / Impressions × 1,000 |
| Clicks | Number of recorded campaign clicks |
| CTR | Clicks / Impressions |
| CPC | Spend / Clicks |
| Attributed Signups | Signups linked to a campaign category or campaign instance |
| Signup Rate | Attributed Signups / Impressions |
| Cost / Signup | Spend / Attributed Signups |
| Post-signup Claim Count | Number of valid post-signup claims linked to attributed customers |
| Post-signup Claim Amount | Total claim amount from valid post-signup claims |
| Average Claim Amount | Post-signup Claim Amount / Post-signup Claim Count |
| Claim $ / Signup | Post-signup Claim Amount / Attributed Signups |
| Claims / Signup | Post-signup Claim Count / Attributed Signups |

---

## Portfolio-Level Baseline Metrics

| Metric | Value |
|---|---:|
| Campaign instances | 57 |
| Impressions | 9.08M |
| Spend | $60.2K |
| CPM | $6.63 |
| Clicks | 852K |
| CTR | 10.69% |
| CPC | $0.07 |
| Attributed signups | 16.3K |
| Cost / signup | $3.70 |
| Post-signup claims | 49.8K |
| Post-signup claim amount | $13.3M |
| Average claim amount | $267.45 |
| Claim $ / signup | $817.78 |
| Claims / signup | 3.06 |

Portfolio-level metrics show strong engagement and low average acquisition cost, but performance varies meaningfully by campaign category.

---

## Key Findings Supported by the Data

### Health For All is the strongest efficiency performer

Health For All stands out by combining strong engagement, the highest signup rate, and low acquisition cost.

Key signals:
- CTR: 25.48%
- Signup Rate: 2.08%
- Cost / Signup: $1.23

This category shows the clearest pattern of efficient campaign performance and can be used as a benchmark when evaluating other campaign categories.

### Acquisition is concentrated in a few categories

A small group of campaign categories accounts for much of the attributed signup volume.

Key signup contributors:
- #HealthyLiving: 3,652 signups
- Health For All: 3,293 signups
- #CoverageMatters: 3,027 signups
- Compare Health Coverage: 2,820 signups

These categories represent the core acquisition engine and should be monitored closely for changes in conversion efficiency and downstream quality.

### Several categories need cost-efficiency review

Some categories show high cost per signup when all campaign spend is included.

High cost / signup categories:
- Golden Years Security: $176.73
- Benefit Updates: $47.81
- Summer Wellness Tips: $43.47

These categories should be reviewed before additional budget is allocated, especially if they do not show offsetting value in engagement or post-signup quality.

### Compare Health Coverage shows elevated downstream claim exposure

Compare Health Coverage contributes meaningful signup volume, but also has the highest claim amount per signup among campaign categories.

Key signals:
- Signups: 2,820
- Claim $ / Signup: approximately $1,382
- Claims / Signup: 3.37

This finding shows why signup volume should be evaluated alongside downstream quality.

---

## Data Quality Issue Log

| Issue | Description | Analysis Treatment | Business Impact |
|---|---|---|---|
| Missing click data | Some campaign instances have missing click values | Excluded from CTR and CPC calculations | Engagement cannot be evaluated reliably for these records |
| Zero clicks with attributed signups | Some campaign records show zero clicks but still have attributed signups | Flagged for campaign-instance review | May indicate tracking or attribution logic issues |
| No attributed signups | Some campaign instances have spend and impressions but no attributed signups | Kept visible in acquisition and diagnostics views | Important for identifying non-converting campaign spend |
| High cost / signup | Some categories and campaign instances have elevated acquisition cost | Flagged for cost-efficiency review | Should be reviewed before scaling budget |
| High claim $ / signup | Some categories and campaign instances show elevated downstream claim amount per signup | Flagged for post-signup quality review | Signup volume may overstate campaign value if claim exposure is high |
| Campaign dates unavailable | Campaign start/end dates are not included | Campaign IDs are treated as identifiers only | Prevents campaign flight, duration, or recency analysis |
| Spend is campaign-level | Spend is available at campaign level, not customer level | Avoided customer-level spend allocation | Prevents unsupported plan-, state-, or customer-level cost conclusions |

---

## Campaign-Instance Diagnostics

Campaign-instance diagnostics are used to identify specific records that need follow-up before performance decisions are made.

Review categories include:
- Missing click data
- Zero clicks with attributed signups
- No attributed signups despite campaign exposure or spend
- High cost / signup
- High claim $ / signup

These records should be treated as review candidates, not automatic performance failures.

The next step for flagged campaign instances is to validate:
- tracking completeness,
- attribution logic,
- campaign context,
- spend accuracy,
- downstream claim patterns.

---

## Dashboard Interpretation Notes

The Tableau dashboard is designed as a recurring marketing operations monitoring tool.

Recommended review flow:

**Reach → Engagement → Acquisition → Post-signup Quality → Campaign Instances to Review**

Use the dashboard to:
- monitor campaign category performance,
- compare efficiency across campaign types,
- identify campaign instances requiring follow-up,
- validate tracking, attribution, cost, and downstream quality signals.

---

## Recommended Usage

This dataset and dashboard should be used to support regular campaign performance review.

Recommended actions:
1. Use Health For All as an efficiency benchmark.
2. Monitor core acquisition categories regularly.
3. Review high-cost categories before scaling budget.
4. Validate campaign-instance tracking and attribution issues.
5. Evaluate signup volume together with post-signup quality.
6. Use campaign diagnostics before making final budget or performance decisions.

---

## Limitations

The analysis has several important limitations:

- Campaign start and end dates are unavailable.
- Campaign IDs are not chronological.
- Missing clicks are not equivalent to zero clicks.
- Spend is campaign-level and should not be allocated to customers, plans, or states without additional assumptions.
- Claim metrics depend on valid attribution and post-signup claim logic.
- Portfolio-level averages can hide meaningful variation by campaign category and campaign instance.

---

## Summary

This dataset supports a full-funnel view of marketing campaign performance across reach, engagement, acquisition, and post-signup quality.

The main value of the analysis is not only identifying high-performing campaign categories, but also creating a repeatable framework for monitoring future campaign performance and reviewing campaign instances before making budget decisions.
