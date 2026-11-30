> Run by: Muse Spark (Muse Spark) — full panel

# Triage — earnings 2026-11-30

Screen: `output/earnings/shortlist_2026-11-30.json` (generated 2026-11-30 09:22 UTC, 5 candidates, 45-day window).
Screen note: `fetch.py` was killed mid-run — Yahoo throttled to ~1 ticker/2 min with repeated 401 crumb errors after 112/503; the screen was rebuilt with `screen.py` alone on the 2026-11-28 cache. No completed session has passed since Friday 2026-11-27 close, so cached prices are the latest session's closes; earnings dates are verified against IR pages in Phase 2 anyway.

## Field split (skill Phase 1)

**Actionable now (reports within ~10 days): VEEV (Dec 3, 3d), AZO (Dec 8, 8d).**
**Watchlist: CTAS (Dec 17, 17d), PAYX (Dec 18, 18d), MS (Jan 14, 45d).**

Field size: 5 total, 2 actionable. The skill's 1–3-candidate rule says a 4-lens vote over 2 names is theater and to offer the nearest watchlist names before spending research budget. In this daily scheduled run there is no live user to choose, and the 2026-11-29 run faced the identical shape (2 actionable + 2 watchlist, 4-name field) and ran the full panel over the whole field — so this run does the same: research all 5, panel ranks all 5, writeup splits actionable vs watchlist. Flagged plainly: the actionable decision is effectively VEEV vs AZO, and the ranking's depth comes from the watchlist queue.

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
- **VEEV vs prior runs:** identical single-pick thesis to 2026-11-19 through 2026-11-29 (same trade, one position at most). Consistency note, not a triage change.

## Prior picks needing close rows (addendum §3)

- **ADSK (2026-11-21 single, Plan B):** printed 2026-11-24 AMC — beat-and-raise (EPS $3.20 vs $3.07, FY27 guide raised) fell 3.5–5% after hours; Plan B trigger (first session up) NEVER fired. No `kind=close` row exists in the ledger for it yet. Owed: a close row with `exit_reason=event_exit`, `exit_price` = price_at_pick ($255.33). Named here per the addendum; the close row itself is the owner's action, not this run's.
- VEEV singles 2026-11-19–11-29 print 2026-12-03 — not yet happened, no close row owed yet.
