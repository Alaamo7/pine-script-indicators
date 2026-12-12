# لوحة المؤشرات الفنية | Technical Panel (Pine Script v6)

Multi-factor technical dashboard drawn as a two-column table on the right side of the chart.
Arabic labels with English technical terms, colour-coded green / red / grey / amber.

| Version | File | Screenshot | Layout |
| --- | --- | --- | --- |
| v1 | `1-panel.pine` | `2-cloud-browser-20261212-170230.png` | 10 rows, one flat list |
| v3 | `1-technical-panel-v3.pine` | `2-panel-v3-egx-amii-1d.png` | 4 sections, scored rows |
| v5 | `technical-panel-v5.pine` | `2-panel-v5-egx-amii-1d.jpg` | single-column report + S/R zones |

## v3 layout

- **التقييم العام للشركة** — overall score %, conditions met (x/23), trend state, KER with its score.
- **تقييم الأسهم** — momentum (x/6), volume ratio (x/5), RSI (x/10), MACD (x/10), WaveTrend WT1/WT2 (x/10), ADX with +DI/-DI (x/10).
- **تفاصيل الدخول** — entry direction, entry zone, stop, first target, extended target, R:R.
- **تفاصيل التوقع** — expected move from ATR, volatility state, position in range, support/resistance.

Every score is a count of conditions actually met on the chart data: KER (Kaufman Efficiency
Ratio), WaveTrend on hlc3, Squeeze as Bollinger inside Keltner, ADX/DI from `ta.dmi`, and EMA
slopes over 5 bars. No fixed or invented numbers.

## Inputs

- Lengths: EMA fast / mid / slow, RSI, MACD fast / slow / signal, ATR, volume average, support/resistance lookback, KER, WaveTrend, Squeeze BB/KC, ADX.
- `tfIn` — timeframe used for the calculations (empty = chart timeframe).
- `showPanel` — show or hide the table; font size صغير / عادي / كبير.
- Risk: stop = ATR × multiplier, extended target = R × multiplier.

## v5 additions

- **Support and resistance are zones, not lines.** Swing highs and lows are clustered with an ATR margin,
  then drawn as shaded rectangles from the bar where the zone formed to the last bar: red for resistance,
  green for support, each with a label showing its price range.
- **The panel is a single column report.** Title with ticker and timeframe, then `القرار` (decision),
  `التوجيه` (guidance), `التقييم الكلي %` and `تقييم الصفقة %`, entry / stop / targets,
  `أقرب منطقة دعم` and `أقرب منطقة مقاومة` with their ranges, then 2-4 reason lines.
- **Entry, stop and targets use the zone edges** instead of single numbers.
- **Every zone is named and coloured in the legend**: `مقاومة R1`, `مقاومة R2`, `دعم S1`, `دعم S2`.
  A Pine legend title is a fixed string, so the live price range is drawn on the chart label and written
  in the panel row, not inside the legend title.
- Chart drawings kept from v4: EMA 20 / 50 / 200, VWAP, entry / stop / target lines, optional fib levels,
  each group with its own show/hide input.

## Install

1. Open TradingView → Pine Editor → paste the `.pine` file → Save → **Add to chart**.
2. If candles cover the table, right-click the indicator name → **Visual order** → **Bring to front**.
3. If an older panel is still on the chart, remove it from the legend so the tables do not overlap.

## Notes

Tested on TradingView with Pine Script v6 (compiles and renders, no runtime errors) on
`EGX:AMII`, 1D. A clean compile and render confirm technical compatibility only; this is
educational tooling and not investment advice.
