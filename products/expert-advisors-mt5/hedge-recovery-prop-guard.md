# XAUUSD BOTS Hedge Recovery Prop Guard

`MT5` `MQL5` `Expert Advisor` `v1.39`

Runs a two-sided recovery cycle inside daily-loss and drawdown guards, and resumes automatically after a halt.

### Free Demo Download

- **[Download XAUUSDBOTS_Hedge_Recovery_Prop_Guard_1.39_DEMO.ex5](https://github.com/xauusdbots-coder/trading-software-catalogue/raw/main/demo-ex5/XAUUSDBOTS_Hedge_Recovery_Prop_Guard_1.39_DEMO.ex5)**

This compiled `.ex5` runs on **demo accounts** and in the Strategy Tester only. It will not start on a live account. [How to install it](../../demo-ex5/README.md#how-to-install).

Want the full, editable `.mq5` source code? **[Join the XAUUSD BOTS Discord](https://discord.gg/Qrby4Pda3N)**. Membership unlocks a library of 200+ source codes.

### Product Overview

Hedge Recovery Prop Guard is an Expert Advisor for MetaTrader 5, classified as **hedge recovery with account protection**. It belongs to the [MT5 Expert Advisors](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | MT5 Expert Advisors |
| Type | Hedge recovery with account protection |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.39 |

### Trading Concepts

- Hedging
- Recovery
- Account Protection

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.
- **Protection layer:** applies account-level limits above the strategy logic.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Market execution
- Daily loss control
- Drawdown or emergency protection
- Spread check before trading
- Cooldown or pause control
- On-chart information panel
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

Product page: [Hedge Recovery Prop Guard on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-hedge-recovery-prop-guard-v139-mt5-245-prop-firm-hedging-ea-mql5-source-code)

### Related Research

- [EMA Hedged Recovery Basket](../expert-advisors-mt5/ema-hedged-recovery-basket.md)
- [Hedge Recovery TP Escalator](../expert-advisors-mt5/hedge-recovery-tp-escalator.md)
- [Hedge Recovery Weekend Safe](../expert-advisors-mt5/hedge-recovery-weekend-safe.md)
- [Hedge SL Step-Up Calm](../expert-advisors-mt5/hedge-sl-step-up-calm.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
