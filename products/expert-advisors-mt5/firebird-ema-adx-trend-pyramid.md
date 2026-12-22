# XAUUSD BOTS Firebird EMA ADX Trend Pyramid

`MT5` `MQL5` `Expert Advisor` `v5.23`

Follows moving-average direction with trend-strength and volume filters, adding positions in stages and closing on reversal.

### Product Overview

Firebird EMA ADX Trend Pyramid is an Expert Advisor for MetaTrader 5, classified as **trend following with pyramiding**. It belongs to the [MT5 Expert Advisors](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | MT5 Expert Advisors |
| Type | Trend following with pyramiding |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 5.23 |

### Trading Concepts

- Trend Following
- Pyramiding
- Volume Filter

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.

Standard MetaTrader 5 indicators in use: ATR, Moving averages, ADX.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Market execution
- Basket-level position management
- Limits on open positions or orders
- Spread check before trading
- Higher-timeframe context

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

Product page: [Firebird EMA ADX Trend Pyramid on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-firebird-ema-adx-trend-pyramid-v523-mt5-trend-following-pyramiding-ea-with-volume-filter-and-basket-protection-mql5-source-code)

### Related Research

- [Gold EMA Pullback ADX Trend](../expert-advisors-mt5/gold-ema-pullback-adx-trend.md)
- [Gold EMA Pullback HTF Trend](../expert-advisors-mt5/gold-ema-pullback-htf-trend.md)
- [Gold EMA Pullback News Filter](../expert-advisors-mt5/gold-ema-pullback-news-filter.md)
- [Gold EMA Pullback Scalper](../expert-advisors-mt5/gold-ema-pullback-scalper.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
