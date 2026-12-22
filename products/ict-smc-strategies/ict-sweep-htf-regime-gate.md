# XAUUSD BOTS ICT Sweep HTF Regime Gate

`MT5` `MQL5` `Expert Advisor` `v1.00`

Checks the higher-timeframe market regime before a sweep is allowed to become a trade.

### Product Overview

ICT Sweep HTF Regime Gate is an Expert Advisor for MetaTrader 5, classified as **regime-filtered liquidity sweep**. It belongs to the [ICT / SMC Strategies](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | ICT / SMC Strategies |
| Type | Regime-filtered liquidity sweep |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.00 |

### Trading Concepts

- ICT
- Liquidity Sweep
- Market Regime

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.

Standard MetaTrader 5 indicators in use: ATR, Moving averages.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Market execution
- Spread check before trading
- Higher-timeframe context

### Intended Applications

Researching how ICT and Smart Money Concepts can be expressed as testable, rule-based software.

Suited to:

- ICT and SMC traders moving from discretionary to rule-based work
- MQL5 developers building smart money tools
- Researchers testing market structure ideas

### Development Notes

- Settings are exposed as inputs, so behaviour can be adjusted without editing the code.
- Supplied as source code for self-directed study. Compile and test it in your own environment.

### Access to Source Code

**Interested in exploring the actual implementation?**

The source code is not hosted on GitHub. The XAUUSD BOTS source-code collection is available to members of the private Discord community.

**[Join the private Discord community](https://discord.gg/Qrby4Pda3N)**

Website: [xauusdbots.com](https://xauusdbots.com/)

Product page: [ICT Sweep HTF Regime Gate on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-ict-sweep-htf-regime-gate-v100-mt5-liquidity-sweep-reversal-ea-with-higher-timeframe-bias-and-regime-confidence-filter-mql5-source-code)

### Related Research

- [ICT Sweep Regime Filter](../ict-smc-strategies/ict-sweep-regime-filter.md)
- [ICT Sweep Regime Visual Breakeven](../ict-smc-strategies/ict-sweep-regime-visual-breakeven.md)
- [Regime Liquidity Sweep](../ict-smc-strategies/regime-liquidity-sweep.md)
- [CRT Protocol](../ict-smc-strategies/crt-protocol.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
