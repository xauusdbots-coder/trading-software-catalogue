# XAUUSD BOTS Killzone Timing Liquidity

`MT5` `MQL5` `Expert Advisor` `v1.50`

Aligns three timeframes during active killzones, combining zones with recent liquidity events and Discord alerts.

### Product Overview

Killzone Timing Liquidity is an Expert Advisor for MetaTrader 5, classified as **killzone timing with liquidity**. It belongs to the [ICT / SMC Strategies](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | ICT / SMC Strategies |
| Type | Killzone timing with liquidity |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.50 |

### Trading Concepts

- ICT
- Killzones
- Order Block
- Fair Value Gap
- Multi-Timeframe

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.

Standard MetaTrader 5 indicators in use: ATR.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Market execution
- Trailing stop management
- Risk-based position sizing options
- Limits on open positions or orders
- Trading session control
- Higher-timeframe context
- Discord messaging
- On-chart information panel

### Intended Applications

Researching how ICT and Smart Money Concepts can be expressed as testable, rule-based software.

Suited to:

- ICT and SMC traders moving from discretionary to rule-based work
- MQL5 developers building smart money tools
- Researchers testing market structure ideas

### Development Notes

- Messaging features need the user's own bot token or webhook.
- Supplied as source code for self-directed study. Compile and test it in your own environment.

### Access to Source Code

**Interested in exploring the actual implementation?**

The source code is not hosted on GitHub. The XAUUSD BOTS source-code collection is available to members of the private Discord community.

**[Join the private Discord community](https://discord.gg/Qrby4Pda3N)**

Website: [xauusdbots.com](https://xauusdbots.com/)

Product page: [Killzone Timing Liquidity on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-killzone-timing-liquidity-v150-mt5-smart-money-killzone-ea-with-internalexternal-liquidity-sweeps-mql5-source-code)

### Related Research

- [Killzone Timing Model](../ict-smc-strategies/killzone-timing-model.md)
- [ICT SMC Seven Confluence](../ict-smc-strategies/ict-smc-seven-confluence.md)
- [ICT SMC Seven Confluence Plus](../ict-smc-strategies/ict-smc-seven-confluence-plus.md)
- [CRT Protocol](../ict-smc-strategies/crt-protocol.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
