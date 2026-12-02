# NovaFin capstone: independent review, PHASE 1 (blind)

Reviewer: Sonnet (TA role). Written before opening any team_review file, any *Teammate_Approaches_Comparison*, *Team_Code_Review*, *Final_Group_Recommendation* or independent_review_* file. All numbers below were read from saved CSV/JSON/notebook outputs or recomputed by me (scripts in the scratchpad: chk1-4.py, engine.py, plans.py).

Paths: `R` = scratchpad\repo. Arg = `R\Arg`, Pratik = `R\pratik`, Pravin = `R\novafin_capstone`, Vineet = `R\vineet`. Kshitij: **Pending (nothing submitted)**.

---
## 0. Headline findings

1. **Vineet has submitted a skeleton, not a solution.** Only `00_setup_and_data_audit` has outputs (R\vineet\notebooks\00_...ipynb). Notebooks 01-10 are markdown plans with zero text outputs (digest check: 0 outputs in 01-09), no `results/`, no `figures/`; the README status table says "Skeleton" for 01-10. The `src/novakit` toolkit + 4 test files are real and good design, but there is no model, metric, allocation or deliverable. Score as Missing for M1-M9.
2. **Pravin's Module 9 rests on a units error against the brief.** The brief says money is INR lakh unless column context says otherwise. `strategic_initiatives.csv` has Initial_Investment 31-296 per initiative; whole pipeline = 28,345 lakh = **₹283.4 cr** (Arg `key_numbers.json`: capacity 283.45; Pratik: "Money in the data is in ₹ lakh... ÷100 gives ₹ crore"; Vineet audit: "pipeline ₹283 cr"). Pravin's `initiatives.json` states `"units": "assumed INR crore"`, so his pipeline is ₹28,345 cr, his Fund list is "₹3,004 cr" (really ₹30.0 cr) and his M9 puts **₹487.3 cr** into five initiatives (1075, 1062, 1041, 1149, 1038) that cost **₹4.87 cr** in the brief's units. Those five lines earn ₹114 of his ₹164.7 cr/yr (69%). Corrected, his plan earns ~7.8% not 16.5% (section 4).
3. **Headline M9 returns are not comparable.** Submitted: Pravin 16.5% (₹164.7 cr), Pratik 9.4% (₹93.9 cr), Arg 9.2% (₹91.8 cr). On a common set of asset assumptions every plan lands at **6.9-8.0%** (Pravin corrected 7.8%, Arg 8.0%, Pratik 6.9-7.1%), versus 6.5% for putting everything in the reserve. The gaps in headline come from different return assumptions, not different allocations (except Pravin's unit error).
4. **"Bad-year" numbers use three different definitions.** Arg: whole-year result with each line's income inside it (-₹5.1 cr). Pravin and Pratik: a gross stress loss (₹116 cr / ₹79.4 cr) and then a "net of expected return" figure that adds the full-year expected income back, including income on lines that just crashed (Pravin "+₹48.7 cr", Pratik "+₹14.5 cr"). That double counts and flatters both.
5. **Deliverables**: Arg has Final Report (PDF, md), Code Guide (PDF, md) and a 16-slide Board deck (.pptx) in `R\Arg\final_deliverables\`. Pravin has Report v2 (24 pp PDF/HTML) + Board deck DRAFT (PDF/HTML) in the local project `deliverables\` (dated 10 Nov, not in the scratchpad snapshot of his member repo). Pratik has a "Notebook and Model Choice Guide" PDF and notebooks only: no Detailed Report and no Board presentation found. Vineet: none.

---
## 1. Per-module comparison (evidence-based)

Legend: Done / Changed (departs from brief, justified or not) / Partial / Missing.

### M1 Strategic initiatives
| | Arg | Pravin | Pratik | Vineet |
|---|---|---|---|---|
| Validation | repeated CV (multiple rounds), shuffle-label test; `task2\key_numbers.json` | 5-fold x10 repeated CV, out-of-fold P | 5-fold x10 repeated CV, OOF P | plan only |
| Models | Baseline, Lasso, Logistic, Tree, RF, XGB, LightGBM | 3-driver logistic, full logistic, RF, GB | Logistic, RF, XGB | - |
| Best | **Lasso** ROC-AUC 0.578 +/-0.08, Brier 0.1804 (baseline 0.179); shuffled-label p=0.168 (not distinguishable from luck) | 3-driver logistic CV AUC 0.625 (OOF 0.615, KS 0.234, PR-AUC 0.85); full logistic 0.559, RF 0.446, GB 0.503. Drivers chosen on the same data, mild optimism | Logistic 0.545 (OOF 0.574); RF 0.458, XGB 0.493 | - |
| SHAP/explain | SHAP lasso+RF, odds ratios, waterfalls (`task2\10c_*`) | SHAP + coefficients; top: Risk_Rating_Low, growth, ROI | coefficients + SHAP | - |
| Honest conclusion | success barely predictable | same | same | - |
| NPV method | 3-yr NPV at Interest_Rate + 5-yr payback test; eNPV = P x NPV; failure returns no cash | 5-yr life (yr 4-5 = yr 3), 12%, loss-on-failure 30/50/70% | 5-yr life, Interest_Rate + 2/4/6% premium, **ENPV = P x NPV** (failure costs nothing: optimistic) | plan only |
| Decision | Fund 2 (₹3.2 cr: 1075, 1062) / Review 38 (₹62.9 cr) / Reject 140 | Fund 21 / Review 18 / Reject 141 | Fund 45 (₹67.3 cr) / Review 20 / Reject 115 | - |
| Units | **lakh, correct** | **"assumed crore": wrong by 100x** (Fund "₹3,004 cr") | lakh, correct | audit says ₹283 cr (correct) |
| Brief status | Done | Changed (units) | Done | Missing |

Recomputed on one basis (my `engine.py`: Pravin's out-of-fold P, 12%, 5-yr life, failure = no cash): expected annual return Arg's 33-set 12.1%, Pratik's Fund 9.0% (his own claim 16.3%), Pravin's Fund-21 15.3%, my strict-eNPV>0 list 15.3% (26 initiatives, ₹40.9 cr). 3-yr-life downside is negative for every set (-1.3% to -7.2%), so everything hinges on the invented years 4-5.

### M2 Credit risk
| | Arg | Pravin | Pratik | Vineet |
|---|---|---|---|---|
| Models | Interest_Rate champion, Credit_Score ref, Lasso, Logistic, Tree, RF, LightGBM | Logistic, RF, GB | Logistic, RF, XGB | - |
| CV / test | Lasso CV AUC 0.731, KS 0.363, Brier 0.141; test AUC 0.7415, KS 0.382, Gini 0.483; champion (rate alone) AUC 0.702; DeLong p 0.065 | CV 0.729 (RF 0.706, GB 0.702), test 0.746, KS 0.35, calib gap 0.008 | test AUC 0.740, KS 0.382, PR-AUC 0.418, Brier 0.140 | - |
| Leakage | Interest_Rate excluded from challengers (rate is 72% explained by fundamentals) | Interest_Rate kept; with/without test shown | kept, noted | - |
| PD bands | brief's Low<5/Med/High/VH>30, tested (actual 3.2/9.3/20.5/42.7%) | **own A<10/B/C/D>35**, reason: Low band holds 7% of loans | brief's bands, tested (3.2/9.7/20.9/43.8%) | - |
| ECL | PD x 40% x EAD = ₹63.0 cr vs actual ₹62.7 cr; calibration 4 tests pass | ₹62.9 cr (9.8%) | ₹62.9 cr (9.83%) + collateral LGD sensitivity ₹30.9 cr | - |
| Decision rule | Approve 2,934 (₹285.9 cr, EL 5.45%) / Review 1,045 / Reject 1,021 (PD>30%); interest>EL test, size >=₹33.3 lakh and collateral -> Review | Approve 836 (₹68 cr, PD<11%, EL 2.8%) / Review 815 / Reject 3,349 (PD>=35%) | Approve 2,278 (₹201.8 cr, PD<15%, EL 3.77%) / Review 1,714 / Reject 1,008 | - |
| SHAP | yes | yes | yes (waterfall reason codes) | - |
| Status | Done (most rigorous) | Done; Reject 67% of book is very tight; bands Changed | Done | Missing |

Lending economics (my recompute from loans CSV + each member's PD, unlevered, annual EL = PD x 40%, bad = PD x2, LGD 60%): approved set earns Arg 3.3% (bad -7.6%), Pratik 4.4% (-3.1%), Pravin 5.5% (-0.1%). **None beats a 6.5% reserve.** Only loans with rate - EL >= 6% (239 loans, ₹17.1 cr) beat it: 6.7%, bad +1.9%.
Note on annualisation: Arg tests default vs term (flat 19-21%, `docs\decisions.md` M2-05) and treats PD x LGD as annual. Pratik/Pravin spread ECL over 0.55 x term, which lowers the annual loss and flatters lending; the data does not support it.

### M3 Fraud
| | Arg | Pravin | Pratik |
|---|---|---|---|
| Split | time-based train/test (test used once) | time 60/20/20 | time 60/20/20 |
| Models | Logistic/Lasso/Tree/RF/LightGBM x feature sets; Isolation Forest (2 versions) | LR, RF, GB, IF, amount-ratio rule | LR(+SMOTE), RF, XGB, IF |
| Chosen, test | LightGBM: PR-AUC 0.124, ROC 0.815 (amount alone 0.103/0.787); IF PR 0.075, ROC 0.72 | RF: PR 0.142, ROC 0.805 (GB 0.127/0.808; IF 0.044/0.62) | RF balanced: PR 0.125, ROC 0.792; IF ROC 0.717 |
| Threshold vs 500/10,500 = 4.76% | **calibrated** model, threshold 4.76% (sweep 7.1% gives identical cost); 79 alerts/1,000; saving 38.2% | RF is class-weighted, so 4.8% would flag 99% and cost more than no model (₹29.0 lakh vs ₹14.4 lakh); validation-chosen 0.534; saving 37.6%; recall 51%, precision 16% | same logic; verifies on calibrated logistic: optimum 5.9% vs 4.76% theory; chosen 0.486; saving 35%, recall 47%, alerts 7% |
| Explainability | SHAP (88% from strong inputs) | SHAP, top: Log_Ratio, Log_Amount | SHAP |
| Status | Done | Done | Done |

All three agree: amount and amount/historical-average are the only strong signals (single-feature AUC 0.79); supervised beats Isolation Forest. Arg's approach (calibrate, then use the cost-ratio threshold) is the cleaner governance story; Pravin/Pratik reach the same economics via validation search.

### M4 Customers
All three: churn has no signal (89 churners = 1.78%; Arg best AUC 0.49-0.50, broad-search LightGBM 0.56 with shuffle p=0.20; Pravin CV 0.49-0.51; Pratik 0.498). All three detect that `Estimated_CLV` is an exact linear formula (4% income + 3% balance + 1.8% investment + 1.2% loans - ₹5,000/complaint; Arg rule max gap 0.5%; Pratik R2 0.99996). Targeting for 1,000 contacts:
- Arg: 4 groups (Priority 278, Protect 722, Low-cost 1,854, Maintain 2,146); recommended list = high-CLV groups, reaches 14 of 89 churners, 42% of CLV; "no churn model, run a randomised test first".
- Pravin: 4 groups, list by EVaR = P(churn) x CLV; ₹0.95 cr of churned value reached vs ₹0.31 cr random; campaign net ₹22.8 lakh (30% save rate, ₹1,500/call assumed).
- Pratik: 4 groups (Protect 1,935, Maintain 2,065, Priority 565, Low-cost 435); top-1,000 by EVaR covers ₹24.7 cr CLV (2.5x random).
Status: Done by all three. Caveat common to all: with AUC 0.5 the EVaR list is really a high-CLV list.

### M5 Equity returns / M6 Portfolio
| | Arg | Pravin | Pratik |
|---|---|---|---|
| M5 models | zero, past avg, Linear, Ridge, RF, LightGBM (monthly, 43 test months) | Ridge, GB, RF, momentum (walk-forward) | hist mean, Ridge, RF, LightGBM |
| Rank IC | Ridge 0.004 (p 0.93); RF -0.049; no model beats shuffle | Ridge 0.056 (t 1.2), GB 0.014, RF 0.004 | Ridge -0.040 (t -1.0), RF -0.009, LGBM -0.019 |
| Top-5 portfolio | 8-19% annual, none beats luck range (p>=0.40) | GB 20.4% / Sh 1.03; Ridge 17.2% | ML top-5 6.6%, Sharpe 0.05 |
| M6 equal weight | CAGR 15.6%, vol 7.8%, Sharpe 1.06 (rf 6.8%), MaxDD -4.3% | 16.1%, vol 6.3%, Sharpe 1.30 | 15.0%, vol 7.6%, Sharpe 1.02 |
| Markowitz / ML | 16.6% (Sh 0.80) / 10.6% (Sh 0.36) | 8.4% (Sh 0.15) / ML tilt 18.2% (Sh 1.43, p=0.16) | 14.1% (Sh 0.62) / 9.9% |
| Risk | VaR95 1d 0.76%, VaR95 1m 1.98%; crash -20%; real-market vol 19% vs data 7.8% flagged | crisis monthly VaR99 5% -> 30% | VaR99 1d 1.13%, ES 1.20% |
| Choice | Equal weight | Equal weight | Equal weight |
Status: Done by all three. Same conclusion: ML adds no significant value; equal-weight is the core. Data vol (7-8%) is far below real equity vol (Arg quantifies 19%); every expected-return number is from ~3.5 years of synthetic data.

### M7 HFT
Leakage: all three exclude Future_Return_100ms and Future_Price_100ms (Arg `m07_data.py` LEAKAGE_COLUMNS; Pravin hft.json "leakage columns excluded"; Pratik cell 3). FLAT=NO_MOVE handled by all.
| | Arg | Pravin | Pratik |
|---|---|---|---|
| Split | by day (84,054/18,070/17,876 rows) | 12/4/4 days | 14/3/3 days |
| Models / test | LR AUC 0.791, F1 0.440, acc 0.606; OBI alone AUC 0.781, F1 0.437; RF, LGBM equal | LR/RF/GB macro-F1 0.438-0.440, acc 0.60; **sign-of-OBI rule 0.441 on validation** | LR/RF/LGBM acc 0.605, F1 0.440 |
| Signal | cost-aware rule, spread + **3.5 bp charges**; 1,473 test trades, ₹700/trade (₹10.3 lakh total); dies at +1 bp | theta 0.55, spread + 0.5 bp: 3,812 trades/day, 1.65 bp net, ₹6.3 lakh/day; costs x2 or 1-event delay -> negative | theta 0.55: 1.68 bp net, hit 0.756, ~₹1.6 cr/yr; edge gone at 2.25x costs |
| Verdict | time own orders now (₹1,315 per ₹1 cr, p=0.001); trading = measured pilot | pilot, planning return 0% | ₹10 cr pilot, 8% ROC |
Finding common to all: the ML model barely beats a one-line OBI rule; profit disappears with modest cost or latency stress. Pravin reports annualised daily Sharpe of 447 (artefact; ignore). Arg's cost basis is the most conservative; Pratik's 8% ROC and ₹1.6 cr/yr is not supported by his own stress.

### M8 Derivatives
All three: Black-Scholes reproduces supplied price (max diff ₹0.27), no ML beats BS out of sample. Test RMSE: BS Arg 10.15 / Pratik 10.15 (identical split) / Pravin 9.48 (his split); hybrid residual ML 10.35 / 10.39 / 10.32; direct LightGBM 13.6 / 13.6 / 12.7; Ridge/NN worse. Hedging: Arg compares A-D hedges, picks C (delta + half vega, cuts 1-in-100 bad day 45%; book ₹19.4 lakh); Pratik delta hedge only (book ₹19.4 lakh); Pravin scales the book to "short 100 of each option" (so ₹19.4 cr), VaR1d99 ₹0.28 cr -> ₹0.06 cr, which sizes his ₹19.9 cr hedge buffer. The x100 scale is an unsupported assumption. Status: Done by all; Arg most complete on Greeks and stress.

### Extra liquidity work (outside the brief's data package)
`nova_liquidity.csv` is not among the brief's 7 data files. Arg records an instructor clarification that it is out of scope (`R\Arg\project_docs\decisions.md` P-03/P-04, clarifications 3 and 5) and does not analyse it; reserve is a stated 10% floor. Pravin builds notebook 09 on it (1,187 30-day windows, stress scenarios A/B/C, reserve ₹175 cr = scenario B shortfall ₹172 cr; forecasting Ridge ~ 20-day average). Treat as optional/extra: methodologically fine, but it is the only evidence for the ₹175 cr reserve and it sits outside the package. Pratik: 10% policy floor. Vineet: audits it, no analysis.

### M9 Integrated allocation (as submitted)
| ₹ cr | Arg | Pravin | Pratik |
|---|---|---|---|
| Liquidity reserve | 638.0 (63.8%) | 175.0 | 344.0 |
| Equity | 300.0 (+ put in hedging) | 250.0 | 250.0 |
| Initiatives | 51.4 (33 initiatives, in lakh units) | **487.3** (units error) | 67.0 |
| Lending (loans) | ~0 now (₹285.9 cr of reserve earmarked, release when re-priced) | 57.8 | 307.0 |
| HFT | 5.0 | 10.0 | 10.0 |
| Hedging / derivatives | 17.1 (incl. Risk Analytics init. 11.5, put 5.4) | 19.9 | 12.0 |
| Analytics programme | - | - | 10.0 |
| Own expected return | 9.18% (₹91.8 cr) | 16.47% (₹164.7 cr) | 9.39% (₹93.9 cr) |
| Own stress | -5.1 (total-year result, all at once) | 116.0 gross loss; "+48.7 net" | 79.4 gross (7.9%); "14.5 net" |
Constraints: Arg equity <=30%, reserve >=10%, bad-year budget ₹100 cr; Pravin reserve >=175, category <=30%, initiatives <=50%, equity <=25%, stress <=15%; Pratik reserve >=10%, category <=30%, equity <=25%, HFT <=₹20 cr, stress <=8%.
Optimiser: Arg ranking + lambda sweep (all give same answer: `key_numbers.json` optimiser table); Pravin greedy ranking within limits; Pratik linprog, then management overlay (₹10 cr HFT pilot).

Soundness issues:
- **Pravin**: units (above); lending capital = loans x 12.5% x **4 origination cycles** (max 45.8/16.5 cr) though loans run 12-60 months; lending ROE formula uses 8x leverage on a 0.5% spread; equity return 13.3% unhedged with -25% shock; hedge buffer from x100 option scaling; HFT stress 50%; stress netting double counts; reserve from out-of-package file.
- **Pratik**: lending ₹307 cr of capital at 12% capital ratio supports ~₹2,560 cr of loans = 4x the whole existing book (₹640 cr) and 12.7x the capital his own approved book needs (₹201.8 cr x 12% = ₹24 cr). It assumes every loan can be repriced to break-even + 1 pt with no volume loss (his own sensitivity: if not repriced, lending goes to 0). ENPV with no failure loss. HFT 8% ROC contradicts his stress. ₹10 cr fraud/retention programme at 10% has no evidence (measured savings ~₹0.15 cr/yr fraud + ₹0.23 cr campaign).
- **Arg**: 64% of capital parked at 6.8% is conservative but evidence-driven; equity return 15.6% is the unhaircut backtest of 43 synthetic months (he gives range 8.6-22.6%); lending base case has no cost of funds (shown as sensitivity); initiative returns count Review-list initiatives "after review"; HFT charges 3.5 bp are an assumption. Plan adds only ₹23.8 cr/yr over all-in-securities (his own table: 68.0 vs 91.8), which he states.

---
## 2. Deliverables and compliance summary

| Item | Arg | Pravin | Pratik | Vineet |
|---|---|---|---|---|
| Detailed Report + Code Guide | Final_Report.pdf/md + Code_Guide.pdf/md | Report v2 (24 pp) in local `deliverables\`; Module Guide | "Notebook and Model Choice Guide" PDF only; README | none |
| Board presentation | 16-slide .pptx | Deck DRAFT (PDF/HTML, 10 Nov) | none | none |
| Notebooks run with outputs | yes | yes (11) | yes (8) | 1 of 11 |
| Data leakage handled | yes (M7 explicit; M2 rate excluded) | yes | yes | n/a |
| Units | correct | **wrong for M1/M9** | correct | audit correct |
| SHAP | M1, M2, M3 | M1, M2, M3 (+M5, M8 mention) | M1, M2, M3, M7 | - |
| Governance/limits/risks | yes, governance.csv | yes | yes (m9_controls.csv) | design only |

---
## 3. Common-basis assumption set (used to re-state every plan)

| Asset | Base | Downside | Upside | Common-stress-year total return | Basis |
|---|---|---|---|---|---|
| Liquidity reserve | 6.5% | 5.0% | 6.8% | +5.0% (rates fall) | Pravin/Pratik 6.5%, Arg 6.8% risk-free |
| Equity, unhedged (equal-weight 15) | 12.5% | 6.0% | 15.6% | -20% | backtests 15-16% (43 months); Pratik haircut 12%, Pravin 13.3%, Arg range 8.6-22.6% |
| Equity with 90% 1-yr put | 10.7% | 4.2% | 13.8% | -11.8% | Arg: put costs ₹5.43 cr on ₹300 cr = 1.81%; loss capped at 10% + premium |
| Initiatives (set specific) | see sets | 3-yr life only | all succeed | P minus 15 pts | my engine.py |
| Lending, approved set, today's price, 1:1 funding | 3.3-5.5% | ~0.5% | - | PD x2, LGD 60%: -7.6% to -0.1% | recomputed from loans CSV |
| Selective lending (rate - EL >= 6%) | 6.7% | 4.0% | 6.7% | +1.9% | recomputed |
| HFT pilot | 0% | -5% | +8% | -50% | Pravin/Arg 0%, Pratik 8% |
Bad-year definition used for ALL plans: **total-year result in one combined scenario** (equity crash, rates fall to 5%, initiative success -15 pts, PD x2 and LGD 60%, HFT pilot -50%); each line's income is inside its result, so **income is netted exactly once**. "Gross loss" = sum of losing lines only.

---
## 4. M9 like-for-like (arithmetic; ₹ cr, per year)

Line contribution = allocation x common return. Base / Downside / Upside / Bad-year total.

**Arg** (reserve 638.03, equity+put 300, initiatives 51.41, HFT 5, other 5.56):
Base = 638.03x6.5% 41.47 + 300x10.69% 32.07 + 51.41x12.05% 6.19 + 0 = **79.7 (8.0%)**. Bad = 638.03x5% 31.9 - 300x11.8% 35.4 + 51.41x6.42% 3.3 - 5x50% 2.5 = **-2.7** (gross loss 37.9, income 35.2). Down 41.9 (4.2%), up 94.3 (9.4%). His own: 91.8 / -5.1.

**Pravin as submitted lines** (equity 250, initiatives 487.33, reserve 175, loans 57.76, hedge buffer 19.91, HFT 10): even with common returns Base = 31.25 + 487.33x23.09% 112.5 + 11.4 + 3.2 - 0.8 = **157.6 (15.8%)**. The initiatives line is infeasible: pipeline in brief units is ₹283 cr and his Fund list ₹30 cr.
**Pravin units-corrected** (initiatives capped at ₹4.87 cr for his five; 482.46 moved to reserve at 6.5%): Base = 31.25 + 4.87x23.09% 1.12 + 657.46x6.5% 42.73 + 3.18 - 0.76 = **77.5 (7.8%)**. Bad = -50.0 (equity -20%) + 0.78 + 32.9 - 0.1 - 9.96 - 5.0 = **-31.4** (gross loss 65.0, income 33.7). Down 47.8, up 89.0. (His own: 164.7 / gross 116 / "+48.7".)

**Pratik** (reserve 344, equity+put 250, initiatives 67.3, loans 307, HFT 10, programme 10, hedging cash 12): Base = 22.36 + 26.72 + 6.02 + 13.48 (307 x 4.39%) + 0 + 0.4 = **69.0 (6.9%)**. Bad = 17.2 - 29.5 + 2.5 - 9.6 - 5.0 = **-24.4**. If lending is capped at his approved book ₹202 cr (excess to reserve): Base **71.2 (7.1%)**, bad **-15.9**. His own: 93.9 / gross 79.4 / "14.5 net".

**All in reserve**: 65.0 (6.5%), down 50.0, up 68.0, bad +50.0.

| Plan | Own headline | Common base | Common down | Common up | Bad-year total | Gross loss | Income netted? (own) |
|---|---|---|---|---|---|---|---|
| Arg | 9.2% (91.8) | 8.0% (79.7) | 4.2% (41.9) | 9.4% (94.3) | -2.7 | -37.9 | yes, once |
| Pravin as submitted | 16.5% (164.7) | 15.8%* | 5.1% | 18.7% | +21.7* | -65.0 | netted twice (adds E[R] back) |
| Pravin units-corrected | n/a | 7.8% (77.5) | 4.8% (47.8) | 8.9% (89.0) | -31.4 | -65.0 | - |
| Pratik as submitted | 9.4% (93.9) | 6.9% (69.0) | 2.2% (22.3) | 8.3% (82.9) | -24.4 | -44.1 | netted twice |
| Pratik lending capped | n/a | 7.1% (71.2) | 2.8% (27.6) | 8.6% (85.5) | -15.9 | -40.8 | - |
| Vineet | none | - | - | - | - | - | - |
| All in reserve | - | 6.5% (65.0) | 5.0% | 6.8% | +50.0 | 0 | - |
*infeasible: depends on the unit error.

Interpretation: after putting the plans on one basis, no member's allocation creates more than ~1.5 points over the reserve; Arg and corrected Pravin have the same base return, Arg has by far the smaller tail (-2.7 vs -31) because it buys the put and holds a large reserve. All numbers carry the weakness that the equity, initiative and HFT evidence is synthetic and short.

---
## 5. Reviewer benchmark

### Best approach per module (code base)
| Module | Recommended approach | Code base |
|---|---|---|
| M1 | NPV/payback/hurdle rules drive the decision (model AUC 0.58-0.63 is not significantly above chance, Arg shuffle p=0.17); logistic/lasso only as a screen; units in lakh; failure returns nothing; present eNPV and 3-yr vs 5-yr sensitivity | **Arg** (units, shuffle test, payback and sensitivity) with Pravin's repeated-CV/SHAP presentation |
| M2 | Logistic/lasso PD (AUC ~0.74), Interest_Rate excluded or tested, brief's bands justified by test, interest-vs-EL rule with size and collateral flags, calibration 4-test | **Arg** (decision file with reasons), Pratik for the simplest explainable notebook |
| M3 | Calibrate then apply 4.76% line; also report validation-searched threshold; supervised > Isolation Forest | **Arg** (calibrated line); Pravin's cost-per-policy table as evidence |
| M4 | No churn model; CLV from formula; contact list by CLV x base churn; randomised pilot | Arg (shuffle test) + Pravin (lifetime CLV and campaign value) |
| M5/M6 | Equal weight; report ML as non-significant; haircut returns, flag 7-8% data vol vs ~19% real | **Arg** (luck ranges, real-vol caveat), Pravin's walk-forward cost table |
| M7 | Time own orders; signal as pilot; OBI baseline; cost basis >= 1.5-3.5 bp; no Sharpe on daily P&L | **Arg** (conservative costs, delay/charges sensitivity) |
| M8 | Black-Scholes; no ML; hedge C (delta + half vega) with stress table | **Arg**; Pratik for brevity |
| M9 | see below; units in lakh; one bad-year definition; capacity limited by data | **Arg's framework** (staged release, reserve earmark) with the equity haircut and returns on common basis |
| Deliverables | Arg's report/code guide/deck as the base; Pravin's two-page-per-module Story/Method layout is a good board format | Arg + Pravin |

### Recommended ₹1,000 crore split
| Line | ₹ cr | Base return | ₹ cr/yr | Bad-year (total) | Notes |
|---|---|---|---|---|---|
| Liquidity reserve (T-bills / G-secs ladder) | 679 | 6.5% | 44.1 | +34.0 | floor ₹175 cr (Pravin scenario B, flagged as extra data) and >=10%; ₹100 cr earmarked for step-ups below |
| Equity: equal-weight 15 stocks + 90% 1-yr put | 250 | 10.7% | 26.7 | -29.5 | 25% cap; step to ₹300 cr after 6 months of live tracking (from earmark) |
| Strategic initiatives: 26 with eNPV>0 (failure = no cash), staged | 41 | 15.3% | 6.3 | +3.7 | Wealth 13.4, Digital 10.0, Payments 6.1, Risk Analytics 5.7, Corporate 3.5, SME 2.2; tranche release |
| Selective lending: loans with rate - EL >= 6% at today's price (239 loans) | 17 | 6.7% | 1.1 | +0.3 | growth beyond this only if re-pricing to required rate is proven (earmarked reserve) |
| HFT pilot (execution timing needs no capital) | 5 | 0% | 0 | -2.5 | stop rule; scale only if net positive at +1 bp costs |
| Option-book hedge C, fraud-rule and model monitoring budget | 8 | n/a | 0 | 0 | opex-like |
| **Total** | **1,000** | **7.8%** | **78.3** | **+6.0** | |
Range: **downside 4.4% (₹44.3 cr), base 7.8% (₹78.3 cr), upside 9.1% (₹91.2 cr)**. Common stress year: total result +₹6.0 cr; gross loss ₹32.0 cr (equity 29.5, HFT 2.5), 3.2% of capital. Arithmetic: base 44.14+26.72+6.29+1.13 = 78.28. Down: 33.95+10.48-0.52+0.68-0.25 = 44.3. Up: 46.17+34.5+9.04+1.13+0.4 = 91.2. Bad: 33.95-29.5+3.7+0.32-2.5 = 6.0.
Value over doing nothing: +₹13.3 cr/yr base for ₹32 cr of gross tail loss. Honest message to the Board: the evidence supports deploying only ~₹320 cr productively; the rest should wait for triggers.

### Key risks and actions
1. All return evidence is synthetic and short (43 months equity, 20 HFT days, 180 initiatives with 3 years of cash flow). Action: haircut, stage, re-validate quarterly.
2. Initiative value depends on years 4-5 cash flows that are not in the data (3-yr life: every set negative). Action: stage-gates, stop rule at 2 missed quarters.
3. Lending below hurdle at current prices. Action: reprice test on 301 under-priced Review loans (Arg: +1 pt would fix) before releasing earmarked capital.
4. Equity concentration and crash. Action: put hedge, VaR limit, drawdown stop -10%.
5. Model governance: success model, HFT and churn models have no demonstrable skill; do not use for automated decisions.
6. Units and definitions: lakh vs crore; one bad-year definition.
7. Kshitij's module(s) pending; Vineet needs execution of 01-10.

Files: R\Arg\module_09_capital_allocation\outputs\key_numbers.json, FINAL_M9_allocation.csv; R\novafin_capstone\results\Module_09_Integrated_Allocation\allocation.json; R\pratik\outputs\m9_final_allocation.csv; scratchpad\engine.py, plans.py, chk1-4.py (recomputes).
