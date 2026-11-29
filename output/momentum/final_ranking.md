> Run by: Muse Spark (Muse Spark) — full panel

# Final ranking — stock-pick-momentum, run 2026-11-29

## Consensus top 3 — the official pick

**LLY, EMR, ISRG** (in that order; output/momentum/consensus_2026-11-29.md; qualify = in the top 10 in ≥ 4 of 5 runs, ordered by Borda points). Computed by Borda over the last 5 rank10 runs **including today's ranking** (2026-11-25 → 2026-11-29): LLY 38 pts (5/5 runs), EMR 31 (4/5), ISRG 24 (4/5). One line on where they differ from today's Borda #1: today's #1 is **EMR** (31 pts), and it is also consensus #2 — the single pick and the consensus agree on EMR, while the consensus still carries LLY first on persistence (5/5 runs, #1 on 2026-11-26). Note: CBOE is #3 by points (26) but does not qualify (top 10 in only 3/5 runs), so ISRG takes consensus #3. The consensus only moves when several panels agree; today's #1 moved on the freshest backlog evidence, which is the system working as designed.

**Regeneration note:** `scripts/consensus.py --mode momentum --write` was run after today's rank10 rows were appended to `picks/ledger.csv`; the script's `consensus_2026-11-29.md` (top 3: LLY, EMR, ISRG) matches this section. Screen-only top 3 (today's shortlist, composite rank, no AI): CF, LLY, ABNB.

## The ranking table

Borda: rank 1 = 10 pts … rank 10 = 1. Prices are the 27 Nov 2026 closes from `shortlist_2026-11-28.json`. Analyst upside is the screen's analyst upside (mean target not in the screen JSON; implied mean = price × (1 + upside)).

| Rank | Ticker | Company | Sector / sub-industry | Price | Analyst upside | Fwd PE | Shortage | Irreplaceability | Borda | Appear. | #1 | Avg place | One-line case |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | EMR | Emerson Electric | Electrical Components & Equipment | $162.29 | +12.8% | 20.2 | 7 | 7 | 31 | 4/4 | 3 | 3.25 | Only true backlog + funnel shortage, priced like a plain industrial |
| 2 | LLY | Eli Lilly | Pharmaceuticals | $1,392.38 | +5.6% | 27.4 | 6 | 8 | 30 | 4/4 | 1 | 3.50 | Fastest compounder, GLP-1 #1, but shortage resolved and prices falling |
| 3 | WST | West Pharmaceutical Services | Health Care Supplies | $366.17 | +28.6% | 35.2 | 6 | 7 | 29 | 4/4 | 0 | 3.75 | GLP-1 shovel with qualification lock-in; yesterday's #1, still strong |
| 4 | CF | CF Industries | Fertilizers & Agricultural Chemicals | $119.50 | +8.8% | 10.1 | 7 | 6 | 27 | 4/4 | 0 | 4.25 | Real war-driven nitrogen shortage, but a cyclical commodity peak — trap flag |
| 5 | EW | Edwards Lifesciences | Health Care Equipment | $106.00 | +7.6% | 31.3 | 3 | 8 | 24 | 4/4 | 0 | 5.00 | TAVR #1, TAM-doubling catalyst at the Dec 4 investor day |
| 6 | ISRG | Intuitive Surgical | Health Care Equipment | $430.18 | +13.4% | 34.5 | 3 | 8 | 18 | 4/4 | 0 | 6.50 | da Vinci 5 upgrade cycle, but cutting prices, no shortage |
| 7 | V | Visa | Transaction & Payment Processing | $429.56 | +5.7% | 25.1 | 2 | 9 | 17 | 4/4 | 0 | 6.75 | Irreplaceable network, VAS +30%, but no shortage thesis |
| 8 | AMGN | Amgen | Biotechnology | $474.08 | −7.0% | 18.9 | 4 | 6 | 15 | 3/4 | 0 | 6.00 | MariTide obesity optionality, but a 2027 binary on a stock +45% YTD — trap flag |
| 9 | COP | ConocoPhillips | Oil & Gas Exploration & Production | $136.80 | +11.6% | 11.9 | 6 | 3 | 13 | 2/4 | 0 | 4.50 | Real 2026 oil shortage, but surplus returning and Brent −19% off peak — trap flag |
| 10 | MA | Mastercard | Transaction & Payment Processing | $666.96 | +8.4% | 28.8 | 2 | 8 | 10 | 4/4 | 0 | 8.50 | Duopoly toll-booth, services +19%, but no shortage thesis |

## Per-name thesis

**1. EMR — the pick.** See `final_pick_2026-11-29.md` for the full writeup. In short: backlog $8.2bn (+11% YoY), funnel $13bn (+17% YoY), Q4 orders +14%, power +25% in FY2026 with control systems +45%, #1 in DCS (~14% share), and hyperscalers buy DeltaV rather than build it. FY2027 guidance adj. EPS $7.25 (+10%), FCF $3.8–3.9bn. EV +15.5% clears the +15% guardrail — thinly, and the writeup says so plainly. The live risks are back-end-loaded long-cycle conversion (only ~70% of backlog converts within 12 months) and semis order moderation.

**2. LLY — the fastest compounder.** Q3 2026 revenue $24.4bn, +39% YoY; incretin revenue $16.1bn (Mounjaro $10.72bn +65%, Zepbound $5.35bn +49%); FY2026 guidance raised to $91–92bn; 62.8% of US branded GLP-1 prescriptions vs Novo 37.2%. The shortage is resolved (FDA list, Oct 2024) — the case is now volume compounding plus pipeline (retatrutide BLA planned Q1 2027, orforglipron) at ~40x earnings, with realized prices falling 15%. EV +18.1% clears the guardrail. The trap here is pricing, not in-sourcing: payers and the IRA are the disintermediation force, and a single-franchise company at 27.4x forward carries no margin for a pipeline stumble.

**3. WST — the GLP-1 shovel, still strong.** HVP components $466.7M in Q3, +20.3% organic, 53% of sales; GLP-1 HVP growing well into the 30s organically to just under 12% of revenue; 211 new HVP upgrade projects YTD; Q3 beat-and-raise (adj. EPS $2.66, FY26 guide $9.38–9.48). The qualification lock-in (12–24 months to switch a stopper in an approved filing; sources cite up to 36 months) is the moat. It was yesterday's #1 and single pick; today it falls to #3 only because EMR's contracted backlog is the fresher shortage evidence, not because anything in WST's story broke. EV +21.6% clears the guardrail. The receivables flag (RECEIVABLES_OUTRUN) was judged benign by research and verification — Q4 cash conversion is the test.

**4. CF — real shortage, cyclical peak.** Middle East disruptions removed ~9M metric tons of urea supply, >35% of European ammonia capacity curtailed, CF at 97% ammonia utilization YTD (effectively sold out), order book into Q1 2027, ~40% of North American nitrogen capacity. **Trap flag (ranked mode):** this is a war premium on a fungible commodity — a ceasefire, European gas normalization, or Chinese export resumption unwinds it fast, and Q3 urea/UAN prices were already lower YoY. At 10.1x forward it is the cheapest name in the set, which is why it ranks #4 despite the flag.

**5. EW — best moat, catalyst days away.** ~66% of the global TAVR market (Medtronic ~28%), Q3 sales $1.72bn (+11.2%), third straight beat-and-raise, TMTT +45.6%. The PROGRESS trial (NEJM, Oct 2026) cut death/HF events 33% in moderate-AS patients — a population management frames as potentially at least as large as severe AS. No shortage, so it cannot rank higher on this doctrine; the Dec 4 investor day (moderate-AS timing, 2027 guidance) is the near-term trigger.

**6. ISRG — monopoly, but pricing down.** 546 da Vinci placements in Q3 (+28%), installed base 12,094 (+12%), Q3 revenue $3.05bn (+22%), EPS beat — and shares fell ~8% on the print because first real competition (Medtronic Hugo, J&J Ottava) forced 3–5% per-procedure price cuts. No shortage; the explosive case is penetration runway, not a squeeze.

**7. V — strongest growth in 15+ years, guided deceleration.** FY2026 revenue $46bn (+15%), VAS +30%, 5.2B credentials, 66.3% operating margin, irreplaceability 9/10 — the best moat score in the field. But FY2027 guidance steps down to low-double-digit growth, client incentives rose 21% in Q4, and 25% of volume renews in FY2027. No shortage thesis.

**8. AMGN — obesity optionality, binary.** Repatha +37%, six growth drivers +27%, Q3 beat-and-raise (third FY26 guide raise). **Trap flag:** the whole explosive leg is MariTide Phase 3 readouts in early 2027 — Phase 2 efficacy (~20% weight loss) already lagged Lilly — on a stock +45% YTD and trading above its analyst mean target (−7.0% upside). The denosumab biosimilar cliff (−45% YoY) is live. The earnings-quality flag (RECEIVABLES_OUTRUN) was judged mostly benign.

**9. COP — the shortage is fading.** The 2026 Gulf-war oil shock was real (Brent peaked $126.41 on 30 Apr, OPEC+ spare capacity ~0.22 mb/d), and COP is +62.5% over 12 months. **Trap flag:** the IEA's November report sees surplus returning in Q4, Brent is already −19% off its peak, EIA forecasts $84 for 2027, and COP is a price-taker with production −4% YoY — the explosive phase looks behind, not ahead. Irreplaceability 3/10: barrels are fungible.

**10. MA — quality compounder, no shortage.** Q3 revenue $9.8bn (+14%), adj. EPS $5.31 (+21%), VAS +19% to 41% of revenue, #2 globally (~25% share vs Visa ~38%). Irreplaceable network, but no supply constraint — explosive upside would need a re-rating, not a squeeze.

## Just-missed names

- **UNP (Borda 4, 2/4 appearances)** — #1-revenue US railroad with a record intermodal run, but no shortage; the trade is entirely the $85B NS merger STB binary, with 97 parties now formally opposing and 21 state AGs against.
- **VEEV (Borda 2, 1/4)** — dominant life-sciences CRM (#1, 12 of top 20 on Vault CRM) but zero backlog visibility (majority of subscription orders are one-year terms), caught in the AI per-seat software de-rating (−16.6% since 23 Oct), with its Q3 print days away on 3 Dec.
- **ABBV (Borda 0, 0/4)** — quality 20%+ immunology grower (Skyrizi +24%, Rinvoq +23%), but no shortage, ~49% of revenue in two drugs, and the $10.9bn Apogee deal is dilutive until 2032.

## What the panel revealed

| Lens | Top pick | Runner-up | Conviction | Ranked #1 |
|---|---|---|---|---|
| A — Supply-chain | EMR | CF | 7/10 | EMR |
| B — Growth/momentum | LLY | WST | 8/10 | LLY |
| C — Quality/moat | EMR | V | 7/10 | EMR |
| D — Contrarian/risk skeptic | EMR | CF | 7/10 | EMR |

Single-pick tally (top pick 2 pts, runner-up 1): **EMR 6, LLY 2, CF 2, WST 1, V 1.** Three of four lenses converge on EMR — the only name with a contracted, dollar-denominated backlog — while B's LLY case is the fastest compounder in the field. The Borda order (EMR 31, LLY 30, WST 29, CF 27) is tight at the top: EMR beats LLY by one point, and WST by two. The strict-doctrine order at the top would not differ from the Borda order — EMR is #1 on three of four lenses, and its shortage evidence is the only one that is both contracted and multi-year. Yesterday's #1 (WST, 39 pts) falls to #3 today on identical screen data — the panel re-weighed the same evidence and put the fresher backlog story first, which is the consistency experiment measuring exactly this kind of lens movement.

## If forced to ONE

The strict trap-veto would land on **EMR** — the same as the Borda #1. EMR's disintermediation risk is low on all four lenses (hyperscalers buy DeltaV, they don't build DCS; the realistic substitute is a rival vendor, not in-sourcing), while the next two names carry live trap-adjacent risks: LLY faces payer/IRA pricing pressure on a single franchise, and WST faces competitor capacity catch-up (Datwyler/Stevanato) plus a receivables flag Q4 must clear. No adjudication conflict between the ranked #1 and the single pick.

## Return scenarios — top 3

Built on the shortage math, not bare multiples; anchored to the Q3/Q4 2026 baselines and the screen's analyst targets. Probabilities are reasoned, never a default 25/50/25. Label every number a research scenario, not a guarantee.

| Ticker | Price | Bear | Base | Bull | p_bear / p_base / p_bull | EV | EV upside |
|---|---|---|---|---|---|---|---|
| EMR | $162.29 | $140 (−13.7%) by 2027-Q2 | $190 (+17.1%) by 2027-Q2 | $230 (+41.7%) by 2027-Q4 | 0.25 / 0.50 / 0.25 | $187.50 | +15.5% |
| LLY | $1,392.38 | $1,050 (−24.6%) by 2027-Q2 | $1,700 (+22.1%) by 2027-Q2 | $2,000 (+43.6%) by 2027-Q4 | 0.20 / 0.55 / 0.25 | $1,645.00 | +18.1% |
| WST | $366.17 | $260 (−29.0%) by 2027-Q2 | $465 (+27.0%) by 2027-Q2 | $550 (+50.2%) by 2027-Q4 | 0.20 / 0.55 / 0.25 | $445.25 | +21.6% |

- **EMR:** bear = power/LNG capex pause + semis moderation, FY27 EPS ~$7.00 at ~20x; base = FY27 EPS $7.25 delivered, backlog converts, FY28 EPS ~$8.00 at ~24x; bull = $13bn funnel converts fast, power/LNG orders sustain double-digit growth, re-rate toward AI-infrastructure peers. Bear weighted 25% (not higher) because the contracted backlog cushions a demand air-pocket; bull held at 25% because conversion is back-end loaded. **EV +15.5% clears the +15% guardrail — thinly; the clear is carried by the bull case, and a base-only outcome would not clear it.** Market price sits between bear and base, closer to base. EMR trades below its implied analyst mean target (~$183).
- **LLY:** bear = realized-price erosion accelerates and retatrutide disappoints; base = ~30% revenue growth compounds at a roughly flat multiple; bull = retatrutide BLA (Q1 2027) and orforglipron expansion extend the lead. EV +18.1% clears the guardrail. Market price sits between bear and base. LLY trades below its implied analyst mean target (~$1,470).
- **WST:** bear = GLP-1 demand normalizes or oral formats shift volume, HVP decelerates, the receivables flag proves real; base = HVP keeps compounding ~20% organic at today's pricing (essentially the analyst mean target ~$471); bull = the shortage extends and price/mix keeps expanding. EV +21.6% clears the guardrail. Market price sits between bear and base, closer to base.

No top-3 name's EV upside is below the +15% guardrail.

## What was verified

Phase 3.5 (independent verifier subagent, `parts/2026-11-29/verification.md`): **10 CONFIRMED, 0 CONTRADICTED, 0 UNVERIFIED** — with caveats on three claims, all still confirmed:

- **EMR:** backlog $8.2bn (+11% YoY, book-to-bill 1.01), funnel $13bn (+17% YoY), power +25% / control systems ~45%, Q4 revenue $5.20bn / adj. EPS $1.86, FY27 adj. EPS $7.25 (+10%) — all confirmed exactly from the 4 Nov 2026 8-K and call transcript. Caveat: the DCS ">14% share" figure is GMI's headline; its detail figure is exactly 14.00% and other estimates are lower — quoted as "~14%" in this writeup. The backlog's next-12-month share fell to ~70% from ~75% — demand is stretching longer-dated.
- **LLY:** Q3 revenue $24.4bn +39%, incretins $16.1bn (Mounjaro $10.72bn, Zepbound $5.35bn), guidance $91–92bn, 62.8% vs Novo 37.2% of US branded GLP-1 prescriptions — all confirmed from the 29 Oct 2026 SEC Ex-99.1 and IQVIA-based prescription data (week of 18 Sep 2026 snapshot).
- **WST:** HVP $466.7M +20.3% organic / 53% of sales, 211 upgrade projects, adj. EPS $2.66, FY26 EPS guide $9.38–9.48 — all confirmed from the 29 Oct 2026 8-K/deck. Caveats: the ">30%" GLP-1 growth is stated for GLP-1 HVP overall, not elastomer-only; the 12–24 month qualification timeline is an industry estimate (the FDA July 2024 guidance confirms the filing/re-validation mechanism but gives no timeline), with some sources citing 24–36 months.

## Risk lens & leverage-safety note

Sector concentration: the top 3 are all healthcare-adjacent (EMR is the only industrial, and its growth leg is power/data-center capex). The highest-risk names are the cyclicals and binaries — CF and COP (commodity price-takers whose shortage is war-driven and reversible), AMGN (a 2027 MariTide binary on a stock +45% YTD) — versus the steadier compounders V/MA (no shortage, but duopoly moats) and EW/ISRG (device monopolies with procedure-driven growth). Drawdown reality: EMR is a cyclical industrial — a power/LNG capex pause or a cycle turn can take 20%+ off before the backlog story breaks; LLY fell on realized-price erosion even while growing 39%; ISRG fell ~8% on a beat. This is risk education, not advice — never a specific leverage multiple or position size. Cash-only per POLICY.md §2.

## Thesis-break / trap triggers to watch

- **EMR:** backlog shrinking QoQ, funnel contracting, power orders decelerating, or a customer announcing in-sourced control systems; semis orders rolling over faster than guided.
- **LLY:** realized prices falling faster than volume grows; retatrutide BLA delay or miss; Novo's oral Wegovy taking meaningful share.
- **WST:** Q4 receivables keep outrunning sales after management promised improvement; HVP organic growth decelerating to single digits; a qualified competitor winning a major GLP-1 program.
- **CF:** ceasefire / European gas normalization / Chinese urea exports resuming — any one unwinds the nitrogen premium.
- **COP:** IEA surplus confirmed in Q4 prints; Brent breaking below $85.
- **AMGN:** MariTide Phase 3 readout missing Phase 2 efficacy; wholesaler inventory keeps building while end-demand softens.
- **UNP:** STB rejecting the NS merger or imposing heavy conditions.
- **VEEV:** Q3 print (3 Dec) missing on Vault CRM migrations or guiding soft on the AI de-rating.

*Research output, not financial advice. Dated 2026-11-29. Run by Muse Spark — full panel.*
