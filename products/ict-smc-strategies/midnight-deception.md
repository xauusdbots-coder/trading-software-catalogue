# XAUUSD BOTS Midnight Deception

`MT5` `MQL5` `Expert Advisor` `v1.00`

Watches for a raid on the Asian session range around the New York midnight open and requires a structure shift before it considers a reversal trade.

### Free Demo Download

- **[Download XAUUSDBOTS_Midnight_Deception_1.00_DEMO.ex5](https://github.com/xauusdbots-coder/trading-software-catalogue/raw/main/demo-ex5/XAUUSDBOTS_Midnight_Deception_1.00_DEMO.ex5)**

This compiled `.ex5` runs on **demo accounts** and in the Strategy Tester only. It will not start on a live account. [How to install it](../../demo-ex5/README.md#how-to-install).

Want the full, editable `.mq5` source code? **[Join the XAUUSD BOTS Discord](https://discord.gg/Qrby4Pda3N)**. Membership unlocks a library of 200+ source codes.

### Product Overview

Midnight Deception is an Expert Advisor for MetaTrader 5, classified as **ICT Judas swing reversal**. It belongs to the [ICT / SMC Strategies](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | ICT / SMC Strategies |
| Type | ICT Judas swing reversal |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.00 |

### Trading Concepts

- ICT
- Liquidity Sweep
- Asian Range
- Market Structure Shift

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.
- **Protection layer:** applies account-level limits above the strategy logic.

Standard MetaTrader 5 indicators in use: ATR.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Market execution
- Partial position closing
- Trailing stop management
- Break-even protection
- Risk-based position sizing options
- Daily loss control
- Drawdown or emergency protection
- Limits on open positions or orders
- Spread check before trading
- Trading session control
- Economic calendar integration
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

Product page: [Midnight Deception on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-midnight-deception-v100-mt5-ict-judas-swing-ea-for-gold-with-asian-range-raid-and-structure-shift-confirmation-mql5-source-code)

### Related Research

- [ICT Sweep MSS Confirmation](../ict-smc-strategies/ict-sweep-mss-confirmation.md)
- [CRT Protocol](../ict-smc-strategies/crt-protocol.md)
- [ICT H4 Sweep ATR Liquidity Target](../ict-smc-strategies/ict-h4-sweep-atr-liquidity-target.md)
- [ICT Sweep Classic](../ict-smc-strategies/ict-sweep-classic.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
