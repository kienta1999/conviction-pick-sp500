> Run by: Muse Spark (Muse Spark) — full panel

# Final ranking — stock-pick-momentum, run 2026-11-28

## Consensus top 3 — the official pick

**LLY, CBOE, VEEV** (in that order; output/momentum/consensus_2026-11-28.md; qualify = in the top 10 in ≥ 4 of 5 runs, ordered by Borda points). Computed by Borda over the last 5 rank10 runs **including today's ranking** (2026-11-24 → 2026-11-28): LLY 37 pts (5/5 runs), CBOE 28 (4/5), VEEV 23 (4/5). One line on where they differ from today's Borda #1: today's #1 is **WST** (39 pts), third by points in the window (24) but not in the consensus top 3 — it reached the top 10 in only 3/5 runs, so it does not qualify, and VEEV takes #3 on persistence. The consensus is a multi-day view that still carries LLY, CBOE and VEEV, while today's panel is today's view and puts WST first on the freshest shortage evidence. Note: CBOE is not in today's top 10 — today's triage dropped it for lack of a fresh shortage angle after its November run — so the consensus #2 is a name today's panel did not rank. The consensus only moves when several panels agree; today's #1 moved on the freshest evidence, which is the system working as designed.

**Regeneration note:** `scripts/consensus.py --mode momentum --write` was re-run after today's rank10 rows were appended to `picks/ledger.csv`; the script's `consensus_2026-11-28.md` (top 3: LLY, CBOE, VEEV) now matches this section. An earlier draft of this section had WST as consensus #3 on a hand-computed 4/5 appearances; the script shows WST in the top 10 in only 3/5 runs, so it does not qualify and VEEV (23 pts, 4/5) is #3 — corrected before commit. Screen-only top 3 (today's shortlist, composite rank, no AI): CF, LLY, ABNB.

## The ranking table

Borda: rank 1 = 10 pts … rank 10 = 1. Prices are the 27 Nov 2026 closes from `shortlist_2026-11-28.json`. Analyst upside is the screen's analyst upside (mean target not in the screen JSON; implied mean = price × (1 + upside)).

| Rank | Ticker | Company | Sector / sub-industry | Price | Analyst upside | Fwd PE | Shortage | Irreplaceability | Borda | Appear. | #1 | Avg place | One-line case |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | WST | West Pharmaceutical Services | Health Care Supplies | $366.17 | +28.6% | 35.2 | 8 | 8 | 39 | 4/4 | 3 | 1.25 | Only true shortage + lock-in moat, sold off after a beat-and-raise |
| 2 | LLY | Eli Lilly | Pharmaceuticals | $1,392.38 | +5.6% | 27.4 | 6 | 8 | 33 | 4/4 | 1 | 2.75 | Fastest compounder, GLP-1 #1, but shortage resolved and prices falling |
| 3 | CF | CF Industries | Fertilizers & Agricultural Chemicals | $119.50 | +8.8% | 10.1 | 8 | 7 | 30 | 4/4 | 0 | 3.00 | Real war-driven nitrogen shortage, but a cyclical commodity peak |
| 4 | ISRG | Intuitive Surgical | Health Care Equipment | $430.18 | +13.4% | 34.5 | 4 | 8 | 25 | 4/4 | 0 | 4.75 | da Vinci 5 upgrade cycle, but cutting prices, no shortage |
| 5 | V | Visa | Transaction & Payment Processing | $429.56 | +5.7% | 25.1 | 2 | 9 | 21 | 4/4 | 0 | 5.75 | Irreplaceable network, VAS +30%, but no shortage thesis |
| 6 | EMR | Emerson Electric | Electrical Components & Equipment | $162.29 | +12.8% | 20.2 | 6 | 6 | 18 | 3/4 | 0 | 5.00 | Best shortage-adjacent story: $8.2bn backlog +11%, Ovation +74% |
| 7 | MA | Mastercard | Transaction & Payment Processing | $666.96 | +8.4% | 28.8 | 2 | 9 | 17 | 4/4 | 0 | 6.75 | Duopoly toll-booth, services +19%, but no shortage thesis |
| 8 | EW | Edwards Lifesciences | Health Care Equipment | $106.00 | +7.6% | 31.3 | 4 | 8 | 15 | 4/4 | 0 | 7.25 | TAVR #1, durable ~11% compounding, not explosive, 31x |
| 9 | VEEV | Veeva Systems | Health Care Technology | $271.60 | +19.8% | 26.5 | 3 | 7 | 7 | 2/4 | 0 | 7.50 | Life-sciences cloud #1, but no backlog and AI-repricing drag |
| 10 | UNP | Union Pacific | Rail Transportation | $297.89 | +10.8% | 20.7 | 3 | 9 | 6 | 3/4 | 0 | 9.00 | Irreplaceable network, but upside is a binary merger |

## Per-name thesis

**1. WST — the pick.** See `final_pick_2026-11-28.md` for the full writeup. In short: HVP +20.3% organic to 53% of sales, GLP-1 >30%, >200 upgrade projects, 12–24-month qualification lock-in (sources cite up to 36 months), capacity 18–24 months out, Q3 beat-and-raise, stock ~16.5% off its high. EV +21.6% clears the +15% guardrail. The live risks are the 35.2x multiple and the receivables flag (Q4 cash conversion is the test).

**2. LLY — the fastest compounder, priced for it.** Q3 2026 revenue $24.4bn +39% YoY (volume +53%), guidance raised to $91–92bn, tirzepatide ~66% of revenue and #1 in GLP-1 at ~1.7x Novo's incretin revenue, patents to 2036 plus >$21bn of manufacturing build. But the acute shortage is resolved (FDA list removal 2 Oct 2024, corrected by Phase 3.5) and the story is now volume-vs-price: realized prices −15% in Q3, oral competition (Novo's oral Wegovy, Amgen's MariTide) and US price negotiation are the swing factors. EV +18.1% clears the guardrail, but the explosive case needs the oral + Medicare legs to outrun pricing pressure.

**3. CF — a real shortage on a cyclical peak.** ~9M mt of urea supply lost since Feb 2026 hostilities, >35% of European ammonia curtailed, CF at 97% utilization (YTD) and effectively sold out, order book into Q1 2027, world's largest ammonia producer at the low end of the cost curve, 10.1x forward. Q3: sales $1.86bn +12%, adj. EBITDA $833m; $1.3bn returned to shareholders over 12 months. But it is a commodity: peace restores ~9mmt in 4–6 months, and 10.1x reflects peak-cycle earnings. EV +8.6% is **below the +15% guardrail** — it stays in the ranking (the guardrail only blocks actionable single picks) but the reader should see the flag: the bear case is not a tail risk here, it is the cycle turning.

**4. ISRG — dominant franchise, wrong price action.** da Vinci #1 with ~60%+ robotics share, da Vinci 5 upgrade cycle plus a 300–400k procedures/yr cardiac runway, Q3 revenue $3.05bn +22%. But there is no shortage — prices are being *cut* (self-imposed ~3–5% instrument price cut, $450M settlement) — and the stock is −25.7% over 12 months. A quality compounder at 34.5x, not an explosive shortage bet.

**5. V — the moat without the shortage.** Largest payments network, 66.3% operating margin, FY2026 record $46bn revenue (+15%), cross-border +14% accelerating, value-added services +30%. Irreplaceability 9/10 — nobody in-sources Visa. But shortage 2/10: there is no supply constraint to ride, and at 25.1x the explosive case would need a re-rating, not a shortage.

**6. EMR — the best shortage-adjacent story.** Q4 FY2026 orders +14%, backlog $8.2bn +11% YoY, book-to-bill 1.01, funnel $13.0bn; Ovation power orders +74% in Q1 FY2026 including a 1.7 GW AI datacenter win. The caveat is conversion: only 70% of backlog converts within 12 months (down from 75%), and TTM revenue growth is just 4.5% — the backlog is real but the growth is not yet explosive.

**7. MA — same as V, one notch behind.** Q3 revenue +14%, value-added services +19%, BVNK acquisition ($1.8bn, closed Aug 2026). Duopoly toll-booth, irreplaceability 9/10, no shortage. Ranked behind V on growth and price (28.8x vs 25.1x).

**8. EW — durable, not explosive.** TAVR #1 (~55–66% global share vs Medtronic ~28%), Q3 sales $1.72bn +10.5%, third guidance raise of 2026, CMS final TAVR NCD plus the PROGRESS trial as catalysts. But shortage 4/10, 31.3x forward, and the JenaValve deal was blocked by the FTC (Jan 2026). A ~11% compounder at a full multiple.

**9. VEEV — repricing, not a shortage.** Best CRM quarter ever, 12 of the top 20 biopharmas committed to Vault CRM, Q2 FY2027 revenue $928M +18%. But no backlog (10-Q: >1-yr RPO "not significant", mostly 1-year orders) and the stock fell ~14% over 8 straight sessions in mid-Nov on AI-disruption repricing. Q3 results due 3 Dec 2026 — 5 days away, inside the POLICY.md 10-day earnings window.

**10. UNP — a merger binary, not a momentum pick.** Record Q3 (adj. EPS $3.53, +15%; 6% volume growth), irreplaceable network (9/10), but slack capacity and no shortage. The upside is the $85B Norfolk Southern merger (STB merits review; close guided H2 2027; $1.8B revenue + $1B cost synergies) opposed by BNSF/CSX/CPKC. Ranked #10 on the binary, not the business.

## Just-missed names

- **COP (6 Borda pts, 1 ballot)** — tied with UNP on points but ranked out on appearances (1/4 ballots vs UNP's 3/4). Q3 beat (EPS $3.34, FCF $4.0B, dividend +11%) but the IEA declared a Q4 crude surplus (1.7 mb/d) and Brent fell >20% in November; a price-taker with no shortage thesis.
- **ABBV (3 pts, 3 ballots)** — catalyst-rich autumn (Rinvoq vitiligo approval 23 Nov, Skyrizi subcu Crohn's 23 Oct, Q3 revenue $17.4bn +10.3%, guide raised to ~$67.8B) but no shortage, and IRA pricing is a live headwind from 2027.
- **AMGN (0 pts)** — no ballot ranked it. Q3 revenue $10.37bn +8%, but Repatha is threatened by Merck's oral Lipfendra (FDA-approved Jul 2026, $315/mo), Prolia −45% on biosimilars, MariTide readouts not until early 2027. Its RECEIVABLES_OUTRUN flag was judged mostly benign timing (receivables +8.2% tracks +8% sales; YTD FCF up to $8.6bn from $7.1bn).

## What the panel revealed

- **Convergence, not a split:** three of four lenses picked WST (A, C, D) and B had it as runner-up — the single-pick tally was WST 7, LLY 3, CF 2, and WST also won the Borda ranking (39 pts). Conviction vs consensus agree here: WST is both the conviction pick (3 #1 votes) and the consensus pick (4/4 ballots, avg place 1.25).
- **Where they disagreed:** B (growth) picked LLY — the fastest compounder — while D (contrarian) ranked LLY only 4th, on price deflation (−15% realized prices) and the resolved shortage. A and D both had CF #2 on the genuine shortage; C ranked CF only 7th, on the commodity-peak / cost-curve moat being weaker than a lock-in moat.
- **The field's honest shape:** only CF, WST (and partly EMR, LLY) carry a real shortage thesis. Most of the field is quality compounders without a supply constraint — MA/V, ISRG, EW, UNP all scored shortage ≤4. The panel ranked them anyway (that is what a ranked top 10 is for), but the writeup says plainly that the explosive case lives in the top 3.
- **The trap did not fire on the winner:** all four lenses rate WST's disintermediation risk low. The trap *did* shape the ranking — COP (irreplaceability 2/10) and AMGN (oral substitution proven) were left out or bottom-ranked for trap-adjacent reasons.

## If forced to ONE

**WST** — the strict trap-veto lands on the same name as the Borda #1. No divergence to report: the name with the strongest shortage, the strongest lock-in moat, and the post-beat sell-off is also the name the trap cannot touch. LLY would be the forced pick only if the panel weighted growth over shortage; it does not, and the price-deflation risk is the reason.

## Return scenarios — top 3

All targets are research scenarios, not guarantees. Prices are 27 Nov 2026 closes.

| Name | Price | Bear | Base | Bull | Probs (bear/base/bull) | EV | EV upside | Guardrail |
|---|---|---|---|---|---|---|---|---|
| WST | $366.17 | $260 by 2027-Q2 | $465 by 2027-Q2 | $550 by 2027-Q4 | 20 / 55 / 25 | $445.25 | +21.6% | **Passes** |
| LLY | $1,392.38 | $1,050 by 2027-Q2 | $1,700 by 2027-Q2 | $2,000 by 2027-Q4 | 20 / 55 / 25 | $1,645.00 | +18.1% | Passes |
| CF | $119.50 | $85 by 2027-Q2 | $140 by 2027-Q2 | $165 by 2027-Q4 | 30 / 45 / 25 | $129.75 | +8.6% | **FAILS — flagged** |

- **WST:** see `final_pick_2026-11-28.md` for the full build. Bear = GLP-1 normalizes / receivables flag proves real / multiple to ~25x. Base = HVP ~20% organic, >200 projects convert, FY2027 EPS ~$12.50 at ~37x. Bull = shortage extends, EPS ~$14 at ~39x. Market price sits between bear and base, below the implied analyst mean (~$471).
- **LLY:** Bear = price war deepens, realized prices fall further, oral competition wins share, multiple compresses. Base = volume outruns price, $91–92bn guidance delivered, oral Foundayo + Medicare legs add. Bull = retatrutide filing + oral expansion, pricing stabilizes. Probabilities 20/55/25: base most likely (demand still +39%), bear 20% (pricing is the live flank, not a tail), bull 25% (needs pricing to stabilize *and* the oral leg to scale). Market price sits closest to base, below it; LLY trades above neither its mean target (upside +5.6% implied) nor the bull case.
- **CF:** Bear = peace restores ~9mmt of supply, nitrogen prices roll over, peak-cycle earnings fall. Base = shortage persists into 2027, fall ammonia volumes among the highest in 10 years, buybacks continue. Bull = shortage extends, new capacity delayed, pricing holds. Probabilities 30/45/25: **bear weighted higher than usual because the doctrine's names are cyclicals and this one is a commodity peak** — the cycle turning is the central risk, not a tail. EV +8.6% is below the +15% guardrail: CF stays in the ranking, but the reader should not treat it as an actionable single pick at this price.

## What was verified

Phase 3.5 (independent verifier, `parts/2026-11-28/verification.md`): 9 of 10 claims CONFIRMED, 1 CONTRADICTED, 0 unverified. WST's HVP 53% / +20.3% / GLP-1 "well into the 30s", EPS $2.66 beat-and-raise, and 18–24 month capacity build all confirmed exactly; the pullback is ~16.5%, not ~12% (corrected). LLY's revenue/guidance/prices confirmed exactly; the FDA shortage-list removal date was corrected to 2 Oct 2024 (6 May 2026 was the court upholding it). CF's 97% utilization (YTD), order book into Q1 2027, ~9M mt urea lost, and >35% European curtailment all confirmed. The corrections do not change the ranking.

## Risk lens & leverage-safety note

Sector concentration: the top 3 span health-care supplies (WST), pharma (LLY), and fertilizer (CF) — no single-sector bet, but two of three ride the same GLP-1/biologics complex (WST supplies it, LLY sells it), so a GLP-1 demand shock hits both. The highest-risk names are the cyclicals (CF — commodity peak; WST at 35.2x — multiple risk) and the steadiest compounders are V/MA (no shortage, no explosion). Drawdown reality: WST fell ~16.5% in a month on a beat-and-raise; ISRG is −25.7% over 12 months; a high-beta cyclical at a full multiple can draw down 50%+ fast, which is brutal with margin. This is risk education, not a leverage recommendation — never a specific leverage multiple or position size.

## Thesis-break / trap triggers to watch

- **WST:** Q4 receivables keep outrunning sales; HVP growth decelerates to single digits for two quarters; a customer announces in-sourcing or a qualified competitor wins a major GLP-1 program.
- **LLY:** realized prices fall further while volume decelerates; oral Wegovy / MariTide take material share; Paragraph IV generic challenges advance past the 30-month stay.
- **CF:** a Middle East peace deal (supply restores in 4–6 months); China loosens urea export controls; natural gas price spike compresses margins.
- **Across the list:** backlog shrinking (EMR), pricing rolling over (ISRG already cutting), margins peaking quarter-over-quarter, a customer announcing in-sourcing (the trap firing).

*Research output, not financial advice. Dated 2026-11-28. Run by Muse Spark — full panel.*
