# XAUUSD BOTS Regime Liquidity Sweep

`MT5` `MQL5` `Expert Advisor` `v3.03`

Improves swing qualification in the regime-filtered sweep model so minor swings carry less weight.

### Free Demo Download

- **[Download XAUUSDBOTS_Regime_Liquidity_Sweep_3.03_DEMO.ex5](https://github.com/xauusdbots-coder/trading-software-catalogue/raw/main/demo-ex5/XAUUSDBOTS_Regime_Liquidity_Sweep_3.03_DEMO.ex5)**

This compiled `.ex5` runs on **demo accounts** and in the Strategy Tester only. It will not start on a live account. [How to install it](../../demo-ex5/README.md#how-to-install).

Want the full, editable `.mq5` source code? **[Join the XAUUSD BOTS Discord](https://discord.gg/Qrby4Pda3N)**. Membership unlocks a library of 200+ source codes.

### Product Overview

Regime Liquidity Sweep is an Expert Advisor for MetaTrader 5, classified as **regime-filtered sweep with swing strength**. It belongs to the [ICT / SMC Strategies](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | ICT / SMC Strategies |
| Type | Regime-filtered sweep with swing strength |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 3.03 |

### Trading Concepts

- ICT
- Liquidity Sweep
- Market Regime
- SuperTrend

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.

Standard MetaTrader 5 indicators in use: ATR, Moving averages.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Market execution
- Spread check before trading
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

Product page: [Regime Liquidity Sweep on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-regime-liquidity-sweep-v303-mt5-ict-liquidity-sweep-ea-with-market-regime-filter-mql5-source-code)

### Related Research

- [ICT Sweep Regime Filter](../ict-smc-strategies/ict-sweep-regime-filter.md)
- [ICT Sweep HTF Regime Gate](../ict-smc-strategies/ict-sweep-htf-regime-gate.md)
- [ICT Sweep Regime Visual Breakeven](../ict-smc-strategies/ict-sweep-regime-visual-breakeven.md)
- [CRT Protocol](../ict-smc-strategies/crt-protocol.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
