# XAUUSD BOTS Psych Sweep Stop Orders

`MT5` `MQL5` `Expert Advisor` `v6.20`

Uses only stop orders at round-number levels, so price must move in the intended direction before a trade opens.

### Product Overview

Psych Sweep Stop Orders is an Expert Advisor for MetaTrader 5, classified as **sweep with stop orders**. It belongs to the [ICT / SMC Strategies](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | ICT / SMC Strategies |
| Type | Sweep with stop orders |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 6.20 |

### Trading Concepts

- Liquidity Sweep
- Psychological Levels
- Pending Orders

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.

Standard MetaTrader 5 indicators in use: ATR.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Pending stop order entries
- Spread check before trading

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

Product page: [Psych Sweep Stop Orders on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-psych-sweep-stop-orders-v620-mt5-gold-psychological-level-liquidity-sweep-ea-with-stop-entries-mql5-source-code)

### Related Research

- [ICT Sweep Psych Level Entries](../ict-smc-strategies/ict-sweep-psych-level-entries.md)
- [Psych Sweep Displacement](../ict-smc-strategies/psych-sweep-displacement.md)
- [Psych Sweep MSS FVG](../ict-smc-strategies/psych-sweep-mss-fvg.md)
- [Psych Sweep MTF Bias](../ict-smc-strategies/psych-sweep-mtf-bias.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
