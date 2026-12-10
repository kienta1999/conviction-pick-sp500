> Run by: Muse Spark (Muse Spark 1.3) — full panel

# Phase 3.5 verification — stock-pick-earnings full panel, RUN_DATE 2026-12-10

Verifier: independent web checks run Dec 10, 2026 (all times UTC unless noted).
Sources checked: the consolidated dossier
`output/earnings/research_dossier_2026-12-10.md` (Batch 1 section) and ballots
`ballot_A1.md`, `ballot_B1.md`, `ballot_C1.md`, `ballot_D1.md`.

Tentative outcome under verification — Borda (10 pts for 1st, descending):
GS 38, BLK 35, BNY 30; single picks A=GS, B=GS, C=BLK, D=GS; winner GS,
top 3 GS / BLK / BNY.

## Borda arithmetic — CHECKED
Recomputed from the four ranked ballots on a 10–1 scale:
- GS: A 1st (10) + B 1st (10) + C 3rd (8) + D 1st (10) = **38** ✓
- BLK: A 2nd (9) + B 2nd (9) + C 1st (10) + D 4th (7) = **35** ✓
- BNY: A 4th (7) + B 3rd (8) + C 2nd (9) + D 5th (6) = **30** ✓
Single picks match the ballots: A=GS, B=GS, C=BLK, D=GS. No arithmetic error.

## Verdict summary
- **No CONTRADICTED headline claim.** Nothing in the dossier's headline evidence
  failed verification outright.
- **One UNVERIFIED date that is a blocker for trading on it: BLK.** The Jan 14 vs
  Jan 21 split is unresolved, has widened (a third date, Jan 13, has appeared),
  and the balance of aggregator evidence has shifted toward Jan 21 since the
  dossier was written. The BLK date **must NOT be traded on**.
- **One material screen-data discrepancy (GS reactions):** the screen's
  reaction_last4 for GS flips the sign of the Q1 2026 print (+2% screen vs
  −1.9% researched close-to-close). The researched figures are preferred; the
  screen's GS beat-up rate (0.75) overstates the researched print-day record
  (2 of 4 positive). This does not overturn the GS pick (which rests on beat
  likelihood + washout pricing, both confirmed), but the screen series should
  be corrected or its convention documented.
- **One softening note (GS bar):** the dossier's headline Q4 consensus
  ($15.53 EPS) is the Zacks figure and is accurate as Zacks, but the
  street-wide average is ~$15.85 EPS / ~$17.72B revenue — the bar is a touch
  higher than the dossier's headline number alone suggests. The dossier did
  disclose the $15.65–$15.85 cluster, so this is a note, not a contradiction.

---

# GS — Goldman Sachs (tentative winner)

## GS-1. Report date + BMO/AMC — CONFIRMED
- **Claim:** Tue Jan 19, 2027, BMO; results ~7:30 a.m. ET, call 9:30 a.m. ET.
- **Check:** Goldman Sachs's own press release, "Goldman Sachs Updated Conference
  Call Number for 4Q25 and 2026 Earnings Results," Dec 18, 2025, read in full
  on goldmansachs.com: "Fourth quarter 2026 – Tuesday, January 19, 2027",
  "financial results will be announced at approximately 7:30 am (ET)",
  "conference call ... at 9:30 am (ET)". The May 27, 2026 release ("Conference
  Call Dates to Announce 2027 Earnings Results") lists the same date.
- **Verdict: CONFIRMED.** Company-primary source. BMO confirmed. Aggregator
  noise (Zacks showing Jan 21, Finviz Jan 13) is overridden by the company
  release, as the dossier says.

## GS-2. Q4 2026 consensus EPS + revenue — CONFIRMED (Zacks), with a note
- **Claim:** ~$15.53 EPS / ~$17.23B revenue (Zacks, Dec 3).
- **Check:** Zacks detailed earnings estimates page, updated Dec 7, 2026:
  current-quarter consensus **$15.53 EPS, $17.23B revenue** — identical to the
  dossier. Zacks article Dec 4, 2026: "$15.53 per share ... revenue to be
  $17.23 billion ... year-over-year growth of 10.85%".
- **Note — the street-wide bar is higher:** the 19-analyst average is
  **$15.85 EPS / $17.72B revenue** (tenetinvesting, as of Dec 8, 2026;
  Finviz 20 analysts $15.85 / $17.72B; arincen $15.85 / $17.72B). The
  dossier disclosed this cluster ($15.65–$15.85), so the claim as written
  (a Zacks figure) is accurate — but the headline $15.53 understates the
  broader consensus by ~$0.32 EPS / ~$0.5B revenue. The "flat bar" claim
  holds on Zacks (Zacks: consensus moved 0.03% lower in the past month);
  the broader average ticked up slightly ($15.59 → $15.85 per tenetinvesting).
- **Verdict: CONFIRMED** as a Zacks figure; flag the wider-consensus gap.

## GS-3. Last-quarter surprise + stock reaction (two most recent) — CONFIRMED, screen discrepancy flagged
- **Q3 2026 (Oct 13, 2026) — CONFIRMED.** EPS $17.01 vs ~$12.90 consensus
  (+32%), revenue $18.68B vs ~$16.8B. Stock **closed −0.2%** ($891.91, −0.23%):
  pomegra ("slipped 0.2% to about $892 ... despite a Q3 earnings beat"),
  ainvest ("opened 3.2% higher ... closed 0.2% lower"), heygotrade/Yahoo
  ("GS $891.91, −0.23%"). Dossier's −0.2% close-to-close is correct.
- **Q2 2026 (Jul 14, 2026) — CONFIRMED.** EPS $20.98 vs ~$14.47 (+45%),
  revenue $20.34B (record). Stock **closed +9%** at $1,139.33, an all-time
  high (The Times: "shares closed up $94.48, or 9 per cent, at $1,139.33";
  tikr/moneymorning/r40 corroborate ~+9% to ~$1,140).
- **Screen discrepancy — MATERIAL for Q1.** Screen reaction_last4 for GS is
  −1/+9/+2/+5 (most recent first) vs researched close-to-close
  −0.2/+9.0/−1.9/+4.6. Q2 ✓, Q4 ~✓ (+5 vs +4.6), Q3 small gap (−1 vs −0.2),
  but **Q1 2026 flips sign: screen +2% vs researched −1.9%**
  (Motley Fool, Apr 13, 2026: "fell as much as 4.7% intraday, closed −1.9%").
  The screen evidently uses a different window (likely a 2-day window: the
  Q3 screen figure +... the dossier already notes the Q3 screen figure matches
  a 2-day move). Consequence: the screen's GS beat-up rate of 0.75 overstates
  the researched print-day record — on close-to-close, only 2 of the last 4
  prints closed up. **Prefer the researched figures.** The dossier's own
  reaction table (−0.2/+9.0/−1.9/+4.6) is the correct one.
- **Verdict: CONFIRMED** for the two most recent prints as researched;
  screen's Q1 entry is wrong on a close-to-close basis.

## GS-4. Next-quarter / FY2027 consensus (the guide bar) — CONFIRMED
- **Claim:** Q1 2027 EPS ~$19.55 (Zacks) / $19.11 (StockAlarm);
  FY2027 EPS ~$74.61 (19-analyst avg, Dec 8) / $73.87 (Zacks).
- **Check:** Zacks detailed estimates (Dec 7, 2026): next-quarter (3/2027)
  **$19.55 EPS, $19.03B revenue**; next-year (12/2027) **$73.87 EPS,
  $74.13B revenue**. Tenetinvesting/kaplio (as of Dec 8, 2026): FY2027
  consensus **$74.61** (19 analysts, low $71.19–high $79.03), revenue
  $74.3B (+1.1%). StockAlarm: FY2027 EPS avg $74.66, Q1 2027 $19.11.
  All four dossier figures reproduce exactly.
- **Verdict: CONFIRMED.**

## GS-5. Moat — #1 M&A / equities-trading franchise — CONFIRMED
- **Claim:** #1 M&A adviser (20+ years); leading equities-trading franchise.
- **Check (primary source):** GS's own Q2 2026 earnings results presentation
  (goldmansachs.com): "#1 in announced and completed M&A, equity &
  equity-related offerings and leveraged lending". Q1 2026 presentation
  repeats "#1 in announced and completed M&A and equity & equity-related
  offerings". CFO Coleman Dec 8, 2026 (Reuters): GS advised on >$1.8T of
  announced deals in 2026.
- **Equities trading:** GS led the five largest US banks with **>$19B in
  equities revenue in the first nine months of 2026, +57% YoY**, ahead of
  Morgan Stanley (~$17B) and JPMorgan (~$15B) (CNBC analysis via Daily
  Upside, Oct 22, 2026). Bloomberg (Oct 9, 2026): GS expected to lead Q3
  stock-trading revenue at $5.1B, ahead of Morgan Stanley $4.9B and JPMorgan
  $4.5B. Q2 2026 equities revenue $7.42B was a record for any US bank.
- **Verdict: CONFIRMED.**

## GS — bottom line
All five headline claims confirmed. The date is company-confirmed, the Zacks
bar is current, the two most recent reactions are exactly as researched, the
forward bar reproduces to the cent, and the #1 M&A / equities-leadership moat
is confirmed from GS's own presentations and CNBC/Bloomberg revenue data.
The only corrections: (a) the street-wide Q4 bar is ~$15.85, not $15.53;
(b) the screen's GS reaction series is wrong on Q1 2026 (sign flip) — use the
dossier's researched series. Neither overturns the GS pick.

---

# BLK — BlackRock (top 3)

## BLK-1. Report date — UNVERIFIED (split unresolved, now wider) — BLOCKER for trading on the date
- **Claim in dossier:** ESTIMATED, genuine split — screen/Yahoo Jan 14, 2027
  vs Zacks/MarketBeat/AlphaQuery Jan 21, 2027, no company confirmation either
  way; dossier leans Jan 14 on the historical pattern (Q4 reported Jan 15 in
  both 2025 and 2026).
- **Check — BlackRock's own IR first:** BlackRock IR Events & Presentations
  page (ir.blackrock.com) was opened Dec 10: it is JavaScript-driven and its
  text fetch lists **no Q4 2026 earnings event at all**. A targeted search for
  a BlackRock press release announcing the Q4 2026 date ("BlackRock to report
  fourth quarter 2026 earnings") returns **only aggregators** — no company
  announcement. Capital Markets Elite Group (Dec 1, 2026): "expected
  mid-January 2027; not yet listed here as confirmed ... check BlackRock's
  investor relations page for the confirmed date."
- **The split now has THREE dates:**
  - **Jan 14, 2027 (Thu, BMO):** Yahoo/Finviz, Public.com, Finzer, The Right
    Trader, nextearningsdate (projected 1/14 6:00 AM).
  - **Jan 21, 2027 (Thu):** Zacks ("expected January 21, 2027"), TradingView,
    TipRanks ("estimated for Jan 21, 2027 (not yet confirmed)"), arincen,
    AlphaQuery, ChartRow, MarketBeat ("estimated for Thursday, January 21,
    2027"), InsideArbitrage. This camp is now the larger one by count.
  - **Jan 13, 2027 (Wed):** sync2cal; Finnhub's earnings table also lists
    Q4 FY2026 BLK expected 2027-01-13 (EPS $15.671, revenue $8.061B).
- **Zacks internal contradiction noted:** Zacks's own earnings page says both
  "This is an estimated date" (Jan 21) and, in boilerplate text, "BlackRock has
  announced they will report their next quarter earnings on January 21, 2027"
  and "after the close of the market on January 21" — the "announced" wording
  is Zacks boilerplate, not evidence of a company announcement, and the
  "after the close" timing contradicts BLK's BMO history (and the Jan 21
  camp's own BMO labelling). Do not treat it as confirmation.
- **Verdict: UNVERIFIED.** No company confirmation exists as of Dec 10, 2026.
  The dossier's lean toward Jan 14 is now the minority view among aggregators;
  the Jan 21 camp has grown since the dossier, and a Jan 13 date has appeared.
  **The BLK date must NOT be traded on.** Any hold-through decision for BLK
  must wait for BlackRock's own announcement (expected pattern: a press release
  ~2 weeks before the print, as with the Q1 2026 announcement). This is the
  weakest date leg in the batch, as the dossier already states — and it has
  not improved.

## BLK-2. Q4 2026 consensus EPS + revenue — CONFIRMED (and the GS-identical EPS is real)
- **Claim:** ~$15.53 EPS / ~$7.97B revenue (Zacks); dossier notes the EPS
  figure looks identical to GS's and asks whether it is real or a dossier error.
- **Check:** Zacks BLK detailed estimates, updated Nov 30, 2026: current
  quarter **$15.53 EPS (7 estimates, range $14.87–$16.05), $7.97B revenue**;
  current year $57.89, next year $65.68. Zacks earnings page: "we expect the
  company to report earnings of $15.53 per share, reflecting a year-over-year
  increase of 18.01%". Corroborated: TradingView $15.52 / $7.98B, TipRanks
  $15.52, Finviz $15.52 / $7.98B, arincen $15.53 / $7.98B, MarketBeat Jan 21.
- **The identical EPS is REAL, not a dossier error:** Zacks carries $15.53 for
  both GS and BLK Q4 2026 — a coincidence, independently confirmed on both
  companies' Zacks pages. (Finnhub's separate consensus is higher for BLK at
  $15.671 / $8.061B, a different vendor's average — noted, not adopted.)
- **Verdict: CONFIRMED.**

## BLK-3. Last-quarter surprise + reaction (two most recent) — CONFIRMED, screen gap flagged
- **Q3 2026 (Oct 14, 2026) — CONFIRMED.** Adjusted EPS $15.93 vs ~$14.30
  (+11%; Zacks consensus $13.97–$14.32 depending on vintage), revenue $7.75B
  vs ~$7.42B (+4.5%). Stock **closed +0.7%** on the print day (ChartRow:
  Oct 14, 2026, est $14.01, actual $15.93, move +0.7%; arincen next-day move
  +0.7%), then +4.4% the following session. Dossier's +0.7% is correct.
- **Q2 2026 (Jul 15, 2026) — CONFIRMED.** EPS $13.91 vs ~$12.67 (+10%),
  revenue $7.08B vs ~$6.73B; stock **closed +6.6%** (ChartRow: +6.6%;
  dossier's +6.6%/+6.3% range brackets it).
- **Screen gap:** screen reaction_last4 for BLK is +4/+7/+3/+6 vs researched
  +0.7/+6.6/+3.0/+5.9. The Q3 entry (+4% screen vs +0.7% researched
  close-to-close) is a material gap; the dossier already explains the screen
  figure matches the 2-day move (+4.4% next session). Prefer the researched
  close-to-close figures. Q2/Q1/Q4 entries are consistent.
- **Verdict: CONFIRMED** for the two most recent prints as researched.

## BLK-4. Next-quarter / FY2027 consensus — CONFIRMED
- **Claim:** Q1 2027 EPS ~$14.93–$15.35, revenue ~$7.69–7.73B;
  FY2027 EPS ~$64.77 (Portevo) / $65.48 (Zacks), revenue ~$32.7–32.8B.
- **Check:** Zacks BLK detailed estimates (Nov 30, 2026): next quarter
  (3/2027) **$15.35 EPS, $7.69B revenue**; next year (12/2027) **$65.68 EPS,
  $32.76B revenue** (earlier Zacks vintage: $65.48 / $32.71B). The Right
  Trader: Mar 2027 $15.35, Dec 2027 $65.68 (9 analysts). Finviz: Q1 '27
  estimate $15.00. MarketBeat: "earnings expected to grow 13.46% next year,
  from $57.89 to $65.68 per share."
- **Verdict: CONFIRMED.** The ~$65 FY2027 figure is right; the current Zacks
  vintage is $65.68, marginally above the dossier's $65.48.

## BLK-5. Moat — AUM $15.49T, Q3 inflows $205B — CONFIRMED (primary source)
- **Claim:** record AUM $15.49T; Q3 net inflows $205B ($175B long-term);
  adjusted operating margin 47.8%.
- **Check:** BlackRock's own Q3 2026 earnings release (Oct 14, 2026, PDF via
  q4cdn): **AUM $15,488,263M ($15.49T), +15% YoY; total net flows $205,466M
  ($205B); long-term net flows $175B; operating income $3,330M, operating
  margin 47.8% (vs 44.6%)**; "$869 billion of net inflows over the last
  twelve months". Corroborated by Morningstar/MarketWatch (Oct 14, 2026):
  "assets under management reached nearly $15.5 trillion ... reported $205
  billion in net inflows ... adjusted EPS $15.93 ... revenue rose 19% to
  $7.75 billion."
- **Verdict: CONFIRMED** from the company's own release.

## BLK — bottom line
Four of five claims confirmed, including the moat figures from BLK's own
release and the (real, coincidental) $15.53 consensus. The date is the sole
failure — and it is the claim that matters most for a hold-through trade:
**UNVERIFIED, three dates in play (Jan 13 / Jan 14 / Jan 21), no company
confirmation, aggregator weight now favouring Jan 21.** Do not trade BLK on
any of these dates. The dossier's Plan B for BLK stands, and the date
uncertainty is, if anything, worse than the dossier described.

---

# BNY — Bank of New York Mellon (top 3)

## BNY-1. Report date + BMO/AMC — CONFIRMED
- **Claim:** Fri Jan 15, 2027, BMO; results ~6:30 a.m. ET, call 11:00 a.m. ET
  (company PR Aug 4, 2026).
- **Check:** BNY press release "BNY Announces Conference Calls to Review
  Earnings in 2027," Aug 4, 2026 (PRNewswire, read via search result):
  "Fourth Quarter 2026 – Friday, January 15 ... financial results are
  scheduled to be released at approximately 6:30 a.m. Eastern time ...
  conference call ... at 11:00 a.m. Eastern time ... documents on
  bny.com/investorrelations." Aggregators agree (Finviz, arincen, MarketChameleon
  all Jan 15, BMO). Zacks shows Jan 12 as its own estimate — aggregator noise,
  overridden by the company PR.
- **Verdict: CONFIRMED.** Company-primary source. BMO confirmed.

## BNY-2. Q4 2026 consensus EPS + revenue — CONFIRMED
- **Claim:** ~$2.37 EPS / ~$5.75B revenue (Zacks); other aggregators $2.34–2.35.
- **Check:** Zacks BNY detailed estimates, updated Dec 7, 2026: current
  quarter **$2.37 EPS (7 estimates, range $2.27–$2.45), $5.75B revenue**.
  Corroborated: Finviz $2.34 / $5.72B, arincen $2.37 / $5.72B, TickerNerd
  $2.35 (13 analysts, range $2.27–$2.45), stockertim $2.34 / $5.72B.
- **Verdict: CONFIRMED.**

## BNY-3. Last-quarter surprise + reaction (two most recent) — CONFIRMED
- **Q3 2026 (Oct 15, 2026) — CONFIRMED.** EPS $2.34 GAAP / $2.37 adj. vs
  ~$2.26–2.27 (+4–5%), revenue $5.68B vs ~$5.55B (+2%). Stock **closed
  +3.2%** (Barchart: "On Oct. 15, BNY stock rose 3.2%"; Perplexity 1-day
  move +3.23%; frontierpicks: "shares rose 3.2% ... closing at $141.47
  against $137.04"). Dossier's +3.2% is correct. BNY's own Q3 release
  confirms the print: revenue $5,676M (+12% YoY), diluted EPS $2.34 (+24%),
  adjusted EPS $2.37, pretax margin 39%, ROTCE 29.0%.
- **Q2 2026 (Jul 15, 2026) — CONFIRMED.** EPS $2.45 GAAP / $2.46 ex-notables
  vs ~$2.20–2.23 (+10–12%), record revenue $5.70B vs ~$5.40B. Stock **closed
  +5.1%** at $162.35 (Aardvark: "ripped +5.1% ... largest single-session
  reaction"; Weiss: "rose 5.08% to $162.35 from $154.50"; FN2: "+5.1%").
- Screen reaction_last4 +3/+5/+2/+2 is consistent with the researched
  +3.2/+5.1/+0.2–2.2/~flat–+2.
- **Verdict: CONFIRMED.**

## BNY-4. Next-quarter consensus / the guide bar — CONFIRMED
- **Claim:** Q1 2027 EPS ~$2.45–$2.47, revenue ~$5.72B; FY2027 EPS
  ~$10.41–$10.44, revenue ~$23.7B; guide raised three straight quarters, to
  mid-12–13% revenue growth at Q3.
- **Check:** Zacks BNY detailed estimates (Dec 7, 2026): next quarter
  (3/2027) **$2.47 EPS, $5.72B revenue**; next year (12/2027) **$10.42 EPS,
  $23.67B revenue**. TickerNerd (Dec 3, 2026): Q1 2027 $2.45, FY2027 $10.44,
  FY2027 revenue $23.7B (+5.2%). Shoofa/meqiri: FY2027 $10.41, revenue
  $23.76B (+5.6%). All dossier figures reproduce.
- **Guide history:** Q3 raise CONFIRMED — Motley Fool Q3 2026 call transcript:
  "2026 Revenue Growth Guidance — Middle of a 12% to 13% range ... upward
  revision"; frontierpicks: "raised its 2026 outlook to revenue growth near
  the middle of 12–13% and nearly 500 basis points of operating leverage."
  Q2 raise CONFIRMED — Aardvark Q2 recap: revenue guide to +10–11% (from
  ~+6%), NII to +12–13%, operating leverage to ~400bps. Three straight raises
  (Q1 → Q2 → Q3) confirmed.
- **Verdict: CONFIRMED.**

## BNY-5. Moat — largest custodian bank — CONFIRMED
- **Claim:** BNY is the largest custodian bank; $63.4T AUC/A.
- **Check:** BNY's own custody page (bny.com): "As the world's largest global
  custodian and a designated Global Systemically Important Bank (G-SIB) ...
  $63.4T assets under custody and/or administration ... As of September 30,
  2026." Motley Fool (Sep 6, 2026): "BNY Mellon is the largest custody bank
  in the world ... $62.6 trillion in assets under custody." Peer scale
  corroborates the ranking: State Street ~$45T, JPMorgan >$30T, Citi ~$25T
  (bestfinancesites 2026 comparison); an ECB study ranked BNY Mellon €33T
  ahead of State Street €30.6T. BNY's own Q3 release: AUC/A $63.4T (+10% YoY).
- **Verdict: CONFIRMED** (company's own claim + independent press + peer scale).

## BNY — bottom line
All five headline claims confirmed from primary or reputable sources. The date
is company-confirmed, consensus reproduces exactly, both recent reactions are
exactly as researched, the forward bar and the three-raise guide history check
out, and the largest-custodian moat is confirmed by BNY itself and by peer scale.

---

# Cross-cutting findings for the orchestrator

1. **DATE CORRECTION — BLK (prominent, as instructed).** The BLK date is
   UNVERIFIED and must not be traded on. Three dates are now in play
   (Jan 13 / Jan 14 / Jan 21), no BlackRock company confirmation exists as of
   Dec 10, 2026, and the aggregator weight has shifted toward Jan 21 since
   the dossier was written (Zacks, TradingView, TipRanks, MarketBeat,
   ChartRow, arincen, AlphaQuery, InsideArbitrage all Jan 21; the Jan 14 camp
   is Yahoo/Finviz-derived). The dossier's lean to Jan 14 is now the minority
   view. Correct the dossier to state the split is unresolved with Jan 21 the
   plurality aggregator view, and re-run adjudication with BLK's date leg
   marked UNVERIFIED — its Plan B already reflects this, but the pick must not
   be presented as tradeable on Jan 14.
2. **SCREEN DATA CORRECTION — GS reactions.** The screen's reaction_last4 for
   GS (−1/+9/+2/+5) disagrees with researched close-to-close figures
   (−0.2/+9.0/−1.9/+4.6), most materially on Q1 2026 (+2% screen vs −1.9%
   researched — a sign flip). The screen's GS beat-up rate (0.75) overstates
   the researched print-day record (2 of 4 up). BLK's screen Q3 entry (+4%)
   similarly reflects a 2-day move, not the +0.7% print-day close. Prefer the
   dossier's researched reaction series; the screen convention should be
   documented or corrected before it feeds another panel.
3. **GS BAR NOTE.** The dossier's headline Q4 bar ($15.53 EPS) is the Zacks
   figure and is accurate, but the street-wide average is ~$15.85 EPS /
   ~$17.72B revenue. The dossier disclosed the cluster; no correction needed,
   but the "flat bar" framing should cite the wider average alongside Zacks.
4. **BLK $15.53 EPS — resolved, not an error.** The identical Zacks EPS for
   GS and BLK ($15.53) is a real coincidence, confirmed on both companies'
   Zacks pages. No dossier correction needed.
5. **No headline claim was CONTRADICTED.** No blocker to publishing the GS
   pick on headline-evidence grounds. The only blocker is the BLK date
   (item 1), which affects BLK's ranking/presentation, not the GS winner.

# Outcome assessment
- **Winner GS:** headline evidence fully verified; pick stands.
- **Top 3 GS / BLK / BNY:** stands as ranked, subject to the BLK date caveat
  in item 1 — BLK's #2 slot rests on beat quality and moat (both confirmed),
  not on a tradeable date, and its Plan B already prices the date risk.
- **Borda arithmetic:** verified (GS 38, BLK 35, BNY 30 on a 10–1 scale).

# Sources consulted (Dec 10, 2026)
- GS date: Goldman Sachs press release, Dec 18, 2025 (goldmansachs.com,
  read in full); May 27, 2026 release.
- GS consensus/forward: Zacks detailed earnings estimates (updated Dec 7,
  2026); tenetinvesting (Dec 8, 2026); kaplio; Finviz; arincen; StockAlarm.
- GS reactions: The Times (Jul 14, 2026 close +9% at $1,139.33); pomegra,
  ainvest, heygotrade/Yahoo (Oct 13, 2026 close −0.2% at $891.91);
  Motley Fool (Apr 13, 2026 close −1.9%).
- GS moat: GS Q1/Q2 2026 earnings results presentations (goldmansachs.com);
  CNBC analysis via Daily Upside (Oct 22, 2026); Bloomberg (Oct 9, 2026).
- BLK date: BlackRock IR Events & Presentations page (ir.blackrock.com,
  opened Dec 10 — no Q4 2026 event listed); Zacks, TradingView, TipRanks,
  MarketBeat, ChartRow, arincen, AlphaQuery, Public.com, Finviz, Finzer,
  The Right Trader, sync2cal, Finnhub; Capital Markets Elite Group (Dec 1, 2026).
- BLK consensus/forward: Zacks detailed estimates (Nov 30, 2026); The Right
  Trader; MarketBeat; Finviz.
- BLK reactions: ChartRow earnings history (Oct 14 +0.7%, Jul 15 +6.6%,
  Apr 14 +3.0%, Jan 15 +5.9%); arincen.
- BLK moat: BlackRock Q3 2026 earnings release (Oct 14, 2026, q4cdn PDF);
  Morningstar/MarketWatch (Oct 14, 2026).
- BNY date: BNY press release, Aug 4, 2026 (PRNewswire).
- BNY consensus/forward: Zacks detailed estimates (Dec 7, 2026); TickerNerd
  (Dec 3, 2026); Finviz; arincen; shoofa; meqiri.
- BNY reactions: Barchart, Perplexity, frontierpicks (Q3 +3.2%); Aardvark,
  Weiss Ratings, FN2 (Q2 +5.1%); BNY Q3 2026 earnings release (Oct 15, 2026).
- BNY guide: Motley Fool Q3 2026 call transcript; Aardvark Q2 2026 recap;
  frontierpicks.
- BNY moat: BNY custody page (bny.com); Motley Fool (Sep 6, 2026);
  bestfinancesites 2026 custody comparison; ECB custody study (via edgechat).
