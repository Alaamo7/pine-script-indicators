# لوحة المؤشرات الفنية | Technical Panel (Pine Script v6)

Multi-factor technical dashboard drawn as a two-column table on the right side of the chart.
Arabic labels with English technical terms, colour-coded green / red / grey / amber, and an
overall score from 0 to 100.

![Technical Panel on EGX:AMII, 1D](2-cloud-browser-20261212-170230.png)

## Rows

| Row | What it shows | How it is computed |
| --- | --- | --- |
| السعر / التغير | Last price and daily change | `close`, `close - close[1]` |
| الاتجاه / Trend | Trend state | `ta.ema(close, 20/50/200)` alignment |
| الزخم / Momentum | Momentum state | `ta.rsi(close, 14)`, `ta.macd(close, 12, 26, 9)` |
| التذبذب / ATR % | Volatility as % of price | `ta.atr(14) / close * 100` |
| السيولة / Volume | Volume vs average | `volume` against `ta.sma(volume, 20)` |
| VWAP | Rolling VWAP | `ta.vwap` over the last 20 bars |
| الدعم / المقاومة | Support and resistance | `ta.lowest(low, N)` / `ta.highest(high, N)` |
| الموقع / Range | Where price sits in the range | position of `close` between support and resistance |
| التقييم / Score | Overall score | weighted sum of the rows above, 0-100 |

## Inputs

- Lengths: EMA fast / mid / slow, RSI, MACD fast / slow / signal, ATR, volume average, support/resistance lookback.
- `tfIn` — timeframe used for the calculations (empty = chart timeframe).
- `showPanel` — show or hide the table.
- Font size — صغير / عادي / كبير.

## Install

1. Open TradingView → Pine Editor → paste `1-panel.pine` → Save → **Add to chart**.
2. If candles cover the table, right-click the indicator name → **Visual order** → **Bring to front**.
3. Adjust the inputs from the indicator settings if the panel overlaps the price scale.

## Notes

Tested on TradingView with Pine Script v6 (compiles and renders, no runtime errors) on
`EGX:AMII`, 1D. A clean compile and render confirm technical compatibility only; this is
educational tooling and not investment advice.
