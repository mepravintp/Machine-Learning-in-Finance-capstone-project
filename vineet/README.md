# Vineet's NovaFin workspace

My version of every capstone module, built to the *NovaFin Capstone — Project Blueprint*. Module and folder names
match `novafin_capstone/`, so each module can be compared one-to-one and the best output chosen per module.

## Layout

```
vineet/
  src/novakit/     shared toolkit: every notebook imports it
    config.py      paths, data loading, seed 42, locked assumptions
    splits.py      repeated stratified CV, time split, whole-day blocks, monthly walk-forward with a gap
    evaluate.py    classification and regression metrics, calibration, cost curve, rank IC
    explain.py     coefficients, SHAP top drivers and individual cases
    finance.py     NPV, IRR, eNPV, ECL, CLV, Sharpe, drawdown, VaR, Black-Scholes, Greeks, implied vol, RAROC
    handoff.py     writes and reads each module's Module 9 record
  notebooks/       00_setup_and_data_audit … 10_allocation (run in order, from inside notebooks/)
  results/         results/<Module folder>/handoff.json and tables
  figures/         figures/<Module folder>/*.png
  tests/           toolkit tests
```

## Run

```bash
pip install -r requirements.txt
python -m pytest                 # from vineet/
jupyter lab notebooks/           # run 00 → 10 in order
```

Data is read from `../novafin_capstone/data/` and never copied or edited. To read it from somewhere else,
set `NOVAFIN_DATA` to the folder holding the CSVs.

**VS Code:** open the repo folder, open a notebook, and pick the `pml_env` kernel (Select Kernel, top right).
Notebooks run from their own folder, which is what `../src` assumes.

## Conventions

- Seed 42 everywhere; splits follow the blueprint (time split for transactions, whole days for the order book,
  monthly walk-forward with a 21-day gap for market data, repeated stratified CV for the rest).
- Every module ends with `handoff.write_handoff(...)`: business_line, capacity_cr, expected_return_pct,
  expected_loss_pct, capital_charge_pct, raroc_pct (computed, never typed), stress_loss_pct, ml_edge, evidence,
  key_risks. Notebook 10 builds the allocation from these files only.
- XGBoost stands in for LightGBM in Module 5.

## Status

| # | Notebook | Module | Status |
|---|---|---|---|
| 00 | 00_setup_and_data_audit | Data audit | Done: matches the blueprint's audit table, two refinements noted |
| 01 | 01_strategic_initiatives | 1 Strategic initiatives | Done: Fund 30 (₹44.8 cr), Review 7, Reject 143; handoff written |
| 02 | 02_credit_risk | 2 Credit risk | Done: Approve 1,600 (₹118.0 cr), Review 2,403, Reject 997; ml_edge none on the hold-out; handoff written |
| 03 | 03_fraud | 3 Fraud detection | Done: flag ₹24,700 and above, 4.4 alerts a day, saves ₹14.3 lakh a year; no model beats the rule (ml_edge none); handoff written |
| 04 | 04_churn_clv | 4 Churn and CLV | Done: call the 1,000 highest-CLV customers; no churn model beats the 1.78% base rate (ml_edge none); CLV is an exact formula; break-even save rate 20.4%; handoff written |
| 05 | 05_equity_returns | 5 Equity returns | Done: no forecast ranks the stocks (IC −0.02 to +0.04, Holm p 1.00); no top-5 portfolio beats equal weight net of costs (ml_edge none); predictions passed to 06 |
| 06 | 06_portfolio | 6 Portfolio optimisation | Done: hold equal weight; no optimiser or ML portfolio beats it gross or net (Holm p 1.00, 18 flip settings); stress loss 37% at correlation 0.4; capacity ₹346 cr; handoff written |
| 07 | 07_hft | 7 High-frequency order book | Done: logistic on 26 book features (log loss −11.6%, OBI does most); trading nets +0.59 bp after 3.5 bp fees (break-even 4.1 bp), capped by thin books: not funded; execution aid saves 1.31 bp per order (ml_edge validated, +0.03 bp over OBI); handoff written |
| 08 | 08_options | 8 Derivatives | Done: Black–Scholes prices within noise (RMSE ₹9.8, R² 0.998, no smile); no ML model beats it on test (direct XGBoost +₹3.2; hybrids tie; ml_edge none); written book: delta hedge alone deepens a 2020-style loss to 128% of premium, delta-vega cuts it to 17%; 90% put floor cuts the equity sleeve's 99% loss from 37% to 12% for 0.89% a year; handoff written |
| 09 | 09_liquidity_stress | Treasury: liquidity reserve | Done: file in ₹ lakh; ₹4.9 cr a day funded by wholesale money; no forecast beats the average (ml_edge none), the loan schedule nowcasts it; freeze + 10% run needs ₹215 cr over 30 days against a ₹114 cr buffer: ring-fence ₹105 cr; 20% run met by contingency; handoff written |
| 10 | 10_allocation | 9 Integrated allocation | Done: LP on the handoffs (risk-adjusted, 15% hurdle on unexpected stress): ₹346 cr equity with a 90% put floor, ₹45 cr initiatives, ₹105 cr liquidity reserve, ₹505 cr Treasury bills for staged deployment; ₹93 cr expected a year, about break-even in the combined stress year, ₹50 cr at every line's 99% loss; lending at the margin (in at a 10% hurdle); HFT not funded |

## Answer to the Board

Built by notebook 10's optimiser from the handoff files alone. The objective is risk-adjusted return: 15% hurdle on unexpected stress loss.

| Deploy | ₹ cr | Why |
|---|---|---|
| Equity sleeve (15 large caps, equal weight) with a 1-year 90% put floor | 346 | 12.8% expected after the floor; a 2020-style fall costs about 12%, not 37%; size capped by the least-traded stock |
| Strategic initiatives (30 projects) | 45 | 20.6% expected IRR net of failures |
| Liquidity reserve (Treasury bills) | 105 | Wholesale freeze plus a 10% deposit run in the worst month on record (LCR 1.0) |
| Options-book reserve | 0.03 | The written book's 2020-style loss after delta and vega hedging |
| Treasury bills, held for staged deployment | 505 | Nothing else in the data pays for its risk at a 15% hurdle |
| **Total** | **1,000** | **₹93 cr expected a year (9.3%); −₹0.6 cr in the combined stress year; ₹50 cr if every line hits its 99% loss** |

**Not funded.**
- **Lending:** priced at the hurdle, so 7.0–7.5% after expected losses when funded from capital. It enters at a 10% hurdle.
- **Unhedged equity:** the floor removes two-thirds of the stress loss for 0.9 points of return.
- **High-frequency trading:** 0.6 bp a trade after fees; its signal times NovaFin's own orders instead.

**ML edge.** Validated for the execution aid (Module 7) and weak for initiative success (Module 1). None elsewhere: simple, explainable rules and benchmarks won on held-out data.
