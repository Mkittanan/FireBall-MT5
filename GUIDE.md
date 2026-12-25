# FireBall MT5 User Guide

This guide covers installing FireBall MT5, setting it up, and using it day to day.

> ⚠️ **Always start on a demo account.** Run the bot on demo for at least 2–4 weeks before you trust it with real money. Trading carries a high risk of loss, and this software is provided as-is, with no warranty.

## Contents

1. [Requirements](#1-requirements)
2. [Installation](#2-installation)
3. [First launch and MT5 login](#3-first-launch-and-mt5-login)
4. [Telegram alerts (optional)](#4-telegram-alerts-optional)
5. [News calendar service (optional)](#5-news-calendar-service-optional)
6. [Settings](#6-settings)
7. [Starting and stopping the bot](#7-starting-and-stopping-the-bot)
8. [Pages of the app](#8-pages-of-the-app)
9. [Weekend rules](#9-weekend-rules)
10. [Keeping the bot running](#10-keeping-the-bot-running)
11. [Where your files are](#11-where-your-files-are)
12. [Updating to a new version](#12-updating-to-a-new-version)
13. [Troubleshooting](#13-troubleshooting)

---

## 1. Requirements

- A **Windows** PC that can stay on while the market is open (Monday to Friday)
- **MetaTrader 5** desktop terminal, from your broker or from metatrader5.com
- An **MT5 trading account** with a broker that offers **XAUUSD** (gold). Start with a demo account
- A stable internet connection

## 2. Installation

### Step 1: Install and set up MetaTrader 5

1. Install MetaTrader 5 and log in to your trading account once inside MT5, so the terminal knows your broker's server.
2. Turn on algorithmic trading: click the **Algo Trading** button on the MT5 toolbar so it turns green.
3. Open **Tools → Options → Expert Advisors** and make sure **Allow algorithmic trading** is ticked.
4. Make sure **XAUUSD** is visible in **Market Watch** (right-click Market Watch → **Symbols** if it is not).
5. Leave MT5 open. FireBall works through the running terminal.

### Step 2: Download FireBall MT5

1. Go to the [Releases page](https://github.com/Mkittanan/FireBall-MT5/releases) and download `FireBall_MT5.exe` from the latest release.
2. Create a new folder for the bot, for example `C:\FireBall`, and move the `.exe` into it.
   The bot creates its settings, logs and data files **next to the `.exe`**, so give it a folder of its own and do not run it from your Downloads folder.

### Step 3: Run it for the first time

1. Double-click `FireBall_MT5.exe`.
2. Windows may show a blue **"Windows protected your PC"** (SmartScreen) message, because the file is not code-signed. Click **More info → Run anyway**.
3. If your antivirus quarantines the file, add an exception for the FireBall folder.

There is nothing else to install: the `.exe` contains everything the bot needs.

## 3. First launch and MT5 login

The MT5 login row is at the top of the window (header, row 2).

1. Enter your **Account ID**, **Password** (use 👁 to show or hide it) and **Server**, exactly as they appear in MT5.
2. Click **LOGIN**. The status light turns 🟢 when the login works.

Good to know:

- **The START button stays greyed out until LOGIN succeeds, every time you open the program.** A terminal that is already logged in on its own is not enough.
- Your login is saved after the first successful login. The password is **encrypted with Windows DPAPI**, tied to your Windows user, so it cannot be read if the file is copied to another PC.
- While running, the bot checks the MT5 account on every loop. If the terminal switches to a different account, the bot **pauses trading** (it does not close anything) until you sort it out.
- Logs and Telegram show your account number but never your server or password.

## 4. Telegram alerts (optional)

FireBall can send alerts to Telegram: start and stop, new and closed orders, protection triggers, an hourly heartbeat with balance and positions, news and weekend reminders, and every confirmed settings change.

1. In Telegram, message **@BotFather**, send `/newbot` and follow the steps. Copy the **bot token** it gives you.
2. Send any message to your new bot so it can reply to you.
3. Get your **chat ID**, for example by messaging **@userinfobot**.
4. In FireBall, open **SETTINGS → RADAR**, paste the **bot token** and **chat ID**, then press **CONFIRM**.
5. Click **Test TG** in the header. You should receive a test message.

The token is stored encrypted on your PC and never appears in logs or messages.

## 5. News calendar service (optional)

The **CALENDAR** page can show high-impact USD news and holidays from MT5's economic calendar. This uses a small MT5 service that FireBall installs into MT5 for you.

1. Start FireBall once with MT5 open, so it can copy the service into MT5.
2. In MT5, open **Navigator → Services**, right-click **FireBall_NewsService** and choose **Add Service**. You only need to do this once.

News is for display only. The bot never trades on it.

## 6. Settings

Click **SETTINGS** (left menu) to open the settings panel on the right.

> **Nothing takes effect until you press CONFIRM** at the bottom of the panel. Changed fields turn amber (pending). The status box shows ✓ in sync, ⚠ pending, or ✖ invalid. **REVERT** puts every field back to its confirmed value. Use the **search box** to find any setting.

| Tab | What it controls |
|---|---|
| **RISK** | Symbol, maximum open orders, risk % per trade, maximum spread, stop-loss size, reward target, trailing stop, daily-loss stop, equity-drop protection and Stop & Reverse |
| **GATE** | Trading-hour blocks and weekend rules |
| **RADAR** | Telegram token and chat ID, dead-man ping URL, MT5 magic number (locked while running) |
| **STRATEGY** | Turn each strategy on or off and set the filters it uses. Strategies are grouped into TREND, RANGE, SQUEEZE and **MULTI** (EMA Ribbon and Asian Breakout, which can trade in several market regimes) |

Tips:

- **Risk %** is the share of your equity the bot risks on each trade. Keep it small, especially at first.
- Every confirmed change is written to the log with a timestamp, so you can always see when a rule changed.
- If you try to Start or close the program with unconfirmed changes, it asks you first.

## 7. Starting and stopping the bot

Header row 2 always shows three buttons:

| Button | What it does |
|---|---|
| **🚀 START / STOP** | Starts scanning and trading, or stops the bot |
| **Close All** | Emergency button: closes open positions right away |
| **Test TG** | Sends a Telegram test message |

The header also shows the bot status (IDLE / LIVE), session timer, daily-loss and equity-drop status, and a **TH / EN** language switch.

## 8. Pages of the app

Use the left menu to move between pages.

| Page | What you see |
|---|---|
| **HOME** | Current market regime, today's and this week's results, open positions with risk to stop-loss, equity and drawdown, a card for each active strategy |
| **TRADES** | Full table of open positions with live stop-loss and take-profit (click a column to sort), plus today's fired and blocked signals |
| **STATS** | Scoreboard by strategy, weekly and daily charts, lifetime results, balance history and a **CALENDAR** of profit and loss per day |
| **LOG** | Live system log with filters (orders, trailing, blocks, gates, system) |

## 9. Weekend rules

Gold closes on Friday night and reopens on Monday. To avoid weekend gaps and fees, two rules can be ticked in **SETTINGS → GATE**:

- **No new entries from Friday midday** (Thai time)
- **Close the bot's own positions before the Friday close.** Only positions opened by the bot are closed; manual trades are left alone, and the bot sends a warning listing them.

Market holidays such as Christmas, New Year and Good Friday move both rules to the last trading day.

## 10. Keeping the bot running

The bot can only manage trades (including moving the trailing stop) while it is running. If the PC sleeps, restarts or loses power, open positions keep only their original stop-loss and take-profit.

### Power settings

In **Windows Settings → System → Power**, set sleep to **Never** while the bot is running.

### Dead-man alert (recommended)

The hourly Telegram heartbeat is sent by the bot itself, so if the PC goes down, nothing warns you. An outside ping service fixes that.

1. Sign up at [healthchecks.io](https://healthchecks.io) (free) and click **Add Check**.
2. Set **Period = 5 minutes** and **Grace = 10 minutes**, then choose how to be alerted under **Integrations** (email, Telegram, LINE and so on).
3. Copy the **Ping URL**, paste it into **SETTINGS → RADAR → DEAD-MAN PING URL** while the bot is stopped, press **CONFIRM**, then Start.

The bot pings every 5 minutes. If the pings stop, the website alerts you. Keep the URL private. If you stop the bot on purpose for a long time, pause the check on the website.

### Windows Update

Windows Update can restart the PC while the market is open.

1. **Settings → Windows Update → Advanced options → Active hours:** choose **Manually** and set the longest window (18 hours) over your trading hours.
2. On the same page, turn off **"Get me up to date"** and turn on **"Notify me when a restart is required"**.
3. To be fully in control, use **Pause updates** and install updates yourself over the weekend.

FireBall reads (but never changes) your Windows Update status and reminds you on Friday if updates need attention, or right away if a restart is pending.

### PC clock

The bot compares your PC clock with the broker's time. If it warns about the clock, go to **Settings → Time & language → Date & time → Sync now**, and keep **Set time automatically** on.

## 11. Where your files are

Everything is stored in the folder that holds `FireBall_MT5.exe`:

| File or folder | Contents |
|---|---|
| `fireball_config.json` | Your settings |
| `fireball_secrets.json` | Your encrypted MT5 login and Telegram details. **Never share this file** |
| `acct_<account number>/` | Trades, signals and stats for each MT5 account, kept separate |
| `Log/` | The program's event log, one file per week |
| `Tape/` | Market bar records |
| `News/` | Economic calendar data and your own calendar events |
| `CRASH_REPORT.txt` | Written only if the program crashes |

## 12. Updating to a new version

1. Stop the bot and close the program.
2. Download the new `FireBall_MT5.exe` from the [Releases page](https://github.com/Mkittanan/FireBall-MT5/releases).
3. Replace the old `.exe` in your FireBall folder. **Keep all the other files**: they hold your settings, login and history.
4. Open the program, LOGIN, check your settings, and Start.

The version number is shown in the window title and in the Telegram "online" message.

## 13. Troubleshooting

| Problem | What to try |
|---|---|
| **START stays greyed out** | Click **LOGIN** in the header first. It is needed every time you open the program |
| **LOGIN fails** | Check Account ID, password and server match MT5 exactly, and that MT5 is open and connected |
| **No trades are placed** | Check **Algo Trading** is green in MT5, at least one strategy is on in **STRATEGY**, and you pressed **CONFIRM**. Look at the **LOG** page and the blocked-signal counts on **TRADES**: the bot logs why each signal was blocked |
| **No Telegram messages** | Re-check the token and chat ID in **RADAR**, press **CONFIRM**, then click **Test TG** |
| **CALENDAR shows no news** | Add **FireBall_NewsService** in MT5 under **Navigator → Services** (section 5) |
| **Windows blocks the file** | Click **More info → Run anyway**, or add an antivirus exception for the FireBall folder |
| **The program closed unexpectedly** | Look for `CRASH_REPORT.txt` in the FireBall folder |

---

FireBall MT5 is a personal project by Kittanan Mongkolhattee. Nothing in this guide is financial advice.
