> Run by: Muse Spark (unknown) — full panel

# Earnings triage — 2026-12-21

Screen: output/earnings/shortlist_2026-12-21.json (39 candidates, prints 2026-12-22 to 2027-02-04). Note on Phase 0: the 2026-12-20 shortlist was <24h old (generated 2026-12-20 09:25); fetch.py was started but stalled under parallel-coordinator Yahoo throttling (118/503, Invalid Crumb errors) and was stopped; screen.py --mode earnings was re-run on the cached data to produce the dated 2026-12-21 screen (prices are Friday 2026-12-18 closes; weekend, no new session).

## Field-size / actionable split (skill Phase 1)

- **Actionable now (≤~10 days): 1 name — PAYX 2026-12-22 (1 day).** Per the skill's 1-3 rule the screen, not the panel, made the actionable decision; a 4-lens vote over 1 actionable name is theater for a this-week trade.
- **Watchlist (>10 days): 38 names, 2027-01-14 to 2027-02-04.** The daily consistency job requires FULL both outputs (top-10 + one pick), so the wave is ranked once now: research covers PAYX plus the 13 strongest watchlist names; any pick beyond PAYX is a Plan B watchlist/queue pick to re-verify within ~10 days of its print, NOT an actionable-now entry. Jan/Feb report dates are screen estimates until IR-confirmed — that ticks disqualifier 4 for Plan A.
- Kept 14 for research; dropped 25. Borderline drops flagged.
- Prior earnings picks with prints already past and no close row: many stale rows Sep–Dec 2026 (e.g. VEEV 2026-12-03 print, ADSK, NTAP, OXY, PH, CPAY) remain unclosed in picks/ledger.csv — owner to record event_exit closes; this run does not mutate them. Recent queue picks BLK (2026-12-16, print 2027-01-14) and BNY (2026-12-20, print 2027-01-15) are not yet due.

| # | ticker | composite | KEEP/DROP | doctrine score | one-line reason |
|---|---|---|---|---|---|
| 1 | LLY | 0.767 | KEEP | 9 | rev +33.8%, opM 51%, surprise 20.0%, beat-up 0.86, last4 all up, ret21 -4.9%; abs 8.1%, worst -14.1% |
| 2 | GS | 0.749 | KEEP | 8 | surprise 25.4% trend +23.5, beat-up 0.75, abs 3.5%, ret21 -5.2%; EQ LOW_CASH_CONVERSION bank check |
| 3 | BLK | 0.700 | KEEP | 9 | beat-up 0.88, last4 all up, avg +3.1%, abs 4.6%, Jan 14 nearest quality |
| 4 | LRCX | 0.691 | KEEP | 7 | rev +26.1%, fPE 16.1, surprise trend -3.8 shrinking, abs 7.3%, last4 -12/+18/+3/+4 |
| 5 | APH | 0.666 | KEEP | 8 | rev +44.5%, beat-up 0.88, surprise 9.4% rising; abs 6.2%, worst -12.2%, latest reaction -12% |
| 6 | BNY | 0.663 | KEEP | 9 | beat-up 0.88, last4 all up, abs only 3.0%, avg +2.5%, Jan 15; surprise trend -3.0 |
| 7 | STX | 0.663 | DROP | 3 | DROP borderline: run_into_print +18.9% FLAG ticks disqualifier 1, abs 10.5% despite comp #7 |
| 8 | REGN | 0.654 | KEEP | 7 | surprise 19.1% trend +25.4, beat-up 0.86; ret21 +9.0% run, analyst upside 0.0%, abs 6.7% |
| 9 | IDXX | 0.642 | KEEP | 6 | beat-up 0.88, avg +10.8% but abs 11.9% huge variance, fPE 42.1, upside +2.0% priced-in |
| 10 | MPWR | 0.640 | DROP | 4 | DROP borderline (new entrant): run_into_print +17.3% FLAG ticks disqualifier 1, fPE 33.0, abs 6.8% despite rev +34.8% and beat-up 0.88 |
| 11 | MS | 0.618 | KEEP | 7 | Jan 14, surprise 11.2%, ret21 -7.2%; beat-up only 0.62, EQ HIGH_ACCRUALS + LOW_CASH_CONVERSION bank check |
| 12 | MA | 0.600 | KEEP | 8 | opM 60.1%, beat-up 0.75, abs 2.8% low cost-to-be-wrong, rev +11.1% |
| 13 | CPAY | 0.597 | KEEP | 8 | beat-up 0.86, avg +4.6%, last4 all up, opM 49.8%, fPE 14.8 |
| 14 | PFE | 0.580 | KEEP | 6 | beat-up 0.88, abs 2.6%, fPE 8.8; rev +1.6% fallback weak |
| 15 | PH | 0.566 | KEEP | 8 | beat-up 0.88, avg +3.6%, abs 4.6%, surprise 8.0% trend +5.0 |
| 16 | CAT | 0.539 | DROP | 3 | beat-up 0.67, abs 5.9%; weaker reaction than kept industrials, watchlist reserve |
| 17 | BMY | 0.522 | DROP | 3 | beat-up 0.62, rev +3.8%, fallback patent/cliff weaker than PFE/REGN |
| 18 | CME | 0.514 | DROP | 3 | 3/4 beats, penny 1.1% surprise, beat-up 1.0 abs 1.9% but no beat size/edge |
| 19 | PM | 0.489 | DROP | 3 | new entrant; 3/4 beats, surprise trend -2.5, rev +6.3%, below kept quality |
| 20 | BIIB | 0.481 | DROP | 3 | new entrant; run_into_print +18.8% FLAG, rev +4.2%, upside -0.6% — trap |
| 21 | AMGN | 0.478 | DROP | 3 | beat-up 0.62, upside -6.3% above mean target, ret21 +7.7% |
| 22 | UNP | 0.469 | DROP | 3 | 3/4 beats, 2.2% surprise, rail guide risk, below kept |
| 23 | CSX | 0.468 | DROP | 3 | 3/4 beats, rev +5.9%, beat-up 0.67, below PH/MA |
| 24 | AME | 0.468 | DROP | 3 | beat-up 0.75 but rev +10.9%, surprise 4.2%, below PH |
| 25 | NSC | 0.454 | DROP | 3 | surprise trend -6.3 shrinking, rev +6.4% |
| 26 | PKG | 0.447 | DROP | 3 | 3/4 beats, avg +0.5%, abs 3.6%, worst -9.8%, opM 14.1% |
| 27 | MRK | 0.445 | DROP | 3 | beat-up 0.62, avg +0.2%, rev +3.7% despite 20.9% surprise |
| 28 | RL | 0.436 | DROP | 3 | new entrant; beat-up 0.62, abs 6.3%, opM 16.3%, below kept |
| 29 | VYLR | 0.413 | DROP | 3 | beat-up not judgeable (1 measured beat), unproven on central question |
| 30 | VLTO | 0.404 | DROP | 3 | beat-up 0.62, avg +0.8%, rev +5.6% |
| 31 | FFIV | 0.395 | DROP | 3 | run_into_print +41.4% FLAG, abs 8.3%, worst -20.4%, upside -3.1% — trap textbook |
| 32 | PAYX | 0.395 | KEEP | 6 | ONLY actionable (1d); 4/4 beats but tiny 1.8% surprise, beat-up 0.57, avg reaction -1.4%, last2 -9/-2% — priced-in trap candidate, must research |
| 33 | FAST | 0.394 | DROP | 3 | 3/4 beats, surprise 0.1%, fPE 36.8, upside -1.5%, last4 mostly down |
| 34 | ODFL | 0.354 | DROP | 3 | beat-up 0.57, avg -0.9%, last4 -7/-5/-6/+10 |
| 35 | MMM | 0.345 | DROP | 3 | rev +1.2%, beat-up 0.62, abs 5.7% |
| 36 | ADP | 0.333 | DROP | 3 | surprise 1.9%, beat-up 0.62, upside +1.0% |
| 37 | BAC | 0.331 | DROP | 3 | 3/4 beats, surprise 0.4% trend -10.8, rev +1.8% |
| 38 | PG | 0.312 | DROP | 3 | rev +2.7%, surprise 2.7%, beat-up 0.62, no edge |
| 39 | DHR | 0.282 | DROP | 3 | beat-up 0.57, avg -1.6%, last4 +4/-11/-5/-5 beats sold |

## Kept field with calendar

| ticker | price | screen next_earnings | days | beat_up_rate | reaction_avg_abs_move | ret_21d | flag |
|---|---|---|---|---|---|---|---|
| PAYX | 109.81 | 2026-12-22 | 1 | 0.57 | 4.1% | -3.4% | False |
| BLK | 1106.31 | 2027-01-14 | 24 | 0.88 | 4.6% | -4.9% | False |
| MS | 168.21 | 2027-01-14 | 24 | 0.62 | 3.6% | -7.2% | False |
| BNY | 140.61 | 2027-01-15 | 25 | 0.88 | 3.0% | -4.9% | False |
| GS | 822.92 | 2027-01-19 | 29 | 0.75 | 3.5% | -5.2% | False |
| LRCX | 197.18 | 2027-01-27 | 37 | 0.75 | 7.3% | -6.7% | False |
| APH | 78.62 | 2027-01-27 | 38 | 0.88 | 6.2% | +3.0% | False |
| MA | 654.80 | 2027-01-28 | 38 | 0.75 | 2.8% | +1.8% | False |
| PH | 939.69 | 2027-01-28 | 38 | 0.88 | 4.6% | +2.3% | False |
| REGN | 1029.90 | 2027-01-29 | 39 | 0.86 | 6.7% | +9.0% | False |
| IDXX | 710.73 | 2027-02-01 | 42 | 0.88 | 11.9% | +1.8% | False |
| PFE | 25.79 | 2027-02-02 | 43 | 0.88 | 2.6% | -8.1% | False |
| LLY | 1315.00 | 2027-02-03 | 44 | 0.86 | 8.1% | -4.9% | False |
| CPAY | 471.49 | 2027-02-03 | 44 | 0.86 | 5.5% | +3.6% | False |

Watchlist queue (dropped from research today, by composite): STX 2027-01-26 (flagged), MPWR 2027-02-04 (flagged), CAT 2027-02-02, BMY 2027-02-02, CME 2027-02-03, PM 2027-02-04, BIIB 2027-02-04 (flagged), AMGN 2027-02-02, UNP 2027-01-26, CSX 2027-01-28, AME 2027-02-02, NSC 2027-01-28, PKG 2027-01-26, MRK 2027-02-02, RL 2027-02-04, VYLR 2027-02-03 (not judgeable), VLTO 2027-02-02, FFIV 2027-01-26 (flagged +41.4%), FAST 2027-01-19, ODFL 2027-02-03, MMM 2027-01-19, ADP 2027-01-27, BAC 2027-01-15, PG 2027-01-22, DHR 2027-01-27.
