# NovaFin capstone: independent review, PHASE 2 (adjudication)

Phase 1 (`sonnet_review_phase1.md`) was written to disk before I opened any of these documents. Phase 2 reads:
- **A** = `Arg_Teammate_Approaches_Comparison.pdf` (20 pp; written by Arg, self-labelled "ours").
- **P** = `NovaFin_Team_Code_Review.html` (Pravin's side; includes a "Final Decision / middle path" tab).
- **F** = `NovaFin_Final_Group_Recommendation.html` (the current proposed final position, Pravin's side, dated 28 Nov).
Extra checks run in Phase 2: data files in the member repos and the local project are byte-identical apart from CRLF (so A's "identical data" claim holds); grep for SHAP per Arg module; Pravin's own report/deck HTML searched for the unit-error figures; Arg's 3-year NPV decision file re-read.

Overall: A, P and F agree with my blind findings on the big items (units error, Vineet skeleton, liquidity out of scope, equal-weight/BS/no-churn-model verdicts, Pratik's lending over-reach). The disagreements are about **how much better** Arg's plan is, **what the initiatives evidence really supports**, and **a few factual claims**.

---
## 1. Adjudication table

Verdict: Agree / Partly / Disagree (against my independent finding).

| # | Claim / topic | A (Arg) | P / F (Pravin side) | My independent finding (Phase 1 evidence) | Verdict |
|---|---|---|---|---|---|
| 1 | Pravin's units error | initiative amounts read as crore; five initiatives cost ₹4.87 cr not ₹487 cr; "Material" | same; "Fund 21 ₹3,004 cr" is ~₹30 cr | Confirmed: `initiatives.json` "assumed INR crore"; pipeline ₹283.4 cr in lakh; 1075 = 220.85 lakh = ₹2.2 cr. **Also confirmed in Pravin's report v2 and deck HTML: "₹487" (4 hits), "16.5%" (8 / 3 hits), "₹165 cr"** | Agree (both). Neither says his Report/Deck are therefore also invalid, see #17 |
| 2 | Corrected Pravin plan | ≈ ₹83.1 cr (8.3%), gross ≈ ₹89.1 cr | F: same (adopts A's number) | On common returns: 77.5 (7.8%); gross loss 65.0 (equity -20% unhedged), net bad-year -31.4. A's 89.1 keeps Pravin's -25% equity shock and 50% hedge-buffer loss | Partly: return right to within 0.5 pt; gross loss overstated vs equal-shock basis |
| 3 | Corrected Pratik plan | ≈ ₹85.1 cr (8.5%), gross ≈ ₹48.7 cr: move lending to reserve at 6.5% | F: same | Keeps Pratik's own equity 12%, initiatives 16.3%, HFT 8%, programme 10% unchanged. Common basis: 69.0 (6.9%), or 71.2 (7.1%) with lending capped at his ₹202 cr approved book; gross 44.1 / 40.8; net -24.4 / -15.9 | Partly: A overstates Pratik by ₹14-16 cr and gap to Arg; gross-loss gap to Arg (37.9 vs ~41-44) is small, not "48.7 vs 37.5 twice the risk" |
| 4 | "Arg earns the most with the smallest loss" | ₹91.8 vs 85.1 vs 83.1; "follow Arg's plan as it stands" | F: adopts, "earns the most" | Common basis: Arg 79.7 (8.0%), Pravin-corrected 77.5, Pratik 69.0-71.2, all-reserve 65.0. Arg wins by **₹2.2 cr on return vs corrected Pravin**, by ₹8-11 cr vs Pratik. Arg wins clearly on tail: net bad-year -2.7 vs -31.4 / -15.9 to -24.4. The "like-for-like" in A/F corrects only the rivals' assumptions and leaves Arg's most generous ones (equity 15.6%, reserve 6.8%) | Partly: ranking right, **margin mostly assumption, advantage is risk, not return** |
| 5 | Equity return headline | 15.6% (43 synthetic months; range 8.6-22.6%) | P: haircut to 12%; F: headline 15.6%, 12% and 8.6% as sensitivities (₹81.0 / ₹70.8 cr) | Arg's own evidence: 3.6 years, synthetic data vol 7.8% vs real-market 19%, luck range up to ±; Pratik 12%, Pravin 13.3% haircut. Equity at 15.6% vs 12.5% is worth ₹9.3 cr of Arg's ₹91.8 cr (10%). At 8.6% the plan beats "all safe" by ₹2.8 cr (F's own table) | Disagree with F's headline: base should be a haircut (12-12.5%), 15.6% is the upside case |
| 6 | Reserve yield | 6.8% | F hurdle 6.8% (agreed register) | Pravin and Pratik use 6.5%; 6.8% is Arg's risk-free. 0.3 pt on ₹638 cr = ₹1.9 cr | Partly: fine as upside, base 6.5% |
| 7 | M1 base case | 3-yr NPV on data years + 5-yr payback limit; Fund 2 / Review 38 | F: "base is Arg's 3-year, data-only NPV so M1 feeds M9 consistently; 5-yr life is a sensitivity" (P had said use Pratik's 5-yr) | **Not consistent.** Arg's M9 initiatives (33, ₹51.4 cr, 13.7%) are mostly Review-list units whose 3-yr NPV is negative (Review group: 38 initiatives, 3-yr NPV sum -₹11.9 cr, only 6 positive; only 8 of 180 positive overall). The 13.7% return needs years 4-5 cash (Arg: "years 4-5 assumed equal to year 3"). My recompute for that set: 5-yr life 12.1%, **3-yr life -4.6% a year**. At a 12% discount rate with failure = no cash, 13 of the 33 (₹20.4 cr, 40% of the money) have negative eNPV | Disagree: label M1/M9 as 5-year-life base with a 3-year downside; fund the 2 now and stage the rest after review |
| 8 | P's choice of Pratik for M1 (5-yr ENPV framework) | n/a (A says Pratik "Done") | P: "Use Pratik's ENPV decision framework"; Pratik's 16.3% used as upside in the middle path | Pratik's ENPV = P x NPV with no failure loss, Fund 45 (₹67.3 cr). On my common metric his Fund set earns 9.0%, not 16.3%, and its 3-yr downside is -7.2%; strict eNPV>0 list (26, ₹40.9 cr) earns 15.3% | Disagree: Pratik is the cleanest notebook but his Fund rule is too loose; use Arg's gating + strict eNPV>0 |
| 9 | Expected NPV "brief formula" | "Changed: formula" for Pravin; brief's Expected NPV = P x NPV | F: "Headline = brief's P x NPV; loss-on-failure as sensitivity" | The brief (Module 1 Task 3) says only "calculate an approximate project NPV and expected NPV"; **no formula is given**. Pravin's loss-on-failure term is a legitimate (more conservative) reading | Disagree: both mis-attribute a formula to the brief; Pravin not "Changed" |
| 10 | Bad-year comparison | table row: Arg -5.1 / Pratik -79.4 / Pravin -116, footnote gives gross 37.5/79.4/116 | P: Arg -5.1 vs -79.4 vs -116 (mixed). F: calls this out, quotes net and gross | F is right that P mixed net and gross; **A's own table row does the same** (footnoted). Neither notes that Pravin's "+₹49 cr after the year's income" and Pratik's "14.5 net" add the full expected return back after crashing the lines that earn it (double count), whereas Arg's -5.1 includes each line's income once. Common stress: Arg -2.7 net / -37.9 gross; Pravin corr. -31.4 / -65.0; Pratik -24.4 / -44.1 | Partly: F's fix is right but incomplete; add the double-count point and equalise shocks |
| 11 | Middle path (₹250 cr lending in Year 1) | A: lending waits for re-pricing; Pratik's lending is "judgement risk" | P proposed middle path 7.7% base, ₹250 cr lending; F drops it (≈8.7%, gross ≈72 vs Arg 37.5) | Today's-price lending earns 3.3% (Arg approved), 4.4% (Pratik), 5.5% (Pravin) unlevered, all below a 6.5% reserve; bad-year -7.6% / -3.1% / -0.1%. Only ₹17.1 cr (239 loans) earns >= 6% after EL. A 6.8% "re-priced" base needs +3.5 pts on the approved book (8.75% -> 12.25%, Arg's `reprice_needed`) with no volume loss | Agree with F (drop it); P's idea was unsupported |
| 12 | Lending release path in F (₹286 -> 450 cr, "₹56 -> ₹594 cr working") | "Growth in tested steps" | F keeps, first test end Q2 Y1 | Each step is priced at exactly the 6.8% hurdle so profit stays ₹91.8 cr by construction (A says so); "money working" is not value. Required reprice is +3.5 pts (approved) and +5.8 pts (Review, 9.76% -> 15.59%) with no demand loss modelled. Pilot on the 301 under-priced Review loans (Arg: +1 pt) and the ₹17 cr already clearing 6% is the evidence-based first step | Partly: keep gating, shrink first release to the proven pool, drop the ₹594 cr as a headline |
| 13 | Liquidity layer | extra work, not a breach; ₹175 cr floor costs ~₹5 cr/yr after step 3 | P and F: appendix only; floor ₹100 cr, ₹175 cr sensitivity | `nova_liquidity.csv` is outside the brief's 7 files; Arg's `decisions.md` records the instructor clarification. Pravin's ₹175 cr (scenario B shortfall ₹172 cr) is the only data-based reserve size; irrelevant to Year 1 (Arg's reserve ₹638 cr, mine ₹679 cr) | Agree |
| 14 | SHAP coverage | claims SHAP in M1-3 **and M7** (Section 2a) | P: SHAP only M1-M3 (Pratik also M7). F: "corrected: Arg also uses SHAP in M7, confirmed in his notebooks" | `grep` of Arg's module notebooks and helpers: SHAP code only in M1, M2, M3. Arg's M7 "shap" hits are "shape/reshaped" (`m07_task2_signal.ipynb`); M7 uses coefficients (`model_drivers.csv`). Pratik's M07 does `import shap` | Disagree with A and F: P was right, F's "correction" is the error. Fix: either run SHAP on Arg's M7 logistic or state "coefficients" |
| 15 | M3 threshold | calibrated model, P > 4.76% = 500/10,500; sweep 7.1% gives same cost | P/F: adopt 4.76%; RF cut-offs 0.486/0.534 "valid but harder to explain" | Verified. Pravin shows 4.8% on the uncalibrated RF flags 99% of transactions, cost ₹29.0 lakh vs ₹14.4 lakh for no model; Pratik checks calibrated logistic optimum 5.9% vs 4.8%. Savings 35-38% for all | Agree |
| 16 | M7 conclusion | logistic AUC 0.791 vs OBI 0.781; 60.6% vs 42%; cost-aware rule; "1 bp more cost -> loss"; P/F: "stayed positive at +1 bp" | F: adopt cost-aware rule; fixed 0.55 superseded because it loses at 2x costs | A and F quote 60.6% vs 42% (majority class); the relevant baseline is the OBI sign rule at ~60.1% (Pravin's rule F1 0.441 vs 0.443). Skill beyond OBI is real but tiny (AUC +0.01). Cost bases differ: Arg 3.5 bp charges vs Pravin/Pratik 0.5 bp, so "θ=0.55 loses at 2x costs" and "cost-aware stays positive" are not on the same costs. Arg's sensitivity: +₹10.3 lakh at 3.5 bp, +₹0.7 lakh at 4.5 bp (fixed rule -₹4.4 lakh). All evidence is 3-4 test days | Partly: keep cost-aware rule and ₹5 cr pilot; restate baseline and cost basis |
| 17 | Deliverables status | Pravin "Complete (deck is a draft)", Report "Done" | F: Pravin "Done; units defect, deck DRAFT" | Pravin's Report v2 and deck embed the ₹487 cr / 16.5% allocation (verified) so the Report is not "Done" for M9; it needs regeneration. Pratik: no Report/deck (agree). Arg: all three present (agree) | Partly |
| 18 | Vineet | skeleton | Incomplete | Confirmed: 1 of 11 notebooks with outputs; toolkit and 4 test files real | Agree |
| 19 | M2 rule and bands | Arg's six-factor rule; keep brief's bands; Pravin 11%/35% and A-D bands | P/F: same; Pravin superseded | Confirmed (Pravin rejects 67%; Arg 20%). One gap neither flags: Arg's "Approve" set (3.3%) earns below the reserve, so "Approve" in M2 means "approve at the required rate"; M9 correctly does not lend | Agree (with label caveat) |
| 20 | M4/M5/M6/M8 verdicts | no churn model; EW; BS + hedge C | same | Confirmed. Pravin's Ridge IC +0.056 is not the "only positive IC" (P): Arg's and Pratik's historical mean are +0.004/+0.005 | Agree (minor wording) |
| 21 | Option book | long, one unit each (A); Pravin short x100 | F: long, one unit each; Pravin re-states | Agree. Note Pravin's ₹19.9 cr hedge buffer is entirely derived from the x100 scale, so drops out when re-stated (Arg's hedge C costs ₹0.1 cr) | Agree |
| 22 | Pratik lending size | "₹307 cr > own approved book ₹201.8 cr"; falls to 0 if not re-priced | P: "direct deployment" | Worse than stated: ₹307 cr capital at 12% supports ₹2,560 cr of loans = 4x the whole ₹640 cr book and 12.7x the capital his approved book needs (₹24 cr) | Agree (understated) |
| 23 | Final M9 plan to adopt | Arg as is | F: Arg + five amendments | Directionally right: a large evidence-based reserve, hedged equity, tiny staged initiatives, lending gated. See section 4 for exact changes | Partly |

---
## 2. Factual errors and biased framing

### In A (Arg's document, self-described "ours")
1. **Advocacy framing**: "Recommended: Arg's plan as it stands... no change to Arg's files is needed"; compliance table says Arg "No breach found" while the same document carries issues below. The like-for-like in 7a adjusts rivals' assumptions only; Arg's equity 15.6% and reserve 6.8% are untouched (#4-#6).
2. **SHAP in M7 is false** (#14).
3. **"Expected NPV = P x NPV" attributed to the brief** and used to label Pravin "Changed" (#9).
4. **"Done" for M1 T3 and M9 while ₹48 cr of the ₹51 cr initiative sleeve rests on negative 3-year-NPV Review initiatives and a 13.7% return that needs invented years 4-5** (#7). The document itself says "years 4-5 assumed equal to year 3" but also advertises the 3-year NPV as the base.
5. **Mixed net/gross row** in the Module 9 stress table (#10).
6. "Pratik: Done" for M9 compliance is inconsistent with its own "judgement risk" label; and "Arg: 64% in reserve may read as under-answering" is mentioned but the plan's "₹56 cr working" headline is presented as growth.
7. Minor: HFT trading edge quoted on 3 test days; 60.6% vs 42% baseline (#16).

### In P (Pravin's Team Code Review)
1. **Proposed "middle path"** (₹250 cr lending in Year 1, 6.8% base on lending re-priced with no demand loss) is not supported by M2 (#11). F rightly drops it.
2. **Uses Pratik's M1 framework as code base** although it has no failure loss and returns 9.0% not 16.3% on a common basis (#8).
3. **Mixed net/gross** bad-year comparison (#10), and treats Pravin's/Pratik's "net of expected return" as comparable.
4. Says Arg's equity should be haircut to 12% with no evidence beyond Pratik's judgement; direction is right, number arbitrary.
5. "Ridge IC 0.056 is the only positive IC" (#20), minor.
6. Pravin-side self-assessment is candid on the units error (not biased); but it still calls Pravin's Report "Done".

### In F (Final Group Recommendation)
1. **SHAP "correction" is wrong** (#14).
2. **"M1 base case is Arg's 3-year NPV so M1 feeds M9 consistently"** is not true (#7).
3. **Headline return 9.2% with unhaircut 15.6% equity and 6.8% reserve** (#5, #6). It does show 12% and 8.6% sensitivities (good), but the headline and the Board summary tile are the optimistic case.
4. **Adopts A's rival corrections as arithmetic truth** (#3, #4, #2) with a caveat ("compare the ranking rather than the decimals") but still states "Arg's staged plan earns the most with the smallest loss".
5. "Money working ₹56 -> ₹594 cr" and 9.8% / 10.5% "after all steps" are produced by construction (loans priced at hurdle) (#12).
6. "Brief's P x NPV" (#9).
7. Table row "Pravin Detailed Report: Done" (#17).

---
## 3. Missed by both A and P/F
1. **Pravin's Report v2 and deck contain the invalid ₹487 cr / 16.5% allocation** (verified in the HTML), so they cannot be reused for M9 without regeneration.
2. **Double counting of expected income in Pravin's and Pratik's "net" crisis figures** (+₹48.7 cr, +₹14.5 cr); Arg's -5.1 is the only whole-year result.
3. **Lending annualisation**: Pratik and Pravin divide expected loss by 0.55 x term, but Arg tested default against term (flat 19-21%, `decisions.md` M2-05), so their annual loss rates are understated for long loans, flattering lending. Also Pravin's "4 origination cycles" (capital = loans x 12.5% x 4) quadruples his lending capacity.
4. **HFT baseline** is the OBI rule, not the majority class (#16); also cost bases are not comparable.
5. **Independence assumption** in every initiative return (success draws independent); Arg's "1-in-20" and my p5 understate correlated failure.
6. **Plan adds little over doing nothing**: on common returns every plan is 6.9-8.0% against 6.5% all-reserve. Arg's own table (68.0 vs 91.8) shows +₹23.8 cr; on common assumptions it is +₹14.7 cr (79.7 vs 65.0) for ₹38 cr gross tail. Neither document says the Board is mostly paying for ~₹50-60 cr of real opportunities.
7. **Arg's M2 "Approve" list earns below the reserve yield** (3.3% vs 6.5-6.8%), so labelling 2,934 loans "Approve" and then lending none is a presentation inconsistency (#19).
8. Pravin's HFT "annualised daily Sharpe 447" and "₹6.3 lakh/day" at 3,800 trades/day of ₹10 lakh notional are not credible performance statistics.

---
## 4. Should the Final Group Recommendation stand?

**Verdict: Stand as the base position (Arg's code base, reserve-first staged-release M9, hedged equal-weight equity, no ML for stock picking/churn/option pricing, calibrated 4.76% fraud line, Pravin's units fixed). Change the following, exactly:**

1. **Headline return and range.** Replace "₹91.8 cr (9.2%)" with a common-basis statement: **base ≈ ₹80 cr (8.0%), downside ≈ ₹42 cr (4.2%), upside ≈ ₹94 cr (9.4%)**, and show the own-assumption 9.2% only as "Arg's own case". Base assumptions: equity 12.5% (15.6% upside, 6.0% downside), reserve 6.5% (6.8% upside, 5.0% downside), put cost 1.81%.
2. **State the bad year once, as a whole-year result, with gross beside it**: -₹2.7 cr net / -₹37.9 cr gross on common shocks (Arg's own: -5.1 / -37.5). Delete the "net of expected return" figures for Pravin and Pratik or label them "double-counts income". Use one crash (-20%) for every plan.
3. **M1 text.** Replace "base case is Arg's 3-year, data-only NPV so M1 feeds M9 consistently" with: "Fund 2 (₹3.2 cr) now; ₹48 cr of Review-list initiatives are staged after due diligence; value depends on years 4-5 cash flows that are not in the data (3-year view: negative). Discount at 12% with failure = no cash, 26 initiatives (₹40.9 cr) have positive expected NPV; others need extra evidence." Keep Pravin's loss-on-failure as a sensitivity. Remove "brief's P x NPV".
4. **Equity**: ₹250 cr now (25%, the cap Pravin and Pratik both used), 90% put; ₹50 cr step-up to ₹300 cr released from the reserve after 6 months of live tracking; headline return 12.5% less 1.8% put.
5. **Lending**: in Year 1 deploy only loans that clear the hurdle at today's price (239 loans, ₹17.1 cr, 6.7%), plus a re-price pilot on the 301 under-priced Review loans (+1 pt); release the ₹286 cr pool only on the existing quarterly tests. Drop "₹594 cr working" and the 9.8% / 10.5% tiles as headlines (they are zero-gain by construction); keep the path as a contingent plan.
6. **SHAP row**: restore the original statement (SHAP in M1-M3 for Arg/Pravin; Pratik also M7) or run SHAP for the M7 logistic; remove "confirmed in his notebooks".
7. **M7**: quote ML 60.6% against the OBI rule 60.1% (not 42%), state the cost basis (3.5 bp charges vs 0.5 bp), keep the ₹5 cr pilot and stop rule.
8. **Deliverables table**: Pravin Report/deck = "regenerate (units)"; Pratik = no report/deck; Arg = base; Kshitij pending.
9. **Reserve**: keep ≥ ₹100 cr policy floor, cite ₹175 cr as supplementary (extra data); base yield 6.5%.
10. **Add a plain-language line for the Board**: the evidence supports ~₹320 cr of productive deployment (equity ₹250 cr, initiatives ₹41 cr, selective lending ₹17 cr, pilots ₹13 cr); the rest earns the safe rate until triggers are met; expected gain over all-reserve is ₹13-15 cr a year.

If the group prefers a single allocation different from Arg's Year-1 plan, my Phase 1 benchmark is: reserve 679, equity+put 250, initiatives 41, selective lending 17, HFT pilot 5, hedge/monitoring 8 (₹1,000 cr), base 7.8% (₹78.3 cr), downside 4.4%, upside 9.1%, stress-year total +₹6.0 cr. It differs from Arg's mainly in equity 250 vs 300, an eNPV-screened initiative list, and a smaller proven lending pool; the economics are within ₹2 cr/yr of Arg's on a common basis, so either is defensible if the changes above are made.
