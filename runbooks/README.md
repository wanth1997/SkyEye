# SkyEye runbooks

Prometheus and Loki rules can share a runbook. The table lists every rule with a `runbook_url` in this repository. High and Medium Telegram templates include the link when it is common to the alert group. Shadow alerts remain available for investigation in the rule engine.

## Style

- **Symptoms first, causes second, commands third.** In a 3 AM page, you're scrolling, not reading.
- **Copy-paste blocks** — every `bash` / `promql` / `logql` block should run as-is without edits except the obvious `$PRODUCT` placeholder.
- **No prose essays.** A runbook that takes 10 minutes to skim is worse than no runbook. Keep under 200 lines.
- **Link to data**, don't repeat it. Use the [project brief](../docs/project-brief.md) for architecture and the [documentation index](../docs/README.md) for operator procedures. Runbooks are the emergency kit, not the manual.

## Alert lookup

| Rule | Runbook | Severity |
|---|---|---|
| `BackendDown` | [backend-down.md](./backend-down.md) | High |
| `High5xxRate` / `Critical5xxRate` | [high-5xx.md](./high-5xx.md) | Medium / High |
| `PaymentCreate5xxWarning` / `PaymentCreate5xxCritical` | [high-5xx.md](./high-5xx.md) | Medium / High (shadow) |
| `PaymentOrderGenerationFailure` | [high-5xx.md](./high-5xx.md) | High (shadow) |
| `LinkCourt401Surge` / `LinkCourt401SurgeByHandler` / `LinkCourt429Surge` | [linkcourt-auth-surge.md](./linkcourt-auth-surge.md) | Medium (shadow) |
| `HostDiskLow` / `HostDiskCritical` | [disk-full.md](./disk-full.md) | Medium / High |
| `HostHighCPU` | [high-cpu.md](./high-cpu.md) | Medium |
| `HostOOM` | [oom.md](./oom.md) | High |
| `PrometheusBackupStale` / `PrometheusBackupStaleCritical` / `PrometheusBackupSignalMissing` / `PrometheusBackupSnapshotsAccumulating` | [backup-failed.md](./backup-failed.md) | Medium / High / Medium / Medium (shadow) |
| `PaymentSuccessRateLow` | [payment-zero.md](./payment-zero.md) | High |
| `ExternalApiDown` / `TlsCertExpired` | [external-api-down.md](./external-api-down.md) | High |
| `SchedulerNoHeartbeat` | [scheduler-dead.md](./scheduler-dead.md) | High |
| `SkyEyeWatchdog` / `AlertmanagerDown` | [skyeye-watchdog.md](./skyeye-watchdog.md) | None (external dead man's switch) / High |
| `AllRemoteAgentsSilent` | [all-remote-agents-silent.md](./all-remote-agents-silent.md) | High (shadow) |
| `WindowsHostStale` / `WindowsDiskLow` / `WindowsDiskCritical` / `WindowsClockSkew` / `AlloyAgentPushFailing` | [windows-host-onboarding.md](./windows-host-onboarding.md#7-告警處理) | Medium / Medium / High / Medium / Medium (all shadow) |
| `PoolHostOffline` / `PoolHostStatusMissing` / `PoolStatusUnreadable` / `PoolStatusExporterDown` | [runner-pool-offline.md](./runner-pool-offline.md) | High / High / Medium / Medium |
| `PoolHostUnreadable` / `PoolHostHeld` / `PoolHostPausedLong` / `PoolGuardMemoryLow` / `PoolQueueStuck` / `PoolCacheTokenHits` / `PoolHostBriefOffline` | [runner-pool-offline.md](./runner-pool-offline.md) | Medium / Medium / Low / Medium / Medium / Medium / Medium (shadow) |
| `TradingDuplicateProcess` / `TradingUnexpectedProcess` / `TradingProcessDown` | [Trading process identity](trading-process-down.md) | High (shadow) |
| `TradingCriticalSafetyState` / `TradingRiskStopped` / `TradingRunBindingInvalid` / `TradingSidecarUnavailable` | [Trading safety and binding](trading-critical-safety-state.md) | High (shadow) |
| `TradingRuntimeContractMissing` | [Runtime contract missing](trading-critical-safety-state.md#runtime-contract-missing) | High (shadow) |
| `TradingExecutionIncident` (Loki) | [Execution incident](trading-critical-safety-state.md#execution-confirmation-incident) | High (shadow) |
| `TradingCriticalLogEvent` / `TradingCriticalWarnEvent` (Loki) | [Critical log events](trading-critical-safety-state.md) | High (shadow) |
| `TradingTelemetryMissing` | [Trading telemetry](trading-telemetry-missing.md) | High (shadow) |
| `TradingSourceClockAhead` | [Source clock ahead](trading-telemetry-missing.md#source-clock-ahead) | High (shadow) |
| `TradingPnlHistoryUnavailable` | [PnL history unavailable](trading-telemetry-missing.md#pnl-history-unavailable) | Medium (shadow) |

Update this table when adding or changing a rule’s runbook annotation. Other firing rules can be looked up in the [Prometheus](../prometheus/rules/) or [Loki](../loki/rules/fake/) rule files.

## Procedures

- [`trading-alert-promotion.md`](./trading-alert-promotion.md) — Trading silence rule, real canary, promotion checklist, and dormant SMTP fill-in steps (email skipped per D14).
- [`windows-host-onboarding.md`](./windows-host-onboarding.md) — Windows host: pinned Alloy, token placement, Check, elevated Install, central verification, rollback, uninstall, adding a runner.
- [`alertmanager-upgrade.md`](./alertmanager-upgrade.md) — Manual Alertmanager image upgrade (v0.27.0 → v0.34.2): pre-pull, `up -d`, `--manual-applied`, post-checks and rollback.
- [`grafana-upgrade.md`](./grafana-upgrade.md) — Manual Grafana major upgrade (11.2.0 → 12.4.15): pre-checks, `grafana_data` backup, offline migration rehearsal, `up -d`, post-checks and backup-restore rollback.
- [`skyeye-watchdog.md`](./skyeye-watchdog.md) — External dead man's switch: hosted check, `deadman_url` secret, deploy, the one-time Alertmanager stop test and planned-downtime pauses.

## Template

[`_template.md`](./_template.md) — copy as a starting point.
