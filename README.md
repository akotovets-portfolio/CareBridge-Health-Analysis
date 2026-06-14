# CareBridge Health Marketing Campaign Performance

<p align="center">
  <a href="./CareBridge_Executive_Presentation.pdf">
    <img src="https://img.shields.io/badge/View_Presentation-PowerPoint-B7472A?style=for-the-badge&logo=microsoftpowerpoint&logoColor=white" alt="View Presentation">
  </a>
  <a href="https://public.tableau.com/views/CareBridge_Health_Marketing_Operations_Workbook_PUBLIC/01-MarketingOperations?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link">
    <img src="https://img.shields.io/badge/View_Tableau_Dashboard-Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white" alt="View Tableau Dashboard">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Complete-4FFFB0?style=flat-square" alt="Status">
  <img src="https://img.shields.io/badge/Tools-Tableau%20|%20Excel%20|%20PowerPoint%20|%20Markdown-6B8CFF?style=flat-square" alt="Tools">
  <img src="https://img.shields.io/badge/Data-Health%20Insurance%20Marketing-FFD166?style=flat-square" alt="Data Scope">
  <img src="https://img.shields.io/badge/Records-57%20Campaigns%20|%2016K%20Customers%20|%2050K%20Claims-9BA3BF?style=flat-square" alt="Records">
</p>

## Project Overview

CareBridge Health is a medical insurance company serving customers across the United States. In 2019, the company launched a new set of marketing campaign categories focused on wellness, plan affordability, coverage education, and preventative care.

This project analyzes health insurance marketing campaign, customer signup, and claims data to evaluate how campaign categories contribute to awareness, engagement, attributed signups, acquisition efficiency, and post-signup quality.

## Business Questions

The project focuses on the following business questions:

- Which campaign categories generate the strongest reach and engagement?
- Which categories convert campaign exposure into attributed signups most efficiently?
- Which categories have elevated acquisition costs and may require budget review?
- Which campaigns are associated with higher downstream claim activity?
- Which campaign instances need tracking, attribution, or performance review?
- How can marketing performance be monitored consistently across the full funnel?

## Analysis Framework

Campaign performance is evaluated across the following funnel:

**Reach → Engagement → Acquisition → Post-signup Quality → Campaign Instances to Review**

| Funnel Stage         | Main Question                                                                   | Example Metrics                                                          |
| -------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Reach                | Are campaigns generating enough exposure at a reasonable cost?                  | Impressions, Spend, CPM                                                  |
| Engagement           | Are campaigns generating clicks efficiently?                                    | Clicks, CTR, CPC                                                         |
| Acquisition          | Are campaigns converting exposure into attributed signups?                      | Signups, Signup Rate, Cost / Signup                                      |
| Post-signup Quality  | Are acquired members associated with higher or lower downstream claim activity? | Claim $ / Signup, Claims / Signup                                        |
| Campaign Diagnostics | Which campaign instances require follow-up?                                     | Missing clicks, zero clicks with signups, high cost, high claim exposure |

## Key Highlights

While overall portfolio metrics indicate strong engagement and relatively efficient customer acquisition, performance varies significantly across campaign categories.

The findings highlight which campaign categories drive the strongest signup outcomes, which categories may require cost-efficiency review, and where elevated downstream claim activity warrants additional investigation. The analysis also identifies campaign instances with potential tracking, attribution, or performance issues that should be reviewed by marketing operations teams.

For a complete summary of findings, recommendations, and supporting visuals, please refer to the [**Executive Presentation**](./CareBridge_Executive_Presentation.pdf).

## Project Outputs

### Main Outputs

- [**Executive Presentation**](./CareBridge_Executive_Presentation.pdf) — campaign findings, business insights, and recommendations.
- [**Tableau Marketing Operations Dashboard**](https://public.tableau.com/views/CareBridge_Health_Marketing_Operations_Workbook_PUBLIC/01-MarketingOperations?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link) — interactive dashboard supporting both this analysis and ongoing campaign performance monitoring.

### Supporting Documentation

- [**Dataset Notes & Methodology**](./CareBridge_Health_Data_Notes_Methodology.md) — dataset structure, metric definitions, methodology, caveats, and issue log.
- [**Dashboard Build Notes**](./CareBridge_Health_Dashboard_Build_Notes.md) — dashboard structure, metric logic, filters, and interpretation workflow.

## Recommended Review Flow

Use the project materials in this order:

1. Review the executive presentation for the main findings and recommendations.
2. Open the Tableau dashboard to explore funnel performance and campaign diagnostics.
3. Use the dataset notes and methodology file to confirm metric definitions and caveats.
4. Use the dashboard build notes to understand the final Tableau structure and interpretation workflow.

## Tools Used

- **Tableau** — dashboard design, campaign monitoring workflow, and visual analysis
- **Excel** — source-data review, data preparation, and validation support
- **PowerPoint** — executive presentation and business storytelling
- **Markdown** — project documentation and repository structure
- **Calculated Fields / Data Modeling Logic** — metric validation, funnel logic, and dashboard diagnostics