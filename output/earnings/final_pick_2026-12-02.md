> Run by: Muse Spark (Muse Spark) — full panel

# Earnings pick — VEEV (Veeva Systems) — 2026-12-02

**⚠️ NO SAFE FALLBACK — Gate B: 12–18 month expected value +5.1% is below the +15% guardrail. This is a trade with no acceptable place to land if the print goes wrong. Read the fallback section before anything else.**

## Gate A1 — Plan A disqualifier checklist (before any prose)

Plan A means holding through the Dec 3 print. The checklist decides whether Plan A is available at all. Three boxes ticked means Plan A is **not** available.

1. **Is the stock up >15% over the 21 sessions into the print? — CLEAR.** ret_21d −15.1% (screen). No run-up; the selloff is the de-risking.
2. **Was either of the last two prints a beat the stock fell on? — TICKED (marginal).** Q1 FY27 beat closed **−0.1%** next session — verified in Phase 3.5 (the screen's −2% overstates the decline; the researched figure is −0.1%, still down). Q2 FY27 beat rose +15.2%. One of the last two beats fell.
3. **Was guidance raised between quarters? — TICKED.** Nov 5 Investor Day: management said Q3 will "meet or exceed" guidance (8-K Nov 6); TAM raised \$20B → \$30B. A soft pre-announcement, which is a raise in substance.
4. **Is the report date not confirmed on the company's IR page? — CLEAR.** Dec 3 AMC confirmed by Veeva's own IR release Nov 12, 2026; re-verified in Phase 3.5.
5. **Is the expected move inside the reaction_avg_abs_move or the options-implied move? — TICKED (marginal).** Panel beat-and-raise mean **+11.0%** sits at the **±10.8%** options-implied move (EarningsWatcher Dec 1) and above the 9.13% realised average absolute move. The good news is priced; the thesis is inside the market's base case.
6. **Does next-quarter consensus imply an acceleration not shown in the run-rate? — CLEAR.** Q4 consensus \$940.75M is ~+1% QoQ, exactly management's FY27 arithmetic; FY28 +11.9% is a step-down from the current +17.6% run-rate, not an acceleration.

**Boxes 2, 3 and 5 are ticked — Plan A is NOT available. This publishes as Plan B.** All four lenses said Plan B for VEEV (A, B and C explicitly; D's NO TRADE is a Plan A veto and D endorses Plan B generally). The checklist is the doctrine's guardrail against exactly this situation: a great story talking its way past a bad setup in prose.

## Gate A2 — expected move

Probability-weighted expected move on the print itself, from the panel's scenario means (see "Event scenarios" below): 0.50 × (+11.0%) + 0.30 × (−5.3%) + 0.20 × (−12.5%) = **+1.4%**. Positive, but far inside the ±10.8% the options market charges — the expected move is not an edge over what's priced. That is the second, independent reason not to hold through the print. For Plan B, the pre-registered call is the drift move (+11.0% on a confirmed beat-and-raise), not the print gamble.

## Gate B — fallback (12–18 months)

Bear \$210 / base \$300 / bull \$350, probabilities 30% / 45% / 25% → EV = 0.30 × 210 + 0.45 × 300 + 0.25 × 350 = **\$285.50, +5.1%** over the \$271.60 price. **Below the +15% guardrail — NO SAFE FALLBACK.** The pick still publishes (Gate B is a warning, not a block, in this mode), but this is a trade with no acceptable place to land if the print goes wrong. The fallback math is unchanged from the Dec 1 run: prices, consensus and business facts are unchanged — the fresh screen is the same Nov 27-close data.

## The pick

**VEEV — Veeva Systems — \$271.60 (screen price; Finnhub Dec 1 close \$265.71) — Plan B.**

Veeva's quarter is effectively pre-announced — management said at the Nov 5 Investor Day that Q3 will "meet or exceed" guidance — and revenue is accelerating (+13.4% → +17.6% over eight quarters) with 39 consecutive EPS beats behind it. The stock has been punished anyway, down 15.1% in 21 days and ~18% off its Oct 23 high on the AI-disruption narrative, not on any fundamental break — so the market has de-risked into the print rather than run up into it. What isn't in the price is a clean Q4/FY28 guide that re-anchors growth near the current ~12% run-rate instead of the feared deceleration. The print itself holds little surprise; the trade is that the selloff has already priced the bad guide and the guide comes in merely fine.

**Pre-registered prediction (ledger row): event_pred_dir = up, event_pred_move = +11.0% (panel beat-and-raise mean), event_implied_move = 10.8% (options-implied; screen reaction_avg_abs_move 9.13%).**

This is the identical trade to the Nov 19–Dec 1 VEEV singles: one position at most.

## The event plan

### Disqualifier checklist — check before the event, in order

- [ ] **Report date moved?** A delayed filing is a red flag in itself — cancel the trade.
- [ ] **Negative pre-announcement before Dec 3?** Cancel.
- [ ] **A peer's print revealing a sector-wide problem** (e.g. a Salesforce CRM win at a top-20 pharma)? Cancel.
- [ ] **Estimate-revision wave downward in the final two weeks?** Cancel.
- [ ] **CFO departure before the print?** Cancel.

Any of these before the event is a reason to **cancel the trade**, not to size down.

### Entry

**Plan B:** enter **Mon Dec 7, 2026** — the first session after the print — **only if all three hold**: (1) EPS **and** revenue beat; (2) Q4 guide above **\$2.29 / ~\$941M**; (3) the **Dec 4 session closes up**. If any one fails, no trade is taken at all — the position stays cash, and a `kind=close` ledger row is still written with `exit_price` = price at pick and `exit_reason=event_exit`, saying the trigger never fired. A trade not taken is an outcome.

**One-position rule:** NTAP singles printed Dec 1 and their Plan B trigger (the Dec 2 session) is undecided at publication time. If NTAP's trigger fires, VEEV waits — one earnings position at a time. ADSK's Plan B trigger never fired (printed Nov 24, fell after hours), so no ADSK position is open — but its close row is still owed.

### Event scenarios (panel means; ranges in parentheses)

| Scenario | Probability | Expected move | What it means |
|---|---|---|---|
| Beat-and-raise | 50% | **+11.0%** (A +8–12, B +8–15, C +8–12, D +10–15) | Q3 beats and the Q4 guide holds the ~12% line with a ~\$40M FY raise |
| In-line | 30% | **−5.3%** (A/B/C −3–−6, D −5–−10) | A token raise or a Q4 guide at consensus reads as deceleration; consensus sits at guide-high, so "merely met" is a non-beat |
| Miss or soft guide | 20% | **−12.5%** (all four −10–−15) | A Q4 guide below ~\$938M or a raise well under ~\$40M breaks the streak; implied ±10.8% sets the scale |

Probability-weighted expected move on the print itself: 0.50 × 11.0 + 0.30 × (−5.25) + 0.20 × (−12.5) = **+1.4%** — positive but thin against a ±10.8% implied move, which is one more reason not to hold through it. These are scenario sketches over a single session. For Plan B, the pre-registered call is the drift move (+11.0% on a confirmed beat-and-raise), not the print gamble.

### Exit rule, written before the event

**Plan B:** hold for the drift, typically 20–40 sessions (~2027-01-05 to 2027-02-03). The drift thesis is dead the moment the stock closes back below its Dec 4 reaction-day close — that is an exit, not a dip to add to. Exit at the end of the drift horizon regardless of direction. On a gap *down* (trigger never fires): no trade is taken at all — the position stays cash, and a `kind=close` ledger row is still written with `exit_price` = price at pick and `exit_reason=event_exit`, saying the trigger never fired. A trade not taken is an outcome.

### What converts the trade into a hold

Only this, decided now: if the print is a beat-and-raise **and** the drift entry fires **and** the Q4 guide implies FY28 revenue above the \$4.13B consensus with Vault CRM commitments intact, the position may convert to the fallback hold at the end of the drift horizon instead of exiting. Anything short of that exits on the rule. This must be decided now, not in the moment.

## The print

**Thu Dec 3, 2026, after market close** — Q3 FY2027 (quarter ended Oct 31, 2026). Confirmed by Veeva's own IR release Nov 12, 2026; call 5:00 p.m. ET; prepared remarks ~4:05 p.m. ET. Consensus EPS **\$2.33–\$2.34** (Zacks \$2.33, MarketBeat \$2.34; Finnhub \$2.39 is an outlier) and consensus revenue **\$933.8–\$935.3M** (Zacks \$933.8M, MarketBeat \$935.26M; Finnhub \$953.7M is an outlier). **The bar is management's own guide** (Aug 26: revenue \$932–\$935M, EPS \$2.33–\$2.34) — a beat means exceeding management's own numbers. Zacks ESP 0.00%; zero estimate revisions in 60 days; FY27 EPS consensus flat at \$9.22. No whisper number found.

## The record

| Quarter | Consensus EPS | Reported EPS | Surprise | Revenue vs consensus | Guide | Next-session reaction |
|---|---|---|---|---|---|---|
| Q2 FY27 (Aug 26, 2026) | \$2.22 | \$2.35 | +5.9% | \$928.0M vs ~\$905M | Raised FY27 to \$3.682–\$3.687B / ~\$9.21 | **+15.2%** (verified) |
| Q1 FY27 (Jun 3, 2026) | \$2.14 | \$2.24 | +4.7–5.2% | \$882.9M vs \$857.7M | Raised FY27 +\$45M rev / +\$0.20 EPS | **−0.1%** (verified; essentially flat) |
| Q4 FY26 (Mar 4, 2026) | \$1.92 | \$2.06 | +7.3% | \$836.0M vs ~\$809M | Initiated FY27 above Street | **+4.0%** (verified) |
| Q3 FY26 (Nov 20, 2025) | \$1.95 | \$2.04 | +4.6% | \$811.2M vs \$792.8M | Raised FY26 | **−9.8%** (verified) |

4/4 EPS and revenue beats, 4/4 guide raises — and two of the last four prints flat-to-down. The beat is the base case; the guide is the swing factor. Screen reaction record: beat_up_rate 62.5% (8 measured), reaction_avg_move +4.3%, reaction_avg_abs_move 9.13%, worst −9.8%. (The Dec 1 writeup measured the Q2 reaction at +16.4% on a different basis; today's verification retains +15.2% as the majority-supported close-to-close move, Aug 26 close \$244.91 → Aug 27 close \$282.13.)

## Why the beats are real

Revenue is accelerating into the print: YoY +16.0% → +16.0% → +16.3% → +17.6–18%, driven by subscription (Q2 subscription +16%) and services. Non-GAAP operating margin is rock-steady at 44–45%. Earnings quality is clean: accrual ratio −0.076, CFO/NI 1.64, no flags — the EPS line is cash-backed, not manufactured. The one honest caveat: management's own Q3 guide (\$932–\$935M) implies deceleration to ~+15% YoY and +0.4–0.8% QoQ. Veeva typically beats its own guide by ~\$20M+ (Q4 FY26 by \$26–29M), so the beat must come from exceeding its own number, not from a low bar.

## What's priced in (THE TRAP)

- **Run into the print:** ret_21d −15.1%; ~18% below the 52-week high (\$325.99, Oct 22, 2026). No run-up — the selloff is the de-risking.
- **Options-implied move:** **±10.8%** (EarningsWatcher Dec 1) vs the screen's 9.13% average absolute reaction and a 10-year average of ±10.6%. **The implied move is LARGER than the historical average** — the market is pricing a bigger-than-usual swing.
- **Valuation:** forward P/E sourced ~34–35x (Zacks 33.95x, MarketBeat 35.44x, sourced Nov 30) — the screen's 25.9x is wrong and must not be used. Trailing ~44.6x.
- **Verdict:** the price has de-risked (down 15–18% on sector AI-disruption fears, not a company miss) but the options market has not — ±10.8% against a +11.0% expected beat-and-raise move means the good news is partly in the price. That is exactly the trap this mode exists to avoid by entering after the number.

## The reaction record

beat_up_rate 62.5% (8 measured beats), reaction_avg_move +4.3%, reaction_avg_abs_move 9.13%, reaction_worst −9.8%. Last four reactions, verified in Phase 3.5: **+15.2%, −0.1%, +4.0%, −9.8%**. The screen's last4 string ("+15%, −2%, +4%, −10%") is close on three entries but overstates the Q1 FY27 decline by ~2pp (researched −0.1%); the dossier has been corrected. What this stock has historically done with its own good news: it pays for the guide, not the beat — the biggest up move (+15.2%) came with a \$42M raise, and the Q3 FY26 beat-and-raise still fell 9.8%.

## The guide

Veeva guides quarterly and full-year, granular (total revenue, subscription split Commercial vs R&D & Quality, services, non-GAAP operating income and EPS). **Next quarter (Q4 FY27) consensus: EPS \$2.29, revenue \$940.75M; FY27 EPS \$9.22, revenue ~\$3.69B; FY28 EPS \$10.16, revenue \$4.13B** (Zacks, Nov 25, 2026 — verified in Phase 3.5). **Run-rate support: yes, arithmetically.** FY27 guide \$3.682–\$3.687B minus 9-month actuals (\$1,810.9M) minus Q3 at guide (~\$933.5M) leaves ~\$937–\$942M for Q4 — the \$940.75M consensus. **Guide history: raises at every print in the last year** (Q3 FY26, Q4 FY26, Q1 FY27 +\$45M/+\$0.20, Q2 FY27 +\$42M/+\$0.16). **Raised between quarters? Effectively yes** — Nov 5 Investor Day "meet or exceed" (Gate A1 box 3). The forward number the market is carrying is a fifth consecutive raise of roughly the usual ~\$40M; the run-rate supports the Q4 number itself, but a raise smaller than ~\$40M reads as deceleration.

## The fallback

Why this is a business worth owning for 18 months if the exit is ugly: Veeva is the system of record for life-sciences commercial and R&D workflows — Vault CRM + Vault (clinical, regulatory, quality, safety) + Crossix data, GxP-validated, deeply embedded in Top-20 pharma operating procedures. Switching costs are extreme (multi-year migrations; Vault CRM migration runs to end-2029, halfway). Vault CRM now 200+ customers live, 14 of top 20 biopharma selected (verified Nov 5 Investor Day). Net cash \$7.09B (\$7.24B cash, no borrowings, ~\$152M lease liabilities only), no debt to speak of. Irreplaceability 8/10. **But the fallback is not a safety net at this price** — see Gate B below. If this gaps down 15% on a guide cut that breaks the 4-quarter raise streak, that is a different, worse story than a gap on a noisy quarter.

## Scenarios & expected value (12–18 month fallback)

| Scenario | Price | % vs \$271.60 | By | What happens |
|---|---|---|---|---|
| Bear | \$210 | −22.7% | 2027-Q2 | The print misses AND the miss reveals something structural — the raise streak breaks, Vault CRM commitments stall, the AI-disruption de-rating persists |
| Base | \$300 | +10.5% | 2027-Q2 | The business compounds roughly as the last four quarters did; guide raises continue at ~\$40M; multiple holds near current levels |
| Bull | \$350 | +28.9% | 2027-Q3 | The beat-and-raise cadence continues and the multiple re-rates as Falcon/Vault AI monetisation shows up in the numbers |

Probabilities — bear 30%, base 45%, bull 25% (not a default 25/50/25). Base is the most likely path because the business is compounding at 16–18% with a clean balance sheet; bear is elevated at 30% because the AI-disruption de-rating is already in motion and a broken raise streak would confirm it; bull is 25% because a re-rating needs Falcon/Vault AI revenue evidence that management says arrives next year, not this quarter.

**Expected value:** EV = 0.30 × 210 + 0.45 × 300 + 0.25 × 350 = **\$285.50**, **+5.1%** over the \$271.60 price. **Gate B: +5.1% is below the +15% guardrail — NO SAFE FALLBACK.** The pick still publishes (Gate B is a warning, not a block, in this mode), but this is a trade with no acceptable place to land if the print goes wrong. The market-implied scenario: the current price sits closest to base — it is not at the bull case, but the bull case is only +28.9% away while the bear case is −22.7% away. The stock trades below the analyst mean target of \$325.51.

Label every number a research scenario, not a guarantee.

## Key swing factors

1. **The Q4 FY27 guide** — above \$2.29 / ~\$941M with a ~\$40M FY raise, or below. This decides the trade.
2. **Vault CRM migration pace** — 14 of top 20 selected; any stall or Salesforce win-back changes the 18-month story.
3. **The AI-disruption narrative** — Falcon/Vault AI monetisation language on the call; a soft word here swamps a clean quarter.
4. **Subscription growth** — below ~15% breaks the re-acceleration story.
5. **The options-implied move (±10.8%)** — the market's own base case; a beat smaller than it earns nothing.

## EPIC driver table

| Driver | Effect | Predictability | Independence | Consensus-gap |
|---|---|---|---|---|
| Q4 guide / fifth straight raise | ✓ | ✓ | ✓ | The market expects a raise; our edge is only in sizing it at ~\$40M vs a token raise — a falsifiable, narrow gap |
| Vault CRM migration + AI monetisation (Falcon/Vault AI) | ✓ | — | ✓ | Street prices AI as a threat to Veeva; the Nov 5 evidence (TAM \$30B, Vault AI at 10% of Vault sub) says it is a product line — unproven in revenue yet |
| The 15–19% de-rating into the print | ✓ | ✓ | — | The selloff is visible to everyone; no gap here, only a cheaper entry |

Why these drivers beat the deprioritised ones: the quarter itself is pre-announced good (no edge there), and the balance sheet / buyback is real but small (~\$1.6B authorisation) relative to a ±10.8% swing. A thesis with no consensus gap is just buying beta — here the only genuine gap is on the guide's *size*, which is why the trade is Plan B (wait and see the number) rather than Plan A.

## Sizing note (from POLICY.md)

The owner's pre-committed policy, applied with this pick's numbers — not personalised advice. EV \$285.50, price \$271.60, bear \$210:

- raw = (285.50 / 271.60 − 1) / (1 − 210 / 271.60) = 0.051 / 0.227 = **0.23**
- size = min(2%, 2.5 × 0.23) = **0.56%** of investable capital (2% per-pick cap for earnings mode, POLICY.md §1.5)
- Halved (earnings halving — applies to every pick in this mode by construction): **0.28%**
- Halved again (pilot regime, POLICY.md §5): **~0.14%**

**~0.14% of investable capital.** Cash-only, no leverage. One earnings position at a time: ADSK's Plan B trigger never fired (printed Nov 24, fell after hours), so no ADSK position is open — but its close row is still owed. NTAP singles printed Dec 1 — if its trigger fires on the Dec 2 session, VEEV waits or is skipped. VEEV is the identical trade to the Nov 19–Dec 1 singles: one position at most.

## Holding period & exit plan

**Plan B horizon:** 20–40 sessions after the Dec 7 entry (~2027-01-05 to 2027-02-03), with the exit rule in "The event plan" above. **Base target \$300 by ~2027-Q2; bull target \$350 by ~2027-Q3 if the raise cadence continues and Falcon/Vault AI monetisation shows up; exit if the stock closes back below its Dec 4 reaction-day close, or if any thesis-break trigger fires.** The bear target (\$210) is the fallback bear case, **not** the stop — the event exit rule, not the bear target, governs this position.

**Thesis-break exit triggers:** the report date moving (a delayed filing is a red flag in itself); a negative pre-announcement; a peer's print revealing a sector-wide problem (e.g. a Salesforce CRM win at a top-20 pharma); an estimate-revision wave downward in the final two weeks; a CFO departure before the print. Any of these before the event is a reason to **cancel the trade**, not to size down.

**Leverage-safety note:** a single-session gap of 10–20% is a normal outcome here, not a tail — this is the mode where leverage is most obviously destructive. Cash-only, per POLICY.md §2. This is risk education, not a leverage recommendation.

## Key risks

- **Beat but guided soft** — the loss case: Q4 guide below ~\$938M or a raise well under ~\$40M. The quarter is pre-announced; the guide is the trade.
- **The AI-disruption narrative** — any soft language on Falcon/Vault AI, or a big-pharma AI announcement, can swamp a clean quarter (cf. Q3 FY26: beat + raise, stock down 9.8%).
- **Revenue deceleration** — Q3 guide implies ~15% growth vs 18% in Q2; subscription below ~15% breaks the re-acceleration story.
- **High absolute multiple** (~34–35x forward) into a ±10.8% implied move: a disappointment is punished disproportionately.
- **Screen staleness** — screen prices are Nov 27 closes; the Finnhub Dec 1 close (\$265.71) is already 2.2% lower. The entry price on Dec 7 will differ from the \$271.60 reference.

## What was verified

Phase 3.5 verification (`output/earnings/parts/2026-12-02/verification.md`): **VEEV publishable; nothing changes top-3 order or the VEEV date; no re-adjudication required.** VEEV date CONFIRMED (IR Nov 12); consensus = management's own guide CONFIRMED; Q2 print and +15.2% reaction CONFIRMED; Q4 consensus (\$2.29 / \$940.75M) CONFIRMED; Investor Day facts CONFIRMED (200+ Vault CRM live, 14 of top 20 selected, TAM \$20B → \$30B, "meet or exceed"). Two corrections: (a) the screen's reaction_last4 second entry (−2%) disagrees with the researched Q1 FY27 reaction (−0.1%) — the researched figure is preferred, and it still ticks Gate A1 box 2; (b) BNY's "raised three times in 2026" is only partially documented (two raises confirmed: ~100bps → 400bps → ~500bps operating leverage; the April step is unverified) — immaterial to the ranking. MS date stays ESTIMATED Jan 14 BMO (Zacks Jan 21 dissent real); BNY date stays ESTIMATED Jan 15 BMO (Jan 11/12 dissents real); CTAS date stays ESTIMATED Dec 17 BMO; AZO Dec 8 BMO and PAYX Dec 18 BMO stay vendor-estimated.

## The panel

Four independent lenses, all from `output/earnings/research_dossier_2026-12-02.md`:

| Lens | Top pick | Runner-up | Plan | Conviction |
|---|---|---|---|---|
| A — Earnings-momentum analyst | VEEV | BNY | B | 7/10 |
| B — Setup / positioning skeptic | VEEV | MS | B | 6/10 |
| C — Quality / moat investor | VEEV | BNY | B | 7/10 |
| D — Contrarian / risk skeptic | NO TRADE | MS | B | 6/10 (in the no-trade verdict) |

Single-pick tally: **VEEV 6, BNY 2, MS 2** (top pick 2, runner-up 1) — VEEV is the top pick of 3 of 4 lenses. Borda: **VEEV 37, BNY 36, MS 35** — a near-tie at the top, adjudicated on doctrine, not mechanically: VEEV is the only actionable name with a company-confirmed date and a live trigger this week; BNY and MS report in mid-January and are watchlist names. Adjudication: the panel's name is VEEV, but the Gate A1 checklist (boxes 2, 3, 5 ticked) overrules any Plan A reading — Plan A is not available, so this publishes as Plan B. D (the skeptic) is the only lens whose verdict is a Plan A veto in full, and its reasoning — the beat is pre-telegraphed, the implied move exceeds the historical average — is the checklist in prose form.

## Screen metrics (VEEV, from shortlist_2026-12-02.json)

| Metric | Value |
|---|---|
| Price | \$271.60 |
| Market cap | \$44.0B |
| Forward PE | 25.9x (screen; sourced ~34–35x — use the sourced figure) |
| Trailing PE | 44.6x |
| Analyst mean target | \$325.51 (+19.8%) |
| Revenue growth (TTM) | +10.9% |
| Revenue YoY (latest qtr) | +17.6% |
| EPS beats 4q / 8q | 4 / 8 |
| EPS surprise avg 4q | +5.42% |
| Beat-up rate | 62.5% (8 measured) |
| Reaction avg move | +4.3% |
| Reaction avg abs move | 9.13% |
| Reaction worst | −9.8% |

---

*Disclaimer — 2026-12-02. This is research and education, not personalised investment advice. Figures are sourced as noted (screen, Zacks, MarketBeat, Finnhub, company filings) and may be revised; scenario prices are research estimates, not guarantees. No position was taken and no order was placed.*
