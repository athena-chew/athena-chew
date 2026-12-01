# Prompt log

## 2026-09-30

- **Asked:** Set up the athena-chew portfolio repository: folder skeleton, a tailored AGENTS.md based on the course baseline, CLAUDE.md pointer, prompt-log.md, RESUME.md from my resume, a placeholder README.md, and .gitignore, all shown for review before any commit.
- **Produced:** README.md, RESUME.md, AGENTS.md, CLAUDE.md, prompt-log.md, .gitignore, and one-line README.md files in capabilities/, docs/briefs/, docs/decisions/, data/, and analysis/figures/.
- **What was wrong and how it was caught:** (1) The first two requests arrived without the resume text; the upload folder was checked, found empty, and nothing was drafted until the resume was pasted. (2) The "never paste into a model" categories and the "How I work" section were inferred from job titles and coursework, not from my own statements; this was flagged at the time and left for me to correct before committing. (3) The request said graduate course but the resume lists a B.B.A. (May 2027); the files say "a business course". (4) The resume includes my phone number, email, and permanent address, which would be public in this repository; this was flagged during review and left as my decision.

## 2026-10-23

- **Asked:** Provided a notes-style outline for a foreign-exchange hedging assignment covering the company’s EUR 3,400,000 receivable, the 273-day payment period, forward contract, money-market hedge, EUR put option, risk testing, limitations, hypothesis, and next steps. Asked ChatGPT to turn the notes into a fully coherent, polished deliverable while maintaining the crucial information and figures.

- **Produced:** A coherent FX hedging brief organized into Executive Summary, Background & Objectives, Methods, Limitations & Next Steps, with the original figures and calculations preserved. The final deliverable explained the three hedging strategies, including the 1.1756 forward rate, USD 3,997,040 secured through the forward, USD 0.0224/EUR put premium and USD 76,160 total premium, as well as the 5% stress test at 1.11682, producing approximately USD 3,797,188 unhedged and a USD 199,852 difference from the forward reference amount. It also retained the hypothesis favoring the forward hedge and the planned validation/model-building stages.

- **What was wrong and how it was caught:** No major calculation or information errors were identified during the conversion. The main transformation was stylistic: the user’s fragmented notes were converted into complete, professional paragraphs while preserving the original assumptions, figures, caveats, and distinction between illustrative stress testing and an actual forecast

## 2026-11-05

- **Asked:** Shared the Stage 2 FX Hedging Technical Specification for the Commercial-HVAC scenario and asked ChatGPT to review it against the assignment website's instructions. Specifically, wanted to identify missing information that could make an AI uncertain when building the Excel model and improve the professionalism and clarity of the wording.
  
- **Produced:** A detailed review identifying technical corrections, missing requirements, and recommended wording revisions. Recommendations included: (1) correcting the distinction between option strike prices (K_PUT, K_CALL) and premiums (PREM_PUT, PREM_CALL); (2) clarifying ACT/360 day-count conventions for USD and EUR; (3) documenting how option premiums are carried forward to settlement to avoid double-counting; (4) defining the missing STEP_FRAC variable; (5) adding a workbook tab architecture; (6) establishing explicit validation rules; (7) improving the problem statement to explain the EUR 3,400,000 receivable and its foreign-exchange risk; and (8) clarifying that the primary model should focus on the receivable exposure. Also recommended revising the document structure to match the website's eight required sections, completing the model review, and maintaining a prompt-log.md documenting AI-assisted revisions.
  
- **What was wrong and how it was caught:** (1) The original specification listed option strikes of 0.023 and 0.038 USD/EUR, which appeared to confuse the assigned option premiums with strike prices. (2) The day-count instructions offered multiple conventions, potentially causing inconsistent AI calculations. (3) The workbook tab architecture was missing, leaving the AI too much discretion over workbook organization. (4) STEP_FRAC appeared in the auditability checklist but was not defined in the inputs. (5) The problem statement used informal and financially imprecise wording, particularly regarding gross margin and lost conversion value. (6) The validation requirements were partially included in the auditability checklist rather than presented as a dedicated section. These issues were identified during the specification review, with suggested corrections provided before the Stage 3 AI-assisted model build.

# 2026-11-13

- **Asked:** You wanted a workbook built from your model specification, and every item in its build contract was binding: all ten named ranges formulas only, with no pasted values a cover page a Legend/Key tab with the colour convention all three hedge families (forward, money market, option)
the ±5% sensitivity table with a chart validation checks computed in the workbook It had to be a downloadable .xlsx, and you wanted questions before building if anything in the spec was ambiguous. The spec file itself wasn’t uploaded here. Only the two workbooks were, so I worked from the spec references quoted inside them (spec.md v1.1, §2.1, §3, §4, §5.1, §6.4).

- **Produced:**
Two near-identical 10-tab workbooks, FX_Hedge_Model_Commercial-HVAC.xlsx and model_xlsx.xlsx. The tabs are Cover, Legend-Key, Inputs, Forward Hedge, Money-Market Hedge, Option Hedge, Payable Hedge, Sensitivity, Validation and Notes & Assumptions. The exposure is EUR 3.4M over 273 days. The workbooks have 68 named ranges, two line charts, and no cached errors. Arial is used throughout. Every calculation tab is formulas only. The only hardcoded numbers are on Inputs, Validation (check numbers and tolerances) and the Notes regression table. The base-case numbers recompute correctly. The values below are the receivable proceeds at spot, and the Option row is the same figure after the future-valued put premium:

| Strategy |	USD proceeds |
|----------|---------------|
| No hedge |	3,797,358 |
| Forward |	3,997,040 |
| Money market |	3,843,847 |
| Option	| 3,718,564 |

Validation shows 35 PASS and 1 FAIL out of 36 checks.

- **What was wrong and how it was caught:** Legend contradicted the formatting. It said “Green text = formula calculated on this tab”, but the cells use black for same-tab formulas and green for cross-tab links. I caught it by comparing the legend text with the actual font colours cell by cell. The corrected file fixes the legend. The original also tracked forward points, which were omitted in the second. The parity check fails by 3.83% (about $153k), and that comes from the inputs rather than the formulas. The bank forward of 1.1756 is far above the covered-interest-parity forward of 1.1305. The workbook’s own parity check and the Validation tab flag it. The workbook leaves F0_in unchanged, documents the gap and recommends requesting a requote.
The tab is “Legend-Key” because Excel doesn’t allow “/” in sheet names.

# 2026-11-27

*Prompt:* (Attached spec.md, 2026-11-19-commercial-hvac-market-data-memo.md) Compute all hedge outcomes and recommend a strategy.
I'll start by reading the spec, since only the memo is in my context.

*Response:*
Recommendation: lock in the bank forward at 1.1756, but only after confirming the quote is real and firm. If it isn't, use the money-market hedge.

Outcomes (€3,400,000 in 273 days, Stage 4 inputs)

My figures match the workbook. The lab's put figure is the one that differs, as your memo notes.

Strategy	USD at S_T = S₀ (1.1164)	vs. no hedge
No hedge	$3,795,760	n/a
Forward at 1.1756	$3,997,040	+$201,280 (+5.30%)
Money market	$3,842,229	+$46,469 (+1.22%)
Put at the money (K = 1.1164)	$3,716,966	−$78,794 (−2.08%)
Money-market hedge: The factors are DF_USD = 1.03458 and DF_FC = 1.02207. The EUR borrowing is €3,326,361. The implied forward is 1.13007.
Put hedge: The future value of the premium is $76,160 × 1.03458 = $78,794. The floor is $3,716,966. The lab's $3,719,600 uses the premium at face value, so the workbook follows the spec correctly.
Sensitivity (S_T from −5% to +5%)
Move	S_T	No hedge	Forward	Money market	Put
−5%	1.0606	3,605,972	3,997,040	3,842,229	3,716,966
−3%	1.0829	3,681,887	3,997,040	3,842,229	3,716,966
0%	1.1164	3,795,760	3,997,040	3,842,229	3,716,966
+3%	1.1499	3,909,633	3,997,040	3,842,229	3,830,839
+5%	1.1722	3,985,548	3,997,040	3,842,229	3,906,754
Forward beats everything on the grid. Even at +5% it is ahead of no hedge by $11,492.
Put versus money market: The put only beats the money-market hedge above S_T ≈ 1.1532 (+3.3%).
Put versus forward: The put only beats the forward above about 1.1988 (+7.4%), which is outside the grid.
Put versus no hedge: The put only beats no hedge above about 1.1396 (+2.1%).
Put cost: The put loses to the forward in every grid scenario. At the money, it costs about 2.1% of the receivable.
Why the forward looks so good

The forward wins because of a pricing anomaly, not hedging skill. The CIP-fair forward is 1.1301, and the bank is quoting 1.1756, which is 4.0% above fair. That gap is $154,811, or 3.87% of the forward proceeds, and it is the parity failure your validation flagged.

Your spec is internally consistent. The problem is that F0_in is a stale "Given." Check the original indicative set (S0 = 1.1641, 3.45%/2.12%): 1.1641 × 1.0262 / 1.0161 ≈ 1.1756, so the forward matches that old spot and rate set. It was never repriced to the live spot of 1.1164. A quote that is 5.3% above spot for a nine-month tenor is not plausible, since the rate differential supports roughly 1.2%.

What I would do
Verify the quote before acting. Ask the bank whether 1.1756 is a firm, executable rate for 273 days at today's spot. If it was priced off a different spot, the real forward is probably near 1.130.
If the quote is firm, take it. It would be a riskless gain of about $155k over the replicable money-market hedge. Sell the full €3.4M forward.
If it isn't, use the money-market hedge (about $3.84M). It is a certain outcome. The put costs roughly $79k to protect a downside you can already remove for free, and it only pays off after a rally of 3% or more.
Caveats
Spot has moved. Public reports show EUR/USD around 1.10 by Nov 17–20, down about 1.5% from the 1.1164 close. That makes any hedge priced off Nov 10 stale, and the put would now be out of the money against that strike. Reprice the inputs before executing.
Basis: The model uses a single ACT/360 basis for both currencies. The spec notes this is a simplification.
Scope: Credit, transaction costs and bid-ask spreads are excluded.
Memo rounding: The memo's $155,040 comes from rounding the CIP forward to 1.1300. The exact figure is $154,811.

I haven't built any files. I can draft the Stage 5 CFO memo from this if you'd like.

*Prompt:* Give the a table of the call values as well

*Response*
Here is the payable variant: the same €3.4M and 273 days, but owed instead of received, using the call at strike 1.1164 with premium 0.0376. These are USD outlays, so lower is better.

Call setup

Premium paid today: 0.0376 × 3,400,000 = $127,840
Future value of the premium: $127,840 × 1.03458 = $132,261
Ceiling (worst case): 1.1164 × 3,400,000 + $132,261 = $3,928,021
Outlay: MIN(S_T, K_CALL) × FC_AMT + FV_PREM_CALL

Outlay by scenario

Move	S_T	No hedge	Forward (buy at 1.1756)	Money market	Call	Call saving vs. no hedge
−5%	1.0606	3,605,972	3,997,040	3,842,229	3,738,233	−132,261
−4%	1.0717	3,643,930	3,997,040	3,842,229	3,776,190	−132,261
−3%	1.0829	3,681,887	3,997,040	3,842,229	3,814,148	−132,261
−2%	1.0941	3,719,845	3,997,040	3,842,229	3,852,106	−132,261
−1%	1.1052	3,757,802	3,997,040	3,842,229	3,890,063	−132,261
0%	1.1164	3,795,760	3,997,040	3,842,229	3,928,021	−132,261
+1%	1.1276	3,833,718	3,997,040	3,842,229	3,928,021	−94,303
+2%	1.1387	3,871,675	3,997,040	3,842,229	3,928,021	−56,346
+3%	1.1499	3,909,633	3,997,040	3,842,229	3,928,021	−18,388
+4%	1.1611	3,947,590	3,997,040	3,842,229	3,928,021	+19,570
+5%	1.1722	3,985,548	3,997,040	3,842,229	3,928,021	+57,527

A negative saving means the call costs more than leaving the payable unhedged in that scenario.

What this shows

The call caps your cost at $3,928,021. Below spot you keep the benefit of a cheaper euro. The premium is a sunk $132,261.
The call beats the money-market hedge only below S_T ≈ 1.0912 (−2.3%). At spot it costs $85,792 more than the money-market hedge.
The call beats no hedge only above S_T ≈ 1.1553 (+3.5%).
The money-market hedge beats the call, the forward and (above 1.1301) no hedge. It locks in $3,842,229.
The forward flips against you. On a payable, buying at 1.1756 costs $154,811 more than the money-market hedge. The same mispricing that favored the receivable now hurts. For a payable, use the money-market hedge.

The call is also pricier than the put (premium 0.0376 vs. 0.0224), so the payable option hedge looks weaker than the receivable one.
