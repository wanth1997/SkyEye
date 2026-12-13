## 2026-12-13 — Alertmanager 唯讀入口 am-read.wanbrain.com（WAN-1794）

**Linear：** WAN-1794

**改動摘要：** 新增 Cloudflare Tunnel ingress `am-read.wanbrain.com → alertmanager:9093`，供 ai-workflow 的 Intake（M1）以專屬 Access Service Token `skyeye-intake-read` 輪詢 `GET /api/v2/alerts`；WAF 只放行這個 method 與 path。Alertmanager 仍只綁 `127.0.0.1:9093`。Cloudflare 設定（DNS、Access、WAF、token）由 Wan 手動完成後才部署。

**修改的檔案：**
- `cloudflared/config.yml` — 在 404 catch-all 前加 am-read ingress。
- `docker-compose.yml` — cloudflared `depends_on` 加 `alertmanager`。
- `cloudflared/README.md`、`docs/operations.md` — Access／WAF／DNS 設定順序、token 只存 M1 的 0600 檔、手動部署（`up -d --no-deps --force-recreate cloudflared` 加 `central-deploy --manual-applied`）、五項上線驗證、輪替、事故復原、緊急關閉與回滾、整機重建前置檢查。
- `tests/trading/test-trading-account.sh` — 模擬 timer 改為隨每次輪詢同步推進、fake date 單調前進，移除依賴牆鐘的背景 subshell；修正 verify-all 負載下 C4 時好時壞（可用 1.8s 延遲穩定重現），產品腳本未改。
- `docs/work-log/` — 本次紀錄。

**原因/備註：** SkyEye 暫停中（D273）的例外任務，Wan 於 ai-workflow D319 A 核准。Code review R1 NOT_READY（1 BLOCKER、4 MAJOR）→ R2 NOT_READY（2 MAJOR）→ R3 READY_WITH_MINOR（C11 已修）→ R4 READY_WITH_MINOR（測試修正；C12 已修）。部署會重建 cloudflared，短暫中斷 Grafana 與 push 入口。
