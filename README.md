# Vivek Gupta

**Chartered Accountant. Passed all three CFA levels on the first attempt. I build finance and automation systems with AI.**

I have 5+ years across investment banking, corporate finance and audit: financial models and valuations for transactions, investor reporting and fundraising support at a venture-backed company where I led the finance team, and statutory, tax and special audits before that.

In September 2026 I started building software with Claude Code. I am not a career engineer. I write the specification, set the rules and the acceptance tests, review what gets built and decide what ships. Everything below was built that way in about three months.

**Open to remote roles** in strategy and finance, FP&A, financial modelling and finance automation.
[LinkedIn](https://www.linkedin.com/in/cavivek-gupta)

## Finance projects

### [Order-to-cash tracker](https://github.com/cavivekgupta23-art/order-to-cash-tracker): receivables and collections on one page

<a href="https://cavivekgupta23-art.github.io/order-to-cash-tracker/"><img src="https://raw.githubusercontent.com/cavivekgupta23-art/order-to-cash-tracker/main/docs/img/overview.png" width="720" alt="Order-to-cash tracker overview"></a>

A receivables and workflow tracker for a B2B services company, built as a case study for a CFO's-office role. **[Open the live demo](https://cavivekgupta23-art.github.io/order-to-cash-tracker/)** (sample data).

- Follows every order through nine steps, from signed order and NDA to invoice, customer query, revenue posting, due-date check and follow-up, with a live count at each step.
- Ageing by customer, due against collected by month, an action queue with an owner and a date for every overdue invoice, and a full follow-up log.
- Controls built in: no invoice before the NDA is signed, billing above order value is flagged, and revenue on a queried invoice is held back from posting.
- Customers are rated good, slow or bad payers from written rules that finance can change without touching code.
- Only raw records go in. Every figure on the page is calculated from them.

JavaScript, D3.

### [The Survivor Bot](https://github.com/cavivekgupta23-art/survivor-trading-bot): a trading system built around risk

<a href="https://github.com/cavivekgupta23-art/survivor-trading-bot"><img src="https://raw.githubusercontent.com/cavivekgupta23-art/survivor-trading-bot/main/docs/img/dashboard.png" width="720" alt="The Survivor Bot dashboard in paper mode"></a>

A rule-based crypto trading system for a 100 USDT account, with one job: survive first, grow second.

- Position size comes from the stop distance and a per-strategy risk budget. Stops live on the exchange. A daily loss cap and a drawdown halt sit above every strategy.
- New strategies trade on paper inside the live engine before they get real money.
- Research is pre-registered: rules, costs and pass marks are committed before any result is computed. One study tested six new setup families on 662 markets and reported **0 pass, 103 fail**. That result is published too.
- Backtester with fees, slippage and lot minimums. The 4-hour trend strategy re-run on 5 Dec 2026: +137% over about four years, 22.9% maximum drawdown, profit factor 1.47, 238 trades.
- A live dashboard drawn as a house the bot walks around in, in 2D and 3D.

Python, SQLite, Three.js, GitHub Actions. 450+ commits in the private repository.

### [Zukunft Trading](https://github.com/cavivekgupta23-art/zukunft-trading): a trading tool that backtests live before every trade

An automated Binance Futures trading tool that I built in November 2026. A client connects a trade-only API key and the tool trades on their behalf.

- **Live backtest on every trade.** Most bots apply one preset strategy all the time. This tool backtests its library of about 23 strategies at the moment of each trade, for each client, ranks them and uses the best one.
- Strict capital-preservation rules and trade rules for specific market movements sit above the ranking, so "no trade" is an allowed answer.
- Client funds stay in the client's own Binance account, with withdrawals disabled on the API key.

[zukunfttrading.com](https://www.zukunfttrading.com/). No promise of profit or loss.

## Other builds

### [Ducks in Hiding](https://github.com/cavivekgupta23-art/ducks-in-hiding): an Android game, from empty folder to Google Play testing in three weeks

<a href="https://github.com/cavivekgupta23-art/ducks-in-hiding"><img src="https://raw.githubusercontent.com/cavivekgupta23-art/ducks-in-hiding/main/docs/screens/feature.jpg" width="720" alt="Ducks in Hiding"></a>

A hidden-object game: ten ducks hide in every photo.

- 100 levels, 30 kinds of tricky duck, a daily hunt, ads and in-app purchases.
- Every level is data, and every level is proven finishable by a script that plays it to the end through the real touch code.
- A photo pipeline that takes only public-domain and CC0 pictures and records the source of each one.

TypeScript, Vite, Capacitor, AdMob, Google Play Billing.

### [Candle Run](https://github.com/cavivekgupta23-art/candle-run): the Bitcoin chart as a platform game

<a href="https://candle-run-8rz.pages.dev"><img src="https://raw.githubusercontent.com/cavivekgupta23-art/candle-run/main/docs/preview.jpg" width="360" alt="Candle Run"></a>

A free browser game where the level is the real Bitcoin daily chart: candle bodies are platforms, wicks are spikes, and real news events pause the run and light up the candles they moved. **[Play it](https://candle-run-8rz.pages.dev)** (works on phones).

Three.js, Cloudflare Pages.

### [Creator content audit](https://github.com/cavivekgupta23-art/creator-content-audit): analytics that admits what it cannot know

A data audit of a small channel's first 55 YouTube Shorts and 48 Instagram reels.

- Every finding carries a confidence label, and an independent verifier re-derived the headline numbers before a finding could be called checked.
- It found that YouTube and Instagram reward opposite topics for the same video (34 matched pairs), and that the pipeline's own pre-publish quality score predicted nothing.

Python, pandas, YouTube Data and Analytics APIs.

## How I work

- **Rules before results.** Pass marks are written down before a test runs, and a failed idea is recorded as a failure.
- **Risk first.** In trading, in a game's ad setup or in a data report, I ask what can go wrong before I ask what can go right.
- **Checked, then shipped.** Changes carry tests. Claims carry their evidence and their confidence.
- **Plain English.** Specifications, reports and code comments are written so that a non-engineer can follow them.

## Skills

| Finance | Tools | AI and automation |
|---|---|---|
| Financial modelling (DCF, comparables, LBO), valuation, investor reporting and MIS, order-to-cash and receivables, budgeting and forecasting, costing, audit and tax | Advanced Excel and VBA, Power BI, Git and GitHub, Tally, SAP | Claude Code, multi-agent workflows, test-driven specification, data collection and analysis pipelines |
