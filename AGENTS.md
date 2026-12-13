# SkyEye

## 專案是什麼

SkyEye 是 wanbrain 各產品共用的自架監控平台。它集中接收遠端主機的 metrics 與已去識別化 logs，透過 Grafana 顯示，並由 Alertmanager 將告警送往 Telegram。High 告警只走 Telegram、不再規劃 email；`email-high` 休眠路由仍在設定裡但不會收到告警，待 D19 一併移除。

## 架構速覽

- 中央端以 Docker Compose 執行 Prometheus、Loki、Grafana、Alertmanager、Blackbox Exporter、Node Exporter（`monitoring-host` job）、Pool Status Exporter（`pool-status` job）與 Cloudflare Tunnel。
- 被監控主機執行 Grafana Alloy，透過 Cloudflare Access Service Token 將 metrics remote-write 到 Prometheus、將 logs push 到 Loki。
- Windows 主機用 `agents/alloy/windows/` 的 PowerShell 安裝器，每台有自己專屬的 Access token（檔案在 `C:\ProgramData\SkyEye\secrets\`），series 是 `job="integrations/windows"`。流程見 `runbooks/windows-host-onboarding.md`。
- Prometheus rules 位於 `prometheus/rules/`；Loki ruler 目前使用單一 tenant directory `/loki/rules/fake/`。
- Grafana dashboard 由 `grafana/dashboards/` 的 JSON provisioning，datasource UID 固定為 `prometheus`、`loki`、`alertmanager`。
- 一般 High 告警只送 Telegram。帶有 `notification_mode="shadow"` 的告警會進入 `shadow-null`。D14（2026-12-13）決定只用 Telegram，不補 email；`email-high` 休眠路由仍在設定裡但不會收到告警（只收 `notification_mode="page"`，目前沒有這種告警，`alertmanager.yml` 的 SMTP 也還是 `example.invalid` placeholder，不會寄信），待 D19 一併移除（Trading 升級與 canary 流程見 `runbooks/trading-alert-promotion.md`）。外部死人開關 `SkyEyeWatchdog` 另走獨立 `deadman-external` webhook（`runbooks/skyeye-watchdog.md`）。
- 新告警必須先用 shadow routing 驗證，不能未經 canary 直接 paging。

## 驗證命令

`scripts/verify-all` 是 merge gate，merge 前必須通過。Repo 沒有 CI，這是唯一的整合檢查。它跑下列全部檢查、`alloy validate`、`plutil -lint`、`lokitool rules lint` 與 `tests/` 內所有 suite，不需要 secrets，不連 production，也不發通知。

```bash
scripts/verify-all          # 全部通過才 rc=0；suite 印出 SKIP 也算失敗
scripts/verify-all --list   # 只列出會跑的 suite 與 rule test
```

缺任何工具都會在第一步之前停下，完整清單見 `scripts/verify-all` 的 `REQUIRED_TOOLS`。比較容易缺的是：

- `rg`：必須是 PATH 上的執行檔，shell function 不算。
- `lokitool`：版本必須等於 `docker-compose.yml` 釘的 `grafana/loki`，目前是 3.1.1。
- `alloy`（要有 `validate` 子命令）、可連線的 Docker daemon 與 compose plugin。
- `pwsh`（PowerShell 7，`brew install powershell`）：Windows 安裝器的 render 與測試用。
- `plutil`、`ioreg`：只有 macOS 有，所以這個 gate 目前只能在 macOS 跑。

開發中只想跑單項時：

```bash
docker compose config --quiet
docker run --rm -v "$PWD/prometheus:/etc/prometheus:ro" --entrypoint /bin/promtool \
  prom/prometheus:v2.54.1 check config /etc/prometheus/prometheus.yml
docker run --rm -v "$PWD/prometheus:/etc/prometheus:ro" --entrypoint sh \
  prom/prometheus:v2.54.1 -c 'promtool test rules /etc/prometheus/rules/tests/*.yml'
docker run --rm -v "$PWD/alertmanager:/etc/alertmanager:ro" --tmpfs /etc/alertmanager/secrets \
  --entrypoint /bin/amtool prom/alertmanager:v0.34.2 \
  check-config /etc/alertmanager/alertmanager.yml
find grafana/dashboards -name '*.json' -exec jq empty {} +
```

單獨跑 `lokitool rules lint` 時要加 `--dry-run`，否則它會直接改寫規則檔。

## 專案特有規則與禁忌

- 不得更改既有 Grafana datasource UID；dashboard 與 bookmark 將其視為穩定介面。
- Dashboard 的持久來源是 Git 中的 JSON；Grafana UI 內未 export 的修改會被 provisioning 覆蓋。
- 不得將 Cloudflare、Telegram、SMTP 或 Grafana secret 寫入 Git；agent template 只能引用環境變數。
- Logs 必須在離開來源主機前完成敏感資訊 scrub；不得把本機絕對路徑、訂單 ID 或 client action ID 做成 Loki labels。
- 遠端 agent 必須主動 push；中央 Prometheus 不對產品主機開放 scrape port。
- Trading 類告警的 duplicate process、risk halt 與 telemetry missing 屬高風險狀態，規則必須先經 shadow 與 canary 驗證。
- Trading target（單一 server 上的單一 strategy）的增減一律用 `scripts/trading-target add|remove`（repo）、`agents/alloy/trading/setup-linux.sh add|retire`（host）與 `scripts/central-deploy`（central），流程見 `agents/alloy/trading/README.md`；不得手改 `trading-targets.yml` 或在測試中寫死 target 名單。`prometheus/rules/tests/fixtures/trading-targets.yml` 是 rule 語意 fixture，增減 target 時不修改。已安裝 Linux 策略內增減帳號（executor）則直接用 `scripts/trading-account add|remove|list`（主機端 `agents/alloy/trading/setup-linux.sh account`），僅原子更新 instance env，不需更動 repo、重載 Alloy 或執行 `central-deploy`。
- Windows 安裝器（`agents/alloy/windows/*.ps1`）必須同時能在 Windows PowerShell 5.1 與 PowerShell 7 執行：純 ASCII、不提示輸入、不以參數接收憑證、不開啟 secret 檔；所有碰主機的呼叫放在 `*-SkyEyeHost*` 函式。Windows 告警的 metric 名稱必須在 `tests/fixtures/windows/` 的 inventory 或 allowlist 內。
- Linux Trading monitoring 必須以 `skyeye-trading-probe@STRATEGY`、獨立 mode-0600 env、獨立 `tnauqquant-STRATEGY.prom` 與精確 log glob 隔離；共享 textfile collector 只能在所有 templated probe 停止且 timer disabled 時改寫。Mainnet strategy 未經 operator 指示不得由監控安裝器啟動。

## 相關文件

- [文件索引](docs/README.md) — 全部文件、操作手冊與封存計畫
- `docs/project-brief.md` — 專案全貌與目前狀態
- `docs/operations.md` — 日常維運、`central-deploy`、備份還原與憑證輪替
- `runbooks/README.md` — 各告警處理與升級／上線 runbooks 索引
- `docs/work-log.md` — 工作記錄（最新在最上方）
- [平台設計（封存）](docs/archive/monitoring-plan-v2.md) — 初版平台設計與歷史決策
- `docs/onboarding-new-product.md` — 一般產品 onboarding 流程
- `runbooks/windows-host-onboarding.md` — Windows 主機上線、rollback 與告警處理
- `docs/grafana-conventions.md` — dashboard 命名與 provisioning 規則
- [Trading 建置計畫（封存）](docs/archive/trading-monitoring-development-plan.md) — 原始 Trading monitoring 設計與開發計畫；現行操作見 [Trading 安裝手冊](agents/alloy/trading/README.md)
- `docs/trading-runtime-contract-agent-spec.md` — 可直接交給 tnauqquant agent 的 runtime contract 規格
