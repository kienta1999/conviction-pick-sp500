> Run by: Muse Spark (Muse Spark 1.3) — full panel

# Triage — earnings mode, 2026-12-09

Shortlist: `output/earnings/shortlist_2026-12-08.json`, generated 2026-12-08 09:29:16
(reused per protocol Phase 0 — generated <24h ago; prices are Dec 7 closes).
10 candidates, funnel 502 → 10 (stage 5d beat→up rate dropped 13 incl. NFLX, GE,
ADBE, SCHW, ACN, ISRG, AVGO, COST, FCX, TEL, STT, TDY, JBHT; stage 6 margin
dropped 6; JPM dropped at the record gate — 2 consensus misses in 4 quarters).
Identical field to 2026-12-08 — the screen was not rebuilt today, so the field
is unchanged by construction.

## Actionable vs watchlist split

- **Actionable now (reporting within ~10 days): CTAS (Dec 17, 8 days), PAYX
  (Dec 18, 9 days).** AZO printed Dec 8 BMO — its print has already happened,
  so it is no longer an actionable pre-print name; it stays in the field as a
  post-print record and is ranked last on doctrine, as yesterday.
- Per the earnings skill's field-size rule, a 2-name actionable set means the
  **screen, not the panel, has made this decision**; a 4-lens vote over 2 names
  is theater. The nearest watchlist names are **BLK (Jan 14, 36 days)**,
  **BNY/BAC (Jan 15, 37 days)**, then **GS/FAST/MMM (Jan 19, 41 days)** and
  **PG (Jan 22, 44 days)**.
- This is the scheduled daily full-panel run, whose standing instruction is to
  run the full panel and rank the whole wave; yesterday's run (2026-12-08)
  likewise paneled all 10. So the whole 10-name wave is researched and ranked
  below, with the actionable/watchlist split carried into the final files.
  Honest headline: nothing worth trading this week beyond CTAS on Dec 17 and
  PAYX on Dec 18, and both are weak setups (penny beats, poor reaction
  records) — the strong names (GS, BLK, BNY) do not report until mid-January.

## Data caveat — corrected from yesterday

Yesterday's triage said `ret_21d` was null for every candidate. That was a
read error: the values live inside each candidate's `print_reaction` block, not
at top level. `ret_21d` IS present for all 10 names and `run_into_print_flag`
is **False for all 10** — no name ran >15% into its print. Biggest 21-day move
is PG +5.8%; GS is -7.2%, BAC -5.8%. The priced-in assessment still uses
research (1- and 3-month moves, implied move) alongside these screen values.

## Screen refresh (after research, before the panel)

The screen was rebuilt at 2026-12-09 09:44 (fetch+screen, ~13 min — Yahoo was
slow). The new screen `shortlist_2026-12-09.json` has **9 candidates**: AZO
dropped out (it printed Dec 8; its next print, Mar 2, 2027, is outside the
45-day window) and PAYX's date corrected to **Dec 22 (13 days)**. Prices are
now Dec 8 closes: GS $806.23, BLK $1,135.08, BNY $147.08, FAST $52.89,
PAYX $115.80, CTAS $221.75, PG $177.08, BAC $46.54, MMM $191.49. Field order
by composite: GS, BLK, BNY, FAST, PAYX, CTAS, PG, BAC, MMM. The research
above (done on the 12-08 screen, Dec 7 closes) is unaffected except that AZO
is now out of the field — its Dec 8 print record stays in the dossier as
context. The panel ranks the 9-name field; AZO is not ranked.

## Triage table (ordered by composite)

| # | ticker | composite | KEEP/DROP | doctrine score | one-line reason |
|---|--------|-----------|-----------|----------------|-----------------|
| 1 | GS | 0.860 | KEEP | 8 | Biggest surprises in the field (+25.4% avg), 8/8 beats, beat-up 75%, last four -1/+9/+2/+5%, rev +23.0% YoY, -7.2% in 21d (not priced in); LOW_CASH_CONVERSION flag (bank — check) |
| 2 | BLK | 0.768 | KEEP | 9 | Best reaction record in the field (87.5% beat-up, last four all up +4/+7/+3/+6%), +9.6% surprises, rev +19.1%, clean quality flags; report date DISPUTED Jan 14 vs Jan 21 — research must resolve |
| 3 | BNY | 0.732 | KEEP | 9 | Best reaction record alongside BLK (87.5% beat-up, last four all up +3/+5/+2/+2%), clean flags, guide raised 3x in 2026; yesterday's pick |
| 4 | FAST | 0.487 | KEEP | 5 | Fastest sales (+15.5% rev YoY, rev_accel +0.042) but penny beats (+0.07% avg), quarter ~100% pre-announced via monthly sales, 37.4x; fell on 3 of last 4 prints |
| 5 | CTAS | 0.482 | KEEP | 7 | Accelerating revenue +10.9%, guide raised 4 straight, but penny beats (+0.98% avg) and 35.7x forward; actionable Dec 17; FTC UniFirst suit overhang |
| 6 | BAC | 0.473 | KEEP | 6 | Cheapest in the field (9.0x forward, +32% analyst upside, -27% off high), beat-up 71%, but only 3/4 beats, surprise trend -10.5 and EPS YoY -14.1% |
| 7 | PG | 0.472 | KEEP | 5 | 4/4 beats but small (+2.7% avg), rev growth only +2.8%, sitting AT its 52-week high, +5.8% in 21d; defensive, smallest avg abs move (2.7%) |
| 8 | PAYX | 0.471 | KEEP | 4 | Penny beats, fell on 3 of last 4 beats incl. -9%, guide-risk high, revenue decelerating (rev_accel -0.030); RECEIVABLES_OUTRUN flag (judged benign on 2026-12-06 — re-confirm); actionable Dec 18 |
| 9 | MMM | 0.425 | KEEP | 6 | 4/4 beats (+4.9% avg), beat-up 62.5%, but last four mixed (+6/+7/-2/-7%), rev growth only +1.3%; post-spin turnaround name |
| 10 | AZO | 0.300 | KEEP | 3 | PRINTED Dec 8 BMO — post-print record, not a pre-print candidate. Weakest setup: revenue missed 4/4, fell on last three beats, beat-up 33% on 3 measured beats is NOT judgeable, CFO departed Nov 25 |

No drops — field of 10 is below the ~12-15 triage target, so all are researched.
Borderline flags: AZO is kept only as a post-print record; on doctrine alone it
would be dropped. BAC's negative EPS YoY (-14.1%) against 3/4 beats is the
beat-quality question of the field. GS's LOW_CASH_CONVERSION flag (bank — likely
benign, say so explicitly) and PAYX's RECEIVABLES_OUTRUN flag need the
benign-vs-trap verdict in research. BLK's disputed report date (Jan 14 vs Jan 21)
must be resolved against BlackRock's IR page in research.

## Watchlist (reporting beyond the actionable window)

| Ticker | Report date | Days | One line |
|--------|-------------|-----:|----------|
| BLK | 2027-01-14* | 36 | Best reaction record; date disputed (Jan 14 vs Jan 21) |
| BNY | 2027-01-15 | 37 | 87.5% beat-up, serial raiser |
| BAC | 2027-01-15 | 37 | Cheapest, but EPS YoY -14.1% |
| GS | 2027-01-19 | 41 | Biggest surprises, -7.2% in 21d |
| FAST | 2027-01-19 | 41 | Penny beats, pre-announced quarter |
| MMM | 2027-01-19 | 41 | Print IS the FY27 guide event |
| PG | 2027-01-22 | 44 | At 52-week high, smallest moves |

\* BLK date disputed — do not trade on either date until BlackRock confirms.
