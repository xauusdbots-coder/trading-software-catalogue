# XAUUSD BOTS EMA Hedged Recovery Basket

`MT5` `MQL5` `Expert Advisor` `v1.00`

Takes its first direction from moving averages, then alternates sides as a recovery basket works toward a combined exit.

### Product Overview

EMA Hedged Recovery Basket is an Expert Advisor for MetaTrader 5, classified as **hedged recovery basket**. It belongs to the [MT5 Expert Advisors](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | MT5 Expert Advisors |
| Type | Hedged recovery basket |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.00 |

### Trading Concepts

- Hedging
- Recovery
- Basket Management

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.
- **Protection layer:** applies account-level limits above the strategy logic.

Standard MetaTrader 5 indicators in use: Moving averages.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Market execution
- Daily loss control
- Daily profit target control
- Drawdown or emergency protection
- Basket-level position management
- Limits on open positions or orders
- Spread check before trading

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

Product page: [EMA Hedged Recovery Basket on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-ema-hedged-recovery-basket-v100-mt5-alternating-hedge-recovery-ea-mql5-source-code)

### Related Research

- [Hedge Recovery Prop Guard](../expert-advisors-mt5/hedge-recovery-prop-guard.md)
- [Hedge Recovery TP Escalator](../expert-advisors-mt5/hedge-recovery-tp-escalator.md)
- [Hedge Recovery Weekend Safe](../expert-advisors-mt5/hedge-recovery-weekend-safe.md)
- [Hedge SL Step-Up Calm](../expert-advisors-mt5/hedge-sl-step-up-calm.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
