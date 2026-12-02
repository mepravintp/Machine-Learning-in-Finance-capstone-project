# Vineet folder audit — Phase 1 (blind)

Reviewer: independent TA review (Opus). Written before opening any team-review or comparison file.
V = `S\repo2\vineet`. Evidence = code, saved notebook outputs, results CSV/JSON, my own re-runs. Working files: `S\review_vineet_tmp\`.

## 0. What I verified myself

| Check | Result | Evidence |
|---|---|---|
| Toolkit tests | **29 passed** (4.6 s), run on a copy | `review_vineet_tmp\run\vineet` |
| Saved notebooks 00–10 | All code cells executed in order (1..n), **0 error outputs**, figures embedded | `review_vineet_tmp\dumps\*.txt` |
| Reproducibility | Re-executed **09_liquidity_stress** and **10_allocation** in a copy: all M9 outputs and the liquidity handoff byte-identical; one CSV differs at 1e-12 (float noise) | `review_vineet_tmp\run\vineet\executed\` |
| M9 typed vs computed | Notebook 10 reads only `results/*/handoff.json` (`handoff.read_handoffs`); `raroc_pct` computed in `handoff.make_line`. No line numbers typed. **Exception:** the combined-stress shocks (market −25%, PD×1.5, floor = 10% + premium) are typed in notebook 10, and notebook 10 reloads `nova_liquidity.csv` directly | `notebooks/10_allocation.ipynb` cells 4, 10 |
| Headline arithmetic | 6.825 + 9.224 + 44.306 + 32.797 − 0.012 = **₹93.14 cr (9.31%)** ✓; combined stress lines −0.33 + fraud −0.25 = **−₹0.58 cr** ✓; Σ stress = **₹49.60 cr** ✓ | `results/Module_09_Integrated_Allocation/board_allocation.csv`, `stress_test.csv` |
| Units | Initiatives & liquidity in ₹ lakh (÷100 → cr); loans, customers, transactions in rupees (column context: ₹9 lakh median income) ✓ | `src/novakit/config.py`; nb 00 cell 19 |

## 1. Module-by-module

| Module | Methods & validation | Chosen / key metrics | Decision & business outcome | Brief compliance |
|---|---|---|---|---|
| M1 Initiatives | EDA (6 views + 2 checks); base rate → logistic/lasso → RF/GBM on 10×5 repeated CV; permutation test; SHAP + bootstrap coefficients; NPV/IRR (rate = Interest_Rate + 3/5/8 risk premium, 5-yr life); eNPV (brief form + 50%-loss variant); 10k Monte Carlo; flip test | Lasso AUC ~0.56–0.59, permutation p = 0.055 → **base rate 77% used** (ml_edge weak) | Fund 30 (₹44.8 cr), Review 7 (₹10.2 cr), Reject 143; eNPV ₹11.5 cr; finance assumptions move 37–83 decisions vs model 3–8 | **Done** (lakh ✓). eNPV decision uses a variant, brief form also reported |
| M2 Credit | 1,000-loan untouched hold-out; 16 features, rate excluded; lasso vs splines/RF/XGB with Nadeau–Bengio corrected tests; sign check; calibration (slope 1.02/1.10, HL p 0.65/0.20); SHAP vs XGB; bands tested; Basel one-factor MC (20k) | Lasso 12 cols, CV AUC 0.728, hold-out 0.743; ml_edge **none** vs bank's own rate on hold-out (−0.002 AUC) | Approve 1,600 (₹118 cr), Review 2,403, Reject 997, priced at funding + EL + 15% on Basel capital; ECL ₹61 cr (9.5%) | **Done**; bands justified, ECL with LGD sensitivity |
| M3 Fraud | Time split 70/15/15; leak-checked behaviour features; logistic/splines/RF/XGB, class weights & SMOTE inside folds; **Isolation Forest** (4 input sets) + overlap + hybrid; **cost threshold ₹10,000/₹500** swept on validation, test once | Splines-8 calibrated (val PR-AUC 0.12); IF PR-AUC 0.063 vs 0.128; rule ≥ ₹24,700 beats model on test by ₹1.16 lakh/yr | Deploy amount rule: 4.4 alerts/day, recall 54%, saves ₹14.3 lakh/yr (8.8–20.5) | **Done** (supervised + IF + cost threshold all present). Deployed policy is a rule, not ML — evidence-based, but must be framed as "ML-calibrated threshold" |
| M4 Churn/CLV | Power calc (min AUC 0.561); 5 models + permutation (200) + best-of-5 null; CLV formula recovered exactly; 4 groups tested; 10k random-list back-test; save-rate flip; pilot power | Best AUC 0.537 (p 0.22) → base rate; CLV structural model error ₹0.003 | Call top-1,000 by CLV; net −₹0.1 lakh face / +₹17.8 lakh lifetime | **Done** (Task 3 groups reported but declared uninformative) |
| M5 Equity | Look-ahead test; walk-forward 43 months, 21-day gap; 7 forecasts incl. ridge/RF/XGB; IC + Holm; top-5 portfolios vs EW & 10k random; 42-cell flip | IC −0.021…+0.035, Holm p 1.00; ml_edge none | Hold EW | **Done** (XGBoost substitutes LightGBM, stated) |
| M6 Portfolio | **EW, min-var (sample/LW), Markowitz max-Sharpe, ML top-5 ×2, ML Markowitz ×2**; daily backtest, 10/50 bp; Jobson–Korkie–Memmel + bootstrap + Holm; 18-setting flip; ρ=0.4 stress; capacity | EW net Sharpe 1.07, none beats it (Holm 1.00); 99% 1-yr loss 37.4% at ρ 0.4; capacity ₹345.6 cr | Equal-weight sleeve | **Done** (all three required portfolios) |
| M7 HFT | FLAT→NO_MOVE (code line 49); **Future_Return/Future_Price excluded and asserted** (cell 11); whole-day split 14/3/3; look-ahead test; priors/OBI-logit/full logit/XGB/MLP; 3 cost layers incl. 3.5 bp fees; depth walk; one-row-late decay; execution aid | Logit-26 −11.6% log loss vs priors; test acc 60.6%; trading +0.59 bp/trade after fees (break-even 4.1 bp); execution aid 1.31 bp/order (+0.03 over OBI) | No HFT desk; execution aid (ml_edge "validated", economically tiny) | **Done**; leakage and FLAT handled correctly |
| M8 Derivatives | BS recomputed (≤₹0.27); no-arb checks; IV smile check; direct XGB/NN + BS hybrids; noise floor, learning curve, underlying hold-out, ML deltas; Greeks, full-reval VaR, crash stresses; put floor | BS test RMSE 9.54; XGB +3.18; hybrids tie; ml_edge none | BS pricing; delta+vega hedge; 90% put floor on sleeve (cost 0.89%/yr, 99% loss 37%→12%) | **Done**. "NovaFin wrote the book" is an assumption (brief says only "exposure") |
| Extra: Liquidity | Uses **nova_liquidity.csv**; walk-forward forecasts vs baselines; 22-day bootstrap; LCR-style scenarios | ml_edge none; reserve ₹105 cr | Ring-fence ₹105 cr | **Out of package** (brief lists 7 files; file not included) — see §3 |
| M9 Allocation | LP (`linprog`) on handoffs: max net return − 15% × unexpected stress; caps 35%/3%, stress ≤10%, liquidity floor; 10 sensitivities; return-only contrast; combined stress year | ₹93.1 cr (9.3%); stress −₹0.6 cr; ₹49.6 cr at 99% | Equity+floor 345.6, initiatives 44.8, reserve 105, options reserve 0.03, T-bills 504.6 | **Partial**: computed and auditable, but categories not mapped to the Board's list; lending/digital/wealth/HFT get 0 |

### Errors, overstatements and weak points found

| # | Issue | Severity | Evidence |
|---|---|---|---|
| E1 | **RAROC 23.9% "on the capital actually charged … against a 15% hurdle" is inflated.** Numerator includes ₹39.6 cr of T-bill income whose capital charge is 0. Lines that actually use charged capital earn ₹53.5 cr on ₹390.4 cr = **13.7% — below the 15% hurdle quoted beside it** | High (headline on deck slide 2, report §1.2) | nb 10 cell 5 `summarise()`; my recomputation |
| E2 | **Lending capital treatment is inconsistent.** M2 prices loans to earn 15% on *Basel* capital (6.5% of book, deposit-funded); M9 charges 100%/75% of the book and funds loans from the ₹1,000 cr. That switch is what pushes lending out (retail score 6.40 vs T-bill 6.43; corporate 6.33 — a 0.03–0.10 pt knife-edge). Report labels the 100%/75% charges "Brief" — **the brief gives no capital charges** | High (drives "lending not funded") | `results/Module_02_Credit_Risk/handoff.json` notes; report p.9 assumptions table; brief.txt |
| E3 | **Equity sleeve (34.6%) rests on a sample mean.** Floored score 11.02 vs T-bill 6.43 → sleeve drops out if expected return is **1.4 s.e. (≈4.6 pts) lower**. Expected return 13.7% is the mean of a synthetic, zero-correlation file (s.e. 3.3%). Only a 1-s.e. case was tested | Medium | handoffs M06/M08; my calc |
| E4 | **"Stable in all ten cases" overstated:** "2008 fall" shocks only the unfunded unhedged line; "LGD 60%" only worsens already-unfunded lending → tautologically stable. No sensitivity to put-floor vol/price, correlation, T-bill rate | Medium | nb 10 cell 6 |
| E5 | Liquidity coverage "3.4×" counts the ₹505 cr bills that are earmarked for staged deployment; coverage falls as they are deployed | Low | `stress_test.csv` |
| E6 | Initiatives' "₹9.2 cr a year" is the IRR of 5-yr flows (years 4–5 assumed), not annual income; stressed IRR 7.25% drops the line entirely | Low (disclosed) | M01 handoff |
| E7 | Notebook prose artefacts: "Decision (taken while working unattended)" ×35, "blueprint", "skeleton", "Professor's anchor S5/TA9" — meaningless/odd to a grader; report also cites "Blueprint", "professor (S7)", "TA9" | Medium (presentation) | md dumps; report p.9, p.29 |
| E8 | Deck: "4.4 alerts/day within today's capacity of 4–5 a day" — no capacity figure exists in the data | Low | deck p.6 |
| — | No leakage, look-ahead or double counting found in M1–M8. M9 equity alternatives correctly share one capacity constraint | — | nb 10 cell 5 |

## 2. Reproducibility & packaging

| Item | Finding |
|---|---|
| Tests | 29/29 pass |
| Saved outputs | All 11 notebooks executed, no errors; 09 and 10 reproduce exactly |
| Data path | `config.DATA = ../novafin_capstone/data` (env `NOVAFIN_DATA` override). HFT read as unzipped CSV, not the packaged `.zip`. Notebooks **00, 09, 10 crash without `nova_liquidity.csv`** |
| Runtime | ~20 min end to end (report A.2) |
| Zip estimate (deflate-9) | notebooks + src + tests + README + req = **5.5 MB**; + results = **6.6 MB** ✓ (≤10 MB); + figures = 14.5 MB ✗ (figures already embedded in notebooks — drop them) |
| "One folder per module" | **Not met**: flat `notebooks/` + shared `src/novakit`. Restructure needed (Module_0X folders each with its notebook and results; shared toolkit at root; fix `sys.path`) |
| Report & Code Guide | Report PDF 40 pp, 3.2 MB ✓; Code Guide = Annex A (map, how to run, notebook outputs, handoff schema, function reference) ✓. Annex A points to a GitHub folder, not the zip layout — must be rewritten after restructuring |
| Deck | PPTX 0.2 MB / PDF 0.4 MB, 17 slides ✓ |
| Figures vs code | Spot-checked M1, M2, M3, M6, M7, M8, M9 report numbers against results CSVs: all match |

## 3. Brief-scope risks

| Risk | Assessment |
|---|---|
| `nova_liquidity.csv` | Brief's package = 7 files; liquidity is **not** in it. Vineet's ₹105 cr reserve, the "3.4× coverage" and notebook 10 depend on it; report says "the professor referred to liquidity data (S7)". If the grader has only the package, 00/09/10 fail. Must be made optional with a stated-assumption fallback, and labelled supplementary |
| Equity 34.6% | Defensible only with the floor and only within ~1.4 s.e. of the sample mean; 35% cap is self-imposed. Disclose break-even explicitly |
| Lending not funded vs "grow the business" | Biggest strategic exposure: the Board asked how ML helps **grow**; answer puts ₹0 into lending, digital, wealth and parks 61% in T-bills (reserve + 505). Root cause is E2, not the data. Fix: deposit-funded lending with Basel capital (≈₹8 cr capital behind ₹118 cr approved book; Review book repriced as staged tranche) and map initiatives to Board categories |
| M3 rule over ML | Evidence-based (rule beats model on validation and test), and supervised + IF + cost threshold are all delivered. Low risk if framed as "the cost-optimal threshold learned from data is an amount cut" |
| M8 written book | Assumption; results shown as % of premium and long book noted as mirror. Low risk; state it on the slide |

## 4. Scores (1–5)

Alternatives checked lighter (structure, all-notebook execution scan, key code for M3/M7/M9, M9 outputs, deliverables).

| Criterion | Vineet | Arg | Pratik | Pravin |
|---|---|---|---|---|
| Technically sound ML | **5** — baselines first, calibrated probs, leakage asserts, look-ahead tests | 4 — per-task notebooks, leak guard, IF, SHAP; executed clean | 3 — sound but generic (class-weighted RF then threshold search; SHAP) | 3 — reasonable; simplified methods by design |
| Rigorous validation | **5** — hold-out, permutation, Holm, Memmel, bootstrap, flip tests | 4 — day splits, tuning/test once, seed audit | 2 — single splits, few tests | 3 — time/day splits, fewer significance tests |
| Financial reasoning | 4 — excellent per module (Basel MC, put floor, fees); E1/E2 at M9 | 4 — repricing logic, put, status-quo comparison | 2 — M9 ROC/stress typed (equity 12%, HFT 8%); HFT ignores STT | 3 — HFT ₹10 cr pilot at 0% return; 0.5 bp fees |
| Integrated decision-making | 4 — computed LP from handoffs, combined stress; but 61% bills, no growth path | 4 — computed from module outputs, Board categories, staged growth path; still 64% securities | 3 — LP but typed inputs; funds ₹307 cr lending | 3 — LP, categories mapped; 63% reserve |
| Executive communication | 4 — clear report + deck; E1, E7 hurt | 4 — full report, code guide, pptx; very long | 1 — no report or deck | 3 — report v2 (24 pp), deck still DRAFT |
| Brief compliance | 3 — all tasks; liquidity file, not one-folder-per-module, no category map, "Brief" mis-attribution | 4 — CORRECTED brief + instructor clarifications, liquidity excluded, per-module folders; code zip ≈11.8 MB needs pruning | 3 — 7 in-scope files, all modules; deliverables missing | 3 — all modules; uses liquidity file; flat layout |
| **Total /30** | **25** | **24** | **14** | **18** |

## 5. Verdict

**Use Vineet's folder as the submission base** — conditionally. Decisive reasons:
1. Strongest and most verifiable analytics: every module has a pre-registered rule, held-out test and decision; tests pass; outputs reproduce exactly; M9 is computed from handoffs.
2. Packaging-ready core: code + results zip ≈ 6.6 MB; complete report with Code Guide annex, and a board deck.
3. Its weaknesses are concentrated in M9 framing and scope, fixable in days; Arg is a close second whose brief alignment (liquidity out of scope, Board categories, growth path) should be borrowed.

### Must-fix before 7 Dec (priority order)
1. **Liquidity scope:** make 09 optional; in 10 fall back to a stated-assumption reserve when the file is absent; label as supplementary in report/deck; delete "professor referred to liquidity data".
2. **Lending/growth:** fix E2 — fund approved loans on Basel capital (deposit-funded) or show that variant as the recommendation; add a staged lending/Review tranche; map every rupee to the Board's categories (initiatives by business unit → digital, wealth, SME, risk analytics).
3. **Correct RAROC** (E1): report 13.7% on charged capital (or exclude T-bills from both sides); remove "against a 15% hurdle" framing.
4. **Package**: one folder per module, shared toolkit, relative `data/` path, read the HFT `.zip`, drop `figures/`, rewrite Annex A to the zip layout; re-run 00→10 and re-check ≤10 MB.
5. **Sensitivities**: add equity-return break-even (1.4 s.e.), put-floor vol, correlation; drop tautological "stable in all ten".
6. **Clean text**: remove "taken while working unattended", "blueprint", "skeleton", "Professor's anchor/TA/S" codes; fix "Brief" attribution of capital charges and line limits; remove "today's capacity 4–5 a day".
7. Frame M3 as ML-derived cost threshold; state the written-book assumption on the M8 slide.
