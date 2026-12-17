# cloudflared/

## 檔案

- `config.yml` — tunnel ingress rules（進 git）
- `credentials.json` — tunnel secret（**不進 git**）

## 一次性建 tunnel 的流程

建議在**你 laptop** 執行（不在這台 EC2），步驟較安全、介面較清楚。

### 1. 裝 cloudflared

```bash
# macOS
brew install cloudflared

# Linux
curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb -o cloudflared.deb
sudo dpkg -i cloudflared.deb
```

### 2. 登入

```bash
cloudflared login
# 會開瀏覽器 → 選 wanbrain.com zone → 授權
# 成功會把 cert.pem 存到 ~/.cloudflared/
```

### 3. 建 tunnel

```bash
cloudflared tunnel create skyeye-monitoring-prod
# 輸出會顯示：
#   Tunnel credentials written to ~/.cloudflared/<UUID>.json
#   Created tunnel skyeye-monitoring-prod with id <UUID>
```

### 4. 建 DNS CNAME（一次一個）

```bash
cloudflared tunnel route dns skyeye-monitoring-prod grafana.wanbrain.com
cloudflared tunnel route dns skyeye-monitoring-prod prom-push.wanbrain.com
cloudflared tunnel route dns skyeye-monitoring-prod loki-push.wanbrain.com
```

> `am-read.wanbrain.com` **不要**在這裡先建 DNS：必須先完成 Service Token、Access application 與 WAF 規則後才能建立 DNS route，請依下方 [Alertmanager 唯讀入口（`am-read.wanbrain.com`）](#alertmanager-唯讀入口am-readwanbraincom) 順序執行。

### 5. 把 credentials 搬到 server

```bash
# 從 laptop
scp ~/.cloudflared/<UUID>.json ubuntu@<monitoring-prod-ip>:/home/ubuntu/SkyEye/cloudflared/credentials.json

# 在 server
chmod 600 /home/ubuntu/SkyEye/cloudflared/credentials.json
```

### 6. 在 Cloudflare Dashboard 設 Access policy

Zero Trust → Access → Applications → **Add Application** (Self-hosted)：

| Application | Subdomain | Policy（皆不設 path） | Identity provider |
|---|---|---|---|
| SkyEye Grafana | grafana.wanbrain.com | allow email == wanth1997@gmail.com | Google |
| SkyEye Prom push | prom-push.wanbrain.com | `Service Token skyeye-agent-push`、`skyeye-tnauqquant-prod-1-prom-push`、`skyeye-win-runner-push` | Service Auth |
| SkyEye Loki push | loki-push.wanbrain.com | `Service Token skyeye-agent-push`、`skyeye-tnauqquant-prod-1-prom-push`、`skyeye-win-runner-push` | Service Auth |
| SkyEye Alertmanager read | am-read.wanbrain.com | `Service Token skyeye-intake-read`（僅 Service Auth，不加瀏覽器登入或 push tokens） | Service Auth |

#### Service Tokens（帳號現況）

以下僅記錄名稱、用途與狀態；**絕不將 secret、client ID、account ID 或 AUD 值寫入 Git**。

| Token 名稱 | 用途 | 狀態 |
|---|---|---|
| `skyeye-tnauqquant-prod-1` | tnauqquant prod-1 push | 使用中（到期 2028-08-10） |
| `skyeye-agent-push-win-runner` | Windows host push | 使用中 |
| `Skyeye token` | SkyEye push | 使用中 |
| `skyeye-agent-push` | SkyEye push | Not Seen Yet |
| `skyeye-intake-read` | ai-workflow Intake（M1）唯讀輪詢 `am-read.wanbrain.com` | 待 Wan 手動建立（見下方段落） |
| `learnerllm-agent` | 非 SkyEye（同帳號） | 最後使用 2026-02-23 |

Grafana 不信任任何 email header，只接受 Access 簽發的 JWT（`Cf-Access-Jwt-Assertion`），而且要同時符合 `SkyEye Grafana` 的 AUD tag 與 team domain `wanbrain.cloudflareaccess.com`。這兩個值寫在 `docker-compose.yml` 的 `GF_AUTH_JWT_EXPECT_CLAIMS` 與 `GF_AUTH_JWT_JWK_SET_URL`。它們不是 secret，每個登入中的瀏覽器都拿得到。

- `grafana.wanbrain.com` 只能由這一個 application 涵蓋，destination 不設 path。Grafana 只接受一個 AUD，另外建 path 專用的 application 時，那些路徑的登入會失敗。
- **絕不要刪除並重建 `SkyEye Grafana` application**：重建會產生新的 AUD，而 `docker-compose.yml` 已固定原本的 AUD，直接重建會讓所有人都被擋在外面（若非重建不可，必須先更新 `docker-compose.yml`）。
- Session Duration 設定在 `SkyEye Grafana` 這個 application 上。
- 登入失敗的判讀、rollback 與救回步驟見 [`docs/operations.md`](../docs/operations.md#grafana-sign-in-cloudflare-access-jwt)。

## WAF rule

`prom-push.wanbrain.com` 與 `loki-push.wanbrain.com` 的 Access policy 不設 path 條件，改以 Cloudflare WAF custom rule 限制為 write-only：

- **位置**：`wanbrain.com` zone（Free plan）→ **Security → Security rules**
- **規則名稱**：`skyeye-push-write-only`（Action：`Block`，排在 `whoop-security` 之後，2026-11-19 約 07:37Z 啟用）
- **允許範圍**：僅放行 `POST prom-push.wanbrain.com/api/v1/write` 與 `POST loki-push.wanbrain.com/loki/api/v1/push`；這兩個 host 的其他 HTTP method 或 path 一律攔截。

Expression：

```text
(http.host eq "prom-push.wanbrain.com" and not (http.request.method eq "POST" and http.request.uri.path eq "/api/v1/write"))
or
(http.host eq "loki-push.wanbrain.com" and not (http.request.method eq "POST" and http.request.uri.path eq "/loki/api/v1/push"))
```

### 驗證方式

```bash
# 1. GET → 應回傳 Cloudflare WAF block page（403）
curl -i https://prom-push.wanbrain.com/
curl -i https://loki-push.wanbrain.com/

# 2. POST write path 但不帶 token → 應通過 WAF、被 Cloudflare Access 擋下（403）
curl -i -X POST https://prom-push.wanbrain.com/api/v1/write
curl -i -X POST https://loki-push.wanbrain.com/loki/api/v1/push
```

3. 帶合法 service token 的 agent 應持續回傳 `204`，在 Grafana / Prometheus 確認各遠端 agent freshness 正常更新。

### Rollback

- **尚未合併 `am-read.wanbrain.com`（`skyeye-push-write-only` 僅涵蓋兩個 push host）**：在 Cloudflare Dashboard（**Security → Security rules**）將 `skyeye-push-write-only` 的 **Status** 改為 **Disabled**。
- **已將 `am-read.wanbrain.com` 併入同一條共用規則時，絕不可停用整條規則**：
  - **只回滾 push 規則**：僅移除要回滾的 `prom-push.wanbrain.com`／`loki-push.wanbrain.com` 子句，**保留 `am-read.wanbrain.com` 子句**並維持規則為 **Enabled**（Action：`Block`），避免合法 Intake token 可呼叫 Alertmanager 寫入 API。
  - **只回滾 `am-read.wanbrain.com`**：**不可在入口仍開啟時先移除 `am-read.wanbrain.com` 子句**；先依下方 [Token 輪替、撤銷與回滾](#7-token-輪替撤銷與回滾) 停用／撤銷 Intake token、移除 DNS 與 ingress 並**確認 `am-read.wanbrain.com` 已不可達**後，才移除 `am-read.wanbrain.com` 子句並**保留兩個 push 子句**（維持規則啟用）。

## Alertmanager 唯讀入口（`am-read.wanbrain.com`）

供 `ai-workflow` 的 Intake（M1）以專屬 Service Token 輪詢 `GET https://am-read.wanbrain.com/api/v2/alerts`。`alertmanager` 容器仍只綁定 `127.0.0.1:9093`，不改 host port，也不改 `alertmanager/alertmanager.yml`。

**執行順序不可顛倒**：先由 Wan 在 Cloudflare Dashboard 完成步驟 1–4（Token → Access → WAF → DNS），**全部完成後**再在 `monitoring-prod` 部署 `cloudflared`（步驟 5），避免未加保護的 Alertmanager API 暴露。

### 1. 建立 Service Token 並存到 M1（mode `0600`）

1. 在 Cloudflare Zero Trust → **Access controls → Service credentials → Service Tokens → Create Service Token**：
   - **Service Token name**：`skyeye-intake-read`
   - **Service Token Duration**：建議選 `1 year`（外部行事曆／提醒**僅記錄 token 名稱與到期日**，不記錄憑證值，提前 2 週輪替）。
2. 點 **Generate token** 後，`CF-Access-Client-Id` 與 `CF-Access-Client-Secret` 只顯示一次：
   - **這顆 token 只存放在 M1 本機的 mode `0600` 檔案，不另存 1Password 或其他副本**（若遺失，直接在 Cloudflare 重新產生／輪替憑證）。
   - 由 Wan 直接在 M1 寫入 Git repo 之外的 `~/.config/intake/.env`（目錄 `0700`、檔案 `0600`，變數為 `SKYEYE_CF_CLIENT_ID` 與 `SKYEYE_CF_CLIENT_SECRET`）；該檔也包含 M1 Intake 的其他設定，下方指令會保留其餘各行並只原子替換這兩行。**絕不透過 agent 對話傳遞，也不寫入 Git、issue、log 或命令列參數**。

```bash
# 在 M1 執行（bash / zsh 皆可）；輸入不回顯、不留 shell history，
# 只替換 SKYEYE_CF_CLIENT_ID / SKYEYE_CF_CLIENT_SECRET 兩行、保留檔案其他內容，並以原子替換寫入 mode 0600
install -d -m 700 ~/.config/intake
# 僅限「正常輪替」時先以硬連結暫留舊 0600 檔，供切換失敗還原與撤銷後驗證 403；
# 初次建立或「疑似外洩／緊急撤銷後重建」請跳過此行，絕不保留或還原外洩憑證：
# ln -f ~/.config/intake/.env ~/.config/intake/.env.prev
(
  set -eu
  umask 077
  env_file=~/.config/intake/.env
  printf 'SKYEYE_CF_CLIENT_ID: ' >&2
  IFS= read -rs id < /dev/tty
  printf '\nSKYEYE_CF_CLIENT_SECRET: ' >&2
  IFS= read -rs secret < /dev/tty
  printf '\n' >&2
  [ -n "$id" ] && [ -n "$secret" ] || { echo 'aborted: empty value' >&2; exit 1; }
  tmp=$(mktemp ~/.config/intake/.env.XXXXXX)
  trap 'rm -f "$tmp"' EXIT
  if [ -f "$env_file" ]; then
    rc=0
    grep -Ev '^SKYEYE_CF_CLIENT_(ID|SECRET)=' "$env_file" > "$tmp" || rc=$?
    [ "$rc" -le 1 ] || exit "$rc"
  fi
  printf 'SKYEYE_CF_CLIENT_ID=%s\nSKYEYE_CF_CLIENT_SECRET=%s\n' "$id" "$secret" >> "$tmp"
  unset id secret
  chmod 600 "$tmp"
  mv -f "$tmp" "$env_file"
  trap - EXIT
)
ls -la ~/.config/intake/.env   # 須為 -rw-------
```

### 2. 建立 Access Application（僅 Service Auth policy）

在 Cloudflare Zero Trust → **Access controls → Applications → Add an application → Self-hosted**：

- **Application name**：`SkyEye Alertmanager read`
- **Application domain**：`am-read.wanbrain.com`（**不設 path**）
- **Policies**：只建立一條 policy（例如 `allow-skyeye-intake-read`）：
  - **Action**：`Service Auth`（**僅設 Service Auth**，不要加 `Allow`、Google SSO 或 One-time PIN，確保未帶 token 直接回 `403` 而非 `302` 導向登入頁）
  - **Include → Service Token**：僅選 `skyeye-intake-read`
- **權限隔離**：不要把 push tokens 加進 `SkyEye Alertmanager read`，也不要把 `skyeye-intake-read` 加進 `SkyEye Prom push` 或 `SkyEye Loki push`。

### 3. 設定 WAF 規則（只放行 `GET /api/v2/alerts`）

位置：`wanbrain.com` zone（Free plan）→ **Security → Security rules**。

- **方案 A（優先，Free plan 5 條 custom rule 額度還有剩時）**：建立獨立規則 `skyeye-am-read-only`，Action：`Block`（排在 `whoop-security` 之後），Expression：

```text
(http.host eq "am-read.wanbrain.com" and not (http.request.method eq "GET" and http.request.uri.path eq "/api/v2/alerts"))
```

- **方案 B（Free plan 規則數不夠時）**：併入既有的 `skyeye-push-write-only`（維持 Action：`Block`、排在 `whoop-security` 之後），將 Expression 改為：

```text
(http.host eq "prom-push.wanbrain.com" and not (http.request.method eq "POST" and http.request.uri.path eq "/api/v1/write"))
or
(http.host eq "loki-push.wanbrain.com" and not (http.request.method eq "POST" and http.request.uri.path eq "/loki/api/v1/push"))
or
(http.host eq "am-read.wanbrain.com" and not (http.request.method eq "GET" and http.request.uri.path eq "/api/v2/alerts"))
```

說明：`http.request.uri.path` 不含 query string，因此帶篩選參數的 `GET /api/v2/alerts?...` 仍可通過；所有非 `GET`（含 `POST /api/v2/alerts`、`POST /api/v2/silences`）及其他路徑（含 `GET /api/v2/status`、`/api/v2/alerts/`、`/`）一律在邊緣被 WAF 攔截（`403`）。

### 4. 建立 DNS route

確認步驟 1–3 已啟用後，在已登入 `cloudflared` 的 laptop 執行：

```bash
cloudflared tunnel route dns skyeye-monitoring-prod am-read.wanbrain.com
```

在 Cloudflare Dashboard → `wanbrain.com` → **DNS → Records** 確認 `am-read` 為 **Proxied**（橘色雲朵），才會經過 WAF 與 Access。

### 5. 部署到 `monitoring-prod`

**等步驟 1–4 全部完成後再部署。** `cloudflared/config.yml` 與 `docker-compose.yml` 皆屬 `scripts/central-deploy` 的手動路徑（不會自動套用）：

- 依 [`docs/operations.md`](../docs/operations.md#deploy-a-cloudflared-ingress-change) 完成手動 SHA preflight 與 `git merge --ff-only "$TARGET"`，並先確認依賴服務（`grafana`、`prometheus`、`loki`、`alertmanager`）已在執行。
- `depends_on` 不會改變 Docker Compose 的 service config hash，且 `./cloudflared/config.yml` 是單檔 bind mount（`git merge` 後 inode 會改變），因此一般 `docker compose up -d cloudflared` 或 `restart` 都不會重建容器或掛載新設定；本次與後續 `cloudflared/config.yml` 變更一律執行 `sudo docker compose up -d --no-deps --force-recreate cloudflared`（`--no-deps` 避免一併重建依賴容器）。
- `cloudflared` 只有單一 replica，重建會**短暫中斷 `grafana.wanbrain.com`、`prom-push.wanbrain.com` 與 `loki-push.wanbrain.com` 數秒**（Alloy 會自動重試）。
- 確認新入口（下方 5 項驗證）與既有入口（`grafana.wanbrain.com`、`prom-push.wanbrain.com`、`loki-push.wanbrain.com`）皆正常後，再執行 `scripts/central-deploy --dry-run --manual-applied "$TARGET"` 與 `scripts/central-deploy --manual-applied "$TARGET"` 記錄 SHA。

### 6. 上線驗證

在 M1（從步驟 1 的 `~/.config/intake/.env` 只取出 `SKYEYE_CF_CLIENT_ID` 與 `SKYEYE_CF_CLIENT_SECRET` 兩行，不 source 整個檔案，再透過 `curl --config -` 由 stdin 餵入 header，避免 token 出現在 `ps` 參數）：

```bash
TOKEN_FILE=~/.config/intake/.env
am_curl() {
  [ -r "$TOKEN_FILE" ] || { echo "missing token file: $TOKEN_FILE" >&2; return 1; }
  (
    set -eu
    unset SKYEYE_CF_CLIENT_ID SKYEYE_CF_CLIENT_SECRET
    eval "$(grep -E '^SKYEYE_CF_CLIENT_(ID|SECRET)=' "$TOKEN_FILE")"
    : "${SKYEYE_CF_CLIENT_ID:?}" "${SKYEYE_CF_CLIENT_SECRET:?}"
    printf 'header = "CF-Access-Client-Id: %s"\nheader = "CF-Access-Client-Secret: %s"\n' \
      "$SKYEYE_CF_CLIENT_ID" "$SKYEYE_CF_CLIENT_SECRET" | curl --config - "$@"
  )
}

# 1. 帶 token GET /api/v2/alerts → 200，且為合法 JSON array
am_curl -sS -w '\nHTTP %{http_code}\n' https://am-read.wanbrain.com/api/v2/alerts | tail -n 1
am_curl -fsS https://am-read.wanbrain.com/api/v2/alerts | jq -e 'type == "array"'

# 2. 不帶 token GET /api/v2/alerts → 403（被 Cloudflare Access 擋下，不得為 302 或 200）
curl -i -sS https://am-read.wanbrain.com/api/v2/alerts | head -n 20

# 3. 帶 token POST /api/v2/silences → 403（被 WAF 擋下）
am_curl -i -sS -X POST -H 'Content-Type: application/json' -d '{}' \
  https://am-read.wanbrain.com/api/v2/silences | head -n 20

# 4. 帶 token POST /api/v2/alerts → 403（被 WAF 擋下）
am_curl -i -sS -X POST -H 'Content-Type: application/json' -d '[]' \
  https://am-read.wanbrain.com/api/v2/alerts | head -n 20

# 5. 帶 token GET /api/v2/status → 403（被 WAF 擋下）
am_curl -i -sS https://am-read.wanbrain.com/api/v2/status | head -n 20
```

在 Cloudflare Dashboard → **Security → Events** 確認測試 3–5 皆命中 `skyeye-am-read-only`（或合併後的 `skyeye-push-write-only`）且回傳為 Cloudflare 阻擋頁而非 Alertmanager 回應；若任一項回傳 `200`/`400`/`422`，立即依下方緊急關閉順序處理（**保留 Access application、絕不停用 Access**；先停用／撤銷所有 Intake token，必要時對 `am-read.wanbrain.com` 全主機加 WAF Block—若採方案 B 規則數已滿，則將共用規則內的 `am-read.wanbrain.com` 子句改為 `http.host eq "am-read.wanbrain.com"`—驗證帶舊 token 與不帶 token 都回 `403` 後再修正 WAF 規則）。

入口驗證通過後，Intake 要開始讀告警，是在 M1 的 `~/.config/intake/.env` 加上 `SKYEYE_ALERTS_URL=https://am-read.wanbrain.com/api/v2/alerts`（非秘密）；這一步由 `ai-workflow` 的 Intake 負責。

### 7. Token 輪替、撤銷與回滾

- **正常輪替（本專案採雙 token 並存做法）**：每 180 天或到期前 2 週執行（外部提醒僅記 token 名稱與到期日，不存憑證值）。Cloudflare 的 **Refresh** 僅延展效期不換 secret，平台也支援保留 Client ID 的 **Rotate secret**；本專案採用雙 token 並存輪替以達零中斷與可回滾：
  1. 在 Zero Trust → **Access controls → Service credentials → Service Tokens** 建立新 token，加入 `allow-skyeye-intake-read` 與舊 token 短暫並存。
  2. 在 M1 同一個 `0700` 目錄先以硬連結暫留舊 `0600` 檔（`ln -f ~/.config/intake/.env ~/.config/intake/.env.prev`），再以步驟 1 的原子流程只替換 `~/.config/intake/.env` 裡的 `SKYEYE_CF_CLIENT_ID` 與 `SKYEYE_CF_CLIENT_SECRET`（保留檔案其他內容，不存 1Password）。若切換失敗，執行 `mv -f ~/.config/intake/.env.prev ~/.config/intake/.env` 還原仍有效的舊設定並重載 Intake。
  3. 確認手動 `GET /api/v2/alerts` 回 `200` **且 M1 Intake 實際輪詢已改用新 token** 後，自 policy 移出並 Disable／Revoke 舊 token，以 `TOKEN_FILE=~/.config/intake/.env.prev am_curl ...` 驗證舊 token 回 `403`，隨即 `rm -f ~/.config/intake/.env.prev` 刪除舊檔。完整步驟見 [`docs/operations.md`](../docs/operations.md#cf-access-service-token-skyeye-intake-read)。
- **緊急關閉／撤銷（疑似外洩或 WAF 失效）**：
  1. **保留 `SkyEye Alertmanager read` Access application（絕不要停用或刪除 Access）**；DNS 與 ingress 仍存在時移除 Access 會開放匿名存取。
  2. 在 Zero Trust → **Access controls → Service credentials → Service Tokens** 立即 **Disable** 或 **Revoke** 所有仍獲授權的 Intake token，並自 `allow-skyeye-intake-read` policy 移除。
  3. 必要時（例如 WAF 失效或急需全面阻斷）以 WAF 對整個主機全面 Block（獨立規則設 `http.host eq "am-read.wanbrain.com"`、Action：`Block`；若採方案 B 規則數已滿，直接將共用規則內的 `am-read.wanbrain.com` 子句改為 `http.host eq "am-read.wanbrain.com"`）。
  4. **驗證帶舊 token 與不帶 token 請求 `GET https://am-read.wanbrain.com/api/v2/alerts` 均回 `403`**，隨後在 M1 從 `~/.config/intake/.env` 原子移除 `SKYEYE_CF_CLIENT_ID` 與 `SKYEYE_CF_CLIENT_SECRET` 兩行（保留檔案其他 Intake 設定與 mode `0600`，**不可整檔刪除 `~/.config/intake/.env`**），並刪除暫留檔（`rm -f ~/.config/intake/.env.prev`）；**疑似外洩時絕不可保留或還原舊憑證**。完整清除指令見 [`docs/operations.md`](../docs/operations.md#cf-access-service-token-skyeye-intake-read)。
- **事故復原（緊急關閉後恢復服務，與正常輪替分開）**：確認舊 token 已全數撤銷且 `allow-skyeye-intake-read` 僅授權新建的替代 token、M1 已將新 token 寫入 `~/.config/intake/.env`（mode `0600`）後，**先確保唯讀 WAF 規則已啟用且生效，再解除額外的全主機 Block**（若採方案 B 合併規則，直接將 `am-read.wanbrain.com` 子句改回唯讀條件並保留兩個 push 子句），最後重跑步驟 6 全部 5 項驗證並確認 M1 Intake 實際輪詢恢復成功。詳見 [`docs/operations.md`](../docs/operations.md#cf-access-service-token-skyeye-intake-read)。
- **完整回滾／退役入口**：先完成上方緊急關閉並確認均被拒後，移除 `am-read.wanbrain.com` DNS CNAME 並合併經審查的 revert PR（移除 `cloudflared/config.yml` ingress 與 `docker-compose.yml` 變更）。在 `monitoring-prod` 依 [`docs/operations.md`](../docs/operations.md#manual-deployment-of-a-reviewed-sha) 以 revert merge SHA 設定 `TARGET`、完成 preflight 並執行 `git merge --ff-only "$TARGET"`，確認依賴服務都在執行後跑 `sudo docker compose up -d --no-deps --force-recreate cloudflared`、驗證既有入口並以 `scripts/central-deploy --dry-run --manual-applied "$TARGET"` 與 `--manual-applied "$TARGET"` 記錄。**確認 `am-read.wanbrain.com` 已完全不可達後**，才清理 Access application 與 WAF 規則（獨立規則刪除 `skyeye-am-read-only`；若併入 `skyeye-push-write-only`，**只移除 `am-read.wanbrain.com` 子句並保留兩個 push 子句**，絕不整條停用）。

## 驗證

```bash
# 從外部（例如你手機 4G 網路）
curl -v https://grafana.wanbrain.com
# 應該看到 302 redirect 到 Cloudflare Access login

# 過完 Google OAuth → 應該直接進 Grafana（不顯示 Grafana login 表單）
```
