# Technology Stack

| Layer | Technology | Use |
|---|---|---|
| Trading platform | MetaTrader 5 | Execution, testing and charting for every documented product |
| Core language | MQL5 | Expert Advisors, indicators, scripts and utilities |
| Research language | Python | External signal engines and data tools that connect to MetaTrader 5 |
| Prototyping | TradingView Pine Script | Origin of several models later rebuilt in MQL5 |
| Messaging | Telegram, Discord | Alerts, signals and trade reports |
| Integration | Files, sockets, web requests | Links between terminals, dashboards and external services |

## Engineering Themes

- **Separation of concerns.** Signal, execution and position management are treated as different problems.
- **Execution awareness.** Many systems check spread before trading, because a signal is only as good as its fill.
- **Account protection.** Daily loss, drawdown and session controls appear across the collection.
- **Closed-candle research.** Several swing and order block models are built to avoid repainting.

The current documentation covers MetaTrader 5. Other platforms will be listed only when a documented product supports them.

## Source Code Access

**Interested in exploring the actual implementation?**

This repository holds documentation and [free demo versions](demo-ex5/README.md). It does not hold source code. The source-code collection is available to members of the private Discord community. Join the community to access the collection.

**[Join the private Discord community](https://discord.gg/Qrby4Pda3N)** · [xauusdbots.com](https://xauusdbots.com/)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
