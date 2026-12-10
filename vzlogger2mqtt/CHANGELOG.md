# Changelog

## 1.1.0

- New per-meter option `meter1_aggfixedinterval` / `meter2_aggfixedinterval` (previously hardcoded to `true`,
  which remains the default) (thanks to @seeilts, #20/#21)
- Remove the hardcoded `duplicates` meter setting, which vzlogger ignores (it is a channel option and is only
  used by the Volkszaehler/InfluxDB backends, not by MQTT)
- Document S0 pulse meter setup in the README
