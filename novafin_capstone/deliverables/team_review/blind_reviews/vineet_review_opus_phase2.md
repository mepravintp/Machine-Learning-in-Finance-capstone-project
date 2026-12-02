# Vineet folder audit — Phase 2 (adjudicating Baseline v3.1)

Source adjudicated: `novafin_capstone\deliverables\team_review\NovaFin_Team_Comparison_Baseline_v3.1.html` (read only after Phase 1 was written to `S\vineet_review_opus_phase1.md`).
Evidence paths are relative to `S\repo2\vineet\` unless stated.

## 1. Claim-by-claim

| # | Claim | Baseline v3.1 | My finding | Verdict |
|---|---|---|---|---|
| 1 | Notebooks run end to end | "00–10 run end to end" (checked against saved files, not re-run) | All 11 saved with ordered execution, 0 errors; I re-ran 09 and 10 in a copy: outputs byte-identical; 29/29 tests pass | **Agree** (now independently confirmed) |
| 2 | Use Vineet as code base | Recommended | Same conclusion: strongest ML/validation, computed M9, 6.6 MB zip | **Agree**, with the must-fixes below |
| 3 | "Fewest corrections … numbers close to common basis" | Yes | Misses four substantive M9 problems: RAROC 23.9% inflated (13.7% on charged capital, below the 15% hurdle cited beside it); M2→M9 lending capital switch (Basel ~6.5% of book → 100%/75% of book) that alone excludes lending; capital charges labelled "Brief" (not in brief); sensitivities partly tautological | **Partly** |
| 4 | "Maps directly onto one folder per module" | Yes, ≈6.6 MB | Size agrees (my estimate 6.6 MB code+results; 14.5 MB if figures kept). Layout is flat `notebooks/` + shared `src/`; needs restructuring, sys.path change, results cross-reads (05→06, all→10) kept working, and HFT read from the packaged `.zip` | **Partly** |
| 5 | Vineet "no separate Code Guide" (comms 4) | Stated as a gap | Report is titled "Capstone report and code guide"; Annex A (pp. 37–38) has repo map, how to run, outputs, handoff schema, function reference. Brief asks for "Report + Code Guide", not a separate file. Real gap: Annex A describes the GitHub folder, not the zip | **Disagree** on the fact; agree comms = 4 for other reasons (E1, jargon) |
| 6 | Vineet brief compliance 5 | 5 | 3: notebooks **00, 09 and 10** all load `nova_liquidity.csv` (10 uses it for `worst_day`) → crash on the official package; Board categories not mapped; SHAP only in M1–M2; "Brief" mis-attribution; "professor referred to liquidity data (S7)" contradicts the scope ruling | **Disagree** |
| 7 | Vineet financial reasoning 5 | 5 | 4: module finance excellent, but E1/E2 above, and the 34.6% equity sleeve drops out if expected return is 1.4 s.e. lower (only 1 s.e. tested) | **Disagree (−1)** |
| 8 | Vineet integrated decision-making 5 | 5 | 4: genuinely computed LP and combined stress, but answer to "grow the business" is 61% T-bills, ₹0 lending/digital/wealth; "stable in all ten cases" includes cases that cannot move the answer | **Partly** |
| 9 | Vineet total 29/30 | 29 | 25 | **Disagree** |
| 10 | Arg 28/30 | 5,5,4,4,5,5 | 24 (lighter check). Strengths confirmed: CORRECTED brief + instructor clarifications, liquidity excluded, per-module folders, Board categories, computed M9. Not noted by v3.1: Arg's notebooks + helpers alone zip to ≈11.8 MB (>10 MB; runner notebooks duplicate outputs) and run ≈2 h | **Partly** |
| 11 | Pratik 20/30, compliance 5 | 5 "all analysis tasks" | Compliance cannot be 5 with no report and no deck (both are brief deliverables); M9 ROC/stress inputs typed (equity 12%, HFT 8%, fraud programme 10%); HFT P&L ignores STT. I score 14 | **Disagree** |
| 12 | Pravin 22/30 | 22 | 18: notebooks clean; units fixed; but HFT fees 0.5 bp, ₹10 cr HFT pilot at 0% return, liquidity file used, deck DRAFT | **Partly** |
| 13 | M1 "Logistic core 6: AUC 0.590 (p 0.055)" | — | p 0.055 is the chosen **lasso**'s; core-6 logistic is p 0.035. Decision (base rate) correct | **Partly** (attribution slip) |
| 14 | M2 "Lasso, 16 inputs" | — | Final scorecard is the **12-column** lasso after the sign check | **Partly** |
| 15 | M3 numbers | AUC 0.805, PR-AUC 0.128; IF 0.06; ₹14.3 lakh (36%) | 0.805/0.128 are out-of-time CV values (test AUC 0.779, PR-AUC 0.104); saving matches `test_results.csv` | **Agree** (label CV vs test) |
| 16 | M5 IC range | −0.011…+0.035 | −0.021 (historical mean) … +0.035 (`forecast_scores.csv`) | **Disagree** (minor) |
| 17 | M7 | acc 60.6% vs OBI 60.1%; +0.59 bp; 1.31 bp | Matches `model_comparison.csv`, `execution_aid.csv` | **Agree** |
| 18 | "SHAP: Vineet uses it in M1–M3" | M1–M3 | SHAP computed only in M1 and M2 (`explain.shap_explanation`); M3 uses spline partial-effect curves and explicitly says SHAP "would only restate them" | **Disagree** |
| 19 | Liquidity: keep ₹105 cr as policy floor, cite stress in appendix; action 3 = label nb 09 | Label only | Labelling 09 is insufficient: 00 and 10 also load the file. Notebook 10 must run without it (fallback constant, flagged as policy) | **Partly** |
| 20 | Common basis for Vineet ≈ ₹83.5 cr (8.4%) | 346×10.7% + 44.8×15.3% + 610×6.5% | Arithmetic correct. But 10.7% = 12.5% − full 1.8% premium ignores the put's expected payoff (1.08%); Vineet's BS-priced net cost is 0.89%. The common basis is conservative yet inconsistent with the "put priced by Black-Scholes" praised in the same document | **Partly** |
| 21 | Baseline split totals | ≈₹78.6 cr common / ₹86.4 cr Vineet basis; bad year +₹6 cr, gross −₹32 cr | Re-computed: 32.05 + 9.22 + 1.2 + 43.88 = **86.35** ✓; 26.75 + 6.9 + 1.1 + 43.9 = **78.6** ✓; −29.5 + 4.0 + 0.3 − 2.5 + 33.8 = **+6.1** ✓ | **Agree** (arithmetic) |
| 22 | Lending ₹17 cr "loans clearing the hurdle today" | Team decision | Contradicts the base code: in Vineet's M9 no lending clears the hurdle (retail 6.40, corporate 6.33 vs bills 6.43). Lending can be justified only by fixing E2 (deposit-funded, Basel capital), which then supports the **whole ₹118 cr approved book on ≈₹8 cr of capital** | **Disagree** with the rationale; keep lending but re-derive it |
| 23 | HFT ₹5 cr pilot | Keep v2 decision | Base evidence: +0.59 bp after fees, ≈₹8 lakh/yr at best, capacity ≈₹10 lakh per trade, negative one row late → recommends ₹0. A ₹5 cr pilot (−₹2.5 cr bad year) is unsupported by any submitted notebook; a live test at ₹10 lakh/trade needs ≈₹1 cr at most | **Disagree** (cut to ≤₹1 cr or 0 + execution aid) |
| 24 | "Hedge and model monitoring ₹8 cr" | 0 return | Undefined in the base code. The put cost is already netted in the equity line (12.82%) and the options reserve is ₹0.03 cr. If the ₹8 cr buys the put, its cost is **double counted**; if it is a monitoring budget, it is opex, not capital | **Disagree** — define or remove |
| 25 | Equity ₹250 cr (→₹300 cr on trigger) | Team constraint | Defensible risk-appetite overlay, but with the floor the 99% loss is ≈12% (₹30 cr at 250); show it as an LP constraint with its cost (≈₹7 cr/yr vs 345.6) | **Agree**, disclose cost |
| 26 | Action 1: re-run nb 10 with three constraints | Yes | Right instinct (no hand-typed split), but needs new candidate lines (HFT pilot, forced lending) whose return/stress must come from handoffs, not be typed; label them management overlays | **Partly** |
| 27 | Action 4: add Arg's Code Guide as appendix | Yes | Two code guides for two different code bases would confuse graders; rewrite Vineet's Annex A for the zip layout instead; borrow Arg's *content* (Board-category mapping, instructor clarifications, status-quo comparison) | **Disagree** |

## 2. Factual errors in v3.1
1. Vineet "no separate Code Guide" — Annex A exists (report pp. 37–38).
2. "SHAP in M1–M3" — M1 and M2 only.
3. M5 IC lower bound −0.011 → −0.021.
4. M1 p 0.055 attributed to the core-6 logistic (it is the lasso's); M2 "16 inputs" (final 12).
5. Lending ₹17 cr described as "clearing the hurdle" — Vineet's own LP shows it does not.
6. "One notebook per module maps directly" — restructuring required.
7. Pratik compliance 5 despite no report or deck.

## 3. Overstatements
- Vineet 29/30 with three 5s in finance/integration/compliance; the M9 issues (E1–E4) are not mentioned.
- "Fewest corrections": true for module analytics, not for M9 framing and scope.
- Liquidity handled by "labelling 09": code still crashes without the file.

## 4. Missed by v3.1
1. RAROC 23.9% headline (deck slide 2, report §1.2) is inflated by T-bill income; charged-capital RAROC is 13.7%.
2. Capital charges 100%/75% and line limits are labelled "Brief"/"Blueprint" in the report — not in the brief.
3. M2→M9 lending capital inconsistency (root cause of "no lending").
4. Equity sleeve break-even at 1.4 s.e. of the sample-mean return; no put-vol or correlation sensitivity; tautological "stable in all ten".
5. Notebook text artefacts: "Decision (taken while working unattended)" ×35, "blueprint", "skeleton", "Professor's anchor S5/TA9"; report cites "professor (S7)", "TA9".
6. HFT read from unzipped CSV rather than the packaged zip; data path `../novafin_capstone/data`.
7. Deck claim "within today's capacity of 4–5 alerts a day" has no data source.
8. Arg's code zip ≈11.8 MB (relevant to the fallback option).
9. Board-category mapping absent in Vineet's allocation (initiatives are digital/wealth/SME/risk analytics units).

## 5. Should the recommendation and actions stand?

**Recommendation (Vineet as base): stands.** Rationale changes: not "29 vs 28 on integration", but "most verifiable analytics + smallest packaging risk, with M9 framing and scope fixes required". Arg remains the fallback and the source for brief alignment.

**Scores:** replace 29/28/20/22 with **25/24/14/18** (or at minimum drop Vineet's finance, integration and compliance by 1 each and Pratik's compliance to 3).

**Action list — change to:**
1. (Vineet) Notebook 10: remove the direct `load("liquidity")`; read reserve from handoff if present, else a stated policy floor (₹105 cr ≈10.5%); make 00/09 skip gracefully. Label 09 supplementary; delete "professor referred to liquidity data".
2. (Vineet) Fix lending: M2 handoff gains a deposit-funded line (capital = Basel capital, return = 15% on it) → LP funds ≈₹8 cr capital behind the ₹118 cr Approve book; Review book as a staged, repriced tranche. Replace the "₹17 cr clears the hurdle" story.
3. (Vineet) Re-run notebook 10 with team overlays as explicit constraints (equity ≤ ₹250 cr; HFT ≤ ₹1 cr or 0; no undefined ₹8 cr hedge line), report the LP output, and add a Board-category mapping table.
4. (Vineet) Correct RAROC to charged capital (13.7%) or drop the hurdle comparison; fix "Brief" attributions; add equity break-even (1.4 s.e.), put-vol and correlation sensitivities; drop tautological stability claims.
5. (Submitter) Restructure to one folder per module, relative `data/`, read HFT zip, drop figures, rewrite Annex A to the zip; re-run 00→10; verify ≤10 MB.
6. (Anyone) Strip "unattended", "blueprint", "skeleton", "Professor's anchor/TA/S" from notebooks, report and deck; remove the "4–5 a day capacity" claim; add SHAP (or say why not) for M3/M7 to meet the brief's SHAP objective.
7. Keep v3.1 actions 5, 6 (Pravin's sensitivity tables), 8, 9; drop action 4's "Arg Code Guide as appendix" in favour of borrowing Arg's content; action 7 (this check) is done.
