# TNAUQQuant server monitoring handoff

This is the self-contained, non-secret contract for production Trading hosts. The original section covers the two-exchange macOS target; the Linux coexistence section covers Trading01 and future hosts with an existing Alloy pipeline.

## Fixed identities

| Field | Production value |
|---|---|
| `product` | `tnauqquant` |
| `environment` | `production` |
| `server_id` | `macmini-m2` |
| `strategy` | `toobit-mexc-btc` |
| launch mode | `scripts/tq live run --human <config>` inside operator tmux |
| auto-restart | disabled |
| primary PNL | latest `stable=true` `real_pnl_usdt` |
| Alloy version | a macOS version listed in `agents/alloy/alloy-versions.env` (currently 1.18.1); record exact output |

The macOS host's `server_id` is `macmini-m2` since the 2026-11-01 cutover (decision D14 on 2026-10-31). Pre-rename data and the host cutover procedure are described in the [archived cutover record](archive/trading-serverid-cutover-macmini-m2.md).

Paths are intentionally not fixed. A different username or repo root changes only the host deployment env, never central labels, rules or dashboard queries.

## Prerequisites

- Trading checkout contains merge `fd317b51c3b617a8bf9b9f04e692649a45acf4c4` or a descendant.
- The untracked Trading `.env` sets `TQ_STRATEGY=toobit-mexc-btc`.
- The canonical Trading launcher creates `run-state/toobit-mexc-btc/current.json` and `current.done.json` using schema v1.
- A host-specific Cloudflare service token is authorized only for `prom-push` and `loki-push`; do not include it in the report or Git.
- The SkyEye operator has registered `macmini-m2` centrally in shadow mode.

## Required report before changes

Return the following outputs with home/repo paths left intact, but with no credentials, account IDs or order payloads:

```bash
sw_vers
uname -m
brew --prefix
alloy --version
git -C "$TQ_REPO_ROOT" rev-parse HEAD
realpath "$TQ_REPO_ROOT"
realpath "$TQ_CONFIG_PATH"
shasum -a 256 "$TQ_CONFIG_PATH"
ls -ld "$(dirname "$TQ_RAW_LOG_GLOB")" "$(dirname "$TQ_RUN_MANIFEST")"
```

Also report the config `instance_id`, sidecar tmux session name, sidecar identity-file path and loopback health URL. Do not print `.env`.

If `alloy --version` is not a version listed in `agents/alloy/alloy-versions.env` for the host's platform, stop and report it; the installers refuse it, and `SKYEYE_ALLOY_UNTESTED_VERSION` is not for production hosts. Check `alloy --version | head -1` read-only the same way before every later re-run of an installer.

## Host deployment env

Copy `agents/alloy/trading/deployment.env.example` to `$(brew --prefix)/etc/alloy/config.env`, mode `0600`, then set:

```text
TQ_ENVIRONMENT=production
TQ_SERVER_ID=macmini-m2
TQ_STRATEGY=toobit-mexc-btc
TQ_REPO_ROOT=/Users/wan/projects/tnauqquant
TQ_REPO_ROOT_REGEX=(/Users/wan/projects/tnauqquant)
TQ_EXECUTABLE=/Users/wan/projects/tnauqquant/quant
TQ_CONFIG_PATH=/Users/wan/projects/tnauqquant/config/toobit-mexc.yaml
TQ_RAW_LOG_GLOB=/Users/wan/projects/tnauqquant/logs/live-runs/*.raw.log
TQ_RUN_MANIFEST=/Users/wan/projects/tnauqquant/run-state/toobit-mexc-btc/current.json
TQ_DONE_MARKER=/Users/wan/projects/tnauqquant/run-state/toobit-mexc-btc/current.done.json
TQ_INSTANCE_ID=mexc-toobit-btc-initiator-hedge
TQ_SIDECAR_SESSION=goexchange-sidecar
TQ_SIDECAR_IDENTITY_FILE=/Users/wan/projects/tnauqquant/logs/sidecar-runtime.identity
TQ_SIDECAR_HEALTH_URL=http://127.0.0.1:3457/health
TQ_REQUIRE_RUNTIME_CONTRACT=1
TQ_TIMEZONE=Asia/Taipei
```

Keep `TQ_POC_RUN_EXPECTED=1` only as the expected-state default. Production requires the manifest/marker contract and never selects a current run by log mtime.

## Installation and validation

```bash
cd <SkyEye checkout>
chmod 600 "$(brew --prefix)/etc/alloy/config.env"
render_dir=$(mktemp -d "${TMPDIR:-/tmp}/skyeye-trading-render.XXXXXX")
agents/alloy/trading/setup-macos.sh --render-only "$render_dir"
plutil -lint "$render_dir/com.wanbrain.skyeye-trading-probe.plist"
alloy validate "$render_dir/config.alloy"
agents/alloy/trading/setup-macos.sh --no-start
```

`--no-start` is only for this first install, while Alloy and both SkyEye launchd jobs are stopped; once anything runs it refuses. After the SkyEye operator approves the report and access policy, run the installer without `--no-start`. It starts only Alloy and the read-only probe and PNL-history jobs. Later re-runs apply only what changed: a `config.alloy` change is a reload, a `config.env` or `extra-args.txt` change is a restart, and a failure restores the previous files and services. The exception is a failure after a restart on an edited `config.env` or `extra-args.txt`. The installer never copies those two files, so it exits 3 with `rollback_incomplete` and the steps to recover by hand; see [What a Mac install or re-run does](../agents/alloy/trading/README.md#what-a-mac-install-or-re-run-does). The first re-run with this installer version restarts Alloy once, because no record of the installed `config.env` exists yet.

Verify within 30 seconds:

```bash
brew services info grafana/grafana/alloy
launchctl print "gui/$(id -u)/com.wanbrain.skyeye-trading-probe"
sed -n '1,240p' "$(brew --prefix)/var/lib/alloy/trading-textfile/tnauqquant.prom"
```

Central acceptance requires logs, probe metrics, stable Real PNL equality, correct Running/Completed/Critical state, path scrubbing and zero external notifications while shadowed. Observe one complete Trading cycle before requesting paging.

## Linux coexistence example: Trading01 (Robinhood)

| Field | Value |
|---|---|
| `product` | `tnauqquant` |
| `environment` | `production` |
| `server_id` | `trading01` |
| `strategy` / `instance_id` | `lighter-robinhood-btc-canary` |
| executor mapping | `lighter-robinhood-main=lighter` |
| sidecar required | `0` |
| repo root | `/home/ubuntu/tnauqquant` |

Trading01 already runs Alloy for ZenIncome. Do not run the generic Linux installer that overwrites `/etc/alloy/config.alloy`, and do not define another central remote-write or Loki sink. Copy the strategy's `deployment-linux-*.env.example` to a private mode-`0600` path, verify its dedicated executable/config/log/manifest bindings, then follow [Add or remove a Trading target](../agents/alloy/trading/README.md#add-or-remove-a-trading-target): one `setup-linux.sh add` on the host, one `scripts/trading-target add` PR, and one `scripts/central-deploy` on monitoring-prod.

`add` validates the combined `/etc/alloy` directory, installs the per-strategy env and Loki fragment plus the shared textfile collector and read-only `skyeye-trading-probe@STRATEGY` templates, reloads Alloy and enables only that probe, with an exact rollback record. Re-running `add` for an installed strategy keeps whether its probe timer is enabled at boot and whether it is running, so a stopped or disabled Mainnet probe stays that way; only `--enable-probe` enables and starts it. The textfile directory is setgid `ubuntu:alloy` mode `2770`, each strategy output is `0640`, and Alloy receives only the ACL permissions needed to discover/read each exact raw-log glob. Mainnet begins with `TQ_POC_RUN_EXPECTED=0`; monitoring it does not start the strategy. (The 2026-09 singleton migration used the flag form with `--migrate-singleton --no-start`; new targets do not need it.)

Before and after installation record:

```bash
pgrep -af '/home/ubuntu/tnauqquant/(bin/[^/]+/)?quant([[:space:]]|$)' || true
tmux list-panes -a -F '#{session_name} #{pane_pid} #{pane_current_command}'
alloy --version | head -1
systemctl is-active alloy
systemctl is-active skyeye-trading-probe@lighter-robinhood-btc-canary.timer
find /var/lib/skyeye-trading/textfile -maxdepth 1 -type f -name 'tnauqquant-*.prom' -print
```

The installer must not start, stop, or restart the trading process. If `current.json` still says `running` after that process exited and no bound done marker exists, leave the files unchanged: SkyEye should surface ProcessDown in shadow mode (the former `TradingPnlTelemetryStale` alert was removed on 2026-11-23 per Wan's decision because high volatility or wide spreads legitimately delay cycle completion beyond 5 minutes). When the operator stopped that strategy on purpose and it is to stay stopped, set `TQ_STRATEGY_DISABLED=1` in its SkyEye instance env and re-run `add` instead of editing any tnauqquant file; the probe then reports it as not expected, and a start raises `TradingUnexpectedProcess` until the setting goes back to `0`.

## Rotation, revocation and retirement

- **macOS:** rotate a token by authorizing a new token for the two push apps, replacing only this host's `config.env`, restarting Alloy and verifying both streams. Apply the fleet-wide revocation check below.
- **Linux:** the [Trading log fragment](../agents/alloy/trading/config-linux.alloy.tmpl) and [shared textfile fragment](../agents/alloy/trading/config-linux-metrics.alloy.tmpl) forward to the host’s existing `loki.write.central` and `prometheus.remote_write.central`. Rotate the credential where the base Alloy configuration defines each receiver, using that host’s full existing settings. Preserve all strategy fragments and all other products’ journal and scrape mappings.
- **Before revoking the old token on either platform**, check every host assigned that token, including non-Trading hosts. Each active consumer must show successful Access requests from its running Alloy with the replacement credential on every push application it uses, alongside fresh data from each configured source, including co-located services. Trading uses both push applications. Keep the old token valid until all consumers have either passed those checks or been confirmed retired. [Central rotation procedure](operations.md#cf-access-service-token-skyeye-agent-push)
- To retire one strategy, run `scripts/trading-target remove` (PR, merge, `scripts/central-deploy`) first so `TradingTelemetryMissing` cannot fire, then follow the host procedure for the platform. The `sudo agents/alloy/trading/setup-linux.sh retire --strategy STRATEGY` step applies to Linux. For macOS, use the [platform note](operations.md#retiring-a-product). [Add or remove a Trading target](../agents/alloy/trading/README.md#add-or-remove-a-trading-target).
- To retire a whole host, retire each strategy as above, then stop Alloy. Revoke its credential only when the assignment inventory and cutover evidence confirm that no other host or push application still uses it. Archive the remaining host state.
- Never reuse the development token on production or leave the development target active after that Mac stops running Trading.
