> Run by: Muse Spark (Muse Spark) — full panel

# Triage — earnings 2026-12-01

Screen: `output/earnings/shortlist_2026-11-30.json` (generated 2026-11-30 09:22, 5 candidates, 45-day window). Reused per protocol Phase 0: generated <24h ago. Caveat carried from the 2026-11-30 run: the screen was rebuilt with `screen.py` alone on the 2026-11-28 cache after `fetch.py` was killed mid-run (Yahoo throttle, repeated 401 crumb errors); prices are therefore the latest completed session's closes as of the 2026-11-28 cache, and the Monday 2026-11-30 close is not yet in it. Earnings dates are verified against IR pages in Phase 2 anyway. Days-to-earnings below are recomputed to today (2026-12-01): VEEV 2d, AZO 7d, CTAS 16d, PAYX 17d, MS 44d.

## Field split (skill Phase 1)

**Actionable now (reports within ~10 days): VEEV (Dec 3, 2d), AZO (Dec 8, 7d).**
**Watchlist: CTAS (Dec 17, 16d), PAYX (Dec 18, 17d), MS (Jan 14, 44d).**

Field size: 5 total, 2 actionable. The skill's 1–3-candidate rule says a 4-lens vote over 2 names is theater and to offer the nearest watchlist names before spending research budget. In this daily scheduled run there is no live user to choose, and the 2026-11-29 and 2026-11-30 runs faced the identical shape (2 actionable + 3 watchlist, 5-name field) and ran the full panel over the whole field — so this run does the same: research all 5, panel ranks all 5, writeup splits actionable vs watchlist. Flagged plainly: the actionable decision is effectively VEEV vs AZO, and the ranking's depth comes from the watchlist queue.

## Triage table (ordered by composite)

| # | ticker | composite | KEEP/DROP | doctrine score | one-line reason |
|---|---|---|---|---|---|
| 1 | MS | 0.795 | KEEP (watchlist) | 6 | Biggest surprises (+11.2% avg) and cheapest (12.5x fwd, +23.8% analyst upside, -24% off high), but rev decelerating (-11.8pts accel) and THREE earnings-quality flags — research must explain them |
| 2 | VEEV | 0.789 | KEEP (actionable) | 9 | Revenue accelerating to +17.6%, 8/8 beats, clean quality, stock -14.5% in 21d (not priced in); the trade is the Q4 guide, fifth straight raise is the bar |
| 3 | CTAS | 0.572 | KEEP (watchlist) | 6 | Best business in the field (41% ROE, record margins, rev +10.9% accelerating) but surprises are 0.99% (manages to the decimal), at its 52w high, 37.1x fwd, UniFirst FTC binary |
| 4 | PAYX | 0.488 | KEEP (watchlist) | 5 | Cheapest bar (consensus = soft ~4% guide) but the worst reaction record — beats get sold (avg -1.4%, last print -9% on a beat), surprises shrinking |
| 5 | AZO | 0.327 | KEEP (actionable) | 4 | Revenue missed 4/4, beat-up rate not judgeable (3 measured beats, last four reactions +3/-9/-6/-7), CFO departed Nov 25; kept because it is one of only two actionable names, not because the doctrine likes it |

No names dropped — field of 5 is the whole field (skill 4–9 rule: skip the cut, research all).

## Borderline flags

- **MS (borderline KEEP):** composite #1 but the only name with earnings-quality flags (HIGH_ACCRUALS, LOW_CASH_CONVERSION cfo_ni -2.85, RECEIVABLES_OUTRUN). For a bank/broker the accrual/cash-conversion flags may be business-model noise (float, trading assets) — Phase 2 must give a one-line verdict per flag. If the flags are real (earnings running ahead of cash), MS drops to the bottom of the ranking regardless of composite.
- **AZO (borderline):** 3/4 beats with one miss, beat-up rate explicitly not judgeable, and the weakest composite (0.327). It survives only because the actionable set is two names; the panel should be willing to rank it last and the writeup to say the screen, not the panel, made the actionable decision.
- **VEEV vs prior runs:** identical single-pick thesis to 2026-11-19 through 2026-11-30 (same trade, one position at most). Consistency note, not a triage change.

## Prior picks needing close rows (addendum §3)

- **ADSK (2026-11-21 single, Plan B):** printed 2026-11-24 AMC — beat-and-raise (EPS $3.20 vs $3.07, FY27 guide raised) fell 3.5–5% after hours; Plan B trigger (first session up) NEVER fired. No `kind=close` row exists in the ledger for it yet. Owed: a close row with `exit_reason=event_exit`, `exit_price` = price_at_pick ($255.33). Named here per the addendum; the close row itself is the owner's action, not this run's.
- **NTAP (2026-11-07 / 2026-11-10 / 2026-11-11 singles, Plan B):** next_earnings 2026-12-01 — prints TODAY. No close row exists yet; one becomes owed within days of the print (or at the end of the drift horizon if the trigger fires).
- **VEEV singles 2026-11-19–11-30** print 2026-12-03 — not yet happened, no close row owed yet.
- Broader backlog: dozens of older earnings singles (Sep–Nov, e.g. FSLR 2026-09-17, GS 2026-09-21/10-03, PEP 2026-09-28–10-02, BLK/BNY Oct, CME Oct, APH/BMY/CAT Oct, AME/REGN/Q/CPAY/PH/IDXX/OXY Oct–Nov, A 2026-11-14–17) also have no `kind=close` row in the ledger. Only one close row exists in the entire ledger (PAYX 2026-09-22). The addendum's mandatory-close rule has not been applied retroactively to those rows; this run names the two most recent/actionable (ADSK, NTAP) and records the backlog here rather than re-litigating it.
