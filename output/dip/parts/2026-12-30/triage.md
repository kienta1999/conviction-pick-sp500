> Run by: Muse Spark (unknown) — full panel

# Dip triage 2026-12-30

Phase 0: prior screen `shortlist_2026-12-28.json` generated 2026-12-28 16:12:56 was >24h old at run start (2026-12-30 01:18 PST), so rebuilt via `uv run python scripts/fetch.py && uv run python scripts/screen.py --mode dip`. Fetch ran concurrently with momentum/earnings coordinators; Yahoo returned repeated HTTP 401 (Invalid Crumb / unauthorized) for fundamentals (fundamentals ok=0/503) while prices/info/quarterly/earnings were 503/503; screen still completed exit 0. New screen `output/dip/shortlist_2026-12-30.json` generated 2026-12-30 09:30:33 UTC, 26 candidates. Both a ranked top-10 and a single conviction pick are produced from one panel (each panelist returns both ballots).

| # | ticker | composite | KEEP/DROP | doctrine score | one-line reason |
|---|---|---|---|---|---|
| 1 | MU | 0.892 | KEEP | 8 | Deep dip, HBM leader, 80.7% analyst upside, 3.4x forward; peak-cycle trap is central question |
| 2 | WDC | 0.877 | KEEP | 8 | -52.9% from high, HDD oligopoly, 8.8x forward; storage-cycle trap to test |
| 3 | KLAC | 0.801 | KEEP | 9 | -53.7% from high, process-control moat, 42.6% operating margin |
| 4 | HOOD | 0.762 | KEEP | 6 | Deep dip, 45.7% margin, 60.7% upside; crypto/retail cyclicality, thinner moat |
| 5 | VRT | 0.740 | KEEP | 8 | Halved, data-center power/cooling leader, net cash, 67.3% upside |
| 6 | FIX | 0.683 | KEEP | 8 | Deep dip, 37.9% growth, net cash; AI-capex construction cycle to test |
| 7 | GOOGL | 0.596 | KEEP | 8 | Search/Cloud moat vs AI/capex question; HIGH_ACCRUALS flag to explain |
| 8 | NFLX | 0.583 | KEEP | 7 | -41.5% from high, streaming leader, 31.3% margin at 16.8x; growth/guide reset to test |
| 9 | CAT | 0.577 | KEEP | 7 | -44.9% from high, machinery leader, 15.1% growth; cyclical + 2.25x leverage |
| 10 | EXPE | 0.555 | KEEP | 6 | 9.3x forward, 40.0% upside, near net cash; travel/AI-agent risk, borderline |
| 11 | BKNG | 0.531 | KEEP | 7 | Travel network moat at 12.2x, 43.1% upside; slow growth, AI-agent question |
| 12 | GS | 0.530 | KEEP | 6 | 39.5% margin at 11.0x, 21.9% growth; LOW_CASH_CONVERSION flag, capital-markets cyclicality, borderline |
| 13 | CRM | 0.502 | KEEP | 7 | -40.7% from high, 9.7x forward, 53.9% upside; AI-disruption vs Agentforce is the trap question |
| 14 | LVS | 0.477 | DROP | 5 | Deep dip and cheap, but 2.83x leverage, 4.6% growth, Macau regulatory risk — strongest drop |
| 15 | KEYS | 0.468 | KEEP | 7 | Test/measurement leader, 33.2% growth, net cash; shallower dip |
| 16 | DECK | 0.451 | KEEP | 6 | -38.7% from high, 9.1x forward, net cash, 23.6% margin; fashion-brand concentration, borderline |
| 17 | AMP | 0.422 | DROP | 5 | Shallow dip (-2.4% vs SMA200), only 11.8% upside; no margin of safety |
| 18 | OXY | 0.414 | DROP | 4 | Commodity price taker; moat/irreplaceability weak for dip doctrine |
| 19 | BAC | 0.414 | DROP | 6 | Scale bank at 9.2x, 29.7% upside, but 1.6% growth and financials already covered by GS — borderline drop |
| 20 | ODFL | 0.410 | DROP | 6 | LTL quality leader, deep dip, but 25.5x forward limits margin of safety |
| 21 | EBAY | 0.407 | DROP | 5 | Cheap-ish marketplace but shallower dip, 1.65x leverage, weaker growth vs kept names |
| 22 | JPM | 0.379 | DROP | 6 | Best-in-class bank but shallow dip, 18.9% upside, LOW_CASH_CONVERSION; financials covered |
| 23 | BNY | 0.351 | DROP | 5 | Shallowest dip (-1.4% vs SMA200), 15.7% upside |
| 24 | SYK | 0.245 | DROP | 5 | Quality medtech but low composite/upside vs kept names |
| 25 | ROK | 0.218 | DROP | 4 | 9.2% upside at 24.2x forward; no margin of safety |
| 26 | DOV | 0.186 | DROP | 4 | Low composite, shallow dip, undifferentiated case |

Kept 15: MU, WDC, KLAC, HOOD, VRT, FIX, GOOGL, NFLX, CAT, EXPE, BKNG, GS, CRM, KEYS, DECK.
Borderline keeps: EXPE, GS, DECK. Strongest drops: LVS, BAC, ODFL, JPM.
