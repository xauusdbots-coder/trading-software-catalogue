# XAUUSD BOTS Straddle Recovery Mode

`MT5` `MQL5` `Expert Advisor` `v1.20`

A single-entry straddle with volatility-based spacing, a recovery mode and account-level drawdown protection.

### Free Demo Download

- **[Download XAUUSDBOTS_Straddle_Recovery_Mode_1.20_DEMO.ex5](https://github.com/xauusdbots-coder/trading-software-catalogue/raw/main/demo-ex5/XAUUSDBOTS_Straddle_Recovery_Mode_1.20_DEMO.ex5)**

This compiled `.ex5` runs on **demo accounts** and in the Strategy Tester only. It will not start on a live account. [How to install it](../../demo-ex5/README.md#how-to-install).

Want the full, editable `.mq5` source code? **[Join the XAUUSD BOTS Discord](https://discord.gg/Qrby4Pda3N)**. Membership unlocks a library of 200+ source codes.

### Product Overview

Straddle Recovery Mode is an Expert Advisor for MetaTrader 5, classified as **session straddle with recovery**. It belongs to the [MT5 Expert Advisors](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | MT5 Expert Advisors |
| Type | Session straddle with recovery |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.20 |

### Trading Concepts

- Straddle
- Trading Sessions
- Recovery

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.
- **Protection layer:** applies account-level limits above the strategy logic.

Standard MetaTrader 5 indicators in use: ATR.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Pending stop order entries
- Trailing stop management
- Risk-based position sizing options
- Daily loss control
- Drawdown or emergency protection
- Limits on open positions or orders
- Spread check before trading
- Trading session control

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

Product page: [Straddle Recovery Mode on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-straddle-recovery-mode-v120-mt5-session-straddle-ea-for-gold-mql5-source-code)

### Related Research

- [London NY Session Straddle](../expert-advisors-mt5/london-ny-session-straddle.md)
- [Dual Line Straddle Daily Target](../expert-advisors-mt5/dual-line-straddle-daily-target.md)
- [EMA Hedged Recovery Basket](../expert-advisors-mt5/ema-hedged-recovery-basket.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
