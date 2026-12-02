> Run by: Muse Spark 1.3 — full panel

# Stock-Pick-Momentum — Phase 2 Research, Batch 1 of 4 — RUN_DATE 2026-12-02

**Scope:** ANET, LLY, MSFT, GE. Screen metrics are Dec 1, 2026 closes from `output/momentum/shortlist_2026-12-02.json` (re-stated in each section header). Research date: Dec 2, 2026. Primary sources preferred; where a figure could not be verified it is marked "not found". Note on search-result dating: several web sources returned in this research carry 2027-dated earnings material (e.g. Microsoft Q2 FY2026 results dated Jan 2026 in the source text, Futurum Q3 FY2026 dated May 2026) — those are treated as background only; the dated figures used below are from the Oct–Nov 2026 earnings releases, which are the latest reported quarters as of Dec 2, 2026.

---

## ANET — Arista Networks

**Screen:** price $195.71, composite 0.881, rev growth TTM +34.4%, op margin 43.8%, ROE 33.5%, 12m return +49.8%, analyst upside +27.0%, forward PE 32.4.

### What moved it on/around Dec 1 (the ~12% gap vs stale cache $174.73)
- ANET closed **$195.71 on Dec 1, 2026, +7.46% on the day** (XLK +2.33%; beta ~1.31 explains only ~41% of the move). It was +16.1% over the prior week and +19.2% since Nov 2. (Clearank, Dec 1, 2026; Stockrow)
- No new earnings on Dec 1. The move was a catch-up/re-rating on the **Nov 3 Q3 print** plus a sector rebound: management spoke Dec 1 at the 30th Annual UBS Global Technology and AI Conference defending the growth plan and citing demand strength / wider customer reach / larger TAM (Investing.com, Dec 1, 2026, via Clearank). Zacks upgraded ANET to **Rank #1 (Strong Buy) Nov 27**, on FY2026 consensus EPS rising 7.3% over 3 months to $4.36. The stock had also fallen 11.6% on Nov 20 and 2.7% on Nov 25 in the AI-infrastructure selloff, so part of Dec 1 was recovery — it remained 9.7% below its 52-week high ($217.41; highest close $216.74 on Oct 9, 2026).
- In short: the cache price was stale through a violent November round-trip; Dec 1 was not a single news event but delayed recognition of the Nov 3 blowout quarter + UBS appearance + Zacks upgrade + tech rebound.

### 1. Shortage thesis
Yes — AI datacenter networking is the binding constraint once GPUs are bought. Dell'Oro (Nov 25, 2026): **AI back-end Ethernet switch sales more than doubled in 3Q 2026**, with scale-up deployments entering volume production. Arista's own constraint earlier in 2026 was supply, not demand: management flagged optical-component and switch-chip supply pacing as the limiter on AI fabric shipments (Q1 2026 commentary); by Q3 it had secured capacity instead — **$11.4bn in purchase commitments** and inventory built to **$3.2bn** (Q3 2026 earnings). Hyperscalers are spending ~$600bn+ on capex in 2026, ~75% AI-tied; Dell'Oro projects **$80bn in Ethernet switch sales over 5 years from AI back-end networking alone**. The shortage is in high-bandwidth Ethernet (800G now, 1.6T shipping from Q4 2026) and optics, not in generic switching.

### 2. Backlog / order book
- **Deferred revenue $6.8bn at end-Q3 2026** (was $6.2bn at end-Q1) — cash already contracted/collected, not yet recognised; ~6 months of revenue at current run-rate. CFO Chantelle Breithaupt warned new AI use cases carry customer-specific testing/acceptance clauses, so recognition timing can be lumpy/bursty (Finimize, Nov 2026, on Q3 call).
- **Purchase commitments $11.4bn** at end-Q3 (secured chip/memory/optics capacity) — the supply-side mirror of the backlog.
- AI fabrics revenue target: **~$7bn in 2027, double 2026**; 2027 total revenue guided **~$18.5bn (+38–40%)**; 2026 revenue guided **$13.3bn** (raised for the 4th time in 2026, from ~$12.6bn in August).

### 3. Category position
**Not #1 in AI back-end Ethernet by revenue in 3Q 2026** — Dell'Oro (Nov 25, 2026): Celestica and NVIDIA shared the top spot, **Arista 3rd** (gained +2pp share despite deferred revenue holding back recognised sales), Cisco 4th with the strongest share gains. In the broader data-center Ethernet switch market (IDC, Q4 2025): Cisco ~27.6%, Arista ~19%, NVIDIA ~15.2% (up from <4% two years earlier). In US cloud AI back-end switching, BofA (Aug 27, 2026) had Arista, NVIDIA and Cisco essentially tied at ~13% each. Arista is the **#1 pure-play / independent Ethernet systems vendor and the EOS software leader**, but the AI back-end slice is a three-way fight, not a monopoly. It has **>100 Etherlink customers** and expects >10 GW of deployments across 10 accelerator types by end-2027. Cognitive campus growing ~60% in 2027, towards ~$2bn.

### 4. Irreplaceability / disintermediation risk — score 6/10
- **Moat:** EOS — a single extensible OS across campus to AI fabric, plus CloudVision automation/telemetry; deep qualification inside Meta/Microsoft-scale fabrics; switching at line rate with lossless behaviour is genuinely hard. Open-standards Ethernet is winning vs proprietary InfiniBand (InfiniBand fell from ~80% of AI back-end in late 2023 to <⅓ by 2025; Ethernet now >⅔ — Ultra Ethernet Consortium 1.0, June 2025). A 4th hyperscale customer moved from InfiniBand to Ethernet at production scale (Q2 call).
- **Threats — real and concrete:** (a) **Arista does not design its own switch silicon** — every box runs Broadcom merchant silicon (Tomahawk/Jericho); Broadcom is the landlord on margin and supply. (b) **NVIDIA is now the largest data-center Ethernet vendor** (21.5% share, $2.1bn in Q1 2026, +193% YoY, IDC) — but it sells Spectrum-X as part of a bundled "AI factory" (GPU + switch + DPU + optics), not as a standalone switch rip-and-replace; the risk is that networking stops being a standalone purchase decision. (c) Hyperscalers can and do multi-source / build white-box (Celestica #1 in Q3 AI back-end is the tell — contract manufacturers shipping direct). (d) Customer concentration: **Microsoft and Meta each >10% of revenue**; management sees 1–2 more hyperscalers reaching that level. No single customer can in-source EOS overnight, but the silicon layer and the bundle layer can both route around Arista. Score 6: strong software/qualification moat, weak silicon ownership.

### 5. Recent catalysts (last ~3 months)
- **Q3 2026 (Nov 3): revenue $3.66bn, +58.5% YoY** (fastest since IPO), non-GAAP EPS $1.20 vs $1.08 consensus; GAAP op margin 44.9%, non-GAAP op margin 49%. Beat and raise; 2026 guidance → $13.3bn; 2027 guide $18.5bn issued.
- Etherlink R4 / 7060XE7 1.6T switch unveiled; open rack-scale architecture with AMD, Arm, Broadcom, d-Matrix, Meta, Microsoft, Qualcomm.
- Zacks #1 Strong Buy (Nov 27); UBS conference defence of growth plan (Dec 1).

### 6. Risks
Customer concentration (MSFT + META >10% each, ~42% from top 2 per one analysis); Broadcom silicon dependence; NVIDIA bundling + Celestica white-box encroachment in AI back-end; deferred-revenue lumpiness (acceptance clauses); $11.4bn purchase commitments + $3.2bn inventory = balance-sheet risk if hyperscaler capex pauses; valuation — trailing P/E ~52x, P/S ~20.8x vs sector median 7.6x; 60% annualised volatility; AI-capex cyclicality (Nov 20: −11.6% in one day on AI-selloff fears).

### 7. Shortage score: 8/10
**Verdict:** The purest AI-networking shortage play in the batch — demand is real, supply was the constraint, and the $6.8bn deferred pile plus $7bn 2027 AI-fabric target give it the steepest near-term ramp; but it is a systems integrator on Broadcom silicon facing NVIDIA bundling, not an irreplaceable monopolist.

---

## LLY — Eli Lilly

**Screen:** price $1,376.94, composite 0.801, rev growth +36.0%, op margin 51.3%, ROE 86.0%, 12m return +28.8%, analyst upside +7.4%, forward PE 27.0.

### 1. Shortage thesis
**The shortage is over; the demand surge is not.** FDA removed tirzepatide (Mounjaro/Zepbound) from the shortage list Oct 2, 2024 (reaffirmed Dec 19, 2024); semaglutide resolved Feb 21, 2025. As of Oct 2026 there is **no national shortage** of either — but pharmacy-level gaps persist on high doses (12.5/15 mg pens, intermittent 1–4 week regional gaps) because the bottleneck moved from drug substance to **autoinjector device / sterile fill-finish capacity**. The structural driver is demand: US branded GLP-1 prescriptions hit **2.88m/week in Sep 2026, +37.9% YoY**; total addressable market forecasts run to $114bn (Goldman, by 2030) to $180–200bn (base case). Lilly's answer is brute-force capacity: **>$50bn US capex commitments since 2020, >$21bn in Indiana alone since 2020**, including +$4.5bn at Lebanon, IN announced May 6, 2026. The Lebanon API site (opens 2027) is billed as the largest API site in US history; it will make tirzepatide plus Foundayo and retatrutide. So the thesis has rotated from "can't make enough" to "demand keeps outrunning even a $50bn build-out, and Lilly is the one building it".

### 2. Backlog / order book
Pharma has no backlog in the industrial sense — **not applicable / not found** as a disclosed order book. The closest proxies: Q3 2026 volume **+53% YoY** (revenue +39% to $24.4bn) — i.e. demand is still being fulfilled as fast as it is made — and the capacity pipeline above (Lebanon API 2027, Medicine Foundry 2027, three further US sites operational by 2031). No disclosed months-of-cover figure.

### 3. Category position
**Yes — #1, and pulling away.** US incretin share (prescriptions): **Lilly 60.9–62.8% vs Novo Nordisk 37.2–38.8%** (Q2 2026 / Sep 18, 2026 weekly data: Mounjaro 32.3% + Zepbound 28.5% + Foundayo 1.9% = 62.8%). Global share ~55% vs Novo ~45%. Zepbound Q2 2026 $4.93bn (+46%); injectable Wegovy flat / US −22%. The oral race is the one place Lilly trails: Novo's Wegovy pill (approved Dec 22, 2025, launched Jan 2026) has ~90% of US oral obesity scripts and >5m prescriptions in 7 months; Lilly's Foundayo (orforglipron, FDA-approved Apr 1, 2026) had ~47,500 scripts vs ~183,000 for the Wegovy pill in the cited IQVIA/Citi snapshot — but the gap is narrowing, and Foundayo needs no food/water restrictions (small-molecule, not peptide).

### 4. Irreplaceability / disintermediation risk — score 8/10
- **Moat:** tirzepatide is a dual GIP/GLP-1 with best-in-class efficacy (SURMOUNT-5: 20.2% weight loss); composition-of-matter + manufacturing process patents; the manufacturing itself is the moat — peptide/API production at this scale, sterile fill-finish and the KwikPen device chain took Lilly from ~1m pen-equivalents/month (mid-2023) to ~4.2m/month (Q4 2025) and still requires $50bn of plants. No customer can in-source a drug; the "customers" are patients/payers, not hyperscalers.
- **Threats:** the duopoly is real (Novo, plus CagriSema FDA decision Q4 2026, Amgen MariTide, Chinese incretins); **retatrutide** (triple agonist, −28.3% at 80 weeks, BLA filing Q1 2027) is Lilly's own next step, so cannibalisation is managed in-house; oral small molecules are far easier to manufacture at scale than peptides, which lowers the manufacturing barrier over time; compounding is now legally shut (FDA shortage resolved, appeals court sided with FDA in 2026) — a tailwind, not a threat.
- Score 8: nobody can replicate tirzepatide's efficacy + scale quickly, and the patient base is not a concentrated buyer that can vertically integrate — but Novo is a genuine #2 with a head start in orals.

### 5. Recent catalysts (last ~3 months)
- **Q3 2026 (Oct 29): revenue $24.4bn, +39% YoY** (volume +53%, price −15%); Mounjaro **$10.72bn (+65%)**, Zepbound **$5.35bn (+49%)**; non-GAAP EPS $7.48 vs ~$5.38–5.68 consensus (+39% beat); **2026 revenue guidance raised by $5.5bn at the midpoint to $91–92bn** (from $85–87bn); non-GAAP performance margin outlook raised to 52–52.5%. Note: ~$900m of Q3 revenue was one-off-ish ($410m Jardiance milestones — no further milestones remain — plus favourable rebate/discount adjustments).
- FDA approvals in Q3: Mounjaro for CV-risk reduction in T2D; Onswik (weekly basal insulin); Inluriyo + Verzenio; expanded Jaypirca. Foundayo global launches; expanded US Medicare coverage for obesity care (Medicare Bridge, from Jul 1, 2026; $50/month copay cap).
- Retatrutide: positive topline in 3 Phase 3 trials (Q2 call, Aug 5); BLA submission expected Q1 2027. Q2 2026: +$4.5bn Indiana manufacturing commitment; first genetic-medicine facility opened in Lebanon; first commercial batch at Limerick, Ireland.

### 6. Risks
**Price is the story now, not volume:** realised prices fell 15% in Q3 (Zepbound-led; US −7%), and Q2 volume +60% came with a 13% price decline — payer pushback / formulary exclusions (CVS Caremark excluded Zepbound from Jul 2025) and Medicare price pressure are structural. Foundayo's launch missed ($184m vs $231m expected in Q3). Concentration: incretins ~65–67% of 2026E sales — a single-class bet. Novo's oral lead + CagriSema decision in Q4 2026. IPR&D charges ($4.57/share in Q3) keep denting reported EPS optics. Valuation at ~$1,377 with only +7.4% analyst upside leaves little room for a price-war disappointment.

### 7. Shortage score: 6/10
**Verdict:** The demand surge is the largest and most durable in the batch, and Lilly is the clear #1 — but the literal shortage is resolved, the constraint is now price/access rather than supply, and the explosive-return case rests on volume outrunning price erosion, not on scarcity pricing.

---

## MSFT — Microsoft

**Screen:** price $475.46, composite 0.684, rev growth +14.3%, op margin 47.1%, ROE 34.2%, 12m return −2.6%, analyst upside +34.1%, forward PE 19.6.

### 1. Shortage thesis
Yes — but it is a **capacity shortage Microsoft itself suffers from, not one it sells into**. Management's message has been consistent through FY2026: **"customer demand continues to exceed available capacity"** for Azure (Q1 FY27 call, Oct 28, 2026; repeated on the Q4 FY26 call in July, with CFO Amy Hood expecting to remain capacity-constrained at least through calendar 2026). In practice that means delayed GPU VM availability, limited regional Azure AI availability, slow quota approvals. The constraint is GPUs/power/datacenters: capex incl. finance leases was **$45.2bn in Q1 FY27 alone (+30% YoY; $39.4bn cash capex, +103%)**, guided **>$50bn in Q2 FY27 and ~$170bn for calendar 2026** (~$190bn originally projected before a lease-accounting change). Microsoft added ~1 GW of capacity in Q3 FY26 and cut GPU dock-to-live times ~20%. AI business run-rate **>$37bn (+123% YoY)**. So the shortage is real and quantified — but it rations Microsoft's own revenue rather than letting it raise prices freely, and cloud gross margin fell (72% → 67% over the year to Jan 2026) as AI infrastructure dilutes margin.

### 2. Backlog / order book
- **Commercial remaining performance obligation (RPO): $677bn at Sep 30, 2026, +73% YoY** (vs $678bn at Jun 30, 2026 — essentially flat sequentially). Weighted-average duration **~2.3 years**; ~30% recognised in the next 12 months (that near-term slice +37% YoY); the >12-month portion +112%.
- **Quality caveat — essential:** RPO ex-OpenAI grew only **+25%** (vs +73% headline); **~45% of RPO was a single entity, OpenAI**, at Dec 2025 (after OpenAI contracted an additional $250bn of Azure services on its Oct 2025 recapitalisation); OpenAI-related commercial revenue was **$10.0bn in Q1 FY27 alone (~11% of total revenue**, up from ~7% in FY26). All sequential RPO growth in Q4 FY26 came from non-frontier customers, and ~90% of FY26 Microsoft Cloud revenue was non-frontier — so the base is broadening, but the headline backlog is heavily one-customer.
- Datacenter leases signed but not yet commenced: **$364.6bn**, commencing FY27–FY34.

### 3. Category position
**#2 in cloud, #1 in enterprise software/AI attach.** Synergy Research Group, Q3 2026 (published Oct 29, 2026): global cloud infrastructure — **AWS 26%, Microsoft 19%, Google Cloud 16%** (market $168bn in the quarter, +55% YoY). Azure is #2 and **losing share slightly** (20% → 19% YoY) because Google Cloud grew +103% in the quarter (16%, up from 13%) while AWS grew +39%. Azure revenue $33.2bn in Q1 FY27 (+48%, $133bn run-rate) vs AWS $46bn in the quarter. In the Microsoft 365 / productivity stack and in enterprise AI distribution (Copilot >30m paid seats at end-FY26; >50,000 customers on consumption Copilot billing, 8x growth), Microsoft is #1 — but in raw cloud it is a clear #2, and the fastest-growing competitor is Google, not AWS.

### 4. Irreplaceability / disintermediation risk — score 7/10
- **Moat:** the enterprise stack is the moat — Windows/Office/Active Directory/Teams distribution, Azure OpenAI exclusivity-era relationships, GitHub, and the sheer capital intensity of building datacenters at $45bn/quarter. No customer can in-source a global cloud; the threat runs the other way (customers multi-clouding). Microsoft's own silicon (Maia 200, Cobalt deployed in nearly half of regions) reduces NVIDIA dependence.
- **Threats:** (a) **OpenAI concentration is the disintermediation risk in reverse** — if OpenAI's growth falters or the relationship sours, ~45% of the $677bn RPO and 11% of quarterly revenue is exposed; OpenAI is also a multi-cloud buyer (Anthropic's S-1 shows the pattern: $114.5bn Google, $110bn Amazon, $44.9bn Microsoft minimum commitments — labs buy from everyone). (b) Google Cloud growing at 2x Azure's rate on TPU/AI workloads; model labs are not locked to Azure. (c) The capex itself: $170bn/year of spend with free cash flow falling ($18.6bn in Q1 FY27, −27%) — the "AI ROI gap" narrative already cost the stock ~10% / $357bn in a day after the Jan 2026 print when Azure decelerated 40% → 39%.
- Score 7: irreplaceable as an enterprise platform, replaceable as a compute vendor — the moat is distribution and scale, not a single un-replicable technology.

### 5. Recent catalysts (last ~3 months)
- **Q1 FY27 (Oct 28, 2026): revenue $92.3bn, +19% YoY** (beat $90.7bn consensus); adjusted EPS $4.89 (+18%, beat $4.73); **Azure +48% to $33.2bn** (acceleration from +43% in Q4 FY26), guided **+49–50% constant currency in Q2 FY27**; Microsoft Cloud $63.9bn (+30%); operating income $45.9bn (+21%); new reporting segments (Agents & Infrastructure $76.8bn, +25%). Shares jumped on the print.
- Copilot: consumption-based billing customers +75%+; GitHub agentic-AI credit consumption more than doubled after pricing-model change.
- Capex guide raised in scale (>$50bn next quarter, accelerating into early calendar 2027).

### 6. Risks
OpenAI concentration (~45% of RPO, 11% of revenue); Google Cloud share gains (+103% growth, 13% → 16% share in a year); capex at $170bn/yr crushing FCF and inviting an "AI ROI" de-rating (already happened once, Jan 2026); Azure growth is capacity-gated so beats depend on build-out execution, including third-party GPU deliveries that slipped in Q1; commercial bookings fell 12% in Q1 FY27 even as RPO rose — a leading-indicator wrinkle; the stock's −2.6% 12m return with +34% analyst upside says the market is already sceptical of the spend, not unaware of the growth.

### 7. Shortage score: 7/10
**Verdict:** A genuine, management-confirmed capacity shortage with a $677bn backlog — but the shortage rations Microsoft's own sales, the backlog is ~45% one customer, and the explosive case is really "Azure re-accelerates while $170bn of capex earns its keep", which is a show-me story, not a scarcity-rent story.

---

## GE — GE Aerospace

**Screen:** price $337.01, composite 0.582, rev growth +16.1%, op margin 19.7%, ROE 50.2%, 12m return +13.5%, analyst upside +12.3%, forward PE 36.2.

### 1. Shortage thesis
Yes — **the clearest physical shortage in the batch**. The narrowbody engine market is sold out for years: Airbus's A320neo order book is **essentially sold out through 2032**; Boeing's 737 MAX production is stabilising at 36–38/month; airframer order books are "full through the end of the decade" (GE Q3 call). The acute driver is Pratt & Whitney's GTF powder-metal defect: ~**650 A320neo-family aircraft grounded at peak in mid-2026** awaiting maintenance, shop-visit turnarounds stretched from a 60-day target to **300–360 days** for MRO capacity/parts reasons, and lessors now find it more lucrative to lease bare engines than whole airframes (Astute Analytica, late 2026). CFM (GE/Safran) is the beneficiary: LEAP deliveries were a record **1,802 in 2025 (+28%)**, targeting a further ~15% increase in 2026. On the aftermarket side, the installed base is ageing into shop visits — 70% of the GE90 fleet still due its second shop visit; CFM56 retirements now expected at only 1.5–2% in 2026 (vs 3–4% expected at year-start), keeping old engines flying and serviced. This is a multi-year MRO super-cycle, not a one-quarter spike.

### 2. Backlog / order book
- **Total RPO $180.4bn at Sep 30, 2026** (10-Q: equipment $10.2bn + services $170.2bn), **+10% / +$15.9bn YTD** from $164.5bn at Dec 31, 2025, driven by commercial actions and increases to existing long-term service agreements. The commercial services backlog alone is **>$170bn** (Q3 call). (Note: some secondary sources quote ~$190bn — that was the year-end 2025 figure; the 10-Q RPO of $180.4bn at Sep 30, 2026 is the authoritative latest.)
- **Q3 2026 orders $19.0bn, +49% YoY**; CES orders $15.3bn (+58%), equipment orders more than tripled; commercial services orders +23% (+30% YTD). **Defense backlog >$30bn, +$5bn YTD**, book-to-bill 1.5x YTD.
- Coverage: management entered Q4 with **>95% of expected spare-parts revenue in backlog and >100% of planned internal shop visits already in facilities**; 2027 commercial services growth guided low-double-digit.
- Farnborough (2026): commitments for **>1,800 engines**, incl. the largest LEAP agreement ever — **>1,000 LEAP-1A for IndiGo**; October: **Turkish Airlines >300 LEAP-1B + long-term service agreement for its entire >600-engine LEAP-1B fleet**; American Airlines locked LEAP-1A through 2032; United ordered 300 GEnx.

### 3. Category position
**Yes — #1, by a wide margin, in the engine class that matters.** Through CFM International (50/50 JV with Safran): LEAP-1B is the **exclusive** powerplant for every Boeing 737 MAX (no alternative exists); on the Airbus A320neo family LEAP-1A holds **~76% share vs Pratt & Whitney GTF ~24%**. GE is also #1 in widebody (GE90/GEnx) and a top defence propulsion supplier (F-16/F-15/F/A-18, Apache/Black Hawk). The only credible #2, Pratt & Whitney, is currently the source of the shortage rather than a competitive threat — its GTF crisis is handing CFM share. Rolls-Royce is widebody-only and not a narrowbody competitor.

### 4. Irreplaceability / disintermediation risk — score 9/10
- **Moat — the strongest in the batch:** (a) **Certification lock-in:** an engine is certified to a specific airframe; you cannot swap a LEAP for a GTF without re-certifying the aircraft — a multi-year, multi-billion-dollar process no airline will fund. (b) **Only two firms on earth** make modern narrowbody engines at scale (CFM and Pratt & Whitney); building a new one takes a decade and tens of billions. (c) **Installed-base annuity:** services are ~70% of revenue; each engine sold locks in 20–30 years of high-margin spares/MRO under long-term service agreements. (d) **Materials/process tech:** single-crystal turbine blades, CMC components, and the casting supply chain — GE is buying its way deeper into it (agreement to acquire Consolidated Precision Products, ~$12bn, announced Q3 2026, to expand mission-critical castings capacity).
- **Threats:** customers (airlines/airframers) cannot in-source engines — the realistic risks are Boeing/Airbus production rates (MAX at 36–38/month caps LEAP-1B volume), China/COMAC C919 geopolitics, LEAP durability in hot/harsh environments (being addressed with HPT durability kits / Reverse Bleed System, 50% of LEAP-1A fleet fitted by end-2025), and the GTF eventually recovering. None is a bypass technology.
- Score 9: the closest thing to un-replicable in this batch — the only deduction is that volume is gated by airframer output, not by GE.

### 5. Recent catalysts (last ~3 months)
- **Q3 2026 (Oct 20): revenue $14.1bn GAAP (+16%), adjusted $13.3bn (+18%)** vs $12.87bn consensus; **adjusted EPS $2.25 (+36%)** vs $2.01 expected; operating profit $3.0bn (+30%), margin 22.5% (+220bp); FCF $2.0bn; **guidance raised across the board** — 2026 revenue growth 19–20%, operating profit $10.9–11.0bn (+$300m at midpoint), adjusted EPS **$8.00–8.10** (midpoint +$0.30, vs $7.92 consensus), FCF $9.1–9.4bn; 2027 commercial services low-double-digit growth guided. Sixth consecutive quarter of ≥20% CES growth.
- CPP acquisition (~$12bn, $7bn cash + debt) to secure castings capacity; $2.9bn 5-year US Navy F414 support contract; Turkish Airlines deal (Oct 2026).

### 6. Risks
Airframer-gated volume (Boeing MAX rate, Airbus 70–75/month target cut on P&W supply); supply-chain fragility in castings/forgings (the reason for the CPP deal — and its ~$12bn price tag / new debt); defence budget and China/C919 exposure; LEAP durability issues in harsh environments; valuation — forward PE 36.2x for a 16% grower is the richest multiple relative to growth in the batch, and the 12m return (+13.5%) already reflects much of the re-rating; services mix shift towards long-term service agreements can pressure near-term margins (noted on Q3 call). Cyclical air travel / fuel prices remain the background risk, though Q3 showed high fuel prices have not dented demand.

### 7. Shortage score: 9/10
**Verdict:** The most literal shortage in the batch — aircraft grounded for lack of engines and MRO slots, a $180bn backlog, 76% narrowbody share, and a certification moat no competitor or customer can route around; the constraint is airframer output and casting supply, not demand, which is exactly the shape of a durable scarcity rent.

---

## GE earnings-quality flag — RECEIVABLES_OUTRUN

**One-line verdict:** Benign / business-model-driven — not earnings running ahead of cash; YTD free-cash-flow conversion is 105%.

**Explanation:** The 10-Q for Q3 2026 (period ended Sep 30, 2026) attributes the working-capital drag directly: cash impact from working-capital changes was **−$1.8bn for the 9 months, of which current receivables were −$1.1bn, "driven by higher volume, partially offset by higher collections primarily in CES"** — i.e. receivables rose because revenue rose 23% YTD and orders rose 49%, with collections actually improving. The rest was contract assets/liabilities on long-term service agreements (revenue recognised ahead of billing milestones under percentage-of-completion-style accounting — standard for multi-decade engine service contracts). The proof is in the cash: **YTD FCF conversion 105%**, Q3 FCF $2.0bn, and management raised FCF guidance to $9.1–9.4bn. A receivables flag that coincides with 105% cash conversion and rising collections is a growth artefact, not channel-stuffing. Watch item only: if receivables keep outrunning revenue *after* order growth normalises, revisit.

---

## Batch summary table

| Ticker | Shortage score | Irreplaceability | Headline backlog | Verdict in one line |
|---|---|---|---|---|
| ANET | 8/10 | 6/10 | Deferred revenue $6.8bn; purchase commitments $11.4bn | Purest AI-networking shortage play; steepest ramp, weakest silicon ownership. |
| LLY | 6/10 | 8/10 | n/a (pharma; volume +53% in Q3) | Biggest durable demand surge, #1 by far — but the shortage is resolved; now a price-vs-volume fight. |
| MSFT | 7/10 | 7/10 | Commercial RPO $677bn (+73% YoY; ~45% OpenAI) | Real capacity shortage with a huge backlog — but it rations MSFT's own sales and the backlog is one-customer heavy. |
| GE | 9/10 | 9/10 | RPO $180.4bn (services $170.2bn); orders +49% in Q3 | Most literal shortage + strongest moat in the batch; the scarcity rent is real, the multiple is the risk. |

**Ranking by shortage score:** GE (9) > ANET (8) > MSFT (7) > LLY (6).
**Ranking by irreplaceability:** GE (9) > LLY (8) > MSFT (7) > ANET (6).

*Sources (all accessed Dec 2, 2026): Arista Q3 2026 earnings (Nov 3, 2026) via Nasdaq/Finimize/Fool; Dell'Oro Group AI back-end Ethernet report (Nov 25, 2026); Clearank ANET Dec 1, 2026; Lilly Q3 2026 press release/SEC 8-K (Oct 29, 2026); Lilly Lebanon $4.5bn release (May 6, 2026); BioNixus/GLP-1 Global Research market-share data (Oct 2026); Microsoft Q1 FY27 earnings (Oct 28, 2026) via Microsoft release/Fool/Six Sigma; Synergy Research Group Q3 2026 cloud share via CRN (Oct 29, 2026); GE Aerospace Q3 2026 earnings release + call transcript + 10-Q (Oct 20, 2026); Astute Analytica narrowbody engine market (late 2026).*
