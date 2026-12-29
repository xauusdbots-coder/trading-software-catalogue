# Products

| Category | Documented | Focus |
|---|---:|---|
| [MT5 Expert Advisors](products/expert-advisors-mt5/README.md) | 129 | Automated trading systems written in MQL5: breakout, trend, mean reversion, grid, hedge and scalping research. |
| [ICT / SMC Strategies](products/ict-smc-strategies/README.md) | 59 | Liquidity, market structure, fair value gap and order block models for MetaTrader 5. |
| [Indicators](products/indicators/README.md) | 7 | Chart indicators and on-chart information panels for MetaTrader 5. |
| [Scripts](products/scripts/README.md) | 1 | Single-run MQL5 utilities. |
| [Trading Tools](products/other-trading-tools/README.md) | 19 | Trade copiers, alerting, reporting, account protection and data tools for MetaTrader 5. |

## MT5 Expert Advisors

- **[ABCD Deep Retracement](products/expert-advisors-mt5/abcd-deep-retracement.md)**: Trades the pullback of a completed swing leg using non-repainting ZigZag points, dividing each setup into three positions with staged targets.
- **[ABCD Fib Failure Breakout](products/expert-advisors-mt5/abcd-fib-failure-breakout.md)**: Tracks a ZigZag A-B-C sequence and trades the breakout that follows when the expected Fibonacci reaction fails.
- **[ABCD Retracement Flip](products/expert-advisors-mt5/abcd-retracement-flip.md)**: Enters on the retracement of a swing leg and includes a flip switch, so the same setup can be researched as a continuation or as a reversal.
- **[ATR ZigZag Breakout](products/expert-advisors-mt5/atr-zigzag-breakout.md)**: Uses volatility-scaled swings to define structure, then positions pending orders for a break of the most recently confirmed swing.
- **[Auction Market Theory](products/expert-advisors-mt5/auction-market-theory.md)**: Separates balanced from imbalanced conditions, fading failed auctions in balance and following momentum when the market is out of balance.
- **[BB Channel Pro](products/expert-advisors-mt5/bb-channel-pro.md)**: Looks for price stretched to the edge of its channel and manages the return with several independent exit filters.
- **[BB RSI Stop Scalper](products/expert-advisors-mt5/bb-rsi-stop-scalper.md)**: Uses Bollinger Bands and RSI to spot stretched price, then places pending stop orders and trails the position.
- **[BB Squeeze Trend Breakout](products/expert-advisors-mt5/bb-squeeze-trend-breakout.md)**: Waits for volatility to compress, then trades the expansion when trend and momentum filters agree.
- **[CCI Extreme Rejection](products/expert-advisors-mt5/cci-extreme-rejection.md)**: Identifies stretched rallies and sell-offs with CCI and trades the rejection, using a moving-average filter for context.
- **[Chart Arrow Signal Trader](products/expert-advisors-mt5/chart-arrow-signal-trader.md)**: Reads buy and sell objects drawn by a chart indicator and turns them into managed trades, automating indicators that have no trading code.
- **[Confluence Pyramid Basket](products/expert-advisors-mt5/confluence-pyramid-basket.md)**: Combines adaptive SuperTrend, market-state and structure readings, then manages multiple positions as one basket.
- **[Confluence Single Entry](products/expert-advisors-mt5/confluence-single-entry.md)**: A one-position-at-a-time confluence engine that needs trend, market state and structure to line up before it opens a trade.
- **[Confluence Triple Target](products/expert-advisors-mt5/confluence-triple-target.md)**: Counts weighted confirmations from several classic indicators behind a VWAP filter, and splits the exit across three targets.
- **[Consolidation Breakout](products/expert-advisors-mt5/consolidation-breakout.md)**: Detects quiet consolidation phases and trades the break when momentum and moving-average direction support it.
- **[Currency Strength Matrix](products/expert-advisors-mt5/currency-strength-matrix.md)**: Compares the relative strength of multiple currencies in one matrix and uses the result to choose which pairs to trade.
- **[Daily Breakout Pullback](products/expert-advisors-mt5/daily-breakout-pullback.md)**: Defines a breakout on the higher timeframe and waits for a pullback, instead of chasing the initial move.
- **[Daily Pivot Touch](products/expert-advisors-mt5/daily-pivot-touch.md)**: Calculates classic daily pivots and trades the first interaction with a level using predefined exits.
- **[Deep Retrace Flag](products/expert-advisors-mt5/deep-retrace-flag.md)**: Looks for a deep hook-style retracement that develops into a flag, then trades the continuation.
- **[Delta Stop Scalper](products/expert-advisors-mt5/delta-stop-scalper.md)**: Works one direction at a time with pending stops that adapt to spread, keeping the logic compact and easy to study.
- **[Dual Line Grid](products/expert-advisors-mt5/dual-line-grid.md)**: Follows price with trailing buy and sell lines, using an averaging sequence to manage positions when the market moves against the first entry.
- **[Dual Line Straddle Daily Target](products/expert-advisors-mt5/dual-line-straddle-daily-target.md)**: A reversed take on the dual-line idea, using a constant lot size and daily profit and loss targets.
- **[Dynamic Recovery Grid](products/expert-advisors-mt5/dynamic-recovery-grid.md)**: Manages a one-direction basket with dynamic lot progression, news and session filters, and rebuilds its state after a restart. Recovery grids carry high drawdown risk.
- **[EMA Hedged Recovery Basket](products/expert-advisors-mt5/ema-hedged-recovery-basket.md)**: Takes its first direction from moving averages, then alternates sides as a recovery basket works toward a combined exit.
- **[Envelope Stop Breakout](products/expert-advisors-mt5/envelope-stop-breakout.md)**: Filters out ranging conditions and places pending stops around a moving-average envelope.
- **[Falcon MultiTF Momentum](products/expert-advisors-mt5/falcon-multitf-momentum.md)**: Looks for momentum agreement across several timeframes, with modes for scalping, day trading and longer holding periods.
- **[Fib Midpoint Breakout](products/expert-advisors-mt5/fib-midpoint-breakout.md)**: Calculates swing highs and lows automatically, derives the Fibonacci midpoint and stages pending orders around it.
- **[Firebird EMA ADX Trend Pyramid](products/expert-advisors-mt5/firebird-ema-adx-trend-pyramid.md)**: Follows moving-average direction with trend-strength and volume filters, adding positions in stages and closing on reversal.
- **[Firebird Envelope Basket Guard](products/expert-advisors-mt5/firebird-envelope-basket-guard.md)**: Adds floating-loss protection to the Firebird envelope engine, treating open positions as one managed basket.
- **[Firebird Envelope Dashboard](products/expert-advisors-mt5/firebird-envelope-dashboard.md)**: Pairs the Firebird envelope engine with an on-chart dashboard and buttons for live monitoring and control.
- **[Firebird Envelope Equity Target](products/expert-advisors-mt5/firebird-envelope-equity-target.md)**: Extends the Firebird basket engine with an equity objective and a filter for sideways conditions.
- **[Firebird Envelope Quick Target](products/expert-advisors-mt5/firebird-envelope-quick-target.md)**: A Firebird variant tuned toward quicker exits, with on-chart buttons and status panel.
- **[Firebird Envelope Reversion](products/expert-advisors-mt5/firebird-envelope-reversion.md)**: The compact core of the Firebird family: moving-average envelope reversion with averaging and a trailing exit.
- **[Firebird Envelope Session Basket](products/expert-advisors-mt5/firebird-envelope-session-basket.md)**: Adds session scheduling to the Firebird basket engine so activity can be limited to chosen market hours.
- **[Firebird Envelope Sideways Filter](products/expert-advisors-mt5/firebird-envelope-sideways-filter.md)**: Focuses the Firebird engine on range-friendly conditions and refines its risk handling.
- **[Firebird Envelope TP SL](products/expert-advisors-mt5/firebird-envelope-tp-sl.md)**: Gives each Firebird position its own stop loss and take profit instead of depending only on a basket exit.
- **[Firebird Envelope Wide Target](products/expert-advisors-mt5/firebird-envelope-wide-target.md)**: A Firebird variant designed to hold for larger moves, with an on-chart dashboard for monitoring.
- **[Firebird Reversed Envelope Breakout](products/expert-advisors-mt5/firebird-reversed-envelope-breakout.md)**: Turns the Firebird reversion idea around and follows price as it leaves the envelope.
- **[Five-Signal Confluence](products/expert-advisors-mt5/five-signal-confluence.md)**: Combines RSI, Stochastic, SuperTrend, CCI and price action into one confirmation count, with partial position closing.
- **[Flip Martingale](products/expert-advisors-mt5/flip-martingale.md)**: Switches direction after each close and multiplies its lot size, a compact example for studying progression risk.
- **[Gap Arbitrage Receiver](products/expert-advisors-mt5/gap-arbitrage-receiver.md)**: The receiving side of a two-terminal system that compares a faster price feed with a slower one and reacts to the gap.
- **[Gold Ceiling Floor Breakout](products/expert-advisors-mt5/gold-ceiling-floor-breakout.md)**: Maps several layers of swing highs and lows on gold and trades the break of those levels.
- **[Gold Cross Strength Ranker](products/expert-advisors-mt5/gold-cross-strength-ranker.md)**: Scores gold against several currencies, ranks the crosses and trades the strongest or weakest of the group.
- **[Gold EMA Pullback ADX Trend](products/expert-advisors-mt5/gold-ema-pullback-adx-trend.md)**: Buys and sells pullbacks inside a trend, using ADX to avoid weak directional conditions.
- **[Gold EMA Pullback HTF Trend](products/expert-advisors-mt5/gold-ema-pullback-htf-trend.md)**: Aligns a gold pullback entry with the prevailing higher-timeframe trend.
- **[Gold EMA Pullback News Filter](products/expert-advisors-mt5/gold-ema-pullback-news-filter.md)**: Adds scheduled-news awareness and drawdown control to the gold moving-average pullback model.
- **[Gold EMA Pullback Scalper](products/expert-advisors-mt5/gold-ema-pullback-scalper.md)**: The base model of the Gold EMA Pullback family, combining trend, momentum and volatility for short-term gold entries.
- **[Gold Level Recovery Scalper](products/expert-advisors-mt5/gold-level-recovery-scalper.md)**: Scalps adaptive gold levels and manages adverse movement with a recovery sequence.
- **[Gold MultiPair Confirm](products/expert-advisors-mt5/gold-multipair-confirm.md)**: Checks related US dollar markets for agreement before acting on a gold breakout.
- **[Gold Range Bounce Breakout](products/expert-advisors-mt5/gold-range-bounce-breakout.md)**: Handles both sides of a range, trading bounces inside it and momentum once it breaks.
- **[Gold Squeeze Breakout](products/expert-advisors-mt5/gold-squeeze-breakout.md)**: Trades gold as volatility expands out of a squeeze, with trend and momentum confirmation.
- **[Gold Squeeze Breakout Profit Lock](products/expert-advisors-mt5/gold-squeeze-breakout-profit-lock.md)**: Adds break-even, trailing and daily limits to the Gold Squeeze engine to protect open gains.
- **[Gold Squeeze Breakout Session Control](products/expert-advisors-mt5/gold-squeeze-breakout-session-control.md)**: Extends the Gold Squeeze engine with trading hours and daily profit and loss controls.
- **[Gold Squeeze Fade](products/expert-advisors-mt5/gold-squeeze-fade.md)**: Takes the opposite side of the Gold Squeeze breakout to study moves that fail to follow through.
- **[Gold Squeeze Grid Scalper](products/expert-advisors-mt5/gold-squeeze-grid-scalper.md)**: Combines squeeze-based direction with a price-spaced grid and constant lot size.
- **[Gold Squeeze Pyramid](products/expert-advisors-mt5/gold-squeeze-pyramid.md)**: Adds to positions as a gold breakout develops, with break-even protection and a position cap.
- **[Gold Squeeze Trend Basket](products/expert-advisors-mt5/gold-squeeze-trend-basket.md)**: Mirrors both the entries and exits of the squeeze model and manages the result as a basket.
- **[Gold Sweeper 5 Engine](products/expert-advisors-mt5/gold-sweeper-5-engine.md)**: Runs five independent swing-breakout engines in one Expert Advisor, with shared loss limits and news control.
- **[Gold Tick Burst Scalper](products/expert-advisors-mt5/gold-tick-burst-scalper.md)**: Compares current price speed with its own recent behaviour and reacts when gold accelerates unusually fast.
- **[H4 EMA Breakout](products/expert-advisors-mt5/h4-ema-breakout.md)**: Uses H4 moving-average context to place pending breakout orders for longer-lasting moves.
- **[H4 EMA Pending Stop](products/expert-advisors-mt5/h4-ema-pending-stop.md)**: Combines H4 candle direction with moving-average position to stage pending stop orders.
- **[Harmonic Pattern Engine](products/expert-advisors-mt5/harmonic-pattern-engine.md)**: Detects harmonic formations with two ZigZag passes, checks them with RSI and trades qualified patterns automatically.
- **[Hedge Recovery Prop Guard](products/expert-advisors-mt5/hedge-recovery-prop-guard.md)**: Runs a two-sided recovery cycle inside daily-loss and drawdown guards, and resumes automatically after a halt.
- **[Hedge Recovery TP Escalator](products/expert-advisors-mt5/hedge-recovery-tp-escalator.md)**: Opens both sides of the market together and extends its profit objective through the recovery cycle.
- **[Hedge Recovery Weekend Safe](products/expert-advisors-mt5/hedge-recovery-weekend-safe.md)**: Adds a Friday cut-off and end-of-week close to the hedge recovery model to avoid carrying positions over the weekend gap.
- **[Hedge SL Step-Up Calm](products/expert-advisors-mt5/hedge-sl-step-up-calm.md)**: Restricts the hedge recovery model to quieter conditions and adds a low-balance shutdown.
- **[Heiken Ashi Kijun MTF](products/expert-advisors-mt5/heiken-ashi-kijun-mtf.md)**: Reads smoothed Heiken Ashi direction against the Kijun line with multi-timeframe bias.
- **[Heiken Smoothed Flip](products/expert-advisors-mt5/heiken-smoothed-flip.md)**: Follows colour changes in smoothed Heiken Ashi candles, always aligning with the latest direction.
- **[Horizon Line Grid](products/expert-advisors-mt5/horizon-line-grid.md)**: Combines a trailing horizon line with a progressive grid and a drawdown limit.
- **[Latency Gap Arbitrage](products/expert-advisors-mt5/latency-gap-arbitrage.md)**: Compares two live price feeds on a dashboard and includes a simulation mode for studying gaps without trading.
- **[London NY Session Straddle](products/expert-advisors-mt5/london-ny-session-straddle.md)**: Places buy and sell stops around the London and New York sessions to capture opening expansion.
- **[M1 Momentum Scalper](products/expert-advisors-mt5/m1-momentum-scalper.md)**: Holds one position at a time on the M1 chart, re-entering while trend, momentum and volume remain aligned.
- **[M1 Trend TP Doubler](products/expert-advisors-mt5/m1-trend-tp-doubler.md)**: Follows the M1 trend and extends its profit objective after a losing trade while keeping the stop distance constant.
- **[MA Channel Scalper](products/expert-advisors-mt5/ma-channel-scalper.md)**: Uses a weighted moving-average channel for structure and pending stops for entry.
- **[News Pending Breakout](products/expert-advisors-mt5/news-pending-breakout.md)**: Reads the economic calendar and places pending orders on both sides ahead of high-impact releases.
- **[Oracle Squeeze Scalper](products/expert-advisors-mt5/oracle-squeeze-scalper.md)**: Trades squeeze conditions as a basket, with account-level profit and loss objectives.
- **[Order Flow Signal Executor](products/expert-advisors-mt5/order-flow-signal-executor.md)**: Turns footprint signals from an external Python engine into managed MetaTrader 5 positions.
- **[Perfect Trend Bands](products/expert-advisors-mt5/perfect-trend-bands.md)**: Requires three trend bands to agree and distributes the exit over three reward-based targets, with Telegram alerts.
- **[Pingala Prasthara](products/expert-advisors-mt5/pingala-prasthara.md)**: Applies the ancient Pingala Prasthara binary sequence to market structure, as an experimental research project.
- **[Pivot Hunter](products/expert-advisors-mt5/pivot-hunter.md)**: Reads pivots on several timeframes, trades the breakout and follows it with a fast trailing stop.
- **[PR Trend Engine](products/expert-advisors-mt5/pr-trend-engine.md)**: An MQL5 implementation of the PR trend model first researched as a Pine Script v6 indicator.
- **[Progressive Stop Trend](products/expert-advisors-mt5/progressive-stop-trend.md)**: Uses simple moving-average direction and adapts its stop policy after winning trades.
- **[Proportional Straddle Grid](products/expert-advisors-mt5/proportional-straddle-grid.md)**: Scales grid distances to the price of the instrument, so spacing stays proportional as the market moves.
- **[Psych 50 Level Grid](products/expert-advisors-mt5/psych-50-level-grid.md)**: Works only at major round-number levels and keeps a single pending order active at any moment.
- **[Psych Continuation Reversal](products/expert-advisors-mt5/psych-continuation-reversal.md)**: Classifies behaviour at round-number levels as continuation or reversal and manages the trade with step trailing.
- **[Psych Daily Stop](products/expert-advisors-mt5/psych-daily-stop.md)**: Scores a bias once per day, places one stop order at a psychological level and closes before the daily session ends.
- **[Psych Level Reversal](products/expert-advisors-mt5/psych-level-reversal.md)**: Trades reversal signals at round-number levels using logic first researched in Pine Script.
- **[Psych Mid Straddle](products/expert-advisors-mt5/psych-mid-straddle.md)**: Divides the chart into zones between round-number levels and brackets price as it crosses the middle of a zone.
- **[Psych R Fade](products/expert-advisors-mt5/psych-r-fade.md)**: Fades moves into round-number levels by quick confirmation or limit order, with filters applied before the level is touched.
- **[Psych R Limit](products/expert-advisors-mt5/psych-r-limit.md)**: Maintains limit orders at the nearest round-number levels above and below the market.
- **[Psych Rejection Candle](products/expert-advisors-mt5/psych-rejection-candle.md)**: Waits for a closed rejection candle at a round-number level and checks sweep, exhaustion and context filters.
- **[Psych Signal Desk Direction](products/expert-advisors-mt5/psych-signal-desk-direction.md)**: Takes direction from the Signal Desk model and limits its entries to round-number levels.
- **[Pulse Momentum Scalper](products/expert-advisors-mt5/pulse-momentum-scalper.md)**: Reacts to short bursts of tick momentum and hands the position to a trailing exit.
- **[Range Breakout](products/expert-advisors-mt5/range-breakout.md)**: A minimal range breakout engine and a clear starting point for studying breakout automation.
- **[Regime SuperTrend](products/expert-advisors-mt5/regime-supertrend.md)**: Estimates bull, bear and choppy regimes and lets SuperTrend trade only when the regime is supportive.
- **[Regime SuperTrend Psych](products/expert-advisors-mt5/regime-supertrend-psych.md)**: Joins the regime-filtered SuperTrend model with pending orders at round-number levels.
- **[Reverse Squeeze Basket](products/expert-advisors-mt5/reverse-squeeze-basket.md)**: Takes the opposite side of a squeeze signal and manages the basket against account balance.
- **[RSI Extreme ATR Filter](products/expert-advisors-mt5/rsi-extreme-atr-filter.md)**: Uses RSI extremes for timing and an ATR filter to avoid unsuitable volatility.
- **[RSI Martingale Grid](products/expert-advisors-mt5/rsi-martingale-grid.md)**: Uses RSI to time the first entry, then manages an averaging basket with a drawdown limit.
- **[RSI Momentum Breakout M1](products/expert-advisors-mt5/rsi-momentum-breakout-m1.md)**: Combines RSI momentum with a short-term structure break on the M1 chart.
- **[Sidus MA Crossover](products/expert-advisors-mt5/sidus-ma-crossover.md)**: Trades a dual moving-average crossover with break-even, trailing and basket controls.
- **[Signal Desk Graded](products/expert-advisors-mt5/signal-desk-graded.md)**: Trades the graded rules behind the Signal Desk dashboard, splitting each signal over three targets and posting it to Telegram.
- **[Smash Multi Confirm](products/expert-advisors-mt5/smash-multi-confirm.md)**: Asks RSI, Stochastic, SuperTrend, CCI and price action to agree before it takes a trade, with extra filters on top.
- **[SNR Rejection Breakout](products/expert-advisors-mt5/snr-rejection-breakout.md)**: Works support and resistance from both sides, trading rejection or breakout across a configurable symbol list.
- **[Stacked Lot Basket](products/expert-advisors-mt5/stacked-lot-basket.md)**: Splits exposure into several tickets that scale with account balance and manages them as one basket.
- **[Stacked Lot Reverse Pyramid](products/expert-advisors-mt5/stacked-lot-reverse-pyramid.md)**: Applies the stacked-ticket model in reverse to compare how the two directions behave.
- **[Step Ladder Averaging Lock](products/expert-advisors-mt5/step-ladder-averaging-lock.md)**: Builds a ladder of pending stops, averages the group and can lock exposure with an opposite position.
- **[Stochastic Virtual Stop Scalper](products/expert-advisors-mt5/stochastic-virtual-stop-scalper.md)**: Tracks its trigger levels inside the Expert Advisor instead of sending pending orders to the broker.
- **[Straddle Grid Rescue](products/expert-advisors-mt5/straddle-grid-rescue.md)**: Extends the Firebird straddle with optional grid levels, trend rescue and a rescue hedge, all under layered risk controls.
- **[Straddle Recovery Mode](products/expert-advisors-mt5/straddle-recovery-mode.md)**: A single-entry straddle with volatility-based spacing, a recovery mode and account-level drawdown protection.
- **[SuperTrend ATR Trader](products/expert-advisors-mt5/supertrend-atr-trader.md)**: Automates SuperTrend direction changes in a compact, trade-only engine.
- **[SuperTrend Pro ATR Exits](products/expert-advisors-mt5/supertrend-pro-atr-exits.md)**: Trades SuperTrend signals with stop and target distances that scale to volatility.
- **[SuperTrend Pro Telegram Alerts](products/expert-advisors-mt5/supertrend-pro-telegram-alerts.md)**: An MQL5 conversion of the SuperTrend Pro study that trades its signals and reports them to Telegram.
- **[Tick Jump Scalper](products/expert-advisors-mt5/tick-jump-scalper.md)**: Enters on sudden price jumps and manages exits inside the Expert Advisor.
- **[Trailing Pending Grid](products/expert-advisors-mt5/trailing-pending-grid.md)**: Averages with pending orders that trail price before they fill, then manages each side as its own basket.
- **[Triple Supertrend Adaptive 3TP](products/expert-advisors-mt5/triple-supertrend-adaptive-3tp.md)**: Uses adaptive, fast and slow SuperTrends as a consensus and scales out over three targets.
- **[Triple Supertrend Consensus Telegram](products/expert-advisors-mt5/triple-supertrend-consensus-telegram.md)**: Trades a three-SuperTrend consensus with a three-leg exit and posts signals to Telegram.
- **[Unicorn Gamma Momentum Reversal](products/expert-advisors-mt5/unicorn-gamma-momentum-reversal.md)**: Studies price acceleration and structure to identify momentum states that are likely to reverse.
- **[Volatility Tick Scalper](products/expert-advisors-mt5/volatility-tick-scalper.md)**: Reacts to tick-level volatility on instruments with tight spreads using fast pending orders.
- **[Volume Delta Executor](products/expert-advisors-mt5/volume-delta-executor.md)**: Reads volume delta signals prepared by an external data collector and executes them in MetaTrader 5, with paper mode as the default.
- **[VP Extreme Fade News Guard](products/expert-advisors-mt5/vp-extreme-fade-news-guard.md)**: Fades price at the outer areas of the volume profile and stands aside around scheduled news.
- **[VP Extreme Zone Fade Pro](products/expert-advisors-mt5/vp-extreme-zone-fade-pro.md)**: Trades reactions at extreme volume profile zones with partial closing and higher-timeframe context.
- **[VR Rejection Scalper](products/expert-advisors-mt5/vr-rejection-scalper.md)**: Combines volatility bands with candle rejection and higher-timeframe context for short-term gold trades.
- **[VR Wick Rejection Scalper](products/expert-advisors-mt5/vr-wick-rejection-scalper.md)**: Refines the VR scalping model with wick analysis, an information panel and volatility-based exits.
- **[War Room Bias Score](products/expert-advisors-mt5/war-room-bias-score.md)**: Condenses market context into a single bias score and trades when the reading becomes decisive.
- **[Williams Multi Period Reversal](products/expert-advisors-mt5/williams-multi-period-reversal.md)**: Checks Williams %R over several periods and trades when the extremes agree.
- **[XMC D7 Layered Grid](products/expert-advisors-mt5/xmc-d7-layered-grid.md)**: Builds layered grid positions for gold behind trend, momentum and strength filters.
- **[ZigZag Fib Failure Triple](products/expert-advisors-mt5/zigzag-fib-failure-triple.md)**: Trades a ZigZag Fibonacci failure with three tickets and a structure-based stop.
- **[ZigZag Point-B Breakout](products/expert-advisors-mt5/zigzag-point-b-breakout.md)**: Focuses on the break of the second swing point in a ZigZag sequence.
- **[ZigZag SR Filtered Breakout](products/expert-advisors-mt5/zigzag-sr-filtered-breakout.md)**: Derives levels from ZigZag swings and filters breakouts by trend strength and volatility.

## ICT / SMC Strategies

- **[Breaker Point](products/ict-smc-strategies/breaker-point.md)**: Waits for price to run old liquidity and shift structure, then looks for a limit entry when price comes back to the breaker block.
- **[Bullet Window](products/ict-smc-strategies/bullet-window.md)**: Looks for a fair value gap inside a fixed New York time window and works a limit order in that gap.
- **[Candle Range Theory](products/ict-smc-strategies/candle-range-theory.md)**: Marks a higher-timeframe range candle, waits for a sweep and close back inside, and targets the opposite side of the range.
- **[CRT Protocol](products/ict-smc-strategies/crt-protocol.md)**: Builds New York-aligned range candles, then scores each setup against a structured protocol before allowing an entry.
- **[Dynamic Liquidity Mirror](products/ict-smc-strategies/dynamic-liquidity-mirror.md)**: Mirrors the direction of the Dynamic Liquidity engine so both sides of the same liquidity idea can be researched.
- **[Dynamic Liquidity Score](products/ict-smc-strategies/dynamic-liquidity-score.md)**: Maps fair value gaps and swing liquidity pools, then ranks each zone with a dynamic score before acting on a sweep.
- **[HTF FVG CISD Retest](products/ict-smc-strategies/htf-fvg-cisd-retest.md)**: Uses a higher-timeframe fair value gap for location and a change in state of delivery for confirmation, then waits for the retest.
- **[ICT H4 Sweep ATR Liquidity Target](products/ict-smc-strategies/ict-h4-sweep-atr-liquidity-target.md)**: Tunes the sweep model for H4 gold charts, focusing on untaken swings and using opposing liquidity as the objective.
- **[ICT SMC Seven Confluence](products/ict-smc-strategies/ict-smc-seven-confluence.md)**: Opens a single position only when its active stack of seven smart money and trend conditions agrees.
- **[ICT SMC Seven Confluence Plus](products/ict-smc-strategies/ict-smc-seven-confluence-plus.md)**: Builds on the seven-condition model with additional controls, still limiting itself to one position per setup.
- **[ICT SMC Telegram Signal](products/ict-smc-strategies/ict-smc-telegram-signal.md)**: Monitors the market for strict ICT and SMC setups and sends alerts to Telegram. It never opens trades.
- **[ICT Sweep and Run Dual Mode](products/ict-smc-strategies/ict-sweep-and-run-dual-mode.md)**: Handles both outcomes at a liquidity level: rejection after a sweep and continuation after a run.
- **[ICT Sweep Classic](products/ict-smc-strategies/ict-sweep-classic.md)**: A classic liquidity sweep model that trades the rejection after a swing high or low is taken, filtered by higher-timeframe bias.
- **[ICT Sweep HTF Bias Lite](products/ict-smc-strategies/ict-sweep-htf-bias-lite.md)**: A lightweight sweep model that keeps only higher-timeframe bias as its main filter.
- **[ICT Sweep HTF Regime Gate](products/ict-smc-strategies/ict-sweep-htf-regime-gate.md)**: Checks the higher-timeframe market regime before a sweep is allowed to become a trade.
- **[ICT Sweep MSS Confirmation](products/ict-smc-strategies/ict-sweep-mss-confirmation.md)**: Requires a market structure shift after the sweep, so liquidity being taken is not enough on its own.
- **[ICT Sweep Psych Level Entries](products/ict-smc-strategies/ict-sweep-psych-level-entries.md)**: Uses liquidity sweeps for direction and nearby round-number levels for order placement.
- **[ICT Sweep Regime Filter](products/ict-smc-strategies/ict-sweep-regime-filter.md)**: Combines sweeps with a probabilistic regime filter and SuperTrend direction.
- **[ICT Sweep Regime Visual Breakeven](products/ict-smc-strategies/ict-sweep-regime-visual-breakeven.md)**: Displays the detected market regime on the chart and stands aside in neutral conditions, with break-even management.
- **[ICT Sweep Reversed Regime](products/ict-smc-strategies/ict-sweep-reversed-regime.md)**: Inverts the sweep model under a regime filter to study liquidity runs that continue.
- **[ICT Sweep Reversed Trail](products/ict-smc-strategies/ict-sweep-reversed-trail.md)**: Follows price through a sweep instead of fading it, managing the move with a trailing stop.
- **[ICT2022 CISD FVG](products/ict-smc-strategies/ict2022-cisd-fvg.md)**: Follows the ICT 2022 sequence from external liquidity, through a change in delivery, to an internal range entry.
- **[ICT2022 CISD FVG Reversed](products/ict-smc-strategies/ict2022-cisd-fvg-reversed.md)**: Uses the ICT 2022 setup at the same price in the opposite direction, for direct comparison with the standard model.
- **[Inversion Flow](products/ict-smc-strategies/inversion-flow.md)**: Reads higher-timeframe structure, waits for a fair value gap to fail, and looks to continue in the new direction when price returns to that failed gap.
- **[Killzone Timing Liquidity](products/ict-smc-strategies/killzone-timing-liquidity.md)**: Aligns three timeframes during active killzones, combining zones with recent liquidity events and Discord alerts.
- **[Killzone Timing Model](products/ict-smc-strategies/killzone-timing-model.md)**: Looks for block and imbalance entries during selected trading sessions, with Discord reporting.
- **[Liquidity Fade Elite](products/ict-smc-strategies/liquidity-fade-elite.md)**: Ranks liquidity zones by quality and fades only the strongest group, with partial exits and daily loss control.
- **[Liquidity Fusion](products/ict-smc-strategies/liquidity-fusion.md)**: Brings the Liquidity Fade and Dynamic Liquidity research together, using gaps and swing pools in one engine.
- **[Liquidity Pool Sweep Hunter](products/ict-smc-strategies/liquidity-pool-sweep-hunter.md)**: Finds imbalance zones and swing liquidity pools on gold, with volatility-based risk control.
- **[Liquidity Sweep HTF Bias](products/ict-smc-strategies/liquidity-sweep-htf-bias.md)**: Trades swing sweeps in line with higher-timeframe bias and shows its current state on the chart.
- **[Liquidity Sweep Scalper](products/ict-smc-strategies/liquidity-sweep-scalper.md)**: Applies the swing sweep idea to short-term charts with a fast entry cycle.
- **[Midnight Deception](products/ict-smc-strategies/midnight-deception.md)**: Watches for a raid on the Asian session range around the New York midnight open and requires a structure shift before it considers a reversal trade.
- **[MMXM Engine](products/ict-smc-strategies/mmxm-engine.md)**: Models the phases of an ICT market maker sequence and trades one setup at a time.
- **[Multi-TF Structure Sweep](products/ict-smc-strategies/multi-tf-structure-sweep.md)**: Connects swing structure across timeframes with sweep behaviour to define direction and entry.
- **[Opening Gap](products/ict-smc-strategies/opening-gap.md)**: Tracks new week and new day opening gaps and waits for price to return and show a confirmed rejection.
- **[OTE Fib Retracement](products/ict-smc-strategies/ote-fib-retracement.md)**: Identifies a completed swing and looks for an optimal trade entry retracement, scaling out over three targets.
- **[Premium Zones](products/ict-smc-strategies/premium-zones.md)**: Confirms pivot reactions inside active supply and demand zones and takes partial profit along the way.
- **[Premium Zones Telegram Signal](products/ict-smc-strategies/premium-zones-telegram-signal.md)**: Sends the Premium Zones confluence signal to Telegram with stop and target levels. It does not trade.
- **[Psych CHoCH Fib](products/ict-smc-strategies/psych-choch-fib.md)**: Connects a change of character with nearby round-number levels, with immediate and retracement entry modes.
- **[Psych Level Liquidity](products/ict-smc-strategies/psych-level-liquidity.md)**: Scores round-number levels using nearby gaps and swing liquidity to add context to each reaction.
- **[Psych Sweep Displacement](products/ict-smc-strategies/psych-sweep-displacement.md)**: Looks for a round-number level being swept and then confirmed by strong displacement and volume.
- **[Psych Sweep MSS FVG](products/ict-smc-strategies/psych-sweep-mss-fvg.md)**: Combines a sweep at a round-number level with a structure shift and fair value gap.
- **[Psych Sweep MTF Bias](products/ict-smc-strategies/psych-sweep-mtf-bias.md)**: Adds multi-timeframe structure to psychological level sweeps, with staged targets and partial closing.
- **[Psych Sweep Partial TP](products/ict-smc-strategies/psych-sweep-partial-tp.md)**: Trades psychological level sweeps, secures part of the position early and protects the rest.
- **[Psych Sweep Reclaim Limit](products/ict-smc-strategies/psych-sweep-reclaim-limit.md)**: Waits for a full sweep-to-retracement sequence and enters by limit order, with later levels as staged targets.
- **[Psych Sweep Stop Orders](products/ict-smc-strategies/psych-sweep-stop-orders.md)**: Uses only stop orders at round-number levels, so price must move in the intended direction before a trade opens.
- **[Regime Liquidity Sweep](products/ict-smc-strategies/regime-liquidity-sweep.md)**: Improves swing qualification in the regime-filtered sweep model so minor swings carry less weight.
- **[Relay Block](products/ict-smc-strategies/relay-block.md)**: Finds a candle that retests an order block, holds it and takes over its role, then works a limit order there.
- **[Round Number FVG](products/ict-smc-strategies/round-number-fvg.md)**: Places stop orders at round-number levels on gold and uses a fair value gap as the qualifying filter.
- **[Silver Divergence](products/ict-smc-strategies/silver-divergence.md)**: Compares gold with silver. When one metal runs an old swing and the other holds, it waits for gold to confirm the turn. Only gold is traded.
- **[SMC BOS High Score](products/ict-smc-strategies/smc-bos-high-score.md)**: Trades structure breaks and character changes only when the wider confluence score is high.
- **[SMC Confluence Suite](products/ict-smc-strategies/smc-confluence-suite.md)**: Brings structure, order blocks, gaps, sweeps and trade location into one scored smart money engine.
- **[SMC Inside OTE](products/ict-smc-strategies/smc-inside-ote.md)**: Trades only while price is inside the optimal trade entry zone with a clear directional score.
- **[SMC OB FVG Triple TP](products/ict-smc-strategies/smc-ob-fvg-triple-tp.md)**: Confirms order blocks with fair value gaps on closed candles, splits the trade over three targets and reports to Telegram.
- **[SMC Order Block V6](products/ict-smc-strategies/smc-order-block-v6.md)**: An MQL5 conversion of a TradingView order block study, using fair value gaps as confirmation.
- **[Sweep FVG CISD Model](products/ict-smc-strategies/sweep-fvg-cisd-model.md)**: Moves from a key liquidity sweep to a gap retest and delivery change, with an optional silver correlation helper.
- **[Timeframe Alignment Fib](products/ict-smc-strategies/timeframe-alignment-fib.md)**: Aligns higher-timeframe bias with a change in delivery, then looks for a Fibonacci retracement entry.
- **[Twin Gap](products/ict-smc-strategies/twin-gap.md)**: Looks for two opposite fair value gaps that overlap and works a limit order in the shared area.
- **[Volume Profile OB Tactician](products/ict-smc-strategies/volume-profile-ob-tactician.md)**: Joins session volume profile with order blocks to judge where price may be accepted or rejected.

## Indicators

- **[ABCD Fib Failure Indicator](products/indicators/abcd-fib-failure-indicator.md)**: Draws ZigZag swings, fractal arrows and Fibonacci failure signals on the chart, with entry, stop and three target boxes for each setup.
- **[Harmonic Pattern Scanner](products/indicators/harmonic-pattern-scanner.md)**: Marks harmonic formations on the chart from two ZigZag passes, with RSI as a confirmation layer.
- **[Perfect Trend Confluence Indicator](products/indicators/perfect-trend-confluence-indicator.md)**: Plots three adaptive trend bands with signals, a strength heatmap and optional Telegram alerts.
- **[SMC Confluence Suite Indicator](products/indicators/smc-confluence-suite-indicator.md)**: The visual companion to the SMC Confluence Suite, drawing smart money structure with historical entry, stop and target lines.
- **[Terminal HUD Panel](products/indicators/terminal-hud-panel.md)**: Adds a dark terminal-style information panel to the MetaTrader 5 chart.
- **[Volatility Breakout Signal Panel](products/indicators/volatility-breakout-signal-panel.md)**: Plots squeeze breakout signals with an information panel and push notifications.
- **[ZigZag Swing Indicator](products/indicators/zigzag-swing-indicator.md)**: Plots the swing points used by the ABCD research family, so the structure can be checked by eye.

## Scripts

- **[Kronos CSV Candle Exporter](products/scripts/kronos-csv-candle-exporter.md)**: Exports closed candles from MetaTrader 5 to CSV in the layout used by the Kronos forecasting model.

## Trading Tools

- **[AI Decision Engine](products/other-trading-tools/ai-decision-engine.md)**: An analysis-only assistant that combines multi-timeframe technicals with an external AI and news backend, then sends a reasoned market view to Telegram. It does not place trades.
- **[AI News Signal Engine](products/other-trading-tools/ai-news-signal-engine.md)**: Blends free RSS news headlines with technical readings to form a directional view for gold and delivers it to the chart and Telegram without a paid data feed.
- **[Daily Equity Guard](products/other-trading-tools/daily-equity-guard.md)**: Monitors daily profit and loss for the whole account, then closes positions and halts automated trading when a daily limit is reached.
- **[Daily Gold Outlook Telegram](products/other-trading-tools/daily-gold-outlook-telegram.md)**: Publishes one gold outlook per day to Telegram, covering trend, expected range, nearby swing levels and scheduled high-impact events.
- **[Discord Trade Alerts](products/other-trading-tools/discord-trade-alerts.md)**: Sends order and position events from MetaTrader 5 to a Discord channel, with filters for magic number and symbol.
- **[EA Arena Monitor](products/other-trading-tools/ea-arena-monitor.md)**: Supplies the EA Arena dashboard with account activity grouped by magic number. It never opens trades.
- **[EA Arena Reporter](products/other-trading-tools/ea-arena-reporter.md)**: Sends account results from MetaTrader 5 to the EA Arena ranking service. It never opens, changes or closes trades.
- **[Keyboard Trade Assistant](products/other-trading-tools/keyboard-trade-assistant.md)**: Adds keyboard-driven market and pending order entry to the chart with a live information panel.
- **[Local Trade Copier](products/other-trading-tools/local-trade-copier.md)**: Copies positions between MetaTrader 5 terminals on the same computer, with several masters, symbol mapping, lot control and reverse copying.
- **[Manual Step Recovery](products/other-trading-tools/manual-step-recovery.md)**: Manages step-by-step recovery for manually opened trades from an on-chart button panel.
- **[Psych Breakout Signal](products/other-trading-tools/psych-breakout-signal.md)**: Watches round-number levels for breakout conditions and sends stop-order ideas to Telegram. It does not trade.
- **[Psych CvR Telegram Signal](products/other-trading-tools/psych-cvr-telegram-signal.md)**: Labels each reaction at a round-number level as continuation or reversal and sends the result to Telegram. It does not trade.
- **[Reverse Copier Suite](products/other-trading-tools/reverse-copier-suite.md)**: Mirrors positions from a master terminal into a client terminal in the opposite direction.
- **[Semi Auto Basket Manager](products/other-trading-tools/semi-auto-basket-manager.md)**: Lets the trader choose the first entry, then manages add-ons and basket exits from an on-chart dashboard.
- **[SuperTrend ATR Signal Telegram](products/other-trading-tools/supertrend-atr-signal-telegram.md)**: Sends SuperTrend signals with volatility-based exit levels to Telegram. It does not trade.
- **[Telegram Signal Executor](products/other-trading-tools/telegram-signal-executor.md)**: Executes trades in MetaTrader 5 from signal files prepared by a Telegram reader.
- **[Telegram Trade Notifier Pro](products/other-trading-tools/telegram-trade-notifier-pro.md)**: Publishes trade events and daily, weekly and monthly reports to Telegram, controlled from an on-chart panel.
- **[Trade History Web Exporter](products/other-trading-tools/trade-history-web-exporter.md)**: Exports closed trades from MetaTrader 5 in a format suitable for a web page or external dashboard.
- **[XAUUSD QUANT Bridge](products/other-trading-tools/xauusd-quant-bridge.md)**: Connects MetaTrader 5 with an external trading dashboard, supplying market data and carrying out approved commands.

## Source Code Access

**Interested in exploring the actual implementation?**

This repository holds documentation and [free demo versions](demo-ex5/README.md). It does not hold source code. The source-code collection is available to members of the private Discord community. Join the community to access the collection.

**[Join the private Discord community](https://discord.gg/Qrby4Pda3N)** · [xauusdbots.com](https://xauusdbots.com/)

---

<sub>Trading foreign exchange, gold and CFDs on margin carries a high level of risk and may not suit every investor. This page is technical documentation, not financial advice, and makes no performance claim. Test any software on a demo account first.</sub>
