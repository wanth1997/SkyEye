# SkyEye

SkyEye collects host and application metrics and source-scrubbed logs for wanbrain products. Remote agents push through Cloudflare Access and Tunnel. Grafana reads the central Prometheus, Loki and Alertmanager datasources. Operators receive promoted alerts through Telegram.

- [Project brief](docs/project-brief.md) — repository state and dated deployment evidence.
- [Operations](docs/operations.md) — central deployment, backups, recovery and credential rotation.
- [Runbook index](runbooks/README.md) — look up a firing rule or an upgrade procedure.
- [Product onboarding](docs/onboarding-new-product.md) — connect a service and verify its first signals.
- [Documentation index](docs/README.md) — all guides, procedures and archived plans, including the [original platform design](docs/archive/monitoring-plan-v2.md).

## What the repository configures

| Component | Signals and sources |
|---|---|
| Central stack | Eight [Compose services](docker-compose.yml) run Prometheus, Loki, Grafana, Alertmanager, Blackbox Exporter, Node Exporter, the runner pool status exporter and cloudflared. Exposed service ports bind to loopback. |
| Linux, macOS and Windows | [Alloy installers](agents/alloy/README.md) send host and application metrics by remote write and logs by Loki push. Shared Linux hosts can label each service separately. [Windows](agents/alloy/windows/README.md) uses a host-specific Access token. |
| Trading | Linux and macOS probes report strategy state. [Inventory](prometheus/rules/trading-targets.yml) drives the fleet and detail dashboards. Use the [Trading operator guide](agents/alloy/trading/README.md) to change targets or executors. |
| Runner pool | The [pool-status exporter](pool-status/exporter.py) reads GitHub repository variables. Prometheus scrapes the exporter on the Compose network. The [pool runbook](runbooks/runner-pool-offline.md) distinguishes stale hosts from an unreadable exporter. |
| External services | [Blackbox scrape jobs](prometheus/prometheus.yml) check dependency and self endpoints. The [watchdog](runbooks/skyeye-watchdog.md) also needs a configured external heartbeat check to report a central outage. |

## Alerts and dashboards

[Prometheus rules](prometheus/rules/) cover system, app, business, heartbeat, backup, stack, Windows, Trading and runner pool signals. The [Loki ruler](loki/rules/fake/) evaluates Trading and ZenIncome log alerts. Use the alert name in the [runbook index](runbooks/README.md). Telegram includes a runbook link when the receiver template and alert annotations supply one.

The [Alertmanager route tree](alertmanager/alertmanager.yml) sends `SkyEyeWatchdog` to its external webhook and `notification_mode="shadow"` to `shadow-null`. High alerts notify Telegram only (around the clock), Medium alerts normally notify silently from 09:00 to 21:00 Asia/Taipei, and Low alerts repeat silently every 24 hours. Email notifications are no longer planned (decided 2026-12-13, D14): the dormant `email-high` route (requiring both High severity and `notification_mode="page"`) and its placeholder SMTP settings remain in config without sending mail until removed alongside D19. Runner pool exceptions and their promotion status are in the [pool runbook](runbooks/runner-pool-offline.md).

Open Grafana Overview for the daily check, Hosts for machine and pool health, and the product folders for service or strategy detail. The [dashboard guide](docs/grafana-conventions.md) lists the provisioned dashboards and their stable UIDs.

## Changing the stack

Edit the provisioned files in Git. For a reviewed central change, follow the [deployment and load checks](docs/operations.md#deploy-a-reviewed-central-commit). For changes to an agent, follow its Linux, macOS or Windows installer instructions in the [documentation index](docs/README.md). The [repository guide](AGENTS.md) describes the macOS merge gate.

## Phase history

| Phase | What it added |
|---|---|
| 1 | Central stack up (Prom / Loki / Grafana / AM / cloudflared). Telegram A+C routing (dormant email route placeholder; High alerts are Telegram-only). CF Access SSO. S3 backing store for logs. |
| 2A | Alloy on PPClub — journald + PII scrub → central Loki |
| 2B | Alloy node_exporter → central Prom |
| 2C | [Original FastAPI instrumentation](docs/archive/phase-2c-ppclub-changes.md) → central Prometheus |
| 2D | [Original business counter specification](docs/archive/phase-2d-ppclub-business-counters.md) for payments, refunds, signups, external calls, scheduler and exceptions |
| 2E | Grafana dashboards (Overview / Hosts / PPClub × 2) |
| 3 | Initial five incident runbooks + blackbox probes + TSDB S3 snapshot cron |

See `git log` for commit-level history. Incidents the system has already caught (and resolved) in its short life:
- **2026-04-23**: Hengfu LE cert expired (their end); 32-min window of expired cert being served; their team fixed after their own monitoring alerted them.
