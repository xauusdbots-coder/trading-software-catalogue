# XAUUSD BOTS Daily Equity Guard

`MT5` `MQL5` `Expert Advisor utility` `v1.00`

Monitors daily profit and loss for the whole account, then closes positions and halts automated trading when a daily limit is reached.

### Free Demo Download

- **[Download XAUUSDBOTS_Daily_Equity_Guard_1.00_DEMO.ex5](https://github.com/xauusdbots-coder/trading-software-catalogue/raw/main/demo-ex5/XAUUSDBOTS_Daily_Equity_Guard_1.00_DEMO.ex5)**

This compiled `.ex5` runs on **demo accounts** and in the Strategy Tester only. It will not start on a live account. [How to install it](../../demo-ex5/README.md#how-to-install).

Want the full, editable `.mq5` source code? **[Join the XAUUSD BOTS Discord](https://discord.gg/Qrby4Pda3N)**. Membership unlocks a library of 200+ source codes.

### Product Overview

Daily Equity Guard is an Expert Advisor utility for MetaTrader 5, classified as **account protection utility**. It belongs to the [Trading Tools](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | Trading Tools |
| Type | Account protection utility |
| Component | Expert Advisor utility |
| Language | MQL5 |
| Documented version | 1.00 |

### Trading Concepts

- Risk Management
- Account Protection

### Technical Architecture

- **Event layer:** responds to terminal, account or timer events.
- **Service layer:** carries out the monitoring, communication or management task.
- **Protection layer:** applies account-level limits above the strategy logic.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Daily loss control
- Daily profit target control
- State saved between terminal restarts

### Intended Applications

Supporting a MetaTrader 5 workflow with automation, monitoring or communication.

Suited to:

- Traders running several systems or accounts
- Developers integrating MetaTrader 5 with other services

### Development Notes

- Settings are exposed as inputs, so behaviour can be adjusted without editing the code.
- Supplied as source code for self-directed study. Compile and test it in your own environment.

### Access to Source Code

**Interested in exploring the actual implementation?**

The source code is not hosted on GitHub. The XAUUSD BOTS source-code collection is available to members of the private Discord community.

**[Join the private Discord community](https://discord.gg/Qrby4Pda3N)**

Website: [xauusdbots.com](https://xauusdbots.com/)

Product page: [Daily Equity Guard on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-daily-equity-guard-v100-mt5-daily-profit-target-and-loss-limit-utility-mql5-source-code)

### Related Research

- [Hedge Recovery Prop Guard](../expert-advisors-mt5/hedge-recovery-prop-guard.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
