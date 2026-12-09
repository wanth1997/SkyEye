# Trading process identity or availability

Used by `TradingProcessDown`, `TradingDuplicateProcess` and `TradingUnexpectedProcess`.

## Symptoms

| Rule | Expression to investigate | Duration |
|---|---|---|
| `TradingProcessDown` | The run is expected and the exact process count is zero. The rule excludes a target explicitly reporting invalid binding. | 2 minutes |
| `TradingDuplicateProcess` | The exact process count exceeds one. | 30 seconds |
| `TradingUnexpectedProcess` | The run is not expected and a process exists. A critical terminal marker suppresses this condition. | 2 minutes |

All three are High shadow rules. Match the production `server_id` and `strategy` from the alert to the [inventory](../prometheus/rules/trading-targets.yml). [Rule definitions](../prometheus/rules/trading.yml)

## Immediate actions

Do not auto-restart, kill, archive run state or launch another process. First identify the run and confirm real exchange exposure.

On the affected host, use the strategy’s configured manifest and marker paths. With the host’s `TQ_*` paths available locally, inspect the binding and process count:

```bash
ps ax -o pid=,lstart=,command= | grep '[q]uant'
```

Run the [local binding check](trading-critical-safety-state.md#local-binding-check) with that strategy’s instance settings. It compares `run_id`, `instance_id`, `strategy`, PID and the launch config hash of a present marker, plus the expected executable, config and log paths. It reports whether the marker is absent. For a live PID compare its start time and command with the manifest before attributing any activity to it.

For Linux, inspect `skyeye-trading-probe@STRATEGY.service` and that instance’s `tnauqquant-STRATEGY.prom`. On macOS use the configured textfile directory and `tnauqquant.prom`. [Platform-specific probe checks](trading-telemetry-missing.md#immediate-actions)

Verify the manifest PID, executable, config hash, log path and current process all describe the same run. For duplicate processes, determine which PID owns each exchange action before deciding which process may be stopped.

For a safe marker (`max_cycles_complete` or `reduce_only_complete`), verify the marker binding and flat inventory before following the archive procedure in the Trading repo's `docs/trading-run-contract.md`.

## Central verification

In Explore, substitute both alert labels for `SERVER` and `STRATEGY`.

```promql
trading_strategy_process_count{product="tnauqquant",environment="production",server_id="SERVER",strategy="STRATEGY"}
trading_strategy_run_expected{product="tnauqquant",environment="production",server_id="SERVER",strategy="STRATEGY"}
trading_strategy_done_marker{product="tnauqquant",environment="production",server_id="SERVER",strategy="STRATEGY"}
```

Recovery is proven only when the process count and current runtime contract agree. Process count `0` is correct after a verified safe completion; process count `1` is correct while running.

## Post-incident

- Preserve the bound raw log, manifest and marker before archive.
- Record whether the alert was Down, Duplicate or Unexpected and the real exchange inventory at diagnosis time.
- Do not promote paging if a safe completion produced a false ProcessDown.
