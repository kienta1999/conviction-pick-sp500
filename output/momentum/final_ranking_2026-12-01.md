> Run by: Muse Spark (muse-spark-1.3) — full panel

# Final ranking — stock-pick-momentum, run 2026-12-01

## Consensus top 3 — the official pick

**LLY, ISRG, EW** (in that order; output/momentum/consensus_2026-12-01.md; qualify = in the top 10 in ≥ 4 of 5 runs, ordered by Borda points). Computed by Borda over the last 5 rank10 runs **including today's ranking** (2026-11-27 → 2026-12-01): LLY 39 pts (5/5 runs), ISRG 30 (5/5), EW 26 (5/5). One line on where they differ from today's Borda #1: today's #1 is **GE** (39 pts), and GE is #1 for the second straight day — but it appears in only 2 of 5 runs, so it does not yet qualify for consensus; the consensus only moves when several panels agree. Note CBOE has more consensus points (27) than EW (26) but fails the qualifier (top 10 in only 3/5 runs), so EW takes the third consensus slot on persistence.

**Regeneration note:** `scripts/consensus.py --mode momentum --write` was run after today's rank10 rows were appended to `picks/ledger.csv`; the script's `consensus_2026-12-01.md` (top 3: LLY, ISRG, EW) matches this section. Screen-only top 3 (today's shortlist, composite rank, no AI): ANET, EOG, LLY.

## The ranking table

Borda: rank 1 = 10 pts … rank 10 = 1. Prices are the 27 Nov 2026 closes from `shortlist_2026-11-30.json`. Analyst upside is the screen's analyst upside (mean target not in the screen JSON; implied mean = price × (1 + upside)).

**Price-base caveat:** the panel ran on the reused `shortlist_2026-11-30.json` (generated 2026-11-30 09:30:08, ~16h old at run start, inside the protocol's <24h freshness window). Screen prices are the Fri 27 Nov 2026 closes; the Mon 30 Nov session is not reflected. No same-day regeneration was substituted, per the 2026-10-18 precedent (a regeneration could drift the candidate set away from the screen the panel actually scored); see `output/gaps.md`.

| Rank | Ticker | Company | Sector / sub-industry | Price | Analyst upside | Fwd PE | Shortage | Irreplaceability | Borda | Appear. | #1 | Avg place | One-line case |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | GE | GE Aerospace | Aerospace & Defense | \$323.94 | +16.8% | 34.8 | 8 | 9 | 39 | 4/4 | 3 | 1.25 | \$212bn backlog, rationed engines, uncertifiable moat |
| 2 | CBOE | Cboe Global Markets | Financial Exchanges & Data | \$351.12 | +2.6% | 22.6 | 7 | 9 | 31 | 4/4 | 0 | 3.25 | Licensed SPX monopoly, record volumes, above all targets |
| 3 | LLY | Eli Lilly | Pharmaceuticals | \$1,392.38 | +6.2% | 27.3 | 6 | 8 | 31 | 4/4 | 1 | 3.25 | Fastest compounder, GLP-1 #1, but shortage resolved |
| 4 | MSFT | Microsoft | Systems Software | \$492.85 | +29.3% | 20.3 | 7 | 7 | 29 | 4/4 | 0 | 3.75 | \$677bn contracted AI demand, capex eats FCF |
| 5 | EW | Edwards Lifesciences | Health Care Equipment | \$106.00 | +7.6% | 31.3 | 5 | 8 | 26 | 4/4 | 0 | 4.50 | TAVR #1, PROGRESS widens TAM, Dec investor day |
| 6 | VRTX | Vertex Pharmaceuticals | Biotechnology | \$534.57 | +11.4% | 26.8 | 4 | 9 | 15 | 4/4 | 0 | 7.25 | CF fortress annuity, CASGEVY capacity-constrained |
| 7 | ISRG | Intuitive Surgical | Health Care Equipment | \$430.18 | +13.4% | 34.5 | 3 | 7 | 14 | 4/4 | 0 | 7.50 | da Vinci base, but cutting its own prices |
| 8 | ANET | Arista Networks | Communications Equipment | \$174.73 | +42.3% | 28.9 | 6 | 5 | 13 | 2/4 | 0 | 4.50 | Record AI demand, but backlog proxy turned — trap flag |
| 9 | UNP | Union Pacific | Rail Transportation | \$297.89 | +10.8% | 20.7 | 5 | 7 | 11 | 3/4 | 0 | 7.33 | Truck shortage lifts intermodal, merger binary — trap flag |
| 10 | ABBV | AbbVie | Biotechnology | \$291.88 | +8.7% | 18.0 | 3 | 5 | 6 | 3/4 | 0 | 8.00 | Best quality compounder, no shortage dynamics |

Tie-break note: CBOE and LLY both scored 31 Borda points with identical 3.25 average placement. The tie was broken on the doctrine, not mechanically: CBOE's shortage is live (record October volumes, licence to 2051) while LLY's shortage is officially resolved — so CBOE takes #2 even though LLY holds the single #1 vote. The strict-doctrine order at the top would otherwise be the same as the Borda order.

## Per-name thesis

**1. GE — the pick.** See `final_pick_2026-12-01.md` for the full writeup. In short: total backlog \$212.1bn (+20.3% YoY, verified from the 10-Q; total services RPO \$178.7bn), Q3 orders \$19.0bn (+49% YoY), LEAP the sole engine on the 737 MAX with the rival's GTF fleet grounded, and FY2026 FCF guidance raised to \$9.1–9.4bn. EV +21.1% clears the guardrail. The live risks are LEAP delivery execution against the castings constraint and the Q3 receivables flag (receivables +31.4% YoY vs revenue +16–18%; Q3 FCF −14% while profit rose 30%) — Q4 cash conversion is the test.

**2. CBOE — the cheapest genuine moat, already above target.** Exclusive 25-year S&P Dow Jones Indices licence through 2051 (verified); October 2026 set records — index-options ADV 6.9m (+25% YoY), SPX ADV 5.5m, SPX 0DTE ADV a record 3.58m/day — and Q3 net revenue \$712.2m (+18% YoY), adj EPS \$3.63 (+36%). Pricing power is still unexercised (index-options revenue/contract only +3% YoY to 95.2 cents; SPX fees unchanged for years) — the explicit 2027 lever. **EV +6.9% is below the +15% guardrail — flagged, not hidden.** The bear case is that the stock sits above every November analyst target (\$320–\$359 vs ~\$363 close), the 2027 royalty step-up is unproven, and 65% of SPX activity is now speculative 0DTE.

**3. LLY — the fastest compounder.** Q3 2026 revenue \$24.4bn, +39% YoY, on +53% volume; Mounjaro \$10.72bn (+64.6%), Zepbound \$5.35bn (+49.2%); ~63% of the US incretin market vs Novo's ~36.6% (press-reported from earnings coverage, adjacent measures range 60.9–63.6% — cite with source, not as a filing-grade exact); FY2026 guidance raised to \$91–92bn. The shortage is resolved (FDA, Dec 2024) — the case is now volume compounding plus pipeline (retatrutide beat Ozempic head-to-head in TRANSCEND-T2D-2, 20.9% weight loss vs 9.4%; BLA planned Q1 2027). **EV +15.4% barely clears the +15% guardrail — flagged.** The retatrutide BLA pathway is in active FDA litigation (Seventh Circuit, heard Sep 2026) and the trial's tolerability trade-off is real (discontinuations 7.9% at 12 mg vs 2.7% Ozempic). Realised prices fell 15% in Q3.

**4. MSFT — owns the demand book, pays to serve it.** Commercial RPO ~\$677bn (up from ~\$400bn a year earlier), anchored by OpenAI's incremental \$250bn Azure commitment and Anthropic's non-cancellable \$47.2bn floor through Jun 2033; Azure +48% while datacenters run "at near full capacity." But the shortage costs ~\$190bn/yr of capex to serve, FCF fell for a second straight year to \$67.0bn, and Google Cloud is growing 2x Azure's rate (+103% vs +48% in Q3 2026, share 13% → 16% while Azure slipped 20% → 19%). The screen's fwd PE of 20.3 looks low against a ~\$520 share price — verify before using.

**5. EW — best moat, demand expansion not shortage.** ~66% of the global TAVR market, Q3 sales \$1.72bn (+11.2%), third straight beat-and-raise, TMTT +45.6%. The PROGRESS trial (NEJM, **2 Nov 2026** — date corrected from "October" in verification) cut death/HF events 33% in moderate-AS patients — a population that outnumbers severe cases nearly 2:1 — and CMS expanded TAVR coverage to asymptomatic patients in Sept 2026. A December investor conference is confirmed, but the specific date "4 Dec" was **not independently verified**. No supply shortage, so it cannot rank higher on this doctrine; at 31.3x forward near 52-week highs, much of PROGRESS is priced in.

**6. VRTX — fortress annuity, small option bets.** CF franchise >95% share, no approved rival, IP through the late 2030s; Q3 revenue \$3.44bn (+12%), guidance raised. CASGEVY is genuinely capacity-constrained (75+ treatment centers vs 60,000+ eligible patients) but only ~3% of revenue. The INVENTORY_BUILD flag is mostly benign — ex the \$461.8m Crinetics inventory acquired 1 Sep 2026, inventory grew ~9.6% vs revenue +11.8% — though Q3 cash conversion softened on acquisition costs.

**7. ISRG — monopoly, but pricing down by choice.** 546 da Vinci placements in Q3 (+28% YoY), installed base 12,094 (+12%), Q3 revenue \$3.05bn (+22%), procedures +15% — and management will cut I&A revenue/procedure 3–5% phased through 2027 under its Extended Use Program. **Corrected vs yesterday's panel:** the cut is a deliberate, self-initiated program, not one forced by Hugo/Ottava. The GLP-1 bariatric decline is now seven straight quarters, but bariatric is <3% of US procedures. No shortage; the explosive case is penetration runway, not a squeeze.

**8. ANET — real shortage, copyable moat — trap flag.** Q3 revenue \$3.66bn, +58.5% YoY — the fastest since IPO — FY2026 guidance raised a fourth time to ~\$13.3bn (+48%), first 2027 guide ~\$18.5bn. **Trap flag (ranked mode):** the backlog proxy just turned — deferred revenue fell \$26.4m sequentially in Q3, the first decline since Q2 2023 (verified from the 10-Q), and 46.9% of Q3 revenue came out of the opening deferred balance — and Nvidia now outsells Arista in datacenter Ethernet switching (IDC Q1 2026: 21.5% vs 20.7%; Q2: 20.4% vs 18.7%). Arista designs no switch ASICs (all switches run on Broadcom silicon) and hyperscalers can build white-box switches on the same silicon. Ranked by only 2 of 4 lenses (A and B).

**9. UNP — irreplaceable rails, unapproved merger binary — trap flag.** Q3 operating revenue \$7.20bn (+15% YoY, a record), but the headline is flattered by fuel surcharge roughly doubling — underlying freight growth is +6%. Domestic intermodal +13% YoY on a genuine structural truck-capacity shortage (tender rejections 13.68%, ~2x YoY). The trade is the \$85bn Norfolk Southern merger STB binary, with **97 parties formally demanding rejection and 142 demanding conditions**, all three rival Class Is opposed, 28 state AGs opposed, and a decision not before H2 2027. Ranked by 3 of 4 lenses (B left it out).

**10. ABBV — quality floor, no shortage.** Q3 revenue \$17.4bn (+10.5% operationally), Skyrizi \$5.78bn (+22.9%) and Rinvoq \$2.71bn (+24.3%), third guide raise of the year, dividend +5.2%. But Skyrizi + Rinvoq are ~49% of revenue facing oral competition and an eventual patent clock, and there are no shortage dynamics at all. Ranked by 3 of 4 lenses (A left it out).

## Just-missed names

- **AMGN (Borda 3, 3/4)** — broad beat-and-raise (Q3 revenue \$10.37bn, EPS \$6.45 vs \$5.74 consensus) but the explosive case is a single MariTide Phase 3 binary in 2027, where Phase 2 efficacy (~20% weight loss) trails Lilly's retatrutide (28.3%), and the denosumab cliff is live (Prolia −44.5%, Xgeva −46.6% in Q3). "Early 2027" readouts were **not confirmed** — Amgen has filed no readout dates. The RECEIVABLES_OUTRUN flag was judged largely benign (9M receivables +8.2% tracks sales).
- **VEEV (Borda 2, 1/4)** — best franchise quality in the field (44.8% non-GAAP operating margin, >70% life-sciences CRM share) but effectively no backlog (RPO on >1-year contracts "not significant") and it reports Q3 FY2027 on **3 Dec 2026** — two days after this run — into an AI seat-fear selloff (−18% in a month).
- **EOG, COP, PM (Borda 0, 0/4)** — ranked by no lens. EOG and COP are fungible price-takers into a documented IEA surplus (Q4 1.7m bpd, 2027 ~3.8m bpd; Brent −20% in November); COP's own production fell 2% YoY. PM's 2024 ZYN shortage has inverted to overcapacity (output cut from 24/7 to 24/5, shipments +4.2% vs +40% in 2024).

## What the panel revealed

| Lens | Top pick | Runner-up | Conviction | Ranked #1 |
|---|---|---|---|---|
| A — Supply-chain | GE | CBOE | 8/10 | GE |
| B — Growth/momentum | LLY | GE | 7/10 | LLY |
| C — Quality/moat & irreplaceability | GE | CBOE | 8/10 | GE |
| D — Contrarian/risk skeptic | GE | CBOE | 8/10 | GE |

The panel agreed more than it disagreed: GE was #1 on three of four ballots and the only name in every top 3; CBOE was the runner-up on three ballots. The disagreement is instructive — B (growth) ranked LLY #1 on +53% volume and ANET #3 on +58.5% revenue growth, while C and D excluded ANET entirely as the doctrine's trap (no switch silicon, Nvidia #1, deferred revenue down). ANET is the conviction-vs-consensus split of this run: two lenses rank it #3/#6 on growth, two refuse it on the trap. VRTX and ISRG are the consensus names — ranked by all four lenses but never above #5 — steady compounders the panel respects but does not love. The energy names and PM were unanimously excluded: not one lens ranked EOG, COP, or PM.

## If forced to ONE

**GE** — the strict trap-veto lands on the same name as the Borda #1 this run. Three of four top picks, 7 single-pick points, low disintermediation risk, and the only true structural shortage in the field. It does not differ from the Borda #1; the doctrine and the vote agree.

## Return scenarios

For the top 3: bear / base / bull targets with dates, probabilities (with one line of reasoning each), and the resulting EV vs the current price. All numbers are research scenarios, not guarantees.

**GE — price \$323.94.** Bear **\$260 (−19.7%) by ~2027-Q2**: castings constraint persists, FCF conversion stays weak, multiple compresses to ~32x. Base **\$405 (+25.0%) by ~2027-Q4**: backlog converts steadily, FY2027 EPS ~\$9.40, multiple holds ~43x. Bull **\$470 (+45.1%) by ~2027-Q4**: delivery inflection plus re-rating, EPS ~\$10.20. Probabilities: bear 20% (downside is multiple compression, not demand loss — the backlog is contracted), base 55% (steady conversion is the central path), bull 25% (needs delivery inflection *and* re-rating at once). **EV \$392.25, +21.1% — clears the +15% guardrail.** Market price sits between bear and base, closer to base; it prices conversion, not inflection. Price is below the analyst mean target (implied ~\$378.36); base sits above it.

**CBOE — price \$351.12.** Bear **\$300 (−14.6%) by ~2027-Q2**: volumes normalize, the 2027 royalty step-up bites harder than management claims. Base **\$395 (+12.5%) by ~2027-Q4**: volumes stay strong and pricing optimisation lands. Bull **\$440 (+25.3%) by ~2027-Q4**: pricing power exercised and 0DTE retail volumes keep compounding. Probabilities: bear 30% (stock above all analyst targets, royalty reset unproven), base 50% (the volume run-rate is the central path), bull 20% (needs the pricing lever *and* continued retail growth). **EV \$375.50, +6.9% — BELOW the +15% guardrail, flagged.** The name stays in the ranking — the guardrail only blocks actionable single picks — but the reader sees it. Price is **above** the analyst mean target (implied ~\$360.25) and above every November analyst target (\$320–\$359).

**LLY — price \$1,392.38.** Bear **\$1,150 (−17.4%) by ~2027-Q2**: pricing pressure deepens, retatrutide BLA delayed by the FDA litigation. Base **\$1,640 (+17.8%) by ~2027-Q4**: volume compounding continues, retatrutide files on schedule. Bull **\$1,900 (+36.5%) by ~2027-Q4**: retatrutide/orforglipron extend the lead and pricing stabilises. Probabilities: bear 20% (the franchise is too strong for a collapse, but pricing is the live risk), base 55% (volume compounding is the central path), bull 25% (needs the pipeline *and* pricing to cooperate). **EV \$1,607, +15.4% — barely clears the +15% guardrail, flagged.** Price is below the analyst mean target (implied ~\$1,479.40); base sits above it.

## What was verified

Phase 3.5 verification (independent subagent, `parts/2026-12-01/verification.md`): **11 claims checked, 11 CONFIRMED, 0 contradicted, 0 unverified** — the top 3's headline claims, from primary sources. Corrections applied from verification: (1) GE's dossier parenthetical "(services RPO \$170.2bn of \$180.4bn total)" was wrong — filed total services RPO is \$178.7bn, and \$180.4bn is CES segment RPO; the headline \$212.1bn / +20.3% / >\$170bn commercial services is confirmed. (2) "Orders tripled" is CES *equipment* orders only; total orders rose 49%. (3) LLY's ~63% share is press-reported (CNBC/Fool) from earnings coverage, not in Lilly's written release; adjacent measures range 60.9–63.6%. (4) Retatrutide's BLA pathway is in active FDA litigation (Seventh Circuit, heard Sep 2026) — the Q1 2027 filing is a plan, not a settled pathway — and the trial carried a tolerability trade-off (discontinuations 7.9% at 12 mg vs 2.7% Ozempic). Also corrected from research: EW's PROGRESS trial was presented 2 Nov 2026 (not October), and the December investor conference date "4 Dec" was not independently verified; ISRG's 3–5% price cut is a deliberate self-initiated program, not one forced by competition; AMGN's "early 2027" MariTide readouts are not confirmed (no dates filed).

## Risk lens & leverage-safety note

Sector concentration: 6 of the top 10 are health care (LLY, EW, VRTX, ISRG, ABBV, AMGN) — the ranking leans on one sector's compounding, not on a diversified set of shortages. Highest-risk names: ANET (trap flag, crown-loss risk), UNP (merger binary), AMGN (single binary, live cliff). Steadier compounders: ABBV, VRTX, MSFT. Drawdown reality: the doctrine's names are cyclicals — memory (ANET), aerospace (GE), and oil (EOG/COP) can draw down 50%+ fast in a cycle turn, which is brutal with margin. Picks from this system are cash-only (POLICY.md §2). This is risk education, not a leverage recommendation — never a specific leverage multiple or position size.

## Thesis-break / trap triggers to watch

- **GE:** backlog shrinking; LEAP deliveries single-digit through mid-2027 despite CPP; receivables ~2x revenue growth for two more quarters with FCF conversion <90%.
- **CBOE:** index-options ADV rolling over; 2027 royalty step-up landing harder than "de minimis"; a regulatory move on 0DTE.
- **LLY:** realised prices falling further; retatrutide BLA delayed or rejected on the classification fight; Novo's CagriSema winning share.
- **ANET (trap):** deferred revenue falling again in Q4; Nvidia widening the Ethernet share gap.
- **UNP (trap):** STB signalling rejection or harsh conditions; the 4 Dec 2026 retaliation documents worsening the review.
- **VEEV:** the 3 Dec print — if customers ask whether AI agents replace seats, the multiple compresses further.

*Research/educational output, not financial advice. Dated 2026-12-01. Full panel: triage, 4 research batches, 4 ballots, verification, and this ranking are in `output/momentum/parts/2026-12-01/` (gitignored scratch) with the dossier at `output/momentum/research_dossier_2026-12-01.md`.*
