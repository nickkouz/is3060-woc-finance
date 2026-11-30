# Milestone 6: Implementation Roadmap

**Status:** Final, approved by the team on November 29, 2026. Owner: Nick Kouzmanoff (Project Lead). Reviewers: Carter Wilson (build), Evan Moynihan (governance).
**Goal:** Replace WOC's spreadsheet-based capital tracking with an integrated Financial Information System and dashboard that shows asset ROI by location, then add AI-assisted questions on top.
**Baseline from 2025 data:** 400 investments, $10,995,025 invested, -6.3% weighted ROI, 56.8% of investments with negative ROI.

Owners below are *proposed* roles; WOC must confirm names.

## Phase 1: First 30 days (foundation)

| Action | Owner | Success metric |
|---|---|---|
| Confirm the definition of Net_Profit and reconcile 2025 data to the ledger (Risk R2). | WOC finance lead | Reconciled dataset signed off; gap between Net_Profit and Revenue - Maintenance explained. |
| Name an executive sponsor and a dashboard owner. | WOC executive team | Two named people. |
| Stand up the pilot dashboard (the Milestone 1 Tableau view and Milestone 5 prototype) with single sign-on and role-based access. | Project lead / builder | 100% of pilot users sign in with SSO; access matches role list. |
| Confirm user count and licensing (Milestone 4). | WOC finance lead | Price quote for real headcount. |

## Phase 2: Days 60 to 90 (pilot and decisions)

| Action | Owner | Success metric |
|---|---|---|
| Run the dashboard in the monthly capital review alongside the old spreadsheets. | Finance analyst | Dashboard used in 2 consecutive monthly reviews; totals match the spreadsheet. |
| Act on the Milestone 2 recommendations for the highest-confidence cells: review Guided Tour Vans (negative at all three locations) and Downtown SLC Skis; evaluate expanding Park City Skis and Downtown SLC E-Bikes. | Executive sponsor | A written decision (expand, hold, fix, exit) for each of the 12 cells. |
| Pilot the AI assistant on read-only questions, with the oversight rules in `AI_Use_Case_and_Oversight.md`. | Builder / finance analyst | 100% of numeric claims match source on monthly spot-check; flagged answers resolved within 1 week. |
| Train managers (30 minutes each). | Project lead | Every manager trained; weekly active users tracked. |

## Phase 3: Months 6 to 12 (scale and improve)

| Action | Owner | Success metric |
|---|---|---|
| Retire the legacy spreadsheets on a set date. | Executive sponsor | Spreadsheets archived; dashboard is the single source of truth. |
| Add 2026 data and a multi-year trend view (Risk R8). | Finance analyst | Trend view live; no asset exited on one year of data alone. |
| Review capital performance against the 2025 baseline. | Executive sponsor | Share of investments with negative ROI and portfolio-weighted ROI both improve versus 56.8% and -6.3%; WOC sets the target. |
| Evaluate onboarding a new location or business line using the same data model. | Executive team | Location added with no new spreadsheet. |
| Decide production tooling (Tableau Cloud or alternative) and review annual license cost. | WOC finance lead | Decision recorded with cost vs. budget. |
| Quarterly access review and risk-register review. | Risk and Governance Lead | Review completed each quarter; open risks have owners. |

## Change management

- Executive sponsor communicates why: one view of ROI by location and asset instead of separate spreadsheets.
- Run old and new side by side during the pilot so managers trust the numbers.
- Collect feedback after each monthly review and log changes in the repo.

## Dependencies and assumptions

- WOC provides ledger access and confirms the data definitions.
- Pilot user count (about 9) is an assumption.
- Targets for improvement are WOC's to set; this roadmap does not promise a specific ROI uplift.
