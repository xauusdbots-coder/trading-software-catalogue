# XAUUSD BOTS CRT Protocol

`MT5` `MQL5` `Expert Advisor` `v1.00`

Builds New York-aligned range candles, then scores each setup against a structured protocol before allowing an entry.

### Free Demo Download

- **[Download XAUUSDBOTS_CRT_Protocol_1.00_DEMO.ex5](https://github.com/xauusdbots-coder/trading-software-catalogue/raw/main/demo-ex5/XAUUSDBOTS_CRT_Protocol_1.00_DEMO.ex5)**

This compiled `.ex5` runs on **demo accounts** and in the Strategy Tester only. It will not start on a live account. [How to install it](../../demo-ex5/README.md#how-to-install).

Want the full, editable `.mq5` source code? **[Join the XAUUSD BOTS Discord](https://discord.gg/Qrby4Pda3N)**. Membership unlocks a library of 200+ source codes.

### Product Overview

CRT Protocol is an Expert Advisor for MetaTrader 5, classified as **Candle Range Theory**. It belongs to the [ICT / SMC Strategies](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | ICT / SMC Strategies |
| Type | Candle Range Theory |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.00 |

### Trading Concepts

- Candle Range Theory
- ICT
- Liquidity Sweep
- Fair Value Gap

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.

Standard MetaTrader 5 indicators in use: Moving averages.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Limit order entries
- Market execution
- Partial position closing
- Break-even protection
- Risk-based position sizing options
- Limits on open positions or orders
- Spread check before trading
- Trading session control
- Higher-timeframe context
- State saved between terminal restarts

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

Product page: [CRT Protocol on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-crt-protocol-v100-mt5-candle-range-theory-ea-with-protocol-scoring-mql5-source-code)

### Related Research

- [ICT2022 CISD FVG](../ict-smc-strategies/ict2022-cisd-fvg.md)
- [Sweep FVG CISD Model](../ict-smc-strategies/sweep-fvg-cisd-model.md)
- [Candle Range Theory](../ict-smc-strategies/candle-range-theory.md)
- [Dynamic Liquidity Mirror](../ict-smc-strategies/dynamic-liquidity-mirror.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
