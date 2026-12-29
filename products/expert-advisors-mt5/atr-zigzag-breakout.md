# XAUUSD BOTS ATR ZigZag Breakout

`MT5` `MQL5` `Expert Advisor` `v1.00`

Uses volatility-scaled swings to define structure, then positions pending orders for a break of the most recently confirmed swing.

### Free Demo Download

- **[Download XAUUSDBOTS_ATR_ZigZag_Breakout_1.00_DEMO.ex5](https://github.com/xauusdbots-coder/trading-software-catalogue/raw/main/demo-ex5/XAUUSDBOTS_ATR_ZigZag_Breakout_1.00_DEMO.ex5)**

This compiled `.ex5` runs on **demo accounts** and in the Strategy Tester only. It will not start on a live account. [How to install it](../../demo-ex5/README.md#how-to-install).

Want the full, editable `.mq5` source code? **[Join the XAUUSD BOTS Discord](https://discord.gg/Qrby4Pda3N)**. Membership unlocks a library of 200+ source codes.

### Product Overview

ATR ZigZag Breakout is an Expert Advisor for MetaTrader 5, classified as **volatility-based swing breakout**. It belongs to the [MT5 Expert Advisors](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | MT5 Expert Advisors |
| Type | Volatility-based swing breakout |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.00 |

### Trading Concepts

- Breakout
- ZigZag
- Volatility

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.
- **Protection layer:** applies account-level limits above the strategy logic.

Standard MetaTrader 5 indicators in use: ATR, Moving averages.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Pending stop order entries
- Trailing stop management
- Break-even protection
- Risk-based position sizing options
- Daily loss control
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

- Settings are exposed as inputs, so behaviour can be adjusted without editing the code.
- Supplied as source code for self-directed study. Compile and test it in your own environment.

### Access to Source Code

**Interested in exploring the actual implementation?**

The source code is not hosted on GitHub. The XAUUSD BOTS source-code collection is available to members of the private Discord community.

**[Join the private Discord community](https://discord.gg/Qrby4Pda3N)**

Website: [xauusdbots.com](https://xauusdbots.com/)

### Related Research

- [ABCD Fib Failure Breakout](../expert-advisors-mt5/abcd-fib-failure-breakout.md)
- [Gold Range Bounce Breakout](../expert-advisors-mt5/gold-range-bounce-breakout.md)
- [ZigZag Point-B Breakout](../expert-advisors-mt5/zigzag-point-b-breakout.md)
- [ZigZag SR Filtered Breakout](../expert-advisors-mt5/zigzag-sr-filtered-breakout.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
