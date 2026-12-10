# Changelog

## 1.1.0

- New per-meter option `meter1_aggfixedinterval` / `meter2_aggfixedinterval`, previously hardcoded to `true`
  (still the default). Thanks to @seeilts (#20, #21)
- Remove the ineffective hardcoded `duplicates` setting (no behavior change: vzlogger ignores it for MQTT output)
- Document S0 pulse meter setup in the README
