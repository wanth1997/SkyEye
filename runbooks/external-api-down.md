# `ExternalApiDown` / `TlsCertExpired`

| Rule | Condition | Duration |
|---|---|---|
| `ExternalApiDown` | `probe_success{job=~"blackbox.*"} == 0` | 5 minutes |
| `TlsCertExpired` | `probe_ssl_earliest_cert_expiry - time() < 0` | 5 minutes |

Both are High. The separate Medium rule `TlsCertExpiringSoon` watches certificates with less than 14 days remaining for 10 minutes. [Rule definitions](../prometheus/rules/business.yml)

## Identify the target

In Grafana Explore, use the alert’s `target` and `job`. Both probe jobs run from the central Blackbox Exporter. The strict job checks NewebPay, Google OAuth and the PPClub health endpoint. The Hengfu check uses `blackbox-insecure` to probe reachability while tolerating certificate validation errors. [Scrape targets](../prometheus/prometheus.yml) · [Probe modules](../blackbox/config.yml)

```promql
probe_success{job=~"blackbox.*"} == 0
probe_http_status_code{job=~"blackbox.*"}
(probe_ssl_earliest_cert_expiry - time()) / 86400
```

Check the failing target’s status code and certificate dates. If several targets fail together, inspect exporter health (`up{job="blackbox-exporter"}`), DNS and outbound connectivity on the monitoring host. For an external provider, compare the probe with application-side errors:

```promql
sum by (api, result) (rate(ppc_external_api_duration_seconds_count{product="ppclub",result=~"error|timeout"}[5m]))
```

A 429 or a failing health endpoint can leave the vendor’s other operations available. Check the affected provider’s status or the PPClub application logs before escalating.

## Verify recovery

Confirm `probe_success` is 1 for the same job and target. For a certificate incident, also verify the reported expiry is in the future. Record the failed interval using the probe result and application-side impact.
