# Phase 2 - Adjudication of Baseline v3.1 (reviewer: Sonnet TA)

Document read: `novafin_capstone\deliverables\team_review\NovaFin_Team_Comparison_Baseline_v3.1.html` (opened only after Phase 1 was saved in `vineet_review_sonnet_phase1.md`). Written by Pravin's side; I treated it as a claim set and checked each against Vineet's saved outputs and my re-runs (notebook 10 and 01 re-executed in a copy: results identical to saved; pytest 29 passed).

## 1. Claim-by-claim

| # | Claim | Baseline v3.1 | My finding | Verdict |
|---|---|---|---|---|
| 1 | Recommended base | Vineet's folder (29/30) | Vineet 27, Arg 25, Pratik 17, Pravin 22 on my scale. Same ranking at the top, smaller gap to Arg is real: Arg wins on packaging and brief-compliance, Vineet on validation and deliverables | **Agree** on the pick; **disagree** on the points |
| 2 | "Most rigorous validation: Holm, flip, permutation, 10,000-draw MC, calibration, unit tests" | as stated | All verified: Holm 82 mentions, flip 124, bootstrap 69 in notebooks; MC 10,000 in M1; tests 29 pass; notebooks reproduce | **Agree** |
| 3 | "Integration built in: notebook 10 builds the allocation from handoffs alone" | stated | Verified: `read_handoffs()` feeds `linprog`; I reproduced all 5 M9 CSVs byte-for-byte. Only stress-scenario parameters (25% fall, 10% floor, PD x1.5) are typed | **Agree** |
| 4 | "Fewest corrections" | stated | Not supported. Open defects: code needs `nova_liquidity.csv` (notebooks 00, 09, 10) and `../novafin_capstone/data`; flat layout with `../src` paths; unlabelled overstatements (below); a 50% T-bill answer to "grow". Arg's package needs fewer structural fixes | **Partly** |
| 5 | "One notebook per module maps directly onto one folder per module; zip ~6.6 MB" | stated | Size correct (I measured 6.59 MB: notebooks+src+tests+results). But it is 11 flat notebooks, imports use `sys.path.insert(0,"../src")`; moving into module folders breaks them. Needs path rewrite and a rerun | **Partly** (size right, effort understated) |
| 6 | "Units in lakh, reserve 6.5%, put priced by BS, HFT fees 3.5 bp" | stated | Units verified (initiatives pipeline Rs 283.4 cr; loans rupees). Reserve 6.5%, BS put (premium 1.85%), 3.5 bp fees in `config.py`/handoffs | **Agree** |
| 7 | Vineet scorecard cells: ML 5, Validation 5, Fin 5, Integration 5, Exec 4, Brief 5 = 29 | stated | ML 5, Val 5, Fin 5 agree. Integration 4: the plan is 50.5% T-bills with lending 0, and equity return is in-sample (below). Brief 4: liquidity extra, flat layout, external data path. Exec 4 agree. Total 27 | **Partly** (-2) |
| 8 | Vineet "no separate Code Guide" | in Exec cell and action 4 | Factual error in spirit: his report is titled "Capstone report and code guide", Annex A (repo map, how to run, notebook table, handoff record, function reference), B (judgement calls), C (traps). Not a separate file, and thinner than Arg's 18-page guide, but it exists. Adding Arg's guide is optional enrichment, not a gap fix | **Disagree** (overstated gap) |
| 9 | Arg 28 (ML 5, Val 5, Exec 5, Brief 5) | stated | Arg's report lists DeLong/luck tests, calibration, walk-forward, but I found 0 bootstrap/Holm mentions in its report and its headline uses 15.6% equity / 6.8% reserve (baseline itself notes this). I score ML 4, Val 4, Exec 4, Brief 5 = 25. Arg's code zip is 12.3 MB before pruning (needs trimming) | **Partly** (-3) |
| 10 | Pratik 20 | stated | No report, no deck (only guide PDF); M5/M6 merged; fewer uncertainty controls. 17 | **Partly** (-3) |
| 11 | Pravin 22 (was 19) | stated | Units fix confirmed (commit 0d013db, pipeline Rs 283 cr, M9 8.6%). Deck is DRAFT pdf/html only; no pptx. I score 22 as well | **Agree** |
| 12 | M1: "Logistic core 6: CV AUC 0.590 vs base rate (p 0.055)" | table | Mixed up. p = 0.055 is the permutation p of the **lasso** (the rule-chosen model, AUC 0.559, log loss 0.5373). The core-6 logistic (AUC 0.590) has p = 0.035. The decision uses the 77% base rate because the chosen model failed | **Disagree** (factual slip) |
| 13 | M2: lasso CV AUC 0.727, hold-out 0.743, KS 0.35, slope 1.10, HL p 0.20 | table | Verified (`model_comparison.csv`, notebook text: slope 1.10, HL chi2 13.4 p 0.20 on hold-out). Omits that the bank's own rate scores 0.746 on the same hold-out, so ml_edge = none | **Agree** with omission |
| 14 | M3: spline AUC 0.805, PR-AUC 0.128 vs amount 0.113; IF PR-AUC 0.06; flag >= Rs 24,700, saves Rs 14.3 lakh (36%), model at 4.76% saves 33% | table | All verified (`model_comparison.csv`, `isolation_forest.csv`, `test_results.csv`) | **Agree** |
| 15 | M4-M8 figures (AUC 0.537 p 0.22; IC -0.011..+0.035; EW 14.9% Sharpe 1.07; accuracy 60.6 vs 60.1; BS RMSE 9.54 vs XGB 12.72; 128%->17%) | table | All verified against CSVs | **Agree** |
| 16 | "Written (short) book: Vineet and Pravin; Arg and Pratik long. Use Vineet's" | note | Vineet's assumption confirmed (`POS = -1.0`, premium Rs 19.4 lakh). Brief gives no side; it is an assumption and must be stated as such on the slide. Arg/Pratik/Pravin side not re-verified by me | **Agree**, add disclosure |
| 17 | Common basis: Vineet 8.4% (Rs 83.5 cr) = equity 346 x 10.7% + initiatives 44.8 x ~15.3% + 610 x 6.5% | M9 table | Arithmetic correct (37.0 + 6.9 + 39.6 = 83.5). The haircuts (equity 12.5% pre-put; initiatives 15.3% vs his 20.6%) are the reviewers' judgements, not in his code. I agree equity needs a haircut (13.7% is in-sample, 261 days, M5 has no skill; hedged return drops out of the LP if < ~8.2%), but 12.5% is still in-sample, and 15.3% for initiatives is unsourced | **Partly** |
| 18 | Vineet bad year "~ -Rs 6 cr; gross ~ Rs 41 cr" | M9 table | His own: -Rs 0.58 cr combined stress; Rs 49.6 cr sum of line 99% losses. Baseline values come from a different (harsher common) basis; fine if labelled | **Agree** if labelled |
| 19 | Baseline split sums to Rs 1,000 cr and its returns add (78.6 / 86.4; bad year +6.0) | M9 section 2 | Arithmetic correct: 250+45+17+5+8+675 = 1,000; 26.7+6.9+1.1+0+0+43.9 = 78.6; 32.1+9.2+1.2+43.9 = 86.4; -29.5+4.0+0.3-2.5+33.8 = +6.1 | **Agree** (arithmetic) |
| 20 | The split can be "reproduced by re-running notebook 10 with three constraints (equity <= 250, lending 17, HFT 5)" | note + action 1 | Not as an optimum. Under his own handoffs lending fails the 15% hurdle (enters only at 10%), HFT is "not funded" (0.59 bp net, capped by thin books) and a Rs 8 cr "hedge and model monitoring" line has no handoff (his options reserve is Rs 0.03 cr). Forcing these makes the LP a policy overlay, costs ~Rs 6.7 cr/yr of his Rs 93.1 cr and contradicts his module verdicts. It can be run, but must be shown as "LP optimum vs management overlay", otherwise the "computed, not typed" selling point is lost | **Disagree** as phrased |
| 21 | "Keep Rs 105 cr as policy floor; cite his liquidity test in an appendix" | v3.1 + action 3 | Right framing, but action 3 only relabels notebook 09. Notebook 00 loads the file and notebook 10 calls `load("liquidity")` for the worst day, so the code fails on the official 7-file package | **Partly** (misses the runtime break) |
| 22 | "Figures checked against saved results, not by re-running" | caveat | I did re-run 10 and 01: identical. This closes the caveat | **Agree**, now closed |
| 23 | Action 2: make data path self-contained | action | Correct, but also needs the unzipped HFT CSV and the liquidity decision | **Agree** (extend) |
| 24 | Action 7: optional independent check of Vineet | action | Done (this review) | Closed |

## 2. Factual errors and overstatements in v3.1

1. Vineet "no separate Code Guide" implies a missing deliverable; Annex A-C exist in his report.
2. M1 p-value attached to the wrong model (0.055 belongs to the lasso; core-6 logistic is 0.035).
3. "Fewest corrections" and "fits the form" understate packaging work (flat layout, path rewrite, liquidity dependency, data path).
4. Scorecard inflation: Arg 28 and Pratik 20 are 3 points above my evidence-based scores; Vineet 29 is 2 above.
5. Action 1 describes forcing constraints as reproducing the split; this conflicts with the integration claim made in the same document (it scores Vineet 5 on "LP reads handoffs" then proposes overriding the LP).
6. "Hedge and model monitoring Rs 8 cr" appears without a source in any handoff.
7. Common-basis haircuts (12.5% equity, 15.3% initiatives) are presented next to model outputs but are not reproducible from his code.

## 3. Things v3.1 missed

1. **Runtime dependency on `nova_liquidity.csv`** in notebooks 00, 09, 10 (fails on official data); only the labelling was addressed.
2. **Overstatements inside Vineet's own deliverables** that should be fixed whichever plan is chosen: "today's book loses Rs 36.9 cr a year" (true only under the 12-month default reading; break-even on lifetime reading); "Rs 50 cr at every line's 99% loss" is a sum of line stresses (perfect dependence), not a portfolio VaR; stress table total -0.58 vs Board table -0.33 (fraud row).
3. **Equity break-even**: hedged equity beats T-bills only while hedged return > ~8.2% (unhedged ~9.1%, ~1.4 s.e. below 13.7%; s.e. 3.28). The "stable in every case" sensitivity only goes to -1 s.e.
4. **Rewriting cost**: Vineet's 40-page report and 17-slide deck repeat the M9 numbers (exec summary, section 13, Annex B, slides 1-3, 17). Changing the split means regenerating all of them plus keeping the story that "ML edge is none in 8 of 9 modules" consistent with a Rs 5 cr HFT pilot.
5. The Code Guide references the GitHub path `mepravintp/...`, folder `vineet/`; must match the zip layout.
6. M2 slide should lead with "bank's own rate ranks as well as the model (0.746 vs 0.743 on hold-out)".

## 4. Should the recommendation and action list stand?

**Recommendation: stands** (Vineet's folder as base, Arg as second source for packaging, Code Guide depth and the hedge comparison). Reasons: verified reproducibility, deepest validation, complete pptx + report already built. If the packaging fixes (below) cannot be done by about 5 Dec, Arg is the lower-risk fallback; the margin is two points, not a gap.

**Action list: change as follows.**

| # | Baseline action | Change |
|---|---|---|
| 1 | Re-run notebook 10 with equity <= 250, lending 17, HFT 5 and quote the output | Keep only if shown as a second column "management overlay" beside the LP optimum (Rs 93.1 cr) with the cost of the overlay (~Rs 6.7 cr/yr) and the reason (Board wants growth). Source the Rs 8 cr hedge line or drop it. Do not claim the overlay is the LP result. Alternative that needs far less rewriting: keep his optimum as the plan and present lending/HFT as triggered tranches from the Rs 505 cr bill holding (already in his deck) |
| 2 | Self-contained data path | Extend: bundle or auto-unzip HFT, decide on liquidity file (ship it with a "supplementary" label or wrap notebooks 00/09/10 in a presence check), set `NOVAFIN_DATA` default to `./data` |
| 3 | Label liquidity notebook supplementary | Also make notebook 10 run without it (fallback to the Rs 105 cr policy floor as a parameter) |
| new | Re-package one folder per module | `module_01_...` ... `module_09_...` each with notebook, results, figures; shared `novakit` placed beside; fix `sys.path`; rerun all (about 20 min); keep zip < 10 MB (6.6 MB base) |
| 4 | Add Arg's Code Guide | Keep as optional appendix; do not describe Vineet's as missing |
| new | Correct the three overstatements (36.9 cr, 49.6 cr "99%", -0.58/-0.33) and add the equity-return caveat and 8.2% break-even to the deck | |
| new | Fix v3.1 text: M1 p-value, Code Guide statement, scorecard cells | |
| 5-6, 8-9 | Pratik VaR backtest, Pravin merge/tables, Kshitij, final build | Stand. Pravin should not add Rs-scale items he has not resolved (options x100) into the base |
| 7 | Optional blind check | Done; see this file and phase 1 |

## 5. Scores side by side

| | Vineet | Arg | Pratik | Pravin |
|---|---|---|---|---|
| Baseline v3.1 | 29 | 28 | 20 | 22 |
| This review | 27 | 25 | 17 | 22 |
