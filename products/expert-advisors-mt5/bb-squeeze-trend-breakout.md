# XAUUSD BOTS BB Squeeze Trend Breakout

`MT5` `MQL5` `Expert Advisor` `v1.30`

Waits for volatility to compress, then trades the expansion when trend and momentum filters agree.

### Free Demo Download

- **[Download XAUUSDBOTS_BB_Squeeze_Trend_Breakout_1.30_DEMO.ex5](https://github.com/xauusdbots-coder/trading-software-catalogue/raw/main/demo-ex5/XAUUSDBOTS_BB_Squeeze_Trend_Breakout_1.30_DEMO.ex5)**

This compiled `.ex5` runs on **demo accounts** and in the Strategy Tester only. It will not start on a live account. [How to install it](../../demo-ex5/README.md#how-to-install).

Want the full, editable `.mq5` source code? **[Join the XAUUSD BOTS Discord](https://discord.gg/Qrby4Pda3N)**. Membership unlocks a library of 200+ source codes.

### Product Overview

BB Squeeze Trend Breakout is an Expert Advisor for MetaTrader 5, classified as **volatility squeeze breakout**. It belongs to the [MT5 Expert Advisors](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | MT5 Expert Advisors |
| Type | Volatility squeeze breakout |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.30 |

### Trading Concepts

- Breakout
- Volatility Squeeze
- Trend Filter

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.

Standard MetaTrader 5 indicators in use: ATR, Moving averages, RSI, ADX, Bollinger Bands.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Market execution
- Trailing stop management
- Risk-based position sizing options
- Spread check before trading
- Trading session control
- Higher-timeframe context
- On-chart information panel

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

Product page: [BB Squeeze Trend Breakout on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-bb-squeeze-trend-breakout-v130-mt5-bollinger-squeeze-breakout-ea-with-ema-rsi-and-adx-filters-and-atr-exits-mql5-source-code)

### Related Research

- [Gold Squeeze Breakout](../expert-advisors-mt5/gold-squeeze-breakout.md)
- [Gold Squeeze Breakout Profit Lock](../expert-advisors-mt5/gold-squeeze-breakout-profit-lock.md)
- [Gold Squeeze Breakout Session Control](../expert-advisors-mt5/gold-squeeze-breakout-session-control.md)
- [Gold Squeeze Pyramid](../expert-advisors-mt5/gold-squeeze-pyramid.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
