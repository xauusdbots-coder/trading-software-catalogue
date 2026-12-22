# XAUUSD BOTS Hedge Recovery TP Escalator

`MT5` `MQL5` `Expert Advisor` `v1.30`

Opens both sides of the market together and extends its profit objective through the recovery cycle.

### Product Overview

Hedge Recovery TP Escalator is an Expert Advisor for MetaTrader 5, classified as **hedge recovery with target escalation**. It belongs to the [MT5 Expert Advisors](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | MT5 Expert Advisors |
| Type | Hedge recovery with target escalation |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.30 |

### Trading Concepts

- Hedging
- Recovery
- Position Management

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Market execution
- Spread check before trading
- State saved between terminal restarts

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

Product page: [Hedge Recovery TP Escalator on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-hedge-recovery-tp-escalator-v130-mt5-hedging-ea-mql5-source-code)

### Related Research

- [EMA Hedged Recovery Basket](../expert-advisors-mt5/ema-hedged-recovery-basket.md)
- [Hedge Recovery Prop Guard](../expert-advisors-mt5/hedge-recovery-prop-guard.md)
- [Hedge Recovery Weekend Safe](../expert-advisors-mt5/hedge-recovery-weekend-safe.md)
- [Hedge SL Step-Up Calm](../expert-advisors-mt5/hedge-sl-step-up-calm.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
