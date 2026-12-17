## 2026-12-18 — DoorSyncVenuePaused 改為提示（Low）

**Linear：** WAN-1893

**改動摘要：** 依 Wan 經 linkcourt manager 轉述的要求（「這個東西未來不要再發錯誤通知，改用提示就好了」），`DoorSyncVenuePaused` 的 severity 從 High 改成 Low：改走 `telegram-low`，每 24 小時彙整一次，不再立刻發送或每 30 分鐘重複；告警文字也改成提示語氣。expr、for 不變，`DoorSyncUndeliveredStale` 維持 High。

**修改的檔案：**
- `prometheus/rules/business.yml` — 調整 severity 與 annotation。
- `prometheus/rules/tests/linkcourt-door-sync-alerts.test.yml` — 預期的 label 與 annotation 改成新的值。

**原因/備註：** 以 `amtool config routes test` 確認路由到 `telegram-low`；Grafana Overview 會把它從「需處理」移到「資訊性」那張表。manager 讀過 diff。
