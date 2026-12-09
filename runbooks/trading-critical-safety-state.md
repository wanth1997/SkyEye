# Trading critical safety, binding or execution event

Used by `TradingCriticalSafetyState`, `TradingRiskStopped`, `TradingSidecarUnavailable`, `TradingRuntimeContractMissing`, `TradingRunBindingInvalid`, `TradingExecutionIncident`, `TradingCriticalLogEvent` and `TradingCriticalWarnEvent`.

## Symptoms

- Marker reason is `risk_halt`, `max_cycles_drain_failed` or `unknown`. A safe marker that fails the probe's consistency check is also published as `unknown`, so read the marker itself: see section 4.6 of [the runtime contract](../docs/trading-runtime-contract-agent-spec.md). Check the installed probe revision when interpreting older samples.
- A run is expected, but its runtime manifest contract is unavailable.
- Manifest, process, config snapshot, log or marker binding is invalid.
- `TradingRiskStopped` reports a raised risk-stop gauge. `TradingSidecarUnavailable` means a required sidecar has been down or its identity check has failed for two minutes. Inspect the affected strategy’s sidecar and binding signals.
- A high-confidence execution-confirmation event reached Loki. `TradingCriticalWarnEvent` matches the WARN messages `emergency_exit` and `unhedged_exposure`.
- An `ERROR`, `ERROR+N`, `FATAL` or `FATAL+N` event outside that incident taxonomy reached Loki.

`risk_halt` may leave the process alive. Process presence does not make the state safe.

## Immediate actions

Do not archive or overwrite current state. Do not assume the ERROR is harmless or restart the run.

```bash
cd "$TQ_REPO_ROOT"
ps ax -o pid=,lstart=,command= | grep '[q]uant'
shasum -a 256 "$TQ_CONFIG_PATH"
```

Use the [local binding check](#local-binding-check) before inspecting the source log. An absent marker is possible during an active run. If a marker exists, its binding must agree with the manifest. If only `tnauqquant_config_snapshot_match` is `0`, the running process and its manifest-bound log remain observable, but the on-disk config has changed since launch; preserve both hashes and do not rewrite the manifest to hide the drift. Then inspect the actual long/short inventory on both exchanges and decide whether an operator-led neutralization or shutdown is required.

The marker is first-critical-wins. Never replace it with a safe marker to make the alert disappear.

### Local binding check

On the affected host, use Bash with the affected strategy’s configured `TQ_*` values. Set `TEXTFILE` to this instance’s [platform-specific probe output](trading-telemetry-missing.md#immediate-actions) and confirm its timestamp is fresh. For a live process, compare its PID, executable, start time and config path with the manifest. The [probe](../agents/alloy/trading/probe.sh) checks PID and start time for `process_identity_ok`. A zero process count leaves no live PID to verify. `config_snapshot_match` independently compares the current config with the launch hash.

```bash
awk '/^tnauqquant_(probe_timestamp_seconds|process_count|process_identity_ok|strategy_identity_ok|config_snapshot_match|log_binding_ok|marker_binding_ok)[{ ]/ {
  name=$1; sub(/\{.*/, "", name); print name, $NF
}' "$TEXTFILE"
```

The check below reads only local metadata. It checks the probe’s required v1 fields in the manifest and in any present marker, then compares the manifest with the configured deployment and the marker’s binding fields with the manifest. A missing marker is valid for this check. The probe reports on-disk config hash drift separately. Before allowing a log read, the check requires a regular file in the configured log directory with this run’s name and a match for the strategy’s exact glob. Confirm the installed glob identifies this strategy’s files. If the file is missing, the glob is ambiguous or the check fails, preserve the evidence and leave the log unread. [Trading raw log glob](../agents/alloy/trading/README.md#tighten-an-installed-raw-log-glob)

```bash
check_run_binding() (
  set -u
  marker=/dev/null
  count=0
  if [[ -e "$TQ_DONE_MARKER" || -L "$TQ_DONE_MARKER" ]]; then
    [[ -f "$TQ_DONE_MARKER" && -r "$TQ_DONE_MARKER" ]] || return 1
    marker=$TQ_DONE_MARKER
    count=1
  fi
  log_path=$(jq -ers --slurpfile marker "$marker" --argjson count "$count" \
    --arg strategy "$TQ_STRATEGY" --arg instance "$TQ_INSTANCE_ID" \
    --arg exe "$TQ_EXECUTABLE" --arg cfg "$TQ_CONFIG_PATH" --arg done "$TQ_DONE_MARKER" '
    def single_line: type == "string" and (contains("\n") | not);
    def absolute_path: single_line and startswith("/");
    select(length == 1 and (.[0] | type) == "object") | .[0] as $m |
    select($m.schema_version == 1 and $m.state == "running" and
           all($m.run_id, $m.strategy, $m.instance_id, $m.config_sha256, $m.process_started_at; single_line) and
           all($m.executable, $m.config_path, $m.log_path, $m.done_marker_path; absolute_path) and
           $m.strategy == $strategy and $m.instance_id == $instance and
           $m.executable == $exe and $m.config_path == $cfg and $m.done_marker_path == $done and
           ($m.pid | type == "number" and . > 0) and
           ($m.config_sha256 | test("^[0-9a-f]{64}$")) and
           ($m.run_id | test("^[A-Za-z0-9][A-Za-z0-9_.-]{0,127}$")) and
           (($m.log_path | split("/") | last) == ($m.run_id + ".raw.log")) and
           ($marker | length) == $count and
           all($marker[]; . as $d | ($d | type) == "object" and $d.schema_version == 1 and
               all($d.reason, $d.phase, $d.completed_at; type == "string") and
               all($d.long_btc, $d.short_btc, $d.net_btc, $d.dust_tolerance_btc; type == "number") and
               ($d.error == null or ($d.error | type) == "string") and
               all(["run_id","instance_id","strategy","pid","config_sha256"][];
                   . as $k | $d[$k] == $m[$k]))) | $m.log_path
  ' "$TQ_RUN_MANIFEST") || return 1
  pattern=${TQ_RAW_LOG_GLOB##*/}
  [[ -f "$log_path" && ! -L "$log_path" &&
     "${log_path%/*}" -ef "${TQ_RAW_LOG_GLOB%/*}" &&
     "${log_path##*/}" == $pattern ]] || return 1
  if (( count )); then
    echo 'Manifest, marker and log binding match.'
  else
    echo 'Manifest and log binding match. No marker is present.'
  fi
  if [[ ${1:-} == read-log ]]; then tail -n 200 -- "$log_path"; fi
)
check_run_binding || { echo 'Binding unconfirmed. Leave the log unread.' >&2; false; }
```

The default check prints only the result. After the local process checks and incident authorization, `check_run_binding read-log` repeats the binding checks before reading the last 200 lines from the verified path. Keep raw log contents on the source host.

## Silencing

Never silence `TradingCriticalSafetyState` alone. Once promoted, a silenced source can still inhibit `TradingCriticalLogEvent` and `TradingCriticalWarnEvent`, so none of the three is delivered. Silence all three together: see [trading-alert-promotion.md](./trading-alert-promotion.md#silence-規則).

## Execution-confirmation incident

`TradingExecutionIncident` is intentionally message-based rather than level-based. It covers:

- `coordinator_fence_stalled`
- `mexcui_recovery_required`
- `mexcui_recovery_required_refusing_normal_startup`
- `shutdown_with_unconsumed_continuation`
- `coordinated_shutdown_preserved_unresolved_fence`

Treat any of these as an unresolved execution state until both venues' actual inventory and open orders have been reconciled. `disposition=unresolved ui_submission_status=accepted` by itself is not an incident: that is a normal asynchronous submission state and must be paired with one of the allowlisted failure messages before this alert fires.

The generic ERROR-family alert explicitly excludes this taxonomy. This keeps one incident from producing two page candidates when the shadow rules are later promoted.

## Runtime contract missing

`TradingRuntimeContractMissing` means `run_expected=1` while `runtime_contract_available=0`. Preserve the current manifest path and process evidence before any restart. Confirm whether the manifest is absent, unreadable, stale, or inconsistent with the running process. Do not infer safety from `process_count=0`: the previous run may have exited with unresolved exposure.

The dashboards split binding into three signals:

- `Runtime Contract` — whether the manifest contract is available.
- `執行綁定` — process, strategy, log and marker identity agreement.
- `Config 快照` — whether the current on-disk config still matches the launch snapshot.

This separation prevents an older config drift from masking a newly missing runtime contract.

## Central verification

In Explore, replace `SERVER` and `STRATEGY` with both labels from the alert.

```promql
tnauqquant_done_marker{product="tnauqquant",environment="production",server_id="SERVER",strategy="STRATEGY"}
min({__name__=~"tnauqquant_(process_identity_ok|strategy_identity_ok|config_snapshot_match|log_binding_ok|marker_binding_ok)",product="tnauqquant",environment="production",server_id="SERVER",strategy="STRATEGY"})
```

```logql
{product="tnauqquant",environment="production",server_id="SERVER",strategy="STRATEGY"}
| logfmt
| msg=~"coordinator_fence_stalled|mexcui_recovery_required|mexcui_recovery_required_refusing_normal_startup|shutdown_with_unconsumed_continuation|coordinated_shutdown_preserved_unresolved_fence"

{product="tnauqquant",environment="production",server_id="SERVER",strategy="STRATEGY",level=~"ERROR([+][0-9]+)?|FATAL([+][0-9]+)?"}
| logfmt
| msg!~"coordinator_fence_stalled|mexcui_recovery_required|mexcui_recovery_required_refusing_normal_startup|shutdown_with_unconsumed_continuation|coordinated_shutdown_preserved_unresolved_fence"
```

Execution identifiers (`grant_id`, `mutation_id`, `mutations`, `account`), trace identifiers, order references and local paths are scrubbed on the source host before Loki ingestion. Use the source raw log under the incident-handling authorization when those identifiers are required for reconciliation; never add them as Loki labels.

Resolve only after the exposure decision is complete and the run state is archived according to the Trading contract. A Loki alert resolves once its lookback contains no matching events; that does not resolve the underlying incident by itself.

## Post-incident

- Preserve the scrubbed Loki event, source raw log, manifest, marker and config hash.
- Record exchange inventory and the operator decision.
- Add an explicit message taxonomy rule if a recurring critical WARN is not yet allowlisted.
