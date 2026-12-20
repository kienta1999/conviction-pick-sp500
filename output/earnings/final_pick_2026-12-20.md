> Run by: Muse Spark (unknown) — full panel

# Earnings pick — 2026-12-20 — BNY (Plan B queue, no actionable-now trade)

**Plan B — buy the drift, do not hold through the print. BNY is a watchlist queue pick for its confirmed 2027-01-15 BMO print, to be re-verified within ~10 days; deploy nothing today.** The only actionable-now name, PAYX (2026-12-22), is rejected as the priced-in trap (see below), so there is no this-week trade.

> **NO SAFE FALLBACK (Gate B):** the 12–18 month probability-weighted EV is USD 148.68, only +5.7% above the USD 140.61 screen price, below the +15% guardrail. If the print goes wrong there is no acceptable long-term landing at this price on these scenarios — which is precisely why entry is Plan B, sized under POLICY.md section 1.5, and governed by the event exit rule, not the bear target.

## THE PICK

BNY (Bank of New York Mellon), Financials / asset management and custody, screen price USD 140.61, market cap about USD 95B, forward P/E 13.5x, analyst mean target USD 164 (+16.7%).

## Thesis

BNY is the rare name in this field whose own good news has actually been paid for: eight straight beats, beat-up rate 0.88, last four reactions +3%/+5%/+2%/+2% (newest first), average absolute reaction only 3.0% and worst -2.0%, with a confirmed report date and a multiple below its own history after a -4.9% 21-session slide. The FY26 guide was raised three times in 2026 and each raise was rewarded, and 9M26 run-rate already supports landing it. The catch is that the January print is really a 2027-outlook event: FY27 consensus implies another year of roughly 500bp of operating leverage, so merely delivering Q4 can read as the raise cycle ending. That asymmetry — cheap insurance from waiting, because rewarded beats have historically cost only about +2-3% to miss — is the whole case for Plan B over Plan A.

## Event plan

### The disqualifier checklist (Gate A1, run first)

- [ ] Stock up more than 15% over 21 sessions into the print — CLEAR: ret_21d -4.9%, run_into_print_flag false.
- [ ] Either of the last two prints was a beat the stock fell on — CLEAR: Q3 2026 beat, +3.2%; Q2 2026 beat, +5.1% (verified).
- [ ] Guidance raised between quarters — CLEAR: last raise was at the Q3 print in October 2026; no between-quarter raise found since.
- [ ] Report date not confirmed on company IR — CLEAR: CONFIRMED BMO Friday 2027-01-15, company announcement 2026-08-04, release about 06:30 ET (verified).
- [x] Expected move inside the name's own reaction_avg_abs_move — **TICKED**: probability-weighted expected event move is about +0.5% (35% beat-and-raise/outlook at +3%, 45% in-line at +0.5%, 20% miss-or-guided-soft at -4%), inside the 3.0% average absolute move. The front-expiry options move found in research (about ±9.6% over a month including the print, not a clean earnings straddle) is larger still. A ticked box means no Plan A trade; the name drops to Plan B.
- [ ] Next-quarter consensus implies an acceleration the last 2–3 quarters have not shown — CLEAR on Q1 2027 itself: consensus EPS USD 2.44 / revenue USD 5.69B is essentially flat versus Q4 consensus USD 2.34-2.36 / USD 5.72-5.73B. The acceleration risk sits in full-year FY27 (below), not in the next quarter.

### Gate A2, expected move

For Plan A the expected move (+0.5%) is inside the name's own 3.0% average absolute move — not an edge over what is priced, so holding through the print fails Gate A. For Plan B, A2 is computed on the drift: entry only occurs after a confirmed beat on EPS and revenue, a 2027 outlook at or above consensus-implied leverage, and a positive first session; conditional on that trigger, a further drift of roughly +2-4% over 20–40 sessions with an exit on a close back below the reaction-day close is positive expected value, and no capital is at risk if the trigger never fires.

### Which plan, and why

Plan B (default). Plan A would pay today, 26 days early, for a fourth consecutive guide raise that consensus already assumes, with December market levels still to flow through custody fees and the 2027 leverage question unanswered. Why not just wait for the number has no good answer here: the reaction record says waiting has cost about +2-3% on rewarded beats, while the guided-soft tail is about -4% to -6%.

### Pre-registered prediction

event_pred_dir: up. event_pred_move: +0.5%. event_implied_move: 3.0% (reaction_avg_abs_move; no clean earnings-day options straddle was found — the ±9.6% front-expiry figure spans a month and is not used as the implied move). These are the values to record in the ledger at pick time; this coordinator does not append the ledger.

### Entry

No position before the print. Enter on the session after the reaction session only if all three confirm: (a) beat on EPS and revenue versus consensus about USD 2.35 / USD 5.72B, (b) 2027 outlook raised or reaffirmed above consensus (FY27 EPS USD 10.39 / revenue USD 23.61B), not merely in line, (c) first full session after the print closes up. A pre-print dip toward about USD 132 with the guide intact is the alternative geometry research identified, but only on re-verification inside the actionable window — it is not an instruction to buy today.

### Event scenarios (single session, scenario sketches)

Beat-and-raise/outlook at-or-above consensus 35%, about +3%. In-line 45%, about +0.5%. Miss-or-guided-soft 20%, about -4% (toward USD 132-135). Anchored to last four reactions +3.2%/+5.1%/+2.2%/+1.9% and worst -2.0% in the screen window; the guided-soft tail is wider than history because options pricing and the leverage question say so.

### Exit rule (governs this position, not the bear target)

Plan B: hold the drift 20–40 sessions; exit immediately on a close back below the reaction-day close, and exit by session 40 regardless. On a gap down after entry, the same rule applies — a close below the reaction-day close is an exit, not a dip to add to. If the trigger never fires, no trade was taken and a close row with exit_price equal to price_at_pick and a thesis line saying the trigger never fired is still required. Come back within a few days after 2027-01-15 to record whether the trigger fired, and at the end of the drift horizon to record the event_exit close.

### What converts the trade into a hold

Nothing pre-stated. The fallback scenarios below are insurance analysis, not a conversion plan; Gate B already says the fallback EV does not clear +15%, so a disappointing print is an exit, not an accidental long position.

## The print

Q4 2026, confirmed BMO Friday 2027-01-15 (company announcement 2026-08-04, verified). Consensus EPS USD 2.34–2.36, revenue USD 5.72–5.73B (+10.4% year on year), Zacks updated 2026-12-18 / Finviz, verified. No whisper number found; estimate range is tight, suggesting the bar is well anchored to the raised guide.

## The record

| Quarter | Consensus EPS (USD) | Reported EPS (USD) | Surprise | Revenue growth | Next-session reaction |
|---|---|---|---|---|---|
| Q3 2026 | 2.26–2.27 | 2.37 | about +4.4–4.9% | +12% year on year | +3.2% |
| Q2 2026 | 2.20–2.23 | 2.45–2.46 | about +11.8% | +13% year on year | +5.1% |
| Q1 2026 | 1.93–1.96 | 2.24–2.25 | about +14–17% | +13% year on year | +2.2% |
| Q4 2025 | 1.91–1.98 | 2.02–2.08 | about +5–6% | revenue USD 5.18B | +1.9% |

Surprise average +9.6% over four quarters with trend -3.6: surprises are shrinking as estimates catch up, which caps beat-likelihood at 7/10 in research.

## Why the beats are real

Revenue grew +13%/+13%/+12% year on year in Q1–Q3 2026; fee revenue +12% and NII +15% year on year in Q3, though NII fell -2% sequentially on deposit-margin compression. Screen earnings quality shows no flags (accrual ratio 0.001, CFO/NI 0.94). The beats are revenue- and leverage-backed, not accrual-financed; the question is whether leverage repeats, not whether past EPS was manufactured.

## What's priced in (THE TRAP)

Priced-in score 5/10 (medium). For the defence: ret_21d -4.9%, about -11% over three months, -14.3% below the 52-week high, forward P/E 13.5x versus 3y/5y average P/E about 16.0x/15.4x, put-heavy options open interest. For the prosecution: +21% over 12 months, a guide raised three times, shrinking surprises, and consensus anchored to that raised guide — a merely in-line Q4 can read as the raise cycle ending. The trap is credible enough to block Plan A via the expected-move disqualifier, not credible enough to remove BNY from the queue.

## The reaction record

beat_up_rate 0.88, reaction_avg_move +2.5%, reaction_avg_abs_move 3.0%, reaction_worst -2.0%, last four +3%/+5%/+2%/+2% (newest first; newest two verified at +3.2%/+5.1%). This stock has historically paid for its own good news, in small, survivable increments — the cheapest cost-of-being-wrong among the quality names in the field.

## The guide

BNY guides granularly and raised three times in 2026: revenue from about +5% to mid of +12–13%, NII to +15%, expenses mid of +7–8%, operating leverage nearly 500bp (verified). Q1 2027 consensus EPS USD 2.44 / revenue USD 5.69B; FY27 consensus EPS USD 10.39 / revenue USD 23.61B (Zacks 2026-12-18, verified). FY26 delivery needs no unseen acceleration: 9M26 revenue +12.6%, expenses +6.5%. FY27 is the stretch: EPS +10.6% on revenue +5.0% implies another roughly 500bp leverage year against tougher comps after NII already softened sequentially. No between-quarter raise since October. Beat-but-guided-soft is the loss case, named explicitly in the event plan.

## The fallback

World's largest custodian, AUC/A USD 63.4T at 2026-09-30 (verified update from USD 62.6T in June), ROTCE 29.0% in Q3 2026, moat/AI-irreplaceability 8/10: switching costs are enormous, customers cannot in-source custody, and AI is deployed inside the platform. Buybacks under the April 2026 USD 10B authorisation and a dividend raised 19% to USD 0.63 support the stuck-holding case. Disaster case is a market drawdown compressing custody fees, cushioned by NII — a slower compounder, not franchise impairment. But Gate B stands: at USD 140.61 the fallback EV does not clear +15%.

## Scenarios and expected value (12–18 month fallback, bottoms-up)

Anchored to trailing revenue about USD 22.5B (FY26 consensus USD 22.48B) and FY27 consensus EPS USD 10.39, which at USD 140.61 is the 13.5x forward multiple.

- Bear USD 112 (-20.4%) by 2027-Q4: 2027 outlook guides revenue about +2% and leverage fades, EPS about USD 9.2, multiple compresses to about 12x. This bear target is the fallback bear case, **not the stop** — the event exit rule above governs.
- Base USD 156 (+11.0%) by 2027-Q4: FY27 EPS USD 10.39 delivered, multiple re-rates toward own-history about 15x.
- Bull USD 176 (+25.2%) by 2027-Q4: EPS about USD 11.0 on continued leverage and fee growth, multiple about 16x. Requires both leverage repetition and a benign market for custody fees simultaneously.
- Probabilities bear 28% / base 47% / bull 25%: bear is weighted above a default because FY27 consensus already assumes the leverage repeats and surprises are shrinking; bull needs two things at once. The bear case is not the most probable scenario, but it is close enough to base that honesty requires the NO SAFE FALLBACK warning.
- EV = 0.28 × 112 + 0.47 × 156 + 0.25 × 176 = USD 148.68, +5.7% versus USD 140.61. Gate B fails the +15% guardrail. Market-implied scenario: price sits between bear and base, closest to base discounted for guide risk; price is below the USD 164 analyst mean target, but that target largely pre-dates the December reset. Label: research scenarios, not guarantees.

## Key swing factors

2027 outlook language versus FY27 consensus leverage; NII sequential direction and deposit beta after the December hike; expense growth versus the 7–8% guide; December/January market levels flowing into custody fees; whether a fourth guide raise is delivered or the cycle ends.

## EPIC driver table

| Driver | Effect | Predictability | Independence | Consensus-gap |
|---|---|---|---|---|
| 2027 operating-leverage repeat | ✓ | — | ✓ | Consensus assumes about 500bp again; we say that is the unpriced question, falsified by outlook at/above FY27 consensus |
| Reaction-record asymmetry (paid beats, small abs move) | ✓ | ✓ | ✓ | Market prices a larger move than 3.0% history; Plan B harvesting drift only after confirmation is the gap |
| Custody-fee market beta | ✓ | — | — | No gap claimed; December levels are public |

These beat deprioritised drivers (Q4 EPS beat size, buyback pace) because Q4 delivery is already in consensus and buybacks do not decide the print reaction. There is a consensus gap, but it is about entry timing, not about BNY being misvalued by a wide margin — hence queue, not conviction size.

## Sizing note (POLICY.md)

Owner's pre-committed policy, not personalised advice. raw = (148.68/140.61 - 1) / (1 - 112/140.61) = 0.282. Earnings-mode cap 2% before halvings: size = min(2%, 2.5 × 0.282 = 0.71%) = 0.71%, halved for earnings event risk to 0.35%, halved again under the pilot regime to about 0.18% of investable capital, cash-only, one earnings position at a time, 15% system cap. The halving is not a penalty for this doctrine; it is the reason it is survivable. No size is deployed today under Plan B.

## Holding period and exit plan

Queue from today; decision point within ~10 days of 2027-01-15 on re-verification, entry only on the Plan B trigger the session after the reaction session, hold 20–40 sessions, exit on a close below the reaction-day close or by session 40. Thesis-break triggers before the print that cancel the queue: report date moving, negative pre-announcement, peer custody/bank prints revealing a sector problem, downward estimate-revision wave in the final two weeks, CFO departure. Leverage-safety: a single-session gap of 10–20% is a normal outcome in this mode generally, even if BNY's own history is tamer; leverage here is destructive and policy is cash-only. Risk education, not a leverage recommendation.

## Key risks

2027 outlook below consensus-implied leverage; NII falling sequentially again; expense creep; custody-fee pressure from December market levels; the raise cycle ending on an in-line print. Invalidation: outlook guide below about +5% revenue growth or without continued operating leverage.

## What was verified

Phase 3.5 verifier (parts/2026-12-20/verification.md): BNY date CONFIRMED BMO 2027-01-15; Q4 consensus USD 2.34–2.36 / USD 5.72–5.73B CONFIRMED; three FY26 guide raises CONFIRMED; FY27 consensus USD 10.39 / USD 23.61B and Q1 2027 USD 2.44 / USD 5.69B CONFIRMED; newest two reactions +3.2%/+5.1% match screen, exact beat_up 0.88 / abs 3.0% UNVERIFIED as screen calculations; AUC/A updated to USD 63.4T, ROTCE 29.0% Q3. PH screen date and newest reaction were CONTRADICTED (calendars about 2027-02-04 estimated, Q1 reaction -2.0% not +3%); BLK date UNVERIFIED/split and Q3 reaction +0.7% not screen +4%; GS date CONFIRMED 2027-01-19 BMO on secondary sources citing company PR, Q3 reaction -0.2% not screen -1%.

## The panel

Agent A (earnings-momentum): APH, conviction 6. Agent B (setup skeptic): BNY, conviction 6. Agent C (quality/moat): BNY, conviction 7. Agent D (contrarian): MS queue with PASS on any actionable pre-print trade, conviction 5. Adjudication: BNY wins on two top votes, Borda 35 (highest, 4/4 appearances), the only confirmed near-term date among the leaders, and the cleanest reaction record; APH's beat probability is higher but its bar is pre-raised to guide-top in a crowded register with an unconfirmed date; MS is cheaper but its Q1 2027 consensus requires a snap-back its run-rate does not support and its date is unconfirmed. The priced-in trap does not veto BNY from the queue, but the expected-move disqualifier vetoes Plan A. PAYX, the only actionable name, is rejected: beat_up_rate 0.57, last two reactions -9%/-2%, revenue consensus USD 1.64B above management's own about +4% guide, negative ESP.

## Screen metrics

Composite 0.672 (rank 5 of 37), price USD 140.61, forward P/E 13.5, revenue growth TTM 11.6%, operating margin 38.4%, beats 4/4, surprise average 9.6% trend -3.6, beat_up_rate 0.88, reaction_avg +2.5%, abs 3.0%, worst -2.0%, ret_21d -4.9%, target USD 164 (+16.7%), next_earnings verified 2027-01-15.

## Prior unclosed earnings picks (close-row discipline)

Ledger check (read only, nothing appended by this coordinator): 67 prior earnings single picks whose print date has passed still have no kind=close row, spanning 2026-09-17 FSLR through 2026-12-02 VEEV (print 2026-12-03), across tickers A, ADSK, AME, APH, BAC, BLK, BMY, BNY, CAT, CME, CPAY, FSLR, GS, IDXX, NTAP, OXY, PEP, PH, Q, REGN, VEEV. The only earnings close row found is 2026-09-22 PAYX event_exit. These need close rows; leaving them open forfeits the mode's realized-outcome purpose.

Disclaimer dated 2026-12-20: research output, not financial advice.
