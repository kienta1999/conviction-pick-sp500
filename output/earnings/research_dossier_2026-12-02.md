> Run by: Muse Spark (Muse Spark) — full panel

# Earnings research dossier — 2026-12-02

Screen: `output/earnings/shortlist_2026-12-02.json`, generated 2026-12-02 09:29:18
(fresh `fetch.py` + `screen.py` rebuild; 7 candidates). Sources: Phase 2 research
batches 1–2 (`output/earnings/parts/2026-12-02/research_batch1.md`,
`research_batch2.md`) — all figures below come from those dossiers unless marked
"screen". Triage: field of 7, all researched (skill 4–9 rule).

**Price convention — read first.** The ledger's `price_at_pick` uses the screen's
`currentPrice` (Dec 1 closes as the screen recorded them). Independent Finnhub
Dec 1 closes differ materially for three names — VEEV $265.71 (screen $271.60),
AZO $3,220.99 (screen $3,399.21), PAYX $114.31 (screen $118.13); CTAS $224.15
(screen $228.58); MS $174.82 (screen $170.88), BNY $150.94 (screen $149.66),
BAC $48.70 (screen $49.07). Valuation math in this dossier uses the Finnhub
closes where the batch dossiers did; screen prices are shown for the ledger.
No thesis turns on the difference, but do not blend the two price sets.

**Cross-cutting context (batch 2):** Fed hiked Sep 2026 to 3.75–4.00%, held Oct 28
(10–2); 10y Treasury 5.05% Dec 1. Anthropic IPO priced Nov 19, 2026 ($81.3bn,
largest ever; ~$550m fee pool; MS ~$113m, BAC ~$16.5m) — a real Q4 IB tailwind
for MS, trivial for BAC. No big bank has reported Q4 yet — no peer Q4 read-through
exists. Q4 is seasonally the weakest trading quarter for the banks.

**Date status summary:** only VEEV (Dec 3 AMC) and BAC (Jan 15 BMO) are
company-confirmed. AZO (Dec 8 BMO), CTAS (Dec 17 BMO), PAYX (Dec 18 BMO),
MS (Jan 14 BMO, Zacks dissents Jan 21 AMC), BNY (Jan 15 BMO, dissents Jan 11/12)
are vendor-estimated. Re-verify MS/BNY dates in early January.

## Summary table

| Ticker | Date | Status | Price (screen) | Bar EPS / Rev | Beat | Guide-risk | Priced-in | Beat→up | Avg abs move | Implied move | Plan |
|---|---|---|---|---|---|---|---|---|---|---|---|
| VEEV | Dec 3 AMC | CONFIRMED | $271.60 | $2.34 / $935M | 8 | 5 | 6 | 62.5% | 9.13% | ±10.8% | B (closest to A) |
| AZO | Dec 8 BMO | ESTIMATED | $3,399.21 | $35.24–36.04 / $4.94B | 5 | 6 | 4 | 33.3%† | 4.20% | ±6.8% | B |
| CTAS | Dec 17 BMO | ESTIMATED | $228.58 | $1.36–1.37 / $3.03B | 8 | 7 | 7 | 62.5% | 4.70% | ±5.6% | B |
| PAYX | Dec 18 BMO | ESTIMATED | $118.13 | $1.28–1.30 / $1.62B | 7 | 6 | 6 | 57.1% | 4.13% | ±7.1% | B |
| MS | Jan 14 BMO | ESTIMATED | $170.88 | $2.93 / ~$20.3B | 7 | 4 | 3 | 62.5% | 3.62% | ±3.3% | B |
| BNY | Jan 15 BMO | ESTIMATED | $149.66 | $2.37 / ~$5.75B | 8 | 5 | 6 | 87.5% | 3.02% | ±2.7% | B (narrowly) |
| BAC | Jan 15 BMO | CONFIRMED | $49.07 | $1.13 / ~$30.5B | 5 | 6 | 2 | 71.4% | 2.92% | ±3.4% | B |

† AZO beat→up rate not judgeable (only 3 measured beats). Implied move exceeds the
realised proxy for VEEV, AZO, CTAS, PAYX and BAC; it is smaller than realised for
MS and BNY. No Plan A anywhere in the field — every research verdict is Plan B.

## 1. VEEV — Veeva Systems — $271.60 — Dec 3 AMC — CONFIRMED

- **Screen:** Health Care Technology; mkt cap $44.0B; fwd PE 25.9x; mean target
  $325.51; 4/4 EPS beats (8/8 over 8q), avg surprise +5.42%; beat→up 62.5%,
  reaction avg +4.3%, avg abs 9.13%, worst −9.8%, last four +15%, −2%, +4%, −10%;
  ret_21d −15.1%; rev growth TTM +10.8%, latest-q YoY +17.6% (accelerating);
  no earnings-quality flags.
- **Date:** CONFIRMED Thu Dec 3, 2026 AMC (IR PR Nov 12); Q3 FY27 (quarter ended
  Oct 31); call 2:00 p.m. PT.
- **Bar:** consensus non-GAAP EPS $2.34, revenue $935.26M (MarketBeat/Fiscal.ai,
  Dec 1–2) — at the very top of the company's own Q3 guide ($932–935M,
  $2.33–2.34). Vendor spread wide (QuiverQuant/Finnhub $2.39/$953.8M).
  39 consecutive quarterly EPS beats.
- **Last four prints:** Q2 FY27 Aug 26: EPS $2.35 vs $2.22 (+5.9%), rev $928M
  (+17.6% YoY), raised FY27 guide, reaction +15.2%. Q1 FY27 Jun 3: $2.24 vs $2.14,
  rev $882.9M (+16.3%), raised guide, reaction −0.1%. Q4 FY26 Mar 4: $2.06 vs
  $1.94, rev $836M (+16.0%), reaction +4.0%. Q3 FY26 Nov 20, 2025: $2.04 vs $1.95,
  rev $811.2M (+16.0%), reaction −9.8% — the template for this print's downside.
- **Revenue/margin:** accelerating into the print (+13.4% → +17.6% over 8
  quarters); subscription +16% YoY in Q2; non-GAAP operating margin ~44.8%.
- **Guide:** guides quarterly + full-year in detail. Q4 FY27 implied by FY guide:
  ~$938–943M (~+12.4% YoY) — a step-down from +17.6%. FY28 consensus $4.13B
  (+11.9%), EPS $10.16 (+10.2%). Guide history: raised Mar, raised Jun, raised
  Aug (FY $3.682–3.687B, EPS ~$9.21). **Raised between quarters in effect:**
  Nov 5 Investor Day — management expects Q3 to "meet or exceed" guidance (8-K
  Nov 6); TAM raised $20B → $30B. The quarter is pre-announced; the print rides
  on the Q4/FY28 guide and call tone.
- **Priced in:** Finnhub Dec 1 close $265.71; −13.45% in 1 month, −18.2% from the
  Oct 23 high ($323.04); ~18.5% below 52w high. 28.7x guided FY27 EPS, 26.0x
  FY28 consensus. Options-implied ±10.8% (EarningsWatcher Dec 1) vs 9.13%
  realised — implied larger. Crowded? No — a nervous long after the AI-disruption
  selloff, not a crowded one.
- **Moat / irreplaceability 8/10:** system of record for life sciences (Vault
  CRM, clinical, regulatory); extreme switching costs, Crossix data network
  effects; $7.24B cash, no debt. Gap down 15% and stuck 18 months: opportunity,
  not disaster, unless FY28 growth breaks below ~10%.
- **Risks:** consensus at guide-high (in-line reads as non-beat); Q4 implied
  guide is a step-down; AI-disruption narrative; services lumpiness.
- **Scores:** beat 8, guide-risk 5, priced-in 6. **Plan B (closest to A).**

## 2. AZO — AutoZone — $3,399.21 — Dec 8 BMO — ESTIMATED

- **Screen:** Consumer Discretionary, automotive retail; mkt cap $54.7B; fwd PE
  16.8x; mean target $3,655.58; 3/4 EPS beats, avg surprise +1.62%; beat→up
  33.3% on 3 measured beats — NOT judgeable; reaction avg −2.3%, avg abs 4.20%,
  worst −9.0%, last four +3%, −9%, −6%, −7%; ret_21d +1.6%; rev YoY +5.6%;
  no earnings-quality flags.
- **Date:** ESTIMATED Tue Dec 8, 2026 BMO. No company confirmation as of Dec 2;
  pattern (Q1 FY26 was Tue Dec 9, 2025 BMO) supports it. Re-check IR Dec 7.
- **Bar:** consensus EPS $35.24 (MarketBeat) to $36.04 (Zacks), revenue $4.94B;
  implies +13.5–16.1% EPS, +6.7% revenue vs Q1 FY26. Revisions: 2 up / 10 down
  on next-quarter EPS in 30 days — the Street has been cutting into the print.
- **Last four prints:** Q4 FY26 Sep 22: EPS $56.05 vs $54.08, rev $6.59B vs $6.70B
  MISS, comps +1.6% (DIY −0.6%), reaction +3%. Q3 FY26 May 26: EPS $38.07 vs
  $36.22, rev $4.84B vs $4.86B MISS, reaction −9% (margin warning). Q2 FY26 Mar 3:
  EPS $27.63 vs $27.59, rev $4.27B vs $4.31B MISS, reaction −6%. Q1 FY26 Dec 9,
  2025: EPS $31.04 vs $32.69 MISS, rev in line, reaction −7%. **Revenue missed
  4/4.**
- **Revenue/margin:** domestic comps 4.8% → 3.4% → 4.1% → 1.6% — clear
  deceleration; commercial +8.6% is the offset. Gross margin noisy (LIFO,
  tariff refunds: Q4 +182bp incl. $4.43/share refund benefit that will not repeat).
  Buybacks $2.01B exceeded FCF $1.82B in FY26 — EPS growth increasingly
  buyback-flavoured.
- **Guide:** does not guide EPS/revenue; guides operating drivers. Q1 FY27 comps
  guided "relatively flat", FY27 domestic comps flat to low-single-digit — while
  consensus revenue implies +6.7%. The consensus bar sits above management's own
  run-rate framing. CFO Jamere Jackson resigned effective Nov 25, 2026 (to FedEx);
  interim principal financial officer J. Scott Murphy fronts the Dec 8 call.
  Peer: O'Reilly reported Oct 28 — comps +7.2%, raised FY comp guidance to
  5.5–6.5% — taking share in the same quarter AZO guides flat.
- **Priced in:** Finnhub Dec 1 close $3,220.99; −0.98% in 1 month, −15.83% YoY;
  ~19% below 52w high. Fwd PE ~16.9x. Options-implied ±6.7–6.9% vs 4.20%
  realised — implied materially larger. Not crowded.
- **Moat / irreplaceability 7/10:** scale (8,031 stores), distribution density,
  commercial relationships; aging fleet tailwind. But O'Reilly is out-executing
  AZO on comps (+7.2% vs +1.6%) — the moat protects the industry, not AZO's share.
- **Risks:** fifth straight revenue miss is the base case; DIY traffic decline;
  LIFO/tariff-refund margin noise; CFO vacuum; O'Reilly contrast on the call.
- **Scores:** beat 5, guide-risk 6, priced-in 4. **Plan B.**

## 3. CTAS — Cintas — $228.58 — Dec 17 BMO — ESTIMATED

- **Screen:** Industrials, diversified support services; mkt cap $90.8B; fwd PE
  36.4x; mean target $218.44 (BELOW price); 4/4 EPS beats, avg surprise only
  +0.99%; beat→up 62.5%, reaction avg +0.1%, avg abs 4.70%, worst −10.6%, last
  four −3%, +7%, −5%, +1%; ret_21d +2.2%; ~1.9% below 52w high; no
  earnings-quality flags.
- **Date:** ESTIMATED Thu Dec 17, 2026 BMO (pattern: Q2 FY26 was Thu Dec 18, 2025
  BMO). Not confirmed by the company as of Dec 2.
- **Bar:** consensus EPS $1.36–1.37, revenue $3.03B — tight range; implies +12.4%
  EPS, +8.2% revenue vs Q2 FY26.
- **Last four prints:** Q1 FY27 Sep 23: adj EPS $1.39 vs $1.35, rev $3.01B (+10.9%
  YoY, first $3B+ quarter), raised FY27 guide, reaction −3.4% (beat + raise, stock
  down). Q4 FY26 Jul 15: adj EPS $1.29 vs ~$1.24, rev $2.91B (+8.9%), reaction
  +4.4%. Q3 FY26 Mar 25: EPS $1.24 vs $1.24 in line, rev $2.84B (+8.9%), raised
  guide, reaction −0.7%. Q2 FY26 Dec 18, 2025: EPS $1.21 vs $1.20, rev $2.80B,
  raised guide, reaction +1.3%.
- **Revenue/margin:** organic growth 8.2% → 8.4% → 8.9%, volume-led; gross margin
  51.5% (record), operating margin 23.6% (+90bp). Cleanest P&L trend in the field.
- **Guide:** annual, detailed. FY27 guide (raised Sep 23): revenue $12.15–12.27B
  (7.9–8.9%), adj EPS $5.45–5.54 (10.3–12.1%). Five straight raises. A mere
  reaffirmation now reads as a cut. **UniFirst binary dominates the print:**
  agreed Mar 10, 2026 to acquire UniFirst (~$5.5B); FTC Second Request Jun 11;
  timing agreement bars close before Dec 11, 2026; Reuters Oct 27: FTC signalled
  intent to sue; "last rites" meeting with FTC Chair reported Dec 1; merger
  agreement expires Jan 10, 2027. FY27 guide EXCLUDES UniFirst — a block does not
  change the guide but kills the synergy story. The Dec 17 print sits 6 days
  after the Dec 11 window opens.
- **Priced in:** Finnhub Dec 1 close $224.15; −0.28% in 1 month, +11.7% in 3
  months; ~4% below 52w high. Fwd PE 36.4x — richest in the field; mean target
  below price. Options-implied ±5.6% vs 4.70% realised — implied larger. Crowded,
  relatively: near highs, 36x, five raises already banked.
- **Moat / irreplaceability 8/10:** route density, scale, recurring contracted
  revenue; AI cannot launder uniforms. The moat is so strong it attracts
  antitrust — that is the risk, not technology.
- **Risks:** FTC binary swamps the quarter; guide fatigue (sixth straight raise
  needed); organic growth below ~8% would crack the volume story; 36x leaves no
  room for disappointment.
- **Scores:** beat 8, guide-risk 7, priced-in 7. **Plan B.**

## 4. PAYX — Paychex — $118.13 — Dec 18 BMO — ESTIMATED

- **Screen:** Industrials, HR & employment services; mkt cap $42.1B; fwd PE
  17.9x; mean target $116.13; 4/4 EPS beats, avg surprise +1.80%; beat→up 57.1%,
  reaction avg −1.4%, avg abs 4.13%, worst −9.4%, last four −9%, −2%, +3%, +2%;
  ret_21d +2.0%; earnings-quality flag RECEIVABLES_OUTRUN (see below).
- **Date:** ESTIMATED Fri Dec 18, 2026 BMO. Dec 17 dissent (TipRanks DE listing)
  resolved in favour of Dec 18 (third-Friday pattern; last two Q2 prints on the
  third Friday). Not confirmed by the company as of Dec 2; re-check week of Dec 14.
- **Bar:** consensus adj EPS $1.28–1.30, revenue $1.62B — implies only +2–3% adj
  EPS, +4.0% revenue. A deliberately low bar: the quarter was pre-guided to ~+4%
  revenue. Zacks ESP −2.65% (leans miss); estimates cut in the last 30–60 days.
- **Last four prints:** Q1 FY27 Sep 23: adj EPS $1.34 vs $1.32, rev $1.631B
  (+5.9% YoY), Mgmt Solutions +4%, PEO +12%; reaffirmed FY guide, raised PEO and
  interest-on-funds guides; reaction −8.8% on tone. Q4 FY26 Jun 24: adj EPS $1.32
  vs $1.31, rev $1.606B, reaction −1.7%. Q3 FY26 Mar 25: adj EPS $1.71 vs $1.67,
  rev $1.81B, reaction +3.0%. Q2 FY26 Dec 19, 2025: adj EPS $1.26 vs $1.23, rev
  $1.56B (narrow miss), reaction −1.7%. EPS beats 4/4 by $0.01–0.04; stock fell
  after 3 of the last 4 prints.
- **Revenue/margin:** headline growth decelerating (+5.9% in Q1 FY27 vs +12–20%
  in FY26 — the Paycor anniversary cliff); Mgmt Solutions +4% vs +5–6% guide
  (trending to the low end); PEO +12% is the offset but lower-margin. Adj
  operating margin 42.0% (+130bp) — margins expanding on productivity/AI.
- **Guide:** annual, by segment. FY27: total revenue +5–6% (reaffirmed), Mgmt
  Solutions +5–6% (reaffirmed, trending low end), PEO +7–8% (raised), interest
  on funds $200–210M (raised), adj EPS +7–9% (reaffirmed). FY adj EPS consensus
  $5.96 is dead-centre of the +7–9% guide. Q2 consensus equals the pre-guided
  ~+4% revenue. Guide history: reaffirm-and-nibble, not a raise streak — and the
  market punished the Sep 23 reaffirmation with −9%. Peer ADP reported Oct 28:
  revenue +6%, adj EPS beat, RAISED FY27 revenue guide to ~6% and adj EPS to
  +10–12% — a firmer employment tone than Paychex's "flat employment" assumption.
- **Earnings-quality flag — RECEIVABLES_OUTRUN: verdict BENIGN-TO-WATCH.**
  Receivables +7.2% in Q1 vs +5.9% revenue; Q1 operating cash fell to $413.5M
  from $718.4M YoY. But the cash decline is concentrated and explained
  (payables swing, deferred taxes); the receivables balance is structurally
  inflated by purchased receivables ($1,199.8M) and PEO unbilled receivables
  ($680.2M) growing with the PEO worksite-employee base — a business-model
  artefact, not channel-stuffing. Watch Q2 operating cash: Q1 dividend ($424.1M)
  exceeded Q1 FCF ($357.4M).
- **Priced in:** Finnhub Dec 1 close $114.31; −1.02% in 1 month; ~11% below 52w
  high. Fwd PE ~19–20x at the Finnhub price. Options-implied ±7.1% vs 4.13%
  realised — implied MUCH larger; last print priced ±7.2% and closed −8.8%. Not
  crowded — feared: the Sep selloff is fresh memory.
- **Moat / irreplaceability 6/10:** switching costs (tax, benefits, compliance),
  scale, WISE AI layer; but SMB payroll is crowded (ADP, Rippling, Gusto, Deel)
  and customers can switch in a quarter. Dividend ~4%+ pays you to wait.
- **Risks:** tone repeat (Sep 23 template); Mgmt Solutions below +4% or a guide
  trim; flat-employment assumption vs ADP's +2% pays-per-control; Fed cuts trim
  interest-on-funds; ESP negative.
- **Scores:** beat 7, guide-risk 6, priced-in 6. **Plan B.**

## 5. MS — Morgan Stanley — $170.88 — Jan 14 BMO — ESTIMATED

- **Screen:** Financials, investment banking & brokerage; mkt cap $267.1B; fwd PE
  12.8x; mean target $211.50 (+24% upside); 4/4 EPS beats (8/8 over 8q), avg
  surprise +11.18% (largest in field); beat→up 62.5%, reaction avg +1.5%, avg
  abs 3.62%, worst −4.5%, last four −3%, −4%, +5%, +6%; ret_21d −5.1%; rev growth
  TTM +22.2%, latest-q YoY +10.5% but rev_accel −11.7%; operating margin 40.2%,
  ROE 18.0%. Earnings-quality flags: HIGH_ACCRUALS, LOW_CASH_CONVERSION,
  RECEIVABLES_OUTRUN (see below).
- **Date:** ESTIMATED Thu Jan 14, 2027 BMO. Majority view (TipRanks, MarketBeat,
  StockAnalysis, Longbridge); pattern supports it (Jan 15 / Apr 15 / Jul 15 /
  Oct 14, 2026, always BMO). **Dissent: Zacks says Wed Jan 21, 2027 AMC.**
  MS IR homepage lists NO Q4 date as of Dec 2, 09:35 UTC. Zacks is demonstrably
  wrong on BAC's date, which weakens its dissent — but re-verify in early January.
- **Bar:** consensus Q4 EPS ~$2.93 (Zacks; range $2.67–$3.38), revenue ~$20.0–20.4B
  — +9.3% EPS, +13% revenue YoY vs Q4'25, a demanding bar for the seasonally
  weakest quarter. Zacks ESP +1.93%.
- **Last four prints:** Q4'25 Jan 15: $2.68 vs ~$2.41, rev $17.89bn, reaction
  +5.8%. Q1'26 Apr 15: $3.43 vs $3.02 (record quarter), reaction up (~+5%
  screen; exact close not independently verified). Q2'26 Jul 15: $3.46 vs $2.89
  (+19.7%), rev $21.35bn (record), reaction −4% area (a beat that faded; Jul 15
  close was the 52w high print — treat screen signs for Q2 with caution).
  Q3'26 Oct 14: $3.03 vs $2.83–2.93, rev $20.34bn (+11.6% YoY), reaction −2.7%
  (options had priced ±3.9%). Beats are routine; the stock does not reliably
  rise on them.
- **Revenue/margin:** decelerating off a Q2 peak ($17.89B → $20.58B → $21.35B →
  $20.34B); Q3 expenses +12.4% YoY vs revenue +11.6% (negative operating
  leverage). Q3 segments: Equities $5.80bn +41%, FICC $2.01bn −7%, IB $2.16bn
  +2%; Wealth record $9.07bn (+10%), $232bn net new assets (record), client
  assets $10.5tn; ROTCE 22.6%, fifth straight quarter >20%.
- **Guide:** no formal EPS/revenue guidance; qualitative only (Q4 tax slightly
  above Q3; modest NII increase in Q4; NII to expand next year on loan growth).
  Forward bar: Q1'27 EPS $3.41–3.57, FY27 EPS $13.34. FY26 EPS $12.83 implies Q4
  $2.91 ≈ consensus — internally consistent, not a stretch. Anthropic IPO adds
  ~$113m fees in Q4 (~0.6% of revenue — symbolic, not material).
- **Earnings-quality flags — all explained by the balance-sheet-float model:**
  HIGH_ACCRUALS — broker-dealer accruals dominated by trading assets and
  securities-financing balances scaling with client activity. LOW_CASH_CONVERSION
  (CFO/NI −2.85) — CFO is meaningless for a bank/broker; cash flow swings with
  trading inventory, client deposits and securities-borrowed. RECEIVABLES_OUTRUN
  — receivables grew with the +41% equities franchise and record client balances;
  payables/client liabilities grew in parallel (deposits +$30bn seq.). Verdict:
  flags lower the quality cushion but are not evidence earnings run ahead of cash.
- **Priced in:** Finnhub Dec 1 close $174.82; 52w high $232.25 (Jul 15) — ~25%
  below high; −5.9% in 1 month, −18.7% in 6 months. Fwd PE 12.8x. Options-implied
  ±3.3% vs 3.62% realised — implied SMALLER than realised. Not crowded; the tape
  is fatigued after two faded beats.
- **Moat / irreplaceability 8/10:** Wealth ($10.5tn client assets) + integrated
  IB/prime brokerage; scale, trust, balance sheet. AI is a tool MS uses more
  than a threat. Gap down 15% and stuck 18 months: opportunity (22% ROTCE at
  ~11x forward, $1.15 dividend) provided Wealth flows do not reverse.
- **Risks:** Q4 trading seasonality vs +13% revenue bar; FICC −7% in Q3;
  expenses outgrowing revenue; date risk (Jan 21 dissent); Anthropic fee
  over-read.
- **Scores:** beat 7, guide-risk 4, priced-in 3. **Plan B.**

## 6. BNY — BNY Mellon — $149.66 — Jan 15 BMO — ESTIMATED

- **Screen:** Financials, asset management & custody banks; mkt cap $100.7B; fwd
  PE 14.5x; mean target $163.70; 4/4 EPS beats, avg surprise +9.25%; beat→up
  87.5% (best in field), reaction avg +2.5%, avg abs 3.02%, worst −2.0%, last
  four +3%, +5%, +2%, +2% (all up); ret_21d +2.6%; rev growth TTM +12.0%,
  latest-q YoY +12.7%; operating margin 38.4%, ROE 14.9%. No earnings-quality flags.
- **Date:** ESTIMATED Fri Jan 15, 2027 BMO (modal view; pattern supports it).
  **Dissent: Zacks/Finnhub say Jan 12 (AMC per Zacks); GNG says Jan 11.**
  BNY IR page lists NO Q4 date as of Dec 2, 09:35 UTC. Re-verify in early January.
- **Bar:** consensus Q4 EPS ~$2.37 (range $2.34–$2.45), revenue ~$5.7–5.8bn —
  +13.9–17.3% EPS, +11% revenue YoY. Estimates raised +1.3% (2026) / +1.5%
  (2027) since Oct 15; Zacks ESP −0.06% (flat). Tight dispersion — a small miss
  would stand out.
- **Last four prints (all up, all beats):** Q4'25 Jan 13: $2.02 vs $1.91, rev
  $5.18bn (+6.8%), reaction +1.9%. Q1'26 Apr 16: $2.25 vs $1.96, rev $5.41bn
  (+12.9%), reaction +2.2%. Q2'26 Jul 15: $2.46 vs $2.20–2.23, rev $5.70bn
  (+13.3%), reaction +5.1%. Q3'26 Oct 15: $2.37 adj. vs $2.26–2.27, rev $5.68bn
  (+12% YoY), reaction +3.2%. Cleanest reaction record in the batch.
- **Revenue/margin:** growth stepped up from ~7% to ~12–13% and held; Q3 flat
  sequentially ($5.70B → $5.68B) — sustained, not accelerating. Pre-tax margin
  39% Q3, ROTCE 29%, ~390bps positive operating leverage. AUC/A record $63.4tn
  (+10%); ETF servicing +26%.
- **Guide:** formal, quantitative full-year guidance — the only one of the three
  banks. **Raised three times in 2026** (Jan → Apr → Jul → Oct: operating
  leverage to nearly 500bps, revenue mid-12–13%, NII +15%). Each raise followed
  by a positive reaction. Forward bar: Q1'27 EPS $2.47, FY27 EPS $10.44 (+11.1%).
  **Watch-out:** guide-implied Q4 EPS is ~$2.32, slightly BELOW consensus $2.37 —
  BNY must beat its own implied midpoint to merely meet the street. The FY27
  outlook initiation (with the Q4 print) is the real swing factor.
- **Priced in:** Finnhub Dec 1 close $150.94; 52w high $165.84 (Sep 4) — only ~9%
  below high; +30.0% YTD, +34.7% in 1 year. Fwd PE 14.5x — highest in the banks
  batch. Options-implied ±2.7% vs 3.02% realised — implied SMALLER than realised.
  Mildly crowded: no valuation cushion, but the market has wanted to own this
  story all year.
- **Moat / irreplaceability 9/10:** world's largest custodian ($63.4tn AUC/A) —
  plumbing nobody can in-source; AI-driven asset growth increases AUC/A. Gap down
  15% and stuck 18 months: clear opportunity (29% ROTCE at ~13x).
- **Risks:** consensus above guide-implied Q4 midpoint ("meet the guide, miss the
  street"); NII sequential softness (Q3 −2% QoQ); FY27 guide initiation could
  disappoint on leverage; Investment Management $22bn Q3 cash outflows; date
  risk (Jan 12 vs Jan 15).
- **Scores:** beat 8, guide-risk 5, priced-in 6. **Plan B (narrowly).**

## 7. BAC — Bank of America — $49.07 — Jan 15 BMO — CONFIRMED

- **Screen:** Financials, diversified banks; mkt cap $338.6B; fwd PE 9.4x; mean
  target $62.48 (+27% upside); only 3/4 EPS beats, avg surprise +0.36% with
  surprise trend −10.75 (collapsing); beat→up 71.4%, reaction avg +0.5%, avg abs
  2.92%, worst −4.8%, last four −5%, +2%, +2%, −4%; ret_21d −2.6%; rev growth
  TTM only +2.1%, EPS YoY latest q −14.2%; operating margin 35.3%, ROE 10.7%.
  No earnings-quality flags.
- **Date:** CONFIRMED Fri Jan 15, 2027 BMO (BAC IR page, crawled Dec 2, 09:35 UTC:
  "Next Quarterly Earnings Release — Friday, January 15, 2027"). Zacks shows
  Jan 13 — demonstrably wrong against the IR page.
- **Bar:** consensus Q4 EPS ~$1.13 (range $1.09–$1.20), revenue ~$30.4–30.8bn —
  +15.3% EPS, +7–8% revenue YoY. Zacks ESP −1.04% (negative — only negative ESP
  in the batch). FY26 EPS vendor gap: Zacks $4.51 vs StockAlarm $4.37 — consensus
  itself is fuzzy.
- **Last four prints:** Q4'25 Jan 14: $0.98 vs $0.95–0.96, rev $28.4bn, reaction
  −3.3% to −4% (beat, fell on soft IB fees and modest NII guide). Q1'26 Apr 15:
  $1.11 vs $0.996–1.02, rev $30.27bn, NII guide raised to 6–8%, reaction +1.8%.
  Q2'26 Jul 14: $1.21 vs $1.13, rev $31.56bn (+15% YoY), NII guide to top end
  (~8%), reaction +~2%. Q3'26 Oct 14: **$1.08 adj. ($0.91 GAAP) vs $1.10–1.11 —
  MISS**, rev $29.96bn vs $30.58bn, reaction −4.2% — driven by a $1.2bn AML
  regulatory settlement ($0.17/share) plus trading −5.5% and IB fees −15.9%.
  The market is not paying for BAC beats and is punishing its misses — the worst
  payoff skew in the batch.
- **Revenue/margin:** weakest top line in the batch (TTM +2.1%). NII (FTE) $16.6bn
  in Q3 (+8% YoY), yield 2.16% marching toward a 2.3% medium-term target; loans
  $1.25tn (+6% YoY); deposits $2.04tn (+2%). Q3 pre-tax pre-provision income down
  YoY even before the settlement. FICC $2.5bn −17% in Q3 (ended a 17-quarter
  trading growth streak); Equities record $2.5bn +10%.
- **Guide:** most explicit NII guidance of the three. Jan 2026: NII +5–7% → Apr:
  raised to 6–8% → Jul: raised to top end (~8%) → Oct: reaffirmed ~8% for FY26
  and added **2027 +8% or more**. Forward bar: Q1'27 EPS $1.23, FY27 EPS $5.18
  (+14.9%) — the steepest FY bar in the batch; it assumes NII +8% AND a
  trading/IB recovery AND buyback accretion all at once. Q3's $1.08 adj. is the
  more honest run-rate vs the ~$1.30/qtr FY27 average needed.
- **Priced in:** Finnhub Dec 1 close $48.70; 52w high $65.22 (Aug 17) — ~25%
  below high; ~6% above 52w low; −11.5% YTD. Fwd PE 9.4x — cheapest in the batch
  by a wide margin. Options-implied ±3.4% vs 2.92% realised — implied LARGER than
  realised (only bank where options price more than history). Not crowded — the
  opposite: Berkshire has been trimming. Cheapness is the trap and the
  opportunity in equal measure.
- **Moat / irreplaceability 6/10:** #1 US consumer deposit franchise, #1
  small-business lender 21 straight quarters; but consumer banking faces
  fintech/AI-native attackers and Global Markets/IB is losing share. Gap down 15%
  and stuck 18 months: a hold-your-nose opportunity if NII delivers +8% and
  credit holds.
- **Risks:** Q3 miss broke the streak; Q4 bar (+15% EPS) set against a Q4'25
  that itself beat; FICC stabilisation needed; IB fees −15.9% in Q3 (share loss,
  not cyclicality, if repeated); further regulatory charges after the $1.2bn AML
  settlement; fuzzy consensus (vendor EPS gap).
- **Scores:** beat 5, guide-risk 6, priced-in 2. **Plan B.**

## What the panel should weigh

- **Actionable now is VEEV vs AZO — and it is not close on doctrine.** VEEV has
  the accelerating revenue, the confirmed date, and the pre-announced quarter;
  AZO has a decelerating comp story, an unconfirmed date, a missing CFO and a
  consensus bar above its own guidance. The only thing AZO has is a lower
  priced-in score.
- **The watchlist is where the quality is.** BNY has the best reaction record
  (87.5% beat→up, all four last prints up) and the best guide momentum (three
  raises in 2026); MS has the best quality and the most de-rated price but the
  market has stopped rewarding its beats and its date is unconfirmed; CTAS has
  the cleanest P&L but the worst setup (FTC binary + 36x).
- **Implied > realised for five of seven names.** The options market is charging
  more than history delivered for VEEV, AZO, CTAS, PAYX and BAC — the market
  expects bigger prints than the screen's proxies. That is the trap made visible.
- **Two dates are confirmed (VEEV Dec 3, BAC Jan 15); five are estimated.**
  A wrong date invalidates the trade — the verifier must re-check VEEV's Dec 3
  AMC date against Veeva's IR page as its first task.
- **Price hygiene:** use the screen `currentPrice` for the ledger; use the
  Finnhub Dec 1 closes for valuation discussion. Never blend them.
