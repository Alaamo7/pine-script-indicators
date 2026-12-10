# Test Report — EGX Smart Balance Matrix Pro v1.1

Method: TradingView, EGX:COMI, daily, default inputs, the script alone on the chart. A test-only counter (not part of the released script) counted signals and printed numbered markers on every counted bar, so the number and the marks come from the same condition.

## Signal comparison — window 1 Sep 2026 to 9 Dec 2026

| Version | BUY | SELL |
|---|---|---|
| v1.0 (original) | 1 | 0 |
| v1.1 (fixed) | 1 | 3 |

## Test 1 — v1.0
- Price fell from ~140 to ~126 with no SELL signal at all.
- Cause: `isBearTrend` required EMA50 < EMA200; EMA50 stayed above EMA200 for the whole window, so the score never reached -4 and `ta.crossunder(score, -3)` never fired.
- The dashed vertical lines mark the window; the only BUY inside it is the November one.

![v1.0 — no sell signals](TEST-01-v1.0-no-sell-signals.png)

## Test 2 — v1.1
- 3 SELL signals inside the same window, marked SELL #1, #2 and #3.
- BUY count unchanged at 1, so the change adds bearish symmetry without creating buys during the decline.

![v1.1 — sell signals appear](TEST-02-v1.1-sell-signals.png)

## Note
- Signals outside the dashed window (August, and the whole loaded history) are excluded from these counts; they are visible on the chart as unnumbered triangles.
