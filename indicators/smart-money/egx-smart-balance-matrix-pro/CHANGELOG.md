# Changelog

## v1.1 — 2026-12-09
- Changed the trend conditions so they use the price position instead of the moving-average order:
  - `isBullTrend = close > emaFast and close > emaSlow` (was `close > emaFast and emaFast > emaSlow`)
  - `isBearTrend = close < emaFast and close < emaSlow` (was `close < emaFast and emaFast < emaSlow`)
- Why: with the old conditions a pullback that kept EMA50 above EMA200 could never count as a downtrend, so the score could not reach -4 and the sell signal (`ta.crossunder(score, -3)`) almost never fired. On EGX:COMI daily, Sept 1 - Dec 9 2026, the price fell ~10% and v1.0 printed 1 BUY and 0 SELL.
- Result after the change, same symbol, same window: 1 BUY and 3 SELL. Buy signals did not increase, so the change adds bearish symmetry without creating buys during a decline.
- No other logic changed. v1.0 is kept unchanged in this folder for reference.

## v1.0 — original release
- Initial version. Trend score used moving-average order.
