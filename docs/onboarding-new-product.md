# Onboarding a new product to SkyEye

Target: new service up and visible in central Grafana in **< 30 minutes**.

This assumes the central SkyEye stack (monitoring-prod EC2) is already running and the service team has shell access to their own host.

This page is for Linux hosts. A Windows host uses a different installer, its own Access service token and its own dashboard: follow [`runbooks/windows-host-onboarding.md`](../runbooks/windows-host-onboarding.md).

## Who does what

| Role | Platform | Does |
|---|---|---|
| **SkyEye operator** (you / platform team) | SkyEye repo + Grafana | 1. Add product folder to git. 2. Provide CF Access Service Token. 3. Verify ingestion on the central side. |
| **Service team** (owns the new product's host) | Their EC2 | 1. Install Alloy agent via script. 2. (Optional) add `/metrics` endpoint to their app. 3. Verify locally. |

No Claude agent back-and-forth required after the first product. The SkyEye repo is the playbook.

## Prerequisites

Service team needs to know:
- **Product slug** — e.g., `newsvc`, `enyoung`, `checkout` (all lowercase, kebab-case if needed; becomes the `product` label)
- **Server ID** — unique string per host, e.g., `newsvc-prod`, `newsvc-staging-1`
- **systemd unit name(s)** to collect logs from, e.g., `newsvc-backend.service`
- **Cloudflare Access** — obtain the credential assigned to this host from the operator and confirm it is authorized on the intended push applications. Windows and Trading have dedicated onboarding procedures.
- **App `/metrics` port** (optional) — choose the application’s actual loopback endpoint, e.g. `localhost:2112`

## Step-by-step

### 1. SkyEye side — register the product (5 min, SkyEye operator)

Choose the product label and a stable `server_id` for the host. Metrics and logs are accepted through the existing ingestion endpoints. When adding a product dashboard, include its JSON in the product folder and deploy the reviewed commit using the [dashboard workflow](grafana-conventions.md#workflow--creating-a-new-dashboard). An empty folder alone provisions no dashboard. Check each alert’s metric and label selectors to see which rules cover the new product.

### 2. Service team side — Alloy agent (10 min)

Use the following example only on a **new, dedicated single-product Linux host**. For an already enrolled or shared host, go directly to [Shared host](#shared-host-multiple-products-on-one-machine). Start from the host’s complete existing configuration and add the new sources to its mappings before rendering. The installer replaces the managed configuration file. [Alloy setup](../agents/alloy/README.md#shared-hosts-multiple-products-on-one-machine)

On the new dedicated host:

```bash
cd /home/ubuntu
git clone https://github.com/wanth1997/SkyEye.git skyeye-agent
cd skyeye-agent

# Required env
export PRODUCT=newsvc
export SERVER_ID=newsvc-prod
export JOURNAL_MATCHES='_SYSTEMD_UNIT=newsvc-backend.service'
export LOKI_PUSH_URL=https://loki-push.wanbrain.com/loki/api/v1/push

# Optional: host metrics push (recommended — one extra env var for all of node_exporter)
export PROM_PUSH_URL=https://prom-push.wanbrain.com/api/v1/write

# Optional: app /metrics scrape (only if backend exposes it)
export APP_METRICS_TARGET=localhost:2112

# CF creds — paste from 1Password; script will prompt if unset
#   read -rs CF_ACCESS_CLIENT_SECRET; export CF_ACCESS_CLIENT_SECRET
#   export CF_ACCESS_CLIENT_ID='...'

sudo -E bash agents/alloy/setup.sh
```

Setup script installs Alloy via apt, renders config, starts systemd unit, prints verification hints.

#### Shared host (multiple products on one machine)

Use the [shared-host installation procedure](../agents/alloy/README.md#shared-hosts-multiple-products-on-one-machine) for `JOURNAL_PRODUCT_MAP`, `APP_METRICS_PRODUCT_MAP`, per-product bearer tokens and a private render preview. Preserve the other products’ entries when changing a host. `PRODUCT=services` labels host metrics while each application and journal source supplies its own product label.

### 3. (Optional) Instrument backend code — 10 min

If the backend language is in [`docs/code-patterns/`](./code-patterns/), follow that template. Otherwise skip — logs + host metrics alone already give you a useful monitoring baseline.

Currently documented:
- **Go** — [Go instrumentation](code-patterns/go.md)
- **FastAPI / Python** — [`docs/code-patterns/python-fastapi.md`](./code-patterns/python-fastapi.md)

### 4. Central verification (5 min, SkyEye operator)

In Grafana Explore (single-product host):

```
Prometheus:   up{product="$PRODUCT"}                        # should be 1
              node_memory_MemAvailable_bytes{product="$PRODUCT"}

Loki:         {product="$PRODUCT"}                          # should stream lines
```

For a shared host (e.g. Prod02 with `PRODUCT=services`, `SERVER_ID=PROD02`), filter app metrics by `server_id` and query Loki by `server_id` (not `{product="services"}`, since each journal source sets its own product label):

```
Prometheus (host):  node_memory_MemAvailable_bytes{product="services", server_id="PROD02"}
Prometheus (app):   up{product="ppclub", job="ppclub-backend", server_id="PROD02"}       # 3 targets, each == 1
                    up{product="zenincome", job="zenincome-backend", server_id="PROD02"} # 1 target, == 1

Loki:               {server_id="PROD02"}                                                 # all host logs
                    {product="ppclub", server_id="PROD02"}                               # per-product logs
```

Open the Node Exporter dashboard in Hosts and select the host’s `server_id`. Check that fresh host samples appear across two scrapes. On Windows, use the separate Windows dashboard.

## Common pitfalls

| Symptom | Cause | Fix |
|---|---|---|
| `401 Unauthorized` in alloy log | Wrong CF Access Client ID / Secret | From the checkout root, restore the host’s complete settings and assigned credentials, then run `sudo -E bash agents/alloy/setup.sh`. For a shared host use the mappings above. |
| `403 Forbidden` | Service Token exists but the Access App didn't accept it | In CF Zero Trust → Access → Applications, verify that the relevant push applications allow the credential assigned to the host |
| Logs push but metrics don't | `PROM_PUSH_URL` unset (script runs in log-only mode) | Export the var + re-run setup |
| Host metrics arrive but the app scrape is missing | App scrape is optional or labeled per target | Check `APP_METRICS_TARGET` or `APP_METRICS_PRODUCT_MAP` and query `up` by `server_id` and app job. |
| Alerts fire with wrong `product` label | Alloy `external_labels` or per-target labels not matching spec | Single-product host: verify `prometheus.remote_write.central` has `product = "$PRODUCT"` and `loki.source.journal` has `product = "$PRODUCT"`. Shared host: verify `PRODUCT=services` with `JOURNAL_PRODUCT_MAP` and `APP_METRICS_PRODUCT_MAP` setting per-product labels. |

## What you DON'T need to do per product

- No new Alertmanager receivers — High/Medium/Low receivers handle everything, group by alert and target labels from the [route tree](../alertmanager/alertmanager.yml)
- No new Prometheus rule groups — rules in `system.yml` / `app.yml` / `business.yml` key off labels (`product`, `job=~".*-backend"`)
- No new Cloudflare tunnels — one tunnel (`skyeye-monitoring-prod`) fronts the entire stack
- No new Loki tenant — `auth_enabled: false`, single `fake` tenant; `product` label partitions logs
- Match credential scope to the host and its onboarding procedure. A new service on an enrolled shared host can use its existing authorized push receivers.

## Reference

- Historical platform design: [monitoring-plan-v2.md](archive/monitoring-plan-v2.md)
- Grafana conventions: [grafana-conventions.md](./grafana-conventions.md)
- Agent setup detail: [agents/alloy/README.md](../agents/alloy/README.md)
