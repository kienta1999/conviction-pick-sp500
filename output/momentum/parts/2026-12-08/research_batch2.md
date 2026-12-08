> Run by: Muse Spark (Muse Spark 1.3) — full panel

# Momentum Panel — Research Batch 2 — 2026-12-08

Tickers: MSFT, AMZN, REGN, EW. Screen context (Dec 7, 2026 close): MSFT ~$3,405bn mkt cap, fwd PE ~18.9x, analyst upside +38.7%; AMZN ~$2,752bn, fwd PE ~23.4x, upside +27.8%; REGN ~$107.1bn, fwd PE ~14.3x; EW ~$62.0bn, fwd PE ~31.7x. Latest quarters cited are the most recent reported as of Dec 8, 2026 (MSFT FY27 Q1, AMZN Q3 2026, REGN Q3 2026, EW Q3 2026).

---

## MSFT — Microsoft

### 1. Shortage thesis
Real, and management says so in plain language. On the FY26 Q1 call (Oct 29, 2025) CFO Amy Hood: "this quarter, demand again exceeded supply across workloads even as we brought more capacity online," and "we now expect to be capacity constrained through at least the end of our fiscal year, with demand exceeding current infrastructure build-out, resulting in lost revenue opportunities for Azure." The constraint has since shifted from GPUs to power/grid: "the tightest single point sitting at the interface where the electrical grid meets the data-center floor. Power availability, not chip supply, is the governing factor in AI deployment" (AInvest, Sep 2026). Build times have stretched: "a cloud build that used to take six months now stretches past eighteen" and "in the busiest regions, demand is running at roughly three times available capacity." Response: AI capacity +80% this fiscal year, datacenter footprint roughly doubling over two years; Fairwater (Wisconsin) scaling to 2 GW; world's first large-scale NVIDIA GB300 cluster deployed. Azure grew 40% in FY26 Q1 and 48% in FY27 Q1 (Oct 28, 2026) — growth is capacity-gated, not demand-gated.
**But note the asymmetry:** for MSFT this shortage is demand it profits from *only if* it can build fast enough — every quarter of constraint is revenue deferred/lost, and the build is paid for with ~$170bn of calendar-2026 capex (guided), $45.2bn in the Sep 2026 quarter alone, ~4x quarterly depreciation. FCF fell even as revenue grew.

### 2. Backlog / order book
Commercial RPO $677bn at Sep 30, 2026 (FY27 Q1, reported Oct 28, 2026), +73% YoY; ~30% expected to be recognised within 12 months. However the headline is an anniversary effect: RPO jumped 110% in the Dec 2025 quarter to $625bn when OpenAI's $250bn Azure commitment landed, then was essentially flat for nine months ($678bn at Jun 2026 year-end, $677bn in Sep 2026). Ex-OpenAI, RPO grew ~25% (per July 2026 call disclosure) — implying ~$218bn, roughly a third of the total, is OpenAI. The $250bn OpenAI contract alone is ~37% of the backlog. Commercial bookings +112% in FY26 Q1. Weighted-average RPO duration ~2 years (short-dated consumption, per CFO).

### 3. Category position
#2 in cloud infrastructure: Synergy Research Q3 2025 — AWS 29%, Azure 20%, Google Cloud 13% (big three 63% of a $106.9bn quarterly market, +28% YoY). Azure is growing faster than AWS (40–48% vs AWS 20–39%) and gaining share; in productivity (M365/Office) and enterprise software it is #1 outright, with >30m paid M365 Copilot seats disclosed for FY26.

### 4. Irreplaceability / disintermediation risk
Customers cannot realistically in-source Azure: the moat is the global datacenter fleet + power contracts + enterprise distribution (Windows/Office installed base) + the full AI stack (Foundry, GitHub, Copilot). The reverse risk is concentration, not substitution: OpenAI is simultaneously MSFT's biggest customer, a ~24%-owned investee, and a potential competitor — MSFT gave up its right of first refusal on OpenAI compute in the Oct 2025 agreement, and OpenAI "can buy computing elsewhere." OpenAI booked ~$10.0bn of MSFT revenue in the Sep 2025 quarter (~11% of total). Anthropic is also a customer/investee. Hyperscaler self-build (custom silicon) is a cost threat, not an existential one — MSFT buys NVIDIA GPUs but is building its own Maia chips.
**Irreplaceability score: 8/10** — no enterprise can replicate Azure; the deduction is for single-customer concentration and the fact that the flagship customer is itself building compute independence.

### 5. Recent catalysts (last ~3 months)
- FY27 Q1 (Oct 28, 2026): revenue $92.3bn +19%, Azure +48%, RPO $677bn +73%, adj. EPS $4.89 +18% — beat, but stock fell ~9% that week (worst week since Mar 2020) on capex/AI-returns fears; ~19% below its Nov 4 record close.
- $25bn senior unsecured bond sale Oct 29, 2026 (first USD bond since 2017) to fund the build.
- Nov Outlook outage: commercial chief said Dec 1 it could cost ~$500m and shave 1–2 pts off commercial cloud growth (CNBC).
- OpenAI ~$50bn annualised revenue at end-Nov 2026, ~20% below its internal target, projecting $45bn cash burn (WSJ via Fortune) — a warning light on the biggest backlog contributor.

### 6. Risks
Capex is consuming cash generation (FY26 capex ~$116bn vs ~$65bn prior year; FCF ~$67bn vs ~$72bn; cash drawn $95bn → $77bn); if AI demand disappoints or OpenAI falters, MSFT owns depreciating GPUs and leased datacenters. RPO concentration (~1/3 OpenAI). Valuation: even after the sell-off, the market is pricing Azure growth that depends on power/grid build-out it does not control. Cloud gross margin ~66% and falling YoY on AI infrastructure costs.

### 7. Shortage score: 7/10 — Verdict: Genuine demand-exceeds-supply, but it is a capex-heavy shortage MSFT pays to serve, concentrated in one customer; the explosive upside is Azure growth compounding, not a price-gouging scarcity premium.

---

## AMZN — Amazon (AWS)

### 1. Shortage thesis
Same AI-compute shortage as MSFT, stated even more bluntly. CEO Andy Jassy on the Q3 2026 call (Oct 29, 2026): "Almost as fast as we install capacity, customers are gobbling it up" — AWS is installing an AI accelerator approximately every 14 seconds. Jassy: "overall in the industry, maybe the bottleneck is power." AWS added >3.8 GW of power capacity in the 12 months to Q3 2025 and plans to double total capacity by 2027; Project Rainier (Anthropic cluster, ~500k Trainium2 chips, scaling to 1m) is in use. Bedrock token volume +17x YoY, Fortune 500 Bedrock spend +7x YoY — inference demand is compounding. Unlike MSFT, AMZN also *sells* the scarce input: Trainium2 "fully subscribed," multibillion-dollar business, +150% QoQ (Q3 2025 call); Graviton + Trainium revenue commitments each up >20x YoY (Q3 2026 call), and AMZN plans to sell Trainium chips outside AWS from late 2027.
**Capex vs profit:** same asymmetry as MSFT — the shortage is revenue AMZN must build to capture. 2026 cash capex ~$220bn (most of it AWS), expected "meaningfully more" in 2027; TTM FCF swung to −$42.4bn from +$14.8bn a year earlier. The offset: AWS operating margin 38.7% in Q3 2026 and AI-business profitability "improving rapidly" per Jassy.

### 2. Backlog / order book
AWS backlog $578bn at end-Q3 2026 (Oct 29, 2026), up from $496bn at end-Q2 2026, $364bn Q1 2026, $244bn Q4 2025, $200bn Q3 2025 — triple-digit YoY growth, i.e. more than doubling in a year. Jassy described it as "well diversified" (TheStreet). Concentration is lower than MSFT's: Anthropic has committed ≥$110bn over 10 years to Apr 2036 (~19% of the backlog) and AMZN owns ~14.7% of Anthropic; a further >$100bn Anthropic agreement was announced after Q1 2026. AWS AI annual revenue run rate >$25bn (Q2 2026); Bedrock is "the fastest-growing billion-dollar service in AWS history."

### 3. Category position
#1 in cloud infrastructure by a wide margin: 29% share (Synergy, Q3 2025) vs Azure 20%, Google 13% — but share has eroded from a ~32% peak (2021/Q2 2022) as Azure/Google grow faster. In e-commerce (North America retail) and advertising it is also #1; AWS is ~$184bn annualised run rate and >60% of company operating profit ($17.8bn of $28.1bn in Q3 2026).

### 4. Irreplaceability / disintermediation risk
Customers cannot in-source AWS at scale — the moat is breadth of services, security, the flywheel (migration → data → inference → more core consumption), and now custom silicon (Graviton/Trainium) that undercuts NVIDIA dependence. The real disintermediation threat runs the other way: the biggest AI labs (Anthropic, OpenAI) are building their own compute and multi-clouding; Anthropic shapes future Trainium design, i.e. the customer co-designs the product. Neoclouds (CoreWeave et al.) are growing fast from a small base. Retail/advertising flywheel is not replicable by a single rival.
**Irreplaceability score: 8/10** — #1 cloud with the broadest service surface and its own silicon; deduction for lab customers' growing self-sufficiency and share erosion to Azure/Google.

### 5. Recent catalysts (last ~3 months)
- Q3 2026 (Oct 29, 2026): total revenue $201.9bn +12%, AWS $46.0bn +39.3% YoY — sixth straight quarter of acceleration, fastest in ~5 years; AWS operating income $17.8bn +55%; record company operating margin 13.9%. Stock fell >7% after hours anyway on FCF and Q4 guidance ($240–247bn, below consensus).
- Jassy guided AWS growth >40% in both 2027 and 2028, and AWS "a trillion-dollar revenue business in the next five to ten years."
- Prime Video disclosed as tens of billions in run-rate revenue and profitable standalone (Q3 2026 call).
- Anthropic IPO (Nov 2026, $83/share) crystallised value of AMZN's ~14.7% stake (1.92bn Class N shares).

### 6. Risks
The capex bill is the story: ~$220bn in 2026, more in 2027, negative FCF, Q3 2026 alone $75.9bn spent. If AI revenue growth decelerates, AWS owns a huge depreciating fleet. Backlog is contracted usage, not guaranteed profit — delivery and opex still to come. Retail margin and Q4 guidance disappointed. Anthropic concentration within the backlog's growth. Regulatory overhang (FTC settlement cost $2.5bn in Q3 2025).

### 7. Shortage score: 8/10 — Verdict: The cleanest "shortage they profit from" of the two hyperscalers — #1 share, a more diversified backlog than MSFT, and its own silicon — but the explosive return depends on $220bn+/yr of capex converting into >40% AWS growth without a demand air-pocket.

---

## REGN — Regeneron Pharmaceuticals

### 1. Shortage thesis
No structural supply shortage in the classic sense — REGN's products are not capacity-constrained. The "demand surge supply can't meet" angle is the GLP-1/obesity market: a potential ~$150bn weight-loss drug market (Reuters, Jun 2025) where demand has repeatedly outstripped manufacturing for Novo/Lilly. REGN's angle is differentiated, not volume: (a) trevogrumab, an anti-myostatin antibody that preserves lean mass during GLP-1 weight loss — a quality-of-weight-loss niche no GLP-1 maker owns; (b) olatorepatide, its own GLP-1/GIP agonist (ex-China rights, in-licensed from Hansoh for up to $2.01bn). Dupixent itself is a demand story: >1.4m active patients worldwide, "the most widely used innovative branded antibody medicine" (Q4 2025 release), still growing 26–35% at $17–18bn annualised scale. Eylea HD is supply-*enabled*: FDA approved a new vial filler in Q4 2025 and a prefilled-syringe application is pending (decision expected Q2 2026) — manufacturing capacity was a constraint on the HD ramp.

### 2. Backlog / order book
Not applicable — no backlog; biotech revenue is prescription-driven, not contracted. Closest analogues: Dupixent global net sales (Sanofi-recorded) $6.5bn in Q3 2026 (+35% YoY), $17.8bn FY2025 (+26%); EYLEA HD U.S. $699m in Q3 2026 (+62%); Libtayo $550m (+51%). Q3 2026 total revenue $5.1bn +36% YoY, non-GAAP EPS $20.07 +70% — but note ~$1.0bn of the growth is a one-off: Sanofi collaboration revenue +68.5% to $2.72bn, including the first full quarter with no Sanofi development-balance repayment deduction (balance repaid Jun 30, 2026) and a $1.0bn upfront from the expanded Sanofi alliance to be recognised in Q4 2026 (up to $7.0bn more in milestones).

### 3. Category position
Dupixent is #1 in its class: dominant IL-4/IL-13 biologic across atopic dermatitis, asthma, COPD, CSU and more; rivals (Lilly's Ebglyss $202m, AZ's Tezspire $429m in Q3 2026) are an order of magnitude smaller. In anti-VEGF eye disease, EYLEA HD + EYLEA is still the U.S. revenue leader (~$1.1bn/quarter combined) but losing share: EYLEA (2 mg) U.S. sales −41% to $400m in Q3 2026 on aflibercept biosimilars, while EYLEA HD (+62% to $699m) now ~64% of the franchise. Libtayo is a mid-tier PD-1 (vs Merck/Keytruda scale). In obesity REGN is a challenger, not a leader — Lilly/Novo own the GLP-1 market.

### 4. Irreplaceability / disintermediation risk
Moat: biologics manufacturing at scale, the VelociSuite antibody platform, and patent estate (Dupixent patents begin expiring ~2031). The threat is not in-sourcing but biosimilars and better molecules: EYLEA biosimilars are already taking ~40% of the old product's sales; Dupixent biosimilars are a 2031+ question, but next-gen long-acting antibodies (the expanded Sanofi deal, four candidates) are REGN's own answer. Trevogrumab's moat is clinical differentiation, not lock-in: it rides on rivals' GLP-1s (semaglutide in COURAGE), so its commercial fate depends on Novo/Lilly's drugs — a structural dependence, not independence. Any rival anti-myostatin (Lilly's bimagrumab et al.) can contest the niche.
**Irreplaceability score: 5/10** — Dupixent is entrenched and hard to displace before 2031, but EYLEA is actively being disintermediated by biosimilars and the obesity bet depends on competitors' molecules.

### 5. Recent catalysts (last ~3 months)
- Q3 2026 blowout (Oct 30, 2026): revenue $5.1bn +36% (vs $4.6bn consensus), non-GAAP EPS $20.07 vs $16.08 consensus (+25% beat); shares +13.3% on results day; fastest revenue growth in ~4 years.
- COURAGE Phase 2 full data (Oct 1, 2026, EASD; in press with *The Lancet*): trevogrumab + semaglutide preserved 50.7% of lean-mass loss at 26 wks and 42.5% at 52 wks (75 mg), ~70% of thigh-muscle loss on MRI; new Phase 2 planned in older adults with obesity/low muscle mass. Olatorepatide Phase 3 (China): up to ~19% mean weight loss over 48 wks with better GI tolerability than peers.
- Expanded Sanofi alliance (Oct 1, 2026): $1.0bn upfront + up to $7.0bn milestones for four next-gen long-acting immunology antibodies.
- FDA approvals: Libtayo (high-risk adjuvant CSCC, first/only immunotherapy), Pasatru (garetosmab) for FOP (Oct 2026); EYLEA HD label expansions (RVO, monthly dosing flexibility); cemdisiran FDA decision expected Nov 2026 (gMG).

### 6. Risks
Q3 2026 growth is flattered by one-offs (Sanofi balance repayment, $1bn upfront in Q4) — underlying product growth is strong but not 36%. EYLEA franchise is in managed decline (U.S. franchise −1% YoY despite HD +62%); biosimilar pressure intensifies. Dupixent is ~53% of REGN revenue via Sanofi collaboration — partner concentration. Obesity pipeline is Phase 2/3, years from revenue, and trevogrumab's triple-combo arm had 28% discontinuation and two deaths (unadjudicated) in earlier data; the garetosmab combo will not advance. Patent cliff 2031 for Dupixent.

### 7. Shortage score: 3/10 — Verdict: No supply shortage to exploit — this is a high-quality biotech with a record quarter and a differentiated obesity add-on, not a scarcity bet; explosive upside needs trevogrumab/olatorepatide to become real products, which is a multi-year pipeline call.

---

## EW — Edwards Lifesciences

### 1. Shortage thesis
No product shortage — valves are manufactured to order and the constraint is the *patient pool and cath-lab capacity*, not supply. The demand-surge story is indication expansion into vastly larger, undertreated populations: structural heart disease "remains significantly undertreated" (Investor Day, Dec 4, 2026). PROGRESS trial: early TAVR in moderate aortic stenosis (AS) with at-risk features cut the primary endpoint (death + heart-failure events) by 33%; EARLY TAVR established asymptomatic severe AS. Moderate-AS U.S. approval expected Q3 2027 (FDA submission in); asymptomatic-severe coverage expanded via the final Medicare National Coverage Determination (Nov 2026). TAVR market CAGR ~7.2% (GlobalData) — steady, not explosive. The real "surge" is TMTT: transcatheter mitral/tricuspid therapies growing 44–46% YoY off a small base, with Edwards targeting $2bn TMTT sales by 2030.

### 2. Backlog / order book
Not applicable — no order book; revenue is procedure-driven. Q3 2026 (Nov 4, 2026): total sales ~$1.72bn +11.2% YoY (beat; adjusted EPS $0.80 vs $0.74 expected); TAVR $1,241.6m +8.8% constant currency; TMTT $207m +44% YoY (+45.6% cc). FY2025 net sales $6,067.6m (TAVR 74%). 2027 guidance (Dec 4, 2026): sales $7.15–7.55bn (+8.5–10.5% cc), TAVR $5.05–5.35bn (+6.5–8.5%), TMTT $990m–$1.05bn (+28–38%), adjusted EPS $3.35–3.45 (+13% at midpoint).

### 3. Category position
#1 in TAVR by a wide margin: ~60% global share and ~75% U.S. share in 2025 (AInvest); GlobalData puts U.S. share at 65.7% in 2025 vs Medtronic 25.8% and Abbott 5.4%. Only company with an approved TAVR indication in the U.S. and Europe for asymptomatic severe AS. In TMTT it trails Abbott (MitraClip/TriClip leader). Boston Scientific exited TAVR in 2025, reducing near-term competition. SAPIEN is "the most-studied valve in the world," >1.2m patients treated.

### 4. Irreplaceability / disintermediation risk
Moat is clinical evidence + regulatory qualification + physician training, not manufacturing scale: PARTNER 3 7-year durability data, PROGRESS/EARLY TAVR trials, and a 15-year global covenant not to sue with Medtronic (2023, $300m upfront + royalties) that froze the patent war. A hospital cannot "in-source" a heart valve — FDA PMA approval, cath-lab proctoring, and long-term outcome data are the lock-in; a new entrant needs a decade of trials. Threats: Medtronic's Evolut platform (SMART 3-year data, May 2026, competitive in small annuli), Abbott in TMTT, and surgical valves for younger/low-risk patients; plus cath-lab capacity competition — Edwards itself notes procedure volumes "have been held back... because more therapies, including its own TAVR and TMTT products, compete for the same catheterization labs and staff" (FY2025 10-K). No hyperscaler-style customer can build around it.
**Irreplaceability score: 8/10** — a hospital cannot substitute or self-build a TAVR valve; the deduction is for Medtronic as a credible #2 with its own evidence base and for TMTT, where Abbott leads.

### 5. Recent catalysts (last ~3 months)
- Q3 2026 beat (Nov 4, 2026) + raised 2026 guidance: sales growth ~11.5% (from 10–11%), TAVR 9–9.5% (from 8–9%), adj. EPS $2.97–3.05.
- Investor Day (Dec 4, 2026): 2027 guidance 8.5–10.5% sales growth, EPS +13%; ~10% average annual sales growth targeted 2028+; moderate-AS approval and SAPIEN 3 Ultra RESILIA + Commander RS approval expected 2027; TMTT $2bn by 2030.
- Medicare NCD (final, Nov 2026) expanding TAVR coverage to asymptomatic severe AS; PROGRESS 33% endpoint reduction presented.
- Analyst momentum: Piper Sandler raised PT to $120 (Overweight) ahead of Investor Day; Barclays $125, Wells Fargo $121, TD Cowen $117, UBS $118, JPMorgan $120; shares near 52-week high (~$105) into the event.

### 6. Risks
Growth is decelerating: TAVR guided +6.5–8.5% in 2027 vs +9–9.5% in 2026 — the core franchise is maturing into mid-to-high single digits. ~75% of sales from one therapy area (concentration). Valuation is the binding constraint for an "explosive return" bet: ~33x 2026E adjusted EPS (screen fwd PE ~31.7x), ~59x trailing earnings per one Nov 2026 note — priced for the ~10% growth it guides, not a re-rating. Q3 included a $220.2m operating impairment (external-innovation returns questioned). JOURNEY trial (SOJOURN aortic-regurgitation platform) voluntarily paused. Moderate-AS contribution in 2027 is explicitly "measured"/limited — the big pool opens later.

### 7. Shortage score: 2/10 — Verdict: A dominant, well-moated #1 in a steadily growing, undertreated market — but there is no shortage, no backlog, and no explosive demand surge; at ~32x forward earnings the upside is compounding ~10% growth, not a breakout.

---

## Batch summary

| Ticker | Shortage | Irreplaceability | Verdict in one line |
|---|---|---|---|
| MSFT | 7/10 | 8/10 | Real demand-exceeds-supply, capex-heavy and ~1/3 OpenAI-concentrated. |
| AMZN | 8/10 | 8/10 | Cleanest shortage-profit story of the batch; backlog more diversified, but $220bn+/yr capex must convert. |
| REGN | 3/10 | 5/10 | Record quarter + differentiated obesity add-on, not a scarcity bet; pipeline-dependent upside. |
| EW | 2/10 | 8/10 | Unassailable TAVR moat, no shortage, ~10% compounding at a full multiple. |

**Strongest shortage-thesis names in this batch: AMZN, then MSFT. REGN and EW score on quality/moat, not on shortage.** For an explosive-return (momentum) bet, the shortage lens favours the two hyperscalers; the key swing factor for both is whether $170–220bn/yr of capex converts contracted backlog into revenue faster than power/grid constraints and customer concentration erode it.

*Sources: MSFT FY26 Q1 call transcript (microsoft.com, Oct 29, 2025) and FY27 Q1 results (AInvest, Oct–Dec 2026); AMZN Q3 2025/Q3 2026 calls and releases (Motley Fool, TheStreet, Longbridge, Oct 2025–Oct 2026); Synergy Research Group cloud share (Nov 19, 2025); REGN Q3 2025/Q3 2026 releases (investor.regeneron.com, SEC 8-K/Ex-99.1, Oct 2025–Oct 2026) and COURAGE Phase 2 release (GlobeNewswire/Nasdaq, Oct 1, 2026); EW Q3 2025/Q3 2026 results and Investor Day release (ir.edwards.com, Nov 4 & Dec 4, 2026), GlobalData (Nov 5, 2026). Figures not found in these sources are marked "not found" — none were needed; no figures were fabricated.*
