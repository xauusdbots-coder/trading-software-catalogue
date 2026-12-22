# XAUUSD BOTS Flip Martingale

`MT5` `MQL5` `Expert Advisor` `v1.20`

Switches direction after each close and multiplies its lot size, a compact example for studying progression risk.

### Product Overview

Flip Martingale is an Expert Advisor for MetaTrader 5, classified as **alternating martingale**. It belongs to the [MT5 Expert Advisors](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | MT5 Expert Advisors |
| Type | Alternating martingale |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.20 |

### Trading Concepts

- Martingale
- Position Sizing Research

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Market execution
- Spread check before trading
- On-chart information panel

### Intended Applications

Studying, testing and customising automated trading logic in the MetaTrader 5 Strategy Tester and on demo accounts.

Suited to:

- Traders who want to study how a systematic idea is engineered
- MQL5 developers looking for a base to adapt
- Researchers comparing strategy families

### Development Notes

- This design can hold or add to several positions. Exposure can grow quickly in a sustained adverse move, so account-level limits matter.
- Supplied as source code for self-directed study. Compile and test it in your own environment.

### Access to Source Code

**Interested in exploring the actual implementation?**

The source code is not hosted on GitHub. The XAUUSD BOTS source-code collection is available to members of the private Discord community.

**[Join the private Discord community](https://discord.gg/Qrby4Pda3N)**

Website: [xauusdbots.com](https://xauusdbots.com/)

Product page: [Flip Martingale on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-flip-martingale-v120-mt5-direction-flipping-martingale-ea-with-step-limit-spread-filter-and-brand-panel-mql5-source-code)

### Related Research

- [Horizon Line Grid](../expert-advisors-mt5/horizon-line-grid.md)
- [RSI Martingale Grid](../expert-advisors-mt5/rsi-martingale-grid.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
