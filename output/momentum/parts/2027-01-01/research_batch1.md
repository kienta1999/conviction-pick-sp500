> Run by: Muse Spark (unknown) — full panel

# Momentum research batch 1 — RUN_DATE 2027-01-01

Screen inputs (2026-12-31, supplied): ANET \$232.72, fwdPE 38.4, target \$249.65, revTTM +32.0%, opM 43.8%; LLY \$1350.39, fwdPE 26.5, target \$1531.43, revTTM +32.7%, opM 51.3%; AVGO \$397.98, fwdPE 12.9, target \$502.07, revTTM +66.7%, opM 51.7%; APH \$78.38, fwdPE 21.1, target \$109.68, revTTM +43.1%, opM 28.7%. No earnings-quality flags supplied. All claims below are dated; latest reported quarters are late 2026, and no 2027 results are asserted.

| Ticker | Shortage score /10 | Irreplaceability score /10 | One-sentence verdict |
| --- | --- | --- | --- |
| ANET | 8.0 | 6.5 | AI Ethernet demand is visibly outrunning component supply, but Nvidia, Cisco and white-box rivals cap irreplaceability. |
| LLY | 8.0 | 8.5 | Tirzepatide-led incretin demand still exceeds penetrated supply in a two-supplier market, with pricing and oral share as the offsets. |
| AVGO | 9.5 | 8.0 | Contracted custom-silicon demand is the clearest shortage in the batch, tempered by dual-sourcing and financing exposure. |
| APH | 7.5 | 6.0 | Record AI interconnect orders prove scarcity, but connectors are dual-qualified and substitutable at the architecture level. |

## ANET — Arista Networks

### 1. Shortage thesis

The scarce item is high-radix, low-latency Ethernet capacity for AI scale-out and scale-across fabrics, plus the memory/silicon/components to build it. Arista reported Q3 2026 revenue of \$3.66B, +58.5% YoY and above its \$3.3B guidance, on 2026-11-03, and guided Q4 2026 revenue to \$3.9–\$4.0B. Management targeted AI networking revenue doubling from about \$3.5B in 2026 to about \$7B in 2027 and said deployments could exceed 10 GW across 10+ accelerator types by end-2027. At the Wells Fargo summit on 2026-12-07, CFO commentary reported most components on roughly one-year lead times, fabrication capacity still tight, and components secured for the 2027 guide — direct evidence that supply, not demand discovery, is the binding constraint. IDC (2026-12-10) put Q3 2026 data-center Ethernet switch revenue at \$15.3B, +73% YoY, with 800GbE at 47% of revenue, showing the whole category is capacity- and speed-transition constrained.

### 2. Backlog / order book

No single headline backlog figure was disclosed in the Q3 release. Closest primary proxies from the Q3 2026 10-Q (filed 2026-11-04, quarter ended 2026-09-30): remaining performance obligations (RPO) \$8.6B, 91% expected to be recognised within two years; deferred revenue \$6.84B (current \$5.10B + non-current \$1.74B), up from \$5.37B at Dec 2025 but roughly flat vs Q2 2026 (\$6.9B); non-cancellable purchase commitments \$11.4B (\$9.3B due within 12 months), up from \$9.7B in Q2, explicitly raised for rapid AI-network deployment and tight memory/silicon supply. Inventory was \$3.21B, up from \$2.25B at Dec 2025. Interpretation: booked/visible demand covers roughly two quarters of revenue in deferred revenue alone, while purchase commitments near three quarters of Q4-guided revenue show how far ahead Arista must pre-buy; exact order-book duration beyond RPO timing is not found.

### 3. Category position / share vs #2

Arista is #2, not #1, in the broad category. IDC Q3 2026 (published 2026-12-10): Nvidia 20.3% of data-center Ethernet switch revenue, Arista 18.5%, Cisco 17.6%; the top three held 56.4%. Arista's share slipped from 20.7% in Q1 2026 to 18.5% in Q3 even as its switch revenue grew about 65% YoY, because the market grew faster (+73%). In the narrower AI back-end Ethernet switch market, Dell'Oro ranked Celestica and Nvidia joint-first in Q3 2026, Arista third and Cisco fourth, with the caveat that Arista's customer-acceptance deferred revenue depresses measured share. So Arista is a strong #2/#3 in a three-way race within ~2 points, not a monopolist.

### 4. Irreplaceability / disintermediation risk — 6.5/10

Moat: EOS software, scale-across routing/encryption/deep-buffer expertise, open-Ethernet neutrality across accelerator types (including hyperscalers' home-grown silicon), and an installed base that passed 100 Etherlink AI customers in Q3 2026. Concrete threats: (i) Nvidia bundles Spectrum-X/InfiniBand/NVLink with GPUs and is already #1; (ii) white-box/Celestica — hyperscalers with strong network teams can run open software on Broadcom-silicon boxes built by Celestica, which shared #1 in AI back-end switches in Q3 2026, and Meta/Microsoft already use white-box alongside Arista; (iii) Broadcom is both Arista's main silicon supplier and the enabler of those white-box rivals, a supplier-turned-competitor risk Arista itself flags; (iv) Cisco designs its own silicon and guided hyperscaler AI infrastructure revenue to \$9B for its fiscal 2027. Hyperscalers cannot trivially in-source EOS-grade scale-across software, but they demonstrably can and do substitute at the scale-out layer. Score 6.5/10.

### 5. Recent catalysts (last ~3 months)

- 2026-10-07: open rack-scale Ethernet scale-up/scale-out architectures (Etherlink SU-144, up to 144 accelerators/rack, 1,024 XPUs cross-rack) with AMD, Arm, Broadcom, d-Matrix, Meta, Microsoft and Qualcomm.
- 2026-11-03: Q3 2026 beat, Q4 guide \$3.9–\$4.0B, initial 2027 outlook (AI ~\$7B, campus ~\$2B, +60%).
- 2026-12-01 / 2026-12-07: 2027 outlook reaffirmed at UBS and Wells Fargo conferences (38–40% revenue growth, ~49% non-GAAP operating margin); ~\$18.5B 2027 revenue implied.
- 2026-12-10: IDC data confirming category growth; 2026-12-15: distributed AI-inference architecture launch with SambaNova.
- September 2026: added to the S&P 100 (just outside the 3-month window, noted for completeness).

### 6. Risks

Customer concentration (two end customers each >10% of revenue; 26% and 16% of 2025 revenue, unnamed in the 10-Q) means one hyperscaler deferral hits both revenue and the \$11.4B non-cancellable commitments. Gross margin slipped about a point YoY in Q3 2026 (non-GAAP 64.0% vs 65.2%) on supply-chain inflation and tight memory/silicon, with 62–64% guided. Scale-up revenue is not expected to be material before 2028 (trials in 2027), leaving NVLink unchallenged inside the rack near term. Valuation at fwdPE 38.4 (screen) leaves little room for an AI-capex pause. Patent litigation (e.g., a NovaCloud complaint filed 2026-12-10, allegations only) is a minor overhang.

### 7. Shortage score and verdict — 8.0/10

Verdict: genuine component- and fabric-level scarcity with multi-quarter visibility, but share loss to Nvidia and white-box substitution keep this from being a sole-source shortage.

## LLY — Eli Lilly

### 1. Shortage thesis

The scarce item is manufactured incretin supply (tirzepatide peptides, pens/vials, fill-finish capacity) relative to eligible diabetes/obesity demand. Q3 2026 (reported 2026-10-29): revenue \$24.4B, +39% YoY, driven by volume +53% partly offset by realised price −15%; Mounjaro \$10.72B (+65%) and Zepbound \$5.35B (+49%) together were about 66% of revenue from one molecule. Management said incretin penetration is only about 1 in 10 eligible US patients and 2 in 100 internationally, and raised FY2026 revenue guidance to \$91–\$92B from \$85–\$87B. The Medicare GLP-1 Bridge (from July 2026) had >500,000 patients fill Lilly prescriptions by Q3, ~70% of new bridge patients choosing Lilly — demand unlocking faster than historical capacity. Lilly broke ground on \$11.5B of new US plants (Houston \$6.5B, Richmond \$5B) in Q3 2026, consistent with capacity still being the constraint to relieve.

### 2. Backlog / order book

Not found / not applicable: Lilly does not disclose a product order backlog comparable to industrials, and no backlog figure was found in Q3 2026 reporting. Proxies for booked demand: FY2026 guidance \$91–\$92B (2026-10-29); US incretin total prescriptions growing strongly (obesity incretin TRx +82% cited on the Q3 call, Lilly about 6 of 10 prescriptions); weekly prescription data for the week ending 2026-12-11 showing Lilly brand share 65.0% of GLP-1 prescriptions (Bernstein, 2026-12-18). How far forward demand is contracted is not found; visibility is prescription- and coverage-driven, not order-book-driven.

### 3. Category position / share vs #2

Lilly is #1 and Novo Nordisk is the clear #2 in a duopoly. Lilly's Q3 2026 presentation put US incretin-analog prescription share at 63% vs Novo 36.6%, and international gross-revenue share at 58.4% vs 41.6%. Later weekly data: Lilly obesity share about 64.2–64.6% vs Novo 35.4–35.8% in early/mid-December 2026 (Jefferies/Bernstein via Fierce Pharma tracker, 2026-12-11 to 2026-12-18), and total GLP-1 brand share 65.0% vs 35.0% for the week ending 2026-12-11. Exception: oral obesity, where Novo leads — Foundayo about 27% vs Wegovy pill about 73% of oral prescriptions in December 2026, with oral only about 17% of the obesity market. Injectable dominance plus oral minority is the accurate picture.

### 4. Irreplaceability / disintermediation risk — 8.5/10

Patients, payers and telehealth channels cannot in-source a patented peptide; substitution means switching to Novo's semaglutide (or, from 2026-12-17, Novo's approved CagriSema/Glemway), not bypassing manufacturers. Moat: tirzepatide efficacy, manufacturing scale being built ahead of demand, LillyDirect distribution, and pipeline succession (retatrutide phase 3 weight loss 25.7% at 80 weeks vs Zepbound 20.3%, announced 2026-12-07, filing planned by Q1 2027; eloralintide in phase 3). Concrete threats: Novo's oral lead and CagriSema launch planned early Jan 2027 at aggressive self-pay pricing; realised-price erosion already −15% in Q3 2026; compounded/unapproved supply leakage (FDA warnings in late 2026, including on retatrutide which cannot legally be compounded); and eventual patent/generic pressure, which is not a 2027 event on found evidence. Score 8.5/10 — highest irreplaceability in the batch, docked for a real #2 substitute.

### 5. Recent catalysts (last ~3 months)

- 2026-10-29: Q3 2026 beat and FY2026 revenue guidance raise to \$91–\$92B; Medicare Bridge >500,000 patients; Foundayo about 40% of new oral starts.
- Q3 2026: ground broken on Houston (\$6.5B) and Richmond (\$5B) manufacturing sites.
- 2026-12-07: retatrutide phase 3 superiority vs Zepbound (25.7% vs 20.3% weight loss at 80 weeks); FDA filing planned by Q1 2027.
- 2026-12-17 (competitor catalyst): Novo CagriSema/Glemway FDA approval, early-Jan 2027 launch planned — a share/pricing test, not a Lilly positive.
- December 2026 weekly data: Lilly GLP-1 brand share rising to 65.0% (week ending 2026-12-11) despite oral lag.

### 6. Risks

Single-molecule concentration: Mounjaro + Zepbound were about 66% of Q3 2026 revenue. Pricing: volume +53% vs price −15% in Q3 2026, with Medicare/self-pay tiers resetting lower into 2027 and Novo cutting list prices; Foundayo prescriptions plateaued below 70k/week in December 2026 vs Wegovy pill about 187k/week, with weaker refill ratios. Tolerability/discontinuation at higher doses and retatrutide adverse-event discontinuation (7.9% vs 3.9% for Zepbound in TRIUMPH-5 reporting) could cap dose escalation. Coverage remains incomplete (employer GLP-1 weight-loss coverage still minority; Medicare Bridge is temporary through 2027 per CMS reporting). Valuation embeds years of duopoly shortage economics.

### 7. Shortage score and verdict — 8.0/10

Verdict: demand still far exceeds penetrated, manufacturable supply in a two-supplier market, but falling realised prices and Novo's oral/CagriSema push mean scarcity is monetising through volume, not price.

## AVGO — Broadcom

### 1. Shortage thesis

The scarce item is custom AI accelerator (XPU) design-plus-supply capacity — advanced packaging, HBM, high-speed SerDes/networking IP and TSMC wafer allocation — for frontier-model builders who cannot get enough merchant GPUs or want silicon tuned to their models. Fiscal Q4 2026 (reported 2026-12-09, quarter ended 2026-11-01): revenue \$35.44B, +97% YoY; AI semiconductor revenue \$22.3B, +245% YoY, beating Broadcom's own \$21.7B forecast; XPU revenue about \$16.7B, +270%, about 75% of AI revenue. Management raised the fiscal 2027 AI revenue target to \$125B from \$115B and guided fiscal Q1 2027 revenue to about \$38.7B with AI about \$26.0B. Broadcom says it is engaged with all five US frontier-model builders, which it says drive >80% of AI workloads, shipping three XPUs in high volume in fiscal 2026 and expecting four in fiscal 2027.

### 2. Backlog / order book

Remaining performance obligations (RPO) were about \$186.0B as of 2026-11-01 (fiscal 2026 10-K filed 2026-12-16), up from \$179.2B at Q3 fiscal 2026 and \$33.3B a year earlier — roughly 5.6x YoY. About 35% (about \$65B) is expected to be recognised within 12 months; the rest is multi-year. RPO counts fixed amounts under non-cancellable multi-year contracts (including a long-term custom AI accelerator contract entered in the quarter ended 2026-05-03) and excludes cancellable, uncommitted, ≤1-year and royalty contracts; Broadcom cautions RPO is not an indicator of future-period revenue, so the \$125B fiscal 2027 AI guide is not fully contracted. Against this, unconditional purchase commitments were \$130.5B at 2026-11-01 (vs \$132M a year earlier), with \$96.5B falling in fiscal 2028 — supply pre-bought years ahead, the clearest hard evidence of shortage economics in the batch.

### 3. Category position / share vs #2

Broadcom is the leading custom-ASIC/XPU supplier; an exact percentage share vs #2 was not found in primary sources. Qualitative position from Q4 reporting: six XPU customers in total, three shipping in high volume in fiscal 2026 rising to four customers in fiscal 2027 and at least five next-generation XPUs for four customers in fiscal 2028. Named/reported programmes include Google TPU (long-term agreement for multiple TPU generations and AI networking), Anthropic TPU-based compute (1 GW in 2026, 5 GW planned 2027, 10 GW 2028 per management commentary), OpenAI Jalapeño (10 GW programme announced Oct 2025, deploying H2 2026–2029) and Meta MTIA. The #2 challenger is MediaTek (Google TPU dual-sourcing reports in June and November 2026), with Marvell the other scaled custom-silicon rival; neither has disclosed an RPO remotely near \$186B on found evidence.

### 4. Irreplaceability / disintermediation risk — 8.0/10

Hyperscalers already in-source the architecture; what they cannot easily replace is Broadcom's physical-design, SerDes, HBM/packaging integration and time-to-silicon at gigawatt scale, plus Tomahawk/Jericho networking attach. That is why Google, Meta, OpenAI and Anthropic programmes all pay the toll. Concrete disintermediation/substitution threats: (i) MediaTek dual-sourcing — analyst Ming-Chi Kuo reported in November 2026 that Google cut planned 2027 TPU 8i shipments via Broadcom by about 20% and shifted volume to MediaTek (unconfirmed by either company; AVGO fell sharply on 2026-11-20); (ii) customers building internal silicon teams over multiple generations; (iii) merchant-GPU substitution if Nvidia supply/pricing eases; (iv) Broadcom increasingly financing deployment — residual-value guarantees capped at \$29B + \$43B = \$72B, exposure \$1.5B at 2026-11-01 expected to reach about \$50B by end-fiscal 2027, plus reported (unconfirmed) backstopping of OpenAI Jalapeño financing in December 2026 — which converts customer credit risk into Broadcom risk. Score 8.0/10.

### 5. Recent catalysts (last ~3 months)

- 2026-11-20: negative catalyst — Kuo report of Google TPU 8i order cut / MediaTek shift; stock fell about 12% that day on reporting.
- 2026-12-09: fiscal Q4 2026 beat, fiscal 2027 AI target raised to \$125B, fiscal Q1 2027 guide \$38.7B revenue / \$26.0B AI, dividend raised 11% to \$0.72, \$20B buyback authorised through 2027.
- 2026-12-16: fiscal 2026 10-K filed, disclosing \$186.0B RPO, \$130.5B purchase commitments and \$72B of guarantee caps.
- December 2026: Financial Times reporting (unconfirmed) that Broadcom agreed to backstop most OpenAI Jalapeño deployment financing; JPMorgan named Broadcom a preferred semiconductor stock heading into 2027 on TPU positioning.
- Full fiscal 2026: revenue \$106.5B (+67%), AI semiconductors \$58B, free cash flow \$45.3B.

### 6. Risks

Extreme concentration: top five end customers about 50% of fiscal 2026 revenue (from 40%), one distributor 49% of revenue, one customer 68% of receivables (10-K, 2026-12-16). Margin dilution: non-GAAP gross margin 72.6% in fiscal Q4 2026 vs 77.9% a year earlier, guided about 71% for fiscal Q1 2027, as HBM/pass-through content rises. Balance-sheet contingent risk from the \$72B guarantee caps and \$130.5B purchase commitments if a frontier customer defers or defaults. Non-AI semiconductors are flat (about \$4.3B in fiscal Q4, guided \$4.1B), so growth is single-engine. Export-control tightening on China (House passage reported December 2026) is a secondary risk given limited China AI exposure.

### 7. Shortage score and verdict — 9.5/10

Verdict: the batch's strongest shortage — \$186B of non-cancellable RPO and supply pre-bought into fiscal 2028 — with the risk shifted from demand to customer concentration and financing guarantees.

## APH — Amphenol

### 1. Shortage thesis

The scarce item is high-speed copper/fibre/power interconnect capacity inside AI racks — connectors, cable assemblies and active electrical cables (AECs) that must be qualified per hyperscaler architecture and cannot be spot-bought at 800G/1.6T speeds. Q3 2026 (reported 2026-10-28): sales \$10.23B, +65% YoY in dollars and +37% organically; IT datacom was 48% of sales, +77% organically, with AI about three-quarters of IT datacom (about 36% of total company sales, up from about half of IT datacom in 2025). Communications Solutions sales were \$6.58B (+99% reported, +51% organic) at a 33.1% operating margin. Management guided Q4 2026 sales to \$10.3–\$10.5B and FY2026 sales to \$36.9–\$37.1B, with CommScope CCS expected to contribute \$5.1B of 2026 sales, above the deal case.

### 2. Backlog / order book

Record Q3 2026 order bookings were \$12.17B, +99% YoY and +13% sequentially, for a 1.19 book-to-bill (third straight quarter above 1.15 on analyst reporting), adding about \$1.94B to backlog in the quarter and about \$5.7B year-to-date. Source: Amphenol Q3 2026 release/call, 2026-10-28 (SEC 8-K Ex-99.1). Absolute backlog level and how many quarters it covers were not found in the release excerpts reviewed; the growth rate and book-to-bill are the disclosed visibility signals. Cash conversion supports that orders are real: Q3 operating cash flow \$2.08B and free cash flow \$1.62B.

### 3. Category position / share vs #2

Amphenol is now #1 by revenue, TE Connectivity #2. Bishop & Associates' 2025 ranking (via TTI MarketEye, November 2026) put Amphenol connector sales at \$15.7B ahead of TE at \$14.9B, in a world market of about \$99B where the top ten took 56.1% share. On total company sales, Amphenol reported \$23.09B for FY2025 vs TE's \$17.26B for its fiscal year ended 2025-09-26, the first time Amphenol outsold TE, driven by Communications Solutions growing 91% in FY2025. The lead is recent, acquisition-assisted (CommScope CCS closed January 2026 for about \$10.5B) and narrow in pure connector sales (about 5% ahead of TE), so #1 status is real but contestable; Molex is the other scaled rival.

### 4. Irreplaceability / disintermediation risk — 6.0/10

Hyperscalers do not in-source connector manufacturing, but they aggressively dual-qualify: TE Connectivity competes directly in in-rack high-speed copper and is expanding into optical (RAM Photonics), Molex partners on the same AEC programmes, and architecture shifts (copper AEC vs optical vs co-packaged optics) can strand a content position. Evidence of shared rather than sole supply: Marvell's AEC line announced 2026-12-08 uses Amphenol, Infraeo and Molex as cable-manufacturing partners — Amphenol gets paid either way, but as one of three builders, not the toll owner; the DSP/firmware value sits with Marvell/Credo. Moat is breadth (copper + fibre + power), qualification incumbency, global automated manufacturing and acquisition roll-up (Empire Electronics closed September 2026; Advanced PCB, Dexgreen and Humanetics announced October 2026, about \$1.6B combined). Score 6.0/10 — the lowest irreplaceability in the batch.

### 5. Recent catalysts (last ~3 months)

- 2026-10-28: Q3 2026 record sales/orders, 1.19 book-to-bill, FY2026 guidance raised, CommScope contribution raised to \$5.1B sales / \$0.18 adjusted EPS.
- October 2026: announced acquisitions of Advanced PCB, Dexgreen and Humanetics Sensors (with Empire Electronics, about \$1.6B combined); dividend raised 20% to \$0.15 post-split, payable 2027-01-13; new \$4B three-year buyback effective 2027-01-01.
- 2026-12-08: named a manufacturing partner for Marvell's 800G/1.6T AEC product line, sampling now, general availability expected Q1 2027 (no customers/prices disclosed).
- November 2026: Bishop ranking confirming Amphenol as largest connector maker for 2025.

### 6. Risks

AI concentration: IT datacom 48% of Q3 sales and AI about 36% of total sales; management guided only a mid-single-digit sequential IT-datacom increase in Q4 after +30% sequentially in Q3, so an order air-pocket would hit growth and the premium multiple together. Acquisition leverage: at 2026-09-30, cash/short-term investments \$5.30B vs total debt about \$17.87B, goodwill/intangibles about \$23.0B, and Q3 interest expense \$212.3M vs \$80.7M a year earlier. Communications networks fell 28% organically in Q3 on broadband softness, with further decline expected. Insider selling of about \$158M in a month was reported in December 2026. Copper-vs-optical architecture risk and TE/Molex share pressure are structural.

### 7. Shortage score and verdict — 7.5/10

Verdict: orders at 1.19x sales prove interconnect scarcity, but dual-qualification and architecture substitution make Amphenol a volume winner rather than an irreplaceable chokepoint.

## Sources

- Arista Q3 2026 press release, 2026-11-03: https://www.arista.com/company/news/press-release/25025-pr-20261103
- IDC Q3 2026 Ethernet switch tracker summary, 2026-12-10: https://convergedigest.com/idc-800gbe-data-center-ethernet-switch-market-q3-2026/
- Eli Lilly Q3 2026 call transcript, 2026-10-29: https://www.fool.com/earnings/call-transcripts/2026/10/29/eli-lilly-lly-q3-2026-earnings-call-transcript/
- Oral GLP-1 tracker (IQVIA via Citi/Jefferies), December 2026: https://www.fiercepharma.com/pharma/oral-glp-1-tracker-launch-trajectories-lilly-foundayo-novo-wegovy-pill
- Broadcom fiscal Q4 2026 call transcript, 2026-12-10: https://www.fool.com/earnings/call-transcripts/2026/12/10/broadcom-avgo-q4-2026-earnings-call-transcript
- Broadcom fiscal 2026 10-K summary (filed 2026-12-16): https://www.vlsi.kr/en/broadcom-10k-rpo-purchase-commitments-en/
- Amphenol Q3 2026 call summary, 2026-10-28: https://www.mitrade.com/insights/news/live-news/article-8-2206568-20261029
- Marvell AEC press release naming Amphenol, 2026-12-08: https://jp.marvell.com/company/newsroom/marvell-introduces-industry-leading-active-electrical-cable-product-line.html
