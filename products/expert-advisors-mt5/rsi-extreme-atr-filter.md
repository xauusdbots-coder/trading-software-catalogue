# XAUUSD BOTS RSI Extreme ATR Filter

`MT5` `MQL5` `Expert Advisor` `v1.00`

Uses RSI extremes for timing and an ATR filter to avoid unsuitable volatility.

### Product Overview

RSI Extreme ATR Filter is an Expert Advisor for MetaTrader 5, classified as **RSI extremes with volatility filter**. It belongs to the [MT5 Expert Advisors](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | MT5 Expert Advisors |
| Type | RSI extremes with volatility filter |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.00 |

### Trading Concepts

- RSI
- Volatility
- Mean Reversion

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.

Standard MetaTrader 5 indicators in use: ATR, RSI.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Market execution
- Trailing stop management
- Limits on open positions or orders
- Trading session control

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

Product page: [RSI Extreme ATR Filter on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-rsi-extreme-atr-filter-v100-mt5-rsi-overboughtoversold-ea-with-volatility-filter-mql5-source-code)

### Related Research

- [Firebird Envelope TP SL](../expert-advisors-mt5/firebird-envelope-tp-sl.md)
- [ATR ZigZag Breakout](../expert-advisors-mt5/atr-zigzag-breakout.md)
- [Adaptive Straddle Guard](../expert-advisors-mt5/adaptive-straddle-guard.md)
- [BB Channel Pro](../expert-advisors-mt5/bb-channel-pro.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
