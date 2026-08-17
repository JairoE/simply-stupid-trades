# Plan: A Horizon-Style Local Trading App for US Stocks

**Goal:** Rebuild the core features of [horizon.trade](https://horizon.trade/) as a local app on this Mac, trading **US stocks only** through the **moomoo OpenAPI**, as the foundation for a high-frequency bot that grows an account with a **~$50 average trade size** — the premise of [@RetroValix's X post](https://x.com/RetroValix/status/2088744044226855035) (Aug 15, 2026).

**Decision log:**
- 2026-08-17 — Single broker: **moomoo** (over Webull; rationale in §2.1). Scope: **two symbols**, mostly market orders, occasional limit/stop/stop-limit.

**Not investment advice.** This is a software plan. The strategies described are hypotheses to be tested in paper trading, not recommendations. Capital used live can be lost.

---

## 1. What the source material actually says

### 1.1 The X post (decoded)

VALIX (@RetroValix) describes a Polymarket trader (nickname `hot-garbage`) who allegedly made **+$220,792** with:

- **Venue:** Polymarket **5-minute BTC/ETH Up/Down markets** (event contracts, not stocks)
- **Stats:** 284 trades per active hour, **$49.8 average trade**, 50% win rate
- **Strategy — three interlocking mechanics:**
  1. **Cheap complete sets.** Buy `Up` and `Down` with resting limit orders during different phases of the underlying's movement so the pair costs **< $1.00** combined. A matched set pays exactly $1.00 at settlement. Reported average set cost: **$0.9387 → a locked-in 6.13¢ edge per set**.
  2. **Directional residual.** Deliberately leave the inventory unbalanced (e.g., 200 Up + 150 Down = 150 hedged sets + 50 Up directional) so part of the book rides the side the algorithm favors.
  3. **Inventory rebalancing / dynamic hedging** to keep the residual sized to signal confidence.
- **The kicker:** the post is a funnel — "You can build your own trading bot here: `join.horizon.trade/retrovalix` (free trial)." It quotes the author's own Aug 11 X article ("5 Most Profitable Trading Bots on Polymarket in August"), analyzed with Claude.

**Takeaway:** the $220k story is marketing for Horizon, and the edge is a *prediction-market structural* edge (complete sets summing to $1). It does not copy-paste to equities. What *does* transfer: passive two-sided limit orders, tiny structural edges repeated thousands of times, inventory caps with a signal-skewed residual, and small per-trade size.

### 1.2 What horizon.trade actually is

**Horizon is not a Polymarket tool.** It is an AI-powered strategy platform for **US equities (NYSE/Nasdaq), ETFs, and forex**:

| Horizon feature | Detail |
|---|---|
| NL strategy builder | "Type a Sentence. Trade the Market" — plain English → executable logic, "idea to live trade in 90 seconds" |
| Backtesting | 20 years of data, configurable **slippage + commission modeling**, timeframes 1-min → monthly |
| Monte Carlo | 1,000+ resampled equity paths |
| Metrics | CAGR, Sharpe, Sortino, max drawdown |
| Paper trading | Risk-free simulated environment before going live |
| Live execution | Through the **user's own brokerage** — 37 brokers, incl. IBKR, Alpaca, E*TRADE, Robinhood, TradeStation, Tradier, tastytrade, **and both Webull and moomoo** |
| Custody model | "Your broker holds your funds" — read-and-trade-only keys, no withdrawal access |
| Risk controls | User-approved guardrails, pre-live strategy review |
| Examples | GOOGL ATR Bracket, MSFT ATR Bracket, TSLA Breakout |

Notably, Horizon itself reaches moomoo/Webull through credential-linking (an aggregator pattern; only ~5 of its 37 brokers are true API-key integrations). **A local rebuild can do better for our purpose: direct, official broker APIs.**

---

## 2. Venue decision: why moomoo/Webull, not Polymarket

The user-stated goal is *US stocks*. That alone decides it, but here is the full justification:

| Dimension | Polymarket (per the post) | moomoo / Webull OpenAPI |
|---|---|---|
| **Instrument** | Event contracts only (politics, sports, econ, 5-min crypto Up/Down). **Cannot trade a single share of stock.** | US equities & ETFs on NYSE/Nasdaq — the actual goal |
| **US access (2026)** | Polymarket US (QCX, LLC) is a CFTC-regulated DCM since Nov 2025, but ~11 states restricted, ongoing CFTC scrutiny, margin-trading model still in flux | Ordinary FINRA-member brokerages, SIPC coverage, USD cash rails |
| **The post's edge** | Complete sets (`Up + Down = $1` at settlement) are a *prediction-market primitive* | No equivalent exists in equities; nearest analog is passive spread capture — must be re-derived and re-proven, see §5 |
| **API fit for a local bot** | CLOB API on crypto rails (offshore) or a young regulated US venue | Mature official APIs: local gateway (moomoo OpenD) or REST+MQTT (Webull), paper environments, order state pushes |
| **Strategy horizon fit** | 5-minute binary settlements force fast, gambling-adjacent cadence | Continuous markets; cadence is a design choice governed by risk limits |

Two supporting facts:

1. **Horizon's own architecture agrees.** For stock trading, Horizon connects to brokers — including moomoo and Webull. Rebuilding "Horizon, but stocks-only, local" *means* a broker API; Polymarket was never in that path.
2. **The regulatory unlock is fresh (and huge for this project):** the FINRA **Pattern Day Trader rule was eliminated effective June 4, 2026** (SEC approved the Rule 4210 amendment April 14, 2026). The $25,000 minimum and the PDT designation are gone; intraday buying power is now based on real-time intraday margin excess. **Caveat:** firms have a phase-in window through **October 20, 2027**, so whether moomoo/Webull have already dropped PDT enforcement is a Phase 0 verification item. Without this change, a small-account high-frequency *stock* bot would have been dead on arrival in a margin account (3 day-trades per 5 days).

### 2.1 moomoo vs Webull (verified against current docs)

| | **moomoo OpenAPI** | **Webull OpenAPI** |
|---|---|---|
| Architecture | **OpenD** — a local gateway process on your machine; Python talks to localhost (`pip install moomoo-api`). Very "local-first." | Cloud REST + **MQTT real-time streaming** + gRPC order-event subscriptions; official Python SDK |
| Access | moomoo account + OpenD login | Individual application for App Key/Secret, **reviewed in 1–2 business days** |
| Order rate limit | **15 orders per 30s** per account (≈0.5/s), ≥0.02s between calls | **600 place / 600 cancel / 600 replace per 60s** (10/s) in production; preview 150/10s |
| Market data | **Free real-time + historical US stock/ETF data** (NYSE, Nasdaq, NYSE-American) with push callbacks; API quote rights differ from the app and carry per-account quotas | **Paid** OpenAPI market-data subscription, **required even for historical bars**; REST data 60 req/60s + MQTT push |
| Paper trading | Built-in, works through the same API; **no pre/post-market in US paper** | **paperTrade OpenAPI** rolled out **July 2026** (stocks, options, futures, crypto, bonds, event contracts) |
| Order types | Limit (NORMAL), MARKET, STOP, STOP LIMIT, MIT, LIT, TRAILING STOP ± LIMIT | LIMIT, MARKET, STOP_LOSS, STOP_LOSS_LIMIT, trailing stop (verified) |
| Live-trade safety | Explicit **unlock with trade password** before live orders | Key-scoped access |
| Fractional shares | Brokerage supports 0.0001-share / $5-min-buy fractional orders — **API support unverified** | Brokerage supports $5-min fractional — **API support unverified** |

**Decision: moomoo, single broker** (2026-08-17), given the narrowed target — two symbols, mostly market orders, occasional limit/stop/stop-limit:

- **Order types are a tie.** Both APIs cover market, limit, stop, and stop-limit for US stocks (Webull's list is now verified), so nothing in the order mix requires Webull.
- **The rate limit no longer discriminates.** A simple-order round trip is 2–3 order messages; moomoo's 15/30s (~30/min) supports roughly 600–900 round trips per hour — more than double the X post's 284 trades/hour. Webull's 20× throughput headroom only matters for cancel/replace-heavy market making, which is out of scope (§5).
- **Data economics decide it.** moomoo's API serves free real-time and historical US stock/ETF data; Webull requires a paid market-data subscription even for the historical bars the backtester needs. At $50 average trade size, a recurring data fee is a material headwind on any plausible edge.
- **Less friction, safer rails.** moomoo needs no API application (Webull: 1–2 business days for keys), its paper environment is mature and reached through the same interface, OpenD is the best architectural fit for a local-first app, and live orders sit behind an explicit trade-password unlock.

**What flips it back to Webull:** an already-funded Webull account (and unwillingness to open a moomoo one), or a later strategy pivot into cancel/replace-heavy quoting that outgrows 30 orders/min. The `BrokerAdapter` protocol (§6) keeps that door open without touching strategy code.

---

## 3. Honesty box: "$50 HFT" in US equities

- **"High frequency" here means high-turnover intraday** (seconds-to-minutes holds, tens-to-hundreds of order messages per hour) — not colocated microsecond HFT, which is not accessible retail and not what the Polymarket bot was either.
- **Cost structure at $50/trade:** commissions are $0 at both brokers; SEC §31 + FINRA TAF fees on sells are fractions of a cent at this size. **The real cost is the spread.** On a $10 stock with a 1¢ spread, crossing the spread both ways costs ~$0.10 per $50 round trip (20 bps). At a 50% win rate that alone bankrupts you slowly — exactly why the Polymarket bot's edge came from *earning* the spread with resting limit orders, not paying it. The chosen order mix (mostly market orders) pays the spread by construction, so the flagship strategy must carry a per-trade edge comfortably above the ~10–20 bps round-trip cost — which points at bracketed momentum/breakout trades (§5), not spread-capture scalping.
- **The $220,792 number is unverifiable marketing.** The plan's success metric is not "replicate the PnL"; it is "build the machine, measure a real edge in paper, and only then risk small live size."
- **Fractional support via the API is a hard gate.** moomoo's brokerage supports 0.0001-share / $5-minimum fractional orders in the app, but the OpenAPI docs don't state that `place_order` accepts fractional quantities. If it rejects them, the $50 sizing constraint restricts the tradable universe to liquid stocks priced ≲ $50 with tight (1¢) spreads — workable, but it shapes symbol selection. Phase 0 resolves this with one paper order.

---

## 4. Core feature map (Horizon → local rebuild)

| Horizon feature | Local equivalent | Phase |
|---|---|---|
| Broker connections (37) | `BrokerAdapter` interface + `MoomooAdapter` (official OpenAPI via local OpenD; credentials stay on-machine) — one broker by design, the protocol keeps future adapters cheap | 0–1 |
| Real-time data | Data service: OpenD push callbacks → internal event bus; SQLite/Parquet bar & tick store | 1 |
| Backtesting w/ slippage+fees | Event-driven replayer with explicit fee model + **pessimistic passive-fill model** (a resting limit is filled only if price trades *through* it) | 2 |
| CAGR / Sharpe / Sortino / MaxDD | Metrics module, identical definitions | 2 |
| Monte Carlo (1,000+ paths) | Trade-order bootstrap resampling of the backtest ledger | 2 |
| Paper trading env | moomoo's real paper environment through the same adapter interface | 3 |
| Risk guardrails | Standalone pre-trade risk engine (below) — every order passes through it, paper or live | 3 |
| "Type a sentence" NL builder | Optional last phase: Claude API compiles English → declarative strategy YAML (validated, then reviewed before enable) | 5 |
| Dashboard | Local FastAPI + single-page UI: positions, orders, PnL curve, strategy toggles, logs, kill switch | 1–4 |
| Strategy privacy | Everything on-disk, local | — |

**Explicit non-goals:** multi-tenant SaaS, billing/tiers, forex, options (initially), the 31-broker credential aggregator, and Horizon's "20 years of data" claim (we backfill what the broker APIs provide — years of daily bars, months of intraday — and buy deeper history later only if a strategy demands it).

---

## 5. Strategy layer (what we actually test)

Two starter strategies ship with the engine — one translating the post, one translating Horizon's featured examples:

1. **ATR bracket / breakout** (flagship — matches the chosen order mix and Horizon's GOOGL/MSFT/TSLA examples): on each of the two target symbols, enter on breakout or pullback with a market (or marketable-limit) order, immediately attach an ATR-scaled bracket — stop or stop-limit below, limit target above. High-turnover intraday, auto-flatten by 15:55 ET. Every order is one of the four types the plan commits to, and the required per-trade edge must clear the spread cost quantified in §3.
2. **Inventory-balanced scalper** (deferred experiment — the literal equity translation of the post): rest a small bid and offer around micro-price, inventory cap ±3 × $50 lots, residual skewed by a short-horizon signal (mirroring "150 sets + 50 Up"). Parked in Phase 5: it needs cancel/replace churn near moomoo's 30 orders/min ceiling, and it only pays if passive fills genuinely earn the spread — retail has no rebates, no queue priority, and slower data, so the edge may not survive measurement. Run it in paper only after the bracket strategy proves the pipeline.

Strategies are Python classes implementing a small protocol (`on_quote / on_bar / on_fill → intents`), configured by YAML. The NL layer (Phase 5) emits the same YAML — never raw code.

**Risk engine (non-negotiable, sits between every strategy and every adapter):**

- Max notional per order (default **$50**) and max gross exposure (default $250)
- Daily realized-loss stop (halts trading, cancels resting orders, flattens)
- Order-rate governor pinned under moomoo's cap (≤ 12 orders per 30s, leaving headroom below the 15/30s limit)
- Price collar vs NBBO mid; reject if spread > threshold; duplicate/stale-intent suppression (idempotent client order IDs)
- Session window + auto-flatten before close; startup reconciliation (positions/orders re-synced from broker before any new order)
- **Kill switch:** UI button + file flag + signal handler → cancel-all, flatten, disarm

---

## 6. Architecture

Python 3.12+, asyncio, SQLite (WAL) — one process, one Mac, no cloud dependency:

```
simply-stupid-trades/
├── app/
│   ├── gateway/        # BrokerAdapter protocol; moomoo_adapter.py (OpenD client)
│   ├── data/           # OpenD push handlers → event bus; bar builder; SQLite/Parquet store; backfill jobs
│   ├── strategy/       # Strategy protocol + atr_bracket.py, inventory_scalper.py; YAML configs
│   ├── risk/           # pre-trade checks, rate governor, kill switch, session clock
│   ├── oms/            # order state machine, client-order-ID registry, fills ledger, reconciliation
│   ├── backtest/       # event replayer, fee/slippage models, metrics, Monte Carlo
│   ├── nl/             # (Phase 5) Claude API → strategy YAML compiler + validator
│   └── ui/             # FastAPI + websocket dashboard (positions, PnL, controls, logs)
├── config/             # broker creds refs, strategy YAML, risk limits
└── PLAN.md
```

Every order flows `strategy → risk → oms → adapter`, every event flows `adapter → bus → (oms, strategy, ui, store)` — identical in backtest, paper, and live, so promotion between them is a config change, not a code change.

If the NL layer is built, use the Claude API with a current-generation model (Sonnet 5 for routine compilation; Fable 5 if compilation quality warrants it) — the compiler emits YAML that is schema-validated and human-reviewed before a strategy can be armed, mirroring Horizon's "pre-live strategy review."

---

## 7. Phased roadmap with gates

**Phase 0 — Account & verification (blocking research, ~days)**
Open/verify the moomoo account, install OpenD + `moomoo-api`, log into the paper environment. **Verify the open questions:** (a) fractional-share orders accepted via the API (place a 0.5-share paper order and observe); (b) moomoo's current PDT enforcement status post-June-2026 (industry phase-in runs to Oct 2027); (c) API quote entitlements and subscription quotas on *this* account (API rights differ from the app's); (d) paper-vs-live order-type parity and the no-extended-hours paper limitation; (e) OpenD keepalive on macOS (launchd agent, auto-reconnect). *Gate: paper environment streaming both target symbols with orders round-tripping.*

**Phase 1 — Data + read-only dashboard (~1 week)**
Stream quotes for the two target symbols (plus SPY as a benchmark), build 1-min bars, persist, render live dashboard. *Gate: a full trading day captured with no gaps/crashes; dashboard mirrors broker app quotes.*

**Phase 2 — Backtester + strategies (~1–2 weeks)**
Implement both starter strategies, fee/slippage models, pessimistic passive fills, metrics + Monte Carlo. *Gate: backtest of the ATR bracket reproduces hand-checked trades exactly; bracket edge quantified net of spread-crossing costs on both symbols.*

**Phase 3 — Paper trading (2–4+ weeks of market days)**
Full loop against broker paper: OMS, risk engine, reconciliation, kill-switch chaos drills (kill mid-fill, restart mid-session, feed drop). *Gate: ≥500 paper trades; expectancy net of modeled costs positive and stable for at least one strategy; zero unreconciled orders; every guardrail observed firing correctly.*

**Phase 4 — Live micro**
One strategy, hard caps: ≤$50/order, ≤3 concurrent positions, daily loss stop of a few dollars, auto-flat EOD, human-armed each morning. *Gate to continue: 4 weeks with infrastructure error rate ≈ 0 and results consistent with paper. Kill criterion: drawdown beyond the pre-set cap or any unexplained order/position mismatch → back to paper.*

**Phase 5 — Scale & polish**
Increase cadence within moomoo's rate limits, trial the inventory scalper in paper, then the NL→YAML builder and Monte Carlo dashboards for Horizon-parity UX. (A Webull adapter behind the same protocol is the escape hatch if order throughput ever binds.)

---

## 8. About the reference repo (open-trade-bot)

[rkang30/open-trade-bot](https://github.com/rkang30/open-trade-bot) was reviewed and **strays from the X post**, so per your instruction it is *not* used as an architectural reference: it is a once-daily (21:05 UTC, after close) TypeScript/Next.js bot deployed on Vercel cron with Upstash Redis, executing swing signals pulled from a third-party API (Picckles) — the opposite of a local, self-contained, high-frequency system (1 tick/day vs the post's 284 trades/hour; external signals vs own strategy logic; cloud vs local). Its only ideas retained here — paper-first defaults, a persistent trade ledger, a simple positions dashboard — were already in Horizon's feature set.

---

## 9. Sources

- X post: [x.com/RetroValix/status/2088744044226855035](https://x.com/RetroValix/status/2088744044226855035) (full text captured Aug 17, 2026, incl. long-form portion)
- Horizon: [horizon.trade](https://horizon.trade/), [horizon.trade/brokers](https://horizon.trade/brokers), [Finextra on Horizon-style no-code bots](https://www.finextra.com/blogposting/31979/how-to-build-a-no-code-ai-powered-algorithmic-trading-bot-with-tools-like-horizon-trade)
- moomoo: [OpenAPI intro](https://openapi.moomoo.com/moomoo-api-doc/en/), [place_order (rate limits, order types)](https://openapi.moomoo.com/moomoo-api-doc/en/trade/place-order.html), [quote rights & free US data QA](https://openapi.moomoo.com/moomoo-api-doc/en/qa/quote.html), [moomoo-api on PyPI](https://pypi.org/project/moomoo-api/), [moomoo US fractional disclosure](https://www.moomoo.com/us/support/topic4_481)
- Webull: [OpenAPI docs](https://developer.webull.com/apis/docs/), [stock order types](https://developer.webull.com/apis/docs/trade-api/stock/), [market-data subscription requirement](https://developer.webull.com/apis/docs/market-data-api/getting-started/), [rate limits](https://developer.webull.com/apis/docs/rate-limits), [open-api overview](https://www.webull.com/open-api), [paperTrade OpenAPI announcement (July 2026)](https://www.prnewswire.com/news-releases/webull-unveils-enhanced-paper-trading-experience-with-professional-grade-and-openapi-multi-asset-simulation-302830191.html)
- PDT elimination: [FINRA Regulatory Notice 26-10](https://www.finra.org/rules-guidance/notices/26-10), [SEC approval SR-FINRA-2025-017](https://www.sec.gov/files/rules/sro/finra/2026/34-105226.pdf), [E*TRADE summary](https://us.etrade.com/knowledge/library/margin/pattern-day-trading-rule-change)
- Polymarket US status: [Polymarket US / QCX DCM](https://polymarketexchange.com/), [CFTC approval coverage](https://www.thebulldog.law/polymarket-receives-cftc-approval-to-resume-us-operations-after-years-offshore), [2026 legal status](https://cloudaffi.com/us/guides/is-polymarket-legal)
- Reference repo: [rkang30/open-trade-bot](https://github.com/rkang30/open-trade-bot)
