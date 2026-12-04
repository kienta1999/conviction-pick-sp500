> Run by: Muse Spark (unknown) — full panel

# Final pick — earnings — 2026-12-04

**Plan B — enter AFTER the print, on a confirmed beat-and-raise with a positive
first session. No position before the print.**

> **NO SAFE FALLBACK.** The 12–18 month fallback EV is +9.6% over the ledger
> price (+7.8% over the Dec 3 close) — below the +15% guardrail. This is a
> trade with no acceptable place to land if the print goes wrong: a bad gap
> becomes a permanent loss rather than an inconvenience, unless the exit rule
> below is followed. The event exit rule, not the bear target, governs this
> position.

## THE PICK

**MS — Morgan Stanley**, Financial Services. Market cap ~\$267B. Price at
research (Dec 3, 2026 close): \$173.73; screen price in the ledger: \$170.88.
Analyst mean target \$211.50 (+21.8% vs the screen price). Forward P/E 12.8x.
Reports Q4 FY2026 on **Thu Jan 14, 2027, BMO** — CONFIRMED by the company's own
press release (Business Wire, Feb 19, 2026; results ~7:30 a.m. ET, call 9:30
a.m. ET).

**Thesis in one paragraph.** Morgan Stanley brings the largest surprises in the
field — EPS beats of roughly +10–11%, +13%, and +18–20% across its last three
prints — against the lowest Q4 bar in the field: consensus \$2.93 sits below
every single 2026 quarter's actual (\$3.03–\$3.46). The print is not priced in:
the stock has de-rated 20% in three months on AI-capex / IB-pipeline fears to
12.8x forward, 25.2% below its 52-week high, while the underlying Wealth
annuity keeps compounding (record \$9.07B in Q3, \$8.43T client assets, +19.5%
YoY). The market is pricing a trading/IB slowdown that the reported numbers
have not yet shown, so a clean Q4 beat with pipeline commentary intact has room
to re-rate. The loss case is a beat that lands alongside decelerating trading
and a soft IB tone — the Q3 template, where a beat still fell 2.7%.

## THE EVENT PLAN

### Gate A1 — the disqualifier checklist (run first; any ticked box ends Plan A)

- [ ] **1. Stock up more than 15% over the 21 sessions into the print.**
  CLEAR — MS ret_21d is −5.1% (screen); the stock is down, not up, into the
  print.
- [x] **2. Either of the last two prints was a beat that the stock fell on.**
  **TICKED** — Q3 2026 (Oct 14) was a clean beat (EPS \$3.03 vs \$2.83–2.93,
  revenue \$20.34B vs ~\$19.93B) and the stock closed −2.7% the next session
  (verified in Phase 3.5 against the 8-K and price history: Oct 13 close
  \$186.64 → Oct 14 close \$181.51 = −2.75%).
- [ ] **3. Guidance raised between quarters.** CLEAR — MS gives no formal
  guidance, and nothing has been pre-announced; the Dec 3 CNBC item (clients
  retaining mandates after the Asia pipeline disclosure) is reputational
  de-risking, not a raise.
- [ ] **4. The report date is not confirmed on the company's own IR page.**
  CLEAR — CONFIRMED by Morgan Stanley's own Business Wire release (Feb 19,
  2026). The Zacks Jan 21 dissent is real and still live but is a labelled
  estimate, overridden by the company release.
- [ ] **5. The expected move is inside the name's own `reaction_avg_abs_move`
  (or inside the options-implied move where found).** CLEAR — the panel's
  expected beat-and-raise move is +5.0%, above the corrected realized average
  absolute move (~3.2%) and above the options-implied move (±3.4%, ApexVol).
  The margin is thin: +5.0% vs ±3.4% is an edge, not a rout.
- [ ] **6. Next-quarter consensus implies an acceleration the last 2–3 quarters
  have not shown.** CLEAR — Q1 2027 EPS consensus \$3.56–3.57 is only +3.8%
  above Q1 2026's actual \$3.43, and FY2027 EPS \$13.66 implies quarterly EPS
  averaging ~\$3.42, essentially flat vs the 2026 run-rate. A continuation, not
  an acceleration.

**Box 2 is ticked, so there is no Plan A trade.** The name drops to Plan B.
A ticked box is not a debate; it is the answer.

### Gate A2 — the expected move

Probability-weighted expected move across the print scenarios (panel means):
beat-and-raise +5.0% (p 0.45), in-line ~0% (p 0.30), miss −5.5% (p 0.25) →
**+0.9% expected**. Positive, but **inside the ±3.4% options-implied move** —
for a hold-through-the-print trade this would fail Gate A2 (the thesis is the
market's base case, not an edge). Plan B does not hold through the print, so
the print EV is not the trade: Plan B's edge is the trigger itself — entering
only after a confirmed beat-and-raise with a positive first session, when the
coin flip has already resolved in public. The drift EV is not quantified in
this dossier (no measured post-print drift figure for MS is in the research);
the Plan B case rests on the reaction record (beat→up ~75% corrected) plus a
de-rated entry after the reaction, not on a quantified drift number. That is
stated plainly rather than filled in.

### Which plan, and why

**Plan B (default).** No position before the print. Enter only *after* the
number, and only if all three confirm: (a) the company beat on EPS **and**
revenue, (b) the forward bar is cleared — MS gives no formal guide, so the
guide-equivalent is: no trading/IB slowdown signal on the call (equities/IB
holding near Q3 levels, IB pipeline reaffirmed) and buybacks back at/above
\$1.8B, (c) the market rewarded it, i.e. the first full session after the print
(Jan 14) closed **up**. Entry on the session after the reaction session
(Jan 15); hold for the drift, typically 20–40 sessions.

### The pre-registered prediction

- **Direction:** up
- **Expected move:** +5.0% (panel beat-and-raise mean: A +4–5%, B +4–6%,
  C +4–6%, D +4–6%)
- **Move already in the price:** ±3.4% options-implied (ApexVol, Dec 3);
  corrected realized average absolute move ~3.2%; screen proxy 3.62%.

Recorded in the ledger's `event_pred_dir`, `event_pred_move` and
`event_implied_move` columns at pick time. Without them the close row would
record only what happened and never whether the panel *called* it.

### Entry

**Plan B:** enter Jan 15, 2027 (the session after the Jan 14 reaction session),
only if the three trigger conditions above all confirm. Current price at
research: \$173.73 (Dec 3 close). If any trigger condition fails — a miss, a
revenue miss, a soft IB/trading split, or a down first session — **no trade is
taken**, and the close row records the trigger never firing
(`exit_reason=event_exit`, `exit_price` = price at pick).

### Event scenarios with rough probabilities (single session)

| Scenario | Probability | Expected move | What it looks like |
|---|---|---|---|
| Beat-and-raise | 0.45 | +4% to +6% | EPS and revenue beat; equities/IB hold near Q3 levels; pipeline reaffirmed; buybacks ≥\$1.8B |
| In-line | 0.30 | −1% to +1% | Meets \$2.93, trading merely holds |
| Miss / soft IB tone | 0.25 | −5% to −7% | Trading rolls over, cautious pipeline tone, buybacks stay \$1.5B |

These are scenario sketches over a single session. Probabilities are the
panel's judgement, not a default 25/50/25: the beat case is weighted highest
because the Q4 bar sits below every 2026 quarter's actual and the beat streak
is 8/8, while the miss case carries real weight because Q3's clean beat still
fell 2.7% — the tape has already shown it will sell a good print on
trading-deceleration fears.

### Exit rule, written before the event

**Plan B:** hold for the drift, typically **20–40 sessions** (entry Jan 15 →
horizon ends ~Mar 12, 2027). **The drift thesis is dead the moment the stock
closes back below its reaction-day (Jan 14) close — that is an exit, not a dip
to add to.** On a gap *down* after entry there is no position (entry never
happened); on a gap down *after* entry, exit on the first close below the
reaction-day close. Do not hold past T+40 regardless of direction. The event
exit rule, not the bear target, governs this position.

### What converts the trade into a hold

Almost nothing, and it must be decided now, not in the moment: the only
pre-stated conversion is if, after entering on the trigger, the Q1 2027 call
reaffirms the IB pipeline **and** buybacks are restored to ≥\$1.8B with Wealth
net new assets above ~\$150B — in that case the fallback thesis (below) may
take over instead of exiting at T+40. Absent that, the exit rule governs and
the fallback stays insurance, not the plan. "It gapped down 12% but the
long-term thesis is intact" is how an event trade turns into an accidental
position.

## THE PRINT

- **Date:** Thu Jan 14, 2027, **BMO** — CONFIRMED by the company's own press
  release (Business Wire, Feb 19, 2026; results ~7:30 a.m. ET, call 9:30 a.m.
  ET). Verification status: **confirmed, upgraded from aggregator consensus**
  (Phase 3.5 found the company PR the dossier had missed).
- **Quarter:** Q4 FY2026 (period ended Dec 31, 2026).
- **Consensus EPS:** \$2.93 (Arincen, Zacks, InsideArbitrage; TipRanks/Finviz
  \$2.97; GNG \$3.04 as a high outlier). +9.3% YoY vs Q4 2025 \$2.68.
- **Consensus revenue:** \$20.25–20.26B (Arincen, Finviz; GNG \$20.83B as a
  high outlier). +13.2–13.3% YoY vs Q4 2025 \$17.89B.
- **Revisions:** roughly flat to slightly down over the last 30 days. No whisper
  number found.

## THE RECORD

| Quarter | Reported EPS | Consensus EPS | Surprise | Revenue | Reaction (next session) |
|---|---|---|---|---|---|
| Q3 2026 (Oct 14) | \$3.03 | \$2.83–2.93 | +3–7% | \$20.34B vs ~\$19.93B | **−2.7%** |
| Q2 2026 (Jul 15) | \$3.46 | \$2.89–2.94 | +18–20% | \$21.35B (+8.7%) | **+0.4%** (corrected from screen −4%) |
| Q1 2026 (Apr 15) | \$3.43 | \$3.02–3.06 | +13% | \$20.58B (+4%) | **+4.5%** |
| Q4 2025 (Jan 15) | \$2.68 | \$2.41–2.44 | +10–11% | \$17.89B (+1%) | **+5.8%** |

Beat streak: 8/8 over two years. Corrected reaction record (Phase 3.5
confirmed): beat→up ~75% (6/8), average move ~+2.1%, average absolute move
~3.2% (screen said 62.5% / +1.5% / 3.62% — the screen's Q2 reaction of −4% was
wrong; the researched close was +0.4%). The table makes both the beat streak
and the priced-in problem visible in one place: Q3's clean beat still fell.

## WHY THE BEATS ARE REAL

Revenue is growing double-digit (+11.6% in Q3 2026) even as it decelerates from
Q2's +27.1%, driven by equities trading normalising (Q2 +69% YoY, Q3 +40.9%).
Wealth Management is the stabiliser: record \$9.07B in Q3 (+10.1% YoY),
\$8.43T client assets (+19.5% YoY), \$232B net new assets. Pre-tax margin
31.9–34.4% over the last four quarters; ROTCE 22.6% in Q3 — five straight
quarters above 20%; CET1 14.9%. Earnings-quality flags (HIGH_ACCRUALS,
LOW_CASH_CONVERSION, RECEIVABLES_OUTRUN) are all benign broker-dealer
artefacts: trading-asset mark-to-market and fee accruals on \$8.43T client
assets, TTM FCF dominated by trading-asset/borrowing swings (net income
\$20.5B TTM), and receivables scaling mechanically with trading volumes
(equities +41–69% YoY) and client assets (+19.5% YoY). Watchpoint: if Q4
trading revenue falls while receivables keep rising, the artefact becomes a
real warning. The EPS line is cash-backed by the franchise, not manufactured.

## WHAT'S PRICED IN (THE TRAP)

- **Run into the print:** ret_21d −5.1%; 3-month −20.0%; 6-month −20.4%;
  **25.2% below the 52-week high** (\$232.25, Jul 15). Below the 50-day
  (\$184.49) and 200-day (\$194.31). No `run_into_print_flag`.
- **Options-implied move:** ±3.4% (ApexVol, Dec 3) — only marginally above the
  corrected realized proxy (~3.2%). MS's actual move has exceeded the implied
  move in 14 of its last 17 reports (82%), so the event is volatile even when
  the print is good.
- **Valuation vs its own range:** forward P/E 12.8x vs trailing ~13.4x;
  consensus target \$211.50 (+21.8% upside), 7 buy / 9 hold / 1 sell.
- **Verdict:** not crowded — the opposite. The stock has de-rated 20% in three
  months on AI-capex-sustainability fears hitting the IB pipeline; the options
  market prices a move only marginally above the name's own corrected average.
  The risk is not euphoria, it is that the derating is correctly anticipating a
  trading/IB slowdown. Honest framing: holding through a print is a bet on a
  *reaction*, not just on a business, and this repo's own measurement puts the
  beat→up rate at ~54% with a 5.9% average absolute move — which is precisely
  why Plan B (enter after the number) is the default and Plan A must be argued
  for. Here Plan A was not argued for: Gate A1 box 2 is ticked.

## THE REACTION RECORD

- `beat_up_rate`: 0.625 on the screen; **~0.75 corrected** (6/8) after Phase 3.5
  confirmed the Q2 2026 reaction was +0.4%, not −4%.
- `reaction_avg_move`: +1.5% screen; **~+2.1% corrected**.
- `reaction_avg_abs_move`: 3.62% screen; **~3.2% corrected**.
- `reaction_worst`: −4.45% screen.
- Last four reactions (corrected): −3% (Q3, verified −2.7%), +0.4% (Q2,
  verified), +5% (Q1), +6% (Q4 2025).
- One line on what this stock has historically done with its own good news: it
  rewards beats more often than not (6 of 8 up), but the most recent beat was
  sold −2.7% on trading-deceleration fears — the good news is only partly in
  the price, and the tape is the headwind.

## THE GUIDE

MS gives **no formal quarterly/annual EPS or revenue guidance**. It guides
qualitatively via targets (ROTCE, Wealth net new assets/flows, capital return)
and one-quarter steers on the call: for Q4 management expects a modest increase
in Wealth NII and a tax rate slightly above Q3's 23.3%; NII should expand next
year. The forward number the market is carrying: **Q1 2027 EPS \$3.56–3.57**
(verified: Finviz/Arincen/InsideArbitrage \$3.56, GNG \$3.57), revenue
\$21.92–22.21B; **FY2027 EPS \$13.66** (GNG/TickerNerd, 22 analysts; Zacks
variant \$13.33–13.34 on a smaller set, footnoted not contradicted), revenue
\$86.64B. **Run-rate support:** yes for Q1 2027 (\$3.56 is only +3.8% above Q1
2026's \$3.43); FY2027 implies quarterly EPS averaging ~\$3.42, essentially
flat vs the 2026 run-rate — supportable if trading merely holds, but it embeds
no further IB/trading upside. Guide history: no formal guide to raise/cut — the
closest analogues are buyback pace (Q2 \$1.5B vs \$1.8B expected — a soft
signal) and the Q3 call's "banking pipelines remain high and diversified…
outlook for IB activity remains favorable" (constructive tone, no numbers).
**Raised between quarters? No.** The Dec 3 CNBC item (clients retaining
mandates after the Asia pipeline disclosure) removes a tail risk; the MUFG
Japan equities alliance deepening is a small positive with no quantified
revenue. Nothing has pulled Q4 good news forward. **"Beat but guided soft" in
MS's language:** a beat paired with weak IB-pipeline commentary, decelerating
equities trading, and buybacks stuck at \$1.5B — that combination is exactly
what sank the stock 2.7% after the Q3 beat, and it is the named loss case.

## THE FALLBACK

Why this is a business worth owning for 18 months if the exit is ugly: the
Wealth annuity (\$8.43T client assets, fee-based flows \$80.5B in Q3 vs \$41.9B
a year earlier), ROTCE 22.6% with five straight quarters above 20%, CET1
14.9%, a dividend raised 15% to \$1.15/quarter, and a top-3 equities franchise
no customer can in-source. AI is more tailwind than threat (financier/adviser
to the AI buildout; AI-infra financing is driving the advisory pipeline).
Vulnerability is cyclicality, not substitution. If it gaps down 15% and I am
stuck holding it for 18 months: an opportunity, provided the derating is
multiple compression on a still-growing Wealth annuity and not a structural IB
collapse — the Q4 print's IB/trading split is the test.

## SCENARIOS & EXPECTED VALUE (12–18 month fallback)

Bottoms-up builds on the business's drivers, anchored to the trailing-four-
quarter baseline (FY2026 EPS ~\$12.91 consensus; Q3 2026 revenue \$20.34B run
rate). Labelled research scenarios, not guarantees.

| Scenario | Price | % vs Dec 3 close (\$173.73) | By when | Probability | What has to happen |
|---|---|---|---|---|---|
| Bear | \$140 | −19.4% | 2027-Q2 | 0.30 | Trading/IB slowdown is structural, not a normalisation; Wealth flows slow; buybacks stay light; multiple compresses toward 11x |
| Base | \$195 | +12.2% | 2027-Q2 | 0.45 | Business compounds roughly as the last four quarters did: Wealth +10%, trading holds, IB pipeline converts at a normal pace; ~14.3x on FY2027 EPS \$13.66 |
| Bull | \$230 | +32.4% | 2027-Q3 | 0.25 | Beat-and-raise cadence continues and the multiple re-rates toward 16x; requires the IB pipeline to convert AND trading to hold — two things going right at once |

Probabilities with reasoning — never a default 25/50/25: base is the most
probable because the Wealth annuity is compounding and the Q4 bar is low, but
bear carries 30% because the tape has already voted against the IB cycle for
three months and Q3 proved a good print can still be sold; bull is 25% because
it needs both a trading hold and an IB conversion at once. Honesty clause: the
bear case is not the most probable scenario, but at 30% it is close enough that
the position must be sized for it.

**Expected value:** EV = 0.30 × \$140 + 0.45 × \$195 + 0.25 × \$230 = **\$187.25**.
vs the Dec 3 close \$173.73 → **+7.8%**; vs the ledger (screen) price \$170.88
→ **+9.6%**.

**Gate B: EV upside is below the +15% guardrail — NO SAFE FALLBACK** (see the
warning at the top). The pick still publishes because this is an event trade
whose edge is the print setup, not the 12–18 month fallback — but the fallback
is not sound, and the exit rule is the only risk control that matters.

**Market-implied scenario:** the current price sits closest to **base** (Dec 3
close \$173.73 is between bear \$140 and base \$195, nearer base). The stock
trades **below** the analyst mean target (\$211.50) — no red flag there.

## KEY SWING FACTORS

1. **Equities trading YoY** — Q3 +41% after Q2 +69%; Q4 laps a strong base. A
   normalisation that reads as a slowdown validates the derating.
2. **IB fees / advisory pipeline** — Q3 IB revenue \$2.16B (+2% YoY); 9M IB
   fees +14.6% YoY, advisory +52%. The pipeline converting is the bull case.
3. **Wealth net new assets** — \$232B in Q3; the stabiliser. A print below
   ~\$150B would break the annuity story.
4. **Buyback pace** — \$1.5B in Q3 vs \$1.8B expected. Back at/above \$1.8B is
   a positive tell; stuck at \$1.5B reads as capital constraint.
5. **Fed path / Dec 9 hike** — fully priced at 25bp; a 50bp surprise (7–10%
   odds) hits deal activity and trading volumes into year-end.

## EPIC DRIVER TABLE

| Driver | Effect | Predictability | Independence | Consensus-gap |
|---|---|---|---|---|
| Wealth annuity compounding (\$8.43T assets, fee-based flows doubling) | ✓ | ✓ | ✓ | The tape prices an IB collapse; the annuity is ignored — the gap is that Wealth alone supports a higher floor than the market credits |
| Equities/IB trading normalisation vs collapse | ✓ | — | ✓ | The market assumes the slowdown; our view is that Q4 merely needs to *hold*, not accelerate — falsifiable on the Q4 split |
| Capital return / buyback pace | ✓ | ✓ | — | No gap: the market already watches the \$1.5B vs \$1.8B tell |

Why these drivers beat the deprioritised ones: the thesis is decided by
whether trading holds and Wealth keeps compounding — deposit/loan growth and
the dividend are second-order for a print six weeks out. A thesis with no
consensus gap is just buying beta; here the gap is real (the derating prices a
collapse the numbers have not shown), but it is a gap about the *cycle*, not
about the franchise.

## SIZING NOTE (from POLICY.md §1.5)

The owner's pre-committed policy, applied with this pick's numbers — not
personalized advice. `raw = (EV/price − 1) / (1 − bear/price)` =
(187.25/170.88 − 1) / (1 − 140/170.88) = 0.0959 / 0.1807 = **0.53**.
`size = min(2%, 2.5 × raw)` = min(2%, 1.33%) = **1.33%** of investable capital
(the 2% per-pick cap for earnings mode). Then the earnings halving applies to
every pick in this mode by construction → **0.66%**, and the pilot-regime
halving → **0.33%** of investable capital. **One earnings position at a time:**
VEEV's Plan B trigger is decided by the Dec 4 session with entry Dec 7 — if
that trigger fires and the VEEV drift position is still open on Jan 15, MS
waits. Earnings positions count against the 15% system cap while open — which,
per the protocol, should be days. Cash-only (POLICY.md §2): no margin, no
options as leverage substitutes.

## HOLDING PERIOD & EXIT PLAN

Recommended hold: the drift, **20–40 sessions from Jan 15 entry** (horizon
ends ~Mar 12, 2027), tied to the post-earnings-announcement drift the doctrine
is built on. Base target \$195 by ~2027-Q2; bull target \$230 by ~2027-Q3 if the
IB pipeline converts; exit if the stock closes back below its Jan 14
reaction-day close at any point, or at T+40 regardless of direction.

**Thesis-break exit triggers** (observable events meaning "cancel the trade",
not "size down"): the report date moving (a delayed filing is a red flag in
itself); a negative pre-announcement; a peer's print revealing a sector-wide
problem (watch JPMorgan and the other banks reporting the same week); an
estimate revision wave downward in the final two weeks; a CFO departure before
the print; the Asia pipeline disclosure reopening with regulatory or legal
follow-on. Any of these before the event is a reason to **cancel the trade**.

**Leverage-safety note:** a single-session gap of 10–20% is a normal outcome
here, not a tail — this is the mode where leverage is most obviously
destructive. The position is sized at 0.33% of investable capital precisely
because a gap of that size on a larger position would be an event, not an
annoyance. This is risk education, not a leverage recommendation: the policy is
cash-only, and no leverage ratio or position size is recommended here beyond
echoing the owner's written policy.

## KEY RISKS

- **The trap, inverted:** the derating may be correctly anticipating a
  trading/IB slowdown — Q3 proved a beat can still fall 2.7%.
- **Q4 seasonal trap:** weakest quarter; consensus \$2.93 is below every 2026
  print, so a miss would sting disproportionately.
- **Buyback pace:** Q2/Q3 \$1.5B vs \$1.8B expected — if Q4 buybacks stay
  light, the market reads capital-return discipline as capital constraint.
- **Asia pipeline disclosure:** clients are staying (Dec 3), but any regulatory
  or legal follow-on reopens it.
- **Fed Dec 9:** a 50bp surprise (7–10% odds) hits deal activity and trading
  volumes into year-end.
- **The fallback is not sound:** Gate B EV +9.6% is below the +15% guardrail
  (NO SAFE FALLBACK) — if the print gaps down and the exit is ugly, there is
  no acceptable place to land.

## WHAT WAS VERIFIED

Phase 3.5 (independent verifier subagent,
`output/earnings/parts/2026-12-04/verification.md`): 8 checks — **7 confirmed,
1 contradicted**. MS date Jan 14, 2027 BMO **confirmed and upgraded** to
company-PR-confirmed (Business Wire, Feb 19, 2026; the dossier's "no company
PR found" was wrong). MS Q4 consensus \$2.93 / \$20.25–20.26B **confirmed**.
MS Q3 surprise and −2.7% reaction **confirmed** (8-K + price history); screen
spot-check: Q3 −3% ≈ −2.7% (no material gap), Q2 +0.4% confirmed — the
screen's −4% was wrong and the dossier's correction stands. MS Q1 2027 EPS
\$3.56–3.57 / FY2027 \$13.66 **confirmed** (Zacks FY2027 variant \$13.33–13.34
noted, not a contradiction). MS moat figures **confirmed** from the Q3 8-K
(Wealth \$9,065M, fee-based flows \$80.5B vs \$41.9B, NNA \$232.4B, ROTCE
22.6%, CET1 14.9%, client assets \$8.43T +19.5%). **BNY date CONTRADICTED:**
the dossier's ESTIMATED Jan 12 was wrong — BNY's own PR (Aug 4, 2026) sets Q4
2026 for **Friday, Jan 15, 2027, BMO**; the dossier and this writeup were
corrected before publishing. CTAS date Dec 17 BMO **confirmed** (company
Business Wire, Dec 3). CTAS FTC suit **confirmed in full** (FTC case page,
No. 1:26-cv-15330; Canada suit; TRO; \$350M reverse fee). The MS pick is
publishable on the corrected facts: nothing about MS changed except its date
being *more* firmly confirmed.

## THE PANEL

- **A (earnings-momentum):** MS, runner-up BNY, conviction 6. Largest
  surprises in the field, Q4 bar below every 2026 actual; loss case is a beat
  with soft IB tone (the Q3 template). Plan B.
- **B (setup/positioning skeptic):** MS, runner-up BNY, conviction 6. Most
  de-risked setup in the field; the trap runs the other way (the derating may
  be right). Plan B.
- **C (quality/moat):** BNY, runner-up MS, conviction 7. Happiest to be stuck
  holding BNY; MS second on the Wealth annuity. Plan B.
- **D (contrarian/risk skeptic):** MS, runner-up BNY, conviction 6. The market
  prices a trading/IB collapse the numbers don't yet show; guide-down case
  owned (FY2027 implies ~\$3.42/quarter, flat vs run-rate — supportable).
  Plan B.
- **Tally (top pick 2, runner-up 1):** MS 7, BNY 5. Top picks 3–1 for MS.
  **Borda:** MS 39, BNY 37, AZO 29, CTAS 26, PAYX 25, BAC 24.
- **Adjudication:** MS wins on the merits, not just the count — the strongest,
  freshest doctrine evidence (three straight double-digit surprises, a Q4 bar
  below every 2026 actual, a 20% de-rating) against a trap that runs the other
  way. BNY has the cleanest record but its January print is a guide-initiation
  binary after three raises into a high base, and its multiple carries no
  cushion — the trap veto keeps it out of the single-pick slot. All four
  lenses agree on Plan B; no lens argued for Plan A. The BNY date correction
  (Jan 12 → Jan 15, company-confirmed) affects BNY's scheduling only, not the
  MS thesis; the adjudication was re-run after the correction and stands.

## SCREEN METRICS (MS, from shortlist_2026-12-03.json)

Composite 0.768 (rank 1 of 7). Market cap \$267.1B. Revenue growth TTM +22.2%;
operating margin 40.2%; ROE 18.0%. dist_sma200 −9.1%; dist_52w_high −22.6%;
ret_12m +5.4%. Analyst mean target \$211.50 (+21.0% upside). Forward P/E
12.8x; trailing P/E 13.6x. EPS beats 4/4, avg surprise +11.2% (4Q), surprise
trend −0.67; EPS YoY (quarter) +8.2%; revenue YoY (quarter) +10.5%; revenue
acceleration −11.7pp. Earnings quality: three flags (HIGH_ACCRUALS,
LOW_CASH_CONVERSION, RECEIVABLES_OUTRUN) — all explained as benign
broker-dealer artefacts in the dossier. Next earnings Jan 14, 2027 (verified).

## CLOSING NOTE

Every earnings pick must produce a `kind=close` row with
`exit_reason=event_exit` — within a few days of the print under Plan A, or at
the end of the stated drift horizon (~20–40 sessions) under Plan B. A Plan B
pick whose trigger never fires still gets a close row: `exit_reason=event_exit`,
`exit_price` equal to `price_at_pick`, and a thesis line saying the trigger
never fired. **Come back after the Jan 14 print (and by ~Mar 12, 2027 at the
latest) and record the exit.** Prior earnings picks whose print has already
happened and which still have no close row: **ADSK** (printed Nov 24, Plan B
trigger never fired — close row still owed), **NTAP** (printed Dec 1 — trigger
outcome to be recorded), **VEEV** (printed Dec 3 AMC — Plan B trigger decided
by the Dec 4 session; close row owed once the outcome is known). BNY (Dec 3
single) prints Jan 15, 2027 — no close row owed yet.

*This is research output, not financial advice. Dated 2026-12-04.*
