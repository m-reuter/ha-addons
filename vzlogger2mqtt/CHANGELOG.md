# Changelog

## 1.1.0

- New per-meter options `meter1_aggfixedinterval` / `meter2_aggfixedinterval` and `meter1_duplicates` /
  `meter2_duplicates` (previously hardcoded to `true` and `60`, which remain the defaults). Setting `duplicates`
  to `0` is required for S0 pulse meters, otherwise pulses get lost at high consumption (thanks to @seeilts, #20/#21)
- Document S0 pulse meter setup in the README
