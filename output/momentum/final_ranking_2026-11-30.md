> Run by: Muse Spark (muse-spark-1.3) — full panel

# Final ranking — stock-pick-momentum, run 2026-11-30

## Consensus top 3 — the official pick

**LLY, EMR, ISRG** (in that order; output/momentum/consensus_2026-11-30.md; qualify = in the top 10 in ≥ 4 of 5 runs, ordered by Borda points). Computed by Borda over the last 5 rank10 runs **including today's ranking** (2026-11-26 → 2026-11-30): LLY 41 pts (5/5 runs), EMR 31 (4/5), ISRG 30 (5/5). One line on where they differ from today's Borda #1: today's #1 is **GE** (38 pts), and it is also consensus #1 on the day only — GE appears in just 1 of 5 runs, so the consensus still carries LLY first on persistence (5/5 runs, #1 on 2026-11-26) and does not yet include GE at all. The consensus only moves when several panels agree; today's #1 moved on the freshest backlog evidence, which is the system working as designed — but a first-time #1 has not yet earned consensus status.

**Regeneration note:** `scripts/consensus.py --mode momentum --write` was run after today's rank10 rows were appended to `picks/ledger.csv`; the script's `consensus_2026-11-30.md` (top 3: LLY, EMR, ISRG) matches this section. Screen-only top 3 (today's shortlist, composite rank, no AI): ANET, EOG, LLY.

## The ranking table

Borda: rank 1 = 10 pts … rank 10 = 1. Prices are the 27 Nov 2026 closes from `shortlist_2026-11-30.json`. Analyst upside is the screen's analyst upside (mean target not in the screen JSON; implied mean = price × (1 + upside)).

| Rank | Ticker | Company | Sector / sub-industry | Price | Analyst upside | Fwd PE | Shortage | Irreplaceability | Borda | Appear. | #1 | Avg place | One-line case |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | GE | GE Aerospace | Aerospace & Defense | \$323.94 | +16.8% | 34.8 | 9 | 9 | 38 | 4/4 | 3 | 1.50 | Certified-duopoly engine shortage, total backlog >\$200bn, rival grounded |
| 2 | LLY | Eli Lilly | Pharmaceuticals | \$1,392.38 | +6.2% | 27.3 | 7 | 8 | 35 | 4/4 | 1 | 2.25 | Fastest compounder, GLP-1 #1, but shortage resolved and prices falling |
| 3 | CBOE | Cboe Global Markets | Financial Exchanges & Data | \$351.12 | +2.6% | 22.6 | 6 | 9 | 31 | 4/4 | 0 | 3.25 | Monopoly SPX venue, licence to 2051, structural 0DTE volume surge |
| 4 | ANET | Arista Networks | Communications Equipment | \$174.73 | +42.3% | 28.9 | 8 | 6 | 27 | 4/4 | 0 | 4.25 | Purest AI-networking shortage, but backlog proxy just turned — trap flag |
| 5 | ISRG | Intuitive Surgical | Health Care Equipment | \$430.18 | +13.4% | 34.5 | 3 | 7 | 20 | 4/4 | 0 | 6.00 | da Vinci 5 upgrade cycle, but cutting prices, no shortage |
| 6 | EW | Edwards Lifesciences | Health Care Equipment | \$106.00 | +7.6% | 31.3 | 4 | 7 | 18 | 4/4 | 0 | 6.50 | TAVR #1, TAM-doubling catalyst at the Dec 4 investor day |
| 7 | MA | Mastercard | Transaction & Payment Processing | \$666.96 | +8.4% | 28.8 | 3 | 8 | 16 | 4/4 | 0 | 7.00 | Duopoly toll-booth, VAS +19%, but no shortage thesis |
| 8 | UNP | Union Pacific Corporation | Rail Transportation | \$297.89 | +10.8% | 20.7 | 2 | 9 | 15 | 3/4 | 0 | 6.00 | Irreplaceable network, intermodal booming, but merger binary only |
| 9 | V | Visa | Transaction & Payment Processing | \$429.56 | +5.7% | 25.1 | 2 | 8 | 14 | 4/4 | 0 | 7.50 | Irreplaceable network, VAS +30%, but no shortage thesis |
| 10 | AMGN | Amgen | Biotechnology | \$474.08 | −7.0% | 18.9 | 3 | 5 | 5 | 4/4 | 0 | 9.75 | MariTide obesity optionality, but a 2028 binary on a stock above target — trap flag |

## Per-name thesis

**1. GE — the pick.** See `final_pick_2026-11-30.md` for the full writeup. In short: total backlog materially above \$200bn (commercial services >\$170bn + defence >\$30bn — corrected *upward* in Phase 3.5 verification, where the dossier had mislabelled the services figure as the total), Q3 orders \$19.0bn (+49% YoY), LEAP the only engine on the 737 MAX with the rival's GTF fleet grounded for 250–300-day shop visits, and FY2026 FCF guidance raised to \$9.1–9.4bn. EV +17.1% clears the guardrail. The live risks are LEAP delivery execution against the +15% target and the Q3 receivables flag (CFOA and FCF both −14% YoY while profit rose) — Q4 cash conversion is the test.

**2. LLY — the fastest compounder.** Q3 2026 revenue \$24.4bn, +39% YoY; incretin revenue \$16.1bn (Mounjaro \$10.72bn +65%, Zepbound \$5.35bn +49%); ~63% of US incretin prescriptions vs Novo's 36.6%; FY2026 guidance raised to \$91–92bn. The shortage is resolved (producing ahead of demand since March 2026, three-month buffer) — the case is now volume compounding plus pipeline (retatrutide: 20.9% head-to-head in T2D, TRANSCEND-T2D-2, Oct 2026; 28.3% in obesity without diabetes, TRIUMPH-1, May 2026) at ~27.3x forward, with realized prices falling 15% and Novo cutting US list prices to \$675/month from 1 Jan 2027. **EV +11.5% is below the +15% guardrail — flagged, not hidden.** The trap here is pricing, not in-sourcing: payers and the IRA are the disintermediation force, and a single-franchise company carries no margin for a pipeline stumble. The "4–6 years and \$5–10B to replicate" manufacturing figure is unverified — patents to 2036+ are confirmed, the replication estimate is not.

**3. CBOE — the cheapest genuine moat.** Exclusive 25-year S&P Dow Jones Indices licence signed end-Sep 2026, running through 2051 — Cboe is the sole venue for SPX index options, a product no customer can in-source. October 2026 set records (index-options ADV 6.9m, SPX 0DTE ADV a record 3.58m/day, 0DTE now 65% of SPX activity); Q3 net revenue \$712.2m (+18% YoY), options net revenue \$469.5m (+23%). At 22.6x forward it is the cheapest genuine moat in the dossier. **EV +10.0% is below the +15% guardrail — flagged.** The bear case is that 65% of SPX activity is now speculative 0DTE, the stock is up ~39% YTD, and analyst targets (\$320–\$359) cluster below the current price — much of the volume boom is priced in. Two dossier sub-details were dropped in Phase 3.5 as unsourced: "longest S&P agreement ever" and "S&P binary options".

**4. ANET — real shortage, copyable moat.** Q3 revenue \$3.66bn, +58.5% YoY — the fastest since IPO — FY2026 guidance raised a fourth time to ~\$13.3bn (+48%), first 2027 guide ~\$18.5bn, 10–13% above Street; datacenter Ethernet switch market +40–63% YoY. **Trap flag (ranked mode):** the backlog proxy just turned — deferred revenue fell \$26.4m sequentially in Q3, the first decline since Q2 2023, and 46.9% of Q3 revenue came out of the opening deferred balance — and Nvidia now outsells Arista in datacenter Ethernet switching (IDC Q1 2026: 21.5% vs 20.7%). Arista designs no switch ASICs (all switches run on Broadcom silicon) and hyperscalers can build white-box switches on the same silicon; its moat is software-only. At +42.3% analyst upside it is the cheapest-looking name on that metric, which is why it still ranks #4 despite the flag.

**5. ISRG — monopoly, but pricing down.** 546 da Vinci placements in Q3 (+28% YoY), installed base 12,094 (+12%), Q3 revenue \$3.05bn (+22%), procedures +15% — and first real competition (Medtronic Hugo, J&J Ottava) forced 3–5% per-procedure price cuts. No shortage; the explosive case is penetration runway (~15% of eligible procedures globally), not a squeeze. The GLP-1 demand-side disintermediator is live: six straight quarters of GLP-1-driven bariatric-procedure decline.

**6. EW — best moat, catalyst days away.** ~66% of the global TAVR market, Q3 sales \$1.72bn (+11.2%), third straight beat-and-raise, TMTT +45.6%. The PROGRESS trial (NEJM, Oct 2026) cut death/HF events 33% in moderate-AS patients — a population management frames as potentially at least as large as severe AS. No shortage, so it cannot rank higher on this doctrine; the Dec 4 investor day (moderate-AS timing, 2027 guidance) is the near-term trigger.

**7. MA — quality compounder, no shortage.** Q3 revenue \$9.8bn (+14%), adj. EPS \$5.31 (+21%), GDV +7%, VAS +19% to 41% of revenue, ~25% global share vs Visa ~38%. Irreplaceable network, but no supply constraint — explosive upside would need a re-rating, not a squeeze. Slow-burn bypass flag (stablecoins, account-to-account rails) noted, at volumes still a rounding error versus payments volume.

**8. UNP — irreplaceable rails, unapproved merger binary.** Q3 operating revenue \$7.20bn (+15% YoY, a record), but the headline is flattered by fuel surcharge roughly doubling — underlying freight growth is +6%. Domestic intermodal +13% YoY (5th consecutive record quarter). The trade is entirely the \$85bn Norfolk Southern merger STB binary, with 97 parties formally opposing and 21 state AGs against; the ~36% market-implied closure odds cited in the dossier are explicitly stale (September analysis). Ranked by only 3 of 4 lenses (B left it out).

**9. V — strongest moat score, guided deceleration.** FY2026 revenue \$46bn (+15%), VAS +30% to \$14bn, 5.2B credentials, 66.3% operating margin, irreplaceability 8/10. But FY2027 guidance steps down to low-double-digit growth, client incentives rose 21% in Q4, and 25% of volume renews in FY2027. No shortage thesis.

**10. AMGN — obesity optionality, binary.** Repatha +37%, six growth drivers +27%, Q3 beat-and-raise (third FY26 guide raise). **Trap flag:** the whole explosive leg is MariTide Phase 3 readouts in early 2027 — Phase 2 efficacy (~20% weight loss) already lagged Lilly's retatrutide (28.3% in TRIUMPH-1) — on a stock +42.6% over 12 months and trading *above* its analyst mean target (−7.0% upside). The denosumab biosimilar cliff (−45% YoY) is live. The earnings-quality flag (RECEIVABLES_OUTRUN) was judged mostly benign.

## Just-missed names

- **EOG (Borda 1, 1/4)** — record Q3 production (1,433 MBoed), revenue +49% YoY, \$2.2bn FCF, dividend raised 8% — but a commodity price-taker in a documented IEA supply surplus (1.7M bpd in Q4 2026, ~3.8M bpd expected in 2027), with WTI down ~20% in November. Only B ranked it, at #10.
- **COP (Borda 0, 0/4)** — in the shortlist but ranked by no lens: production down 2% YoY underneath a war premium that has already rolled over (Brent −23% in a month to \$89.42), IEA surplus returning, irreplaceability 2/10 — barrels are fungible.
- **WST — not ranked, not even screened.** Yesterday's #1 and single pick (Borda 29, 11-29) is absent from today's shortlist entirely: the screen dropped it at stage 6, operating margin 0.2288 vs a sector median of 0.2350 — a gate artifact by 0.6 points, not a thesis change. It cannot be ranked from outside the screened set, but the panel notes the drop is a margin-gate hair, and WST returns to the field if its margin prints above the median next screen.

## What the panel revealed

| Lens | Top pick | Runner-up | Conviction | Ranked #1 |
|---|---|---|---|---|
| A — Supply-chain | GE | ANET | 8/10 | GE |
| B — Growth/momentum | LLY | GE | 7/10 | LLY |
| C — Quality/moat | GE | LLY | 8/10 | GE |
| D — Contrarian/risk skeptic | GE | CBOE | 7/10 | GE |

Single-pick tally (top pick 2 pts, runner-up 1): **GE 7, LLY 3, ANET 1, CBOE 1.** Three of four lenses converge on GE — the only name with a contracted, dollar-denominated backlog — while B's LLY case is the fastest compounder in the field. The Borda order (GE 38, LLY 35, CBOE 31, ANET 27) is tight at the top: GE beats LLY by three points, and ANET's 4th place hides a split — ranked #2 by A and B, #9 by C, #4 by D — the widest disagreement in the field, and it is entirely about the trap: A and B buy the shortage, C vetoes the copyable moat. The strict-doctrine order at the top would not differ from the Borda order — GE is #1 on three of four lenses, and its shortage evidence is the only one that is both contracted and multi-year. Yesterday's #1 (EMR, 31 pts) is not in today's field at all — EMR fell out of the screen — and yesterday's #3 (WST) was dropped by the margin gate, so today's top 3 is a genuinely new field, not a reshuffle.

## If forced to ONE

The strict trap-veto would land on **GE** — the same as the Borda #1. GE's disintermediation risk is low on all four lenses (airlines and airframers cannot in-source a certified jet engine; the realistic substitute is a rival vendor fixing its product, not a customer building one), while the next two names carry live trap-adjacent risks: LLY faces payer/IRA pricing pressure on a single franchise, and CBOE faces a speculative-0DTE unwind on a stock up ~39% YTD. No adjudication conflict between the ranked #1 and the single pick.

## Return scenarios — top 3

Built on the shortage math, not bare multiples; anchored to the Q3 2026 baselines and the screen's analyst targets. Probabilities are reasoned, never a default 25/50/25. Label every number a research scenario, not a guarantee.

| Ticker | Price | Bear | Base | Bull | p_bear / p_base / p_bull | EV | EV upside |
|---|---|---|---|---|---|---|---|
| GE | \$323.94 | \$259 (−20.1%) by 2027-Q2 | \$389 (+20.1%) by 2027-Q2 | \$454 (+40.2%) by 2027-Q4 | 0.20 / 0.55 / 0.25 | \$379.25 | +17.1% |
| LLY | \$1,392.38 | \$1,050 (−24.6%) by 2027-Q2 | \$1,600 (+14.9%) by 2027-Q2 | \$1,850 (+32.9%) by 2027-Q4 | 0.20 / 0.55 / 0.25 | \$1,552.50 | +11.5% |
| CBOE | \$351.12 | \$300 (−14.6%) by 2027-Q2 | \$395 (+12.5%) by 2027-Q2 | \$455 (+29.6%) by 2027-Q4 | 0.25 / 0.50 / 0.25 | \$386.25 | +10.0% |

- **GE:** bear = GTF repairs accelerate, LEAP deliveries miss +15%, services pricing rolls over, Q3 receivables flag proves real, multiple compresses toward ~28x; base = the >\$200bn backlog converts at today's pricing, services grow low-double-digits with \$3.5–4bn incremental revenue in 2027, stock tracks toward its analyst mean target (~\$378) plus delivery; bull = shortage extends, LEAP beats +15%, spares pricing compounds, re-rate toward ~40x. Bear weighted 20% because the contracted backlog cushions a demand air-pocket; bull held at 25% because it needs both the GTF problem to persist *and* a re-rating. **EV +17.1% clears the +15% guardrail.** Market price sits between bear and base, roughly midway. GE trades below its implied analyst mean target (~\$378).
- **LLY:** bear = realized-price erosion accelerates (Novo's \$675/month cut from Jan 2027 starts a price war) and retatrutide disappoints; base = ~30% revenue growth compounds at a roughly flat multiple; bull = retatrutide BLA (Q1 2027) and orforglipron expansion extend the lead. **EV +11.5% is BELOW the +15% guardrail — flagged.** LLY stays in the ranking (the guardrail only blocks actionable single picks), but the reader sees it: at \$1,392 the explosive case is already substantially priced. Market price sits between bear and base. LLY trades below its implied analyst mean target (~\$1,479).
- **CBOE:** bear = 0DTE speculation unwinds, volumes mean-revert, the 2027 royalty step-up bites, stock falls toward the analyst cluster (\$320–\$359); base = the volume surge persists at a slower rate, licence moat holds, stock tracks its mean target (~\$360); bull = 0DTE growth extends into 2027 and the market pays up for the monopoly venue. **EV +10.0% is BELOW the +15% guardrail — flagged.** Market price sits between bear and base, closer to base. CBOE trades just below its implied analyst mean target (~\$360, from +2.6% screen upside) — but five firms reset targets to \$320–\$359 in November, all below the current price, which is itself a warning.

No other top-3 name's EV upside clears the guardrail — only GE does.

## What was verified

Phase 3.5 (independent verifier subagent, `parts/2026-11-30/verification.md`): **12 CONFIRMED, 1 CONTRADICTED, 1 UNVERIFIED** across 14 claims.

- **GE:** orders \$19.0bn +49% / CES +58%, adj. EPS \$2.25 +36%, FCF \$2.0bn with FY26 guidance raised to \$9.1–9.4bn, GTF groundings 650–835 with 250–300-day shop visits — all confirmed from the 20 Oct 2026 earnings release and call. **Contradicted:** the dossier's backlog arithmetic — total >\$170B / commercial services >\$170B / defence >\$30B cannot all hold. The \$170bn+ figure is the **commercial-services** backlog alone; defence adds \$30bn+ on top, so the true total is materially above **\$200bn**. The correction *strengthens* the thesis, and the dossier has been corrected in both its dated and pointer copies. LEAP ~70% share is the top of a 60–70% estimate range (trade press), and "CFM powers ~3 in 4 commercial flights" is GE Aerospace's wording covering GE and its joint-venture partners.
- **LLY:** Q3 incretins \$16.07bn, ~63% vs Novo 36.6% US share, realized prices −15%, Novo \$675/month from 1 Jan 2027 — all confirmed. Retatrutide's two figures resolve into two trials: 20.9% head-to-head in T2D (TRANSCEND-T2D-2, 28 Oct 2026) vs 28.3% in obesity without diabetes (TRIUMPH-1, 21 May 2026). **Unverified:** the "4–6 years and \$5–10B to replicate" manufacturing estimate — no source found; patents to 2036+ confirmed, and the dossier now softens the replication figures to an unsourced estimate.
- **CBOE:** 25-year S&P DJI licence through 2051, October index ADV 6.9m record, SPX 0DTE 3.58m record, Q3 net revenue \$712.2m — all confirmed. Two sub-details were unsourced and have been dropped from the dossier: "longest S&P agreement ever" and "S&P binary options".
- **ANET:** deferred revenue \$6,839.5m, down \$26.4m sequentially (first decline since Q2 2023, not "since 2024" as the dossier said), 46.9% of Q3 revenue drawn from the opening balance — confirmed; Nvidia passing Arista in datacenter Ethernet switching confirmed (IDC Q1 2026: 21.5% vs 20.7%).

## Risk lens & leverage-safety note

Sector concentration: the top 3 span industrials, healthcare, and financial exchanges — better spread than yesterday's healthcare-heavy top 3 — but the explosive legs are all single-thesis bets (one engine duopoly, one drug franchise, one options venue). The highest-risk names are the binaries and cyclicals — ANET (trap flag live, deferred-revenue crack confirmed), AMGN (a 2027 MariTide binary on a stock above its mean target), UNP (an unapproved merger binary), EOG/COP (commodity price-takers in a documented surplus) — versus the steadier compounders V/MA (no shortage, but duopoly moats) and EW/ISRG (device monopolies with procedure-driven growth). Drawdown reality: GE is a cyclical aerospace name at 34.8x forward — a delivery miss or a travel downturn can take 20%+ off before the backlog story breaks; LLY fell on realized-price erosion even while growing 39%; CBOE's 0DTE volumes are speculative by definition and can halve in a quiet tape. This is risk education, not advice — never a specific leverage multiple or position size. Cash-only per POLICY.md §2.

## Thesis-break / trap triggers to watch

- **GE:** backlog shrinking QoQ; LEAP deliveries missing +15% two quarters running; spare-parts backlog declining sequentially; Q4 receivables growing again with full-year FCF conversion below 100%; Pratt & Whitney announcing a materially faster GTF fix.
- **LLY:** realized prices falling faster than volume grows; retatrutide BLA delay or miss; Novo's oral Wegovy taking meaningful share; generic tirzepatide challenges (filed Jul 2026, Lilly sued Aug 2026) threatening the 2036 patent date.
- **CBOE:** 0DTE volumes mean-reverting; the 2027 royalty step-up proving larger than "de minimis"; prediction-market/event-contract substitutes gaining regulatory blessing.
- **ANET:** deferred revenue falling again in Q4; Nvidia widening its datacenter Ethernet lead; a hyperscaler announcing white-box scale-up Ethernet at volume.
- **ISRG:** rival robots (Hugo, Ottava) winning marquee hospital systems; per-procedure price cuts deepening past 5%.
- **EW:** Dec 4 investor day pushing moderate-AS timing out or guiding 2027 soft.
- **UNP:** STB rejecting the NS merger or imposing heavy conditions.
- **AMGN:** MariTide Phase 3 readout missing Phase 2 efficacy; wholesaler inventory keeps building while end-demand softens.
- **V/MA:** stablecoin or account-to-account rails reaching material volumes; a major merchant renegotiating interchange down.

*Research output, not financial advice. Dated 2026-11-30. Run by Muse Spark — full panel.*
