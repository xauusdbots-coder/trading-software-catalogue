# XAUUSD BOTS Proportional Straddle Grid

`MT5` `MQL5` `Expert Advisor` `v1.20`

Scales grid distances to the price of the instrument, so spacing stays proportional as the market moves.

### Free Demo Download

- **[Download XAUUSDBOTS_Proportional_Straddle_Grid_1.20_DEMO.ex5](https://github.com/xauusdbots-coder/trading-software-catalogue/raw/main/demo-ex5/XAUUSDBOTS_Proportional_Straddle_Grid_1.20_DEMO.ex5)**

This compiled `.ex5` runs on **demo accounts** and in the Strategy Tester only. It will not start on a live account. [How to install it](../../demo-ex5/README.md#how-to-install).

Want the full, editable `.mq5` source code? **[Join the XAUUSD BOTS Discord](https://discord.gg/Qrby4Pda3N)**. Membership unlocks a library of 200+ source codes.

### Product Overview

Proportional Straddle Grid is an Expert Advisor for MetaTrader 5, classified as **proportional straddle grid**. It belongs to the [MT5 Expert Advisors](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | MT5 Expert Advisors |
| Type | Proportional straddle grid |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.20 |

### Trading Concepts

- Grid Trading
- Straddle
- Basket Management

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.
- **Protection layer:** applies account-level limits above the strategy logic.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Pending stop order entries
- Market execution
- Trailing stop management
- Daily loss control
- Daily profit target control
- Basket-level position management
- Higher-timeframe context
- Cooldown or pause control
- On-chart information panel

### Intended Applications

Studying, testing and customising automated trading logic in the MetaTrader 5 Strategy Tester and on demo accounts.

Suited to:

- Traders who want to study how a systematic idea is engineered
- MQL5 developers looking for a base to adapt
- Researchers comparing strategy families

### Development Notes

- This design can hold or add to several positions. Exposure can grow quickly in a sustained adverse move, so account-level limits matter.
- The design works with opposing or independently managed positions, so check the account type (hedging or netting) before testing.
- Supplied as source code for self-directed study. Compile and test it in your own environment.

### Access to Source Code

**Interested in exploring the actual implementation?**

The source code is not hosted on GitHub. The XAUUSD BOTS source-code collection is available to members of the private Discord community.

**[Join the private Discord community](https://discord.gg/Qrby4Pda3N)**

Website: [xauusdbots.com](https://xauusdbots.com/)

Product page: [Proportional Straddle Grid on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-proportional-straddle-grid-v120-mt5-price-scaled-two-way-pending-grid-ea-with-basket-target-trend-awareness-and-daily-limits-mql5-source-co)

### Related Research

- [Dual Line Grid](../expert-advisors-mt5/dual-line-grid.md)
- [Straddle Grid Rescue](../expert-advisors-mt5/straddle-grid-rescue.md)
- [Trailing Pending Grid](../expert-advisors-mt5/trailing-pending-grid.md)
- [XMC D7 Layered Grid](../expert-advisors-mt5/xmc-d7-layered-grid.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
