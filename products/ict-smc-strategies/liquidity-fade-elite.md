# XAUUSD BOTS Liquidity Fade Elite

`MT5` `MQL5` `Expert Advisor` `v1.10`

Ranks liquidity zones by quality and fades only the strongest group, with partial exits and daily loss control.

### Product Overview

Liquidity Fade Elite is an Expert Advisor for MetaTrader 5, classified as **liquidity zone fade**. It belongs to the [ICT / SMC Strategies](README.md) section of the XAUUSD BOTS catalogue.

### Strategy Classification

| Field | Detail |
|---|---|
| Category | ICT / SMC Strategies |
| Type | Liquidity zone fade |
| Component | Expert Advisor |
| Language | MQL5 |
| Documented version | 1.10 |

### Trading Concepts

- Smart Money Concepts
- Liquidity Zones
- Mean Reversion

### Technical Architecture

- **Signal layer:** evaluates market conditions and qualifies a setup.
- **Execution layer:** validates and submits orders to the terminal.
- **Management layer:** supervises open positions until exit.
- **Protection layer:** applies account-level limits above the strategy logic.

Standard MetaTrader 5 indicators in use: ATR, Moving averages.

### Supported Platforms

- MetaTrader 5 (MQL5)

### Key Features

- Market execution
- Partial position closing
- Trailing stop management
- Break-even protection
- Risk-based position sizing options
- Daily loss control
- Limits on open positions or orders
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

Product page: [Liquidity Fade Elite on xauusdbots.com](https://xauusdbots.com/product/xauusdbots-liquidity-fade-elite-v110-mt5-scored-liquidity-zone-reversal-ea-for-gold-mql5-source-code)

### Related Research

- [HTF FVG CISD Retest](../ict-smc-strategies/htf-fvg-cisd-retest.md)
- [ICT SMC Seven Confluence](../ict-smc-strategies/ict-smc-seven-confluence.md)
- [ICT SMC Seven Confluence Plus](../ict-smc-strategies/ict-smc-seven-confluence-plus.md)
- [ICT SMC Telegram Signal](../ict-smc-strategies/ict-smc-telegram-signal.md)

[Category](README.md) · [Full index](../../MASTER_PRODUCT_INDEX.md) · [Catalogue home](../../README.md)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
