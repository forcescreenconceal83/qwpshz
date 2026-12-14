> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# Claude Trading Skills

A complete day-trading desk for Claude Code, packaged as 11 skills. Claude scans the market, reads the news, times the entry, sets the stop and target, replays the trade 10,000 times, sizes it to your budget, checks it against your risk rules, and only then shows you an order ticket. **Nothing ever reaches a broker without your approval, and it trades on paper by default.**

> Not financial advice. Most people who day trade lose money. These skills help you stick to your own rules; they don't find winning trades for you.

## The pipeline

```
scanner → news → entry → exit → timemachine → budget → risk → broker
                                                   alerts watch it all
```

| Skill | What it does | Say |
| --- | --- | --- |
| `trader-scanner` | Scans every US stock for setups: opening-range breakouts, bull flags, 20-day highs, oversold bounces. Writes your watchlist. | "scan the market", "find me setups" |
| `trader-news` | Headlines and SEC 8-K filings for every stock you watch. Only what's new, tagged (earnings, analyst, deal, halt...). | "any news on TSLA", "morning briefing" |
| `trader-entry` | Watches bar by bar and calls the entry when a candle closes above the opening range or your level. | "tell me when to get in" |
| `trader-exit` | Sets the stop and the target *before* you enter (2R by default) and refuses bad ones. | "set my stop and target" |
| `trader-timemachine` | Replays the trade 10,000 times from real 5-minute bars, plus every past time the setup fired. Odds of target vs stop. | "run the time machine" |
| `trader-budget` | Sizes the position to your budget and max loss per trade. Writes one bracket order. | "how many shares", "I only want to risk $50" |
| `trader-risk` | Blocks anything over your limits: no stop, too much risk, daily loss limit, too many trades, outside hours. | "risk check", "can I take this trade" |
| `trader-broker` | Shows the order as a plain ticket and sends it to Alpaca (paper by default) only after your yes. | "place the order", "flatten" |
| `trader-alerts` | Rings when price hits your stop, target, a level, or the opening bell. Knows NYSE hours and holidays. | "alert me when TSLA hits 250" |
| `trader-analyst` | Reads earnings straight from SEC EDGAR: revenue, margins, EPS, quarter vs a year ago. | "how did Tesla's earnings look" |
| `trader-pelosi` | Tracks the stock trades members of Congress disclose (House PTR filings) and flags ones in stocks you hold. | "what is Pelosi buying" |

## Install

You'll need [Claude Code](https://claude.com/claude-code) and Python 3.9+. All market data is free (Yahoo, Stooq, Nasdaq Trader, SEC EDGAR); no API key needed until you connect a broker.

**macOS / Linux**

```bash
git clone https://github.com/deonmenezes/claude-trading-skills
cp -r claude-trading-skills/skills/* ~/.claude/skills/
```

**Windows (PowerShell)**

```powershell
git clone https://github.com/deonmenezes/claude-trading-skills
Copy-Item -Recurse claude-trading-skills\skills\* $HOME\.claude\skills\
```

Restart Claude Code, then say **"set my rules"** (below), then **"scan the market"**.

> **Windows:** if `python3` opens the Microsoft Store or says "Python was not found", that's Windows' placeholder. Claude will use `python` instead; each skill says so too. To fix it for good, turn off the `python3.exe` alias in Settings > Apps > Advanced app settings > App execution aliases.

## Set your rules first
The sizing and risk skills need your limits before they'll size anything. Say **"set my rules"** and give Claude your budget, max loss per trade, daily loss limit and trades per day, or start from the example (a $5,000 budget risking $50 a trade):

```bash
mkdir -p trader && cp ~/.claude/skills/trader-budget/config.example.json trader/config.json
```

Everything the skills write goes into a `trader/` folder in whatever project you run Claude in: the config, the watchlist, the plan, the orders.

SEC EDGAR asks every client to identify itself: put your own name and email in `sec_user_agent` in that config to get SEC filings in `trader-news` and `trader-analyst`.

## Reading the output

Every script ends with a plain sentence saying what happened and what to run next. Exit code 1 doesn't mean it crashed. It means "nothing yet": no chart matched, no news since the last check, the entry hasn't triggered, or a plan was refused with the reason printed.

## Connecting a broker (optional)

`trader-broker` uses Alpaca's official MCP server. Start with **paper trading**. Your API keys go in environment variables in your Claude Desktop config (see `skills/trader-broker/claude_desktop_config.example.json`), never in chat. Set order tools to "Needs approval" so Claude asks every time.

## License

MIT


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
