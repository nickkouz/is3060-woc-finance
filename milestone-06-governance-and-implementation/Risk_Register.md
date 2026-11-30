# Milestone 6: Risk Register (Cybersecurity, Privacy, Governance)

**Status:** Final, approved by the team on November 29, 2026. Owner: Evan Moynihan (Risk and Governance Lead). Reviewer: Nick Kouzmanoff.
**Scope:** Risks of replacing WOC's spreadsheet capital tracking with an integrated financial information system, a dashboard, and an AI assistant.
**Scales:** Likelihood and Impact are rated Low / Medium / High by team judgment (not measured). Ratings should be reviewed with WOC.

| ID | Risk | Likelihood | Impact | Control | Owner | Residual |
|---|---|---|---|---|---|---|
| R1 | **Unauthorized access to financial data.** Dashboard exposes all locations' investment, revenue, and cost data to people who should see only their own store. | Medium | High | Single sign-on with multi-factor authentication; role-based access (executives all locations, managers own location); quarterly access review; log views and exports. | WOC IT lead | Low |
| R2 | **Data accuracy / definition error.** Net_Profit does not reconcile to Revenue - Maintenance in the 2025 data (average gap about $27.5k per record), so executives could act on wrong ROI. | High | High | Document each metric definition; reconcile Net_Profit to source ledger before go-live; add a data-quality check that flags records where the gap exceeds a threshold; finance sign-off on each month's refresh. | WOC finance lead | Medium |
| R3 | **AI assistant gives a wrong figure or unverified cause.** Executives could reallocate capital on a hallucinated number. | Medium | High | Answers must display the source table; causes labeled as hypotheses; Fix/Exit recommendations escalate to a finance analyst; monthly spot-check (see `AI_Use_Case_and_Oversight.md`). | Finance analyst | Low |
| R4 | **Privacy creep.** CRM or customer data is later added to the dashboard or assistant without a privacy review. | Low | High | Policy: no customer or employee personal data in the Track E system without written privacy review; data inventory kept current; vendor terms checked for data use and retention. | Risk and Governance Lead | Low |
| R5 | **Low adoption.** Managers keep using their own spreadsheets, so the dashboard shows an incomplete picture. | Medium | Medium | Executive sponsor; retire the old spreadsheets on a set date; 30-minute training; track weekly active users. | Project lead | Medium |
| R6 | **Vendor lock-in and cost growth.** Per-user pricing rises or WOC outgrows the tool (list prices differ widely, see Milestone 4). | Medium | Medium | Keep data in a WOC-controlled store (not only inside the BI tool); review licensing annually; document export steps. | WOC finance lead | Low |
| R7 | **Single point of failure.** One analyst builds and maintains the dashboard; if they leave, no one can update it. | Medium | Medium | Written runbook; second trained user; version-controlled dashboard files in this repo. | Project lead | Low |
| R8 | **Misreading a one-year snapshot.** 2025 YTD ROI understates multi-year assets such as remodels and overstates seasonal ones, so good long-term assets could be cut. | Medium | High | Show multi-year trend once 2026 data exists; do not exit an asset on one year of data without a review; note seasonality in the dashboard. | WOC finance lead | Medium |

## Notes

- R2 and R8 come directly from our analysis of the dataset (see Milestone 2 limitations).
- Ratings are for discussion. The rubric requires at least three risks with likelihood, impact, and control; this register has eight so the team can cut to the strongest four to five for the slide.
- Residual risk is the team's estimate after controls are in place.
