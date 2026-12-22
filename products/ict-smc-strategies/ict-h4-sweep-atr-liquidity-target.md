# XAUUSD BOTS ICT H4 Sweep ATR Liquidity Target

`MT5` `MQL5` `Expert Advisor` `v1.00`

Tunes the sweep model for H4 gold charts, focusing on untaken swings and using opposing liquidity as the objective.

### Product Overview

ICT H4 Sweep ATR Liquidity Target is an Expert Advisor for MetaTrader 5, classified as **H4 liquidity sweep**. It belongs to the [ICT / SMC Strategies](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | ICT / SMC Strategies |
| Type | H4 liquidity sweep |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.00 |

### Trading Concepts

- ICT
- Liquidity Sweep
- Volatility

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.

Standard MetaTrader 5 indicators in use: ATR, Moving averages.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Market execution
- Trailing stop management
- Break-even protection
- Risk-based position sizing options
- Spread check before trading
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

Product page: [ICT H4 Sweep ATR Liquidity Target on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-ict-h4-sweep-atr-liquidity-target-v100-mt5-h4-liquidity-sweep-ea-with-atr-filters-opposite-liquidity-target-breakeven-and-risk-sizing-mql5-)

### Related Research

- [CRT Protocol](../ict-smc-strategies/crt-protocol.md)
- [ICT Sweep Classic](../ict-smc-strategies/ict-sweep-classic.md)
- [ICT Sweep HTF Bias Lite](../ict-smc-strategies/ict-sweep-htf-bias-lite.md)
- [ICT Sweep HTF Regime Gate](../ict-smc-strategies/ict-sweep-htf-regime-gate.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
