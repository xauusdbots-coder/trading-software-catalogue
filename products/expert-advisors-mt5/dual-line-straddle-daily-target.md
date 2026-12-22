# XAUUSD BOTS Dual Line Straddle Daily Target

`MT5` `MQL5` `Expert Advisor` `v1.22`

A reversed take on the dual-line idea, using a constant lot size and daily profit and loss targets.

### Product Overview

Dual Line Straddle Daily Target is an Expert Advisor for MetaTrader 5, classified as **dual line straddle**. It belongs to the [MT5 Expert Advisors](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | MT5 Expert Advisors |
| Type | Dual line straddle |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.22 |

### Trading Concepts

- Straddle
- Daily Targets
- Fixed Lot

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.
- **Protection layer:** applies account-level limits above the strategy logic.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Market execution
- Trailing stop management
- Daily loss control
- Daily profit target control
- Limits on open positions or orders
- Trading session control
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

Product page: [Dual Line Straddle Daily Target on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-dual-line-straddle-daily-target-v122-mt5-trailing-line-straddle-ea-with-daily-profit-and-loss-limits-mql5-source-code)

### Related Research

- [Adaptive Straddle Guard](../expert-advisors-mt5/adaptive-straddle-guard.md)
- [London NY Session Straddle](../expert-advisors-mt5/london-ny-session-straddle.md)
- [Proportional Straddle Grid](../expert-advisors-mt5/proportional-straddle-grid.md)
- [Psych Mid Straddle](../expert-advisors-mt5/psych-mid-straddle.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
