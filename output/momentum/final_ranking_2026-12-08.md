> Run by: Muse Spark (Muse Spark 1.3) — full panel

# Momentum Final Ranking — 2026-12-08

**Official pick: APH (Amphenol) — $76.15.** The panel's Borda winner and single-pick winner agree; the five-run consensus top 3 (see below) is GE / MSFT / WST. Expected value $95.70, +25.7% — above the +15% guardrail. Full pick memo: `final_pick_2026-12-08.md`.

## Consensus top 3 (official)

Consensus across the last five momentum runs (2026-12-04 → 2026-12-08), via `scripts/consensus.py --mode momentum --write`: **GE, MSFT, WST** — see `consensus_2026-12-08.md`. The consensus top 3 **differs from today's Borda #1**: today's panel breaks a four-day run of GE #1s (daily #1s over the window: GE → GE → GE → GE → **APH**) and puts APH first, while the five-run consensus still ranks GE (49 pts, top 10 in 5/5, #1 in 4/5), MSFT (39 pts) and WST (34 pts) ahead on their longer record. APH has only one appearance in the window (10 pts, does not qualify) — the consensus is a stability check, not a veto: it says APH is a new name at the top, so today's pick rests on this panel's evidence (four-quarter book-to-bill run, +99% orders, 20.8x forward) rather than on a multi-day track record. Screen-only top 3 (composite rank, shortlist 2026-12-08, no AI): EOG, NEM, ABNB.

## Borda ranking (today's panel)

Borda points: rank 1 = 10 … rank 10 = 1, across the four lens ballots (A supply-chain, B growth/momentum, C quality/moat, D contrarian/risk skeptic). Shortage and irreplaceability scores are 0–10 from the research dossier.

| Rank | Ticker | Borda | Appearances | #1 votes | Avg place | Shortage | Irreplaceability |
|---|---|---|---|---|---|---|---|
| 1 | APH | 32 | 4/4 | 2 | 3.00 | 9 | 7 |
| 2 | GE | 31 | 4/4 | 1 | 3.25 | 8 | 9 |
| 3 | AME | 30 | 4/4 | 1 | 3.50 | 7 | 8 |
| 4 | AMZN | 30 | 4/4 | 0 | 3.50 | 8 | 8 |
| 5 | MSFT | 27 | 4/4 | 0 | 4.25 | 7 | 8 |
| 6 | WST | 23 | 4/4 | 0 | 5.25 | 7 | 8 |
| 7 | CSCO | 17 | 4/4 | 0 | 6.75 | 7 | 6 |
| 8 | UNP | 13 | 3/4 | 0 | 6.67 | 4 | 9 |
| 9 | NEM | 6 | 3/4 | 0 | 9.00 | 4 | 3 |
| 10 | REGN | 4 | 2/4 | 0 | 9.00 | 3 | 5 |

Tie-breaks, on the doctrine (not mechanically): AME and AMZN both scored 30 with the same average placement (3.50). AME ranks above AMZN because it holds a #1 vote (D's single pick) and because its shortage is one it profits from as the scarce-node supplier, while AMZN's shortage is capex it pays for — the doctrine rewards selling the scarce node over funding it. REGN and EW both scored 4; REGN ranks #10 on appearances (2/4 vs 1/4). Single-pick tally (top pick 2, runner-up 1): APH 5, GE 3, AME 2, AMZN 1, WST 1.

**Top-10 overlap vs 2026-12-07: 7 of 10.** Yesterday's top 10: GE, WST, MSFT, ANET, CF, CSCO, LLY, REGN, AME, NEM. Today's top 10 shares GE, WST, MSFT, CSCO, REGN, AME, NEM. The three names that fell out — ANET, CF, LLY — were not dropped on thesis: they were excluded at funnel stage 1 ("profitable") because Yahoo returned `netIncomeToCommon=NaN; profitMargins=NaN` for them, a data failure, not a fundamentals change. AVGO also fell out at stage 5 (below the 200-day SMA, −15.3%). New entrants: APH (#1), AMZN (#4), UNP (#8). The overlap understates true continuity for this reason.

## Per-name theses

**1. APH — Amphenol ($76.15).** The cleanest shortage in the batch: orders outrunning shipments for four straight quarters at 224G physics that only a short list of qualified suppliers can solve, with IT datacom +77% organically and a backlog that is lengthening. Q3 sales +65%, EPS +74%, FY2026 guided ~60% sales / ~70% EPS growth — at 20.8x forward, the cheapest high grower in the panel, with a $105.79 analyst mean target (+38.9%). The risk is concentration: 48% of sales is IT datacom, ~75% AI-linked, and hyperscalers multi-source. See the pick memo for full scenarios.

**2. GE — GE Aerospace ($332.61).** The deepest moat in the batch (irreplaceability 9/10): $212.1bn RPO, sole-source on the 737 MAX, ~70% of new narrowbody engine orders via CFM, with spare-parts delinquency up ~70% — demand exceeding GE's own shop capacity. Q3 orders $19.0bn (+49%), adj. EPS +36%, FCF guidance raised to $9.1–9.4bn. The problem is price: 35.8x forward against a +13.8% analyst target, and its own EV (+15.3%) barely clears the guardrail. The trap-proof alternative to APH, blocked by arithmetic.

**3. AME — Ametek ($235.81).** The skeptic's pick: a sole-source instrument supplier into fabs, grid, and data centers, with a record $4.54bn backlog (+27% YTD), semiconductor orders +>30% vs mid-teens sales, and a third straight beat-and-raise — at 24.4x forward, far less fully priced than GE or WST at ~36x. The cap on the case is the $5.0bn debt-funded Indicor deal: net leverage 2.1x (gross 2.3x) vs ~0.6x before, and organic order growth decelerating 25% → 22% → 17% across Q1–Q3. (Leverage corrected per Phase 3.5 verification: the dossier originally labelled 2.3x as net.)

**4. AMZN — Amazon ($255.26).** AWS backlog $578bn at end-Q3 2026, up from $200bn a year earlier — nearly tripling in twelve months — with AWS +39.3% YoY and management guiding >40% AWS growth in 2027–2028. The stock fell >7% after hours on FCF fears (TTM FCF −$42.4bn on ~$220bn of 2026 capex) despite a 38.7% AWS operating margin. AMZN sells the scarce input itself (Trainium2 fully subscribed), but it also pays the capex bill for the shortage — which is why the doctrine ranks it below AME despite the bigger backlog.

**5. MSFT — Microsoft ($458.57).** Azure +48% in FY27 Q1 with demand still exceeding supply — capacity-gated, not demand-gated — backed by a $677bn commercial RPO (+73% YoY). The discount: ~37% of that RPO is OpenAI (~$250bn contract), and capex is ~$170bn in calendar 2026. The stock is −17.3% off its 52-week high, the cheapest multiple among the hyperscalers here (18.9x forward) against a +38.7% analyst target — but the panel treats it as a capacity story with an OpenAI concentration problem, not a pure shortage.

**6. WST — West Pharmaceutical ($373.77).** ~70% share of global elastomeric injectable components, ~800 active EU GMP Annex 1 upgrade projects, HVP +20% organic (53% of revenue), GLP-1 HVP growth "well into the 30s" — a regulation-mandated conversion of ~6 billion European components of which only ~1 billion have converted. The moat is filing lock-in: every component is specified in the drug's FDA filing. The cap is price (36.0x forward) and cash conversion: receivables are outrunning revenue and must inflect in Q4/Q1.

**7. CSCO — Cisco ($110.64).** Total RPO $46.7bn, FY26 AI orders $9.3bn, FY27 AI revenue guide $9bn, and the strongest quarter in 15 years (+24% revenue). The panel's discount: the INVENTORY_BUILD screen flag — $21.9bn of supplier commitments against a backlog that is large but not sole-source, and AI fabric is a challenger position, not a category lead (irreplaceability 6/10).

**8. UNP — Union Pacific ($299.25).** Irreplaceable western rail right-of-way (duopoly pricing, irreplaceability 9/10) with Q3 operating ratio 58.8% adj. — but no backlog and no shortage; the explosive case is the UP–NS merger, an STB decision expected in H2 2027, a binary, not a compounding shortage.

**9. NEM — Newmont ($112.52).** Peak-gold supply story: realised gold $4,317/oz in Q3, reserves 118.2 Moz, replacement only 0.28x — but gold is ~35% off its January 2026 peak (~$5,589), and NEM is a price-taker on a fungible commodity (irreplaceability 3/10). A price-only capture, not a shortage to own.

**10. REGN — Regeneron ($1,035.23).** Dupixent $6.5bn in Q3 (+35%), trevogrumab lean-mass preservation ~50.7% at 26 weeks — but no shortage and no backlog; a pipeline/clinical call, and EYLEA is being actively disintermediated by aflibercept biosimilars while the obesity bet depends on competitors' GLP-1 molecules.

## Just-missed

- **EW — Edwards Lifesciences ($107.88, Borda 4, 1/4).** TAVR ~60% global share and TMTT $207m (+44%), but no shortage, no backlog, TAVR growth decelerating to 6.5–8.5% guided for 2027, at 31.7x forward.
- **PM — Philip Morris ($188.94, Borda 2, 2/4).** The 2024 ZYN shortage is resolved; VELO holds ~29.8% US volume share and is winning ~90% of category value growth, forcing an effective ~25% per-pouch ZYN price cut. A price/share war, not a shortage.
- **EOG — EOG Resources ($149.61, Borda 1, 1/4).** Record volumes and FCF, but the IEA forecasts a ~3.8 mb/d oil surplus for 2027 — a price-taker into a glut, with no backlog (irreplaceability 2/10).

## If forced to ONE

**APH.** It is the only name that is Borda #1, single-pick winner (2 of 4 lenses), and EV-clearing (+25.7%) at the same time. GE has the better moat but fails on price; AME has the better skeptic's case but carries 2.1x net leverage and decelerating orders; AMZN has the bigger backlog but pays for it in capex. APH is where the shortage is purest, the growth fastest, and the multiple cheapest — and the trap filter does not veto it.

## Return scenarios — top 3 (by ~2027-Q2)

| Name | Bear | Base | Bull | Probabilities (bear/base/bull) | EV | EV % |
|---|---|---|---|---|---|---|
| APH | $60 (−21.2%) | $99 (+30.0%) | $117 (+53.7%) | 20% / 55% / 25% | $95.70 | +25.7% |
| GE | $290 (−12.8%) | $385 (+15.8%) | $455 (+36.8%) | 20% / 55% / 25% | $383.50 | +15.3% |
| AME | $195 (−17.3%) | $288 (+22.1%) | $335 (+42.1%) | 20% / 55% / 25% | $281.15 | +19.2% |

Scenario logic per name: APH bear is a hyperscaler capex pause (FY27 EPS ~$3.00 at 20x); base is book-to-bill above ~1.10 with IT datacom moderating to +25–30% (FY27 EPS ~$3.55 at ~28x); bull is capex holding plus a re-rating toward FY2028 EPS of ~$4.34 (FY27 EPS ~$3.80 at ~30x). GE bear is supplier-material gating and multiple compression (2027 EPS ~$8.90 at ~32x); base is the $212.1bn RPO converting at guided services growth (2027 EPS ~$9.40 at ~41x); bull is LEAP output unblocking with shop-visit pricing (2027 EPS ~$9.90 at ~46x). AME bear is a fab/grid capex pause with the leverage biting (FY27 EPS ~$8.00 at ~24x); base is the $4.54bn backlog converting at ~15% EPS growth; bull is semi/power order strength holding plus Indicor synergies (10–12% of sales targeted). Probabilities are not a default 25/50/25: base takes 55% in each case because the demand is already booked (APH's four-quarter book-to-bill run, GE's contracted RPO, AME's record backlog) — conversion, not new demand, is what the base case needs — while bull takes 25% because it needs a re-rating or a delivery unblock on top of conversion, and bear takes 20% because a demand pause is the single most likely failure mode but the booked backlog cushions a near-term collapse. All three EVs clear the +15% guardrail; APH clears it by the widest margin.

## Trap triggers (disintermediation)

The disintermediation trap — a hyperscaler or customer in-sourcing the scarce node — was applied to every ranked name. None is vetoed in the ranked list; APH is flagged, not vetoed:

- **APH — flagged.** Hyperscalers multi-source aggressively and can shift share between Amphenol/TE/Molex/Luxshare; copper migrates to optics/co-packaged optics over time, where Amphenol's moat is thinner. No hyperscaler builds its own connector factories, so the trap is share-shift, not collapse. Trigger: a lost qualification at a major hyperscaler, or book-to-bill below 1.0x for two quarters.
- **GE — no trap.** Airlines and airframers cannot build jet engines; FAA/EASA certification locks the aftermarket to GE. Trigger: none from disintermediation; the risk is PMA parts after warranty.
- **AME — no trap.** Fabs cannot in-source precision metrology optics or mass-spectrometry defect tools; re-qualification takes months of fab downtime. Trigger: none from disintermediation; the risk is capex cyclicality.
- **AMZN / MSFT — the trap in reverse.** They are the hyperscalers: they *are* the customers doing the in-sourcing (Trainium, Maia) and the capex. Their risk is not being disintermediated but overpaying for the buildout.
- **WST — no trap.** Pharma cannot in-source elastomeric components without re-filing the drug. Trigger: none.
- **CSCO — flagged.** Hyperscalers design their own AI fabric (and their own interconnect specs, e.g. UALink) and can commoditize the physical layer. Trigger: a major hyperscaler moving AI fabric in-house.
- **UNP / NEM / REGN — no trap.** Rail right-of-way, gold, and a biologic pipeline are not in-sourcable by their customers; REGN's risk is biosimilar disintermediation of EYLEA, which is a different mechanism and already priced into its #10 rank.

## What was verified

Phase 3.5 verification (independent subagent, primary sources): **9 of 10 claims CONFIRMED, 1 contradicted, 0 unverified** across APH, GE, AME. The contradiction was AME's leverage labelling (2.3x is gross debt/EBITDA; net is 2.1x) and the dossier was corrected before adjudication; the APH 224G moat claim was softened from exclusivity to market leadership/concentration. Full findings: `parts/2026-12-08/verification.md`. Dossier: `research_dossier_2026-12-08.md`. Ballots: `parts/2026-12-08/ballot_A.md`, `ballot_B.md`, `ballot_C.md`, `ballot_D.md`. Triage: `parts/2026-12-08/triage.md`.

## Screen context

Screen run 2026-12-08 09:29:16 (prices = Dec 7, 2026 close), 50 candidates from a 502-name universe. Data caveat: ANET, LLY, CF, NVDA and MU were excluded at funnel stage 1 ("profitable") because Yahoo returned `netIncomeToCommon=NaN; profitMargins=NaN` — a data failure, not a thesis change — and AVGO fell out at stage 5 (below the 200-day SMA, −15.3%). The panel ranks only from the screened set; today's top-10 overlap vs 2026-12-07 understates true continuity for this reason.

*Disclaimer: This is research output, not financial advice. Dated 2026-12-08. All scenario numbers are research estimates, not guarantees.*
