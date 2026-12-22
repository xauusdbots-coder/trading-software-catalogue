# XAUUSD BOTS Psych R Limit

`MT5` `MQL5` `Expert Advisor` `v1.00`

Maintains limit orders at the nearest round-number levels above and below the market.

### Product Overview

Psych R Limit is an Expert Advisor for MetaTrader 5, classified as **psychological level limit orders**. It belongs to the [MT5 Expert Advisors](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | MT5 Expert Advisors |
| Type | Psychological level limit orders |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.00 |

### Trading Concepts

- Psychological Levels
- Limit Orders

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.

Standard MetaTrader 5 indicators in use: ATR.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Limit order entries
- Risk-based position sizing options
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

Product page: [Psych R Limit on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-psych-r-limit-v100-mt5-gold-psychological-level-limit-order-fade-ea-mql5-source-code)

### Related Research

- [Psych R Fade](../expert-advisors-mt5/psych-r-fade.md)
- [Psych 50 Level Grid](../expert-advisors-mt5/psych-50-level-grid.md)
- [Psych Continuation Reversal](../expert-advisors-mt5/psych-continuation-reversal.md)
- [Psych Daily Stop](../expert-advisors-mt5/psych-daily-stop.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
