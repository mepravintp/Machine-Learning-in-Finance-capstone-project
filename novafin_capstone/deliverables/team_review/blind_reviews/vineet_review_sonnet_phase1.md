# Independent audit of Vineet's folder (Phase 1, blind) - reviewer: Sonnet TA

Root: `S\repo2\vineet` (S = the scratchpad). Evidence = notebook outputs, saved CSV/JSON, my own re-runs. READMEs/report only used as claims to test.
Written before opening any Baseline v3.1 / Comparison / other-reviewer file.

## 0. Bottom line (Phase 1)

Vineet's folder is the most rigorous and the most complete of the four on method, validation and deliverables (11 executed notebooks with zero errors, 29 passing tests, a 40-page report with a Code Guide annex, a 17-slide pptx). Its headline numbers are arithmetically correct and computed from the handoff files. Its weak points are not technical but strategic and packaging: (a) half the money (50.5%) sits in Treasury bills and lending gets nothing, which is a thin answer to "grow the business"; (b) the equity sleeve (34.6% of capital, 48% of expected return) rests on an in-sample mean return that his own Module 5 says nobody can forecast; (c) the code depends on `nova_liquidity.csv`, which is not in the official data package, and on a data path outside his folder; (d) the flat `notebooks/` layout is not "one folder per module".

## 1. Module audit

Legend: Done = meets brief; Changed = done differently with stated reason; Partial; Missing. Paths relative to `repo2\vineet\`.

| Mod | Methods and validation (verified in notebook/CSV) | Models compared / chosen | Key metrics | Decision / business outcome | Brief |
|---|---|---|---|---|---|
| 0 Audit | Reproduces data audit; units decisions; `notebooks/00_*.ipynb` (10 code cells, 0 errors) | - | 8 files audited (incl. liquidity) | Locks assumptions (LGD 40%, funding 6.5%, hurdle 15%) | Done (but loads nova_liquidity.csv - out of package) |
| 1 Initiatives | Units correct: `strategic_initiatives` read in lakh (pipeline Rs 283.4 cr, Fund 30 = Rs 44.8 cr; checked `results/Module_01.../decision_summary.csv`). Repeated stratified 5-fold x10 CV (hold-out dropped as 36 obs cannot measure), permutation test, bootstrap, Monte Carlo 10,000 draws, 10-scenario flip test, selection-bias check (features picked after looking flagged ineligible: AUC 0.643 vs 0.559) | Base rate, logistic core-6, lasso, RF, GB (`model_comparison.csv`) | CV AUC 0.52-0.59; lasso chosen on log loss, permutation p=0.055 so decision uses 77% base rate; ML edge "weak" | NPV/eNPV with 50% failure loss; Fund 30 (44.8 cr) / Review 7 (10.2 cr) / Reject 143. Fund set has 6 recorded failures, disclosed; staged release | Done. SHAP + coefficients present. Honest finding: project-life assumption moves 37-83 decisions, success model 3-8 |
| 2 Credit | Loans correctly treated as rupees (book Rs 639.7 cr, 5,000 loans). 1,000-loan stratified hold-out untouched until step 7; 5-fold x10 CV on rest; calibration, KS, Brier, DeLong-type tests (`model_tests.csv`), band validation, stability by segment | Base rate, score alone, bank rate alone, logistic, lasso, splines, RF, XGB, +/- rate (`model_comparison.csv`) | CV AUC 0.727 (lasso) vs 0.694 bank rate; hold-out 0.743 vs 0.746 rate -> "ml_edge none" | PD for all 5,000 (`pd_output.csv`: Loan_ID, Predicted_PD, Risk_Category, out-of-fold or hold-out); ECL at LGD 40% (collateral LGD, 60%, lifetime as flips); price = funding + ECL + 15% on Basel capital; Approve 1,600 (Rs 118 cr) / Review 2,403 / Reject 997 | Done; PD categories used as brief with justification; SHAP in `shap_drivers.csv`. Approved book earns only Rs 0.66 cr |
| 3 Fraud | Time split (train ... test Jun-Aug 2026, 4,500 txns, 99 frauds), validation-chosen threshold, bootstrap CIs, quarter stability, flip test | Amount alone, logistic, splines, RF, XGB, class-weighted/SMOTE (shown to be uncalibrated), **Isolation Forest x4 feature sets** (`isolation_forest.csv`, best PR-AUC 0.063 vs supervised 0.128) | Spline PR-AUC 0.128, ROC 0.805; break-even PD = 500/10,500 = 4.76% | **Cost threshold done with Rs 10,000/Rs 500**; chosen policy: Amount >= Rs 24,700 rule, saves Rs 14.3 lakh/yr (CI 8.8-20.5); model costs Rs 1.16 lakh/yr more on test | Done on method; "Changed" on outcome: ML model not selected (ml_edge none). Rule is still a cost-minimising threshold; risk that a grader reads "no ML" |
| 4 Churn/CLV | Repeated CV, permutation test for AUC, log-loss gain vs base rate, backtest of lists | Base, logistic (+ratios), splines, RF, XGB, class weights; CLV linear / XGB / structural | Best AUC 0.54 (perm p 0.22); none beats 1.78% base rate; CLV R2 1.0 = exact formula of file's columns | Four groups produced (`groups.csv`); call top-1,000 by CLV; break-even save rate 20.4% | Done; honest null. CLV "regression" is a formula, not a learned model |
| 5 Equity | Monthly walk-forward with 21-day embargo (`walk_forward_folds.csv`, last label ends before test starts), look-ahead truncation test (largest change 0.0), Holm-adjusted IC tests | Hist mean, momentum, reversal, ridge, RF, XGB (+market series) | Mean rank IC -0.02 to +0.035, all Holm p=1.0; no top-5 beats equal weight net 10 bp (42 flip scenarios) | No ML stock-picking; equal weight | Done |
| 6 Portfolio | Gross and net-of-cost backtest Feb 2023-Aug 2026, Memmel/bootstrap tests vs equal weight, Holm | **Equal weight, Markowitz, ML top-5 (ridge/XGB), ML-Markowitz**, min-variance (+shrunk) all present (`performance.csv`) | Net Sharpe: EW 1.07, Markowitz 0.89, ML top-5 0.65-0.74; none beats EW (Holm 1.0) | Hold equal weight; stress loss 37% at corr 0.4 (file's own corr = 0.004) | Done (all three required portfolios) |
| 7 HFT | `Price_Move_Class.replace({"FLAT":"NO_MOVE"})` in code; `LEAKAGE=["Future_Return_100ms","Future_Price_100ms"]` used only for trade settlement, asserted out of 26 features; whole-day splits (14/3/3 days), look-ahead truncation test = 0.0 change, one-row-late test | Class priors, logistic OBI, logistic all, XGB, NN | Test log loss 0.908 vs priors 1.027 (-11.6%); AUC up/down 0.75; model never predicts NO_MOVE (disclosed) | Trading nets +0.59 bp after 3.5 bp fees (break-even 4.1 bp), thin books -> not funded; execution aid saves 1.31 bp/order | Done; leakage and FLAT handled correctly |
| 8 Derivatives | BS benchmark (RMSE 9.8, R2 0.998, bias t=0.54), train/validate/test, per-underlying holdout, learning curve, Greeks, VaR (file and corr 0.4), stress | BS, direct XGB, NN, BS+ridge, BS+XGB hybrids | Test RMSE: BS 9.54; XGB 12.7; NN 15.4; hybrids tie BS | BS kept; hedge: **assumed NovaFin wrote one of each option**: delta hedge deepens 2020-style loss to 128% of premium, delta+vega cuts to 17%; 90% put floor on equity (premium 1.85%, cost 0.89%/yr) | Done; the written-book assumption is not in the brief (see sec 3) |
| Extra liquidity | `nova_liquidity.csv` read in lakh; forecast comparison; 22-day gap bootstrap; stress A/B/C | naive, 20-day, all-days average (chosen), ridge, GB | RMSE 4.69 cr; none beats average | Reserve Rs 105 cr (freeze + 10% deposit run), LCR 1.01 | **Outside the package** (file not provided) - extra, but it feeds M9 |
| 9 Allocation | `linprog` on `handoff.read_handoffs()` (see sec 1.1) | LP risk-adjusted vs return-only | Rs 93.14 cr/yr, 9.31% | Rs 504.6 cr T-bills, 345.6 cr equity+90% put, 105 cr reserve, 44.8 cr initiatives, 0.03 cr options reserve; lending 0; HFT 0 | Done on process; allocation pattern is the risk (sec 3) |

### 1.1 Headline arithmetic (recomputed from `results/Module_09_Integrated_Allocation/*.csv` and handoffs)

| Claim | Recomputed | Verdict |
|---|---|---|
| Total Rs 1,000 cr | 504.567 + 345.6 + 105 + 44.8 + 0.0328 = 1,000.00 | OK |
| Expected Rs 93.1 cr / 9.3% | 32.80 + 44.31 + 6.83 + 9.22 - 0.01 = 93.14 | OK |
| Combined stress -Rs 0.6 cr | by-line: 30.27 + (-40.94) + 6.30 + 4.07 - 0.03 = -0.33; fraud-doubled row -0.25 -> -0.58 | OK, but the Board table total shows -0.33 (fraud row omitted), the stress table -0.58; small inconsistency to note |
| "Rs 50 cr at every line's 99% loss" | 41.37 + 5.15 + 2.52 + 0.53 + 0.03 = 49.60 | Arithmetic OK. It is the **sum of per-line 99% losses (perfect dependence)**, not a portfolio 99% VaR; call it "sum of line stresses" |
| Typed numbers? | Notebook 10 reads only handoffs. Hard-coded in notebook 10: `MARKET_FALL=25`, floor 10%, PD x1.5, hurdle 15% (config), stress limit 10%, 35%/3% caps | Mostly computed; stress scenario parameters are typed assumptions (acceptable, disclosed) |
| Reproducibility | I re-executed notebook 10 in a copy: all 5 output CSVs byte-identical to saved. Pytest: 29 passed | Verified |

Check on the LP: bounds respect capacity; equity alternatives share one 345.6 cr cap (<= 35% line cap 350); T-bills exempt from 35% cap (own rule). The "every non-T-bill line" feasible set is only 391 cr, so 50% T-bills is a product of the data + hurdle, not a choice.

## 2. Errors, leakage, look-ahead, overstated claims (found)

1. **Equity expected return 13.7% is in-sample.** Handoff note: "equal weight's mean daily return over the whole file x 261, less 0.1%". 261 (not 252) days inflates by ~3.4%. The same file's Module 5 shows momentum/ridge/historical-mean IC about zero (historical-mean IC -0.021). Equity (hedged) supplies Rs 44.3 of Rs 93.1 cr expected return. The score of the hedged line is `r - 0.15 x 11.97`; it beats T-bills (6.43) only while hedged r > ~8.2%, i.e. unhedged ~9.1% = ~1.4 s.e. below 13.7% (s.e. 3.28 in `handoff.json`). The "stable in every case" claim only tests -1 s.e.
2. **Vol inconsistency:** backtest vol 7.8% (stock correlation 0.004) vs put priced at 19.4% vol (correlation 0.4) vs stress at correlation 0.4. Conservative for the put and stress, but the Sharpe 1.07 shown to the Board is the uncorrelated artifact.
3. **"Today's book loses Rs 36.9 cr a year" (report 1.3, deck slide 5)** = income 24.2 - ECL 61.0 under the 12-month default reading (`portfolio_loss.csv`). His own Annex B says the lifetime reading makes it +Rs 1.0 cr and changes 38% of loan groups; the deck states the loss unconditionally. Overstated.
4. **M2 hold-out gain is nil** (0.743 vs bank rate 0.746) while the PD model is the base of ECL pricing; correctly labelled "none", but the Board deck's credit slide leads with a "decision", not with the fact that nothing beats the bank's own rate.
5. **Initiative capacity Rs 44.8 cr includes 6 known failures (Rs 8.5 cr)**; disclosed, mitigated by staged release.
6. **Lending priced at the hurdle by construction** (rate = funding + ECL + 15% on capital), then judged "at the margin" with 7.0-7.5% net return: the finding is partly circular (price chosen so lending just earns the hurdle on Basel capital but is evaluated on 100% capital charge). Lending enters at a 10% hurdle (`sensitivity.csv`: Rs 24.3 + 93.8 cr).
7. No leakage found: M7 target columns excluded and asserted; M5 label embargo; M3 time split with validation-chosen cut; M2 hold-out not touched; features chosen post hoc flagged ineligible in M1.
8. Double counting: none found (T-bills reserve and surplus both counted as liquid assets; equity excluded; operating decisions' savings not added to 93.1).
9. Minor: M4 CLV "regression" R2 = 1.0000 (exact formula) - fine but is not ML; M3 only 99 test frauds so the Rs 14.3 lakh saving CI is wide (8.8-20.5).

## 3. Reproducibility and packaging

| Item | Finding |
|---|---|
| Notebooks | 11 notebooks; 0 error outputs; all have saved outputs (counts: 9-71 outputs each) |
| Tests | `tests/` (4 files): `pytest -q` -> 29 passed in 7 s |
| Re-execution | Notebook 10 re-run in a copy (`review_vineet_tmp_sonnet\run`): identical CSVs. Notebook 01 also re-executed in the copy (7 min 9 s, 0 errors): decisions, NPV/IRR, Monte Carlo, p_success equal to 1e-15; model_comparison differs by <= 0.0007; coefficients differ only in row order of tied zeros. So reproducible with seed 42 given the data path (NOVAFIN_DATA) is set; README says a full run is ~20 min |
| Data dependency | `config.py`: `DATA = $NOVAFIN_DATA or ../novafin_capstone/data` - outside his folder; needs unzipped `nova_hft_orderbook.csv`; **needs `nova_liquidity.csv` (not in the 7-file package)** - notebooks 00, 09, 10 would fail on the official package |
| Layout | Flat `notebooks/00-10`, `results/Module_*`, `figures/Module_*`; NOT one folder per module. Notebooks use `sys.path.insert(0,"../src")` so moving them into module folders breaks imports unless paths are rewritten |
| Zip size (measured) | notebooks+src+tests+README+req = 5.5 MB; + results = 6.6 MB; + figures 14.5 MB (figures are already embedded in notebooks, so skip them). Report PDF 3.2 MB, deck pptx 0.2 MB: all under 10 MB |
| Code Guide | Yes: Annex A in the report (repo map, how to run, notebook table, handoff record, toolkit function reference) + Annex B (judgement calls) + Annex C (traps). It references a GitHub repo path (`mepravintp/...`, folder `vineet/`) |
| Report vs code | Spot-checked 12 headline numbers (93.1, 9.3%, 23.9% RAROC, 345.6, 44.8, 105, 504.6, 14.3 lakh, 1,600/2,403/997, 36.9, 215 cr outflow, 3.4x coverage): all match CSV/handoff. Report/deck render cleanly (Rs symbol OK in images) |

## 4. Brief-scope risks

| Risk | Evidence | Severity |
|---|---|---|
| Uses `nova_liquidity.csv` | Not in package; instructor clarification (per Arg's `project_docs/decisions.md`: CORRECTED brief removes "Forecast liquidity") makes it out of scope. It sets the Rs 105 cr reserve and LCR claims; code breaks without it | High for reproducibility; Medium for scoring (an extra, but could look like not following the brief) |
| Equity sleeve 34.6% | Hits the 35% line cap by capacity; 48% of expected return; return in-sample | Medium-High |
| Lending not funded; Board asks to "grow" | Lending 0%, digital banking/wealth not named; 50.5% in T-bills "staged"; only Rs 118 cr loans approved and they earn Rs 0.66 cr | High narrative risk |
| M3 amount rule over ML | ml_edge none; supervised + IF + cost threshold all delivered | Low-Medium |
| M8 written (short) book assumption | Brief only says "exposure to equity options"; results shown as % of premium | Medium; must be flagged as assumption on the slide |
| Brief wants brief categories | Allocation labels do not map to brief's list (Digital banking, Wealth management etc.); initiatives are not split by business unit | Medium |

## 5. Scores (1-5)

| Dimension | Vineet | Arg | Pratik | Pravin |
|---|---|---|---|---|
| Technically sound ML | **5** - baselines first, calibrated, class-weight/SMOTE shown wrong, 19 modules of tests (`model_tests.csv`) | **4** - many models incl LightGBM, DeLong, SHAP; fewer significance controls (0 bootstrap/Holm mentions) | **3** - RF/LightGBM/IF present, M3 balanced RF; shallow checks (0 bootstrap/Holm) | **4** - same family, permutation 43x, calibration; no bootstrap/Holm |
| Rigorous validation | **5** - time/day/hold-out splits, embargo, look-ahead tests, Holm, flip tests (124 mentions), reproducible | **4** - walk-forward, DeLong, reverse stress | **3** - splits present, little uncertainty quantification | **4** - permutation, walk-forward, flip 4 only |
| Financial reasoning | **5** - RAROC/hurdle, ECL pricing, put floor, written-book hedge, liquidity | **4** - status-quo comparison, put, staged lending release, growth path | **3** - Rs 300 cr retail lending at ROC 9.4% while HFT/hedge typed | **4** - lending + reserve + hedge buffer; some typed assumptions |
| Integrated decision-making | **4** - LP reads only handoffs (verified), sensitivity, stress; but 50% T-bills, lending 0, equity return in-sample | **4** - every brief category funded, staged release, 10% loss budget; 64% reserve too | **3** - M9 reads outputs but ROC/stress per line partly typed | **4** - LP/handoff, 63% reserve, lending small |
| Executive communication | **4** - 17-slide pptx + 40-page report; dense, strong "ml edge" table | **4** - 16-slide pptx, 40-page report + 18-page guide | **2** - no report or deck, only a guide PDF | **3** - report v2 24 pp; deck only DRAFT pdf/html (no pptx) |
| Brief compliance | **4** - all 9 modules, leakage/FLAT, IF + cost, 3 portfolios; flat layout, liquidity extra, external data path | **5** - per-module folders, instructor clarifications honoured, liquidity out of scope, data bundled | **3** - M5 and M6 merged, no deliverables, hard-coded paths to Colab Drive | **3** - same extra liquidity, no pptx, draft deck |
| **Total /30** | **27** | **25** | **17** | **22** |

(Arg's folder was dated 24 Nov; I verified structure, allocation CSV and report text but did not re-run its notebooks. Pravin's folder: I checked results, handoff and the units fix; not re-run.)

## 6. Verdict and must-fix list

**Base folder: Vineet's**, with fixes. Reasons: (1) only folder with a complete, verified end-to-end chain from data to Board table, with the numbers reproducing; (2) validation depth and honest null findings are well above the others; (3) complete deliverables (pptx, report with code guide) already exist. Arg is the credible alternative (cleaner packaging, bundled data, per-module folders, richer growth narrative); lift its per-module layout and its category mapping, not its base.

Must fix before 7 Dec (priority order):
1. **Make the code run on the official package**: remove `nova_liquidity.csv` as a hard dependency (or ship the CSV inside the zip and state why); read the HFT zip directly; point `DATA` at `./data` in the zip.
2. **Re-package one folder per module** (`module_01_...` with its notebook, results, figures; shared `novakit` in a common folder or per-module copy) and fix `sys.path`; keep the zip <= 10 MB (about 6.6 MB measured without figures).
3. **Re-frame the answer to "grow the business"**: map the Rs 1,000 cr to the brief's categories (Corporate/Retail lending, Digital banking, Equity, Derivatives hedging, Liquidity reserve), show the staged release of the Rs 505 cr bill holding with explicit triggers and the lending result at 10% hurdle in the deck's main table, not only in notes.
4. **Disclose the equity-return caveat**: state expected return is in-sample (use 252 days), give the break-even (~9% unhedged) and a sensitivity row for it on the slide.
5. **Correct two statements**: "Rs 50 cr at the 99% loss" -> "sum of line stress losses"; "today's book loses Rs 36.9 cr" -> "on the 12-month default reading; break-even on lifetime reading".
6. **Flag the written-book (short options) assumption** and the liquidity module as outside the package on the relevant slides; reconcile the -0.33 vs -0.58 stress totals.
7. Put names/credit and the GitHub path in the Code Guide in line with the zip layout; run a clean-environment dry run of 00-10 after step 1 (about 20 min).
