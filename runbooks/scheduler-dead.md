# `SchedulerNoHeartbeat`

## Symptoms

```promql
time() - max by (product, server_id, exported_job) (ppc_scheduled_job_last_run_timestamp) > 3600   # for 5 minutes
```

A specific scheduler job hasn't updated its heartbeat gauge for an hour. The job's label lands under `exported_job` (Prometheus renames collision with reserved `job` label).

LinkCourt can run more than one app process: the API on `localhost:8090` and, after the scheduler split, `linkcourt-scheduler.service` on `localhost:8091` (both scraped as job `ppclub-backend`, told apart by `instance`). Only the process holding the scheduler lock runs jobs, so the alert takes the newest heartbeat per job across instances. To see which process last ran a job, query without the `max by`.

- High — Telegram (loud).
- Compare jobs across both instances. Multiple stale heartbeats point to a scheduler-wide issue. A job whose series disappears entirely drops out of this expression.

## PPClub job examples

| exported_job | What it does |
|---|---|
| `reconcile_pending_payments` | Closes payment records stuck in "pending" past the window |
| `reconcile_pending_refunds` | Same for refunds |
| `cancel_expired_bookings` | Releases court slots from abandoned carts |
| `auto_power_courts` | Turns court lights/AC on/off via Hengfu |

## Likely causes

1. The specific job raised an uncaught exception — `ppc_unhandled_exception_total` should show a spike around when the heartbeat stopped.
2. APScheduler / thread pool jammed — one long-running job holding the executor.
3. DB lock contention preventing scheduler writes.
4. The process holding the scheduler lock restarted and the job did not re-register.
5. Hengfu / external dep timeout causing `auto_power_courts` to hang indefinitely (no timeout set).

## Immediate actions

From central Grafana:

```
# Which job(s) are stale?
time() - max by (product, server_id, exported_job) (ppc_scheduled_job_last_run_timestamp{product="ppclub"})
# (sort descending — anything > 3600 is the subject of the alert)

# Did unhandled exceptions spike around the same time?
sum by (path, exc_type) (increase(ppc_unhandled_exception_total{product="ppclub"}[2h]))

# Is the scheduler's typical external dep misbehaving
sum by (api, result) (rate(ppc_external_api_duration_seconds_count{product="ppclub"}[5m]))
```

In central Loki:

```
{product="ppclub",job="journald"} |~ "scheduler|job"   # last 1h
{product="ppclub"} |= "Traceback" |~ "reconcile|cancel_expired|auto_power"
```

On PROD02, inspect the scheduler and API processes before selecting the unit to recover:

```bash
systemctl status linkcourt-scheduler.service linkcourt.service
sudo journalctl -u linkcourt-scheduler.service -u linkcourt.service --since='1 hour ago' --no-pager
```

Use the job’s last heartbeat and the journal to identify its lock holder. If a restart is needed, follow the service’s recovery procedure and watch for the next scheduled execution.

## Verify recovery

```
time() - max by (product, server_id, exported_job) (ppc_scheduled_job_last_run_timestamp{product="ppclub"}) <= 3600   # the affected job has resumed and is inside the rule threshold
```

## Post-incident

- **If ONE job keeps dying**: look at that function. Add an explicit timeout around any external call it makes. Wrap its body in try/except that logs and raises so exceptions show up in `ppc_unhandled_exception_total`.
- **If APScheduler itself was stuck**: one misbehaving job can block the thread pool. Switch that job to a separate executor, or make it async.
- **If restart is the only fix repeatedly**: there's a leak or corruption that accumulates over hours. Add instrumentation inside the job (start/end duration), find the accumulator.
- Note: `auto_power_courts` calls Hengfu which we already know uses `verify=False`. If Hengfu starts responding slowly (as opposed to erroring), this job can stall. Consider a `requests.get(timeout=10)` on every Hengfu call.
