<p align="center">
  <img src="fireball-icon.png" alt="FireBall MT5 logo" width="160">
</p>

<h1 align="center">FireBall MT5: Automated Gold Trading for MetaTrader 5</h1>

<p align="center">
  <b>Reads the market, picks a setup that fits, and manages the risk on every trade</b>
</p>

<p align="center">
  <a href="https://github.com/Mkittanan/FireBall-MT5/releases"><img src="https://img.shields.io/github/v/release/Mkittanan/FireBall-MT5?style=flat&label=Release&color=ff5722" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=flat" alt="Windows">
  <img src="https://img.shields.io/badge/MetaTrader-5-1f6feb?style=flat" alt="MetaTrader 5">
  <img src="https://img.shields.io/badge/Python-3.14-3776AB?style=flat&logo=python&logoColor=white" alt="Python 3.14">
  <img src="https://img.shields.io/badge/Symbol-XAUUSD-d4a017?style=flat" alt="XAUUSD">
  <img src="https://img.shields.io/badge/Source-Private-555555?style=flat" alt="Private source">
</p>

<p align="center">
  <a href="#news">News</a> &nbsp;&middot;&nbsp;
  <a href="#key-features">Features</a> &nbsp;&middot;&nbsp;
  <a href="#app-tour">App Tour</a> &nbsp;&middot;&nbsp;
  <a href="#quick-start">Quick Start</a> &nbsp;&middot;&nbsp;
  <a href="#how-it-decides">Strategies</a> &nbsp;&middot;&nbsp;
  <a href="#backtest-2026-on-real-ticks">Backtest</a> &nbsp;&middot;&nbsp;
  <a href="#roadmap">Roadmap</a> &nbsp;&middot;&nbsp;
  <a href="GUIDE.md">User Guide</a> &nbsp;&middot;&nbsp;
  <a href="https://github.com/Mkittanan/FireBall-MT5/releases">Download</a>
</p>

<p align="center">
  <img src="assets/app-home.png" alt="FireBall MT5 home page with sample data: market regime, daily and weekly results, active setups and open positions" width="900">
  <br>
  <sub>The home page, shown with made-up sample data. No real account or results appear in any app screenshot here.</sub>
</p>

A personal project designed, built and tested by **Kittanan Mongkolhattee** (RaY_s_Kan).

> The source code is private. This repository is a showcase: what the bot does, how it is put together, and how it has been tested. The Windows app is free to [download](https://github.com/Mkittanan/FireBall-MT5/releases).

## News

- **2026-12-25: v3.5.3 released.** Adds a tenth setup, **Asian Breakout**, and a MULTI tab for setups that work in more than one market regime. Asian Breakout is off by default and still being tested. With it off, the bot trades the same as v3.4.2.
- **2026-12-18: Stalled-trend filter (v3.4.2).** A new [filter](#the-stalled-trend-filter-live-since-18-dec-2026) for EMA Ribbon. It is off by default in the download and on in the live account.
- **2026-12-04: Moved to a real account.** The demo phase finished, and live testing now measures real swap and commission costs.

<details>
<summary>Earlier news</summary>

- **2026-12-08: Simpler settings (v3.4.0).** Fourteen rarely changed thresholds are now fixed in the program, and the remaining settings sit next to the setups that use them.
- **2026-12-04: Windows Update reminders (v3.3.23).** The bot warns you before an update can restart the PC.
- **2026-12-02: Settings need confirming (v3.3.19).** Nothing changes until you press CONFIRM, and every change is logged.
- **2026-11-23: Weekend rules and event alerts (v3.3.10).** Optional Friday cut-off and weekend close, plus alerts before major events.
- **2026-10-31: Calendar page (v3.2.0).** Daily profit and loss next to high-impact US news.
- **2026-10-22: New desktop app design (v3.0.0).**

</details>

## Key features

<table>
<tr>
<td width="50%" valign="top">

### 🧭 Reads the market first

Sorts conditions into trend, range, squeeze or neutral, then uses the setups that suit them. Ten setups, each with its own on/off switch.

</td>
<td width="50%" valign="top">

### 🛡️ Risk on every trade

Sizes each position from account equity and stop-loss distance, with optional trailing stop, daily loss stop and drawdown protection.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🤖 Built to run unattended

Handles weekends and holidays, watches for stale data, and sends Telegram alerts. The desktop app works in Thai and English.

</td>
<td width="50%" valign="top">

### 🔬 Tested on real ticks

Backtested on 93 million real ticks from 2026: **+288.9R with a 30.9R (27.1%) maximum drawdown**. This is an in-sample result; [read the limits](#backtest-2026-on-real-ticks).

</td>
</tr>
</table>

## App tour

All screens below use sample data.

**Trades:** open positions with live stop-loss levels, and a count of why signals were blocked today.

<img src="assets/app-trades.png" alt="Trades page with sample positions and block reasons" width="900">

**Calendar:** profit and loss per day and week, next to high-impact US news and holidays.

<img src="assets/app-calendar.png" alt="Calendar page with sample daily results and economic news" width="900">

**Settings:** risk settings on the left, the EMA Ribbon settings in the MULTI tab on the right. Changes apply only after CONFIRM.

<p>
  <img src="assets/app-settings-risk.png" alt="Risk settings panel with default values" width="400">
  <img src="assets/app-settings-strategy.png" alt="EMA Ribbon settings in the MULTI tab with default values" width="400">
</p>

**Also in the app:**
- **Stats:** a weekly scoreboard for each setup, daily and weekly charts, lifetime results and a balance curve
- **Log:** everything the bot does, live, with filters
- **START / STOP** and **Close All** buttons on every page
- **Your own events** in the calendar, next to the news. News is for display and alerts only; the bot never trades on it
- **Your account's currency** throughout, including cent accounts

## Quick start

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

Eight setups belong to one regime. The last two can trade in several:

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
| **Asian Breakout** (new, off by default) | Any | Marks the price range of the Asian session, then follows the first 15-minute close outside it. One trade a day, closed the same day |

You decide which setups trade. Before an order is sent, entry filters check the signal again. Which filters apply depends on the setup:

- **Direction and strength:** does the signal agree with the higher timeframe, and is the trend strong enough?
- **Timing:** has price already run too far, just spiked, or moved on since the signal?
- **Trading hours:** block hours of the day for the whole bot, or for a single setup
- **Crowding:** avoids entries too close to the last one, and adding to a side that is already losing

EMA Ribbon also has its own options: which regimes it trades in, filters for stalled trends and young squeezes, and checks on 4-hour direction and trend strength.

## Risk management

- **Position sizing by % risk:** every lot size is calculated from account equity and the stop-loss distance
- **Stop-loss and target on every order:** both are sent to the broker with the order, so they stay in place even if the bot or PC goes offline
- **Limit on open orders:** you set the maximum. Asian Breakout is counted separately, with at most one trade a day
- **Daily loss stop (optional):** stops new entries for the day once a loss limit is reached
- **Equity protection (optional):** closes everything and halts if equity drops too far from the day's peak
- **Trailing stop (optional):** locks in profit once a trade has moved far enough
- **Stop & Reverse (can be turned off):** when the market flips direction, opposing positions are closed before the bot considers new ones
- **Volatility and spread guards:** skip entries when the market is too wild or too expensive to trade

The daily loss stop, equity protection and trailing stop are off in a new install. Set a value for each one you want to use.

> **Small accounts:** if the calculated size is below your broker's minimum lot, the bot uses the minimum lot. The real risk on that trade is then higher than your risk % setting.

## Built to run on its own

- **Weekend rules (optional):** no new entries from 05:00 UTC on Friday (adjustable), and the bot closes its own positions before the Friday close. Market holidays are handled too
- **Watchdog checks:** stale data, broker clock drift and missed updates
- **Picks up where it left off:** after a restart, the bot manages its open positions again and records any that closed while it was off
- **Guards against mistakes:** only one copy can run at a time, after an unconfirmed order the bot checks whether it was filled before trying again, and trading pauses if MT5 switches to another account
- **Alerts:** Telegram messages for trades and major scheduled events, an hourly status update, a reminder before Windows Update can restart the PC, and an optional outside ping service that warns you if the bot goes silent
- **Full records:** every signal, block, trade and settings change is logged, so each decision can be reviewed afterwards
- **Tested before every release:** more than 1,900 automated tests

## Security and privacy

- MT5 password and Telegram token are encrypted with Windows DPAPI and never leave your computer
- Each MT5 account keeps its own data folder, so switching accounts never mixes records
- Secrets never appear in logs or Telegram messages

## Backtest: 2026 on real ticks

To see how the bot would have handled 2026, its trading logic was rebuilt as a test version and run in the **MetaTrader 5 Strategy Tester** on **100% real ticks**. The same period was run twice: once **without** and once **with** the stalled-trend filter added in v3.4.2 ([explained below](#the-stalled-trend-filter-live-since-18-dec-2026)). The live account runs with the filter on.

**Do these results apply to v3.5.3?** Yes, as long as Asian Breakout is off. Both versions were replayed on the same recorded prices against a simulated broker, and all 2,187 order requests were identical. Asian Breakout is not part of this backtest.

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

> ⚠️ **Read this with care.** The live settings (risk %, trailing stop and the stalled-trend filter) were chosen using this same 2026 data, so this is an **in-sample** result and is likely better than what live trading will deliver. The filter's own gain is not proven yet: the 95% range for the improvement runs from −10R to +134R, so part of it could still be luck, and the live account is what will show whether it holds. Real trading also has slippage and changing spreads, and the outcome depends heavily on compounding. Falling more than a quarter from a high in the first weeks, as the test did, is exactly what a real account could go through too. A backtest is not a promise of future results.

<details>
<summary><b>How the year went, month by month (filter on)</b></summary>

- **January was the hardest month.** The account fell to **$2,473 on 16 January**, 18% below where it started and 27% below its early-January high. This was the worst point of the year.
- **February–July:** a slow, steady climb; every month finished up, reaching **$10,304** by the end of July.
- **August–September:** strong trending months took it to **$26,799**.
- **October:** mostly flat.
- **November:** the best month, ending at **$45,201**. The peak was **$46,619 on 4 December**.
- **First half of December:** the largest dollar drop of the year, about 16%, finishing at **$39,531** on 15 December.

The bot wins a little under half its trades. It makes money because its winners are larger than its losers, and it has to sit through long losing streaks (up to 19 in a row) to get there.

</details>

### The stalled-trend filter (live since 18 Dec 2026)

In the backtest, most of the drawdown came from one place: **EMA Ribbon trades taken during trends**. This filter screens those trades.

<details>
<summary><b>What it skips, why it helps, and how it was chosen</b></summary>

**What it skips.** When the market is trending, the bot looks at the last 24 closed hourly bars and finds the extreme on the trade's side: the highest high for a buy, the lowest low for a sell. If that extreme was set **2 to 16 hours ago**, the trend has made its push and then stalled. A new Ribbon signal at that point is usually a late entry into a move that is running out, so the bot skips it. Ribbon trades in other market conditions, and all the other setups, are not affected.

**Why it adds profit.**
- **The skipped trades were the weak ones.** Trades the filter skips reached +1R (a gain equal to the amount risked) before −1R only **45%** of the time. Trend trades it keeps did so **54%** of the time.
- **Together they lost money.** The 554 skipped trend trades lost **57R** combined over the test period.
- **Fewer losing trades pile up.** Without them, fewer losing positions build up on the same side while a trend stalls, which is where the deepest drawdowns came from.

**How it was chosen.** The rule was found using January–June data only, then checked on July–December, where it held for both buys and sells.

</details>

## Testing journey

The bot has gone through staged testing before every step up:

| Phase | Period | Status |
|---|---|---|
| Forward test 1 | Apr 2026 | ✅ Passed |
| Forward test 2 | May 2026 | ✅ Passed |
| Live test on a demo account (forward test 3, logic check) | May – Dec 2026 | ✅ Completed |
| Live test on a real account (to measure real swap and commission costs) | Dec 2026 – now | 🟢 Running |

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

**Tech stack:** `Python` · `MetaTrader 5 Python API` · `pytest` · `Telegram Bot API` · desktop GUI · Windows build pipeline

## Roadmap

- [ ] Measure real swap, commission and slippage on the live account
- [ ] Check whether the stalled-trend filter's gain holds up in live trading
- [ ] Finish testing Asian Breakout in simulation on new data before turning it on in the live account

---

## Disclaimer

FireBall is a personal engineering project. Nothing here is financial advice, and the bot is free to download and provided as-is, with no warranty; it is not sold or offered as a signal service. Trading carries a high risk of loss.

## Contact

**Kittanan Mongkolhattee** · [LinkedIn](https://www.linkedin.com/in/kittanan1996)
