# Test Report — AboSamra Pro v1.2

Method: manual test on TradingView, default inputs, one chart per symbol, no other indicator loaded.

## Test 1 — EGX:RMDA, daily
- Price: 5.10
- Support: 4.50 (-13.33% from price)
- Resistance: 5.72 (+12.16% from price)
- State: between support and resistance (orange)
- Result: PASS — levels bracket the price.

![RMDA](TEST-01-rmda-support-resistance.png)

## Test 2 — EGX:COMI, daily
- Price: 125.97
- Support: 117.41 (-7.29% from price)
- Resistance: 131.36 (+4.28% from price)
- State: between support and resistance (orange)
- Result: PASS — levels bracket the price.

![COMI](TEST-02-comi-support-resistance.png)

## Comparison with v1.1
- v1.1 on EGX:RMDA: support 7.20, resistance 9.20, price 5.10, state "below support" — wrong levels for the symbol.
- v1.2 on the same chart: support 4.50, resistance 5.72 — correct.

## Known limitation
- With a 50-bar lookback the levels are short-term; on wide ranges they can sit far from the price. Raise `S/R Lookback` or enable the manual override for structural levels.
