# XAUUSD BOTS Firebird Envelope Equity Target

`MT5` `MQL5` `Expert Advisor` `v5.20`

Extends the Firebird basket engine with an equity objective and a filter for sideways conditions.

### Product Overview

Firebird Envelope Equity Target is an Expert Advisor for MetaTrader 5, classified as **envelope reversion with equity target**. It belongs to the [MT5 Expert Advisors](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | MT5 Expert Advisors |
| Type | Envelope reversion with equity target |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 5.20 |

### Trading Concepts

- Mean Reversion
- Envelopes
- Equity Management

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
- Limits on open positions or orders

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

Product page: [Firebird Envelope Equity Target on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-firebird-envelope-equity-target-v520-mt5-ma-envelope-reversion-ea-with-daily-equity-target-and-sideways-filter-mql5-source-code)

### Related Research

- [Firebird Envelope Basket Guard](../expert-advisors-mt5/firebird-envelope-basket-guard.md)
- [Firebird Envelope Dashboard](../expert-advisors-mt5/firebird-envelope-dashboard.md)
- [Firebird Envelope Quick Target](../expert-advisors-mt5/firebird-envelope-quick-target.md)
- [Firebird Envelope Reversion](../expert-advisors-mt5/firebird-envelope-reversion.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
