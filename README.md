# Uncle Tony 🤖📈

**A Telegram crypto assistant that gives you live market analysis and AI chat, right in your chat app.**

Ask Uncle Tony about a coin and he pulls live market data from OKX, runs it through his own rule-based analysis engine, and replies with a full report: trend, key price levels, risk, possible scenarios and a suggested trading plan. Give him a hyped price claim and he checks the maths. Ask him anything else and he answers through an AI model.

He also works in the background: market alerts and briefs, portfolio alerts, a health heartbeat, and a daily X post that an AI critic reviews before it reaches the owner for approval.

<p align="center"><img src="docs/screenshot.png" alt="Uncle Tony in Telegram" width="420"></p>

> ⚠️ **Not financial advice.** This is a learning and showcase project. Do your own research before trading.

---

## What it can do

| Message | What you get |
|---|---|
| `/price BTC` | Current price, 24h change, bid and ask |
| `/analysis ETH` | Visual analysis card: verdict, momentum, price ladder, scenarios, plan |
| `/intelligence SOL` | Market intelligence dashboard |
| `/tactical BTC` | Pure rule-based analysis, no AI used |
| `/analyze BTC` | Report from the AnalysisObject pipeline |
| `/check AVAX 100B` | **Reality Check** of a price claim (also `$20` or `10x`), with the maths done in code |
| `What do you think about BTC?` | Spots the coin in your message and analyses it |
| `hello` or any question | An AI chat reply |
| `/scan` | Scans the watchlist now and sends a market brief |
| `/status` | Health report: is the bot, scanner and Telegram link working? |
| `/portfolio` | Your OKX holdings with profit/loss (owner only, read-only) |
| `/ledger` | Hype ledger: how past claims turned out after 30 and 90 days (owner only) |
| `/xpost` | Today's X post draft for review (owner only) |
| `/redo shorter hook` | Rewrites the waiting X draft using your note (owner only) |
| `/clear` | Clears the conversation memory |
| `/help` | Shows the command menu |

Supported coins include BTC, ETH, SOL, XRP, DOGE, ADA, BNB, AVAX, TON, LINK, SUI, PEPE and more.

### Reality Check and the hype ledger
Someone says "AVAX to $100 billion". `/check AVAX 100B` works out what that would really mean: the implied price and market cap, the rank it would need today, which coins it would have to pass, the effect of coins still to be issued, and how the target compares with the past year and the all-time high. **The maths runs in code, so the numbers can't be invented**, and no AI is needed. It never calls a target "impossible" or "guaranteed", and it never says buy or sell.

Every check is saved to the **hype ledger**. After 30 and 90 days, `/ledger` compares each claim with what actually happened. Over time this builds a dataset of which kinds of claims tend to come true. Only the claim and public market data are stored, with no chat IDs or usernames.

### Runs on its own
- **Market scanner:** watches a list of coins in the background, sends a setup alert when the opportunity score is high (no repeats within 4 hours), and sends a morning and evening market brief.
- **Portfolio awareness:** reads your OKX spot balances (never places orders), adds "your position" to analysis, and sends break-even and drawdown alerts. Only the owner's chat can see portfolio data.
- **Heartbeat:** sends "back online" after a restart and a daily check-in, and a watchdog warns once if the scanner or Telegram link stalls. It never fails silently.

### Daily X post, with a self-improving review loop
Each evening Uncle Tony drafts a post for X. The topic changes through the week: a Reality Check on a trending top-100 coin, recovery maths, AI and agents, token dilution, hype review, data governance, and a debate question. Each draft comes with a 1200×675 image card.

Before you see a draft, it goes through **Loop 1**, built with LangGraph:
1. **Guard:** at most 280 characters, no links or hashtags, no hype or fear words, and every number and $TICKER must come from the real market data.
2. **Critic:** an AI scores the draft from 0 to 10 against a rubric.
3. **Revise:** drafts scoring below 8 are rewritten, up to 3 times.
4. **Owner review:** you get the card with ✅ Approve, 🔁 Redo or ✖ Skip.

**Nothing is posted without your approval.** AI use is capped each day, and if the AI fails you still get the plain draft. Without X API keys, it runs in preview mode and Approve gives you a one-tap "Post on X" button.

### What goes into a report
- **Live data:** price, 24h high and low, volume, funding rate and open interest from OKX
- **Indicators:** RSI, EMA20 and EMA50, trend direction
- **Key levels:** support and resistance
- **Scenarios:** bullish, bearish and sideways probabilities
- **Risk and opportunity:** a risk level and an opportunity score out of 100, each with its reasons
- **Trading plan:** a suggested action such as BUY, SELL or WAIT, with stop loss and take profit when there's a setup

## How it works

```mermaid
flowchart LR
    U[You on Telegram] --> B[bot.py<br/>polls Telegram]
    B --> R[Command router]
    R -->|coin mentioned| A[Analysis engines]
    A --> O[(OKX live<br/>market data)]
    A --> N[Report writer]
    R -->|general chat| AI[OpenRouter<br/>AI model]
    N --> B
    AI --> B
    B --> U
```

1. **`bot.py`** checks Telegram for new messages every few seconds.
2. The **command router** (`core/command_router.py`) decides what kind of message it is.
3. For coins, the **analysis engines** (`services/`) fetch live OKX data and compute indicators, probabilities and a decision. Then the **local narrator** writes the report.
4. For general chat, the bot sends the conversation to an **AI model through OpenRouter** (`core/backends.py`).

**Built so it never goes silent.** The analysis is rule-based code, so it works even if the AI is down. If the free AI models fail, a paid DeepSeek fallback can be used, and if that fails too, the bot still sends a helpful reply. If one piece of market data is missing, the report is built from the rest.

**Calm by design.** Every message is factual and neutral. It uses no fear or greed words, no alarm colours, no urgency and no buy or sell advice. The information comes first, and the reader decides.

## Tech stack

- **Python 3.12**, using `requests` and `python-dotenv`
- **Telegram Bot API**, with long polling, so no web server is needed
- **OKX** public market data through the [OKX CLI](https://www.npmjs.com/package/@okx_ai/okx-trade-cli), with no OKX account needed
- **OpenRouter** for AI chat, using free models with automatic fallback, plus optional **DeepSeek**
- **LangGraph** (with a SQLite checkpoint) for the X draft review loop, so paused reviews survive restarts
- **Pillow** for the analysis and X post image cards
- **CoinGecko** trending data to pick the daily coin
- **systemd** to run the bot in the background on Linux (hosted on Oracle Cloud)
- **pytest** for the test suite (277 tests)

## Run it yourself

### 1. What you need
- Python 3.12+ and Node.js (for the OKX CLI)
- A Telegram bot token: message [@BotFather](https://t.me/BotFather) on Telegram and send `/newbot`
- An OpenRouter API key: create one at [openrouter.ai/settings/keys](https://openrouter.ai/settings/keys). Free models cost nothing.

### 2. Install
```bash
git clone https://github.com/UncleTony01/telegram-agent.git
cd telegram-agent
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
npm install -g @okx_ai/okx-trade-cli
```

### 3. Configure
```bash
cp .env.example .env
```
Then open `.env` and fill in your values. `.env` holds your secrets, and git is set up never to upload it.

To find your `CHAT_ID`, send your bot a message, then open `https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates` in a browser and look for `"chat":{"id": ...}`.

### 4. Run
```bash
python bot.py
```

### 5. Keep it running in the background (Linux)
```bash
mkdir -p ~/.config/systemd/user
cp deploy/uncle-tony.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now uncle-tony
loginctl enable-linger "$USER"   # start at boot, even before you log in
```
Useful commands:
```bash
systemctl --user status uncle-tony     # is it running?
journalctl --user -u uncle-tony -f     # watch the live log
systemctl --user restart uncle-tony    # restart after changing .env
```

### Run the tests
```bash
python -m pytest -q
```

## Project structure

```
telegram-agent/
├── bot.py               # Entry point: Telegram polling loop
├── config.py            # Loads settings from .env
├── core/                # Command router, AI backends, prompts, analysis pipeline
├── handlers/            # Chat message handling and fallbacks
├── services/            # Market data (OKX), analysis engines, report cards, Reality Check,
│                        # hype ledger, scanner, portfolio, heartbeat, X post loop
├── memory/              # Per-chat conversation memory
├── utils/               # Logging and chat access filter
├── deploy/              # systemd service file
├── docs/                # Architecture notes and roadmap
└── tests/               # pytest test suite
```

## Roadmap

- [x] Automatic market scanner alerts (setup alerts, 8am/8pm briefs, `/scan`)
- [x] Cloud hosting so it stays online 24/7 (Oracle Cloud)
- [x] Read-only OKX portfolio with position alerts, private to the owner
- [x] Heartbeat, watchdog and `/status`
- [x] Reality Check (`/check`) and hype ledger (`/ledger`)
- [x] Daily X draft with image card, weekly content mix and a self-improving review loop
- [ ] Paid Reality Check API using x402 (USDC micro-payments), already working on a test network
- [ ] Keep conversation memory after a restart
- [ ] Watchlist command

## Author

**Anthony Muthoka** ([UncleTony01](https://github.com/UncleTony01))
