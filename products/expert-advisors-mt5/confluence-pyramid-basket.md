# XAUUSD BOTS Confluence Pyramid Basket

`MT5` `MQL5` `Expert Advisor` `v1.00`

Combines adaptive SuperTrend, market-state and structure readings, then manages multiple positions as one basket.

### Free Demo Download

- **[Download XAUUSDBOTS_Confluence_Pyramid_Basket_1.00_DEMO.ex5](https://github.com/xauusdbots-coder/trading-software-catalogue/raw/main/demo-ex5/XAUUSDBOTS_Confluence_Pyramid_Basket_1.00_DEMO.ex5)**

This compiled `.ex5` runs on **demo accounts** and in the Strategy Tester only. It will not start on a live account. [How to install it](../../demo-ex5/README.md#how-to-install).

Want the full, editable `.mq5` source code? **[Join the XAUUSD BOTS Discord](https://discord.gg/Qrby4Pda3N)**. Membership unlocks a library of 200+ source codes.

### Product Overview

Confluence Pyramid Basket is an Expert Advisor for MetaTrader 5, classified as **multi-factor confluence with pyramiding**. It belongs to the [MT5 Expert Advisors](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | MT5 Expert Advisors |
| Type | Multi-factor confluence with pyramiding |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.00 |

### Trading Concepts

- Confluence
- SuperTrend
- Break of Structure

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.

Standard MetaTrader 5 indicators in use: ATR, Moving averages, RSI, ADX.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Market execution
- Trailing stop management
- Basket-level position management
- Spread check before trading
- Cooldown or pause control
- File-based data exchange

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

Product page: [Confluence Pyramid Basket on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-confluence-pyramid-basket-v100-mt5-gold-regime-adaptive-supertrend-bos-pyramiding-ea-mql5-source-code)

### Related Research

- [Confluence Single Entry](../expert-advisors-mt5/confluence-single-entry.md)
- [Confluence Triple Target](../expert-advisors-mt5/confluence-triple-target.md)
- [Five-Signal Confluence](../expert-advisors-mt5/five-signal-confluence.md)
- [Regime SuperTrend](../expert-advisors-mt5/regime-supertrend.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
