# Test Report — EGX Smart Balance Matrix Pro v1.1

Method: TradingView, EGX:COMI, daily. Each version loaded alone on the chart with default inputs. A temporary counter (test-only, not part of the released script) counted signals inside the window 1 Sep 2026 - 9 Dec 2026 and printed the totals on the chart.

## Signal comparison (window 2026-09-01 to 2026-12-09)

| Version | BUY | SELL |
|---|---|---|
| v1.0 (original) | 1 | 0 |
| v1.1 (fixed) | 1 | 3 |

## Test 1 — v1.0
- Price fell from ~140 to 126 (~10%) with no SELL signal at all.
- Cause: `isBearTrend` required EMA50 < EMA200; EMA50 stayed above EMA200 for the whole window, so the score never reached the -4 needed for `ta.crossunder(score, -3)`.

![v1.0 — no sell signals](TEST-01-v1.0-no-sell-signals.png)

## Test 2 — v1.1
- 3 SELL signals during the decline (late Oct, early Nov, mid Nov).
- BUY count unchanged at 1, so no new buys appeared during the downtrend.

![v1.1 — sell signals appear](TEST-02-v1.1-sell-signals.png)

## Note
- The four BUY triangles visible on a wider chart include signals from before 1 Sep; inside the test window the count is 1 for both versions.
