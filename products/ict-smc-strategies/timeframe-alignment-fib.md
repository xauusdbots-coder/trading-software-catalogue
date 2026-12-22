# XAUUSD BOTS Timeframe Alignment Fib

`MT5` `MQL5` `Expert Advisor`

Aligns higher-timeframe bias with a change in delivery, then looks for a Fibonacci retracement entry.

### Product Overview

Timeframe Alignment Fib is an Expert Advisor for MetaTrader 5, classified as **ICT timeframe alignment**. It belongs to the [ICT / SMC Strategies](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | ICT / SMC Strategies |
| Type | ICT timeframe alignment |
| Component | Expert Advisor |
| Language | MQL5 |

### Trading Concepts

- ICT
- Multi-Timeframe Bias
- CISD
- Fibonacci
- Fair Value Gap

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Limit order entries
- Higher-timeframe context
- Risk-based position sizing options
- Spread check before trading
- Trading session control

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

- [ICT2022 CISD FVG](../ict-smc-strategies/ict2022-cisd-fvg.md)
- [Sweep FVG CISD Model](../ict-smc-strategies/sweep-fvg-cisd-model.md)
- [CRT Protocol](../ict-smc-strategies/crt-protocol.md)
- [HTF FVG CISD Retest](../ict-smc-strategies/htf-fvg-cisd-retest.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
