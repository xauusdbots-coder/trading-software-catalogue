# XAUUSD BOTS Round Number FVG

`MT5` `MQL5` `Expert Advisor`

Places stop orders at round-number levels on gold and uses a fair value gap as the qualifying filter.

### Product Overview

Round Number FVG is an Expert Advisor for MetaTrader 5, classified as **fair value gap at round numbers**. It belongs to the [ICT / SMC Strategies](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | ICT / SMC Strategies |
| Type | Fair value gap at round numbers |
| Component | Expert Advisor |
| Language | MQL5 |

### Trading Concepts

- Fair Value Gap
- Psychological Levels
- Pending Orders

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Pending stop order entries
- Round-number level mapping
- Fair value gap filter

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

### Related Research

- [Psych Level Liquidity](../ict-smc-strategies/psych-level-liquidity.md)
- [Psych Sweep MSS FVG](../ict-smc-strategies/psych-sweep-mss-fvg.md)
- [Psych Sweep Reclaim Limit](../ict-smc-strategies/psych-sweep-reclaim-limit.md)
- [Psych Sweep Stop Orders](../ict-smc-strategies/psych-sweep-stop-orders.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
