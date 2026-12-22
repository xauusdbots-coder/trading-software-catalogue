# XAUUSD BOTS Dynamic Liquidity Mirror

`MT5` `MQL5` `Expert Advisor` `v1.03`

Mirrors the direction of the Dynamic Liquidity engine so both sides of the same liquidity idea can be researched.

### Product Overview

Dynamic Liquidity Mirror is an Expert Advisor for MetaTrader 5, classified as **mirrored liquidity sweep**. It belongs to the [ICT / SMC Strategies](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | ICT / SMC Strategies |
| Type | Mirrored liquidity sweep |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.03 |

### Trading Concepts

- Liquidity Sweep
- Fair Value Gap
- Contrarian Research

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

Product page: [Dynamic Liquidity Mirror on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-dynamic-liquidity-mirror-v103-mt5-reversed-liquidity-sweep-ea-mql5-source-code)

### Related Research

- [CRT Protocol](../ict-smc-strategies/crt-protocol.md)
- [Dynamic Liquidity Score](../ict-smc-strategies/dynamic-liquidity-score.md)
- [ICT Sweep Reversed Regime](../ict-smc-strategies/ict-sweep-reversed-regime.md)
- [ICT Sweep Reversed Trail](../ict-smc-strategies/ict-sweep-reversed-trail.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
