## 0.11.0-median.1 / 2026-12-18

Fork of SuperQ/smokeping_prober at 234d0bf (0.11.0). See README.md for details.

* [CHANGE] New config format: `hosts` is a list of objects (`host`, optional
  per-host settings and `labels`); target groups get an optional `name`.
  The group-level single `host` key is removed.
* [CHANGE] Config is parsed in strict mode: unknown keys are errors.
* [CHANGE] Hosts given on the command line are ignored; targets come only from
  the config file. `--ping.size`, `--ping.tos` and `--privileged` no longer
  affect probes; set `size`, `tos` and `protocol` in the config instead.
* [CHANGE] Default `--buckets` changed to
  `0.01,0.02,0.03,0.04,0.05,0.075,0.1,0.15,0.2,0.25,0.3,0.4,0.5,0.75,1.0,1.5`.
* [CHANGE] Remove automaxprocs; Go 1.25+ sets GOMAXPROCS from cgroup limits.
* [FEATURE] Every probe parameter (`interval`, `network`, `protocol`, `size`,
  `source`, `tos`, `median_horizon`, `median_warmup`) can be set on a group
  and overridden per host; labels are merged, host values win.
* [FEATURE] Per-host streaming median of RTT, exported as
  `smokeping_response_median_seconds`. Tuned by `median_horizon` (time to
  follow a 2x change, default 5m) and `median_warmup` (default 30s).
* [FEATURE] New histogram `smokeping_response_ratio` of RTT divided by the
  median; buckets set with `--ratio-buckets`.
* [ENHANCEMENT] Config is validated before it is applied; a reload with an
  invalid config keeps the previous one running.
* [ENHANCEMENT] Probe start splay takes per-host intervals into account.
* [BUGFIX] Labels defined only on a host (not on its group) were dropped
  from metrics.

## 0.12.0 / 2026-06-10

* [CHANGE] Drop `go.uber.org/automaxprocs` now that Go 1.25 is required.

## 0.11.0 / 2026-03-09

* [FEATURE] Add custom label list per target #215
* [ENHANCEMENT] Capture pinger errors #229
* [BUGFIX] Disable TTL statistics to fix memory leak #197

## 0.10.0 / 2025-04-07

* [FEATURE] Add traffic class setting #181
* [BUGFIX] Rename time logging field #192

## 0.9.0 / 2025-01-21

Note that this version now uses a BPF filter in privileged mode to improve perforamnce.

* [CHANGE] Update logging to Go slog library #173
* [ENHANCEMENT] Improve performance #178

## 0.8.1 / 2024-04-02

* [BUGFIX] Fix no unlock upon error #148

## 0.8.0 / 2024-04-02

* [FEATURE] Support runtime config reload #121

## 0.7.3 / 2024-03-10

* [BUGFIX] Fix incorrect label setting #141 #142

## 0.7.2 / 2024-03-09

* [BUGFIX] Fix config_last_reload_successful description #127

## 0.7.1 / 2023-07-12

* [BUGFIX] Ignore network read timeout errors #115

## 0.7.0 / 2023-07-10

* [FEATURE] Make source ip configurable #83
* [FEATURE] Add metrics for send and receive errors #109
* [FEATURE] Enable native histograms  #108

## 0.6.1 / 2022-06-08

* [BUGFIX] Fix RecordRtts memory leak for config file targets #73

## 0.6.0 / 2022-05-23

* [CHANGE] Exit with a non-zero error code on fatal error #70
* [FEATURE] Add TLS/Auth from exporter-toolkit #69

## 0.5.2 / 2022-03-17

Re-tag release.

## 0.5.1 / 2022-03-16

* [BUGFIX] Fix histogram buckets #65

## 0.5.0 / 2021-12-19

* [FEATURE] Support loading targets from a config file #54

## 0.4.2 / 2021-04-10

* [BUGFIX] Fix sequence number wrapping #53

## 0.4.1 / 2021-02-02

* [ENHANCEMENT] Smooth out pingers over the interval #48
* [BUGFIX] Fix memory leak #49

## 0.4.0 / 2021-01-31

* [FEATURE] Add support for duplicate packet detection #47

## 0.3.1 / 2020-06-04

Rebuild with latest Go / vendoring.

## 0.3.0 / 2019-06-25

* [FEATURE] Enable pprof
* [FEATURE] Add TTL monitoring #20
* [ENHANCEMENT] Update to latest upstream go-ping library #20

## 0.2.0 / 2019-05-14

* [FEATURE] Add example rules file. #12
* [FEATURE] Allow setting buckets from flag. #17

## 0.1.0 / 2018-11-08

Initial release
