> Run by: Muse Spark (unknown) — full panel

# Earnings triage — 2026-12-22

Screen: output/earnings/shortlist_2026-12-22.json (34 candidates, generated 2026-12-22 09:31 UTC, prints 2026-12-22 to 2027-02-05). Phase 0 note: prior shortlist (2026-12-21 09:20 UTC) was <24h old at run start; fetch.py was started, throttled (Yahoo 401 Invalid Crumb, ~20% in 2min) and killed per instructions; after waiting on the shared fetch lock (parallel mode fetching updated Dec 21 closes into cache), screen.py --mode earnings was re-run on cache to produce the dated 2026-12-22 screen. Prices are 2026-12-21 closes for names the parallel fetch refreshed. DATA ARTIFACT: yesterday pick BNY dropped today at stage 1 profitable (netIncomeToCommon=NaN, profitMargins=NaN per why.py) — a cache/fetch corruption, not a thesis change; BNY is NOT in today screened set and cannot be picked (do not override screen). Also out vs yesterday: RL, FFIV, ODFL, BAC, PG, NSC; new: CBOE, AON.

## Field-size / actionable split (skill Phase 1)

- **Actionable now (<=~10 days): 1 name — PAYX 2026-12-22 (0 days, prints today BMO).** Per 1-3 rule screen made actionable decision; vote over 1 actionable name is theater for this-week trade.
- **Watchlist (>10 days): 33 names, 2027-01-14 to 2027-02-05.** Daily consistency job requires FULL both outputs, so wave ranked once now: research PAYX + 13 strongest watchlist; any pick beyond PAYX is Plan B watchlist/queue pick to re-verify within ~10 days of print, NOT actionable-now entry. Jan/Feb dates are screen estimates until IR-confirmed — ticks disqualifier 4 for Plan A.
- Kept 14, dropped 20. Borderline drops: STX (#6, flagged), MPWR (#8, flagged).
- Close-row backlog: 67 prior earnings single/pass picks with next_earnings before 2026-12-22 and no matching kind=close row (only 1 close row in ledger; many are duplicate daily picks on same prints e.g. VEEV 2026-12-03, ADSK 2026-11-24). Reported, not written this run per instructions.

| # | ticker | composite | KEEP/DROP | doctrine score | one-line reason |
|---|---|---|---|---|---|
| 1 | LLY | 0.747 | KEEP | 9 | rev +33.7%, opM 51.3%, surprise 20.0%, beat-up 0.86, last4 all up; abs 8.1%, worst -14.1% |
| 2 | GS | 0.713 | KEEP | 8 | surprise 25.4% trend +23.5, beat-up 0.75, abs 3.5%, ret21 -2.6%; EQ LOW_CASH_CONVERSION bank check |
| 3 | LRCX | 0.678 | KEEP | 7 | rev +26.0%, fPE 15.6, beat-up 0.75; surprise trend -3.8 shrinking, abs 7.3%, last4 -12/+18/+3/+4 |
| 4 | BLK | 0.668 | KEEP | 9 | beat-up 0.88, last4 all up, avg +3.1%, abs 4.6%, Jan 14 nearest quality; date conflict yesterday |
| 5 | APH | 0.653 | KEEP | 8 | rev +44.3%, beat-up 0.88, surprise 9.4% rising; abs 6.2%, worst -12.2%, latest reaction -12% |
| 6 | STX | 0.646 | DROP | 3 | DROP borderline high-comp: run_into_print +17.3% FLAG ticks disqualifier 1, abs 10.5% |
| 7 | REGN | 0.633 | KEEP | 6 | surprise 19.1%, beat-up 0.86; ret21 +11.7% run, analyst upside 0.0%, abs 6.7% — priced-in check |
| 8 | MPWR | 0.631 | DROP | 4 | DROP borderline high-comp: run_into_print +18.3% FLAG, fPE 32.9, abs 6.8% despite rev +34.7% |
| 9 | IDXX | 0.627 | KEEP | 6 | beat-up 0.88, avg +10.8% but abs 11.9% huge variance, fPE 42.6, upside +0.7% priced-in |
| 10 | CBOE | 0.620 | KEEP | 7 | NEW entrant: beat-up 1.00, avg +4.2%, abs 4.2%, last4 all up; upside only +1.8%, fPE 23.5 priced check |
| 11 | MS | 0.590 | KEEP | 7 | Jan 14, surprise 11.2%, ret21 -3.8%; beat-up only 0.62, EQ HIGH_ACCRUALS + LOW_CASH_CONVERSION bank check |
| 12 | CPAY | 0.580 | KEEP | 8 | beat-up 0.86, avg +4.6%, last4 all up, opM 49.8%, fPE 14.4; ret21 +5.6% |
| 13 | PFE | 0.567 | KEEP | 6 | beat-up 0.88, abs 2.6%, fPE 8.9; rev +1.6% fallback weak |
| 14 | MA | 0.557 | KEEP | 8 | opM 60.1%, beat-up 0.75, abs 2.8% low cost-to-be-wrong, rev +11.1% |
| 15 | PH | 0.554 | KEEP | 8 | beat-up 0.88, avg +3.6%, abs 4.6%, surprise 8.0% trend +5.0 |
| 16 | BMY | 0.501 | DROP | 3 | beat-up 0.62, avg +1.2%, abs 4.0%, surprise 14.7%, rev +3.8% — below kept field on reaction/record/fallback |
| 17 | CME | 0.499 | DROP | 3 | beat-up 1.00, avg +1.5%, abs 1.9%, surprise 1.1%, rev +6.8% — below kept field on reaction/record/fallback |
| 18 | CAT | 0.493 | DROP | 3 | beat-up 0.67, avg +2.1%, abs 5.9%, surprise 15.8%, rev +15.2% — below kept field on reaction/record/fallback |
| 19 | PM | 0.463 | DROP | 3 | beat-up 0.71, avg +1.6%, abs 4.8%, surprise 5.4%, rev +6.3% — below kept field on reaction/record/fallback |
| 20 | AMGN | 0.462 | DROP | 3 | beat-up 0.62, avg +2.3%, abs 5.4%, surprise 10.9%, rev +6.1% — below kept field on reaction/record/fallback |
| 21 | BIIB | 0.460 | DROP | 3 | beat-up 0.75, avg +2.1%, abs 4.0%, surprise 38.3%, rev +4.2% — below kept field on reaction/record/fallback |
| 22 | CSX | 0.441 | DROP | 3 | beat-up 0.67, avg +2.2%, abs 3.6%, surprise 4.2%, rev +5.9% — below kept field on reaction/record/fallback |
| 23 | PKG | 0.440 | DROP | 3 | beat-up 1.00, avg +0.5%, abs 3.6%, surprise 3.6%, rev +9.5% — below kept field on reaction/record/fallback |
| 24 | MRK | 0.431 | DROP | 3 | beat-up 0.62, avg +0.2%, abs 3.0%, surprise 20.9%, rev +3.7% — below kept field on reaction/record/fallback |
| 25 | UNP | 0.430 | DROP | 3 | beat-up 0.67, avg +1.3%, abs 4.1%, surprise 2.2%, rev +7.6% — below kept field on reaction/record/fallback |
| 26 | AME | 0.426 | DROP | 3 | beat-up 0.75, avg +1.9%, abs 3.6%, surprise 4.2%, rev +10.9% — below kept field on reaction/record/fallback |
| 27 | PAYX | 0.405 | KEEP | 5 | ONLY actionable (0d, prints today BMO); 4/4 beats tiny 1.8% surprise, beat-up 0.57, avg -1.4%, last2 -9/-2% — trap candidate, must research |
| 28 | AON | 0.401 | DROP | 3 | beat-up 0.86, avg +0.8%, abs 3.5%, surprise 1.6%, rev +3.1% — below kept field on reaction/record/fallback |
| 29 | VYLR | 0.400 | DROP | 3 | beat-up 0.00, avg -0.6%, abs 0.6%, surprise 8.5%, rev +75.6% — below kept field on reaction/record/fallback |
| 30 | VLTO | 0.396 | DROP | 3 | beat-up 0.62, avg +0.8%, abs 4.4%, surprise 7.8%, rev +5.6% — below kept field on reaction/record/fallback |
| 31 | FAST | 0.376 | DROP | 3 | beat-up 0.67, avg +1.2%, abs 5.5%, surprise 0.1%, rev +10.9% — below kept field on reaction/record/fallback |
| 32 | MMM | 0.352 | DROP | 3 | beat-up 0.62, avg +2.6%, abs 5.7%, surprise 4.9%, rev +1.2% — below kept field on reaction/record/fallback |
| 33 | ADP | 0.350 | DROP | 3 | beat-up 0.62, avg +0.5%, abs 3.2%, surprise 1.9%, rev +4.9% — below kept field on reaction/record/fallback |
| 34 | DHR | 0.275 | DROP | 3 | beat-up 0.57, avg -1.6%, abs 6.1%, surprise 5.9%, rev +4.3% — below kept field on reaction/record/fallback |

## Kept field with calendar

| ticker | price | screen next_earnings | days | beat_up_rate | reaction_avg_abs_move | ret_21d | flag |
|---|---|---|---|---|---|---|---|
| PAYX | 107.46 | 2026-12-22 | 0 | 0.57 | 4.1% | -3.5% | False |
| BLK | 1117.80 | 2027-01-14 | 23 | 0.88 | 4.6% | -1.1% | False |
| MS | 168.40 | 2027-01-14 | 23 | 0.62 | 3.6% | -3.8% | False |
| GS | 820.70 | 2027-01-19 | 28 | 0.75 | 3.5% | -2.6% | False |
| LRCX | 191.13 | 2027-01-27 | 36 | 0.75 | 7.3% | -6.0% | False |
| APH | 79.21 | 2027-01-27 | 36 | 0.88 | 6.2% | +4.8% | False |
| MA | 658.99 | 2027-01-28 | 37 | 0.75 | 2.8% | +5.2% | False |
| PH | 946.02 | 2027-01-28 | 37 | 0.88 | 4.6% | +4.4% | False |
| REGN | 1029.86 | 2027-01-29 | 38 | 0.86 | 6.7% | +11.7% | False |
| IDXX | 719.28 | 2027-02-01 | 41 | 0.88 | 11.9% | +4.3% | False |
| PFE | 26.11 | 2027-02-02 | 42 | 0.88 | 2.6% | -5.2% | False |
| LLY | 1314.47 | 2027-02-03 | 43 | 0.86 | 8.1% | -2.7% | False |
| CPAY | 458.63 | 2027-02-03 | 43 | 0.86 | 5.5% | +5.6% | False |
| CBOE | 368.13 | 2027-02-05 | 45 | 1.00 | 4.2% | +3.2% | False |

Watchlist queue dropped from research (by composite): STX 2027-01-26 flagged, MPWR 2027-02-04 flagged, BMY, CME, CAT, PM, AMGN, BIIB flagged, CSX, PKG, MRK, UNP, AME, AON, VYLR not-judgeable, VLTO, FAST, MMM, ADP, DHR.
