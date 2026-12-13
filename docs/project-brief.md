# SkyEye

## 目標

提供一套無公開 ingestion port 的集中式監控平台，讓多臺產品主機能將 metrics 與已 scrub 的 logs 安全送到中央端，在 Grafana 統一查看，並由 Alertmanager 將需要處理的事件送到 Telegram。

## 架構 / 技術棧

- 中央端：Docker Compose、Prometheus 2.54、Loki 3.1、Grafana 12.4.15（digest pin + unified storage opt-in）、Alertmanager 0.34.2、Blackbox Exporter、Node Exporter 1.12（`monitoring-host` job）、Pool Status Exporter（`pool-status` job）、Cloudflare Tunnel。
- 遠端主機：Grafana Alloy（Linux、macOS 與 Windows PowerShell 安裝器）；metrics 經 Prometheus remote write，logs 經 Loki push API。
- 儲存：Prometheus TSDB 與 Grafana SQLite 位於 EBS，Loki chunks 位於 S3。
- 存取：Grafana 經 Cloudflare Access，並直接驗證 `Cf-Access-Jwt-Assertion` JWT；agent 使用 Cloudflare Access Service Token。
- 設定與 dashboard 全部以 Git 管理，Grafana dashboard 使用檔案 provisioning。

## 目前狀態

- 中央版本以 [Compose](../docker-compose.yml) 與 [Prometheus scrape jobs](../prometheus/prometheus.yml) 為準。要判斷某台主機已套用哪個 commit，在該 checkout 用 `scripts/central-deploy --status` 核對。Grafana 與 Alertmanager 升級另有[操作程序](../runbooks/README.md#procedures)。
- 2026-12-02 的紀錄列出 runner pool 已完成 shadow 觀察並測過 Telegram 路由。Git 內四條規則已升級，另七條保留 shadow。同次觀察發現外部死人開關尚缺 webhook 網址；接通後須以外部收到 ping 為驗收。[工作記錄](work-log.md)；[runner pool runbook](../runbooks/runner-pool-offline.md)；[watchdog runbook](../runbooks/skyeye-watchdog.md)。
- 通知由 Alertmanager 先判斷 watchdog 與 shadow。High 告警只送 Telegram；D14（2026-12-13）已決定不補 email。休眠的 `email-high` 路由仍在設定裡（只收 High 且 `notification_mode="page"`，目前規則沒有這個組合，SMTP 仍是 placeholder），不會收到告警也不會寄信，待 D19 一併移除。
- 備份：2026-11-03 的盤點記錄連續 59 天上傳成功，當時尚無 production 還原紀錄。新版腳本只在本機 Colima 演練過，其中 `aws` 是 fake，真實 S3 未驗證。
- Mac mini `server_id` 更名已於 2026-11-01 完成。時窗 13:31:29Z–15:31:29Z 排除於 Trading shadow/canary 證據之外，紀錄見[更名與執行紀錄](archive/trading-serverid-cutover-macmini-m2.md#執行紀錄)。
- 中央監控棧、Cloudflare ingress、Telegram routing、host/app/business rules 與多個產品 dashboard 已投入使用。
- Linux/Ubuntu Alloy installer（`agents/alloy/setup.sh`）已支援 journald、node metrics、application `/metrics`，以及共用主機 `APP_METRICS_PRODUCT_MAP`、`APP_METRICS_BEARER_TOKEN_<PRODUCT>` 與 `--render-only`；Windows 主機由 `agents/alloy/windows/` PowerShell 安裝器納管（`job="integrations/windows"`）。
- Trading inventory 以 [trading-targets.yml](../prometheus/rules/trading-targets.yml) 為準。2026-11-27 已從 Git 移除舊的 PopDEX BTC target，替代 lane 的運作與交接記錄見[工作記錄](work-log.md)。`trading01` 的 `lighter-mainnet-btc-canary` 已移出 repo inventory；`ourbit-spot`（runtime instance `ourbit-spot-btc`，2026-10-08）依 operator 指示退役並移出監控名單；既有歷史資料保留，`deployment-linux-*.env.example` 保留供日後重新納入。portable read-only probe 支援雙交易所與單交易所 executor mapping；Linux 以 per-strategy systemd probe、env、metrics output 與 Loki fragment 共用單一 textfile collector，並與既有 ZenIncome Alloy pipeline 共存。Grafana 只保留可選 server/strategy 的 detail dashboard 與每策略一列的 fleet dashboard；Prometheus/Loki rules 與 alerts 均以 shadow rollout 管理。
- `macmini-m2`（production Mac mini）在 macOS Alloy 與 read-only probe 之外，另有隔離的每分鐘 P&L history builder，以變更偵測與 per-run cache 合併 authoritative completed-cycle delta；其 accumulated metrics 繼續保留，但不再提供專用的「Trading · 即時營運」dashboard。detail／fleet 採繁中版面：detail 第一列顯示損益、週期與目前餘額，下方單一監控摘要合併近 15 分鐘的四項事故與六項運行狀態；runtime contract、執行 identity binding 與 config snapshot drift 仍獨立判讀，關鍵事件與完整 scrubbed log 分層。餘額使用目前 run 最新穩定快照的 equity_now，已包含該策略所有交易所帳戶的總權益。fleet 繼續揭露 Prometheus shadow alerts 與獨立的 Loki execution incident count。
- ZenIncome 的 Loki log alerts、dashboard 與唯讀 Bitfinex 診斷腳本已納入 Git；既有 production 規則狀態需由 operator 持續觀察。
- LinkCourt 付款建立 5xx 與訂單編號 capacity/exhausted 告警已進入 shadow routing，等待 production canary review 後再決定是否升級通知。另有三條 LinkCourt 付款告警（`LinkcourtPaymentGuardHeld`、`LinkcourtPaymentNotifyUnknownOrder`、`LinkcourtInvoiceBeforeCutoff`）2026-11-03 直接上線，已同步進 `prometheus/rules/business.yml`，直接送 High。

## 重要決策

- 遠端 agent 採 Alloy 主動 push，不讓中央端直接連入產品主機。
- Grafana datasource UID 固定，dashboard JSON 是唯一持久來源。
- Loki 使用單一 `fake` tenant，以低 cardinality labels 區隔產品；高 cardinality 欄位只在 query time parse。
- Trading 歷史 P&L 只加總完整 `time`、`cycle_id`、`cycle_real_pnl_usdt` contract 的 stable completed-cycle 事件；舊資料缺欄位時不由 session cumulative P&L 反推，避免無聲低估，改由 coverage 指標明示。
- Trading telemetry alert 由中央 inventory 判斷 timestamp 缺失或凍結超過 180 秒；只有標記 `history_capable="true"` 的 target 會套用獨立的 PnL history unavailable Medium shadow alert。
- Production probe 強制使用 Trading repo 的 run manifest 與可驗證 done marker，缺少 contract 時 fail closed，不以最新 mtime 猜測 current run。
- Running manifest 的 PID、executable、instance 與 log binding 有效時，磁碟 config drift 只以 `config_snapshot_match=0` 揭露並維持 shadow binding alert，不解除既有 run 的 P&L/log 可觀測性，也不改寫 manifest 快照。
- Trading execution incident 使用高信心 `msg` allowlist，不以 `disposition=unresolved ui_submission_status=accepted` 單獨判定異常；同一 allowlist 從 generic ERROR-family rule 排除，避免日後 promotion 後重複 paging。`ERROR+N`／`FATAL+N` 仍由 generic fallback 涵蓋。
- Trading log 在來源端額外 scrub `grant_id`、`mutation_id`、`mutations` 與 `account`，且這些 execution identifiers 永不升為 Loki labels。
- Trading 原始 `tnauqquant_*` metrics 維持穩定，中央以 `trading_target_info` inventory 與 `trading_strategy_*` recording rules 提供多策略介面；alert 不再 hard-code server/strategy。
- Linux 已有 Alloy 的主機使用 config directory 加入共享 `trading-metrics.alloy` 與 per-strategy `trading-<strategy>.alloy`，重用既有 `central` receivers；singleton 遷移會先 disable 舊 probe timer、備份精確舊檔與 metrics output，且不覆寫其他產品 pipeline、不新增 ingestion port。
- Linux Trading probe timer 會在每次執行前，僅對 `TQ_RAW_LOG_GLOB` 命中的 mode-`0600` raw logs 補上 named `alloy:r--` ACL；不更改檔案內容、owner/group，也不將 Alloy 加入產品使用者群組。
- Current-run P&L 只能在同一策略列中呈現；不同 run 起始時間沒有共同 accounting window，因此 fleet 不顯示加總損益。
- Owner 已核准：TQ human foreground launch、`real_pnl_usdt` primary PNL、development/production target IDs、Trading runtime contract 修改，以及 operator-only Grafana access。
- 新增告警一律先帶 `notification_mode="shadow"`，通過 canary review 後才可移除 shadow routing。
- 2026-10-31（D14）production Mac mini 的 `server_id` 真正更名為 `macmini-m2`，不以 Grafana display mapping 處理；Dashboard 不加雙名過渡查詢。Cutover 程序見[封存手冊](archive/trading-serverid-cutover-macmini-m2.md)。原本決定舊資料留到 retention 到期，2026-11-02 改為刪除 Prometheus 的舊名資料；Loki 舊 streams 仍留到 720h retention 到期，日期早於 2026-11-02 的 S3 備份也還含舊名資料。
- 2026-11-05 原本決定 High 告警補上 email 當第二條路徑，先用休眠路由，真實 canary 通過後才啟用；2026-12-13（D14）改為 High 告警只用 Telegram、不再規劃 email，休眠 `email-high` 路由與 SMTP placeholder 暫留於設定中（不會寄信），待 D19 決定 `page` 告警送法時一併移除。2026-11-05 同日決定中央部署後，先把 `TradingCriticalSafetyState`、`TradingProcessDown`、`TradingRiskStopped` 升級為 `page`，source 先升，真實 canary 要另外核准。

## 待辦 / 下一步

- 中央或主機 rollout 前，先核對 applied SHA、實際版本與服務，再依[維運手冊](operations.md)選擇升級步驟。新版備份的 production 驗收須對實際世代完成 `fetch`、`verify` 並記錄耗時。
- 2026-11-23 已記錄 PROD02 套用一般 log scrub 與共用主機的 per-target scrape，並保留原有四個 app endpoints。同日亦核對 Trading01 與 Mac mini 已有先前版本的 probe、時間修正與 Trading scrub；後續版本依各次主機 rollout 紀錄判讀。[工作記錄](work-log.md)
- 依 [Trading 告警升級程序](../runbooks/trading-alert-promotion.md)執行 Telegram 真實 canary，再決定三條告警的通知模式（步驟 B 的 SMTP 填值因 D14 改為只用 Telegram 暫不執行）。
- 依 `prometheus/rules/trading-targets.yml` 中的 targets 觀察 shadow alerts。
- 設定 Cloudflare service token 到期通知，並在到期前完成可獨立回復的 rotation。
- 觀察 LinkCourt 付款 shadow 告警，完成 canary review 後另案決定是否啟用通知。
