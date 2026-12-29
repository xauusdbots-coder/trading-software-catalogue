# XAUUSD BOTS Manual Step Recovery

`MT5` `MQL5` `Expert Advisor utility` `v1.00`

Manages step-by-step recovery for manually opened trades from an on-chart button panel.

### Free Demo Download

- **[Download XAUUSDBOTS_Manual_Step_Recovery_1.00_DEMO.ex5](https://github.com/xauusdbots-coder/trading-software-catalogue/raw/main/demo-ex5/XAUUSDBOTS_Manual_Step_Recovery_1.00_DEMO.ex5)**

This compiled `.ex5` runs on **demo accounts** and in the Strategy Tester only. It will not start on a live account. [How to install it](../../demo-ex5/README.md#how-to-install).

Want the full, editable `.mq5` source code? **[Join the XAUUSD BOTS Discord](https://discord.gg/Qrby4Pda3N)**. Membership unlocks a library of 200+ source codes.

### Product Overview

Manual Step Recovery is an Expert Advisor utility for MetaTrader 5, classified as **manual recovery manager**. It belongs to the [Trading Tools](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | Trading Tools |
| Type | Manual recovery manager |
| Component | Expert Advisor utility |
| Language | MQL5 |
| Documented version | 1.00 |

### Trading Concepts

- Trade Management
- Recovery
- Manual Trading

### Technical Architecture

- **Event layer:** responds to terminal, account or timer events.
- **Service layer:** carries out the monitoring, communication or management task.
- **Protection layer:** applies account-level limits above the strategy logic.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Market execution
- Drawdown or emergency protection
- Basket-level position management
- Limits on open positions or orders
- Spread check before trading
- Trading session control
- On-chart information panel
- On-chart control buttons

### Intended Applications

Supporting a MetaTrader 5 workflow with automation, monitoring or communication.

Suited to:

- Traders running several systems or accounts
- Developers integrating MetaTrader 5 with other services

### Development Notes

- This design can hold or add to several positions. Exposure can grow quickly in a sustained adverse move, so account-level limits matter.
- Supplied as source code for self-directed study. Compile and test it in your own environment.

### Access to Source Code

**Interested in exploring the actual implementation?**

The source code is not hosted on GitHub. The XAUUSD BOTS source-code collection is available to members of the private Discord community.

**[Join the private Discord community](https://discord.gg/Qrby4Pda3N)**

Website: [xauusdbots.com](https://xauusdbots.com/)

Product page: [Manual Step Recovery on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-manual-step-recovery-v100-mt5-manual-trade-step-recovery-and-basket-manager-ea-mql5-source-code)

### Related Research

- [Keyboard Trade Assistant](../other-trading-tools/keyboard-trade-assistant.md)
- [Semi Auto Basket Manager](../other-trading-tools/semi-auto-basket-manager.md)
- [EMA Hedged Recovery Basket](../expert-advisors-mt5/ema-hedged-recovery-basket.md)
- [Gold Level Recovery Scalper](../expert-advisors-mt5/gold-level-recovery-scalper.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
