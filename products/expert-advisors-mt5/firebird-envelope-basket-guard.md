# XAUUSD BOTS Firebird Envelope Basket Guard

`MT5` `MQL5` `Expert Advisor` `v5.10`

Adds floating-loss protection to the Firebird envelope engine, treating open positions as one managed basket.

### Free Demo Download

- **[Download XAUUSDBOTS_Firebird_Envelope_Basket_Guard_5.10_DEMO.ex5](https://github.com/xauusdbots-coder/trading-software-catalogue/raw/main/demo-ex5/XAUUSDBOTS_Firebird_Envelope_Basket_Guard_5.10_DEMO.ex5)**

This compiled `.ex5` runs on **demo accounts** and in the Strategy Tester only. It will not start on a live account. [How to install it](../../demo-ex5/README.md#how-to-install).

Want the full, editable `.mq5` source code? **[Join the XAUUSD BOTS Discord](https://discord.gg/Qrby4Pda3N)**. Membership unlocks a library of 200+ source codes.

### Product Overview

Firebird Envelope Basket Guard is an Expert Advisor for MetaTrader 5, classified as **envelope reversion with basket protection**. It belongs to the [MT5 Expert Advisors](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | MT5 Expert Advisors |
| Type | Envelope reversion with basket protection |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 5.10 |

### Trading Concepts

- Mean Reversion
- Envelopes
- Basket Management

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.

Standard MetaTrader 5 indicators in use: Moving averages.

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

Product page: [Firebird Envelope Basket Guard on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-firebird-envelope-basket-guard-v510-mt5-ma-envelope-mean-reversion-ea-with-basket-floating-protection-mql5-source-code)

### Related Research

- [Firebird Envelope Dashboard](../expert-advisors-mt5/firebird-envelope-dashboard.md)
- [Firebird Envelope Equity Target](../expert-advisors-mt5/firebird-envelope-equity-target.md)
- [Firebird Envelope Quick Target](../expert-advisors-mt5/firebird-envelope-quick-target.md)
- [Firebird Envelope Reversion](../expert-advisors-mt5/firebird-envelope-reversion.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
