# XAUUSD BOTS Dynamic Liquidity Score

`MT5` `MQL5` `Expert Advisor` `v1.01`

Maps fair value gaps and swing liquidity pools, then ranks each zone with a dynamic score before acting on a sweep.

### Product Overview

Dynamic Liquidity Score is an Expert Advisor for MetaTrader 5, classified as **scored liquidity sweep**. It belongs to the [ICT / SMC Strategies](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | ICT / SMC Strategies |
| Type | Scored liquidity sweep |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.01 |

### Trading Concepts

- Liquidity Sweep
- Fair Value Gap
- Zone Scoring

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

Product page: [Dynamic Liquidity Score on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-dynamic-liquidity-score-v101-mt5-fvg-and-liquidity-pool-sweep-ea-mql5-source-code)

### Related Research

- [CRT Protocol](../ict-smc-strategies/crt-protocol.md)
- [Dynamic Liquidity Mirror](../ict-smc-strategies/dynamic-liquidity-mirror.md)
- [ICT2022 CISD FVG](../ict-smc-strategies/ict2022-cisd-fvg.md)
- [Psych Sweep MSS FVG](../ict-smc-strategies/psych-sweep-mss-fvg.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
