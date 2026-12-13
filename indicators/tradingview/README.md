# TradingView Indicators

## VIX Expected Daily Move (`VIX_Expected_Move.pine`)

Plots the expected daily range of the S&P 500 (or any index) from the VIX, using the "rule of 16":

```
Expected daily move %  = VIX / 15.87      (sqrt(252), often rounded to 16)
Expected daily move pts = anchor price * move % / 100
```

- Uses the **prior day's VIX close**, so bands are fixed at the start of the day and never repaint.
- Bands are centered on the **daily open** or the **previous close** (input).
- Band 1 (default 1 SD, ~68% of days) and Band 2 (default 2 SD, ~95% of days), plus an optional half band.
- Divisor, multipliers and volatility index symbol (e.g. `TVC:VXN` for Nasdaq) are configurable.
- Info table shows VIX, expected move % and points, and the Band 1 levels.
- Alerts when price touches the upper or lower Band 1.

Load it in TradingView: Pine Editor → paste the file → Add to chart. Works on any timeframe; intraday charts (e.g. 5m on SPX, SPY, ES) show the levels best.
