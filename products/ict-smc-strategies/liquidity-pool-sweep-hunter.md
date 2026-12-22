# XAUUSD BOTS Liquidity Pool Sweep Hunter

`MT5` `MQL5` `Expert Advisor` `v1.01`

Finds imbalance zones and swing liquidity pools on gold, with volatility-based risk control.

### Product Overview

Liquidity Pool Sweep Hunter is an Expert Advisor for MetaTrader 5, classified as **liquidity pool sweep**. It belongs to the [ICT / SMC Strategies](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | ICT / SMC Strategies |
| Type | Liquidity pool sweep |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.01 |

### Trading Concepts

- Smart Money Concepts
- Fair Value Gap
- Liquidity Pools

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.

Standard MetaTrader 5 indicators in use: ATR.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Market execution
- Risk-based position sizing options
- Limits on open positions or orders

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

Product page: [Liquidity Pool Sweep Hunter on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-liquidity-pool-sweep-hunter-v101-mt5-gold-ea-trading-liquidity-sweeps-and-fair-value-gap-zones-with-atr-risk-mql5-source-code)

### Related Research

- [Liquidity Fusion](../ict-smc-strategies/liquidity-fusion.md)
- [HTF FVG CISD Retest](../ict-smc-strategies/htf-fvg-cisd-retest.md)
- [ICT SMC Seven Confluence](../ict-smc-strategies/ict-smc-seven-confluence.md)
- [ICT SMC Seven Confluence Plus](../ict-smc-strategies/ict-smc-seven-confluence-plus.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
