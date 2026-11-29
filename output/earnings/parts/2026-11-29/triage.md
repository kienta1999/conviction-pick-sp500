> Run by: Muse Spark (Muse Spark) — full panel

# Triage — earnings 2026-11-29

Screen: `output/earnings/shortlist_2026-11-28.json`, generated 2026-11-28 16:11:42 (reused — fresh, <24h old per the protocol's 1-day cache check; no rebuild). 4 candidates survived the funnel (503 → 407 profitable → 365 rev growth → 270 leverage → 18 in 45-day window → 14 mktcap ≥$20B → 13 record gate → 8 reaction gate → 4 op-margin gate).

**Field-size rule applied:** total field = 4, i.e. the 4–9 band — skip the cut, research all of them. The screen, not the panel, made the decision: only 4 names cleared the reaction + margin gates. Identical field to 2026-11-28.

**Split on days-to-earnings (45-day window):**
- **Actionable now (≤ ~10 days):** VEEV (Dec 3, 4d), AZO (Dec 8, 9d) — full research + panel.
- **Watchlist (further out):** CTAS (Dec 17, 18d), PAYX (Dec 18, 19d) — researched now, ranked and parked; they enter as already-screened candidates when their dates come within ~10 days.

Dropped at the gates (for the record): CPRT (2 consensus misses in 4q); UNH, ACN, MRVL, ADBE, CIEN (beat→up rate ≤50%); 4 more at the op-margin gate (names in `drops_2026-11-28.csv`); COO, HRL, KR, ULTA, CASY, LULU, NDSN, JBL below $20B mktcap.

| # | ticker | composite | KEEP/DROP | doctrine score | one-line reason |
|---|--------|-----------|-----------|----------------|-----------------|
| 1 | VEEV | 0.878 | KEEP | 9 | 8/8 beats, +5.42% avg surprise, revenue accelerating to +17.6% YoY, beat-up 0.625, stock −14.5% in 21 sessions — the field's only strong reaction record and the only name reporting within a week |
| 2 | CTAS | 0.642 | KEEP | 7 | Best business quality (record margins, 8/8 beats, guide raised 5 straight) but worst setup: 37.1x fwd, consensus at guide top, UniFirst FTC binary, date unconfirmed (ESTIMATED Dec 17) — watchlist, not actionable |
| 3 | PAYX | 0.578 | KEEP | 5 | Cheapest bar in the field (consensus = management's soft ~4% guide, 18.5x fwd) but the worst reaction record (beats sold, avg −1.38%, last print −8.8% on a beat); RECEIVABLES_OUTRUN quality flag; date ESTIMATED Dec 18 — watchlist |
| 4 | AZO | 0.373 | KEEP | 4 | Weakest of the four: only 3/4 beats (1 miss), revenue missed 4/4 per prior dossiers, comps fading, CFO departed Nov 25, beat-up rate not judgeable (3 measured beats); kept only because the field is 4 and the rule says research all |

**Borderline flags:**
- AZO's beat-up rate (0.333 on 3 measured beats) is explicitly not judgeable per the screen note — it was kept, not vindicated.
- PAYX carries the screen's only earnings-quality flag (RECEIVABLES_OUTRUN, recv/rev divergence +13.0%) — the research brief must explain it.
- VEEV's screen `reaction_last4` (+15%, −2%, +4%, −10%) was corrected by prior verifications (Q4 FY26 +4.0% not ~+11%, Q1 FY27 −0.07% not ~+8%, Q3 FY26 −9.8%) — research must re-derive reactions from closes, not trust the cached string.
- No name has `run_into_print_flag` set; no name is up >15% in 21 sessions into its print.
- No candidate was dropped in triage: with a 4-name field there is nothing to triage away, and a 4-lens vote over 4 names is the whole panel the screen allows. The single-pick decision is effectively VEEV vs the field, and the ranking is the real output.

**Research batches:** batch 1 = VEEV + AZO (actionable); batch 2 = CTAS + PAYX (watchlist).
