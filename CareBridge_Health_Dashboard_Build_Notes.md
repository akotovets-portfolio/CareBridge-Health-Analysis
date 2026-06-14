# CareBridge Health Dashboard Build Notes

## Purpose

This document summarizes the final Tableau dashboard structure, analytical workflow, metric logic, filters, and interpretation rules for the CareBridge Health marketing campaign analysis.

It is intended to document the final dashboard design and analytical logic, not the step-by-step Tableau construction process.

---

## Final Dashboard Structure

The Tableau workbook is organized as a four-tab monitoring application:

| Dashboard Tab | Purpose |
|---|---|
| `01 - Marketing Operations` | Main operating dashboard for full-funnel campaign monitoring |
| `02 - Key Findings` | Executive summary of the main business findings |
| `03 - Campaign Diagnostics` | Campaign-instance detail view for tracking, attribution, cost, and quality review |
| `04 - Data Notes & Methodology` | Metric definitions, data scope, and interpretation caveats |

The dashboard is designed to support recurring campaign performance review rather than a one-time static report.

---

## Core Dashboard Workflow

The dashboard follows the campaign performance funnel:

**Reach → Engagement → Acquisition → Post-signup Quality → Campaign Instances to Review**

This workflow helps users move from high-level campaign category performance to specific campaign instances that may require follow-up.

Recommended user flow:

1. Start with overall campaign performance in `01 - Marketing Operations`.
2. Review category-level patterns across reach, engagement, acquisition, and post-signup quality.
3. Use `02 - Key Findings` to summarize the main business takeaways.
4. Use `03 - Campaign Diagnostics` to investigate specific campaign instances.
5. Refer to `04 - Data Notes & Methodology` to confirm metric definitions, scope rules, and caveats.

---

## Dashboard Design Principles

The final dashboard was designed around the following principles:

- Use a clear full-funnel structure rather than disconnected KPI views.
- Keep campaign categories as the main comparison level.
- Use campaign type and campaign ID for deeper review.
- Separate performance issues from data-quality or tracking issues.
- Keep no-signup campaigns visible where they are important for monitoring.
- Avoid plan-, state-, or customer-level cost conclusions because spend is campaign-level.
- Treat Campaign ID as an identifier, not as a time sequence.

---

## Data Model Summary

The dashboard uses three connected datasets:

| Dataset | Grain | Dashboard Role |
|---|---|---|
| Campaigns | Campaign instance level | Spend, impressions, clicks, campaign category, campaign type, attributed signups |
| Customers | Customer/signup level | Signup records, campaign attribution, customer attributes |
| Claims | Claim level | Downstream claim count and claim amount after signup |

Primary drill path:

**Campaign Category → Campaign Type → Campaign ID**

Campaign ID is treated as a campaign instance identifier.

---

## Main Dashboard: `01 - Marketing Operations`

The main dashboard is structured as a scrollable operations view with these sections:

1. Header and dashboard filters
2. KPI baseline row
3. Reach monitoring
4. Engagement monitoring
5. Acquisition monitoring
6. Post-signup quality monitoring
7. Campaign instances to review
8. Footer caveat / interpretation note

### Main KPI Baseline

| KPI | Value |
|---|---:|
| Impressions | 9.08M |
| Spend | $60.2K |
| CPM | $6.63 |
| CTR | 10.69% |
| CPC | $0.07 |
| Attributed Signups | 16,289 |
| Cost / Signup | $3.70 |
| Claim $ / Signup | $817.78 |

These values provide the portfolio-level baseline for campaign category review.

---

## Dashboard Filters

The main dashboard uses campaign-level filters:

| Filter | Purpose |
|---|---|
| Campaign Category | Compare and isolate campaign category performance |
| Campaign Type | Drill into campaign type within selected categories |

Plan, state, and customer-level filters are not used as global dashboard filters because campaign spend, impressions, and clicks are measured at the campaign level.

The diagnostics dashboard also includes an issue selector for campaign-instance review.

---

## Metric Logic by Funnel Stage

### Reach

Reach evaluates how much exposure campaigns generated and how much that exposure cost.

Scope:
- Includes all campaign records.
- Campaigns without attributed signups remain visible.

Key metrics:
- Impressions
- Spend
- CPM
- Impression share
- Spend share
- Campaign instances

Core formulas:

```text
CPM = Spend / Impressions × 1,000
Impression Share = Campaign Category Impressions / Total Impressions
Spend Share = Campaign Category Spend / Total Spend
```

Interpretation:
- Reach is used to understand exposure scale and cost efficiency.
- High spend share with lower impression share may indicate higher media cost or lower reach efficiency.

---

### Engagement

Engagement evaluates whether campaigns generated measurable audience interaction.

Scope:
- CTR and CPC use records with available click data.
- Missing click values are treated as unknown, not as zero.

Key metrics:
- Clicks
- CTR
- CPC
- Campaigns with missing clicks
- Campaigns with zero clicks

Core formulas:

```text
CTR = Clicks / Impressions
CPC = Spend / Clicks
```

Interpretation:
- Strong CTR indicates better audience interaction.
- Missing click data should be reviewed before drawing engagement conclusions.
- Zero clicks with attributed signups may indicate a tracking or attribution issue.

---

### Acquisition

Acquisition evaluates whether campaigns converted exposure into attributed signups.

Scope:
- Uses campaign-level attributed signups.
- Campaigns with no attributed signups remain visible for monitoring.

Key metrics:
- Attributed signups
- Signup rate
- Cost / signup
- Campaigns with signups
- Campaigns with no attributed signups

Core formulas:

```text
Signup Rate = Attributed Signups / Impressions
Cost / Signup = Spend / Attributed Signups
```

Interpretation:
- Signup volume shows scale.
- Signup rate and cost / signup show efficiency.
- Campaigns with spend but no attributed signups should be reviewed before budget decisions.

---

### Post-signup Quality

Post-signup quality evaluates downstream claim activity associated with acquired members.

Scope:
- Uses valid attributed customers.
- Uses post-signup claims only.
- Claims before signup are excluded from quality calculations.

Key metrics:
- Post-signup claim count
- Post-signup claim amount
- Average claim amount
- Claim $ / signup
- Claims / signup

Core formulas:

```text
Average Claim Amount = Post-signup Claim Amount / Post-signup Claim Count
Claim $ / Signup = Post-signup Claim Amount / Attributed Signups
Claims / Signup = Post-signup Claim Count / Attributed Signups
```

Interpretation:
- Signup volume should be evaluated alongside downstream claim activity.
- High claim $ / signup may indicate higher post-signup exposure and should be reviewed with business context.

---

## Key Findings Dashboard: `02 - Key Findings`

The findings dashboard summarizes the main business takeaways:

1. **Health For All is the strongest efficiency performer**
   - Strong engagement
   - Highest signup rate
   - Low cost / signup

2. **Acquisition is concentrated in a few categories**
   - #HealthyLiving
   - Health For All
   - #CoverageMatters
   - Compare Health Coverage

3. **Several categories need cost-efficiency review**
   - Golden Years Security
   - Benefit Updates
   - Summer Wellness Tips

4. **Compare Health Coverage has elevated claim exposure**
   - Meaningful signup volume
   - Highest claim $ / signup
   - Important downstream quality consideration

This dashboard is designed for quick executive review before deeper diagnostics.

---

## Campaign Diagnostics Dashboard: `03 - Campaign Diagnostics`

The diagnostics dashboard provides campaign-instance detail for follow-up analysis.

It helps answer:

- Which campaign instances need tracking review?
- Which records have missing click data?
- Which records show zero clicks with attributed signups?
- Which campaign instances have no attributed signups despite spend or impressions?
- Which campaign instances show high cost / signup or high claim $ / signup?

### Review Categories

| Review Type | Meaning |
|---|---|
| Missing click data | Engagement cannot be evaluated reliably |
| Zero clicks with signups | Possible tracking or attribution issue |
| No attributed signups | Campaign spend or exposure did not convert into attributed signup volume |
| High cost / signup | Campaign may need cost-efficiency review |
| High claim $ / signup | Campaign may need downstream quality review |

Important example:

```text
CAM033 — zero clicks with 266 attributed signups
```

This type of record should be treated as a review candidate, not an automatic performance failure.

---

## Diagnostics Filter Logic

The diagnostics dashboard uses a clean issue selector rather than relying only on raw issue values.

Visible controls:
- Campaign Category
- Campaign Type
- Issue selector

The issue selector is used to focus the diagnostics table on selected review categories while excluding non-actionable values such as nulls or no-issue records.

---

## Why Campaign-Level Diagnostics Are Included

Category-level findings are useful for business direction, but they can hide individual campaign-instance issues.

Campaign-level diagnostics are included because they help separate:

- true performance issues,
- tracking gaps,
- attribution inconsistencies,
- spend-efficiency concerns,
- downstream quality concerns.

This prevents users from making budget decisions based only on aggregated category metrics.

---

## Data Notes Dashboard: `04 - Data Notes & Methodology`

This dashboard explains how to interpret the workbook.

It includes:

- dataset structure,
- funnel metric scope,
- metric definitions,
- data quality caveats,
- recommended dashboard usage.

The data notes page supports transparency and helps prevent misinterpretation of campaign performance metrics.

---

## Main Interpretation Rules

Use the following rules when interpreting dashboard results:

1. Portfolio-level averages are useful as a baseline, but they can hide meaningful variation by campaign category and campaign instance.
2. Missing clicks are not the same as zero clicks.
3. Campaign IDs are identifiers, not time order.
4. Campaign spend is campaign-level and should not be interpreted as customer-level spend.
5. Signup volume should be evaluated together with efficiency and downstream quality.
6. Campaign instances flagged for review are not automatic failures.
7. Tracking and attribution issues should be validated before final performance decisions.

---

## Dashboard Caveats

Important caveats:

- Campaign start and end dates are unavailable.
- Campaign IDs should not be interpreted as campaign sequence or recency.
- CTR and CPC calculations depend on available click data.
- Campaign spend is not allocated to plan, state, or customer-level records.
- Acquisition and quality metrics depend on valid campaign attribution.
- Post-signup quality metrics use post-signup claims only.
- No-signup campaigns are retained in monitoring views where they are relevant to spend or exposure review.

---

## Summary

The final dashboard is a marketing operations monitoring tool for evaluating campaign performance across the full funnel.

It combines high-level category performance, executive findings, campaign-instance diagnostics, and methodology notes so users can move from business questions to specific review actions.
