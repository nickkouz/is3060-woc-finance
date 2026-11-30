# AI Use Case and Human Oversight (Milestone 5)

**Status:** Final, approved by the team on November 29, 2026. Owner: Carter Wilson (Solution Designer / Technology Builder). Governance review: Evan Moynihan.

## 1. Use case

**An AI assistant on top of the WOC capital dashboard answers executives' plain-language questions** such as "Which Sandy investments lost money this year?" or "Why is Park City Skis so far ahead of Downtown?", and drafts a one-paragraph summary for the monthly capital review.

Why this fits WOC: executives currently rely on spreadsheets, and the dashboard (see `index.html`) shows 12 location x asset cells. An assistant lowers the effort to ask follow-up questions, but only if every number it states can be traced to the data.

## 2. Design

| Step | What happens | Who/what |
|---|---|---|
| 1 | Executive asks a question in plain language. | Human |
| 2 | The assistant converts the question into a query on the approved dataset (no free-form numbers from memory). | AI |
| 3 | The query runs on the controlled data source; results are shown as a table next to the answer. | System |
| 4 | The assistant drafts a short explanation and labels any *cause* as a hypothesis. | AI |
| 5 | A finance analyst reviews summaries before they go into board or lender material. | Human |

## 2b. Test result

We tested an AI assistant on five ROI questions against the 2025 data with no code allowed (details in `Prompt_Log.md`). It answered two questions correctly, ranked the best asset correctly but overstated its ROI (20 to 25% vs. 18.2%), declined to total Park City net profit instead of guessing, and miscounted Park City rows in an aside (110 vs. 138). This is the failure case below in practice.

## 3. Failure case and escalation rule

**Failure case:** The assistant states a figure that is not in the data (for example, "Sandy Skis ROI is -12%" when the data says -2.2%), or states a reason for a result as if it were fact.

**Controls:**
- Answers must show the underlying table; an answer without a table is rejected by the interface.
- Cause explanations are tagged "Hypothesis, not verified."
- Any answer about a Fix or Exit recommendation (see Milestone 2) is **escalated to the finance analyst** before it is acted on or sent outside the team.
- If the question touches data the dataset lacks (for example, customer names or payroll), the assistant says it cannot answer and does not guess.
- The analyst spot-checks a sample of answers each month against the source data and records the error rate in the prompt log.

## 4. Human oversight

- A named finance analyst owns the dashboard and the assistant's configuration.
- No capital allocation decision is made by the assistant; it informs, an executive decides.
- Users can flag a wrong answer; flagged answers are reviewed within one week.

## 5. Privacy and data limits

The Track E dataset is investment-level financial data with no customer or employee personal information. Keep it that way: do not feed the assistant customer lists, CRM exports, or payroll. If WOC later adds CRM data, repeat the privacy review in Milestone 6 before enabling it.

## 6. Success measures (for the roadmap)

- Share of assistant answers whose figures match the source data on spot-check (target: 100% of numeric claims).
- Median time for an executive to find ROI by location and asset (baseline: spreadsheet lookup; measure after pilot).
- Number of flagged answers per month.

## 7. Prototype

`index.html` in this folder is the working prototype of the dashboard view the assistant would sit on. It is a single static page with the aggregated WOC data embedded; open it in any browser. The assistant itself is **not** implemented in the prototype; this document specifies how it would behave.
