# Prompt Log: Milestone 5 AI-Assisted Dashboard Prototype

**Status:** DRAFT. Each team member who uses an AI tool for WOC work should append a row.
**Tool used for the entries below:** Claude (Anthropic), acting as a coding/analysis assistant on the team repo.

| # | Who | Prompt (summary) | What the AI produced | Human check | Outcome |
|---|---|---|---|---|---|
| 1 | Nick | Draft the README and the missing milestone artifacts for the WOC Track E repo, grounded in the real dataset. | README restructure (PR #4) and drafts of M2, M4, M5, M6 files. | Nick to review; each owner to verify (see column below). | Drafts opened as PRs for team review. |
| 2 | Claude (self-directed step within #1) | Profile `woc_track_e_finance.csv`: row count, nulls, duplicates, totals, ROI by asset, location, and location x asset. | Statistics reproduced in `index.html` data and in Milestone 2. | Recomputed ROI_Percent from Net_Profit / Initial_Cost and matched within 0.05; flagged that Net_Profit differs from Revenue - Maintenance. | Caveat recorded in Milestone 2. |
| 3 | Claude (within #1) | Build a single-page asset comparison by location from the aggregated data. | `index.html` with location and asset filters, heat-map grid, ranked list. | Rendered in a browser; totals check: 400 records, $10,995,025 cost, -$692,687 net, -6.3% ROI, 56.8% losing. | Accepted as prototype. |
| 4 | Claude (within #1) | Look up current list prices for Power BI, Tableau Cloud, Looker Studio, and Compute Engine e2-medium. | Price table in Milestone 4. | Prices are vendor list prices read on 2026-11-29; owner must re-verify. | Pending owner review. |

## Rules for adding entries

1. Record the prompt in your own words or paste it, plus the tool and model name.
2. Say what you checked by hand (re-ran a number, opened the source, tested the page).
3. Record anything the AI got wrong, and how it was corrected.
4. Never paste client-confidential or personal data into a public AI tool.

## Known AI errors caught so far

- Early in the project an assistant assumed some uploaded lab files belonged to this team; they came from other groups' projects and were left out of the repo.
- The assistant initially treated Net_Profit as Revenue minus Maintenance; the data does not support that, so Milestone 2 states the gap instead of hiding it.
