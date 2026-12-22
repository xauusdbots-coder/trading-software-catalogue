# XAUUSD BOTS HTF FVG CISD Retest

`MT5` `MQL5` `Expert Advisor` `v1.00`

Uses a higher-timeframe fair value gap for location and a change in state of delivery for confirmation, then waits for the retest.

### Product Overview

HTF FVG CISD Retest is an Expert Advisor for MetaTrader 5, classified as **smart money retest**. It belongs to the [ICT / SMC Strategies](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | ICT / SMC Strategies |
| Type | Smart money retest |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.00 |

### Trading Concepts

- Smart Money Concepts
- Fair Value Gap
- CISD
- Premium and Discount

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Pending stop order entries
- Limit order entries
- Spread check before trading
- Trading session control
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

Product page: [HTF FVG CISD Retest on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-htf-fvg-cisd-retest-v100-mt5-smart-money-fvg-and-cisd-ea-mql5-source-code)

### Related Research

- [ICT SMC Seven Confluence](../ict-smc-strategies/ict-smc-seven-confluence.md)
- [ICT SMC Seven Confluence Plus](../ict-smc-strategies/ict-smc-seven-confluence-plus.md)
- [ICT2022 CISD FVG](../ict-smc-strategies/ict2022-cisd-fvg.md)
- [Liquidity Fusion](../ict-smc-strategies/liquidity-fusion.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
