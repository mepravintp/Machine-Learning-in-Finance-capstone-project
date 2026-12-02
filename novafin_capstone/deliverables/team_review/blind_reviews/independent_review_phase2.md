# NovaFin capstone: independent review, Phase 2 (adjudication)

Documents read only after Phase 1 was on disk. They sit under `c:\Users\pravi\PG IITB\Machine Learning in Finance\capstone project solution\novafin_capstone\deliverables\team_review\`:
- **A** = `Arg_Teammate_Approaches_Comparison.pdf`, written by Arg ("ours")
- **P** = `NovaFin_Team_Code_Review.html`, Pravin's side
- **F** = `NovaFin_Final_Group_Recommendation.html`, the current proposed position, Pravin's side; it adopts Arg's plan

Text extracts are in `scratchpad\ext\p2_*.txt`. The like-for-like arithmetic is in `scratchpad\tools\lfl.py`, and Phase 1 is in `scratchpad\independent_review_phase1.md`.

## 1. Claim-by-claim adjudication

| # | Topic | Arg's comparison (A) | Pravin's review / final (P / F) | Independent finding (evidence) | Verdict |
|---|---|---|---|---|---|
| 1 | ML verdicts, M1–M8 | Same for all three finished folders | Same | They match in every module (Phase 1 §1) | **Agree** |
| 2 | Vineet | Not complete | Incomplete | Only nb 00 has outputs. A toolkit plus tests exist. | **Agree** |
| 3 | Pravin's initiative units | Read as crore, 100x too large. "Material". | P and F agree | `initiatives.json` says "assumed INR crore", while the README says lakh. Pravin's own nb 09 uses the scale argument for lakh, so the logic is inconsistent. | **Agree** |
| 4 | Pravin corrected M9 | ≈ ₹83.1 cr (8.3%), gross ≈ ₹89.1 cr | F uses Arg's figure | My figure on common assumptions is **₹81.1 cr (8.1%)**, gross ₹85.5 cr, bad-year P&L −₹42.8 cr | **Agree** (small difference in assumptions) |
| 5 | Liquidity layer | Extra work, not a breach. ₹100 cr floor. | Appendix only. ₹175 cr as a sensitivity. | nova_liquidity.csv is outside the 7-file package. Arg cites an instructor clarification. | **Agree** |
| 6 | Deliverables | Pratik has no report or deck. Pravin's deck is a draft. | F adds the same | Verified: `pratik\` has only a model guide, and `deliverables\NovaFin_Board_Presentation_DRAFT.pdf` is a draft | **Agree** |
| 7 | **SHAP in Arg M7** | "SHAP in M1–3 and M7" | P said M1–M3 only. **F "corrects" this to "Arg's M7 notebooks contain SHAP"** | A word-boundary search for `shap` in `Arg\module_07_hft\**` returns **zero** hits. The M7 drivers are logistic coefficients and odds multipliers (`outputs\task1\model_drivers.csv`). SHAP appears only in Arg M1–M3. | **Disagree with A and F. P was right.** Coefficients are acceptable for a logistic model, but the claim is factually false. |
| 8 | **M1 base horizon** | Arg's NPV is "3-yr, data only" | F: "base case = Arg's 3-year, data-only NPV, so M1 feeds M9 consistently" | Arg's M9 initiative figures (₹51.4 cr, ≈13.7%) are "IRR over the 5-year payback limit … **years 4–5 assumed equal to year 3**" (`Arg\module_01...\outputs\task3\module9_inputs.csv`; decisions M1-24). On a strict 3-year basis only 8 of 180 have NPV > 0, and Arg funds only ₹3.2 cr. | **Disagree.** M9 already relies on the 5-year extension. Make 5 years the base and 3 years the sensitivity, as P proposed. |
| 9 | Pravin's ENPV formula | "Changed" (adds a loss-on-failure term), minor | F: headline P x NPV, loss-on-failure as a sensitivity | The brief says "approximate NPV and expected NPV". A loss term is a defensible refinement. | **Agree** |
| 10 | Pratik's lending | Counted at 9.4% repriced, about 1.7% today. Corrected ≈ ₹85.1 cr. | F accepts | Also, ₹307 cr of capital at 12% supports about ₹2,560 cr of loans, **12.7x** the ₹202 cr approved book in the file. Both documents miss this capacity issue. | **Agree, plus a gap** |
| 11 | Bad-year comparison | Gross loss: Arg 37.5, Pratik 79.4, Pravin 116 | P compared Arg's net −5.1 with others' gross. F flags it. | (a) Arg's 37.5 = the sum of *negative line results* (`FINAL_M9_allocation.csv`): 0.06 + 0.06 + 0.84 + 30 + 0.5 + 6.05. It already includes the put floor and the −20% crash, against Pravin's −25%. (b) **Neither document says that Pravin's +₹48.7 cr and Pratik's +₹14.5 cr "net" figures add the *full base-year return* on top of the stress loss**, which double-counts income. On one definition (bad-year return replaces base), the bad-year P&L is: Arg +0.4, Pratik −75.8, Pravin −122.4 (crore) / −42.8 (corrected). | **Partly.** The ranking holds. The definitions are still not uniform, and the double count is missed. |
| 12 | **"Arg earns the most on a like-for-like basis"** | ₹91.8 vs ≈85.1 vs ≈83.1 | F's Summary repeats it | **This is not like-for-like.** Arg's own line keeps 15.6% equity (backtest CAGR) and a 6.8% reserve. The others are restated on their own 12% / 13.3% equity and 6.5% reserve. On common assumptions (equity 13.3%, reserve 6.5%, put 1.81%, lending 9%/−20%): **Arg ₹82.6 cr / bad year +0.4; Pratik with lending moved to the reserve ₹80.2 cr / +5.6 (gross 37.2 vs Arg 41.1); Pravin corrected ₹81.1 / −42.8.** The plans are within ₹2.5 cr of each other, and Arg's edge is the extra ₹50 cr of equity. F's own sensitivity (equity 12% gives ₹81.0 cr) is already below its corrected Pratik figure (₹85.1 cr). | **Disagree.** Arg's plan is as good as, and as safe as, the corrected Pratik plan, not clearly better. |
| 13 | Pravin's "middle path" (₹250 cr lending now) | n/a (A: "the ideas add no return") | P proposed it. F drops it as dominated (≈ ₹87.2 cr, gross ≈ ₹72 cr). | Lending at today's prices earns below the hurdle (Arg 3.3% unlevered; Pravin a 0.56% spread). Deploying ₹250 cr before repricing is proven adds risk. "Dominated" depends on Arg's assumption that repriced loans earn *exactly* 6.8%. At Pratik's 9.4% it gains about ₹6 cr. | **Agree with dropping it.** The reasoning is right; the dominance is conditional. |
| 14 | Equity headline | 15.6% (43 synthetic months) | P: haircut to 12%. F: headline 15.6%, with 12% / 8.6% as sensitivities. | The long-run average stock return is 13.3% (`portfolio.json`). The synthetic cross-stock correlation is ≈ 0, so EW volatility of 6–8% understates real risk (Arg's own real-correlation vol is 19.4%). About half of the plan's profit is equity. | **Disagree with F.** The headline should be about 13%, with 15.6% as the upside. |
| 15 | 64% reserve in Year 1 | Judgement risk; the release plan answers it | P: may look under-deployed. F: keep it, with the first release test at end of Q2 Y1. | It is robust, but the Board asked "how to *grow*". The Q2 test is a good fix. A pre-authorised first tranche makes it concrete. | **Partly** |
| 16 | M8 book direction | Note only | F: long, one unit each | The data does not specify a position. Two of three members assume long. Pravin's short 100-lot book drives ₹19.9 cr of M9 capital with no data basis. | **Agree** |
| 17 | M2 thresholds | Arg's six-factor rule; reject at PD > 30% | P and F: adopt Arg's rule. Pravin's 11% / 35% rejects 67%. | Verified: Pravin approves 836 and rejects 3,349 (`credit.json`). This is over-restrictive for "lend more". | **Agree** |
| 18 | M3 threshold | Calibrated 4.76% | Same headline. Class-weighted RF cut-offs are "valid but harder to explain". | Verified: Pravin's RF at 4.8% flags 5,923 of 6,000, so its scores are uncalibrated. The savings are similar (35–38%). | **Agree** |
| 19 | M7 cost robustness | Arg's rule "turns loss-making if costs are 1 bp higher" (A §5) | **P's text: Arg's rule "stayed positive at +1 bp"**. P's own table says "1 bp extra cost → loss". | Arg's `key_numbers` at 4.5 bp: [+0.73, −4.42] lakh. That is break-even to a loss, not robust. | **Disagree with P's text.** It is internally inconsistent. |
| 20 | Kshitij | Not mentioned | Pending | Nothing submitted | **Agree (F)** |

## 2. Factual errors and biased framing

**In Arg's comparison (A)**
- False: "SHAP in M1–3 and **M7**" for Arg. M7 uses coefficients only.
- Biased: "On a like-for-like basis it earns the most … with the smallest risk". Arg's own optimistic assumptions (equity 15.6%, reserve 6.8%) are applied to Arg alone, so the advantage disappears on common assumptions (row 12).
- Biased: the key-assumption column says Arg's plan relies on "None beyond the brief". In fact it rests on a 5-year cash extension (years 4–5 = year 3), the 15.6% backtest equity return, 6.8% G-sec yield, the put priced at 19.4% vol, and repriced loans earning exactly the hurdle.
- Self-serving: "integrating the others … no gain; no change to Arg's files is needed". Pravin's 3/5/7-year sensitivity and the ₹ stress tables are real improvements in rigour, even if they add no return.
- Fair points it makes well: the units defect; Pratik's lending capacity; Pravin's 67% rejection; the "+₹49 cr after the year's income" label for Pravin (though it does not call out the double count).

**In Pravin's review (P) and the Final (F)**
- F error: "Arg's M7 notebooks contain SHAP". This is wrong (row 7). P's original statement was correct and should be restored.
- F error: "M1 base = Arg's 3-year, data-only NPV, so M1 feeds M9 consistently". Arg's M9 inputs use a 5-year horizon (row 8).
- F repeats A's not-like-for-like ranking as fact ("earns the most with the smallest loss") and keeps the 15.6% equity headline.
- P error: "Arg's cost-aware rule stayed positive at +1 bp" (row 19).
- P bias: it promoted Pravin's own "middle path" (₹250 cr lending in Year 1) on the comparison of Arg's net −5.1 with others' gross losses. F corrected this candidly.
- P was candid on Pravin's units defect, which is to its credit.

## 3. What both missed
1. **Double counting in the "net crisis" figures.** Pravin's +₹48.7 cr = 164.7 − 116.0 and Pratik's +₹14.5 cr = 93.9 − 79.4 assume each line earns its full expected return *and* takes its stress loss in the same year.
2. **No true common-assumption restatement.** On one set of assumptions the three corrected plans sit at **₹80–83 cr (8.0–8.3%)**. The choice between them is about deployment and governance, not return.
3. **Pratik's lending is 12.7x the data's approved book** at his 12% capital ratio. A flagged only the repricing assumption.
4. **Arg's M9 initiative capital depends on a 5-year extension.** It is inconsistent with "3-year base".
5. **Synthetic market structure.** Cross-stock correlation ≈ 0.004, so backtested EW Sharpe of 1.0–1.3 and VaR of about 1%/day are not decision-grade. Equity sizing should rest on Arg's real-correlation stress (1-month 95% VaR ≈ 8%) and the put. F mentions the 2.5x vol stress but keeps the 15.6% headline.
6. **Put-cost sensitivity.** Arg's own "dearer" pricing at 25% vol is 3.33%, not 1.81%. At that cost the plan earns ₹4.6 cr/yr less, so ₹82.6 becomes ₹78.1 cr on common assumptions.
7. **HFT fee realism.** Pravin's and Pratik's 0.5 bp fee is low for Indian equities. Only Arg uses 3.5 bp. Neither document says this explicitly. Any HFT profit figure built on 0.5 bp, such as Pratik's ₹1.59 cr/yr, should be dropped. The ₹5 cr pilot should carry a 0% plan return.

## 4. Should the current Final Group Recommendation stand?

**It should stand in structure, with corrections.** The structure is: Arg's code base and deck as the submission base; the units fix; liquidity in an appendix; one threshold set; a large reserve with staged release. These amendments are needed before submission:

1. **Restate the headline economics on common assumptions.** Base about **₹83 cr (8.3%)**, using equity at 13.3%, the reserve at 6.5–6.8% and the put at 1.81%. Show **₹91.8 cr (9.2%) as the upside**, at Arg's 15.6% equity, and about ₹71–78 cr as the downside, at 8.6% equity or a dearer put. Quote the bad year on one definition only, where the line's bad-year return replaces the base: **about +₹0.4 cr, or −₹5.1 cr with the rate cut; gross loss on loss-making lines about ₹37–41 cr**.
2. **Replace "Arg earns the most like-for-like"** with: "the corrected plans converge at ₹80–83 cr. Arg's is chosen for correct units, in-scope data, a put-protected equity sleeve, and staged, testable release."
3. **Fix the M1 base.** Use a 5-year life (years 4–5 = year 3) as the base, because Arg's own M9 ₹51.4 cr needs it. Show the 3-year view as the stress: only ₹3.2 cr is fundable. Show 7 years as the upside, using Pravin's sensitivity code.
4. **Correct the SHAP note.** Arg M7 uses logistic coefficients and odds multipliers. Either add a LinearExplainer SHAP plot for M7 (Pratik's M07 has SHAP and can be reused) or state "coefficients" honestly.
5. **Make "grow the business" concrete without changing risk much.** Pre-authorise a first **₹60 cr repriced-lending tranche** at the Q2 test and **₹20 cr for ML controls** (fraud rule, PD monitoring, retention A/B test), both funded from the reserve. My benchmark: reserve 540, equity 300 with put, hedging 15, initiatives 60, lending 60, controls 20, HFT 5. It returns **₹83.4 cr (8.3%) base / ₹54.5 cr (5.4%) downside / ₹96.0 cr (9.6%) upside, with a bad-year P&L of −₹18.2 cr** (gross ₹53.9 cr), well inside the ₹100 cr budget.
6. **Remove the double-counted "net" figures** for Pravin and Pratik from any comparison table, or recompute them as bad-year P&L.
7. **State Pratik's lending capacity issue** (12.7x the in-file book) next to the repricing correction.

Unchanged and endorsed: the units fix and M1 → M9 re-run for Pravin; the liquidity appendix with a ₹100 cr policy floor; the long, one-unit options book; Arg's M2 six-factor rule; the calibrated 4.76% fraud line; CLV-ranked 1,000 list with an A/B test; EW equity, no ML stock-picking; Black-Scholes as the pricing model of record, with hedge C; a ₹5 cr HFT pilot under the cost-aware rule and a kill switch; Pratik's missing report and deck; Pravin's deck to be finalised or dropped; Kshitij pending.
