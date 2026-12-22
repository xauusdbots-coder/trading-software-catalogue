# XAUUSD BOTS Adaptive Spread Scalper

`MT5` `MQL5` `Expert Advisor` `v1.40`

Filters incoming ticks and scales its pending stop orders to the live spread, instead of relying on fixed distances.

### Product Overview

Adaptive Spread Scalper is an Expert Advisor for MetaTrader 5, classified as **spread-adaptive scalper**. It belongs to the [MT5 Expert Advisors](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | MT5 Expert Advisors |
| Type | Spread-adaptive scalper |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.40 |

### Trading Concepts

- Scalping
- Spread Analysis
- Tick Data

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Pending stop order entries
- Trailing stop management
- Risk-based position sizing options
- Spread check before trading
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

Product page: [Adaptive Spread Scalper on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-adaptive-spread-scalper-v140-mt5-gold-tick-speed-pending-stop-scalper-scaled-by-live-spread-mql5-source-code)

### Related Research

- [Adaptive Spread Auto Calibrate](../expert-advisors-mt5/adaptive-spread-auto-calibrate.md)
- [Adaptive Spread Live](../expert-advisors-mt5/adaptive-spread-live.md)
- [Delta Stop Scalper](../expert-advisors-mt5/delta-stop-scalper.md)
- [Gold Tick Burst Scalper](../expert-advisors-mt5/gold-tick-burst-scalper.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
