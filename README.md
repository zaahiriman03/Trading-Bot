# Trading Bot — MT5 + Python + Claude Code

An algorithmic trading bot built with Python and MetaTrader 5, developed using Claude Code as the AI coding assistant. Designed for forex paper trading first, with a phased path to live deployment.

---

## Project goal

Build a fully automated trading bot that:
- Connects to MetaTrader 5 via the Python API
- Executes trades based on defined technical strategies (EMA crossover, RSI etc.)
- Logs every trade, error, and event to a local SQLite database
- Captures a screenshot of the MT5 chart at the moment of each trade entry
- Serves a live monitoring dashboard in the browser via Flask
- Runs 24/7 on a Windows VPS without requiring a terminal to be open

---

## Project status

| Phase | Status |
|---|---|
| Install Claude Code | Planned |
| Choose broker + MT5 setup | Planned |
| Scaffold project structure | Planned |
| Build data layer (MT5 Python API) | Planned |
| Write strategy logic | Planned |
| Backtest on historical data | Planned |
| Add risk controls | Planned |
| Build logging + monitoring dashboard | Planned |
| Paper trade (demo account, 4–8 weeks minimum) | Planned |
| Stress test + shadow run | Planned |
| Go live (small capital first) | Planned |

---

## Folder structure

```
trading-bot/
│
├── live.py              # Main bot — runs continuously, connects to MT5
├── strategy.py          # Entry/exit signal logic (EMA, RSI etc.)
├── broker.py            # MT5 connection, order placement, data feeds
├── risk.py              # Position sizing, stop-loss, daily loss halt
├── backtest.py          # Run strategy against historical OHLCV data
│
├── logger.py            # Shared logging module — writes to trades.db
├── trades.db            # SQLite database (auto-created on first run)
│
├── screenshot.py        # take_screenshot(trade_id) — saves PNG on trade entry
├── screenshots/         # trade_001.png, trade_002.png ...
│
├── dashboard.py         # Flask web server on port 5000
├── templates/
│   └── dashboard.html   # Monitoring dashboard — trade log, equity curve, errors
│
├── config.py            # Symbols, lot sizes, risk %, thresholds (no API keys)
├── .env                 # API keys and secrets — NEVER commit to Git
├── tests/
│   ├── test_strategy.py
│   └── test_risk.py
│
└── CLAUDE.md            # Claude Code context — tech stack, run commands
```

---

## Tech stack

| Component | Tool |
|---|---|
| AI coding assistant | Claude Code (Sonnet 4.6) |
| Trading platform | MetaTrader 5 |
| Broker | TBD — MT5-compatible (e.g. Pepperstone, IC Markets) |
| Language | Python 3.11+ |
| MT5 connection | `MetaTrader5` Python library |
| Async bot framework | `aiomql` |
| Database | SQLite via `sqlite3` (built-in) |
| Dashboard server | Flask |
| Screenshots | `mss` |
| Backtesting | MT5 Strategy Tester / `vectorbt` |
| Technical analysis | `pandas-ta` |
| Data | `pandas`, `numpy` |
| Testing | `pytest` |
| Process management | NSSM (paper trading on PC) → Windows VPS (live) |

---

## How to run

### 1. Install dependencies

```bash
pip install MetaTrader5 aiomql flask mss pandas numpy pandas-ta vectorbt pytest python-dotenv
```

### 2. Configure environment

Copy `.env.example` to `.env` and fill in your broker credentials:

```
MT5_LOGIN=your_account_number
MT5_PASSWORD=your_password
MT5_SERVER=your_broker_server
```

### 3. Run the bot (terminal 1)

```bash
python live.py
```

### 4. Run the dashboard (terminal 2)

```bash
python dashboard.py
```

Open `http://localhost:5000` in your browser.

### 5. Run backtests

```bash
python backtest.py
```

### 6. Run tests

```bash
pytest tests/
```

---

## Dashboard features

The monitoring dashboard at `localhost:5000` shows:

- **Equity curve** — account value plotted after every closed trade
- **Metric cards** — live equity, total P&L, win rate, error count
- **Trade log** — filterable table of all trades with entry/exit/pips/P&L/result
- **Trade screenshot** — MT5 chart image captured at entry with entry, exit, SL and TP marked
- **Error log** — colour-coded by severity (ERROR / WARN / INFO) with source file

---

## Risk controls

The following hard limits are enforced in `risk.py` before any order is placed:

- Maximum position size: **1–2% of account equity per trade**
- Daily loss limit: bot halts automatically if daily drawdown exceeds threshold
- Maximum concurrent open positions: defined in `config.py`
- Stop-loss required on every trade — no exceptions
- Spread filter: trades only execute below a maximum spread threshold

---

## Deployment plan

### Paper trading phase (months 1–4)

- Run on local Windows machine as a background Windows service (NSSM)
- MT5 demo account — live market data, no real money
- Minimum 4–8 weeks of paper trading before considering live deployment
- Monitor dashboard daily; investigate any anomalies immediately

### Live deployment (month 4+)

- Move to a **Windows VPS** (e.g. ForexVPS.net or Vultr) for guaranteed 24/7 uptime
- Start with 5–10% of intended capital for 2 weeks (micro live phase)
- Scale to 25–50% for 4 weeks if live results match paper trading
- Full capital only if both stages perform as expected

---

## Go-live checklist

Before deploying real money, every item below must be ticked:

- [ ] All order execution paths tested with paper trades
- [ ] Unit tests pass for strategy and risk modules
- [ ] Error handling covers: API timeout, connection loss, broker order rejection
- [ ] Hard daily loss limit tested and confirmed to halt the bot
- [ ] Manual kill switch tested — can stop the bot in under 30 seconds
- [ ] Bot running on VPS, not personal machine
- [ ] API keys stored in `.env`, not in code
- [ ] Live API key has trading permissions enabled (was read-only during development)
- [ ] Screenshot capture confirmed working on VPS display
- [ ] Dashboard accessible remotely or via VPN
- [ ] Financial advisor consulted before deploying capital

---

## Important disclaimers

- This bot is built for **personal use only** — trading on behalf of others requires FCA authorisation in the UK
- Past backtest or paper trading performance does **not** guarantee live results
- Slippage, spread costs, and latency are always worse in live trading than in simulation
- Keep records of all trades for HMRC purposes — profits may be subject to Capital Gains Tax or Income Tax depending on trading frequency and intent
- Never deploy capital you cannot afford to lose

---

## Resources

- [Claude Code documentation](https://docs.claude.com/en/docs/claude-code/overview)
- [MetaTrader5 Python library](https://pypi.org/project/MetaTrader5/)
- [aiomql framework](https://pypi.org/project/aiomql/)
- [Flask documentation](https://flask.palletsprojects.com/)
- [vectorbt backtesting](https://vectorbt.dev/)

---

## Built with

[Claude Code](https://claude.ai) — Anthropic's AI coding assistant
