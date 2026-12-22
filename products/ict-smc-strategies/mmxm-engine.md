# XAUUSD BOTS MMXM Engine

`MT5` `MQL5` `Expert Advisor` `v1.31`

Models the phases of an ICT market maker sequence and trades one setup at a time.

### Product Overview

MMXM Engine is an Expert Advisor for MetaTrader 5, classified as **market maker model**. It belongs to the [ICT / SMC Strategies](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | ICT / SMC Strategies |
| Type | Market maker model |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.31 |

### Trading Concepts

- ICT
- Market Maker Model
- Fair Value Gap

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.

Standard MetaTrader 5 indicators in use: ATR.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Pending stop order entries
- Market execution
- Spread check before trading
- Higher-timeframe context
- Cooldown or pause control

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

Product page: [MMXM Engine on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-mmxm-engine-v131-mt5-ict-market-maker-model-ea-with-multi-timeframe-structure-mql5-source-code)

### Related Research

- [CRT Protocol](../ict-smc-strategies/crt-protocol.md)
- [ICT SMC Seven Confluence](../ict-smc-strategies/ict-smc-seven-confluence.md)
- [ICT SMC Seven Confluence Plus](../ict-smc-strategies/ict-smc-seven-confluence-plus.md)
- [ICT2022 CISD FVG](../ict-smc-strategies/ict2022-cisd-fvg.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
