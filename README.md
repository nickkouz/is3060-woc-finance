# Group 10: WOC Finance Consulting Project (Track E)

KPMG-Sponsored IS Consulting Challenge, IS 3060-004, Fall 2026, University of Utah.

## Team

| Name | uNID | Role |
|---|---|---|
| Nick Kouzmanoff | u1574060 | Project Lead / Presentation Lead |
| Nicholas Rudy | u1630750 | Data Analyst |
| Carter Wilson | u1487679 | Solution Designer / Technology Builder |
| Evan Moynihan | u1555862 | Risk and Governance Lead |

## Track

**Track E: Finance.** How should Wasatch Outfitters Collective (WOC) use financial data and decision support systems to evaluate capital investments and improve location-specific investment decisions?

## Problem Statement

WOC's executive team has been buying equipment, expanding rental fleets, and investing in store upgrades without a standardized way to evaluate whether those purchases pay off. Financial information lives in several disconnected spreadsheets, so the Finance Director, store managers, and executive leadership each work from a different, incomplete picture of asset performance across the Downtown SLC, Sandy, and Park City stores. Decisions such as buying new rental gear for Park City or renovating the Sandy repair shop are made on managerial intuition rather than a consistent comparison of projected return, and with a fourth location planned, that gap becomes more expensive.

**Recommendation:** WOC should replace its spreadsheet-based capital tracking with an integrated Financial Information System that gives executives a dashboard of asset ROI by location, so investment decisions, including the fourth-location expansion, rest on consistent data instead of intuition.

## Dataset

`milestone-01-financial-performance-analysis/woc_track_e_finance.csv`, provided with the Track E materials: 400 capital investment records across the three locations and four asset types (Store Remodel, High-End Skis, Guided Tour Vans, E-Bikes), with initial cost, year-to-date revenue, year-to-date maintenance cost, net profit, and ROI percent.

## Key Findings (2025 data)

- WOC invested about $11.0M across 400 investments and earned a cost-weighted ROI of -6.3%; 227 of 400 investments (56.8%) lost money.
- By asset type, High-End Skis return +18.2%, E-Bikes -1.8%, Store Remodels -15.1%, and Guided Tour Vans -20.2%.
- Location changes the answer: High-End Skis return +74.0% in Park City but -34.1% in Downtown SLC, and E-Bikes return +36.0% in Downtown SLC but about -21% elsewhere. Guided Tour Vans lose money at all three stores.
- Data caveat: Net_Profit does not equal revenue minus maintenance in the dataset (average gap about $27.5k per record), and the data covers one year only. See Milestone 2 for details.

## Repository Structure

Each milestone folder holds the artifact for that stage of the engagement. Every slide in the final presentation draws from a file in one of these folders.

| Folder | Milestone and course lab | Artifact |
|---|---|---|
| `milestone-01-financial-performance-analysis/` | M1, Lab 2 (Tableau) | `WOC_Dashboard_Screenshot.png` (screenshot of the dashboard), `Part2_WOC_Dashboard.twbx`, the Tableau dashboard "WOC Capital Investments: What Is Actually Working?" (ROI by asset type and location, initial cost vs. net profit, revenue vs. maintenance cost), and `Lab2_Tableau_Consulting_Memo.docx`, the written lab deliverables. |
| `milestone-02-decision-support-analysis/` | M2, Lab 6 (Gemini business analysis) | `Decision_Support_Analysis.md` (ROI by asset and location, expand/hold/fix rule, data caveats) and `Process_Map_Current_vs_Future.png` (current-state bottlenecks and the future-state process). |
| `milestone-03-executive-dashboard-mobile-prototype/` | M3, Lab 3 (Thunkable) | `lab3-mobile-app/`: a Thunkable capital investment ROI calculator for store managers, with screenshots, a combined PDF, and a README containing the share link. |
| `milestone-04-cloud-analytics-evaluation/` | M4, Lab 5 (Google Cloud) | `Cloud_Analytics_Evaluation.md`: comparison of hosting and analytics options for the dashboard on cost, scalability, reliability, and fit for a company of WOC's size. |
| `milestone-05-ai-assisted-dashboard-prototype/` | M5, Lab 7 (AI-assisted web page) | `index.html`, a working single-page prototype of asset comparison by location (open it in any browser); `Prompt_Log.md`, including our AI accuracy test; and `AI_Use_Case_and_Oversight.md` covering failure cases and human oversight. |
| `milestone-06-governance-and-implementation/` | M6, Lab 11 equivalent (implementation) | `Implementation_Roadmap.md` (30-day, 60 to 90 day, and 6 to 12 month phases with owners and metrics) and `Risk_Register.md` (privacy, access, and data-quality risks with likelihood, impact, and controls). |

## How the Milestones Connect

1. **M1** analyzes the dataset to show which asset types and locations earn their cost back.
2. **M2** uses those findings to define the decision support system WOC needs.
3. **M3 and M5** prototype how a store manager or executive would use it: a mobile ROI calculator and a web dashboard feature.
4. **M4** evaluates where that system could run.
5. **M6** covers governance, risk, and the rollout plan, including the fourth location.

## Final Deliverable

This repository plus a live executive consulting presentation of 10 to 12 slides, drawn directly from the artifacts committed here.

The deck is committed here: [`final-presentation/WOC_Capital_Investment_Recommendation.pptx`](final-presentation/WOC_Capital_Investment_Recommendation.pptx), "Where should Wasatch Outfitters Collective put its next capital dollar?"
