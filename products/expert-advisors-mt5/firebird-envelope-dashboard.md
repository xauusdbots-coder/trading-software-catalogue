# XAUUSD BOTS Firebird Envelope Dashboard

`MT5` `MQL5` `Expert Advisor` `v6.00`

Pairs the Firebird envelope engine with an on-chart dashboard and buttons for live monitoring and control.

### Product Overview

Firebird Envelope Dashboard is an Expert Advisor for MetaTrader 5, classified as **envelope reversion with dashboard**. It belongs to the [MT5 Expert Advisors](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | MT5 Expert Advisors |
| Type | Envelope reversion with dashboard |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 6.00 |

### Trading Concepts

- Mean Reversion
- Envelopes
- Dashboard

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.

Standard MetaTrader 5 indicators in use: ATR, Moving averages.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Market execution
- Basket-level position management
- Spread check before trading
- On-chart information panel
- On-chart control buttons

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

Product page: [Firebird Envelope Dashboard on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-firebird-envelope-dashboard-v600-mt5-envelope-mean-reversion-basket-ea-with-interactive-dashboard-and-trading-hours-mql5-source-code)

### Related Research

- [Firebird Envelope Quick Target](../expert-advisors-mt5/firebird-envelope-quick-target.md)
- [Firebird Envelope Wide Target](../expert-advisors-mt5/firebird-envelope-wide-target.md)
- [Firebird Envelope Basket Guard](../expert-advisors-mt5/firebird-envelope-basket-guard.md)
- [Firebird Envelope Equity Target](../expert-advisors-mt5/firebird-envelope-equity-target.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
