# `HostHighCPU`

## Symptoms

```promql
100 - (avg by (instance, product) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 85   # for 10 minutes
```

- CPU pegged above 85% across all cores for 10+ minutes.
- May correlate with slower HTTP response times (check `http_request_duration_seconds` p95).
- Medium — Telegram (silent) during work hours.

## Likely causes

1. Legitimate traffic spike — compare request rates of the applications on the firing host with their usual baselines.
2. Runaway background job (scheduler stuck in tight loop, rare event replay).
3. Python GC thrashing — usually accompanied by rising `process_resident_memory_bytes`.
4. External API becoming slow — many requests stacking, each holding a worker.
5. Log-flood by the app — `journalctl` writes I/O-burning and disk.
6. Noisy neighbour on a shared EC2 instance (rare; check cloud-provider status if you use burstable instances).

## Immediate actions

Use the firing `instance` and `product` as `$INSTANCE` and `$HOST_PRODUCT`. `HostHighCPU` aggregates away `server_id`. Read it from `group by (server_id) (node_cpu_seconds_total{instance="$INSTANCE",product="$HOST_PRODUCT"})`. If several hosts match, investigate each candidate and verify it on the host. Use the resulting `$SERVER` to correlate applications and journals. On shared PROD02 the host product is `services` while each application has its own product. [System rule](../prometheus/rules/system.yml)

From central Grafana:

```
# Per-core, per-mode — see if it's user / system / iowait
rate(node_cpu_seconds_total{instance="$INSTANCE",product="$HOST_PRODUCT",server_id="$SERVER"}[5m])

# Is it correlated with traffic?
sum by (product, job, instance) (rate(http_requests_total{server_id="$SERVER"}[5m]))

# Is GC out of control
rate(process_cpu_seconds_total{server_id="$SERVER"}[5m])
process_resident_memory_bytes{server_id="$SERVER"}
```

On the matching Linux host, identify the busy PID first. `systemctl status "$PID"` maps a live PID to its unit. Check that unit’s journal or query Loki with `{server_id="$SERVER"}` and the application’s labels. The LinkCourt restart example below applies **only** when the offending PID belongs to `linkcourt.service`. For a scheduler or another product, use its confirmed unit.

```bash
# Who's eating CPU
top -b -n 1 -c | head -20
# Is it uvicorn workers? Scheduler? Something else entirely?

# If the busy process is a Python worker and py-spy is available, set PID
# to the identified worker and capture one stack snapshot.
sudo py-spy dump --pid "$PID"

# Set UNIT to the service identified for this PID (API, scheduler or other).
journalctl -u "$UNIT" --since="15m ago" | tail
```

## Stop the bleeding (if critical)

Confirm the owning unit from the busy PID before considering a restart. The command below is specific to a confirmed LinkCourt API incident.

```bash
# Last-resort: restart the backend. Drops in-flight requests.
sudo systemctl restart linkcourt.service
# Watch: does CPU drop immediately → runaway process / tight loop
#        does CPU stay high after restart → external driver (traffic, dependency loop)
```

## Verify recovery

Check for a fresh result on each identified host. In the Prometheus alerts view, confirm the `HostHighCPU` instance with the original `instance` and `product` has cleared.

```
100 - (avg by (instance, product) (irate(node_cpu_seconds_total{mode="idle",instance="$INSTANCE",product="$HOST_PRODUCT",server_id="$SERVER"}[5m])) * 100) < 60
```

## Post-incident

- Capture `py-spy dump --pid <uvicorn>` before restarting if possible — gives a stack snapshot.
- If it was traffic: does that pattern happen again predictably? Consider pre-scaling or async'ing the hot path.
- If it was a runaway job: add guard rails (timeout, max iterations) to the function.
- If it was GC: see if a memory leak emerged around the same time (`process_resident_memory_bytes` rising monotonically).
