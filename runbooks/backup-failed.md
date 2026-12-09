# `PrometheusBackupStale` / `PrometheusBackupStaleCritical` / `PrometheusBackupSignalMissing` / `PrometheusBackupSnapshotsAccumulating`

All four carry `notification_mode: shadow`: they show in Prometheus and in the Overview `現用告警(High/Medium)` panel, and they do not reach Telegram.

Check the installed backup version on the affected host. The [current script](../scripts/backup-prometheus.sh) writes a local metrics file and pushes the same metrics to Prometheus with `job="skyeye-backup"`. A missing report can indicate a failed push or an older script. Compare the cron log, the local report and the S3 generation.

## Symptoms

All four [backup rules](../prometheus/rules/backup.yml) require their condition to hold for 10 minutes.

```promql
# PrometheusBackupStale (Medium, 30h) and PrometheusBackupStaleCritical (High, 54h)
time() - (
  last_over_time(skyeye_backup_last_success_timestamp_seconds{job="skyeye-backup"}[31d])
  or on (job, instance)
  0 * last_over_time(skyeye_backup_last_attempt_timestamp_seconds{job="skyeye-backup"}[31d])
) > 30 * 3600

# PrometheusBackupSignalMissing (Medium)
absent_over_time(skyeye_backup_last_attempt_timestamp_seconds{job="skyeye-backup"}[30h])

# PrometheusBackupSnapshotsAccumulating (Medium)
last_over_time(skyeye_backup_snapshot_pinned_bytes{job="skyeye-backup"}[30h]) > 3 * 1024 * 1024 * 1024
or
last_over_time(skyeye_backup_pending_generations{job="skyeye-backup"}[30h]) > 2
```

| Annotation | Meaning |
|---|---|
| No completed Prometheus backup generation for over 30h | One nightly run (19:00 UTC, 03:00 Taipei) was missed |
| No completed Prometheus backup generation for over 54h | Two runs missed |
| Prometheus backup has reported nothing for 30h | Cron gone, script died before reporting, or reporting is broken. The backup itself may be fine |
| Local Prometheus snapshots exceed the retention bound | Failed runs left snapshots on the host disk |

S3 lifecycle expires snapshots after 30 days. During a prolonged failure, count from the newest usable backup to determine how long recovery remains possible. [Lifecycle policy](../infra/iam/snapshots-lifecycle.json)

## Diagnose on the monitoring host

```bash
cd /home/ubuntu/SkyEye
sudo tail -n 50 /var/log/prometheus-backup.log
cat /etc/cron.d/skyeye-prometheus-backup
sudo journalctl -u cron --since='2 days ago' | grep backup-prometheus | tail -5
sudo cat /var/lib/skyeye-backup/metrics/skyeye_backup.prom
sudo scripts/restore-prometheus.sh list
curl -fsS http://127.0.0.1:9090/-/ready
df -h /
```

The current cron entry is `0 19 * * *` on the UTC host. `list` checks manifests and the corresponding S3 objects. A directory or a successful upload step alone does not establish that a generation is complete.

| Backup exit | Inspect |
|---|---|
| 2 / 3 | Snapshot request / local block inventory. Check Prometheus readiness, the admin API and disk space. |
| 4 / 5 / 6 | S3 transfer / object listing mismatch / manifest publication or confirmation. Check the failing step, IAM access and connectivity. |
| 7 / 8 | Total time budget expired / host prerequisite failed. Read the error in the cron log. |
| 75 | Another run holds the backup lock. Let that run finish and inspect its result. |
| 0 with missing metrics | Inspect the log for a failed metrics push and compare the local report with `skyeye_backup_last_attempt_timestamp_seconds` in Prometheus. |

## Retry and verify

After addressing the cause, run the installed script once. Each invocation creates a distinct snapshot ID within its UTC date. The script holds a lock and retries transient publication failures within its time budget.

```bash
cd /home/ubuntu/SkyEye
sudo scripts/backup-prometheus.sh
sudo scripts/restore-prometheus.sh list
```

Match the `backup OK` generation to the list, then follow [fetch and verify](../docs/operations.md#restore-prometheus-tsdb-from-s3-snapshot) to establish restorability without switching live data. Confirm that the reported success time advances, the age falls below 30 hours and the relevant alert clears.

For an installation still running the legacy date-prefix writer, same-day retries can mix objects and there is no completion marker. Use the [legacy restore instructions](../docs/operations.md#legacy-recovery-on-a-checkout-without-the-helper) for a checkout without the helper.

## Local snapshot pressure

The script tracks pending generations under `/var/lib/skyeye-backup/pending/`. Successful publication cleans up recorded snapshots covered by that generation. After failures, retention limits the recorded leftovers. Older or unrecorded directories may remain and contribute to the reported count and bytes.

Compare `skyeye_backup_pending_generations` and `skyeye_backup_snapshot_pinned_bytes` with the [disk checks](disk-full.md). Inspect a leftover against the successfully verified generation and confirm with the operator before removing any particular snapshot. Record the affected IDs, UTC interval and failure step.
