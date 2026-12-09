# Grafana dashboard conventions

SkyEye hosts Grafana for all wanbrain products. This file is the source of truth for folder structure, naming, tagging, and provisioning rules — read before creating or editing any dashboard.

## Folder taxonomy

| Folder | What goes here | Examples |
|---|---|---|
| **Overview** | Cross-product / top-level summaries — first dashboards a stakeholder sees | `總覽 — 全產品` |
| **Hosts** | Host-level metrics, reusable across hosts via `$server_id` variable | `主機 — Node Exporter`, `主機 — Windows` |
| **{Product}** (one folder per product, e.g. `PPClub`, `enyoung`) | Everything specific to that product — backend, business metrics, customer flows | `PPClub — 後端總覽`, `PPClub — 業務指標` |
| **Edge** | Caddy / Cloudflare / DNS / external API probes | Reserved folder |
| **SkyEye** | Self-monitoring: Prometheus TSDB, Loki ingestion, Alertmanager pipeline, Grafana itself | `SkyEye — 監控棧健康` |
| **Utilities** | Ad-hoc, experimental, or tooling dashboards | Reserved folder |
| **Trading** | Strategy detail and cross-strategy operations dashboards | Trading · 策略詳情, Trading · 策略總覽 |

Folders are **auto-created** from the filesystem layout under `grafana/dashboards/`. Creating a new folder = `mkdir grafana/dashboards/{Folder}/` and drop a JSON file inside.

## Naming

| Field | Format | Example |
|---|---|---|
| **Dashboard title** | `{Product or Scope} — {Description}` (em dash, not hyphen) | `PPClub — 後端總覽` |
| **Dashboard UID** | `{product}-{scope}` all lowercase kebab-case, pinned, never changed | `ppclub-backend-overview` |
| **File path** | `grafana/dashboards/{Folder}/{uid}.json` | `grafana/dashboards/PPClub/ppclub-backend-overview.json` |
| **Tags** | `layer:{overview|host|app|edge|business|infra}`, `provisioned`, and optional `product:{name}` | `["layer:app", "product:ppclub", "provisioned"]` |

UIDs matter: URLs and bookmarks reference them. Changing a UID breaks bookmarks. Pick carefully up-front and treat as public API.

## Datasource references

Datasources have **pinned UIDs** (see `grafana/provisioning/datasources/default.yml`):

| Datasource | UID |
|---|---|
| Prometheus | `prometheus` |
| Loki | `loki` |
| Alertmanager | `alertmanager` |

Dashboard JSON MUST reference datasources by UID, not `"-- Default --"` or the display name. Example:

```json
"datasource": { "type": "prometheus", "uid": "prometheus" }
```

## Variables

Standard variables every multi-resource dashboard should expose, in order:

```
$product    — query: label_values(<any metric>, product)
$server_id  — query: label_values(<any metric>{product="$product"}, server_id)
$instance   — query: label_values(<any metric>{product="$product",server_id="$server_id"}, instance)
```

A dashboard hard-coded to a single product should omit `$product` and note the binding in the description. Host-level dashboards and host resource panels select hosts directly by `$server_id` (not `$product`) so shared hosts labeled `product="services"` remain selectable and independent of product labels.

Trading dashboards use trading_target_info as the selector inventory.
The reusable detail view exposes server_id then strategy, in that order.
Fleet views use one row per globally unique strategy slug and link that row to
the detail view with both variables. Current-run P&L must stay per strategy;
do not display a fleet sum unless every strategy first exposes a shared
accounting-period contract.

## Required panels for overview dashboards

An "Overview" dashboard (anything in the `Overview/` folder) should have at minimum:

1. **Status row** — `up{}` count, active alerts count (from Alertmanager or `ALERTS{alertstate="firing"}`), log throughput
2. **Resource gauges** — CPU %, RAM %, disk %, scoped by `$server_id`
3. **Trends** — at least one time-series showing direction over last hour
4. **Alert list** — current firing / pending alerts (`alertlist` panel)

## Workflow — creating a new dashboard

1. **Build in the UI** — starting from a copy of an existing one or blank. Set: title, tags, UID (Settings → JSON Model → `uid`), datasources by UID.
2. **Sanity check against conventions** in this doc.
3. **Export → Export as code → Download file** (leave **Export for sharing externally** off so pinned datasource UIDs are preserved; keep classic JSON, not a v2 resource — Grafana 12.4 exports `schemaVersion: 42` with `refresh` normalized to a string, `timepicker.time_options` dropped, and `hideFrom.tooltip: true` added where `hideFrom.viz: true`) → commit JSON to `grafana/dashboards/{Folder}/{uid}.json`.
4. Deploy the reviewed file using [central-deploy](operations.md#deploy-a-reviewed-central-commit). The provider polls every 60 seconds.
5. Confirm the dashboard opens at its expected UID and the changed file is served.

## Workflow — modifying a provisioned dashboard

- The provider allows UI updates. A saved UI edit can remain in the database while the file is unchanged. A subsequent provisioned file update can overwrite it.
- For dashboards with `editable=false`, edit a temporary copy outside the provisioned folder, export it, apply the resulting model to the Git JSON, then delete the temporary copy.
- To persist: export → validate the JSON and datasource UIDs → update the Git JSON → git commit. Git remains the authoritative source.
- Never "Save as" inside the provisioned folder — creates a DB-only copy that conflicts with provisioning.

## Validation

[`scripts/verify-all`](../scripts/verify-all) checks that each dashboard file is one JSON object and runs the Grafana provisioning suite. [Central deployment](operations.md#what-scriptscentral-deploy-proves) checks dashboard identity before loading changes and reads changed dashboards back from Grafana. Review query labels and panel meaning against the selected datasource as part of the dashboard change.

## Dashboard inventory (as of commit date)

| Folder | Title | UID | Source |
|---|---|---|---|
| Overview | 總覽 — 全產品 | `overview-all` | Built in-house |
| Hosts | 主機 — Node Exporter | `hosts-node-exporter` | grafana.com ID 1860, rewritten for pinned UID + `$server_id` variable |
| Hosts | 主機 — Windows | `hosts-windows` | Built in-house — Windows exporter host metrics, Alloy push health, Event Log and runner log, by `$product` / `$server_id`. Queries are held to what the Windows agent sends by `tests/windows/test-windows-central.sh`. |
| Hosts | 主機 — Runner 池 | `hosts-runner-pool` | Built in-house — runner pool host heartbeats, states, slots, memory, `wans-windows` liveness, `pool-status` exporter health, and `product="runner-pool"` alerts (including shadow). |
| PPClub | PPClub — 後端總覽 | `ppclub-backend-overview` | Built in-house (replaces grafana.com 18739; queries adapted to our `product` / `status` label shape) |
| PPClub | PPClub — 業務指標 | `ppclub-business` | Built in-house — payment / refund / external API / scheduler heartbeats |
| SkyEye | SkyEye — 監控棧健康 | `skyeye-stack-health` | Built in-house — meta-monitoring: Prom TSDB / Loki ingest / AM notifications / Grafana HTTP / blackbox |
| enyoung | enyoung — 日誌總覽 | `enyoung-logs-overview` | Log-derived observability: LogQL regexp parser extracts method/status/duration from Go chi access log. Stand-in until enyoung exposes `/metrics`. |
| ZenIncome | ZenIncome — 日誌總覽 | `zenincome-logs-overview` | Log-derived: log level / business event / symbol / source file breakdown. The Go Runtime row uses Prometheus metrics from the loopback `/metrics` endpoint. |
| Trading | Trading · 策略詳情 | trading-strategy-detail | Reusable server/strategy drill-down using generic trading strategy recording rules. |
| Trading | Trading · 策略總覽 | trading-strategy-fleet | One row per strategy with PnL first, exact process state, telemetry freshness, active shadow alerts, and detail navigation. |

Match the title and UID in this table to each [provisioned JSON file](../grafana/dashboards/).

**Hosts on `monitoring-prod`:** its `node-exporter` runs in a container, not on the host network, because `network_mode: host` would bind port 9100 on the host. `node_network_*` therefore shows only the container's `eth0` and `lo`. The 33 network panels, such as `網路流量`, `Sockstat` and `Netstat`, describe the container, so the host looks almost idle there. No alert rule uses these metrics. The count comes from a local Compose stack and has not been checked on EC2.
