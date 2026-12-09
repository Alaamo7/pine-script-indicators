# Changelog

## v1.1 — 2026-12-09
- Fixed compile error on TradingView (Pine v6): `CE10123 — Cannot call 'plotshape' with argument 'size'='labelSize'`. The `size` argument was an input string where a `const string` is required.
  - Lines 47-48: `size=labelSize` -> `size=size.tiny`
- Result: the script now compiles and plots on EGX:COMI daily (2 signals over roughly 15 months).
- Known issue left open (needs a logic fix, not a syntax fix): trap labels are inverted — `bearTrap` is computed from a green candle that fails the prior high, yet it is labelled "SELL TRAP" (and the reverse for `bullTrap`). Not changed in this version to keep the fix limited to compilation.
- v1.0 is kept unchanged in this folder for reference.

## v1.0 — original release
- Initial version, does not compile on Pine v6.
