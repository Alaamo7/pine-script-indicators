# Test Report — MM Trap Pro v1.1

Method: TradingView, EGX:COMI, daily, default inputs, the script alone on the chart.

## What changed in v1.1
- Compile fix: `size=labelSize` (an input string) -> `size=size.tiny`; Pine v6 requires a const string there (CE10123, lines 47-48 of v1.0).
- Visual fix: trap labels are now drawn with `label.new` and pushed further away from the bar when a second trap follows within 5 bars, so two labels no longer overlap.

## Test 1 — v1.0 (original)
- Pine v6 compile: FAIL — `CE10123 Cannot call 'plotshape' with argument 'size'='labelSize'`, lines 47-48. The script never reaches the chart.

![Original compile error](TEST-01-original-compile-error.png)

## Test 2 — v1.1 (fixed)
- Compile: PASS, legend reads "MM Trap Pro v1.1".
- Signal count, measured by a test-only counter on the chart (not part of the released script):
  - Oct 2025 - Dec 2026: SELL TRAP = 2, BUY TRAP = 2.
  - Whole loaded history (2022 - Dec 2026): SELL TRAP = 57, BUY TRAP = 56.
- Labels no longer overlap: each trap label sits clear of the bar and of its neighbour.
- Why the chart shows fewer labels than 57/56: those two numbers are the raw count of bars where the trap condition is true. The script declares `max_labels_count=100` and the history holds 113 signals (57 + 56), so TradingView drops the 13 oldest labels, and on a zoomed-out chart many of the remaining labels sit on top of each other. The number in the table is the signal count, not the number of labels you can count by eye.

![v1.1 full period](TEST-02-fixed-compiles.png)

## Known issue left open
- Trap naming is inverted: `bearTrap` is built from a green candle that fails the prior high and is labelled "SELL TRAP"; `bullTrap` is a red candle failing the prior low labelled "BUY TRAP". This is a logic issue, not a syntax one, and was not changed in v1.1.
