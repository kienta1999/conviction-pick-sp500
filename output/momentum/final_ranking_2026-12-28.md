> Run by: Muse Spark (unknown) — full panel

# Momentum ranked top 10 — 2026-12-28

Fresh screen: `shortlist_2026-12-28.json` generated 2026-12-28 16:10:29 UTC (prior screen 2026-12-26 09:35:34 was >24h old, so Phase 0 cache reuse did not apply; fetch.py ran — first pass timed out at 87% under parallel-coordinator load, a parallel coordinator's fetch completed the shared cache, then screen.py --mode momentum ran fresh), 50 candidates, triaged to 14. Prices and targets are screen values. **Consensus top 3 (official, 5 runs 2026-12-24 to 2026-12-28): AVGO, LLY, APH** — see `consensus_2026-12-28.md`. Today's Borda #1 and single pick are both AVGO, which is also consensus #1; today's #2 MSFT is not yet a consensus qualifier (top 10 in only 3 of 5 runs).

## The ranking

| rank | ticker | company | price | analyst target (upside) | fwd PE | shortage /10 | irreplaceability /10 | Borda | appearances | #1 votes | avg place | one-line case |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | AVGO | Broadcom | 398.38 | 502.07 (+26.0%) | 12.9 | 9 | 8 | 36 | 4/4 | 3 | 2.00 | $186B RPO + $125B FY27 AI guide at 12.9x; trap flag: $130.5B purchase commitments, ~$50B expected guarantee exposure |
| 2 | MSFT | Microsoft | 466.63 | 635.32 (+36.2%) | 19.3 | 8 | 8 | 26 | 4/4 | 0 | 4.50 | $677B RPO, Azure demand above supply, derated multiple; trap flag: OpenAI concentration, capex/FCF pressure |
| 3 | LLY | Eli Lilly | 1349.81 | 1531.43 (+13.5%) | 26.5 | 7 | 9 | 26 | 4/4 | 0 | 4.50 | Incretin leader, volume-led growth, patent to ~2036; trap flag: Novo contest, tirzepatide ~66% of sales, price declines |
| 4 | APH | Amphenol | 78.47 | 109.68 (+39.8%) | 21.3 | 7 | 6 | 24 | 3/4 | 1 | 3.00 | Orders +99%, 1.19x book-to-bill interconnect bottleneck, most target headroom; trap flag: dual-sourcing, copper-to-optics shift |
| 5 | META | Meta Platforms | 736.89 | 840.88 (+14.1%) | 20.7 | 7 | 9 | 23 | 4/4 | 0 | 5.25 | Owned scarce attention, price+volume rising; trap flag: capex/legal drag, attention competition |
| 6 | HWM | Howmet Aerospace | 249.84 | 296.62 (+18.7%) | 37.5 | 9 | 8 | 22 | 4/4 | 0 | 5.50 | IGT capacity sold out to 2031; trap flag: GE/Pratt/SpaceX in-sourcing, perfection priced |
| 7 | GE | GE Aerospace | 360.12 | 379.27 (+5.3%) | 38.5 | 9 | 9 | 19 | 4/4 | 0 | 6.25 | $170B+ services backlog, MRO gate; trap flag: valuation leaves no margin |
| 8 | ANET | Arista Networks | 234.54 | 249.65 (+6.4%) | 38.7 | 8 | 6 | 16 | 4/4 | 0 | 7.00 | AI fabric doubling, year-long lead times; trap flag: white-box/Nvidia bundling, shortage in the price |
| 9 | APP | AppLovin | 505.65 | 491.28 (−2.8%) | 23.4 | 6 | 5 | 8 | 1/4 | 0 | 3.00 | +55% revenue, 84–85% EBITDA margin; trap flag: rented inventory, price above target, replicable edge |
| 10 | COP | ConocoPhillips | 136.24 | 154.31 (+13.3%) | 12.3 | 6 | 3 | 6 | 2/4 | 0 | 8.00 | Contracted LNG offtake, commodity discount; trap flag: fungible product, no company-level bottleneck |

MSFT and LLY tie at 26 Borda points with identical appearances, #1 votes (0) and average placement (4.50); MSFT takes #2 on the protocol tie-break — stronger shortage evidence (score 8 vs 7, $677B contracted RPO with demand above supply) — and LLY #3.

## Per-name theses (top 5)

**AVGO.** The $186.0B RPO at 2026-11-01 (from $33.3B a year earlier, ~35% inside 12 months) plus FY27 AI guidance raised to $125B (FY26 AI $58bn, Q4 AI $22.3bn +245%) is the strongest contracted-shortage evidence in the field, at 12.9x forward earnings. Category leader in custom XPU co-design (est. 70–80%) plus high-end Ethernet switching (~80%); customers own the architecture but have added partners rather than in-sourcing SerDes/packaging/tape-out at frontier scale. The disintermediation caveat is financial, not technical: $130.5B unconditional purchase commitments and guarantee exposure expected ~$50B by end-FY27 (caps $72B, contingent maximum).

**MSFT.** Commercial RPO $677B +73% YoY with Azure +48% and demand above supply converts the AI-capacity shortage into contracted revenue, at 19.3x forward earnings and 47.1% operating margin after a December derating. Category position is #2 cloud behind AWS; the moat is the enterprise ecosystem (450M+ M365 seats, Copilot distribution), not the GPUs. Honest caveat: OpenAI was ~45% of RPO at end-2025 (no updated share disclosed — do not apply it to the $677B), capex is crushing FCF, and Google/neoclouds are credible bypass routes — irreplaceability 8/10, not 10.

**LLY.** Q3 2026 revenue $24.4bn +39% on +53% volume against −15% realized price, FY26 guidance raised to $91–92bn, ~63% US incretin TRx share vs Novo 36.6%, tirzepatide compound patent to ~2036 and SURMOUNT-5 superiority (20.2% vs 13.7% weight loss) — scarce efficacy plus scarce capacity, with only ~1 in 10 eligible US patients treated. Caveat: tirzepatide is ~66% of Q3 sales, Novo contests oral, and price declines must keep losing to volume; shortage score 7, not 9, because supply is being built out.

**APH.** Orders $12.17bn +99% YoY at 1.19x book-to-bill, sales +65% with IT datacom +77% organic — qualified high-speed interconnect designed into AI racks is a textbook picks-and-shovels shortage, and Amphenol is the broad #1 across copper/optical/power. Hyperscalers will not in-source connector manufacturing; the trap is second-sourcing (TE/Molex/Luxshare) and copper-to-optical architecture shifts at platform transitions, which is why the moat lens left it out entirely while the contrarian ranked it #1. Most analyst-target headroom (+39.8%) of the top 4.

**META.** 3.64bn daily people with Q3 ad impressions +10% and price per ad +14% is owned scarce attention nobody can manufacture, at 20.7x. The moat is the audience itself (irreplaceability 9/10). Caveat: supply is expandable, TikTok/YouTube compete for the same attention, and $135–145bn capex plus recurring legal/regulatory charges eat the rent before shareholders see it.

Ranks 6–10 in one line each: HWM — sold-out IGT castings to 2031, great shortage, 37.5x; GE — $170B+ services backlog and certified-engine annuity, +5.3% target headroom only; ANET — AI fabric doubling with year-long lead times, but 38.7x and white-box/Nvidia share gains; APP — hypergrowth on scarce gaming installs, one ballot only, price above target; COP — contracted LNG (13 MTPA offtake) at a commodity discount, irreplaceability 3/10 caps it.

## Just missed

CSCO (Borda 4, 2/4) — real AI networking demand, RPO +8% lags orders, price above target. ISRG (4, 2/4) — installed-base annuity, guided instrument price concessions −3–5% in 2027. VRTX (4, 1/4) — CF monopoly to 2037/2039, shortage score 3/10, saturating niche. EW (2, 1/4) — TAVR duopoly moat, no supply shortage, 31.2x for ~10% growth.

## What the panel revealed

Supply-chain (A): AVGO, GE, HWM. Growth (B): AVGO, APH, APP. Moat/irreplaceability (C): AVGO, LLY, META — today even the moat lens put AVGO first, where yesterday's panel had it 7th. Contrarian (D): APH, MSFT, META — AVGO 5th on the balance-sheet tail. AVGO (36, three #1 votes) is a clear Borda winner, not a near-tie; MSFT/LLY (26 each) are pure consensus with zero #1 votes; APH (24 in only 3 ballots, one #1) is the conviction name the moat lens vetoes. Strict-doctrine order would lift HWM/GE on shortage purity; Borda discounts their 37–39x multiples.

## If forced to ONE

AVGO — see `final_pick_2026-12-28.md`. It won the single-pick tally outright (3 top picks; weighted 6 vs APH 3), its trap is a contingent financing/commitment exposure rather than a credible in-sourcing path, and its EV clears the +15% guardrail. Today the forced-one, the Borda #1 and the consensus #1 are the same name.

## Return scenarios (top 3, research scenarios not guarantees)

| ticker | bear (by) | base (by) | bull (by) | p bear/base/bull | EV | EV vs price |
|---|---|---|---|---|---|---|
| AVGO | 285 (2027-12) | 530 (2027-12) | 660 (2028-06) | 0.30/0.45/0.25 | 489.00 | +22.7% |
| MSFT | 385 (2027-12) | 605 (2027-12) | 710 (2028-06) | 0.28/0.47/0.25 | 569.65 | +22.1% |
| LLY | 1060 (2027-12) | 1540 (2027-12) | 1820 (2028-06) | 0.30/0.45/0.25 | 1466.00 | +8.6% |

AVGO: see final_pick for the driver build; price sits below base and the 502.07 target, above bear — closest to base-minus-tail-discount. MSFT: bear = capex without RPO conversion, multiple to ~15x; base = RPO converts, Azure holds high-40s growth, re-rate toward the 635.32 target; bull = Copilot ARPU layers on and scarcity rents persist. Price implies between bear and base — capex fear is in the multiple. LLY: bear = price cuts outrun volume / Novo oral share gains; base = near the 1531.43 target as volume wins; bull = retatrutide/oral re-acceleration. **LLY EV upside +8.6% is below the +15% guardrail** — it stays in the ranking (guardrail blocks actionable single picks only) but is not an actionable single pick at 1349.81. No top-3 name trades above its analyst mean target. Probabilities are not a default split: bear is weighted up where a named, dated tail exists (commitment/guarantee crystallisation, oral-competition share shift) and slightly down for MSFT, whose tail is capex digestion against contracted RPO.

## What was verified

Phase 3.5 verifier: 10/10 claims CONFIRMED with qualifications, 0 CONTRADICTED, 0 UNVERIFIED. AVGO RPO $186.0B, FY27 AI guide $125B, purchase commitments $130.5B, and ~$50B expected guarantee exposure (contingent maximum, cap $72B) confirmed (10-K filed 2026-12-16; call 2026-12-09). MSFT RPO $677B +73% and Azure +48% with demand above supply confirmed (2026-10-28); 2027-01-27 earnings date is a consensus estimate, not IR-confirmed; OpenAI ~45% of RPO is an end-2025 figure on a $625B base, not to be applied to $677B. LLY Q3 $24.4bn +39% volume-led, guide $91–92bn, US incretin share ~63%, tirzepatide ~66% of sales, patent ~2036 and SURMOUNT-5 20.2% vs 13.7% confirmed with stated qualifications.

## Risk lens and thesis-break triggers

Concentration: 5 of the top 10 are AI-capex proxies (AVGO/MSFT/APH/META/ANET, plus APP adjacent) — one capex-digestion print hits the list together; LLY/HWM/GE/COP are the diversifiers. Highest-risk: AVGO (commitment/guarantee tail, customer concentration), ANET/HWM/GE (multiples 37–39x), APP (above target, contestable moat). Steadier compounders: MSFT, META, LLY. A high-beta cyclical can draw down 50%+ fast; leverage on this list would be brutal — cash-only per POLICY.md, education not advice. Triggers to watch: AVGO AI guide cut, guarantee draw, or commitments outgrowing RPO; MSFT RPO sequential decline or Azure guide-down; LLY volume growth below price decline for two quarters; APH book-to-bill below 1.0; HWM/GE backlog or orders rolling over; any top customer announcing in-sourcing of a ranked name's product.

Dated disclaimer (2026-12-28): research output from an AI panel, not financial advice.
