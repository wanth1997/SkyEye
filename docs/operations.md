# SkyEye operations playbook

Day-2 reference: what to do when, by whom, and how often. If you're reading this for the first time, read top-to-bottom; for incidents, jump to the matching section.

## Daily rhythm (2 minutes)

Morning check (9:00-10:00 Taipei):

1. **Telegram group** — expect one silent `DailyHeartbeat` message per 24 h. If absent for 2+ days, the alert pipeline has a problem somewhere (Prom ↔ AM ↔ Telegram). Investigate even if Grafana looks fine. A dead monitoring-prod no longer depends on noticing this: once the external heartbeat check is set up it emails (later also Telegrams) Wan within about 16 minutes, see [`skyeye-watchdog.md`](../runbooks/skyeye-watchdog.md).
2. **Grafana Overview** (https://grafana.wanbrain.com) — 30-second glance:
   - `現用告警(High/Medium)` counts firing High and Medium alert instances, including shadow. Several instances can share an alert name. Inspect the alert labels before expecting a notification.
   - Check `離線產品數` and the product table. Compare `被監測產品數` with the expected inventory. A target whose series vanished can disappear from the offline count.
   - `24h Telegram 通知` counts notification attempts. A failed attempt also increments it. Confirm the expected silent `DailyHeartbeat` arrived in the chat, even when the counter is positive.
3. **Scroll Telegram group** — anything overnight you may have slept through.

If all three are fine, you're done. Total: under 2 minutes.

## Weekly (15 minutes, Monday)

1. **Dashboard hygiene** — compare unexpected UI changes with the provisioned JSON. Follow the [dashboard editing procedure](grafana-conventions.md#workflow--modifying-a-provisioned-dashboard) to keep an intended change.
2. **Review the week's alert volume** — look for alerts that entered firing more than 3 times. In the retained Prometheus range for `ALERTS{alertstate="firing"}`, follow each full label set at the rule evaluation interval. Count each transition into firing, then sum those counts by `alertname`. Check the evaluation just before the week to distinguish a continuing instance from a new one. Treat collection gaps as unknown. Alertmanager notification records can corroborate recurrences, but grouping and repeats change the number of messages.
3. **Silences** — check `http://127.0.0.1:9093/#/silences`; delete any that outlived their purpose.
4. **Loki retention** — read `Total Size` from `aws s3 ls s3://skyeye-loki-chunks/ --recursive --summarize | tail -2`. This enumerates objects under every prefix and can take time. Check that the listing finished with a size total before comparing it with the ~5 GB estimate.

## Monthly (30 minutes)

1. **Alert rule review** — compare the deployed [Prometheus rule names](../prometheus/rules/) with `group by (alertname) (max_over_time(ALERTS{alertstate="firing"}[30d]))`. The difference lists rules with no observed firing sample in the retained part of those 30 days. Check [Loki rules](../loki/rules/fake/) against their own ruler or retained alert history. Allow for missing history and newly added rules when reviewing coverage.
2. **Disk forecast** — in Grafana Hosts dashboard, look at 30-day disk growth trend per host.
3. **Image pins** — verify versions in `docker-compose.yml` are current-ish. Bump quarterly, not monthly.
4. **Backup verification** — list completed generations, then fetch and verify the newest one. Prometheus can keep serving while the data is staged and read. Use the [restore procedure](#restore-prometheus-tsdb-from-s3-snapshot) and record the generation ID, result and elapsed time. Once recorded, confirm no restore, switch or rollback is in progress or pending for that ID and no recovery data needs retaining there. Remove only the drill’s staging directory `/var/lib/skyeye-restore/<id>`. Leave other IDs and the live or parked data directories in place.

## Quarterly (1-2 hours)

1. **Secret rotation** (see "Rotating secrets" below):
   - Telegram bot token
   - CF Access Service Token
   - Grafana admin password (unless strictly via SSO)
2. **Image bumps** — update pinned versions in `docker-compose.yml`, rebuild, verify.
3. **Alert tuning** — based on monthly review, refine `for:` clauses and thresholds. Kill dead rules.
4. **Dashboard audit** — remove dashboards no one opens (check `Usage` in Grafana).
5. **OS patching** — monitoring-prod Ubuntu 24.04 upgrades; PPClub Ubuntu 20.04 (EOL, **plan upgrade this quarter**).

## Yearly

1. **SSL cert on ppclub.tw** — ACME auto-renew via Caddy; the warning covers a positive remaining lifetime below 14 days. If alert ever fires, the renew path is broken.
2. **Service Token refresh** — create a new CF Access Service Token, update its assigned hosts (or M1 for `skyeye-intake-read`) and verify fresh samples, logs or `am-read.wanbrain.com` reads before revoking the previous token.
3. Review the [project brief](project-brief.md) against current traffic, retention and budget. Historical sizing assumptions are in the [original design](archive/monitoring-plan-v2.md).
4. **Runner pool GitHub PAT** — rotate `pool-status/secrets/github_token` two weeks before its 1-year expiry (see [Runner pool GitHub PAT](#runner-pool-github-pat-pool-statussecretsgithub_token) below).

---

## Deploy a reviewed central commit

On the central checkout, set `TARGET` to the reviewed merge SHA. For changes to Prometheus, Alertmanager, Loki rules and provisioned dashboards, run:

```bash
scripts/central-deploy --status
scripts/central-deploy --dry-run --expect "$TARGET" &&
  scripts/central-deploy --expect "$TARGET"
```

The deploy checks the fetched tip, validates before fast-forwarding and verifies the affected services before recording the SHA. A second deploy (including a dry run) stops before fetching while the checkout is locked. If it reports paths requiring manual recreation, follow the service procedure before using `--manual-applied`. For `cloudflared` ingress changes (such as `am-read.wanbrain.com`) use [the cloudflared ingress procedure](#deploy-a-cloudflared-ingress-change). For new services use [the container procedure](#deploy-a-commit-that-adds-a-container). For major upgrades use the [Grafana](../runbooks/grafana-upgrade.md) or [Alertmanager](../runbooks/alertmanager-upgrade.md) runbook. Deploy Alloy separately on each applicable host.

### Manual deployment of a reviewed SHA

Use the same full `TARGET` SHA supplied by the reviewer for the entire operation, including a reviewed revert. Before moving the checkout or touching a service, fetch the remote and use `scripts/central-deploy --status` to identify the last successful apply and the checkout’s `HEAD`. Set `APPLIED` to the full SHA from the checkout’s `skyeye-central-deploy.applied` Git record. Confirm the checkout is clean and `git rev-parse origin/master` equals `TARGET`. Stop if the tip differs, either base cannot be verified, or the target is not a fast-forward from both bases. With no applied record, establish the deployed baseline with the operator before using a manual attestation. The [Grafana upgrade preflight](../runbooks/grafana-upgrade.md) shows how to read and verify the applied SHA.

Review both `git diff "$APPLIED" "$TARGET"` and `git diff HEAD "$TARGET"`, even when HEAD already equals the target. Inspect the actual Compose service changes and the consumers of every changed mount, as well as the paths reported by `scripts/central-deploy --dry-run --expect "$TARGET"`. Proceed only when every manual change has a reviewed service procedure and acceptance check. Keep the checkout at its original HEAD during preflight. At the checkout step in the relevant procedure, fast-forward to that same `TARGET` with `git merge --ff-only "$TARGET"`. Each affected service must pass its recreation and acceptance checks before recording the whole range with `scripts/central-deploy --dry-run --manual-applied "$TARGET"` followed by `scripts/central-deploy --manual-applied "$TARGET"`. Save the acceptance results with the SHA. [Deployment script](../scripts/central-deploy)

### What `scripts/central-deploy` proves

When a deploy or dry run reaches validation, it runs the pinned Prometheus `promtool` against the target configuration and rule tests, validates dashboard files and loads the target Loki rules. It runs `amtool check-config` only when an Alertmanager reload is required, including a change to its configuration or templates, or a first run without an applied record. An already-applied target can exit before validation.

- **Dashboards:** every `*.json` must be one JSON object with a `title` and a `uid`, with no uid repeated anywhere and no title repeated in a folder. Grafana silently drops a repeated title, and a repeated uid stops it writing any dashboard. A `title` or `uid` with spaces around it, or a string `refresh` under `5s` or that Grafana cannot parse, is refused too: Grafana rewrites those, so the served copy would never match the file. Write `refresh` as a whole number and one unit (`30s`, `5m`, `1h`), or `""` for none.
- **Loki rules:** the ruler from the pinned `grafana/loki` image loads them in a throwaway container with no network (under a second, about 85 MB). This catches YAML errors, unknown fields, empty files, LogQL syntax errors and duplicate groups. Rule files must sit directly in `loki/rules/fake/`.

The rule check does not catch a valid rule that means the wrong thing: a label typo that never matches, a log query used as an alert (it loads and only fails when evaluated), query limits, or Alertmanager routing and shadow/canary policy. Dashboards are not checked past the fields above; panels, queries and datasources are not.

After a Prometheus reload it reads `prometheus_config_last_reload_successful` and the success timestamp from Prometheus's own `/metrics`: the value must be 1 and the timestamp no older than this run's reload. It does not query them, because the scraped sample can be a whole scrape interval old and still show the failure from before a reload that just succeeded. `--status` reads the same live values.

After the checkout moves, a changed rule or dashboard must be seen loaded before the commit is recorded in `.git/skyeye-central-deploy.applied`:

- **Loki:** the rules the ruler reports at `/prometheus/api/v1/rules` must equal the rules from the throwaway ruler in everything except evaluation state, a group's `limit` included. `loki_ruler_config_last_reload_successful` stays 1 when a file is rejected, so it proves nothing. Loki 3.1.1 accepts `keep_firing_for` but drops it on load, so that field has no effect and is not confirmed.
- **Grafana:** each changed dashboard must be served with the content of its file, from that file. Every uid any dashboard file had at the last apply, at HEAD or in any commit between the last apply and the target must be gone unless the target has it; a failed run can publish a version the next commit deletes again. With no record the whole history counts. The message names each uid still served, with the commit and path it was last in: check in Grafana whether it is still there, then delete a leftover there or bring its file back in Git. Only changed files are compared, because a UI edit to an unchanged dashboard stays in the database and is not a failure. A file counts as changed if a commit on the branch's first-parent line since the last apply touched it, even when its content is back where it was: a failed run may have left Grafana serving the version in between under the same uid. A merge counts only for what it changed against its first parent (the branch's previous tip), so merging a branch forked before the last apply does not count a dashboard change the last apply already held. If an earlier run failed and someone then edits a listed dashboard in the UI, export the edit to Git or undo it.
- **No applied record:** nothing tells a UI edit from a load that never happened, so every rule and every dashboard is compared. A dashboard edited in the UI then blocks the record, and there is no flag to skip it. The message names the uid: export the edit to Git and deploy that, or undo it in Grafana (dashboard settings → Versions), then rerun. This happens once, on the first run that has no record.

If that does not happen within `SKYEYE_ACCEPT_TIMEOUT` seconds (default 150), the run exits 1 with `is published but not loaded`. The checkout stays at the target, nothing is recorded and nothing rolls back, because Prometheus and Alertmanager already run that commit. Inspect the reported group or dashboard to see which version is still served. Fix the cause and rerun; the message also prints how to go back.

### One-time setup for `scripts/central-deploy`

A dashboard change needs a Grafana token to read dashboards back, and so does the first run on a checkout with no applied record. Without it the deploy stops before the checkout moves. Create it once:

1. In Grafana, go to Administration → Users and access → Service accounts → Add service account. Name it `central-deploy` and give it the **Viewer** role, which is enough; do not raise it. Then Add service account token and copy the value.
2. On monitoring-prod, store it outside the checkout, mode 0600. Paste the token and press Enter; it is not echoed and stays out of the shell history:

   ```bash
   install -d -m 700 /home/ubuntu/.config/skyeye
   (umask 077 && IFS= read -rs token && printf '%s\n' "$token" >/home/ubuntu/.config/skyeye/grafana-viewer-token)
   ```

3. Confirm it works. This should print one dashboard:

   ```bash
   printf 'header = "Authorization: Bearer %s"\n' "$(cat /home/ubuntu/.config/skyeye/grafana-viewer-token)" |
     curl --config - -fsS 'http://127.0.0.1:3000/api/search?type=dash-db&limit=1'
   ```

`SKYEYE_GRAFANA_TOKEN_FILE` overrides the path. Never commit the token or pass it on a command line. When a token expires, a dry run with a dashboard change fails with a 401; replace the file the same way.

### Changing the Loki image tag

The rule check runs the tag pinned in the target commit and never pulls it (`--pull=never`), for the isolated Loki container. The Prometheus validation and any required Alertmanager validation use Docker’s normal image pull policy and may fetch missing images. For offline validation, cache each required pinned image on the host. A commit that changes the tag fails closed until the image is on the host, so run `docker pull grafana/loki:<tag>` first. The check needs `/bin/sh`, `wget` and `-target=ruler` in the image; if a new image lacks them, the dry run fails and the check must be updated with the tag.

## Emergency playbook

### A Telegram 🚨 High fires

1. Follow the runbook link if present. Otherwise look up the alert name in the [runbook index](../runbooks/README.md) or the originating rule.
2. If unrecoverable within 15 min, acknowledge in Telegram (reply to the bot message with context so team sees it), silence the alert for 1 h while you work. Never silence `TradingCriticalSafetyState` alone: see [the Trading silence rule](../runbooks/trading-alert-promotion.md#silence-規則).
3. After resolution, note cause in `runbooks/` or an incident doc. If a new class of problem, add a new rule.

### SkyEye itself stops paging (no alerts, no heartbeat)

Symptom: the external heartbeat service reports `skyeye-monitoring-prod` down (no `SkyEyeWatchdog` ping for 15 minutes), or the expected silent `DailyHeartbeat` has been missing from Telegram for 2+ mornings. Investigate even if `24h Telegram 通知` is positive. Compare attempts with `increase(alertmanager_notifications_failed_total{integration="telegram"}[24h])` and check Alertmanager logs for failed sends.

Once commissioned, the external check is the primary signal: `SkyEyeWatchdog` is tied to the TSDB head and pings through Alertmanager, so a dead EC2, Docker, Prometheus or Alertmanager, a full disk that stops TSDB writes, or a lost outbound network all stop the pings. Follow [`runbooks/skyeye-watchdog.md`](../runbooks/skyeye-watchdog.md#外部服務告警時). It does not see an inbound tunnel outage; that is `AllRemoteAgentsSilent` ([runbook](../runbooks/all-remote-agents-silent.md)). Before planned downtime longer than 10 minutes, pause the external check.

1. **External check** — open the heartbeat service and look at the last ping time. No ping but the host is reachable: check the `deadman-external` errors in the Alertmanager log.
2. **SSH monitoring-prod**:
   ```bash
   sudo docker compose -f /home/ubuntu/SkyEye/docker-compose.yml ps
   # Compare ps --all with the services declared by the checkout on this host.
   sudo docker compose -f /home/ubuntu/SkyEye/docker-compose.yml config --services
   sudo docker compose -f /home/ubuntu/SkyEye/docker-compose.yml ps --all
   sudo docker compose -f /home/ubuntu/SkyEye/docker-compose.yml logs --tail=50 alertmanager prometheus grafana loki cloudflared
   ```
3. **Tunnel down?** — `sudo docker compose restart cloudflared`. Usually recovers within 30 s.
4. **Config broken?** — `sudo docker compose config --quiet` to validate. Revert last commit if needed.
5. **Disk full on monitoring-prod?** — run runbook `disk-full.md` against the monitoring host itself.

### Restore Prometheus TSDB from S3 snapshot

Use the [restore helper](../scripts/restore-prometheus.sh) from the deployed checkout. The current [backup script](../scripts/backup-prometheus.sh) uploads to `generations/<UTC-date>/<snapshot-id>/` and publishes `MANIFEST.json` last. Start with a completed generation returned by `list`.

```bash
cd /home/ubuntu/SkyEye
sudo scripts/restore-prometheus.sh list
# Set ID to the snapshot ID from the selected generation.
sudo scripts/restore-prometheus.sh fetch "$ID" &&
  sudo scripts/restore-prometheus.sh verify "$ID"
```

Allow free space of twice the generation size plus 1 GiB. Keep the potentially long full read in `tmux`. On return code 0, record the result.

**Before switching**, confirm the required data window. Neither generation nor legacy snapshots include the WAL. Samples received after the snapshot and before the switch remain only in the old live data, parked as `_data.pre-restore-*` on a normal switch. Startup retention can also remove old restored blocks. Confirm the gap is acceptable before taking the parked data out of service.

For a restore approved by the operator, run `sudo scripts/restore-prometheus.sh switch "$ID" --yes`. The helper re-hashes staging, preserves the current data and rolls back on a failed health check. Use `--fresh` only on a rebuilt host with a missing or empty data directory. After a completed switch, `rollback` returns the parked data to service (an empty data directory on a fresh restore). Samples written after the switch stay with the restored copy in `/var/lib/skyeye-restore/<id>/data.failed-<UTC-stamp>` and are no longer served. Before `finalize --yes`, confirm the restored time window with the operator and retain any still-needed samples unique to the parked copy. Finalization deletes that copy after at least 24 hours. See `scripts/restore-prometheus.sh --help` for locking, gap handling and exit codes.

For an older date-only S3 prefix use `--legacy-prefix YYYY-MM-DD` in place of the ID for fetch, verify and switch. These prefixes lack a manifest. The [local restore drill](../tests/backup/README.md) used a real TSDB and a simulated S3 service. Production evidence is a successful verification of the selected generation.

**Time estimate.** These are estimates for a 1.9 GB generation, and none has been measured on monitoring-prod. The drill's 2 seconds of downtime was on 200 KB of data and does not scale.

| Stage | Estimate | Basis |
|---|---|---|
| Fetch | Tens of seconds | Uploads took 8-13 seconds in the 2026-11-04 audit; download speed not measured |
| sha256 and file checks | Tens of seconds | Not measured |
| `promtool` full read | 1-4 hours | Earlier estimate, not measured on the host |
| Switch downtime | About 1-2 minutes | Stop limit of 60 seconds, plus startup load |

Allow for the full read before switching. `switch` hashes the staged data again before it stops Prometheus; that takes tens of seconds and is not downtime.

#### Legacy recovery on a checkout without the helper

The numbered procedure below applies only to the old date-prefix layout when the host lacks `scripts/restore-prometheus.sh`. On a current checkout use the helper above for both layouts. The November 2026 space and timing observations below are historical.

Live data stays intact until new data is ready:

- Steps 1-3 run while Prometheus keeps serving. They write only to a staging directory, and a failure there costs nothing.
- Step 4 is the only step that touches live data. It renames `_data` aside after step 3 has passed. Nothing is deleted or overwritten, and step 6 renames it back.
- Each step runs as one script that stops at its first failing command. If a step prints `STOP` or does not end in `OK`, do not run the next one.

Before you start:

- Step 4 needs Wan's explicit approval and stops Prometheus, so no alerts are evaluated until it is back. The downtime has not been measured; the estimate above is 1-2 minutes.
- A snapshot has no WAL. Anything after the backup is missing from the restored data and stays only in the renamed-aside copy.
- Blocks past the 30-day retention are deleted when Prometheus starts on the restored data.
- Backups from before 2026-11-02 bring back the purged `tnauqquant-prod-1` series.
- Prefix dates are UTC: the 03:00 Taipei run on 11-02 is under `2026-11-01/`.
- Avoid 19:00 UTC, when the nightly backup runs.

**1. Pick a prefix and check space.** Start `tmux` first, because step 3 takes hours and must survive an SSH drop. Paste the first block in the shell you will use for every step. If the session drops, paste it again; the steps fail harmlessly without it.

```bash
SNAP=2026-11-01    # newest prefix unless you have a reason; list them below
aws s3 ls --region ap-northeast-1 s3://skyeye-prometheus-snapshots/ | tail -5

restore_step() {
  sudo bash -euo pipefail -c "
    SNAP='$SNAP'
    BUCKET=s3://skyeye-prometheus-snapshots
    REGION=ap-northeast-1
    VOLUME=/var/lib/docker/volumes/skyeye_prometheus_data
    STAGE=/var/lib/skyeye-restore/\$SNAP
    stop() { echo \"STOP: \$*\" >&2; exit 1; }
    [[ \$SNAP =~ ^[0-9]{4}-[0-9]{2}-[0-9]{2}\$ ]] || stop 'SNAP must be YYYY-MM-DD'
    cd /home/ubuntu/SkyEye
    $(cat)"
}
```

```bash
restore_step <<'EOF'
[ ! -e "$STAGE" ] || stop "$STAGE already exists; inspect it, then remove it or continue from step 2"
LISTING=$(aws s3 ls --region "$REGION" --recursive --summarize "$BUCKET/$SNAP/")
OBJECTS=$(awk '/Total Objects:/ {print $3}' <<<"$LISTING")
BYTES=$(awk '/Total Size:/ {print $3}' <<<"$LISTING")
[ "$OBJECTS" -gt 0 ] || stop "$BUCKET/$SNAP/ is empty"
mkdir -p "$STAGE/data"
# Step 4 must be a rename. Across filesystems mv turns into a slow copy.
[ "$(stat -c %d "$STAGE")" = "$(stat -c %d "$VOLUME")" ] || stop "staging is not on the volume's filesystem"
NEED=$((BYTES * 2 + 1024 * 1024 * 1024))
AVAIL=$(df -B1 --output=avail "$STAGE" | tail -1 | tr -d ' ')
[ "$AVAIL" -ge "$NEED" ] || stop "need $NEED bytes free, have $AVAIL"
echo "OK: $OBJECTS objects, $BYTES bytes, $AVAIL bytes free"
EOF
```

**2. Download to staging.** Safe to re-run; `sync` picks up where it stopped.

```bash
restore_step <<'EOF'
[ -d "$STAGE/data" ] || stop "run step 1 first"
aws s3 sync --region "$REGION" --only-show-errors "$BUCKET/$SNAP/" "$STAGE/data/"
echo "OK: downloaded to $STAGE/data"
EOF
```

**3. Verify staging.** `promtool` silently skips a block with no `meta.json`, and Prometheus only logs a line for it, so each block is checked file by file first. A block missing `index` or `chunks` would stop Prometheus from starting.

File checks cannot see a final chunk segment that never reached S3: the listing and the numbering still agree. So this step reads every sample of every block with `promtool tsdb dump`. That command exits 0 with no error when it hits a missing chunk and simply stops early, so the check is the sample count against `meta.json`, not the exit code.

The read is slow. Plan for 1 to 4 hours on a 1.9 GB backup. That is an estimate: synthetic data read at about 40 minutes per billion samples on one fast core, and a backup that size likely holds 1-3 billion samples. The step prints the real total first. It uses one CPU and about 30 MB of memory, and no extra disk, because the blocks are hardlinked and the output goes straight to a counter.

```bash
restore_step <<'EOF'
rm -f "$STAGE/VERIFIED"
cd "$STAGE/data"

# Staging must match what S3 holds now.
LISTING=$(aws s3 ls --region "$REGION" --recursive --summarize "$BUCKET/$SNAP/")
OBJECTS=$(awk '/Total Objects:/ {print $3}' <<<"$LISTING")
BYTES=$(awk '/Total Size:/ {print $3}' <<<"$LISTING")
[ "$(find . -type f | wc -l)" -eq "$OBJECTS" ] || stop "file count differs from S3 ($OBJECTS)"
[ "$(find . -type f -printf '%s\n' | awk '{s += $1} END {printf "%d", s}')" -eq "$BYTES" ] || stop "size differs from S3 ($BYTES)"

# Every top-level entry must be a whole block.
BLOCKS=0
for entry in *; do
  [[ -d $entry && $entry =~ ^[0-9A-HJKMNP-TV-Z]{26}$ ]] || stop "unexpected entry: $entry"
  [ -s "$entry/meta.json" ] || stop "$entry: no meta.json"
  jq -e --arg ulid "$entry" '.ulid == $ulid' "$entry/meta.json" >/dev/null || stop "$entry: bad meta.json"
  [ -s "$entry/index" ] || stop "$entry: no index"
  [ -d "$entry/chunks" ] || stop "$entry: no chunks"
  SEGMENTS=$(find "$entry/chunks" -type f | wc -l)
  [ "$SEGMENTS" -gt 0 ] || stop "$entry: no chunks"
  LAST=$(find "$entry/chunks" -type f -printf '%f\n' | sort | tail -1)
  [ "$((10#$LAST))" -eq "$SEGMENTS" ] || stop "$entry: chunk segments missing, last is $LAST of $SEGMENTS"
  BLOCKS=$((BLOCKS + 1))
done
[ "$BLOCKS" -gt 0 ] || stop "no blocks"

# promtool writes a sandbox directory into the data dir, so this mount cannot be :ro.
chown -R 65534:65534 "$STAGE/data"
IMAGE=$(grep -oE 'prom/prometheus:[^[:space:]]+' /home/ubuntu/SkyEye/docker-compose.yml | head -1)
LISTED=$(docker run --rm --network none --entrypoint /bin/promtool -v "$STAGE/data:/data" "$IMAGE" tsdb list -r /data)
echo "$LISTED"
[ "$(tail -n +2 <<<"$LISTED" | wc -l)" -eq "$BLOCKS" ] || stop "promtool lists a different block count than $BLOCKS"

# A block that never reached S3 leaves no trace except a hole in the timeline.
jq -rs 'sort_by(.minTime) | reduce .[] as $b ({end: null, out: [], newest: 0};
    (if .end != null and $b.minTime - .end > 3600000
     then .out += ["GAP \(.end / 1000 | floor | todate) -> \($b.minTime / 1000 | floor | todate)"] else . end)
    | .end = ([.end, $b.maxTime] | max) | .newest = .end)
  | .out + ["NEWEST \(.newest / 1000 | floor | todate)"] | .[]' ./*/meta.json | tee "$STAGE/timeline"

# Read every sample, one block at a time, through a hardlinked view: dump needs
# a wal/ directory, and without tombstones it must return exactly numSamples.
echo "Reading $(jq -s 'map(.stats.numSamples) | add' ./*/meta.json) samples in $BLOCKS blocks"
for entry in *; do
  rm -rf "$STAGE/check"
  mkdir -p "$STAGE/check/wal"
  cp -al "$entry" "$STAGE/check/"
  rm -f "$STAGE/check/$entry/tombstones"
  EXPECTED=$(jq -r '.stats.numSamples' "$entry/meta.json")
  ACTUAL=$(docker run --rm --network none --cpus=1 --entrypoint /bin/sh -v "$STAGE/check:/check:ro" "$IMAGE" \
    -c 'promtool tsdb dump --sandbox-dir-root=/tmp /check | wc -l')
  [ "$ACTUAL" -eq "$EXPECTED" ] || stop "$entry: read $ACTUAL of $EXPECTED samples, chunk data is missing"
  echo "$entry: $ACTUAL samples"
done
rm -rf "$STAGE/check"

if grep -q '^GAP' "$STAGE/timeline"; then
  stop "timeline has gaps; a gap can be a real outage or a missing block. Compare with an older prefix"
fi
touch "$STAGE/VERIFIED"
echo "OK: $BLOCKS blocks verified. NEWEST should be close to ${SNAP}T19:00Z"
EOF
```

If a check fails, this prefix is not usable: repeat from step 1 with an older one. Only if you can account for a reported gap as a real Prometheus outage, record why and run `sudo touch /var/lib/skyeye-restore/$SNAP/VERIFIED`. Overlapping blocks are expected after a same-day rerun and are not reported here.

**4. Switch (needs approval).** Prometheus is down from here until step 5 passes.

```bash
restore_step <<'EOF'
[ -f "$STAGE/VERIFIED" ] || stop "step 3 has not passed"
[ -d "$STAGE/data" ] || stop "$STAGE/data is gone; already switched?"
[ -d "$VOLUME/_data" ] || stop "no live data directory at $VOLUME/_data"
# The bracket stops pgrep from matching this script's own command line.
! pgrep -f '[b]ackup-prometheus.sh' >/dev/null || stop "backup is running; wait for it"
PARKED=$VOLUME/_data.pre-restore-$(date -u +%Y%m%dT%H%M%SZ)
docker compose stop prometheus
[ -z "$(docker compose ps -q --status running prometheus)" ] || stop "prometheus is still running"
echo "$PARKED" > "$STAGE/PARKED"
mv "$VOLUME/_data" "$PARKED"
mv "$STAGE/data" "$VOLUME/_data"
chown --reference="$PARKED" "$VOLUME/_data"
chmod --reference="$PARKED" "$VOLUME/_data"
docker compose up -d prometheus
echo "OK: live data is at $PARKED; continue with step 5"
EOF
```

**5. Check the restored Prometheus.** If this fails, go straight to step 6.

```bash
restore_step <<'EOF'
for _ in $(seq 1 60); do
  curl -fsS http://127.0.0.1:9090/-/ready >/dev/null 2>&1 && break
  sleep 5
done
curl -fsS http://127.0.0.1:9090/-/ready >/dev/null || stop "not ready after 5 minutes; check logs and roll back"
# Read /metrics, not a query: a query has no sample until the first self-scrape,
# about 15 seconds after ready. Give it 2 minutes before calling this a failure.
LOADED=0
for _ in $(seq 1 24); do
  LOADED=$(curl -fsS http://127.0.0.1:9090/metrics | awk '$1 == "prometheus_tsdb_blocks_loaded" {print $2}' || true)
  [ "${LOADED:-0}" -gt 0 ] && break
  sleep 5
done
[ "${LOADED:-0}" -gt 0 ] || stop "no blocks loaded after 2 minutes; check logs and roll back"
SERIES=$(curl -fsS http://127.0.0.1:9090/api/v1/query --data-urlencode 'query=count(up)' \
  --data-urlencode "time=${SNAP}T18:00:00Z" | jq -r '.data.result[0].value[1] // 0')
[ "$SERIES" -gt 0 ] || stop "no data at ${SNAP}T18:00Z"
echo "OK: $LOADED blocks loaded, $SERIES up series at ${SNAP}T18:00Z"
EOF
```

`LOADED` can be below the block count from step 3 once blocks past retention are dropped. Then check Grafana Overview and one product dashboard over the restored range.

**6. Roll back.** Use this if step 4 or 5 fails, or if the restored data is wrong. It restores the renamed-aside data, and anything Prometheus received since step 4 stays only in the `_data.failed-restore-*` copy.

```bash
restore_step <<'EOF'
PARKED=$(cat "$STAGE/PARKED")
[ -d "$PARKED" ] || stop "$PARKED not found; nothing to roll back to"
docker compose stop prometheus
[ -z "$(docker compose ps -q --status running prometheus)" ] || stop "prometheus is still running"
if [ -e "$VOLUME/_data" ]; then
  mv "$VOLUME/_data" "$VOLUME/_data.failed-restore-$(date -u +%Y%m%dT%H%M%SZ)"
fi
mv "$PARKED" "$VOLUME/_data"
docker compose up -d prometheus
echo "OK: previous data is live again; wait for /-/ready and check Grafana"
EOF
```

**7. Clean up, later.** Keep `_data.pre-restore-*` for at least 24 hours, and until Wan agrees the restore is good: it is the only way back, and it holds both the data since the backup and `snapshots/`. Deleting it is the one irreversible step, so list what is there and remove each path by hand:

```bash
sudo ls -d /var/lib/docker/volumes/skyeye_prometheus_data/_data.* /var/lib/skyeye-restore/*
```

On a rebuilt host the same steps apply: `docker compose up -d` has already started Prometheus, so `_data` holds what it wrote since then, and step 4 renames that aside.

### Full stack rebuild (if this machine dies)

1. Provision new EC2 (arm64, Ubuntu 24.04, 30 GB gp3, same VPC subnet). The current root disk is 30 GB.
2. Update `infra/iam/bootstrap.sh` with new instance ID; re-run (it's idempotent, will attach the existing role to the new instance).
3. Clone the repository into the deployment directory on the new host, then run `bash scripts/bootstrap-monitoring-ec2.sh` — installs Docker + AWS CLI. The AWS CLI is a pinned release (2.39.3) and is installed only if the download matches the sha256 in the script; a mismatch stops the script before anything is unpacked. The comment above the pin says how to move it.
4. In the cloned checkout, restore the local `.env` (see [the example](../.env.example)), initialize the [pool-status secret directory](../pool-status/secrets/README.md), apply the one-time `alertmanager/secrets/` group/permission setup (dir `2750` setgid, secret files `0640`, owner `ubuntu`, group `65534` / `nogroup`; git-tracked `README.md` is exempt — see [`alertmanager/secrets/README.md`](../alertmanager/secrets/README.md)), and populate `alertmanager/secrets/` and `cloudflared/credentials.json` from 1Password:
   ```bash
   cd /home/ubuntu/SkyEye
   # sudo chmod is required: a non-member owner's chmod silently drops setgid
   sudo chgrp 65534 alertmanager/secrets
   sudo chmod 2750 alertmanager/secrets
   stat -c '%a %g' alertmanager/secrets   # must print: 2750 65534
   # populate secret files (tg_token, smtp_password, email-addresses.tmpl, deadman_url as applicable), then convert each existing one (skip missing files and git-tracked README.md):
   for f in tg_token smtp_password email-addresses.tmpl deadman_url; do
     [ -f "alertmanager/secrets/$f" ] || continue
     sudo chgrp 65534 "alertmanager/secrets/$f" && chmod 640 "alertmanager/secrets/$f"
   done
   ```
   On a blank disk, Grafana’s users, org roles and service accounts need recovery too. Restore the Grafana database or volume from an approved backup matching the deployed version, if available. If the operator lacks Admin after sign-in, follow [Admin recovery](#locked-out). Recover the Viewer token file separately from its approved store or [create a Viewer service account token](#one-time-setup-for-scriptscentral-deploy) once Grafana starts. A Grafana database backup contains token hashes. After bootstrap, log out and back in for membership of the Docker group, or use `sudo` for Docker commands in the current session. [Bootstrap script](../scripts/bootstrap-monitoring-ec2.sh)
5. Before starting the stack (`cloudflared` serves `cloudflared/config.yml`, including `am-read.wanbrain.com`, and existing DNS may already point to the tunnel), confirm all Cloudflare prerequisites in [Deploy a cloudflared ingress change](#deploy-a-cloudflared-ingress-change) are active (`SkyEye Alertmanager read` Access application with Service Auth policy only, the authorized Intake token, and the read-only WAF rule `skyeye-am-read-only` or merged `skyeye-push-write-only` clause). Then start the configured stack with `docker compose up -d` and verify each populated secret is readable inside the Alertmanager container:
   ```bash
   for f in tg_token smtp_password email-addresses.tmpl deadman_url; do
     [ -f "alertmanager/secrets/$f" ] || continue
     sudo docker compose exec -T alertmanager test -r "/etc/alertmanager/secrets/$f" && echo "$f: readable"
   done
   ```
6. `cloudflared tunnel route dns skyeye-monitoring-prod <hostnames>` — re-point DNS (if tunnel UUID is the same, DNS may still be valid — skip if so). Only route `am-read.wanbrain.com` after confirming its Access and WAF rules from step 5 are active.
7. Restore Prometheus data from latest S3 snapshot (see above). With the tool, use `switch <id> --yes`. Step 5 started Prometheus, so `_data` is not empty and `--fresh` would be refused. The new host's own data stays as `_data.pre-restore-*`.
8. Verify via Grafana Overview. Sign in through Access and confirm the operator’s org role is Admin. Using the deployment token as Viewer, read `/api/dashboards/uid/overview-all` and check the returned `dashboard.uid` is `overview-all` (see the [Viewer checks](#deploying-the-switch-from-the-header-proxy)). From M1, re-run all five checks in [Post-deploy verification (`am-read.wanbrain.com`)](#post-deploy-verification-am-readwanbraincom). After restore acceptance, install the nightly backup cron with `sudo scripts/install-prometheus-backup-cron.sh`.

Estimated recovery: the 45-60 minutes from cold start written here earlier predates the full read in step 7, which takes about 1-4 hours by itself. Neither number has been measured.

### Upgrade cloudflared

Use this for quarterly image bumps and for Cloudflare security notices. Run it on monitoring-prod after the pin change in `docker-compose.yml` has merged.

The tunnel runs a single replica, so the restart drops connections for a few seconds. Alloy remote-write and Loki push retry, so a short gap in metrics and logs is expected and fine.

1. Apply the [manual SHA preflight and pinned fast-forward](#manual-deployment-of-a-reviewed-sha) before pulling the image. Use the caller’s reviewed SHA for the pin change:
   ```bash
   cd /home/ubuntu/SkyEye
   # Step 1 uses the pinned fast-forward above in place of the old unpinned git pull.
   test "$(git rev-parse HEAD)" = "$TARGET" || exit 1
   sudo docker compose pull cloudflared
   ```
2. Recreate the container. A plain `restart` keeps running the old image; `up -d` replaces it:
   ```bash
   sudo docker compose up -d cloudflared
   ```
3. Check the running version matches the pin:
   ```bash
   sudo docker compose exec cloudflared cloudflared --version
   # or: sudo docker compose logs --tail=30 cloudflared   (look for "Version <pin>" and "Registered tunnel connection")
   ```
4. In the Cloudflare dashboard (Zero Trust → Networks → Tunnels), `skyeye-monitoring-prod` shows **Healthy**.
5. https://grafana.wanbrain.com loads, and Overview (`overview-all`) shows the expected `被監測產品數` and `離線產品數` within a few minutes. Check each expected product in the table. After all affected services pass acceptance, record the reviewed SHA using the [manual deployment procedure](#manual-deployment-of-a-reviewed-sha).

**Rollback:** set the `cloudflared` image back to the previous pin in `docker-compose.yml` (review the revert and follow the same [pinned checkout and acceptance procedure](#manual-deployment-of-a-reviewed-sha) with its own SHA), then `sudo docker compose pull cloudflared && sudo docker compose up -d cloudflared` and repeat steps 3-5.

### Deploy a cloudflared ingress change

Use this when a reviewed commit changes `cloudflared/config.yml` (for example exposing `am-read.wanbrain.com -> http://alertmanager:9093` for M1 Intake polling). `alertmanager` stays bound to `127.0.0.1:9093`; do not publish its port or modify `alertmanager/alertmanager.yml`.

Both `cloudflared/config.yml` and `docker-compose.yml` are manual paths in `scripts/central-deploy`, which refuses automatic apply until `cloudflared` is updated by hand and the commit is attested with `--manual-applied`.

**Cloudflare prerequisites (manual, by Wan) — must finish BEFORE deploying `cloudflared`.** Do not deploy the new ingress until all four items below are active, so Alertmanager is never reachable without Access and WAF protection (step-by-step UI instructions are in [`cloudflared/README.md`](../cloudflared/README.md#alertmanager-唯讀入口am-readwanbraincom)):

1. **Service Token `skyeye-intake-read`:** create in Zero Trust → **Access controls → Service credentials → Service Tokens**, and write `SKYEYE_CF_CLIENT_ID` and `SKYEYE_CF_CLIENT_SECRET` directly on M1 into `~/.config/intake/.env` (mode `0600` inside mode `0700` `~/.config/intake/`, outside Git; the file holds other Intake settings, so update only those two lines using the atomic stdin snippet in [`cloudflared/README.md`](../cloudflared/README.md#1-建立-service-token-並存到-m1mode-0600)). Keep this token **only** on M1 (do not copy it to 1Password or any other store; external reminders record only the token name and expiry date). Never send token values, client IDs or account IDs through agent chat, Git or command-line arguments.
2. **Access Application (`SkyEye Alertmanager read`):** in Zero Trust → **Access controls → Applications**, create a Self-hosted application for `am-read.wanbrain.com` (no path), with a **Service Auth policy only** matching `skyeye-intake-read`. Do not add browser `Allow`/Google/OTP policies (unauthenticated requests must return `403`, not `302`) and do not mix push tokens with `skyeye-intake-read`.
3. **WAF Custom Rule (`wanbrain.com` zone → Security → Security rules, Action `Block`):** allow only `GET /api/v2/alerts`.
   - Preferred standalone rule `skyeye-am-read-only` (when the Free plan 5-rule quota has a free slot):
     ```text
     (http.host eq "am-read.wanbrain.com" and not (http.request.method eq "GET" and http.request.uri.path eq "/api/v2/alerts"))
     ```
   - Fallback when the Free plan custom-rule limit is full — append with `or` to `skyeye-push-write-only`:
     ```text
     (http.host eq "prom-push.wanbrain.com" and not (http.request.method eq "POST" and http.request.uri.path eq "/api/v1/write"))
     or
     (http.host eq "loki-push.wanbrain.com" and not (http.request.method eq "POST" and http.request.uri.path eq "/loki/api/v1/push"))
     or
     (http.host eq "am-read.wanbrain.com" and not (http.request.method eq "GET" and http.request.uri.path eq "/api/v2/alerts"))
     ```
4. **DNS route:** run `cloudflared tunnel route dns skyeye-monitoring-prod am-read.wanbrain.com` and confirm the record is **Proxied**.

#### Central deployment on `monitoring-prod`

`cloudflared` runs a single replica, so recreating or restarting it briefly interrupts `grafana.wanbrain.com`, `prom-push.wanbrain.com` and `loki-push.wanbrain.com` for a few seconds. Alloy remote-write and Loki push retry automatically.

1. Confirm all four Cloudflare prerequisites above are complete, then run the [manual SHA preflight and pinned fast-forward](#manual-deployment-of-a-reviewed-sha) and verify that `cloudflared`'s dependent services are already running:
   ```bash
   cd /home/ubuntu/SkyEye
   # After preflight verifies APPLIED, HEAD and origin/master == TARGET:
   git merge --ff-only "$TARGET"
   sudo docker compose config --quiet
   sudo docker compose ps grafana prometheus loki alertmanager   # all four must be running
   sudo docker compose port alertmanager 9093                   # must print 127.0.0.1:9093
   ```
2. Recreate `cloudflared` only. Docker Compose excludes `depends_on` from its service config hash, and `./cloudflared/config.yml` is a single-file bind mount whose inode changes on `git merge`, so neither plain `docker compose up -d cloudflared` nor plain `restart` will recreate the container or load the new ingress. Use `--no-deps --force-recreate` so only `cloudflared` is recreated while the already-running dependencies stay untouched:
   ```bash
   sudo docker compose up -d --no-deps --force-recreate cloudflared
   ```
3. Confirm the tunnel re-registered cleanly and verify all existing entry points (`grafana.wanbrain.com`, `prom-push.wanbrain.com` and `loki-push.wanbrain.com`):
   ```bash
   sudo docker compose ps alertmanager cloudflared
   sudo docker compose logs --tail=30 cloudflared   # expect "Registered tunnel connection", no ingress errors
   ```
   Confirm `skyeye-monitoring-prod` is **Healthy** in Cloudflare Zero Trust → Networks → Tunnels, https://grafana.wanbrain.com loads, and remote agents pushing through `prom-push.wanbrain.com` and `loki-push.wanbrain.com` continue delivering fresh metrics and logs on Overview.

#### Post-deploy verification (`am-read.wanbrain.com`)

Run all five checks from M1 using `~/.config/intake/.env` (mode `0600`; the helper extracts only `SKYEYE_CF_CLIENT_ID` and `SKYEYE_CF_CLIENT_SECRET` without sourcing the whole file, and passes headers to `curl` on stdin so secrets never enter `ps` argv):

```bash
TOKEN_FILE=~/.config/intake/.env
am_curl() {
  [ -r "$TOKEN_FILE" ] || { echo "missing token file: $TOKEN_FILE" >&2; return 1; }
  (
    set -eu
    unset SKYEYE_CF_CLIENT_ID SKYEYE_CF_CLIENT_SECRET
    eval "$(grep -E '^SKYEYE_CF_CLIENT_(ID|SECRET)=' "$TOKEN_FILE")"
    : "${SKYEYE_CF_CLIENT_ID:?}" "${SKYEYE_CF_CLIENT_SECRET:?}"
    printf 'header = "CF-Access-Client-Id: %s"\nheader = "CF-Access-Client-Secret: %s"\n' \
      "$SKYEYE_CF_CLIENT_ID" "$SKYEYE_CF_CLIENT_SECRET" | curl --config - "$@"
  )
}

# 1. With token: GET /api/v2/alerts -> 200 and a valid JSON array
am_curl -sS -w '\nHTTP %{http_code}\n' https://am-read.wanbrain.com/api/v2/alerts | tail -n 1
am_curl -fsS https://am-read.wanbrain.com/api/v2/alerts | jq -e 'type == "array"'

# 2. Without token: GET /api/v2/alerts -> 403 (Cloudflare Access deny; must not be 302 or 200)
curl -i -sS https://am-read.wanbrain.com/api/v2/alerts | head -n 20

# 3. With token: POST /api/v2/silences -> 403 (blocked by Cloudflare WAF)
am_curl -i -sS -X POST -H 'Content-Type: application/json' -d '{}' \
  https://am-read.wanbrain.com/api/v2/silences | head -n 20

# 4. With token: POST /api/v2/alerts -> 403 (blocked by Cloudflare WAF)
am_curl -i -sS -X POST -H 'Content-Type: application/json' -d '[]' \
  https://am-read.wanbrain.com/api/v2/alerts | head -n 20

# 5. With token: GET /api/v2/status -> 403 (blocked by Cloudflare WAF)
am_curl -i -sS https://am-read.wanbrain.com/api/v2/status | head -n 20
```

Confirm in Cloudflare Dashboard → **Security → Events** that checks 3, 4 and 5 matched the WAF rule (`skyeye-am-read-only` or the combined `skyeye-push-write-only` rule) and returned a Cloudflare block page rather than an Alertmanager response. If any of checks 3-5 returns `200`, `400` or `422`, stop immediately and execute the emergency cutoff below: **keep the `SkyEye Alertmanager read` Access application enabled (never disable or delete Access while DNS or ingress is live)**, disable or revoke every authorized Intake token in Cloudflare (Zero Trust → **Access controls → Service credentials → Service Tokens**) and remove it from `allow-skyeye-intake-read`, block all traffic to `http.host eq "am-read.wanbrain.com"` in WAF if needed (add a standalone Block rule, or if the Free-plan quota is full, replace the `am-read.wanbrain.com` clause in the merged rule with `http.host eq "am-read.wanbrain.com"`), confirm both old-token and unauthenticated requests return `403`, and fix the WAF expression before resuming via **Incident recovery** under [CF Access Service Token (`skyeye-intake-read`)](#cf-access-service-token-skyeye-intake-read).

Once all five `am-read.wanbrain.com` checks, the existing entry-point checks (`grafana.wanbrain.com`, `prom-push.wanbrain.com` and `loki-push.wanbrain.com`) and every other service affected by the reviewed range pass, record `TARGET`:

```bash
cd /home/ubuntu/SkyEye
scripts/central-deploy --dry-run --manual-applied "$TARGET"
scripts/central-deploy --manual-applied "$TARGET"
```

To have M1 Intake start polling alerts, add `SKYEYE_ALERTS_URL=https://am-read.wanbrain.com/api/v2/alerts` (not a secret) to `~/.config/intake/.env` on M1; that step is owned by `ai-workflow`'s Intake.

**Rollback and emergency shutdown (`am-read.wanbrain.com`):**

1. **Emergency cutoff (never disable Access):** keep the `SkyEye Alertmanager read` Access application enabled—removing Access while DNS and ingress are active exposes Alertmanager anonymously. In Cloudflare Zero Trust → **Access controls → Service credentials → Service Tokens**, **Disable** or **Revoke** all authorized Intake tokens and remove them from `allow-skyeye-intake-read`. If immediate full-host blocking is needed (for example a broken WAF rule), block all requests matching `http.host eq "am-read.wanbrain.com"` in WAF (standalone Block rule, or if the Free-plan quota is full, replace the `am-read.wanbrain.com` clause in the merged rule with `http.host eq "am-read.wanbrain.com"`). Verify that both old-token and unauthenticated requests to `GET https://am-read.wanbrain.com/api/v2/alerts` return `403`.
2. **Remove DNS and tunnel ingress:** delete the `am-read.wanbrain.com` DNS CNAME and merge a reviewed revert PR removing the `am-read.wanbrain.com` ingress from `cloudflared/config.yml` and updating `docker-compose.yml`. On `monitoring-prod`, follow [Manual deployment of a reviewed SHA](#manual-deployment-of-a-reviewed-sha): set `TARGET` to the reviewed revert merge SHA, complete preflight (`scripts/central-deploy --status`, `git fetch origin master`, verify `origin/master` equals `TARGET` and inspect diffs), and run `git merge --ff-only "$TARGET"`. Then run `sudo docker compose config --quiet`, confirm `grafana`, `prometheus`, `loki` and `alertmanager` are running, recreate `cloudflared` with `sudo docker compose up -d --no-deps --force-recreate cloudflared`, confirm existing entry points (`grafana.wanbrain.com`, `prom-push.wanbrain.com`, `loki-push.wanbrain.com`) stay healthy, and record the revert SHA with `scripts/central-deploy --dry-run --manual-applied "$TARGET"` and `scripts/central-deploy --manual-applied "$TARGET"`.
3. **Clean up `am-read.wanbrain.com` Access and WAF only after confirming `am-read.wanbrain.com` is unreachable:** delete the `SkyEye Alertmanager read` Access application. For WAF, delete standalone `skyeye-am-read-only`, or—if merged into `skyeye-push-write-only`—remove **only** the `am-read.wanbrain.com` clause and **keep both push clauses** with the rule enabled (never disable the shared rule, and never remove the `am-read.wanbrain.com` clause before `am-read.wanbrain.com` is confirmed unreachable).

**Rolling back push WAF protection only (when merged into `skyeye-push-write-only`):** skip steps 1-3 above—do **not** revoke Intake tokens or remove `am-read.wanbrain.com` DNS/ingress. Never disable the shared `skyeye-push-write-only` rule; edit the rule in place to remove only the push clause(s) being rolled back and **keep the `am-read.wanbrain.com` read-only clause** with the rule enabled (Action `Block`) so Intake tokens cannot call Alertmanager write endpoints.

### Deploy a commit that adds a container

Apply the [manual SHA preflight](#manual-deployment-of-a-reviewed-sha) to the entire range before using this service example. Each example assumes every service affected by the reviewed range has passed its own checks before the SHA is recorded.

`scripts/central-deploy` refuses a change that needs a container recreate, such as `docker-compose.yml`. Use this order for the `node-exporter` service and its `monitoring-host` job, which arrive with `bd63d1a5` (PR #61). The same order applies when adding `pool-status`: in step 0, expect `docker-compose.yml`, `pool-status/exporter.py`, and `pool-status/secrets/.gitignore` as the manual/recreate paths (still inspect every other path in the diff individually); initialize `pool-status/secrets/` (including `.git/info/exclude`) and place `github_token` (see [`pool-status/secrets/README.md`](../pool-status/secrets/README.md)) between step 1 and step 2, then run `sudo docker compose up -d pool-status` and confirm `test -r /run/secrets/pool-status/github_token` inside the container. For later commits that change `pool-status/exporter.py` (single-file bind mount, so plain `up -d` may reuse the old container and process), run `sudo docker compose up -d --force-recreate pool-status`, confirm `pool-status` is up and readable, and then record the SHA with `scripts/central-deploy --dry-run --manual-applied "$TARGET"` and `--manual-applied "$TARGET"`. It has run on a local Compose stack and against stubbed docker, not on monitoring-prod.

Set up the Grafana token first: see [the one-time setup](#one-time-setup-for-scriptscentral-deploy). `HostDiskCritical` and `HostOOM` are non-shadow High, so they reach Telegram as soon as their conditions hold. Check disk and memory in step 0.

```bash
cd /home/ubuntu/SkyEye

# 0. Checks
df -h / ; free -m ; findmnt -no PROPAGATION /     # the last one must print shared
git status --short ; git fetch origin master || exit 1
# With APPLIED and the reviewer's full TARGET from the manual preflight:
test "$(git rev-parse origin/master)" = "$TARGET" || exit 1
git diff "$APPLIED" "$TARGET" && git diff HEAD "$TARGET" || exit 1
```

Review both diffs and identify all affected services before continuing.

```bash
# 1. Move the checkout first. Compose reads this file.
git merge --ff-only "$TARGET"

# 2. Start the container. Always name the service.
sudo docker compose up -d node-exporter
sudo docker compose ps node-exporter
```

**Step 3 applies to the entire reviewed range.** Before recording `TARGET`, verify each manual change identified in step 0, including changes to other services such as `cloudflared/config.yml`. The script can record a stopped exporter as applied. For a new exporter, check that its container is running and that its `/metrics` endpoint responds from the Compose network. Check the job and target address in the [reviewed scrape configuration](../prometheus/prometheus.yml). The sample queries below use the `monitoring-host` job introduced in `bd63d1a5`.

```bash
# 3. Validate, then reload and record
scripts/central-deploy --dry-run --manual-applied "$TARGET"
```

Continue only after the dry run validates `TARGET`. Prometheus still has its previous configuration. When introducing a scrape job, use the existing [Prometheus lifecycle reload](../scripts/central-deploy#L949-L954) on the reviewed checkout (POST to `http://127.0.0.1:9090/-/reload`). Confirm that `prometheus_config_last_reload_successful` is 1 and that the success timestamp from Prometheus’s own `/metrics` is at least the start time of this reload. [Reload verification](#what-scriptscentral-deploy-proves)

Wait for the first successful scrape from the new target after that reload. For `monitoring-host`, verify that the `up` sample below is 1 and `timestamp(up{job="monitoring-host"})` is at or after the reload, then check the host metrics. For a new `pool-status` job, apply the same first-scrape check to `up{job="pool-status"}`. Leave the applied SHA pending if a target has no fresh sample.

```bash
q() { curl -fsS --get http://127.0.0.1:9090/api/v1/query --data-urlencode "query=$1" | jq -c '.data.result'; }
q 'up{job="monitoring-host"}'                                # value 1
q 'count(node_filesystem_avail_bytes{job="monitoring-host",server_id="monitoring-prod",mountpoint="/"})'  # value 1
q 'node_filesystem_avail_bytes{job="monitoring-host",server_id="monitoring-prod",mountpoint="/host"}'     # []
q '(1 - node_memory_MemAvailable_bytes{server_id="monitoring-prod"} / node_memory_MemTotal_bytes{server_id="monitoring-prod"}) * 100'  # below 90
q 'ALERTS{server_id="monitoring-prod",alertstate="firing"}'  # []
```

After all services in the reviewed range pass their acceptance checks, record the same SHA. The apply command repeats the reload for a changed Prometheus configuration and confirms it before writing the applied record. [Deploy and record](../scripts/central-deploy#L949-L970)

```bash
scripts/central-deploy --manual-applied "$TARGET"
```

If `up` is 0, no alert fires: no rule watches this job, and `HostDisk*` stops evaluating instead of reporting a problem. It shows only on dashboards: the offline panels on Overview (離線產品數) and Stack health (離線目標數) turn red. `sudo docker compose up -d node-exporter` recovers it without a reload.

If `node-exporter` will not start, read the error first. The `rslave` mount needs `/` to be a shared mount; this has not been tested on EC2. The failure stays with this one service.

**Rollback.** Apply the [manual SHA preflight](#manual-deployment-of-a-reviewed-sha) to the reviewed revert before removing the container. Remove the container before the local checkout moves to the revert, because Compose no longer knows the service afterwards. The target is down between the two steps, and no alert fires.

```bash
# After the reviewed revert has merged upstream:
git fetch origin master && test "$(git rev-parse origin/master)" = "$TARGET" || exit 1
```

After the [manual preflight](#manual-deployment-of-a-reviewed-sha) passes for that revert, use the old checkout to remove the service, then move to the pinned SHA.

```bash
sudo docker compose rm -sf node-exporter
git merge --ff-only "$TARGET"
```

Confirm the retired service is absent and every other service affected by the revert passes its own checks before recording the reviewed revert SHA.

```bash
scripts/central-deploy --manual-applied "$TARGET"
```

### Grafana sign-in (Cloudflare Access JWT)

Cloudflare Access signs a JWT for every request it lets through to `grafana.wanbrain.com` and sends it in `Cf-Access-Jwt-Assertion`. Grafana checks the signature against the team keys at `https://wanbrain.cloudflareaccess.com/cdn-cgi/access/certs` and accepts only the AUD tag of the `SkyEye Grafana` application and the team issuer (`GF_AUTH_JWT_*` in `docker-compose.yml`). It ignores `Cf-Access-Authenticated-User-Email`. Grafana used to trust that header from 127.0.0.1 and 172.16.0.0/12, so any process on the host or any container could sign in as anyone, an Admin included (P2-16).

- A new account is Viewer. Raise roles in Grafana (Administration → Users and access → Users). The token carries no role, and Grafana does not overwrite a role.
- An existing account is matched by email, in any case, on its first token sign-in and keeps its id, role, stars and preferences. From then on Grafana links it to the token's `sub`.
- Grafana fetches the keys when a token arrives, not at startup, and keeps them in its database for 5 minutes (`GF_AUTH_JWT_CACHE_TTL`). Once that runs out with the key URL unreachable, every browser sign-in gets 401 until the URL answers again; no restart is needed. Service account tokens, so `central-deploy`, and alerting do not depend on it. After Cloudflare rotates its signing key, sign-in can fail for up to those 5 minutes.
- Recreating the Access application, or adding a path-specific application for this hostname, gives tokens a different AUD and locks everyone out. Change `docker-compose.yml` first.
- Grafana Live (websocket) through Access is not verified. SkyEye panels do not depend on Live.
- `tests/grafana/test-access-jwt.sh` runs this configuration on the pinned image.

#### Deploying the switch from the header proxy

`central-deploy` refuses `docker-compose.yml`, so this is done by hand, with Wan at a browser. Only the Grafana UI stops, from `stop` in step 1 until the health check in step 3 passes: the database copy, the merge and the recreate. With a 1.8 MB database on a local Docker that took 1.5 s. It has not been measured on monitoring-prod, and the copy takes longer as the database grows. Prometheus, Loki, Alertmanager, Telegram and ingestion keep running, and `cloudflared` is not recreated.

**Never send `Cf-Access-Authenticated-User-Email` to monitoring-prod, not even to see a 401.** If the old configuration is still running, that request creates an Admin account.

Before step 1, complete the [manual SHA preflight](#manual-deployment-of-a-reviewed-sha) for the reviewed switch. The Grafana-only example below covers a range in which Grafana is the only service requiring recreation. Wan writes down the users and service accounts (Administration → Users and access), including their own user id.

```bash
cd /home/ubuntu/SkyEye

# 0. Checks
git status --short ; git fetch origin master || exit 1
# With APPLIED and the reviewer's full TARGET from the manual preflight:
test "$(git rev-parse origin/master)" = "$TARGET" || exit 1
git diff "$APPLIED" "$TARGET" && git diff HEAD "$TARGET" || exit 1
# Continue only after reviewing both diffs and identifying all affected services.
BEFORE=$(git rev-parse HEAD)                      # for a rollback
grep -c '^GF_ADMIN_PW=' .env                      # 1; checks the key only, never print the value
sudo docker compose exec grafana curl -fsS -o /dev/null -w '%{http_code}\n' \
  https://wanbrain.cloudflareaccess.com/cdn-cgi/access/certs   # 200: Grafana reaches the keys
```

Review the step 0 results and establish the scope of the change before taking Grafana offline.

```bash
# 1. Copy the database while Grafana is stopped. The UI is down from here until step 3.
sudo docker compose stop grafana
sudo docker compose cp grafana:/var/lib/grafana/grafana.db /home/ubuntu/grafana.db.pre-jwt
sudo chmod 600 /home/ubuntu/grafana.db.pre-jwt    # holds token hashes; delete it once settled
sudo sqlite3 -readonly /home/ubuntu/grafana.db.pre-jwt 'PRAGMA integrity_check'   # ok

# 2. Move the checkout. Compose reads this file.
git merge --ff-only "$TARGET"

# 3. Recreate Grafana only
sudo docker compose up -d --no-deps grafana
until curl -fsS -o /dev/null http://127.0.0.1:3000/api/health; do sleep 1; done

# 4. Sign-in checks
sudo docker compose exec grafana env | grep -E 'GF_AUTH_(PROXY|JWT)_ENABLED'   # PROXY=false, JWT=true
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:3000/api/user       # 401
curl -s -o /dev/null -w '%{http_code}\n' -H 'Cf-Access-Jwt-Assertion: not-a-jwt' \
  http://127.0.0.1:3000/api/user                                               # 401

# 5. The Viewer service account still reads dashboards. The token goes to curl on
#    stdin, so it never reaches a command line or the output.
gv() {
  printf 'header = "Authorization: Bearer %s"\n' "$(cat /home/ubuntu/.config/skyeye/grafana-viewer-token)" |
    curl --config - -fsS -w '%{stderr}HTTP %{http_code}\n' "http://127.0.0.1:3000$1"
}
gv '/api/search?type=dash-db' | jq -e 'length > 0'                       # HTTP 200, then true
gv /api/dashboards/uid/overview-all | jq -e '.dashboard.uid == "overview-all"'
```

For step 5, a pre-migration Grafana 11.2 installation exposes `Overview/overview-all.json` for this dashboard in `meta.provisionedExternalId`. After the Grafana 12.4 storage migration that field can be empty. For Grafana 12.4, use the Viewer-authenticated UID read above and the annotation query in [the upgrade runbook’s step 5](../runbooks/grafana-upgrade.md#5-升級後檢查全部通過才進第-6-步) to verify the v1beta1 annotations: `grafana.app/managedBy` is `classic-file-provisioning` and `grafana.app/sourcePath` is the relative or mounted path for `Overview/overview-all.json`.

If sqlite3 is not installed, `sudo` answers `command not found`: skip that check and do not install a package for it. If any other part of step 1 fails, or the check prints anything but `ok`, run `sudo docker compose start grafana` and stop there. The checkout has not moved, and `start` brings back the same container.

`central-deploy` reads Grafana only for a dashboard change or on a first run with no deploy record. This change touches no dashboard, so step 5 is what checks the service account token. The token file is the one from [the one-time setup](#one-time-setup-for-scriptscentral-deploy). If a line fails, do not run step 6. `HTTP 401` means Grafana does not accept that token: replace it as in the setup and repeat step 5.

After step 4, Wan opens https://grafana.wanbrain.com in a new tab. It must open without a Grafana login page, Profile must show the same user id, the org role must be Admin and the starred dashboards must be there. `sudo docker compose logs --since 10m grafana | grep 'Failed to authenticate request'` then shows nothing new.

Once the sign-in, Viewer, provisioning and all other affected service checks pass, record the reviewed SHA:

```bash
# 6. Validate and record
scripts/central-deploy --dry-run --manual-applied "$TARGET"
scripts/central-deploy --manual-applied "$TARGET"
```

Every account the old proxy created is still Admin, and so is every service account made through it. The switch changes neither; reviewing them is a separate decision.

#### Rollback

This brings the old configuration back, header hole included, so use it only to let people in again. Accounts, roles and stars stay as they are; this was checked on a local copy, not on monitoring-prod. `BEFORE` is from step 0; in a new shell, recover the recorded pre-switch HEAD before using this rollback.

```bash
cd /home/ubuntu/SkyEye
PROJECT=$(sudo docker inspect "$(sudo docker compose ps -q grafana)" \
  --format '{{index .Config.Labels "com.docker.compose.project"}}')
git show "$BEFORE:docker-compose.yml" >/tmp/docker-compose.pre-jwt.yml
sudo docker compose -p "$PROJECT" --project-directory /home/ubuntu/SkyEye \
  -f /tmp/docker-compose.pre-jwt.yml up -d --no-deps grafana
```

Open a revert PR right away. `central-deploy` compares Git, not containers, and will not notice that Grafana runs something else.

#### Locked out

Read the reason first: `sudo docker compose logs --since 10m grafana | grep 'Failed to authenticate request' | tail -5`.

| The log says | Cause | Fix |
|---|---|---|
| `invalid audience claim (aud)` | The AUD in `docker-compose.yml` is not the application's | Roll back, then fix the value in a PR |
| `invalid issuer claim (iss)` | The team domain is wrong | Roll back, then fix the value in a PR |
| `error in cryptographic primitive` | The key URL belongs to another team | Roll back, then fix the value in a PR |
| `no such host`, a timeout or a refused connection | Grafana cannot reach the key URL | Fix DNS or egress; sign-in comes back by itself. Roll back if it lasts |
| `token is expired (exp)` | The browser's Access session ran out | Sign in to Access again |

If Wan gets in but as a new Viewer account (another user id in Profile), or without Admin, set the role with the built-in admin over SSH. This turns on password login for a few minutes on the port that listens on 127.0.0.1 only; it does not bring the header back. The password lives in a 0600 file and never appears on a command line.

```bash
cd /home/ubuntu/SkyEye
install -d -m 700 /home/ubuntu/.config/skyeye
PW=/home/ubuntu/.config/skyeye/grafana-admin-pw CFG=/home/ubuntu/.config/skyeye/grafana-admin.curl
(umask 077 && python3 -c 'import secrets; print(secrets.token_urlsafe(24))' >"$PW")
(umask 077 && printf 'user = "admin:%s"\n' "$(cat "$PW")" >"$CFG")
printf 'services:\n  grafana:\n    environment:\n      - GF_AUTH_BASIC_ENABLED=true\n' >/tmp/grafana-breakglass.yml
sudo docker compose -f docker-compose.yml -f /tmp/grafana-breakglass.yml up -d --no-deps grafana
sudo docker compose exec -T grafana grafana cli admin reset-admin-password --password-from-stdin <"$PW"
G=http://127.0.0.1:3000
curl --config "$CFG" -fsS "$G/api/users/lookup?loginOrEmail=<Wan's Access email>" | jq .id
curl --config "$CFG" -fsS -X PATCH -H 'Content-Type: application/json' -d '{"role":"Admin"}' \
  "$G/api/org/users/<that id>"
sudo docker compose up -d --no-deps grafana       # password login off again
rm "$CFG"
```

The reset replaces the built-in admin password: save the new one to 1Password, then remove `$PW`. If the built-in admin's login is no longer `admin`, put its email in the curl file instead (`admin@localhost` by default).

---

## Rotating secrets

Frequency: every 180 days, or immediately on suspected leak.

### Telegram bot token

```
Telegram → @BotFather → /revoke → select your bot → new token shown
```

Update `alertmanager/secrets/tg_token` with new value, restart AM:

```bash
read -rs NEW < /dev/tty
printf '%s' "$NEW" | sudo tee /home/ubuntu/SkyEye/alertmanager/secrets/tg_token > /dev/null
unset NEW
sudo docker compose restart alertmanager
```

Old token is instantly invalidated. Save new token to 1Password.

### CF Access Service Token (`skyeye-agent-push`)

Inventory the hosts assigned to the credential being rotated. General Linux hosts can share `skyeye-agent-push`. Windows uses dedicated host files, and Trading installations have their own access arrangements. Authorize the replacement on both push applications before switching any assigned hosts.

- Generic Linux: re-render from that host’s complete existing settings. For a shared host preserve all journal and scrape mappings. [Alloy setup](../agents/alloy/README.md#shared-hosts-multiple-products-on-one-machine)
- Windows: follow the Windows token rotation procedure for the affected host. [Windows onboarding](../runbooks/windows-host-onboarding.md)
- Trading: macOS reads its host’s `config.env`. On Linux, rotate the credentials in the base Alloy configuration that defines `loki.write.central` and `prometheus.remote_write.central`. The Trading fragments forward to those receivers. Preserve every existing journal, scrape and Trading mapping. [Trading handoff](trading-new-server-handoff.md#rotation-revocation-and-retirement)

Before revocation, account for **every host assigned the old credential**. For each host still sending data, confirm successful Access requests by its running Alloy with the replacement token on **every push application that host uses**. Match those requests to fresh data from its configured sources. Trading hosts need evidence for both metrics and logs, including co-located sources. Keep the old credential valid while any consumer still uses it or its cutover is unverified. Retiring one host releases only that host’s use of a shared token.

### CF Access Service Token (`skyeye-intake-read`)

Dedicated read-only Service Token for M1 Intake polling `https://am-read.wanbrain.com/api/v2/alerts`. Authorized **only** on `SkyEye Alertmanager read` (never shared with push hosts).

- **Storage:** kept **only** as `SKYEYE_CF_CLIENT_ID` and `SKYEYE_CF_CLIENT_SECRET` in `~/.config/intake/.env` (mode `0600` inside mode `0700` `~/.config/intake/`, outside any Git checkout on M1; the file also holds other Intake settings, so updates must replace only those two lines). Do not store copies in 1Password or any other secret store; external reminders record **only** the token name and expiry date. Written directly on M1 by Wan; never passed through agent chat, Git, logs or command-line arguments. (Intake begins polling alerts only when `SKYEYE_ALERTS_URL=https://am-read.wanbrain.com/api/v2/alerts` is set in M1 `~/.config/intake/.env`; that variable is not a secret and is owned by `ai-workflow`'s Intake.)
- **Cadence and rotation approach:** rotate every 180 days or 2 weeks before expiry, or immediately on suspected leak. Cloudflare's **Refresh** extends expiry only without changing the secret, and Cloudflare also supports **Rotate secret** (keeping the same Client ID). **This project uses the dual-token overlap rotation workflow below** so cutover is zero-downtime and reversible.

**Zero-downtime rotation (normal rotation, project dual-token convention):**

1. In Cloudflare Zero Trust → **Access controls → Service credentials → Service Tokens**, create a new Service Token (for example `skyeye-intake-read-YYYYMM`). Keep the Client ID and Client Secret only in the interactive session for step 3 (do not copy to 1Password); record only the token name and expiry date in your external reminder.
2. In Zero Trust → **Access controls → Applications → `SkyEye Alertmanager read` → Policies → `allow-skyeye-intake-read`**, add the new Service Token alongside the old one (keep the old token authorized until M1 cutover is verified).
3. On M1, before atomically updating `~/.config/intake/.env`, preserve the existing still-valid mode `0600` file temporarily in the same mode `0700` directory via a hard link (`ln -f ~/.config/intake/.env ~/.config/intake/.env.prev`, verify `-rw-------`). Then atomically replace only `SKYEYE_CF_CLIENT_ID` and `SKYEYE_CF_CLIENT_SECRET` in `~/.config/intake/.env` (preserving all other lines) under `umask 077` using the stdin read snippet in [`cloudflared/README.md`](../cloudflared/README.md#1-建立-service-token-並存到-m1mode-0600) (`mv -f` swaps the new inode in while `.prev` keeps pointing to the old mode `0600` inode), verify permissions stay `-rw-------`, and restart or reload the M1 Intake poller if it caches credentials in memory.
4. Verify cutover on **both** manual and live traffic: run check 1 in [Post-deploy verification](#post-deploy-verification-am-readwanbraincom) (`GET https://am-read.wanbrain.com/api/v2/alerts` → `200`, JSON array) AND confirm that the live M1 Intake poller has completed polls authenticated with the new token (check M1 Intake logs and Zero Trust → **Logs → Access**).
   - **If cutover fails (normal rotation rollback, before revoking the old token):** restore the still-valid previous `~/.config/intake/.env` atomically on M1 with `mv -f ~/.config/intake/.env.prev ~/.config/intake/.env`, reload/restart M1 Intake if needed, confirm M1 Intake resumes polling (`200`), and remove/revoke the failed new token from `allow-skyeye-intake-read` and Service Tokens.
5. Only after step 4 confirms live M1 Intake polling uses the new token: remove the old Service Token from `allow-skyeye-intake-read`, then **Disable** or **Revoke/Delete** it under Zero Trust → **Access controls → Service credentials → Service Tokens**. Confirm M1 Intake keeps polling (`200`) with `~/.config/intake/.env`, then verify the revoked old token returns `403` using the temporary hard link and remove `.prev` only when the check confirms `403`:
   ```bash
   (
     set -o pipefail
     TOKEN_FILE=~/.config/intake/.env.prev
     if code=$(am_curl -sS -o /dev/null -w '%{http_code}' \
       https://am-read.wanbrain.com/api/v2/alerts); then
       if [ "$code" = "403" ]; then
         if rm -f "$TOKEN_FILE"; then
           echo "OK: old token rejected (HTTP 403); removed $TOKEN_FILE"
         else
           echo "old token rejected (HTTP 403), but failed to remove $TOKEN_FILE; check permissions/path and remove manually" >&2
           exit 1
         fi
       else
         echo "kept $TOKEN_FILE (HTTP $code); verify old token revocation and retry" >&2
         exit 1
       fi
     else
       echo "kept $TOKEN_FILE (request or credential read failed); retry before removing" >&2
       exit 1
     fi
   )
   ```
   Update the external reminder (token name and expiry date only).

**Immediate revocation / emergency shutdown (suspected leak or WAF incident):**

1. **Keep the `SkyEye Alertmanager read` Access application enabled** (never disable or delete Access while DNS or ingress is live). In Cloudflare Zero Trust → **Access controls → Service credentials → Service Tokens**, immediately **Disable** or **Revoke/Delete** `skyeye-intake-read` (and any other authorized Intake token) and remove it from `allow-skyeye-intake-read`. If immediate full-host blocking is needed, block all traffic matching `http.host eq "am-read.wanbrain.com"` in WAF (standalone Block rule, or if the Free-plan quota is full, replace the `am-read.wanbrain.com` clause in the merged rule with `http.host eq "am-read.wanbrain.com"`).
2. Confirm **both** old-token (against the existing `~/.config/intake/.env` before clearing its `SKYEYE_CF_CLIENT_*` lines) and unauthenticated requests to `GET https://am-read.wanbrain.com/api/v2/alerts` return `403`.
3. Inspect Cloudflare Zero Trust **Access Logs** and zone **Security → Events** for unexpected source IPs or blocked write attempts (WAF limits the endpoint to `GET /api/v2/alerts`, preventing silence creation or alert injection, though active alert payloads may have been read).
4. Atomically remove only `SKYEYE_CF_CLIENT_ID` and `SKYEYE_CF_CLIENT_SECRET` from `~/.config/intake/.env` on M1 (preserving mode `0600` and all other Intake settings — **do not delete `~/.config/intake/.env` itself**) and delete any `.env.prev` copy. **Never preserve a `.prev` rollback copy of, or restore, a compromised credential:**
   ```bash
   (
     set -eu
     umask 077
     env_file=~/.config/intake/.env
     if [ -f "$env_file" ]; then
       tmp=$(mktemp ~/.config/intake/.env.XXXXXX)
       trap 'rm -f "$tmp"' EXIT
       rc=0
       grep -Ev '^SKYEYE_CF_CLIENT_(ID|SECRET)=' "$env_file" > "$tmp" || rc=$?
       [ "$rc" -le 1 ] || exit "$rc"
       chmod 600 "$tmp"
       mv -f "$tmp" "$env_file"
       trap - EXIT
     fi
     rm -f ~/.config/intake/.env.prev
   )
   ```
   Then either resume service via **Incident recovery** below, or retire the endpoint following the full rollback order in [Deploy a cloudflared ingress change](#deploy-a-cloudflared-ingress-change) (remove DNS and ingress and confirm unreachability before cleaning up Access and WAF).

**Incident recovery (resuming after emergency shutdown or leak):**

1. Confirm all old/compromised Intake tokens are revoked/deleted and removed from `allow-skyeye-intake-read`, and confirm no old `SKYEYE_CF_CLIENT_*` entries remain in `~/.config/intake/.env` and no `~/.config/intake/.env.prev` remains on M1.
2. In Zero Trust → **Access controls → Service credentials → Service Tokens**, create a replacement Service Token (record only its name and expiry date in your external reminder; do not copy to 1Password). In Zero Trust → **Access controls → Applications → `SkyEye Alertmanager read` → Policies → `allow-skyeye-intake-read`**, authorize **only** the new token.
3. On M1, write the new `SKYEYE_CF_CLIENT_ID` and `SKYEYE_CF_CLIENT_SECRET` directly into `~/.config/intake/.env` (mode `0600`, preserving all other lines) using the stdin snippet in [`cloudflared/README.md`](../cloudflared/README.md#1-建立-service-token-並存到-m1mode-0600) (do not create a `.prev` link), verify `-rw-------`, and restart or reload the M1 Intake poller if it caches credentials in memory.
4. **Restore read-only WAF enforcement before lifting any emergency full-host Block:**
   - **Standalone rules (Option A):** confirm the read-only rule `skyeye-am-read-only` (`(http.host eq "am-read.wanbrain.com" and not (http.request.method eq "GET" and http.request.uri.path eq "/api/v2/alerts"))`, Action `Block`) is **Enabled** (and corrected if a WAF issue caused the incident); **only then** disable or remove the temporary full-host `http.host eq "am-read.wanbrain.com"` Block rule.
   - **Merged rule (Option B, `skyeye-push-write-only`):** edit the rule in place to change the `am-read.wanbrain.com` clause back from `http.host eq "am-read.wanbrain.com"` to `(http.host eq "am-read.wanbrain.com" and not (http.request.method eq "GET" and http.request.uri.path eq "/api/v2/alerts"))`, **preserving both push clauses** and keeping the rule **Enabled** (Action `Block`).
5. Re-run **all five** checks in [Post-deploy verification (`am-read.wanbrain.com`)](#post-deploy-verification-am-readwanbraincom) and confirm live M1 Intake polling succeeds with the new token (check M1 Intake logs and Zero Trust → **Logs → Access**).

### Grafana admin password

`GF_ADMIN_PW` supplies the initial password when Grafana creates its database. For an existing database, follow the `grafana cli admin reset-admin-password --password-from-stdin` procedure and update the saved credential. Browser sign-in uses Cloudflare Access. [Grafana sign-in and recovery](#grafana-sign-in-cloudflare-access-jwt)

### Runner pool GitHub PAT (`pool-status/secrets/github_token`)

Fine-grained PAT used by the `pool-status` exporter to read `POOL_STATUS_*` repository variables. Keep it separate from `POOL_PICK_TOKEN` so it can be revoked and rotated independently.

- **Scope:** Resource owner `wanwanlabs`, repository **`self-hosted-runner` only**, Repository permissions: **Variables: Read-only** (`Metadata: Read-only` is added automatically). Approve the pending org request as org owner.
- **Cadence:** 1-year expiry (or org maximum); rotate 2 weeks before expiry. If forgotten, `PoolStatusUnreadable` alerts within ~15 minutes (`reason="http_401"`).

This procedure rotates an **existing** `pool-status/secrets/github_token` on `monitoring-prod`; if the file does not exist yet (first-time setup or after a rebuild), stop and follow `pool-status/secrets/README.md` for initial directory and token setup first.

Run the rotation inside a subshell (`set +a`, `unset POOL_STATUS_PAT`, `read -rs`, Bash `builtin printf`, never touching the operator's `GH_TOKEN`). The directory is already initialized with `2750` group `65534` (`nogroup`), so `>` preserves group `65534` on the existing file. No container restart is needed: `pool-status` rereads the file on every request. The block below refuses to run if the existing token file is missing, aborts without modifying it if reading fails or input is empty, records the write time (`ROTATED_AT`), waits for **two distinct, strictly increasing** `pool_status_exporter_read_timestamp_seconds` values after `ROTATED_AT` (the second poll starts only after the first finishes, ruling out an in-flight request issued with the old PAT), caps every `curl` call with `--max-time` to the remaining deadline (re-checking the deadline after each response), and restores the previous credential automatically on failure or timeout:

```bash
(
  set -euo pipefail
  set +a
  unset POOL_STATUS_PAT
  cd /home/ubuntu/SkyEye
  TARGET=/home/ubuntu/SkyEye/pool-status/secrets/github_token

  if [ ! -f "$TARGET" ]; then
    echo "aborted: $TARGET does not exist; follow pool-status/secrets/README.md for initial setup" >&2
    exit 1
  fi

  IFS= read -rs POOL_STATUS_PAT < /dev/tty || { echo "aborted: failed to read PAT; existing token kept" >&2; exit 1; }
  if [ -z "${POOL_STATUS_PAT//[[:space:]]/}" ]; then
    echo "aborted: empty PAT; existing token kept" >&2
    exit 1
  fi

  BACKUP=""
  RESTORE_ON_EXIT=0
  cleanup() {
    if [ "$RESTORE_ON_EXIT" -eq 1 ] && [ -n "$BACKUP" ] && [ -f "$BACKUP" ]; then
      cat "$BACKUP" > "$TARGET"
      chmod 640 "$TARGET"
      echo "restored previous token; DO NOT revoke the old PAT" >&2
    fi
    [ -z "$BACKUP" ] || rm -f "$BACKUP"
  }
  trap cleanup EXIT
  trap 'exit 130' INT TERM
  BACKUP=$(umask 077 && mktemp)
  cat "$TARGET" > "$BACKUP"

  # builtin printf keeps the token out of subprocess argv; > preserves group 65534.
  RESTORE_ON_EXIT=1
  builtin printf '%s' "$POOL_STATUS_PAT" > "$TARGET"
  unset POOL_STATUS_PAT
  chmod 640 "$TARGET"
  ROTATED_AT=$(date +%s)
  stat -c '%a %U %g' "$TARGET"   # must print: 640 ubuntu 65534
  wc -c < "$TARGET"              # length only, never print the token

  if ! sudo docker compose exec -T pool-status test -r /run/secrets/pool-status/github_token; then
    echo "error: container cannot read token" >&2
    exit 1
  fi

  # Wait up to 120s for two distinct, strictly increasing read timestamps after ROTATED_AT.
  # The second poll starts after the first completes, proving the new PAT was read and accepted.
  DEADLINE=$((ROTATED_AT + 120))
  FIRST_TS=""
  while :; do
    REM=$((DEADLINE - $(date +%s)))
    [ "$REM" -gt 0 ] || break
    MAX_T=$((REM < 10 ? REM : 10))
    READ_TS=$(curl -fsS --max-time "$MAX_T" --get http://127.0.0.1:9090/api/v1/query \
      --data-urlencode 'query=pool_status_exporter_read_timestamp_seconds' \
      | jq -r '.data.result[0].value[1] // 0' 2>/dev/null || echo 0)
    [ "$(date +%s)" -lt "$DEADLINE" ] || break
    if [ -z "$FIRST_TS" ]; then
      # (cut + 1) rules out a same-second float timestamp written just before ROTATED_AT.
      if awk -v ts="$READ_TS" -v cut="$ROTATED_AT" 'BEGIN { exit !(ts ~ /^[0-9]+(\.[0-9]+)?$/ && (ts + 0) >= (cut + 1)) }'; then
        FIRST_TS="$READ_TS"
      fi
    elif awk -v ts="$READ_TS" -v prev="$FIRST_TS" 'BEGIN { exit !(ts ~ /^[0-9]+(\.[0-9]+)?$/ && (ts + 0) > (prev + 0)) }'; then
      RESTORE_ON_EXIT=0
      echo "OK: two increasing reads after rotation (first_ts=$FIRST_TS, second_ts=$READ_TS > rotated_at=$ROTATED_AT)"
      exit 0
    fi
    REM=$((DEADLINE - $(date +%s)))
    [ "$REM" -gt 0 ] || break
    sleep $((REM < 5 ? REM : 5))
  done

  echo "error: timed out waiting for two increasing reads after rotation; check exporter logs and PAT scope/approval" >&2
  exit 1
)
```

Before revoking the old PAT in GitHub, confirm the script printed `OK: two increasing reads after rotation ...` AND verify no read errors increased over the last 15 minutes (must return `[]`, confirming every `reason` counter had `0` increase; if rotating to recover from an already-expired PAT, check `[2m]` after the two successful reads instead):

```bash
curl -fsS --max-time 10 --get http://127.0.0.1:9090/api/v1/query \
  --data-urlencode 'query=increase(pool_status_exporter_read_errors_total[15m]) > 0' | jq -c '.data.result'
```

Once both checks pass, revoke the old PAT in GitHub, save the new token in the password manager, and set a reminder 2 weeks before the new expiry date.

---

## Adding a new product

See [`onboarding-new-product.md`](./onboarding-new-product.md). 30-minute checklist, no AI assistance needed after the first product.

## Retiring a product

**Retiring one Trading target.** For either platform, use the [central removal steps](../agents/alloy/trading/README.md#add-or-remove-a-trading-target) for the target’s `server_id` and `strategy`. The `setup-linux.sh retire` host step applies to Linux. On macOS, use a separately approved macOS host procedure and confirm the target’s local probe has retired before marking the host work complete. The [macOS installer](../agents/alloy/trading/setup-macos.sh) has no `retire` command. If a macOS procedure has yet to be approved, keep the host step open. End the single-target procedure here. Other strategies share the `tnauqquant` product label, rules and Trading dashboards.

For a product retirement, first account for its consumers across all hosts. Steps 3–5 apply only after the final consumer of the product and the affected rules and dashboards has retired.

1. On a dedicated generic Linux host, run `sudo bash agents/alloy/uninstall.sh` from its checkout. On a shared host, remove only the retiring service’s entries from the journal and scrape maps, validate the render and verify the other products still deliver data.
2. Logs age out after 720 hours. Prometheus retains up to 30 days subject to its 4 GB size limit.
3. Silence any stale alerts: `http://127.0.0.1:9093/#/silences` — matcher `product=PRODUCT`.
4. Delete the product's dashboard folder: `git rm -r grafana/dashboards/<ProductName>/`
5. If the product's alert rules have product-specific selectors that no longer make sense, trim.

---

## Cost notes

Monthly estimate (AWS, Tokyo). Disk and backup sizes are from the 2026-11-04 audit. Prices are not checked against a bill:
- EC2 t4g.medium on-demand: ~$24
- EBS 30 GB gp3: ~$2.40 (at $0.08/GB)
- S3 (Loki chunks ~5 GB, not re-measured; Prometheus backups ~56 GB for the last 30 generations): ~$1.50 (at $0.025/GB)
- Cloudflare Tunnel: $0
- **Total: ~$28/mo**

Reserved-instance discount (1-yr, no upfront) drops EC2 to ~$15 → **$19/mo**.

New product added = $0 incremental (agent runs on the product's own host).

## FAQ

**Q: Why are there Low alerts that are always firing?**
A: `DailyHeartbeat` is a `vector(1)` rule — intentional. Its daily silent Telegram message proves the full Prom→AM→Telegram path is alive. If it stops arriving, something's broken. `SkyEyeWatchdog` fires while the TSDB head is fresh (`severity=None`, so the Overview panels skip it); it is the external dead man's switch ping and never reaches Telegram.

**Q: Why does the scrape `job` label say `integrations/unix` instead of `node-exporter`?**
A: Alloy's `prometheus.exporter.unix` integration sets its own job name. Some rules select this label explicitly. `AllRemoteAgentsSilent` looks for any healthy `integrations/unix` series across all enrolled Unix hosts. One healthy host can mask a missing peer. Compare the expected host list with the latest successful sample per `server_id`. App, Windows and Trading rules have their own selectors and coverage. [Unix telemetry runbook](../runbooks/all-remote-agents-silent.md)

**Q: Why does `exported_job` exist on some metrics?**
A: Label collision. `job` is reserved by Prometheus scrape_configs, so any app-side metric with a `job` label gets its label renamed to `exported_job` on ingestion. If you add a scheduler-like metric, avoid naming a label `job`.

**Q: My alert didn't reach Telegram.**
A: Check the rule’s labels and [routing order](../alertmanager/alertmanager.yml), active interval, silences and inhibition. Compare Telegram notification attempts with failures and inspect Alertmanager logs. Receipt of the message in Telegram confirms delivery.

**Q: Can I load a new alert rule without restarting Prometheus?**
A: Yes. Commit the rule in shadow mode and deploy the reviewed change using [the central deployment procedure](#deploy-a-reviewed-central-commit).

**Q: I made a UI edit in Grafana and it disappeared.**
A: Check whether the provisioned file changed. For an intentional UI edit, export the classic JSON and follow the [dashboard editing procedure](grafana-conventions.md#workflow--modifying-a-provisioned-dashboard).
