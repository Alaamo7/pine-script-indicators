# Test Report — MM Trap Pro v1.1

Method: manual test on TradingView, default inputs, one chart per symbol.

## Test 1 — EGX:COMI, daily, v1.0 (original)
- Pine v6 compile: FAIL
- Error: `CE10123 — Cannot call 'plotshape' with argument 'size'='labelSize'`, lines 47-48.
- The script never reaches the chart.

![Original compile error](TEST-01-original-compile-error.png)

## Test 2 — EGX:COMI, daily, v1.1 (fixed)
- Pine v6 compile: PASS
- Signals: 2 in roughly 15 months of daily bars.
- Labels appear, but naming is inverted: a green candle failing the prior high is labelled "SELL TRAP".
- Verdict: NEEDS FIX — compiles now, trap logic still needs correction.

![Fixed version compiles](TEST-02-fixed-compiles.png)
