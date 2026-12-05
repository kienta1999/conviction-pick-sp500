> Run by: Muse Spark (unknown) — full panel

# Triage — earnings — 2026-12-05

Screen rebuilt 2026-12-05 09:19 (shortlist_2026-12-05.json, generated 09:19:53).
Funnel: 503 → 7 survivors. **Actionable now (≤ ~10 days): AZO only** (Dec 8, 3 days).
Near watchlist just outside the window: CTAS Dec 17 (12d), PAYX Dec 18 (13d).
Watchlist: MS Jan 14 (40d), BNY Jan 15 (41d), GS Jan 19 (45d), FAST Jan 19 (45d).

**Field-size call:** the whole field is 7 names (4–9 band in the earnings skill),
so no cut — research all 7 and say so. The actionable set is 1 (AZO), which the
skill's 1–3 rule would otherwise treat as "the screen, not the panel, has made
this decision". This run follows the 4–9 band on the whole field instead, matching
the 2026-12-04 precedent (same shape: 7 names, 1 actionable, full panel run over
the whole field with the actionable/watchlist split carried into the finals).
A 4-lens vote over 7 names is not theater; the vote is over the wave, and only
AZO is executable this week.

**Data repair note (why the first screen of the day was wrong):** the first
rebuild (09:18) dropped AZO, CTAS, PAYX and VEEV at stage 1 "profitable" on
`netIncomeToCommon=NaN`. The Dec 4 info-cache refresh had returned near-empty
Yahoo stubs for exactly those four names (AZO info: 6 non-null fields, no price,
no net income). A targeted forced re-fetch
(`uv run python scripts/fetch.py --tickers AZO,CTAS,PAYX,VEEV --refresh`)
restored full data for all four (AZO price $3,145.99, net income $2.573B), and the
screen was re-run: 7 survivors instead of 4. No gate was widened and no name was
hand-added — the deterministic screen ran on repaired input. VEEV still drops
out: it printed Dec 3, so its next print is outside the 45-day window.

**Where the December names fell out (funnel, repaired screen):** 22 names in the
45-day window → 19 after the $20B cap (NDSN, LULU, FDS dropped) → 18 after the
record gate (JPM dropped: 2 consensus misses in 4q) → 10 after the reaction gate
(AVGO 50%, MU 38%, COST 43%, NFLX 33%, ACN 50%, ADBE 12%, STT 38%, CIEN 33%
beat→up rates; AZO kept as not judgeable on only 3 measured beats) → 7 after the
op-margin gate (JBL, CASY, DAL dropped). The Dec 8–18 reporting wave is
effectively empty of screened names except AZO: every other Dec reporter was
dropped by the reaction gate — the market has been selling their beats.

| # | ticker | composite | KEEP/DROP | doctrine score | one-line reason |
|---|--------|-----------|-----------|----------------|-----------------|
| 1 | GS | 0.845 | KEEP | 8 | Biggest surprises (+25.4% avg, accelerating), beat-up 75%, last4 -1/+9/+2/+5; -5.4% in 21d, 11.3x fwd; watchlist Jan 19 |
| 2 | MS | 0.717 | KEEP | 7 | Surprises +11.2% avg, Q4 bar below every 2026 actual, de-rated 20% in 3M, 12.7x fwd; but 3 earnings-quality flags and rev decelerating; watchlist Jan 14 |
| 3 | BNY | 0.663 | KEEP | 8 | Cleanest reaction record (beat-up 87.5%, last4 all up, worst -2.0%), clean earnings quality, 4/4 beats; watchlist Jan 15 |
| 4 | CTAS | 0.495 | KEEP | 5 | Clean operator (rev +10.9%, accelerating) but surprises +0.98% avg — manages to the decimal; 36.1x fwd, target below price; near watchlist Dec 17 |
| 5 | FAST | 0.483 | KEEP | 4 | Weakest beat record (3/4, surprises +0.11% avg, essentially in-line prints), biggest mover (avg abs 5.5%), 37.9x fwd, target -5.3% below price; watchlist Jan 19 |
| 6 | PAYX | 0.453 | KEEP | 4 | Falls on beats on average (reaction avg -1.4%, last4 -9/-2/+3/+2), surprises shrinking, rev decelerating; near watchlist Dec 18 |
| 7 | AZO | 0.314 | KEEP | 3 | ONLY actionable name (Dec 8, 3d) but weakest doctrine: beat-up 33% on 3 measured beats (NOT judgeable), fell on last three beats, revenue missed 7 of last 8 quarters, CFO departed Nov 25 |

**Borderline flags:** AZO is the honest borderline — it is kept only because the
field is the whole field and it is the sole actionable name; its reaction record
is unproven (3 measured beats) and what exists is bad (last three beats all
sold). PAYX's 57% beat-up rate barely clears the screen's 50% gate with a
negative average reaction. CTAS at 12 days and PAYX at 13 days sit just outside
the ~10-day actionable window; both are ranked in this run's field but their
prints are not executable until next week. GS's LOW_CASH_CONVERSION flag and
MS's three flags are bank-structure artifacts to be explained in research, not
assumed benign. FAST's single miss in 4q (3/4 beats) is the only miss in the
field.

**Split handed to the panel:** Actionable now: AZO. Near watchlist (report
Dec 17–18, rank and park): CTAS, PAYX. Watchlist (report Jan 14–19, rank and
park): GS, MS, BNY, FAST.
