<p align="center">
  <img src="fireball-icon.png" alt="FireBall MT5 logo" width="180">
</p>

# 🔥 FireBall MT5

**An algorithmic trading bot for gold (XAUUSD) on MetaTrader 5.**
A personal project designed, built and tested by **Kittanan Mongkolhattee** (RaY_s_Kan).

> The source code is private. This repository is a showcase: what the bot does, how it is put together, and how it has been tested.

---

## What it does

FireBall watches the gold market around the clock, decides whether conditions suit one of its strategies, and places and manages trades on its own, with risk limits that it enforces on every trade.

- Trades **XAUUSD** on **MetaTrader 5**
- Runs **24/7 unattended** on a Windows machine, trading while the market is open (Monday to Friday) and handling weekends and holidays on its own
- Has a **bilingual (Thai/English) desktop app** for live monitoring, settings and trade statistics
- Sends **alerts to Telegram** and on-screen pop-ups for anything important

## Download and quick start

1. Install **MetaTrader 5**, log in to your account (start with a demo account) and turn on **Algo Trading**.
2. Download `FireBall_MT5.exe` from the [Releases page](https://github.com/Mkittanan/FireBall-MT5/releases) and put it in its own folder.
3. Run it. If Windows SmartScreen appears, click **More info → Run anyway**.
4. Log in with your MT5 account in the header, set your risk and press **CONFIRM**.
5. Press **START**.

📖 Full installation and setup steps are in the **[User Guide](GUIDE.md)**.

## How it fits together

```mermaid
flowchart TD
    MT5["MetaTrader 5<br/>prices and orders"] -->|market data| CORE["FireBall core<br/>(Python)"]
    CORE --> REG["Regime detection"]
    REG --> STRAT["Strategies for<br/>the current regime"]
    STRAT --> FILT["Entry filters"]
    FILT --> RISK["Risk checks and<br/>position sizing"]
    RISK -->|orders| MT5
    CORE --> GUI["Desktop app"]
    CORE --> TG["Telegram alerts"]
    CORE --> LOG["Logs and trade records"]
```

## How it decides

Before any entry, the bot reads the market into one of four regimes:

| Regime | What it means |
|---|---|
| **Trend** | Price is moving with clear direction and strength |
| **Range** | Price is moving sideways between clear limits |
| **Squeeze** | Volatility has compressed and a breakout may follow |
| **Neutral** | Conditions are mixed, so the bot mostly stays out |

Each regime has its own setups:

| Setup | Regime | Idea |
|---|---|---|
| **Trend Align** | Trend | Joins an established trend once fast and slow moving averages line up on two timeframes |
| **Pullback** | Trend | Waits for price to dip back into the trend and reclaim it, then rejoins the move |
| **BB Breakout** | Trend | Enters when price closes outside its Bollinger Band in the direction of the trend |
| **Range Bounce** | Range | Fades price at the edge of the range once momentum turns |
| **Range Divergence** | Range | Looks for momentum divergence as price tests the edge of the range |
| **Range Mid** | Range | Trades a retest and reclaim of the middle of the range |
| **Squeeze Expand** | Squeeze | Catches the burst of momentum as a squeeze starts to open up |
| **Squeeze Breakout** | Squeeze | Enters as the squeeze ends, in the direction price breaks out of the bands |
| **EMA Ribbon** | Your choice | A separate fast-timeframe system that fires when a ribbon of moving averages newly lines up |

Every setup can be switched on or off in the app, so you decide which ones trade. Only setups built for the current regime can fire, and a stack of entry filters then checks the signal again (higher-timeframe direction, trading hours, volatility, spread and more) before an order is sent.

## Risk management

- **Position sizing by % risk:** every lot size is calculated from account equity and the stop-loss distance
- **Daily loss kill switch:** stops new entries for the day once a loss limit is reached
- **Equity protection:** closes everything and halts if drawdown from peak passes a set threshold
- **Dynamic trailing stop:** locks in profit once a trade has moved far enough
- **Volatility and spread guards:** skip entries when the market is too wild or too expensive to trade

## Built to run on its own

- Weekend and market-holiday awareness, with alerts before major scheduled events
- Watchdog checks for stale data, broker clock drift and missed updates
- Every signal, block and trade is logged, so each decision can be reviewed afterwards
- **Weekend rules:** no new entries from Friday midday (Thai time), and the bot closes its own positions before the Friday close to avoid weekend fees
- **Stop & Reverse:** when the market flips direction, opposing positions are closed before the bot considers new ones
- **Dead-man alert:** an optional outside ping service warns you if the bot goes silent, plus reminders before Windows Update can restart the PC
- **Safe settings changes:** nothing takes effect until you press CONFIRM, and every change is logged with a timestamp
- An automated test suite runs before every build

## Security and privacy

- MT5 password and Telegram token are encrypted with Windows DPAPI and never leave your computer
- Each MT5 account keeps its own data folder, so switching accounts never mixes records
- Secrets never appear in logs or Telegram messages

## Tech stack

`Python` · `MetaTrader 5 Python API` · `pytest` · `Telegram Bot API` · desktop GUI · Windows build pipeline

## Testing journey

The bot has gone through staged testing before every step up:

| Phase | Period | Status |
|---|---|---|
| Forward test 1 | Apr 2026 | ✅ Passed |
| Forward test 2 | May 2026 | ✅ Passed |
| Live test on a demo account (forward test 3, logic check) | May – Dec 2026 | ✅ Completed |
| Live test on a real account (to measure real swap and commission costs) | Dec 2026 – now | 🟢 Running |

Alongside this, the full strategy was backtested over a year of real tick data (see [Backtest](#backtest-one-year-on-real-ticks) below).

## Backtest: one year on real ticks

To see how the bot would have handled a full year, its trading logic was rebuilt as a test version and run in the **MetaTrader 5 Strategy Tester** on **100% real ticks**. The same year was run twice: once **without** and once **with** the stalled-trend filter added in v3.4.2 ([explained below](#the-stalled-trend-filter-live-since-18-dec-2026)). The live account runs with the filter on.

| Setting | Value |
|---|---|
| Data | 100% real ticks (93 million ticks) |
| Period | 1 Jan – 15 Dec 2026 |
| Symbol | XAUUSD (gold) |
| Starting capital | $3,000 |
| Risk | 1% of equity per trade (position size grows and shrinks with the account) |

**Does the backtest behave like the real bot?** Its trades were checked against the live bot's own trade log from another machine: **99.89% of entries matched** the trades the bot actually took.

![Backtest balance with the stalled-trend filter off and on, 1 Jan – 15 Dec 2026, starting at $3,000](backtest-V3.4.2.png)

| Result | v3.4.1 (filter off) | v3.4.2 (filter on, live) |
|---|---|---|
| Trades | 1,943 | 1,401 |
| Ending balance | $19,616 | $39,531 |
| Profit factor | 1.20 | 1.37 |
| Win rate | 44.9% (average win $113, average loss $77) | 48.6% (average win $198, average loss $137) |
| Total result (R = amount risked per trade) | +228.9R | +288.9R |
| Maximum drawdown | 38.0R (32.4%) | 30.9R (27.1%) |
| Worst day / worst week | −12.8R / −23.8R | −9.0R / −18.3R |
| Losing months | 5 of 12 | 1 of 12 |
| Longest losing streak | 19 trades | 19 trades |

With the filter on, the result in R was better in 9 of the 12 months.

### How the year went (filter on)

- **January was the hardest month.** The account fell to **$2,473 on 16 January**, 18% below where it started and 27% below its early-January high. This was the worst point of the year.
- **February–July:** a slow, steady climb; every month finished up, reaching **$10,304** by the end of July.
- **August–September:** strong trending months took it to **$26,799**.
- **October:** mostly flat.
- **November:** the best month, ending at **$45,201**. The peak was **$46,619 on 4 December**.
- **First half of December:** the largest dollar drop of the year, about 16%, finishing at **$39,531** on 15 December.

The bot wins a little under half its trades. It makes money because its winners are larger than its losers, and it has to sit through long losing streaks (up to 19 in a row) to get there.

### The stalled-trend filter (live since 18 Dec 2026)

Looking back over the year, most of the drawdown came from one place: **EMA Ribbon trades taken during trends**. This filter screens those trades.

**What it skips.** When the market is trending, the bot looks at the last 24 closed hourly bars and finds the extreme on the trade's side: the highest high for a buy, the lowest low for a sell. If that extreme was set **2 to 16 hours ago**, the trend has made its push and then stalled. A new Ribbon signal at that point is usually a late entry into a move that is running out, so the bot skips it. Ribbon trades in other market conditions, and all the other setups, are not affected.

**Why it adds profit.**
- **The skipped trades were the weak ones.** Trades the filter skips reached +1R (a gain equal to the amount risked) before −1R only **45%** of the time. Trend trades it keeps did so **54%** of the time.
- **Together they lost money.** The 554 skipped trend trades lost **57R** combined over the year.
- **Fewer losing trades pile up.** Without them, fewer losing positions build up on the same side while a trend stalls, which is where the deepest drawdowns came from.

**How it was chosen.** The rule was found using January–June data only, then checked on July–December, where it held for both buys and sells.

> ⚠️ **Read this with care.** The live settings (risk %, trailing stop and the stalled-trend filter) were chosen using this same 2026 data, so this is an **in-sample** result and is likely better than what live trading will deliver. The filter's own gain is not proven yet: the 95% range for the improvement runs from −10R to +134R, so part of it could still be luck, and the live account is what will show whether it holds. Real trading also has slippage and changing spreads, and the outcome depends heavily on compounding. Falling more than a quarter from a high in the first weeks, as the test did, is exactly what a real account could go through too. A backtest is not a promise of future results.

## What I learned

- **Let the results decide what stays.** After reviewing the full record of every setup, each one was kept, tuned or switched off based on its results, not on how good it looked on paper.
- **One setting can hide a real cost.** The trailing stop used a single number for both when to start trailing and how far to trail. That meant every trade handed back a fixed slice of profit. Splitting it into two settings fixed a problem that was invisible from reading the code alone.
- **Safety rules can have blind spots.** A guard meant to stop the bot trading against itself only blocked one direction, so it could keep adding to a losing side. Logging every blocked signal, instead of throwing it away, is what made that visible.
- **Size risk for the worst path, not the average one.** The backtest fell 27% from its early high within its first weeks. Replaying a year of trading days in random order many times showed that at 2% risk per trade, a drawdown deeper than 50% happened in 88% of runs, against 20% at 1%. The live account uses 1%.

## How it is developed

- **500+ commits** since the first version, with a versioned changelog for every release
- Changes are **measured, not guessed**: strategies and filters are kept, tuned or switched off based on their recorded results
- Several **full-system audits** covering execution safety, data freshness, logging and security
- Built with **AI pair-programming** (Claude) for coding, testing and documentation; the trading ideas, test plans and every release decision are mine

---

## Disclaimer

FireBall is a personal engineering project. Nothing here is financial advice, and the bot is free to download and provided as-is, with no warranty; it is not sold or offered as a signal service. Trading carries a high risk of loss.

## Contact

**Kittanan Mongkolhattee** · [LinkedIn](https://www.linkedin.com/in/kittanan1996)
