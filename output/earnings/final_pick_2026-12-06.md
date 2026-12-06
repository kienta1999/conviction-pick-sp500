> Run by: Muse Spark (muse-spark-1.3) — full panel

# Final pick — earnings — 2026-12-06

**Plan B — enter AFTER the print, on a confirmed beat-and-raise with a positive
first session. No position before the print.**

> **NO SAFE FALLBACK.** The 12–18 month fallback EV is +4.8% over the verified
> price — below the +15% guardrail. This is a trade with no acceptable place to
> land if the print goes wrong: a bad gap becomes a permanent loss rather than
> an inconvenience, unless the exit rule below is followed. The event exit rule,
> not the bear target, governs this position.

## THE PICK

**BNY — BNY Mellon**, Financial Services / Asset Management & Custody Banks.
Market cap ~\$98B. Price at pick (verified Dec 4 close): **\$146.14**. Analyst mean
target ~\$164 (+12.4% vs the price at pick). Forward P/E 14.2x. Reports Q4 FY2026 on
**Fri Jan 15, 2027, BMO** — CONFIRMED by the company's own press release
(PRNewswire, Aug 4, 2026; results ~6:30 a.m. ET, call 11:00 a.m. ET). Verification
re-confirmed the date from the primary source; the Dec 3 run's Jan 12 date was wrong.

**Price note:** the screen (`shortlist_2026-12-05.json`, generated Dec 5, 09:19)
carried \$147.99 for BNY — verification established that is the **Dec 3 close**.
Dec 5, 2026 was a Saturday (no trading), so the Dec 4 close (\$146.14) is the
current price and is used as price at pick. The same one-day staleness applied to
GS (\$842.57 screen vs \$819.50 Dec 4 close), MS (\$173.73 vs \$169.90) and FAST
(\$53.61 vs \$54.33); CTAS, PAYX and AZO screen prices matched their Dec 4 closes.

**Thesis in one paragraph.** BNY is the highest-probability beat-and-raise in the
field and the only name whose reaction record says the market actually pays for
its beats: 8-for-8 EPS beats, guidance raised at all four 2026 prints, revenue
growth holding at +12–13% for three straight quarters while GS and MS both
decelerate off Q2 peaks, and a forward bar that sits *below* the run-rate —
FY2027 consensus asks for only +5.5% revenue and +11% EPS against a business
growing revenue 12–13% and EPS +24–42% year over year. The catch is the Q4 bar
itself: consensus EPS (\$2.35–2.37) sits slightly above BNY's own guide-implied
~\$2.32, so an in-line print can read as a disappointment, and holders (up
26–29% year to date) expect a fifth straight raise. That asymmetry — a good
business with a bar set just above its own guidance — is exactly why this is
Plan B, not a hold-through call: wait for the number to confirm the raise, then
buy the drift.

## The event plan

### THE DISQUALIFIER CHECKLIST — Gate A1 (run first; any ticked box ends Plan A)

- [ ] Stock up **more than 15%** over the 21 sessions into the print — CLEAR.
  `ret_21d` is −0.9% (screen); the stock consolidated rather than running.
- [ ] **Either of the last two prints** was a beat that the stock fell on —
  CLEAR. Last two beats both rose: Q3 FY26 +3.2% and Q2 FY26 +5.1% (verified
  print-day closes).
- [ ] Guidance was **raised between quarters** — CLEAR. The raise happened ON
  the Q3 call (Oct 15), not between quarters; no pre-announcement, analyst-day
  or conference raise has followed. (A MarketBeat item dated Oct 21 restates
  the Oct 15 guidance — \$22.5B FY26 revenue vs \$22.3B consensus — it is a
  vendor restatement of the print-day raise, not a fresh raise.)
- [ ] The report **date is not confirmed** on the company's own IR page —
  CLEAR. Fri Jan 15, 2027, BMO, confirmed by the company PR of Aug 4, 2026.
- [x] The expected move is **inside the name's own `reaction_avg_abs_move`**
  (3.0%) — TICKED. Probability-weighted expected move is ~+1.2% (see Gate A2
  below), inside the ±3.0% realised average absolute move and inside the
  ~±3.4–3.5% options-implied move estimated from prior prints (no live January
  implied move was found). The thesis is the market's base case, not an edge —
  holding through the print buys a coin flip at the market's own price.
- [ ] Next-quarter consensus implies an **acceleration the last 2–3 quarters
  have not shown** — CLEAR. FY2027 consensus (+5.5% revenue, +11% EPS) is
  *below* the 12–13% revenue run-rate; the bar asks growth to halve, not
  accelerate.

**One box ticked (box 5), so there is no Plan A.** The name drops to Plan B.

### Which plan, and why

**Plan B — buy the drift.** No position before the print. Enter only after the
number, and only if all three confirm: (a) the company beat on EPS **and**
revenue, (b) the guide for the next quarter / full year was **raised or
reaffirmed above consensus** — not merely "in line", (c) the market rewarded it,
i.e. the first full session after the print (Fri Jan 15) closed **up**. The
four-lens panel was unanimous on Plan B (A, B, C all picked BNY on Plan B; D
nominated NO TRADE for any pre-print position, which is the same conclusion
reached from the other side). BNY is the closest call in the batch — an in-line
Q4 plus an FY27 guide at/above +5.5% revenue is the base case, not a stretch —
but the Q4 bar sitting above the guide-implied EPS means the gap risk is not
paid for by the setup.

### The pre-registered prediction

- **Direction: up. Expected move: +1.2%. Implied move (name's own
  `reaction_avg_abs_move`): 3.0%.** Recorded in the ledger at pick time
  (`event_pred_dir=up`, `event_pred_move=1.2`, `event_implied_move=3.0`).
- The +1.2% is the probability-weighted expected move across the event scenarios
  below (55% beat-and-raise at +4%, 30% in-line at −0.9%, 15% miss at −5.1%).
  It is deliberately smaller than the ±3.0% implied move: the panel's call is
  that the print goes up, not that it goes up by more than the market already
  prices.

### Entry

**Plan B trigger — enter Tue Jan 19, 2027** (Mon Jan 18 is MLK Day, market
closed), on the session after the reaction session, **only if** Fri Jan 15
closed up **and** the print beat on EPS and revenue **and** FY27 guidance was
raised or reaffirmed above consensus (revenue +5.5% or better, EPS \$10.44 or
better). If any of the three fails, **no position** — the trade is not taken,
and a `kind=close` ledger row is still written at the end of the drift horizon
with `exit_price` equal to `price_at_pick` and a thesis line saying the trigger
never fired. This run **re-underwrites yesterday's BNY Plan B** (same name, same
Jan 15 print, same Jan 19 entry) — it is not a second position. Per POLICY.md
§1.5, one earnings position at a time: BNY queues behind any open earnings
position, and VEEV's Dec 3 print trigger (decided by the Dec 4 session) takes
precedence if it fired.

### Event scenarios with rough probabilities (single session, Jan 15)

| Scenario | Probability | Expected move | What it looks like |
|----------|-------------|---------------|--------------------|
| Beat-and-raise | 55% | +4% (range +3% to +5%) | EPS ≥ \$2.37, revenue ≥ \$5.73B, FY27 guide raised above +5.5% revenue |
| In-line | 30% | −0.9% (range −2% to +1%) | EPS \$2.32–2.36, revenue in line, FY27 merely reaffirmed |
| Miss or weak guide | 15% | −5.1% (range −3% to −8%) | EPS < \$2.32, or FY27 guide cut / NII guide trimmed |

Probabilities are the adjudicator's, from the panel's scenarios: A/B/C/D all put
beat-and-raise at +3–5%, in-line at −2% to +1%, miss at −3% to −8%. The 55%
beat-and-raise weight reflects 8/8 beats, four straight raises, and a forward
bar below the run-rate, trimmed by the Q4 bar sitting above guide-implied EPS.
These are scenario sketches over a single session, not forecasts.

### Exit rule, written before the event

**Plan B exit:** hold the drift for **20–40 sessions** from the Jan 19 entry
(20 sessions ≈ Feb 16, 2027; 40 sessions ≈ Mar 16, 2027). **Exit early the
moment the stock closes back below its Jan 15 reaction-day close** — the drift
thesis is dead at that point, and that is an exit, not a dip to add to. **On a
gap down:** if the Jan 15 print gaps down (trigger fails), there is no position
to exit — do not chase it, do not "buy the dip" on a broken guide. **On a gap
up:** if the reaction is larger than +5%, take the entry as planned but expect
a shallower drift — do not size up into strength. **Close row due by
~Mar 16, 2027** (end of the drift horizon) or at the early exit, whichever
comes first, with `exit_reason=event_exit`.

**What converts the trade into a hold:** only if, after entry, BNY raises FY27
guidance *again* on the Q1 call (Apr 2027) while the stock is still inside the
drift window — and even then only as a deliberate, pre-decided conversion, not
because the price went up. Otherwise the position exits on the rule above. The
fallback thesis (below) is insurance for an ugly exit, not a plan to hold.

### Gate A2 — the expected move (drift)

Gate A applies to Plan A; Plan B still needs A2 computed on the *drift*.
Conditional on the trigger firing (P ≈ 55%), the drift expectation is **+2–3%
over 20–40 sessions** — a PEAD sketch anchored to BNY's own +3.1% average
positive reaction and +2.5% average move, not a measured figure. Unconditional
expected value of the setup is ≈ 0.55 × 2.5% ≈ **+1.4%**, with **zero exposure
when the trigger does not fire** — that asymmetry is the edge. The expected
move is positive and materially better than a coin flip *after* what's priced
in, because the trigger filters out the coin-flip half of the distribution
(the in-line and miss prints, where the panel's expected move is negative) and
only buys the confirmed good news. If the trigger never fires, the outcome is
"no trade", not a loss.

### Gate B — the fallback (warning, not a block)

The 12–18 month EV is **+4.8%** (see Scenarios below) — it does **not** clear
+15%. The pick still publishes, under the **NO SAFE FALLBACK** warning at the
top: if the print goes wrong and the exit is ugly, there is no acceptable place
to land. The fallback scenarios are insurance math, not a second thesis.

## The print

- **Date:** Fri Jan 15, 2027, BMO — **CONFIRMED** (BNY PR, Aug 4, 2026;
  results ~6:30 a.m. ET, call 11:00 a.m. ET). Verification re-confirmed from
  the primary source.
- **Quarter:** Q4 FY2026 (quarter ended Dec 31, 2026).
- **Consensus:** EPS **~\$2.36** (verifier: \$2.37 / \$5.72B; dossier working bar
  \$2.35–2.37 / \$5.72–5.75B), revenue **~\$5.73B**. Sources: Arincen, TickerNerd
  (estimates as of Dec 3, 2026), WalnutInvest. Vs Q4 2025 (\$2.02–2.08 EPS):
  +13–17% EPS, +10–11% revenue YoY. The bar sits essentially *at* Q3's level
  (\$2.37 adj. EPS, \$5.68B revenue) — the Street wants a flat sequential quarter.
- **Revisions:** slightly UP since the Q3 print — 2026 EPS estimates +1.3% and
  2027 +1.5% since Oct 15 (Meqiri); Dec-2026 EPS revisions +3 over 4 weeks.
  No whisper number found.

## The record

| Print | Consensus EPS | Reported EPS | Surprise | Revenue growth | Next-session reaction |
|-------|---------------|--------------|----------|----------------|----------------------|
| Q4 2025, Jan 13, 2026 | ~\$1.90–1.98 | \$2.02 GAAP (\$2.08 adj.) | +5–6% | ~\$5.18B (rev cons. not found) | **+1.9%** |
| Q1 2026, Apr 16, 2026 | ~\$1.93–1.97 | \$2.25 adj. | +15–17% | +12.9% YoY | **+2.2%** |
| Q2 2026, Jul 15, 2026 | ~\$2.22–2.23 | \$2.46 adj. | +10–11% | +13.3% YoY | **+5.1%** |
| Q3 2026, Oct 15, 2026 | ~\$2.26–2.27 | \$2.37 adj. | +4.4% | +12.0% YoY | **+3.2%** |

Reactions are print-day close-to-close moves, verified by the Phase 3.5 verifier
from StockAnalysis closes and Arincen. (Note: the screen's reaction heuristic is
BMO/AMC-ambiguous — the verifier spot-checked the two most recent entries and
confirmed them; for GS the literal next session differed from the print-day
close, so print-day closes are the convention used throughout this file.)
**8/8 EPS beats, 4/4 revenue beats, 4/4 positive reactions.** The surprise has
narrowed (+16.6% → +10.8% → +4.9% over the last three prints) — the beat is
getting thinner even as it persists.

## Why the beats are real

Revenue has grown for **15 straight quarters**; the last three quarters printed
+12.9%, +13.3%, +12.0% YoY, with fee revenue +12% and NII +15% in Q3. Pre-tax
margin 38.5–39% (vs 36.4% a year earlier); expenses +8% vs revenue +12% is
~400–500bps positive operating leverage; ROTCE 29.0%. Earnings quality is clean:
accrual ratio 0.001, CFO/NI 0.94, no flags — the EPS line is cash-backed, not
manufactured. Q3 was guided as the weakest quarter of the year and still printed
+12% revenue with a guide raise. The Q4 bar (+10–11% revenue) is *below* the
guided FY26 mid +12–13% run-rate.

## What's priced in (THE TRAP)

- `ret_21d` −0.9% — no run into the print; no `run_into_print_flag`.
- −12% off the 52-week high (\$165.83); 1-month −0.7% to −0.9%; YTD +26–29%.
- Forward P/E ~14.0–14.2x (consensus target ~\$164, +12%); above GS/MS
  multiples, but BNY's earnings are fee-based and compounding, not trading-peak.
- Options-implied move for the January print: **not found** (no ApexVol page;
  Earnings-Watcher has no live January number yet). Last two prints priced
  ±3.4–3.5% vs ~2–3% realised — implied modestly larger than realised.
- **Verdict:** fairly priced, not crowded — but holders have been trained by four
  straight raises to expect a fifth, and the Q4 consensus EPS sits above the
  guide-implied number. The trap here is an in-line print reading as a
  disappointment, not a crowded unwind.

## The reaction record

`beat_up_rate` **87.5%** (8 measured beats) — the best in the field.
`reaction_avg_move` +2.5%, `reaction_avg_abs_move` **3.0%**,
`reaction_worst` −2.0%. Last four reactions, all positive: +1.9%, +2.2%,
+5.1%, +3.2%. This stock has been paid for its good news every time, while
every other name in the field has been sold on at least one recent beat. The
rate is judgeable (8 measured beats, not 2–3).

## The guide

- BNY guides annually and granularly: revenue growth ex-notables, NII growth,
  expense growth, positive operating leverage (bps), updated every quarter.
- **Guide history, 2026 — RAISED, RAISED, RAISED, RAISED.** Jan: FY26 revenue
  ~+5–6%, NII +10%. Apr: revenue ~+6%. Jul: revenue +10–11%, NII +12–13%,
  ~400bps leverage. Oct: revenue mid +12–13%, NII ~+15%, expenses mid +7–8%,
  ~500bps leverage. Stock reactions on each raise: +1.9%, +2.2%, +5.1%, +3.2%.
- **Forward consensus:** Q1 2027 EPS ~\$2.45–2.47, revenue ~\$5.7B; **FY2027 EPS
  \$10.43–10.44** (range \$9.91–10.70), **FY2027 revenue \$23.7B (+5.5%)**.
  FY26 EPS ~\$9.37–9.43.
- **Run-rate support:** yes, with room. FY26 is running at +12–13% revenue and
  +25–26% EPS; FY27 consensus asks for only +5.5% revenue and +11% EPS. The
  FY27 bar is *below* the current run-rate — the opposite of GS/MS.
- **The Q4 catch:** the Oct guide midpoint implies Q4 revenue ~\$5.75B and EPS
  ~\$2.32 — consensus EPS (\$2.35–2.37) sits *above* the guide-implied number.
  A Q4 print that merely matches guidance can still miss consensus.
- **Raised between quarters?** No — the last raise was at the Oct 15 print.
  (See checklist box 3 for the Oct 21 vendor-restatement note.)

## The fallback

Why this is a business worth owning for 18 months if the exit is ugly: the
world's largest custodian — **\$63.4T in assets under custody/administration
(+10% YoY, Sep 30, 2026)**, \$2.2T AUM, verified from the Q3 PR/10-Q. Custody
is plumbing: switching custodians is a multi-year, regulator-involved migration.
**Irreplaceability 9/10** (highest in the field) — no AI-native startup can
replicate \$63T of custody, a banking licence, and 240 years of counterparty
trust; AI is a tool BNY sells, not a substitute. ROTCE 29.0%, pre-tax margin
~39%, no earnings-quality flags. At ~\$124 (a 15% gap-down) it would be ~12x
FY27 EPS for a fee-compounder growing EPS double-digits. The disaster case is
narrow: a custody pricing war or a major operational/cyber failure. Watch items:
Tier 1 leverage fell to 5.7% in Q3 (only ~\$0.7B above management's 5.5%
floor) after a \$957M AOCI decline — buyback capacity is the constraint; Q3
buybacks averaged \$160.51, 11% above the current price.

## Scenarios & expected value (12–18 month fallback)

Bottoms-up on the business's drivers, anchored to the trailing-four-quarter
baseline (FY26 EPS ~\$9.44; revenue ~\$22.5B; pre-tax margin ~38–39%).

| Scenario | Price | % vs \$146.14 | By when | Probability |
|----------|-------|---------------|---------|-------------|
| Bear | \$125 | −14.5% | 2027-Q2 | 30% |
| Base | \$157 | +7.4% | 2027-Q2 | 45% |
| Bull | \$180 | +23.2% | 2027-Q3 | 25% |

- **Bear (\$125):** the print misses AND the miss reveals something structural —
  the guide is cut, revenue decelerates toward +5%, FY27 EPS lands ~\$9.60 and
  the multiple compresses to 13x. That is the case where you are genuinely stuck
  with it. The bear target is the fallback bear case, **not** the stop — the
  event exit rule above governs this position.
- **Base (\$157):** the business compounds roughly as the last four quarters did
  — FY27 EPS \$10.44 (consensus) at a 15x multiple, revenue +5.5–6%, operating
  leverage ~400bps.
- **Bull (\$180):** the beat-and-raise cadence continues, FY27 EPS reaches
  ~\$10.90 on continued +12% revenue and operating leverage, and the multiple
  holds at 16.5x on a fee-compounder re-rating.
- **Probabilities:** bear 30% (higher than a default — the Q4 bar above
  guide-implied EPS and tightening buyback capacity make a disappointment the
  live risk), base 45%, bull 25% (four raises already; a fifth is the base
  case, a re-rating is not).
- **Expected value:** EV = 0.30 × 125 + 0.45 × 157 + 0.25 × 180 = **\$153.15**,
  **+4.8%** over the \$146.14 price — below the +15% guardrail, hence the
  NO SAFE FALLBACK warning. Labelled research scenarios, not guarantees.
- **Market-implied scenario:** the current price sits closest to **base** — the
  analyst mean target (\$164) sits between base and bull, and the stock trades
  *below* its mean target, honestly stated.

## Key swing factors

1. **Q4 EPS vs the guide-implied ~\$2.32** — the single number that decides
   whether Jan 15 reads as a beat or a disappointment.
2. **FY27 guidance initiation** — revenue +5.5% or better is a raise in
   substance; a mere reaffirmation after four raises reads as a cut.
3. **NII trajectory** — NII was guided ~+15% for FY26; deposit/NII softness
   into Q4 is the guided risk.
4. **Buyback capacity** — Tier 1 leverage 5.7% vs the 5.5% floor; a further
   AOCI hit constrains capital return, which the market has been counting on.
5. **Expense creep** — expense guide rose to mid +7–8% alongside the revenue
   raise; operating leverage depends on revenue staying at +12–13%.

## EPIC driver table

| Driver | Effect | Predictability | Independence | Consensus-gap |
|--------|--------|----------------|--------------|---------------|
| Guide-raise cadence (4 straight raises, FY27 bar below run-rate) | ✓ | ✓ | ✓ | ✓ — the Street prices a reaffirm; the run-rate says a raise is the path of least resistance |
| Custody scale + operating leverage (\$63.4T AUC/A, ~500bps leverage) | ✓ | ✓ | ✓ | ✓ — the market prices BNY as a bank; the earnings are fee-based compounding |
| Q4 bar above guide-implied EPS (\$2.35–2.37 vs ~\$2.32) | ✓ | ✓ | — | — — the market already knows; it is the known trap, not a gap |

Why these beat the deprioritised drivers: deposit beta and AUM flows matter,
but they move the quarter by basis points, while the guide cadence and the
Q4-bar-vs-guide gap decide the reaction by percentage points. A thesis with
no consensus gap would be just buying beta — here the gap is narrow (the FY27
bar is low, but the Q4 bar is high), which is why the trade is Plan B.

## Sizing note (from POLICY.md)

Pre-committed policy applied, not personalised advice. EV \$153.15 vs price
\$146.14 (+4.8%); bear \$125 (−14.5%).
`raw = (153.15 / 146.14 − 1) / (1 − 125 / 146.14) = 0.048 / 0.145 = 0.33`;
`size = min(2%, 2.5 × 0.33) = 0.83%` — the 2% earnings per-pick cap
(POLICY.md §1.5) is not binding. Halved for earnings (applies to every pick in
this mode by construction) → **0.41%**, then halved again under the pilot regime
(§5, until a full quarter of scorecard checks plus the backtest report) →
**~0.21% of investable capital**. Cash-only, no leverage (POLICY.md §2).
One earnings position at a time; total open exposure from this system ≤ 15%.
The owner records the actually deployed % in the ledger row at execution time.
At that hit rate (~54% beat→up in the repo's own measurement) and that variance
(5.9% average absolute move), the edge is thin, and the 2%-cap-halved-twice
sizing **is** the risk control.

## Holding period & exit plan

- **Holding period:** the trade is the drift — 20–40 sessions from the Jan 19
  entry (≈ Feb 16 to Mar 16, 2027). The fallback horizon (12–18 months) applies
  only if the exit is ugly and the fallback thesis takes over, which must be
  decided now (see "What converts the trade into a hold" above), not in the
  moment.
- **Targets with timing:** base target \$157 by ~2027-Q2; bull target \$180 by
  ~2027-Q3 if the raise cadence continues; exit if the stock closes back below
  its Jan 15 reaction-day close, or at the end of the 20–40 session drift
  window, whichever comes first.
- **Thesis-break exit triggers (cancel the trade, do not size down):** the
  report date moving (a delayed filing is a red flag in itself); a negative
  pre-announcement before Jan 15; a peer's print (JPM, BAC, MS on Jan 14–15)
  revealing a sector-wide custody/fee problem; an estimate-revision wave
  downward in the final two weeks; a CFO departure before the print.
- **Leverage-safety note:** a single-session gap of 10–20% is a normal outcome
  in this mode, not a tail — this is where leverage is most obviously
  destructive. Cash-only; the position is sized so a gap is an annoyance, not
  an event. This is risk education, not a leverage recommendation.

## Key risks

- **The trap (priced-in print):** consensus EPS above guide-implied EPS; an
  in-line print reads as a miss. YTD +26–29% means holders expect a raise.
- **Guide exhaustion:** after four raises, the market may treat a fifth raise
  as the minimum, not a positive surprise.
- **Buyback capacity:** Tier 1 leverage 5.7%, only ~\$0.7B above the 5.5%
  floor; buybacks were done at \$160.51 in Q3, above today's price.
- **NII / deposit softness** into Q4, flagged on the Q3 call, plus AUM outflows.
- **Expense creep:** expense guide mid +7–8% needs revenue to stay at +12–13%.
- **Date risk:** none material — the date is company-confirmed. (GS/MS/FAST
  dates in the field remain estimated; BNY's does not.)

## What was verified

Phase 3.5 verification (`parts/2026-12-06/verification.md`), all from primary
or reputable sources, Dec 6, 2026:

- **Date CONFIRMED:** BNY Fri Jan 15, 2027 BMO (~6:30 a.m. ET, 11:00 a.m. call)
  from the Aug 4, 2026 BNY PR. CTAS Dec 17 BMO CONFIRMED from the Dec 3, 2026
  company PR. **GS date status corrected:** the dossier said ESTIMATED with no
  confirmation found — verification found GS's Dec 18, 2025 press release
  explicitly listing "Fourth quarter 2026 – Tuesday, January 19, 2027",
  7:30 a.m. ET release, 9:30 a.m. call. Date unchanged; status upgraded to
  CONFIRMED.
- **Consensus CONFIRMED within vendor spread:** BNY \$2.37 / \$5.72B; GS
  \$15.85–15.93 / \$17.72B; CTAS \$1.37 / \$3.03B.
- **Last-quarter surprise + reaction CONFIRMED** (two most recent entries
  spot-checked): BNY Q2 +5.1% / Q3 +3.2%; GS Q2 +9.1% / Q3 −0.2% (opened
  +3.25%, faded flat); CTAS Q1 FY27 −3.4% / Q4 FY26 +4.4%. One caveat: the
  dossier's figures are print-day close-to-close moves, not the literal next
  session (GS Q3's literal next session was −1.5%); the print-day convention
  is used throughout this file.
- **Next-quarter consensus CONFIRMED:** BNY Q1 ~\$2.47, FY27 \$10.43 / \$23.73B;
  GS Q1 \$19.04–19.12, FY27 \$74.67; CTAS Q3 FY27 \$1.35 / \$3.03B, FY27 \$5.54
  = top of guide.
- **Moat claims CONFIRMED from primary sources:** BNY \$63.4T AUC/A +10% YoY
  (Q3 PR/10-Q); GS record \$1,654M advisory, "#1 in announced and completed
  M&A"; CTAS >1M businesses, ~12,500 routes.
- **Prices settled:** Dec 5, 2026 was a Saturday; Dec 4 closes are GS \$819.50,
  MS \$169.90, BNY \$146.14, FAST \$54.33. The screen's figures were exactly the
  Dec 3 closes — one trading day stale. Dec 4 closes are used as prices at pick.
- Nothing in verification changed the top-3 order or the BNY date; no
  re-adjudication was needed. Two corrections were applied: GS date status
  ESTIMATED → CONFIRMED, and Dec 4 closes instead of screen prices.

## The panel

Four lenses, strictly sequential, each returning a single-pick ballot and a
ranked ballot in one file:

| Lens | Top pick | Runner-up | Conviction | Plan |
|------|----------|-----------|-----------:|------|
| A — Earnings momentum | BNY | CTAS | 7 | B |
| B — Setup / positioning skeptic | BNY | GS | 6 | B |
| C — Quality / moat | BNY | CTAS | 7 | B |
| D — Contrarian / risk skeptic | NO TRADE | — | 2 | B (no pre-print position) |

Weighted single-pick tally (top 2, runner-up 1): **BNY 6, CTAS 2, GS 1.**
Borda: **BNY 40** (4/4 ballots, 4 #1 votes, avg place 1.00); GS 33; CTAS 32;
MS 29; PAYX 21; FAST 21; AZO 20. **Adjudication:** BNY wins outright — three
lenses pick it, and D's NO TRADE is an objection to *pre-print positioning*,
which Plan B already concedes: nobody in the panel argues for holding through
this print. The disagreement is not about the name but about the entry, and
Plan B is the panel's unanimous answer to it. D's warning stands as the
governing caution: the favourite is the name most exposed to an in-line print
reading as a miss, which is why the trigger conditions are written as pass/fail
gates rather than judgement calls on Jan 15.

## Screen metrics (from shortlist_2026-12-05.json)

Price at pick uses the verified Dec 4 close (\$146.14); screen carried \$147.99
(Dec 3 close). Market cap \$99.6B (screen, at Dec 3 price); forward P/E 14.2x;
trailing P/E 16.4x; operating margin 38.4%; ROE 14.9%; revenue growth TTM
+12.0%; EPS YoY +24.1%; revenue YoY (latest quarter) +12.7%; 4/4 EPS beats,
avg surprise +9.2% (surprise trend −2.96); beat-up rate 87.5% (8 measured);
reaction avg move +2.5%, avg abs 3.0%, worst −2.0%; ret 21d −0.9%; 9.8% below
52-week high (screen as-of); analyst upside +11.0% (screen as-of); earnings
quality: no flags (accrual 0.001, CFO/NI 0.94).

*This is research output, not financial advice. Dated 2026-12-06. Screen:
output/earnings/shortlist_2026-12-05.json (generated 2026-12-05 09:19:53).
Dossier: output/earnings/research_dossier_2026-12-06.md. Ballots:
output/earnings/parts/2026-12-06/ballot_{A,B,C,D}1.md. Verification:
output/earnings/parts/2026-12-06/verification.md.*
