# Milestone 2: Decision Support Analysis (Lab 6)

**Status:** Final, approved by the team on November 29, 2026. Owner: Nicholas Rudy (Data Analyst). Reviewer: Nick Kouzmanoff.
**Track E question:** Where should Wasatch Outfitters Collective (WOC) put its next dollar of capital, and which existing investments are not earning their keep?

## 1. Decision to be supported

WOC executives decide each year where to allocate capital across four asset types (High-End Skis, E-Bikes, Guided Tour Vans, Store Remodels) and three locations (Park City, Downtown SLC, Sandy). Today this is tracked in spreadsheets, so no one sees ROI by location and asset at the same time. The decision we support: **which asset/location combinations to expand, hold, fix, or exit.**

## 2. Data and method

- Source: `woc_track_e_finance.csv`, extracted from `milestone-01-financial-performance-analysis/Part2_WOC_Dashboard.twbx`. 400 investment records, all dated 2025, no nulls or duplicates.
- Fields: Investment_ID, Date, Location, Asset_Type, Initial_Cost, Revenue_Generated_YTD, Maintenance_Cost_YTD, Net_Profit, ROI_Percent.
- ROI is cost-weighted (sum of Net_Profit divided by sum of Initial_Cost) so large investments count more than small ones. Record-level ROI_Percent equals Net_Profit / Initial_Cost x 100 within 0.05 points.
- Decision rule applied to each location x asset cell: **Expand** if weighted ROI is above +10% and fewer than 25% of records lose money; **Hold/Monitor** if between -10% and +10%; **Fix or Exit** if below -10% with more than half of records losing money.

## 3. Portfolio findings

| Measure | Value |
|---|---|
| Records | 400 |
| Total initial cost | $10,995,025 |
| Total revenue (YTD) | $11,705,747 |
| Total maintenance (YTD) | $1,403,409 |
| Total net profit | -$692,687 |
| Cost-weighted ROI | -6.3% |
| Records with negative ROI | 227 of 400 (56.8%) |

**By asset type**

| Asset | Records | Weighted ROI | % negative |
|---|---|---|---|
| High-End Skis | 83 | +18.2% | 41% |
| E-Bikes | 105 | -1.8% | 48.6% |
| Store Remodel | 100 | -15.1% | 67% |
| Guided Tour Vans | 112 | -20.2% | 67% |

**By location**

| Location | Records | Weighted ROI |
|---|---|---|
| Park City | 138 | +1.4% |
| Downtown SLC | 137 | -6.7% |
| Sandy | 125 | -14.8% |

**Location x asset (weighted ROI, % of records negative)**

| | Park City | Downtown SLC | Sandy |
|---|---|---|---|
| High-End Skis | +74.0% (0%) | -34.1% (80.8%) | -2.2% (56.5%) |
| E-Bikes | -21.3% (73.0%) | +36.0% (5.7%) | -21.7% (66.7%) |
| Guided Tour Vans | -14.4% (66.7%) | -25.2% (70.7%) | -20.8% (62.9%) |
| Store Remodel | -26.8% (83.9%) | -10.5% (60.0%) | -8.0% (58.8%) |

## 4. Recommendation by cell (applying the rule in section 2)

- **Expand:** Park City Skis (+74.0%, no losing records, 34 records) and Downtown SLC E-Bikes (+36.0%, 5.7% losing, 35 records).
- **Hold/Monitor:** Sandy Skis (-2.2%) and Sandy Store Remodel (-8.0%).
- **Fix or Exit:** Guided Tour Vans at all three locations (-14.4% to -25.2%); Downtown SLC Skis (-34.1%); Park City E-Bikes (-21.3%) and Sandy E-Bikes (-21.7%); Park City Store Remodel (-26.8%); Downtown SLC Store Remodel (-10.5%, just past the threshold).

The pattern is that the same asset performs very differently by location (Skis +74.0% in Park City vs. -34.1% Downtown; E-Bikes +36.0% Downtown vs. about -21% elsewhere). An asset-level average hides this, which is the core argument for a dashboard that shows both dimensions together.

## 5. Where AI-assisted decision support helps (Lab 6 use of Gemini)

Gemini (or a comparable assistant) is useful to draft hypotheses for *why* a cell is strong or weak (for example, Park City's ski demand versus Downtown foot traffic) and to summarize the table for executives. It is **not** a source of numbers: every figure above is computed from the CSV and should be re-run by a teammate before the presentation. Hypotheses about causes are unverified until WOC confirms them.

## 6. Limitations and data caveats

1. `Net_Profit` does not equal `Revenue_Generated_YTD - Maintenance_Cost_YTD` (average gap about $27.5k per record), so Net_Profit appears to include another cost or adjustment that the dataset does not define. We used Net_Profit as supplied. **Question for WOC:** how is Net_Profit calculated?
2. One year of data (2025). Skis are seasonal and a remodel pays back over several years, so YTD ROI understates long-lived assets and may overstate seasonal ones.
3. Cell sizes are 23 to 41 records; the conclusions for small cells (Sandy Skis, n=23) are less certain.
4. Thresholds in section 2 are our own judgment, not WOC policy.

## 7. Open items for the owner

- Re-run the numbers independently (pandas or Tableau) and confirm the tables.
- Add one screenshot from the Tableau dashboard showing the location x asset view.
- Replace the decision thresholds with ones WOC would accept, or keep and justify them.

## 8. Process map (current state vs. future state)

See `Process_Map_Current_vs_Future.png` (source: `Process_Map_Current_vs_Future.svg`). It shows how WOC makes capital decisions today (spreadsheets and intuition), four bottlenecks tied to evidence from the 2025 data, and the future-state process that fixes each one. The current-state steps are our model of the case description and should be confirmed with WOC.
