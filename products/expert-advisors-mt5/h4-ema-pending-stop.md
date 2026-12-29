# XAUUSD BOTS H4 EMA Pending Stop

`MT5` `MQL5` `Expert Advisor` `v1.10`

Combines H4 candle direction with moving-average position to stage pending stop orders.

### Free Demo Download

- **[Download XAUUSDBOTS_H4_EMA_Pending_Stop_1.10_DEMO.ex5](https://github.com/xauusdbots-coder/trading-software-catalogue/raw/main/demo-ex5/XAUUSDBOTS_H4_EMA_Pending_Stop_1.10_DEMO.ex5)**

This compiled `.ex5` runs on **demo accounts** and in the Strategy Tester only. It will not start on a live account. [How to install it](../../demo-ex5/README.md#how-to-install).

Want the full, editable `.mq5` source code? **[Join the XAUUSD BOTS Discord](https://discord.gg/Qrby4Pda3N)**. Membership unlocks a library of 200+ source codes.

### Product Overview

H4 EMA Pending Stop is an Expert Advisor for MetaTrader 5, classified as **H4 candle and average breakout**. It belongs to the [MT5 Expert Advisors](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | MT5 Expert Advisors |
| Type | H4 candle and average breakout |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.10 |

### Trading Concepts

- Breakout
- Moving Average
- Pending Orders

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.

Standard MetaTrader 5 indicators in use: Moving averages.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Pending stop order entries
- Trailing stop management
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

Product page: [H4 EMA Pending Stop on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-h4-ema-pending-stop-v110-mt5-h4-candle-and-ema-pending-stop-order-ea-with-money-management-mql5-source-code)

### Related Research

- [H4 EMA Breakout](../expert-advisors-mt5/h4-ema-breakout.md)
- [ABCD Fib Failure Breakout](../expert-advisors-mt5/abcd-fib-failure-breakout.md)
- [ATR ZigZag Breakout](../expert-advisors-mt5/atr-zigzag-breakout.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
