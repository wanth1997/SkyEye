# Trading telemetry missing or stale

`TradingTelemetryMissing` compares each production inventory target with its probe timestamp at each evaluation. A missing timestamp or an absolute difference of at least 180 seconds leaves the target unmatched and fires immediately (`for: 0m`). [Rule definitions](../prometheus/rules/trading.yml)

## Symptoms

The metric series is absent or its timestamp is frozen. Possible causes include a stopped probe, stopped Alloy, network/Cloudflare failure, asleep/offline host or revoked service token. The alert intentionally does not depend on an agent-reported `run_expected` value.

## Immediate actions

Use both the alert’s `server_id` and `strategy` to select the host and probe. Check host reachability and clock, then the monitor and Alloy.

On Linux, set `STRATEGY` to the alert’s strategy slug and check the matching timer, journal and textfile:

```bash
systemctl status "skyeye-trading-probe@${STRATEGY}.timer" alloy.service
sudo journalctl -u "skyeye-trading-probe@${STRATEGY}.service" --since='10 minutes ago'
sudo stat "/var/lib/skyeye-trading/textfile/tnauqquant-${STRATEGY}.prom"
```

On the Trading Mac:

```bash
brew services info grafana/grafana/alloy
launchctl print "gui/$(id -u)/com.wanbrain.skyeye-trading-probe"
curl -fsS http://127.0.0.1:12345/-/ready
tail -n 100 "$(brew --prefix)/var/log/alloy/trading-probe.err.log"
tail -n 100 "$(brew --prefix)/var/log/alloy.err.log"
ls -l "$(brew --prefix)/var/lib/alloy/trading-textfile/tnauqquant.prom"
```

If the probe output is fresh but central metrics are missing, inspect Alloy for `401`, `403`, DNS or connection errors. Identify the credential used by each receiver. The Trading Mac reads `config.env`. Linux Trading shares the host’s base `prometheus.remote_write.central` and `loki.write.central` receivers with other sources. Follow the [host-specific rotation checks](../docs/trading-new-server-handoff.md#rotation-revocation-and-retirement) to preserve all mappings and establish that the replacement credential delivered both streams before revocation.

Restarting Alloy or reloading the probe launchd job is allowed after diagnosis because neither controls the trading process. Never restart Trading merely to clear this alert.

## Verify recovery

In Explore, substitute the alert labels for `SERVER` and `STRATEGY`.

```promql
abs(time() - tnauqquant_probe_timestamp_seconds{product="tnauqquant",environment="production",server_id="SERVER",strategy="STRATEGY"})
```

Confirm the age falls below 180 seconds and the timestamp advances across successive probe and scrape intervals. Also verify that Loki resumes without a large unexpected historical replay.

## PnL history unavailable

`TradingPnlHistoryUnavailable` is a Medium shadow alert for inventory targets marked `history_capable="true"`. It fires after two minutes without both a valid output and a build timestamp within 180 seconds of the central clock. It does not imply that the trading process or the 15-second runtime probe has stopped.

On the Trading Mac:

```bash
launchctl print "gui/$(id -u)/com.wanbrain.skyeye-trading-pnl-history"
tail -n 100 "$(brew --prefix)/var/log/alloy/trading-pnl-history.err.log"
ls -l "$(brew --prefix)/var/lib/alloy/trading-textfile/tnauqquant-pnl-history.prom"
sed -n '1,240p' "$(brew --prefix)/var/lib/alloy/trading-textfile/tnauqquant-pnl-history.prom"
```

Verify recovery centrally:

```promql
abs(time() - tnauqquant_pnl_history_build_timestamp_seconds{product="tnauqquant",environment="production",server_id="SERVER",strategy="STRATEGY"})
```

The age must fall below 180 seconds and `tnauqquant_pnl_history_valid` must equal `1`. Diagnose malformed or conflicting source events before restarting only the history LaunchAgent. Do not delete the private history cache or raw logs: retained per-run summaries may be the only source for rotated runs.

## Source clock ahead

`TradingSourceClockAhead` fires after two minutes of finding probe samples in the future window from one to five minutes ahead of the central evaluation time. Probe and Alloy share that clock, so ages look normal while the data is delayed by the skew: a frozen probe stays green for as long as the host is ahead.

1. Treat every freshness indicator for this host as unknown until the clock is fixed.
2. Check time sync on the host and correct it.
3. Expect `TradingTelemetryMissing` after the correction. Prometheus rejects the corrected samples as out of order until central time passes the newest future sample, at most 10 minutes later.

A host more than 10 minutes ahead does not raise this alert: Prometheus rejects all of its samples and `TradingTelemetryMissing` fires instead.

## Post-incident

- Record whether the failure was probe, Alloy, host, network, Access policy or token.
- Revoke the old host-specific token after rotation.
- If the server was intentionally retired, remove/disable its central inventory before stopping telemetry.
