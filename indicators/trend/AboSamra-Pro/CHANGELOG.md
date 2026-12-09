# Changelog

## v1.2 — 2026-12-09
- Support and resistance are now calculated from price data instead of fixed inputs.
- New inputs:
  - `Use Manual Levels (override)` — bool, default `false`
  - `S/R Lookback (bars)` — int, default `50`
  - `Manual Support` — float, default `7.20`
  - `Manual Resistance` — float, default `9.20`
- Core change:
  - `support_level = useManualLevels ? manualSupport : ta.lowest(low, srLookback)`
  - `resistance_level = useManualLevels ? manualResistance : ta.highest(high, srLookback)`
- Why: v1.1 read support/resistance from fixed inputs (`support_level = input.float(7.20)`, `resistance_level = input.float(9.20)`, lines 25-26). On any symbol trading outside that range the dashboard showed meaningless levels — on EGX:RMDA at 5.10 it printed support 7.20 / resistance 9.20 and the state "below support".
- v1.1 is kept unchanged in this folder for reference.

## v1.1 — original release
- Initial version with fixed support/resistance inputs.
