# XAUUSD BOTS Adaptive Straddle Guard

`MT5` `MQL5` `Expert Advisor` `v1.24`

Brackets price with a buy stop and a sell stop, cancels the opposite side after a fill, and applies layered account protection on top.

### Product Overview

Adaptive Straddle Guard is an Expert Advisor for MetaTrader 5, classified as **volatility-adaptive straddle**. It belongs to the [MT5 Expert Advisors](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | MT5 Expert Advisors |
| Type | Volatility-adaptive straddle |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.24 |

### Trading Concepts

- Straddle
- Volatility
- Risk Management

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.
- **Protection layer:** applies account-level limits above the strategy logic.

Standard MetaTrader 5 indicators in use: ATR.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Pending stop order entries
- Trailing stop management
- Risk-based position sizing options
- Daily loss control
- Daily profit target control
- Drawdown or emergency protection
- Limits on open positions or orders
- Spread check before trading
- Trading session control
- MetaTrader push notifications
- State saved between terminal restarts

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

Product page: [Adaptive Straddle Guard on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-adaptive-straddle-guard-v124-mt5-pending-straddle-ea-for-gold-mql5-source-code)

### Related Research

- [ATR ZigZag Breakout](../expert-advisors-mt5/atr-zigzag-breakout.md)
- [Dual Line Straddle Daily Target](../expert-advisors-mt5/dual-line-straddle-daily-target.md)
- [Gold Range Bounce Breakout](../expert-advisors-mt5/gold-range-bounce-breakout.md)
- [London NY Session Straddle](../expert-advisors-mt5/london-ny-session-straddle.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
