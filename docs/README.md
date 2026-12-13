# SkyEye 文件索引

查告警時先用 runbooks 的規則對照表。確認部署時，以目標主機的 applied SHA 和驗收紀錄為準。下表每份 Markdown 文件列一次，含元件旁的 README 與歷史資料。

## 專案與日常維運

| 文件 | 用途 |
|---|---|
| [專案首頁](../README.md) | 認識資料來源、中央服務、告警與主要操作入口。 |
| [專案規則](../AGENTS.md) | 查詢修改限制、資料契約與合併前驗證命令。 |
| [Claude 專案入口](../CLAUDE.md) | 將 Claude 的專案指示導向 AGENTS.md。 |
| [文件索引](README.md) | 查找本 repo 的文件、用途與封存位置。 |
| [專案概況](project-brief.md) | 查閱架構、重要決策與有日期的部署證據。 |
| [維運手冊](operations.md) | 執行中央部署、備份還原、憑證輪替與故障復原。 |
| [工作記錄](work-log.md) | 依日期查閱合併內容、驗證結果與現場紀錄。 |
| [產品上線](onboarding-new-product.md) | 接入一般服務，驗收 host、app 與日誌訊號。 |
| [Grafana 慣例](grafana-conventions.md) | 查詢 dashboard 名稱、UID、資料來源與 provisioning 流程。 |
| [Go 服務](code-patterns/go.md) | 為 Go 服務加入 runtime、HTTP 與業務觀測。 |
| [Python / FastAPI 服務](code-patterns/python-fastapi.md) | 為 FastAPI 服務加入 HTTP、業務計數器與例外監控。 |

## 元件、主機與 Trading

| 文件 | 用途 |
|---|---|
| [Linux Alloy](../agents/alloy/README.md) | 安裝與升級一般 Linux agent，設定共用主機及每個產品的 scrape 與日誌。 |
| [Trading Alloy](../agents/alloy/trading/README.md) | 安裝 Linux／macOS 唯讀 probe，增減策略 target 或既有策略的 executor。 |
| [Windows Alloy](../agents/alloy/windows/README.md) | 查 Windows 安裝器介面、設定檔與採集範圍。 |
| [Alertmanager secrets](../alertmanager/secrets/README.md) | 設定通知檔案的目錄、群組、權限與容器讀取驗證。 |
| [Cloudflare Tunnel](../cloudflared/README.md) | 建立 tunnel、DNS、Access 與寫入端點的 WAF 規則。 |
| [pool-status secrets](../pool-status/secrets/README.md) | 初始化 exporter 的本機憑證檔與 Git 排除設定。 |
| [新 Trading 主機交接](trading-new-server-handoff.md) | 交接主機識別、部署前證據、權限、安裝驗收與退役順序。 |
| [Trading producer 契約](trading-runtime-contract-agent-spec.md) | 定義 tnauqquant run manifest、done marker、binding 與跨 repo 驗收資料。 |
| [Mac mini Alloy rollout](macmini-m2-alloy-rollout.md) | Mac mini 固定 Alloy 版本、重跑安裝器及回復的操作與測試依據。 |
| [Trading01 初次 PopDEX rollout](trading01-popdex-rollout.md) | 查閱舊 BTC lane 的分階段安裝演練，供測試擷取原始命令。 |
| [Trading01 PopDEX ETH 上線](trading01-popdex-02-onboarding.md) | 驗收 popdex-02 的 binary、log glob、probe 與中央資料。 |
| [Trading01 PopDEX 多 executor 切換](trading01-popdex-multi-accounts-onboarding.md) | 查閱一次性切換、交接及退役驗收所需的證據。 |
| [Grafana 升級計畫](plans/grafana-upgrade.md) | 追溯版本選擇、離線彩排、中央部署階段與驗收條件。 |
| [PopDEX 遷移計畫](plans/popdex-multi-accounts.md) | 查閱分階段交接狀態與舊 lane 的中央、主機退場順序。 |
| [備份測試與演練](../tests/backup/README.md) | 說明測試資料、故障案例與使用模擬 S3 的本機復原演練。 |
| [Runner pool fixtures 來源](../tests/fixtures/runner-pool/SOURCE.md) | 記錄狀態契約樣本的上游版本及同步方式。 |

## 告警與操作 runbooks

| 文件 | 用途 |
|---|---|
| [告警對照表](../runbooks/README.md) | 以告警名稱查找處置手冊、嚴重度與 shadow 狀態。 |
| [Runbook 範本](../runbooks/_template.md) | 為新告警撰寫症狀、排查與恢復驗證。 |
| [Backend scrape 失敗](../runbooks/backend-down.md) | 依 instance 定位無法採集的應用程式。 |
| [5xx 與付款建單](../runbooks/high-5xx.md) | 排查整體 HTTP 錯誤率與付款路徑異常。 |
| [LinkCourt 401／429](../runbooks/linkcourt-auth-surge.md) | 區分授權失敗、流量激增與限流。 |
| [付款成功率](../runbooks/payment-zero.md) | 核對六小時付款成功比例與對帳資料。 |
| [排程心跳](../runbooks/scheduler-dead.md) | 定位未更新心跳的 job 與持鎖程序。 |
| [外部 API 與 TLS](../runbooks/external-api-down.md) | 追蹤失敗的 blackbox target 與憑證效期。 |
| [主機 CPU](../runbooks/high-cpu.md) | 找出造成 CPU 持續偏高的主機與程序。 |
| [主機磁碟](../runbooks/disk-full.md) | 定位根檔案系統用量與 snapshot 佔用。 |
| [主機 OOM](../runbooks/oom.md) | 從核心紀錄辨識被終止程序並驗收服務。 |
| [備份告警](../runbooks/backup-failed.md) | 區分上傳、manifest、回報與本機保留問題。 |
| [遠端 agents 靜默](../runbooks/all-remote-agents-silent.md) | 排查共用 Unix ingestion 路徑、tunnel 與 Access。 |
| [中央 watchdog](../runbooks/skyeye-watchdog.md) | 建立外部心跳服務、核對 ping 與執行受控中斷驗收。 |
| [Runner pool](../runbooks/runner-pool-offline.md) | 區分 host 與 exporter 故障，處理已升級和 shadow 告警。 |
| [Windows 主機上線](../runbooks/windows-host-onboarding.md) | 執行安裝、中央驗收、回復與 Windows 告警排查。 |
| [Trading 程序](../runbooks/trading-process-down.md) | 核對缺少、重複或意外出現的策略程序。 |
| [Trading 安全與執行事件](../runbooks/trading-critical-safety-state.md) | 檢查風控、binding、sidecar 與 Loki 執行事件。 |
| [Trading 遙測](../runbooks/trading-telemetry-missing.md) | 檢查 probe 時間、來源時鐘與損益歷史 builder。 |
| [Trading 告警升級](../runbooks/trading-alert-promotion.md) | 管理 shadow、silence、真實 canary 與 paging（email／SMTP 步驟因 D14 暫不執行）。 |
| [Alertmanager 升級](../runbooks/alertmanager-upgrade.md) | 執行指定版本的升級、通知驗收及回復。 |
| [Grafana 升級](../runbooks/grafana-upgrade.md) | 執行資料庫備份、migration 彩排、上線驗收及回復。 |

## 封存文件

本區保留原始需求、當時的門檻、驗收與一次性部署紀錄。現行操作請查上方對應手冊。

| 文件 | 保留用途 |
|---|---|
| [平台建置計畫 v2](archive/monitoring-plan-v2.md) | 追溯初版平台拓撲、成本與選型決策。 |
| [2026-10-29 文件對帳](archive/documentation-status-audit-20261029.md) | 查當時的稽核基準、落差與尚缺證據。 |
| [PPClub Phase 2C](archive/phase-2c-ppclub-changes.md) | 查最初的 FastAPI metrics 接入設計。 |
| [PPClub Phase 2D](archive/phase-2d-ppclub-business-counters.md) | 查第一版付款、排程與外部 API counters 的埋點。 |
| [ZenIncome metrics patch](archive/zenincome-metrics-patch.md) | 追溯原始 Go runtime `/metrics` 接入方案。 |
| [Trading 初版開發計畫](archive/trading-monitoring-development-plan.md) | 查原始 probe、跨主機契約與驗收設計。 |
| [跨 run 損益計畫](archive/trading-accumulated-pnl-development-plan.md) | 查累計已實現損益的事件契約與歷史建置方式。 |
| [Trading dashboard 可讀性計畫](archive/trading-dashboard-health-readability-development-plan.md) | 查健康狀態、事故與損益畫面的早期需求。 |
| [Mac mini 更名紀錄](archive/trading-serverid-cutover-macmini-m2.md) | 查 server_id 切換時窗、舊資料處置與證據排除區間。 |
| [Trading01 多策略設計](archive/superpowers/specs/2026-08-27-trading01-multi-strategy-monitoring-design.md) | 查多策略隔離、Linux 共存與 dashboard 設計依據。 |
| [Trading01 多策略實作清單](archive/superpowers/plans/2026-08-27-trading01-multi-strategy-monitoring.md) | 查多策略改造的工作順序與驗收項目。 |
| [摘要與餘額設計](archive/superpowers/specs/2026-09-13-trading-dashboard-summary-balance-design.md) | 查合併摘要與總餘額的顯示語意。 |
| [摘要與餘額實作清單](archive/superpowers/plans/2026-09-13-trading-dashboard-summary-balance.md) | 查詳情面板改版時的實作與驗收項目。 |
| [日誌排序與刷新清單](archive/superpowers/plans/2026-09-13-trading-log-order-refresh.md) | 查 Trading 日誌顯示順序與刷新調整。 |
| [Trading 行動版摘要清單](archive/superpowers/plans/2026-09-13-trading-mobile-summary.md) | 查窄螢幕摘要面板的原始排版與查詢需求。 |
