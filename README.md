<p align="center">
  <a href="https://www.tanishkyadav.me/projects/driftedge"><img src=".github/readme/banner.svg" width="100%" alt="DriftEdge. Prediction-market contracts as binary options: probability paths, flow anomalies and Kelly sizing on a calibrated win probability. The price is never mistaken for the probability."></a>
</p>

<p align="center">
  <a href="https://github.com/tanishhky/DriftEdge/actions/workflows/tests.yml"><img src="https://github.com/tanishhky/DriftEdge/actions/workflows/tests.yml/badge.svg" alt="tests"></a>
  <img src="https://img.shields.io/static/v1?label=python&message=3.9%2B&color=2A2140&labelColor=0B0A11&style=flat-square" alt="Python 3.9+">
  <img src="https://img.shields.io/static/v1?label=venues&message=Polymarket%20%2B%20Kalshi&color=2A2140&labelColor=0B0A11&style=flat-square" alt="Venues: Polymarket and Kalshi">
  <img src="https://img.shields.io/static/v1?label=trading&message=paper%20only&color=2A2140&labelColor=0B0A11&style=flat-square" alt="Paper trading only">
  <a href="https://www.tanishkyadav.me/projects/driftedge"><img src="https://img.shields.io/static/v1?label=project%20page&message=tanishkyadav.me&color=BF8A24&labelColor=0B0A11&style=flat-square" alt="Project page"></a>
</p>

<p align="center">
  <b><a href="https://www.tanishkyadav.me/projects/driftedge">Project page</a></b> ·
  <a href="./docs/research/architecture.md">Architecture</a> ·
  <a href="./docs/research/papers.md">Bibliography</a> ·
  <a href="#the-path-trade-in-math">The math</a>
</p>

DriftEdge studies prediction markets the way [PinSight](https://github.com/tanishhky/PinSight) studies 0DTE options. A prediction-market contract is a binary option whose price is the market's implied probability, so most of the options toolkit carries over (flow detection, microstructure, Kelly sizing), plus what is unique to these markets: **the probability path through time**.

**The hypothesis it tests:** a contract bought inside an entry band and sold at a target *before* the event resolves earns the path move without carrying the event's coin flip. Both ends are observable in the market, so the trade's variance is measurable. Whether such paths are predictable is the open question; **no trading performance is claimed**, and the engineering and the audit discipline are the point.

<p align="center"><img src=".github/readme/stats.svg" width="100%" alt="DriftEdge in numbers: 64 tests with continuous integration; markets polled every 5 minutes and top orderbooks every 30 seconds; zero size for any bet with no evidence of edge; two venues in one schema."></p>

## How it works

<p align="center"><img src=".github/readme/pipeline.svg" width="100%" alt="Pipeline: ingest Polymarket and Kalshi, normalize, calibrate a win probability, size with quarter Kelly, run the paper race. Price is not probability: Kelly takes an explicit estimate and every read is filtered to as_of_ts."></p>

**Price is not probability (ADR 0003).** The market price `c` and the estimated probability `p` are separate variables in every signature, and the Kelly functions require an explicit `p`; they never default to `c`.

**No lookahead (ADR 0004).** Every function that reads history takes an explicit `as_of_ts` and filters to `snapshot_ts <= as_of_ts`; position math asserts `book.snapshot_ts <= as_of_ts`. `tests/test_paper_no_lookahead.py` proves decisions are unchanged when future data is injected.

**Calibrated Kelly.** Kelly sizes on an empirical-Bayes win probability (`calibration.py`). The prior is the gambler's-ruin probability that a driftless price hits the target before the stop, `p0 = (c - S) / (T - S)`. Under that prior Kelly's expected value is exactly zero, so with no evidence of edge the sizer does not bet. Realized closed trades near the same entry price update the estimate, and payoffs are shrunk toward realized returns because binary markets gap through stops.

## The paper-trading race

Agents act on the same world state with different sizing or strategy logic, each on a $10,000 paper bankroll. Kelly and Equal-Wt share entry and exit triggers; VolHarvest runs its own logic.

| Trader | Rule |
|---|---|
| **Kelly** | Quarter Kelly on the empirical-Bayes win probability. No evidence of edge means no bet. |
| **Equal-Wt** | Fixed 2% of bankroll per position: the naive diversifier baseline. |
| **VolHarvest** | Underdog YES leg plus an opportunistic synthetic-NO hedge; harvests intra-market path variance, with no directional stop. |
| Vol-Wt (retired 2026-07-04) | Inverse Bernoulli-deviation weights; the scale always hit the caps, so its trades matched Equal-Wt. |
| Resolution (retired 2026-07-04) | Hold to resolution; an audit found no edge, because it bought on price alone with no probability estimate. |

Shared caps: 2% per position, 50% aggregate exposure, $5 minimum trade. A separate Kalshi-only agent, Kuber, lives in its own private repository.

**Known v0 limitation:** entry, target and stop (`[0.30, 0.40]` entry, `0.60` target, `0.20` stop) are hardcoded, not computed from market statistics. Per-market intervals from observed price history are on the roadmap, and the price-versus-probability discipline keeps that swap clean.

<details>
<summary><b>Audit log</b> (June and July 2026)</summary>

- **Resolution trader quarantined, then retired.** It bought YES on any market with an ask in `[0.25, 0.50]` near resolution, with no probability estimate, and bled.
- **Daemon stability.** A `liquidity`-sort `KeyError` could trap the poll loop in a do-nothing spin, and resolved markets' orderbooks were requested forever (a 404 storm that slowed every tick). Both fixed; a one-sided-book guard and per-tick visibility were added.
- **Classifier cache.** The market-category cache now writes atomically and heals itself: a corrupt `market_categories.parquet` is quarantined and rebuilt, and a schema guard prevents the `KeyError: 'market_id'` on a partly written frame.
- **Kelly calibration.** The hardcoded `p_estimated = 0.45` asserted a flat 45% win rate while realized hit rates ran about 30-37%; it is replaced by the empirical-Bayes estimate above.
- **Venue-outcome settlement** (`settlement.py`) closes positions stuck on resolved markets whose orderbooks no longer exist.
- Paper ledgers were reset after these fixes, so equity curves start fresh.

</details>

| Component | Status |
|---|---|
| `driftedge ping`, `fetch-markets`, `fetch-orderbook`, `paper-tick`, `poll` | shipped |
| Polymarket adapter (Gamma and CLOB read endpoints, no auth) | shipped |
| Kalshi adapter (REST v2 reads, RSA-PSS signing), wired into polling | shipped |
| Normalized schema across venues, Parquet persistence | shipped |
| Continuous polling daemon (launchd KeepAlive) | shipped |
| Paper-trading engine, lookahead-safe by construction | shipped |
| Empirical-Bayes calibration, venue-outcome settlement | shipped |
| Per-trader portfolio state (bankroll, cash, exposure, drawdown, peak) | shipped |
| Near-resolution filter in polling and in `should_open` | shipped |
| Path engine (logit drift and volatility features) | planned |
| Flow engine (orderbook imbalance, volume z-scores) | planned |
| Entry, target and stop computed from market history | planned |
| Cross-venue arbitrage, Polymarket against Kalshi | planned |

## The path trade in math

For a YES contract bought at price `c` with estimated probability `p`:

- **Kelly fraction:** `f* = (p - c) / (1 - c)`, different from sports Kelly because of the unit payoff.
- **Expected log growth:** `g(f*) = p·log(1 + f*·(1 - c)/c) + (1 - p)·log(1 - f*)`.
- **Fractional Kelly (default):** `f = 0.25 · f*`, which keeps most of the long-run growth for a fraction of the variance.

A path-favorable trade needs `p - c` above a threshold, recent momentum that agrees (the price rising, not falling into the entry), and confirming flow (volume up, orderbook imbalance toward YES).

## Why it might work

1. **Prices are probabilities.** Unlike options, where the density has to be extracted, the implied probability *is* the price. What remains is whether the path is favorable.
2. **The price path is informative.** Recent work on price-volume histories identifies latent trader types and predicts drift (arXiv 2601.18815).
3. **News leaves footprints.** Polls, earnings, rulings and stats show up in the orderbook before the marginal price.
4. **Shocks persist and calibration is uneven.** Price shocks stay visible for weeks (arXiv 2503.03312), path dependence is documented (arXiv 2503.00201), and the favorite-longshot bias shows the market is not uniformly calibrated.

## Data sources

Both venues serve public read endpoints; auth is needed only to trade.

| Venue | Endpoints | Notes |
|---|---|---|
| Polymarket | CLOB `clob.polymarket.com` (books, prices, trades), Gamma `gamma-api.polymarket.com` (metadata), Data API | `py-clob-client` wrapper |
| Kalshi | REST v2 `api.elections.kalshi.com/trade-api/v2`, demo sandbox `demo-api.kalshi.co` | CFTC-regulated, USD; 30 req/s public, 10 req/s authenticated |

## Install

```bash
git clone https://github.com/tanishhky/DriftEdge.git
cd DriftEdge
python3 -m venv .venv
.venv/bin/pip install -e .
./scripts/launchd/install.sh       # optional: the continuous poll daemon
```

The daemon polls markets every 5 minutes and the top-20 orderbooks every 30 seconds, and runs paper decisions on every tick.

<details>
<summary><b>Research foundation</b></summary>

| Theme | Anchor |
|---|---|
| Prediction-market efficiency | Wolfers and Zitzewitz (2004), NBER |
| Manipulation persistence | arXiv 2503.03312 (2025): shocks visible for 60 days |
| Path dependence in microstructure | arXiv 2503.00201 (2025) |
| Bayesian price-volume inverse problem | arXiv 2601.18815 (2026) |
| Kelly for binary outcomes | arXiv 2412.14144 |
| Favorite-longshot bias | Levitt (2004); Whelan (2024) |
| Orderbook information content | arXiv 1609.03471 |
| LMSR mechanism | Hanson (2003) |
| CLOB microstructure | SoK: Decentralized Prediction Markets (2025), arXiv 2510.15612 |

The annotated version is in [`docs/research/papers.md`](./docs/research/papers.md).

</details>

<details>
<summary><b>Repository layout</b></summary>

```
DriftEdge/
├── src/driftedge/
│   ├── config.py, obs.py
│   ├── data/        Polymarket and Kalshi adapters, persistence, normalizers
│   ├── path/        probability-path features
│   ├── flow/        volume and orderbook anomaly detection
│   └── sizing/      Kelly, fractional Kelly, slippage
├── tests/
├── docs/research/   papers, architecture, data sources
└── docs/decisions/  architecture decision records
```

</details>

**Risk and legal note.** This is research infrastructure, not a trading bot. Read-only market-data analysis is legal; acting on signals depends on each platform's terms and your jurisdiction. Polymarket's US accessibility has varied, so check your status before considering execution.

License: not yet chosen.

<br>

<p align="center"><sub>Tanishk Yadav · MS Financial Engineering, New York University · <a href="https://www.tanishkyadav.me">tanishkyadav.me</a><br>Research software, not investment advice.</sub></p>
