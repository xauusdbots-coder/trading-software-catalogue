# XAUUSD BOTS Psych Sweep Reclaim Limit

`MT5` `MQL5` `Expert Advisor` `v1.00`

Waits for a full sweep-to-retracement sequence and enters by limit order, with later levels as staged targets.

### Free Demo Download

- **[Download XAUUSDBOTS_Psych_Sweep_Reclaim_Limit_1.00_DEMO.ex5](https://github.com/xauusdbots-coder/trading-software-catalogue/raw/main/demo-ex5/XAUUSDBOTS_Psych_Sweep_Reclaim_Limit_1.00_DEMO.ex5)**

This compiled `.ex5` runs on **demo accounts** and in the Strategy Tester only. It will not start on a live account. [How to install it](../../demo-ex5/README.md#how-to-install).

Want the full, editable `.mq5` source code? **[Join the XAUUSD BOTS Discord](https://discord.gg/Qrby4Pda3N)**. Membership unlocks a library of 200+ source codes.

### Product Overview

Psych Sweep Reclaim Limit is an Expert Advisor for MetaTrader 5, classified as **sweep and reclaim**. It belongs to the [ICT / SMC Strategies](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | ICT / SMC Strategies |
| Type | Sweep and reclaim |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.00 |

### Trading Concepts

- Liquidity Sweep
- Market Structure Shift
- Fair Value Gap
- Psychological Levels

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.

Standard MetaTrader 5 indicators in use: ATR.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Limit order entries
- Market execution
- Partial position closing
- Three-stage profit targets
- Risk-based position sizing options
- Spread check before trading
- Trading session control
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

Product page: [Psych Sweep Reclaim Limit on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-psych-sweep-reclaim-limit-v100-mt5-gold-round-number-sweep-reclaim-and-limit-entry-ea-mql5-source-code)

### Related Research

- [Psych Sweep MSS FVG](../ict-smc-strategies/psych-sweep-mss-fvg.md)
- [Psych Sweep MTF Bias](../ict-smc-strategies/psych-sweep-mtf-bias.md)
- [CRT Protocol](../ict-smc-strategies/crt-protocol.md)
- [Dynamic Liquidity Mirror](../ict-smc-strategies/dynamic-liquidity-mirror.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
