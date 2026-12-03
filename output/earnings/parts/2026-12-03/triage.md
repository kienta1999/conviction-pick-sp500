> Run by: Muse Spark (unknown) — full panel

# Triage — earnings 2026-12-03

Screen: `output/earnings/shortlist_2026-12-03.json`, generated 2026-12-03 09:19:44.
Field of **7** — screen rebuilt with `uv run python scripts/screen.py --mode earnings`
(fetch already done by the parent, 503/503 ok). Identical 7 tickers to yesterday's
field (MS, BNY, VEEV, CTAS, PAYX, BAC, AZO); the funnel dropped the same names at
the reaction gate (AVGO, MU, COST, UNH, ACN, ADBE, CIEN, JBHT at beat→up ≤50%)
and JPM at the misses gate (2 consensus misses in 4 quarters).

**Split first (skill Phase 1): actionable vs watchlist.**

- **Actionable now (≤10 days): VEEV (Dec 3, 0 days — reports TODAY), AZO (Dec 8, 5 days).**
- **Watchlist: CTAS (Dec 17), PAYX (Dec 18), MS (Jan 14), BNY (Jan 15), BAC (Jan 15).**

**Field-size rule applied:** the whole field is 7 names, i.e. the skill's 4–9 band —
skip the cut, research all of them, say so. The actionable set alone is 2 names and
the screen, not the panel, made that the choice; the nearest watchlist names (CTAS,
PAYX) are included in the research anyway, which is exactly what the 1–3 rule's
"offer the watchlist names whose dates are nearest" asks for. No user is present in
this scheduled run to choose, so the full 7-name field goes to research and the
ranking carries the actionable/watchlist split. A 4-lens vote over the 2 actionable
names alone would be theater; the ranking's depth comes from the watchlist queue.

**VEEV timing note:** VEEV's cached date is today, Dec 3 (days_to_earnings 0.0).
Yesterday's run recorded it as a Dec 3 AMC print. Research batch 1 must confirm
the date and BMO/AMC against Veeva's IR page first — if the print has already
happened or the date moved, the actionable set is effectively AZO alone and the
writeup must say so.

**Borderline flags:** MS carries THREE earnings-quality flags (HIGH_ACCRUALS,
LOW_CASH_CONVERSION, RECEIVABLES_OUTRUN) yet passed stage 6b (7 → 7, dropped 0).
The screen kept it; research batch 2 must explain each flag (protocol Phase 2
earnings-quality note) rather than the panel assuming it away. PAYX carries one
flag (RECEIVABLES_OUTRUN) — same treatment. AZO's beat→up rate (33%) is NOT
judgeable — only 3 measured beats — so it is kept, not vindicated, on the
doctrine's central question.

| # | ticker | composite | KEEP/DROP | doctrine score | one-line reason |
|---|---|---|---|---|---|
| 1 | MS | 0.768 | KEEP | 6 | Biggest surprises in the field (+11.2% avg, 4/4) at 12.8x forward, but 3 earnings-quality flags and revenue decelerating (rev_accel −11.7pp); watchlist (Jan 14) |
| 2 | BNY | 0.715 | KEEP | 7 | Best reaction record in the field (87.5% beat→up, +2.5% avg move, worst only −2.0%), clean quality, 4/4 beats +9.2%; watchlist (Jan 15) |
| 3 | VEEV | 0.708 | KEEP | 8 | The actionable pick: 4/4 beats, revenue accelerating to +17.6% YoY, stock −15.1% in 21d (de-risked, not chased); print TODAY Dec 3, confirm AMC vs IR |
| 4 | CTAS | 0.489 | KEEP | 6 | Most reliable beater (4/4, 8/8 measured) but manages EPS to the decimal (+0.99% avg surprise) at 36.4x forward near its high; watchlist (Dec 17) |
| 5 | PAYX | 0.481 | KEEP | 5 | Low bar (consensus = own soft guide) but average reaction is negative (−1.4%) and it sold off on tone last print; 1 quality flag; watchlist (Dec 18) |
| 6 | BAC | 0.481 | KEEP | 3 | Weakest doctrine name: only 3/4 beats, +0.36% avg surprise with a −10.75 surprise trend, EPS YoY −14.1%; kept only because the field rule researches all 7 |
| 7 | AZO | 0.328 | KEEP | 4 | Other actionable name, but beat→up rate not judgeable (33% on 3 measured beats), revenue missed 4/4 in FY26, comps decelerating; print Dec 8 |

Nothing dropped. The panel evaluates 7 names; the executable decision is effectively
VEEV vs AZO, with CTAS/PAYX queued for the week of Dec 17–18 and the three banks
queued for mid-January.
