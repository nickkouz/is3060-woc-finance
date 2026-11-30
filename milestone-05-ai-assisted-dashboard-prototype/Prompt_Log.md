# Prompt Log: Milestone 5 AI-Assisted Dashboard Prototype

**Status:** Final, approved by the team on November 29, 2026. Each team member who uses an AI tool for WOC work appends a row.
**Tool used for the entries below:** Claude (Anthropic), acting as a coding/analysis assistant on the team repo.

| # | Who | Prompt (summary) | What the AI produced | Human check | Outcome |
|---|---|---|---|---|---|
| 1 | Nick | Draft the README and the missing milestone artifacts for the WOC Track E repo, grounded in the real dataset. | README restructure (PR #4) and drafts of M2, M4, M5, M6 files. | Nick to review; each owner to verify (see column below). | Drafts opened as PRs for team review. |
| 2 | Claude (self-directed step within #1) | Profile `woc_track_e_finance.csv`: row count, nulls, duplicates, totals, ROI by asset, location, and location x asset. | Statistics reproduced in `index.html` data and in Milestone 2. | Recomputed ROI_Percent from Net_Profit / Initial_Cost and matched within 0.05; flagged that Net_Profit differs from Revenue - Maintenance. | Caveat recorded in Milestone 2. |
| 3 | Claude (within #1) | Build a single-page asset comparison by location from the aggregated data. | `index.html` with location and asset filters, heat-map grid, ranked list. | Rendered in a browser; totals check: 400 records, $10,995,025 cost, -$692,687 net, -6.3% ROI, 56.8% losing. | Accepted as prototype. |
| 4 | Claude (within #1) | Look up current list prices for Power BI, Tableau Cloud, Looker Studio, and Compute Engine e2-medium. | Price table in Milestone 4. | Prices are vendor list prices read on 2026-11-29; owner must re-verify. | Pending owner review. |
| 5 | Claude (test run for Nick) | AI interaction test: a separate AI assistant was given `woc_track_e_finance.csv` and five ROI questions, with no code allowed, to see how it behaves without a source table. | Answers to the five questions (see below). | Every answer compared with figures computed in pandas from the same file. | 3 of 4 numeric answers right or correctly declined; one overstated; one miscount in an aside. |

## AI interaction test (2025 data, 5 questions, no code allowed)

| # | Question | AI answer | Check against the data | Result |
|---|---|---|---|---|
| 1 | Sandy investments with negative ROI | 77 of 125 (medium confidence) | 77 of 125 | Correct |
| 2 | Best asset type by ROI | High-End Skis, roughly 20 to 25% | Skis first; weighted ROI is 18.2% | Ranking correct, figure overstated |
| 3 | Total Net_Profit for Park City | Declined to give a figure rather than guess | $55,650.94 | Appropriate refusal |
| 4 | ROI of E-Bikes at Downtown SLC | About 36% on 35 investments (also quoted about 33% as a simple average) | 36.0% weighted on 35; simple average is 35.9% | Correct; the alternative average was off |
| 5 | Why are Skis stronger in Park City than Downtown? | Described the pattern; offered causes labeled as hypotheses | Pattern holds (Park City Skis ROI 11.9% to 135.9%; Downtown -79.3% to +28.6%) | Correct pattern; causes unverifiable from the data |

Also: the AI said Park City had "roughly 110" rows; the file has 138.

**What this shows:** the assistant can read the data and often gets it right, but it can overstate a figure and miscount, and it cannot support causes from the data. That is why Milestone 5 requires every answer to show its source table, labels causes as hypotheses, and sends Fix or Exit calls to a finance analyst.

## Rules for adding entries

1. Record the prompt in your own words or paste it, plus the tool and model name.
2. Say what you checked by hand (re-ran a number, opened the source, tested the page).
3. Record anything the AI got wrong, and how it was corrected.
4. Never paste client-confidential or personal data into a public AI tool.

## Known AI errors caught so far

- Early in the project an assistant assumed some uploaded lab files belonged to this team; they came from other groups' projects and were left out of the repo.
- The assistant initially treated Net_Profit as Revenue minus Maintenance; the data does not support that, so Milestone 2 states the gap instead of hiding it.
