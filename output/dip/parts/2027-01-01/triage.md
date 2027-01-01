> Run by: Muse Spark (unknown) — full panel

# Dip triage 2027-01-01

Phase 0: prior screen `output/dip/shortlist_2026-12-30.json` generated 2026-12-30 09:30:33 UTC was about 47h49m old at run start (2027-01-01 01:19 PST), i.e. stale under the protocol's 24h freshness gate, so the screen was rebuilt: `uv run python scripts/fetch.py && uv run python scripts/screen.py --mode dip` (fetch: prices/info/quarterly/earnings ok 503/503, fundamentals ok 0/503, LULU excluded for no usable cached data; some Yahoo 401 errors on individual info calls). New screen `output/dip/shortlist_2027-01-01.json` generated 2027-01-01 09:30:01 UTC, 34 candidates (vs 26 on 2026-12-30). Both a ranked top-10 and a single conviction pick are produced from one panel (each panelist returns both ballots).

Notable absences vs 2026-12-31 (from `output/dip/drops_2027-01-01.csv`): KLAC dropped at stage 5b drawdown floor (dist_52w_high=-0.5539, beyond the -55% floor — yesterday's pick fell further, a thesis-relevant move, not a gate artifact); NFLX dropped at stage 6 (operatingMargins=0.313 exactly equal to sector median 0.313 — a gate artifact, not a thesis change); EXPE likewise stage 6 at exactly the median (0.1839).

| # | ticker | composite | KEEP/DROP | doctrine score | one-line reason |
|---|---|---|---|---|---|
| 1 | MU | 0.927 | KEEP | 8 | -43.9% from high, HBM leader, 3.28x forward, 89.3% analyst upside; peak-margin cycle trap is the central question |
| 2 | WDC | 0.898 | KEEP | 7 | -53.6% from high, HDD oligopoly at 8.72x; storage-cycle permanence to test |
| 3 | HOOD | 0.798 | KEEP | 6 | Deep dip (-43.9%) and 64.0% upside, but retail/crypto cyclicality and a thinner moat — borderline |
| 4 | VRT | 0.776 | KEEP | 8 | Halved (-53.1%), data-center power/cooling leader, net cash, 74.2% upside |
| 5 | FIX | 0.725 | KEEP | 8 | -44.1% from high, net cash, 37.8% revenue growth; AI-capex construction concentration to test |
| 6 | GOOG | 0.694 | DROP | 8 | Duplicate share class of GOOGL (same business, HIGH_ACCRUALS flag); kept GOOGL instead to avoid double-counting one thesis — not a doctrine rejection |
| 7 | GOOGL | 0.675 | KEEP | 8 | Search/Cloud franchise at 18.18x vs AI/capex question; HIGH_ACCRUALS flag (accrual_ratio 0.073, cfo_ni 0.76) to explain |
| 8 | GS | 0.641 | KEEP | 6 | 39.5% operating margin at 10.76x; LOW_CASH_CONVERSION flag (cfo_ni -1.71) and capital-markets cyclicality — borderline |
| 9 | CAT | 0.626 | KEEP | 7 | -46.5% from high, machinery leader; cyclical, 2.25x net debt/EBITDA |
| 10 | BKNG | 0.601 | KEEP | 7 | Travel network moat at 11.88x, 46.9% upside; AI-agent disintermediation question |
| 11 | APH | 0.596 | KEEP | 7 | Connector leader, 43.1% revenue growth, 44.2% upside; dip is shallow vs SMA200 (-0.3%, gate-edge) though -14.0% from high — borderline |
| 12 | CRM | 0.564 | KEEP | 7 | -42.1% from high, 9.47x forward, 57.7% upside; AI seat-erosion vs Agentforce is the trap question |
| 13 | KEYS | 0.554 | KEEP | 7 | Test/measurement leader, net cash, 33.2% revenue growth; shallower dip (-24.0% from high) |
| 14 | DECK | 0.553 | KEEP | 6 | -40.0% from high, 8.88x forward, net cash; fashion-brand concentration — borderline |
| 15 | EBAY | 0.533 | KEEP | 6 | Marketplace at 13.89x, -23.4% from high, 1.65x leverage; AI-agent / paid-search dependence to test — borderline |
| 16 | LVS | 0.522 | DROP | 5 | Deep dip and cheap, but 2.83x leverage and Macau regulatory risk — strongest drop |
| 17 | ODFL | 0.507 | KEEP | 6 | LTL quality leader, net cash, -32.0% from high; 24.88x forward limits margin of safety — borderline |
| 18 | BAC | 0.497 | DROP | 6 | Scale bank at 9.03x with 31.6% upside, but 1.6% revenue growth and financials already covered by GS — borderline drop |
| 19 | TPR | 0.482 | DROP | 5 | Shallow dip vs SMA200 (-0.5%), brand/fashion risk, 24.1% upside |
| 20 | CF | 0.474 | DROP | 4 | Fertilizer commodity price taker; moat/irreplaceability weak for the dip doctrine |
| 21 | OXY | 0.472 | DROP | 4 | Commodity price taker; moat/irreplaceability weak for the dip doctrine |
| 22 | AMP | 0.466 | DROP | 5 | Shallow dip (-4.3% vs SMA200), only 13.9% upside; no margin of safety |
| 23 | STT | 0.457 | DROP | 5 | Custody bank, LOW_CASH_CONVERSION flag, shallower dip, financials covered by GS |
| 24 | JPM | 0.427 | DROP | 6 | Best-in-class bank but shallow dip (-6.0% vs SMA200), 21.2% upside, LOW_CASH_CONVERSION flag |
| 25 | BNY | 0.396 | DROP | 5 | Shallow dip (-3.7% vs SMA200), 18.3% upside |
| 26 | ALGN | 0.387 | DROP | 5 | Net cash and -27.8% from high, but 3.1% revenue growth and consumer-discretionary demand risk — borderline drop |
| 27 | EFX | 0.311 | DROP | 5 | Low composite, 2.47x leverage, shallow vs SMA200 (-1.3%) |
| 28 | SYK | 0.305 | DROP | 5 | Quality medtech but low composite and 17.4% upside vs kept names |
| 29 | PH | 0.298 | DROP | 5 | Quality industrial but -1.0% vs SMA200 (barely a dip), 2.81x leverage, 22.5x forward |
| 30 | ROK | 0.267 | DROP | 4 | 13.0% upside at 23.37x forward; no margin of safety |
| 31 | AME | 0.266 | DROP | 4 | -0.1% vs SMA200 — not meaningfully in a dip; 24.33x forward |
| 32 | DOV | 0.264 | DROP | 4 | Low composite, shallow dip, undifferentiated case |
| 33 | ORLY | 0.246 | DROP | 5 | Quality retailer but -1.1% vs SMA200 and 24.19x forward; no dip, no margin of safety |
| 34 | KMB | 0.236 | DROP | 4 | Staples, 0.7% revenue growth, shallow dip; no rebound catalyst |

Kept 15: MU, WDC, HOOD, VRT, FIX, GOOGL, GS, CAT, BKNG, APH, CRM, KEYS, DECK, EBAY, ODFL.
Borderline keeps: HOOD, GS, APH, DECK, EBAY, ODFL. Strongest drops: GOOG (duplicate class only), LVS, BAC, JPM, ALGN.
Sector spread of screen: Information Technology and Industrials dominate the top; typical kept drawdown is roughly -24% to -54% from the 52-week high.
