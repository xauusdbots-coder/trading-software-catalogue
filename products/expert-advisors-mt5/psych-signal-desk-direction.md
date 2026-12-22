# XAUUSD BOTS Psych Signal Desk Direction

`MT5` `MQL5` `Expert Advisor`

Takes direction from the Signal Desk model and limits its entries to round-number levels.

### Product Overview

Psych Signal Desk Direction is an Expert Advisor for MetaTrader 5, classified as **directional psychological level trading**. It belongs to the [MT5 Expert Advisors](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | MT5 Expert Advisors |
| Type | Directional psychological level trading |
| Component | Expert Advisor |
| Language | MQL5 |

### Trading Concepts

- Psychological Levels
- Multi-Timeframe
- Trend Following

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Direction model separated from entry location
- Higher-timeframe context
- Risk-based position sizing options
- Spread check and session control

### Intended Applications

Studying, testing and customising automated trading logic in the MetaTrader 5 Strategy Tester and on demo accounts.

Suited to:

- Traders who want to study how a systematic idea is engineered
- MQL5 developers looking for a base to adapt
- Researchers comparing strategy families

### Development Notes

- Settings are exposed as inputs, so behaviour can be adjusted without editing the code.
- Supplied as source code for self-directed study. Compile and test it in your own environment.

### Access to Source Code

**Interested in exploring the actual implementation?**

The source code is not hosted on GitHub. The XAUUSD BOTS source-code collection is available to members of the private Discord community.

**[Join the private Discord community](https://discord.gg/Qrby4Pda3N)**

Website: [xauusdbots.com](https://xauusdbots.com/)

### Related Research

- [Gold EMA Pullback HTF Trend](../expert-advisors-mt5/gold-ema-pullback-htf-trend.md)
- [Daily Breakout Pullback](../expert-advisors-mt5/daily-breakout-pullback.md)
- [Falcon MultiTF Momentum](../expert-advisors-mt5/falcon-multitf-momentum.md)
- [Firebird EMA ADX Trend Pyramid](../expert-advisors-mt5/firebird-ema-adx-trend-pyramid.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
