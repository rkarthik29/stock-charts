# Stock Charts

A desktop charting and research app for macOS, with an optional local trading assistant (Stock Trader). Everything
runs on your Mac: the database, the background jobs and your API keys.

## What you get

- **Stock Charts**: charts with indicators and support/resistance zones, options research, an FOMC tab, a daily
  macro plan, and Ask, a research assistant that runs on Claude.
- **Daily data sync** (optional): prices, news, earnings dates and macro calendar after every close.
- **Options history collector** (optional): option chains for QQQ, NVDA, AMD and TSLA every 15 minutes.
- **Stock Trader** (optional): portfolio, analysis, trading plans with guardrails and an AI Trader for Alpaca and
  Robinhood accounts. New accounts start in dry-run; nothing trades real money until you turn it on.
- **FOMC live listener** (optional, Apple silicon): transcribes the Fed press conference live.

## Requirements

- macOS 12 or later; Apple silicon recommended.
- About 10 GB free disk space (more if you keep years of intraday data).
- An internet connection during install.

## Install

1. Unzip the download.
2. Right-click **Install Stock Charts.command** and choose **Open**, then **Open** again. macOS asks because the file
   came from the internet. Or, in Terminal: `zsh ~/Downloads/StockCharts-*/installer/install.sh`
3. The installer sets up Apple's Command Line Tools, Homebrew, Colima and Docker (for the database) and the Python
   packages, then opens the setup wizard.
4. In the wizard, choose what to run, add the API keys you have (each one says what it's for and how to get it), and
   click **Install**.

The app is installed to `~/StockCharts`, with Stock Charts (and Stock Trader) in `~/Applications`. Run the installer
from a newer download to update; your keys, data and settings are kept.

## API keys

All optional. The wizard explains each one and has a Test button.

| Key | Used for | Cost |
| --- | --- | --- |
| Alpaca | Price history, news, paper trading | Free |
| Massive (Polygon.io) | Option chains and greeks | Free tier; paid for full chains |
| Claude (subscription or API key) | Ask | Your Claude plan, or pay per use |
| Ollama | Quick chart notes with a local model | Free |
| Robinhood | Stock Trader accounts (signed in inside the app) | - |

## Uninstall

Open `~/StockCharts` and run **Uninstall Stock Charts.command**. It removes the jobs and apps and asks before
deleting your data.

## Disclaimer

Stock Charts shows market data and runs rules you set. It is not investment advice. Trading stocks and options
involves risk of loss, including the loss of everything you put into an option. You make every trading decision.
