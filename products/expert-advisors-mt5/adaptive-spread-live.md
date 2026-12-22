# XAUUSD BOTS Adaptive Spread Live

`MT5` `MQL5` `Expert Advisor` `v1.64`

A pending-stop scalper that factors spread, commission and measured slippage into where it is willing to place an order.

### Product Overview

Adaptive Spread Live is an Expert Advisor for MetaTrader 5, classified as **cost-aware pending order scalper**. It belongs to the [MT5 Expert Advisors](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | MT5 Expert Advisors |
| Type | Cost-aware pending order scalper |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.64 |

### Trading Concepts

- Scalping
- Spread Analysis
- Execution Cost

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
- Limits on open positions or orders
- Spread check before trading
- Trading session control
- Cooldown or pause control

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

Product page: [Adaptive Spread Live on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-adaptive-spread-live-v164-mt5-gold-cost-aware-tick-scalper-with-live-execution-protection-mql5-source-code)

### Related Research

- [Adaptive Spread Auto Calibrate](../expert-advisors-mt5/adaptive-spread-auto-calibrate.md)
- [Adaptive Spread Scalper](../expert-advisors-mt5/adaptive-spread-scalper.md)
- [Delta Stop Scalper](../expert-advisors-mt5/delta-stop-scalper.md)
- [BB Channel Pro](../expert-advisors-mt5/bb-channel-pro.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
