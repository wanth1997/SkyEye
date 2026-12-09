# `BackendDown`

`up{job=~".+-backend"} == 0` for two minutes means Alloy could not scrape an application target. Read the alert’s `product`, `server_id`, `instance` and, when present, `service` to identify it. On a shared host one failed scheduler or metrics endpoint can fire while the public API still serves users. [Rule](../prometheus/rules/app.yml)

## Diagnose the failed target

1. In Grafana Explore, run `up{job=~".+-backend"}` and compare targets on the affected server. An absent series calls for checking Alloy and remote write.
2. On that host, match `instance` to the configured scrape address. Check the listening port, Alloy’s journal for scrape errors, and the owning systemd unit. A protected `/metrics` endpoint can return 401 to an unauthenticated request even when the service is healthy.
3. For the LinkCourt API on PROD02, check the service and the public-facing health handler locally:

   ```bash
   systemctl status linkcourt.service
   sudo journalctl -u linkcourt.service --since='15 minutes ago' --no-pager
   curl -fsS --max-time 5 http://127.0.0.1:8090/api/health
   ```

   For the scheduler scrape, inspect `linkcourt-scheduler.service`. The [shared-host Alloy guide](../agents/alloy/README.md#shared-hosts-multiple-products-on-one-machine) shows the job, service and instance labels for these targets.
4. If the process exited, check service logs for startup errors, dependency or database failures, and the kernel journal for OOM kills. Apply the owning service’s recovery procedure to the affected unit.

## Verify recovery

In Grafana, confirm the same `up` series is back to 1 and the rule clears at its next evaluation. For an API incident also confirm application health and requests have recovered. Record the target, first failed scrape, cause and recovery time.
