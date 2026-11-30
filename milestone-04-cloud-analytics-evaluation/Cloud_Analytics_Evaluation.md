# Milestone 4: Cloud Analytics Evaluation (Lab 5)

**Status:** Final, approved by the team on November 29, 2026. Owner: Evan Moynihan. Reviewer: Carter Wilson.
**Question:** Which cloud platform should host WOC's executive capital-ROI dashboard, and what will it cost?

## 1. What WOC needs

- A shared executive dashboard of ROI by location and asset type (Park City, Downtown SLC, Sandy; Skis, E-Bikes, Vans, Remodels), refreshed from a data source finance controls.
- Small user base: assumed **1 builder (finance analyst) and 8 executive/manager viewers** (our assumption; WOC has not given a headcount).
- Data volume is tiny (400 rows for 2025), so compute is not the constraint; **licensing, security, and who maintains it** are.
- Access control by role (executives see all locations; a store manager sees their own).

## 2. Options compared

| Option | What it is | List price used | Est. monthly cost (1 builder + 8 viewers) |
|---|---|---|---|
| A. Looker Studio (free) on Google Cloud / Sheets or BigQuery | Free self-service BI | $0 per user | $0 (data source costs aside) |
| B. Looker Studio Pro | Adds Google Cloud support and admin controls | $9 per user per project per month | about $81 |
| C. Microsoft Power BI Pro | Per-user sharing and collaboration | $14 per user per month, billed yearly | $126 |
| D. Tableau Cloud (Standard) | Our Lab 2 dashboard tool, hosted | Creator $75, Explorer $42, Viewer $15 per user per month, billed annually | about $195 (1 Creator + 8 Viewers) |
| E. Self-hosted on a Google Compute Engine VM (e2-medium) | We run an open-source BI tool ourselves | e2-medium list is roughly $0.034 to $0.054 per hour depending on region | roughly $25 to $39 per VM, plus staff time |

Prices are vendor list prices found on 2026-11-29 and will change; confirm before quoting a client. Tableau may impose minimum purchase quantities for some license types, which we have not verified. Option E excludes storage, backups, licensing of any BI software, and the labor to patch and secure it, which is why it is usually not cheapest in practice.

## 3. Evaluation criteria

Scored 1 (weak) to 5 (strong). Scores are team judgment and should be debated in review.

| Criterion | A. Looker Studio | B. Looker Studio Pro | C. Power BI Pro | D. Tableau Cloud | E. Self-hosted VM |
|---|---|---|---|---|---|
| Cost for 9 users | 5 | 4 | 4 | 3 | 3 |
| Fit with Lab 2 Tableau work (reuse) | 2 | 2 | 2 | 5 | 1 |
| Ease for a small finance team | 4 | 4 | 4 | 4 | 1 |
| Role-based access and audit | 2 | 4 | 4 | 4 | 3 |
| Support and reliability | 2 | 4 | 4 | 4 | 1 |
| Data privacy / control | 3 | 4 | 4 | 4 | 4 |
| **Total (max 30)** | **18** | **22** | **22** | **24** | **13** |

## 4. Recommendation

**Phase 1 (pilot, first 30 to 60 days): Looker Studio (free) or the existing Tableau workbook shared with a small group**, to prove executives will use the view at near-zero cost.
**Phase 2 (production): Tableau Cloud**, because the team's dashboard is already built in Tableau, it has role-based permissions and auditability, and at about $195 per month for 9 users the cost is small relative to the $11.0M of capital being tracked. If WOC is a Microsoft 365 shop, Power BI Pro at about $126 per month is the credible alternative and should be priced against Tableau in the proposal.

We do **not** recommend self-hosting: the dataset is small, and the staff time to secure and maintain a VM outweighs any license savings.

## 5. Security and governance notes (feeds Milestone 6)

- Use single sign-on and role-based access; restrict store managers to their location.
- Keep the source data in a controlled system (Google Sheets/BigQuery or a finance database), not emailed spreadsheets.
- Log who views and exports the dashboard.
- Confirm WOC data-residency and retention requirements before choosing a region.

## 6. Open items

- Confirm WOC's real user count and whether it already licenses Microsoft 365 or Google Workspace.
- Re-check each vendor price page and record the date.
- Owner: replace the 1-5 scores with the team's agreed values and add a sentence of justification per column.

## Sources (list prices, retrieved 2026-11-29)

- Microsoft Power BI pricing: https://www.microsoft.com/power-platform/products/power-bi/pricing
- Tableau Cloud pricing: https://www.tableau.com/pricing/cloud
- Looker Studio pricing: https://cloud.google.com/data-studio
- Compute Engine e2-medium price range (third-party summary): https://gcloud-compute.com/e2-medium.html
