> Run by: Muse Spark (unknown) — full panel

# Triage — earnings mode, 2026-12-10

Shortlist: `output/earnings/shortlist_2026-12-10.json`, generated 2026-12-10 09:26:00 UTC
(rebuilt this run via `scripts/screen.py --mode earnings`; prices are Dec 9 closes).
9 candidates, funnel 503 → 9. Identical wave to 2026-12-09 except AZO is gone
(printed Dec 8 BMO) — the screen was rebuilt today, so the field is fresh by
construction, not reused.

## Actionable vs watchlist split

- **Actionable now (reporting within ~10 days): CTAS (Dec 17, 7 days).**
  **PAYX (Dec 22, 12 days)** sits just past the ~10-day line but is the only
  other December print in the wave — yesterday it was Dec 18 (9 days) and its
  date MOVED to Dec 22, confirmed by company PR Dec 8 — so it is carried as
  actionable-adjacent and researched with the actionable set rather than parked.
- **Watchlist (January wave): BLK (Jan 14, 35d), BNY (Jan 15, 36d), BAC
  (Jan 15, 36d), GS (Jan 19, 40d), FAST (Jan 19, 40d), MMM (Jan 19, 40d),
  PG (Jan 22, 43d).**
- Per the earnings skill's field-size rule, a 2-name actionable set means the
  **screen, not the panel, has made this decision**; a 4-lens vote over 2 names
  is theater. This is the scheduled daily full-panel run, whose standing
  instruction is to run the full panel and rank the whole wave (yesterday's run
  likewise paneled all 10 names in the wave). So the whole 9-name field is
  researched and ranked below, with the actionable/watchlist split carried into
  the final files. Honest headline: the only names worth trading this month are
  CTAS on Dec 17 and PAYX on Dec 22, and both are weak setups (penny beats,
  poor reaction records) — the strong names (GS, BLK, BNY) do not report until
  mid-January. Thin-field caveat: this run's pick, if any, is a re-underwriting
  of a January name or a weak December setup, not a fresh actionable trade.

## Data notes

- `ret_21d` lives inside each candidate's `print_reaction` block (not top
  level). It is present for all 9 names and `run_into_print_flag` is **False
  for all 9** — no name ran >15% into its print. Biggest 21-day move is PG
  +7.1% (at its 52-week high); GS is -6.3%, BAC -5.2%.
- No `print_reaction.note` says any rate is not judgeable — all nine
  `beat_up_rate` figures are computed on the screen's measured beats.
- Earnings-quality flags: GS `LOW_CASH_CONVERSION`, PAYX
  `RECEIVABLES_OUTRUN` — both flagged in the research briefs.

## Triage table (ordered by composite; all kept — field is the whole field)

| # | ticker | composite | KEEP/DROP | doctrine score | one-line reason |
| 1 | GS | 0.852 | KEEP | 8 | 4/4 beats +25.4% avg surprise, rev +22.5% TTM, beat-up 75%, -6.3% in 21d, ~11x fwd — strongest record, watchlist (Jan 19) |
| 2 | BLK | 0.766 | KEEP | 8 | Beat-up 87.5%, last four all up (+4/+7/+3/+6), +9.6% surprise, AUM-scale rev +19% — cleanest reaction record, watchlist (Jan 14) |
| 3 | BNY | 0.708 | KEEP | 7 | Beat-up 87.5%, last four all up, +9.6% surprise but shrinking (-3.7 trend), rev +11.8% — watchlist (Jan 15) |
| 4 | FAST | 0.462 | KEEP | 4 | 3/4 beats of +0.1% (penny beats), fell on 3 of last 4 prints, 37.3x fwd above target — weak record, watchlist (Jan 19) |
| 5 | PAYX | 0.457 | KEEP | 4 | 4/4 beats but fell on 3 of last 4 (-9% worst), surprise shrinking, RECEIVABLES_OUTRUN flag — actionable-adjacent (Dec 22) |
| 6 | CTAS | 0.449 | KEEP | 5 | 4/4 penny beats (+1.1%), beat-up 62.5%, rev accelerating +10.9% latest qtr, 36.0x fwd — only true actionable name (Dec 17) |
| 7 | PG | 0.432 | KEEP | 5 | 4/4 beats, smallest abs move (2.7%) so cheapest bet, but EPS YoY +0.5% (flat) and +7.1% in 21d at 52w high — watchlist (Jan 22) |
| 8 | BAC | 0.424 | KEEP | 4 | 3/4 beats of +0.2%, EPS YoY -14.2% (earning less than a year ago), -27% off 52w high — watchlist (Jan 15) |
| 9 | MMM | 0.422 | KEEP | 5 | 4/4 beats +4.9%, reaction splits on guide (raise +7%, reaffirm -7%), largest abs move 5.7%, rev +1.3% — watchlist (Jan 19) |

## Reaction record first (triage scoring, per the skill)

- **Best reaction records:** BLK (87.5% up, avg +3.1%, last four all up),
  BNY (87.5% up, avg +2.5%, last four all up), GS (75% up, avg +2.6%,
  last four -1/+9/+2/+5).
- **Worst reaction records:** PAYX (57.1% up, avg -1.4%, last four
  -9/-2/+3/+2 — fell on 3 of last 4, worst -9.4%), FAST (66.7% up, last four
  -3/-7/+5/-8, worst -7.5%), CTAS (62.5% up, avg +0.1%, last four
  -3/+7/-5/+1, worst -10.6%).
- **Cost of being wrong:** largest avg absolute moves are MMM 5.7%, FAST
  5.5%, CTAS 4.7%, BLK 4.6%; smallest are PG 2.7%, BAC 2.9%, BNY 3.0%.
- **Beat-record quality:** GS's +25.4% average surprise dwarfs the field
  (next best BLK/BNY +9.6%); FAST (+0.1%), BAC (+0.2%), CTAS (+1.1%) and
  PAYX (+1.8%, shrinking) are penny-beat names managing the number.
- **Revenue underneath:** GS +22.5% TTM, BLK +19.0%, BNY +11.8% lead;
  CTAS rev accelerating (+10.9% latest qtr vs +6.8% TTM); PG +2.8% TTM with
  flat EPS YoY and BAC EPS YoY -14.2% are the weakest earnings lines.
