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
cloudflared tunnel route dns skyeye-monitoring-prod am-read.wanbrain.com
```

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

在 Cloudflare Dashboard（**Security → Security rules**）將 `skyeye-push-write-only` 的 **Status** 改為 **Disabled**。若已將 `am-read.wanbrain.com` 併入此規則且只想回滾 `am-read.wanbrain.com`，請改為只刪除該子句，勿整條停用。

## Alertmanager 唯讀入口（`am-read.wanbrain.com`）

供 `ai-workflow` 的 Intake（M1）以專屬 Service Token 輪詢 `GET https://am-read.wanbrain.com/api/v2/alerts`。`alertmanager` 容器仍只綁定 `127.0.0.1:9093`，不改 host port，也不改 `alertmanager/alertmanager.yml`。

**執行順序不可顛倒**：先由 Wan 在 Cloudflare Dashboard 完成步驟 1–4（Token → Access → WAF → DNS），**全部完成後**再在 `monitoring-prod` 部署 `cloudflared`（步驟 5），避免未加保護的 Alertmanager API 暴露。

### 1. 建立 Service Token 並存到 M1（mode `0600`）

1. 在 Cloudflare Zero Trust → **Access → Service Auth → Service Tokens → Create Service Token**：
   - **Service Token name**：`skyeye-intake-read`
   - **Service Token Duration**：建議選 `1 year`（記錄到期日，提前 2 週輪替）。
2. 點 **Generate token** 後，`CF-Access-Client-Id` 與 `CF-Access-Client-Secret` 只顯示一次：
   - 立刻存入 1Password。
   - 由 Wan 直接在 M1 寫入 Git repo 之外的 mode `0600` 檔案（以下以 `~/.config/skyeye/am-read-token.env` 為例，實際路徑配合 M1 Intake 設定）；**絕不透過 agent 對話傳遞，也不寫入 Git、issue、log 或命令列參數**。

```bash
# 在 M1 執行（bash / zsh 皆可）；輸入不回顯、不留 shell history，並以原子替換寫入 mode 0600
install -d -m 700 ~/.config/skyeye
(
  umask 077
  printf 'CF_ACCESS_CLIENT_ID: ' >&2
  IFS= read -rs id < /dev/tty
  printf '\nCF_ACCESS_CLIENT_SECRET: ' >&2
  IFS= read -rs secret < /dev/tty
  printf '\n' >&2
  [ -n "$id" ] && [ -n "$secret" ] || { echo 'aborted: empty value' >&2; exit 1; }
  tmp=$(mktemp ~/.config/skyeye/.am-read-token.XXXXXX)
  printf 'CF_ACCESS_CLIENT_ID=%s\nCF_ACCESS_CLIENT_SECRET=%s\n' "$id" "$secret" > "$tmp"
  unset id secret
  chmod 600 "$tmp"
  mv -f "$tmp" ~/.config/skyeye/am-read-token.env
)
ls -la ~/.config/skyeye/am-read-token.env   # 須為 -rw-------
```

### 2. 建立 Access Application（僅 Service Auth policy）

在 Cloudflare Zero Trust → **Access → Applications → Add an application → Self-hosted**：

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

- 依 [`docs/operations.md`](../docs/operations.md#deploy-a-cloudflared-ingress-change) 完成手動 SHA preflight 與 `git merge --ff-only "$TARGET"`。
- 執行 `sudo docker compose up -d cloudflared`（若日後僅改 `cloudflared/config.yml` 而未改 `docker-compose.yml`，因單檔 bind mount 在 `git merge` 後 inode 會改變，須改用 `sudo docker compose up -d --force-recreate cloudflared`，勿只跑 `restart`）。
- `cloudflared` 只有單一 replica，重建／重啟會**短暫中斷 `grafana.wanbrain.com`、`prom-push.wanbrain.com` 與 `loki-push.wanbrain.com` 數秒**（Alloy 會自動重試）。
- 通過下方 5 項驗證與既有入口檢查後，再執行 `scripts/central-deploy --dry-run --manual-applied "$TARGET"` 與 `scripts/central-deploy --manual-applied "$TARGET"` 記錄 SHA。

### 6. 上線驗證

在 M1（使用步驟 1 建立的 mode `0600` 檔案，透過 `curl --config -` 由 stdin 餵入 header，避免 token 出現在 `ps` 參數）：

```bash
TOKEN_FILE=~/.config/skyeye/am-read-token.env
am_curl() {
  [ -r "$TOKEN_FILE" ] || { echo "missing token file: $TOKEN_FILE" >&2; return 1; }
  (
    set -eu
    . "$TOKEN_FILE"
    : "${CF_ACCESS_CLIENT_ID:?}" "${CF_ACCESS_CLIENT_SECRET:?}"
    printf 'header = "CF-Access-Client-Id: %s"\nheader = "CF-Access-Client-Secret: %s"\n' \
      "$CF_ACCESS_CLIENT_ID" "$CF_ACCESS_CLIENT_SECRET"
  ) | curl --config - "$@"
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

在 Cloudflare Dashboard → **Security → Events** 確認測試 3–5 皆命中 `skyeye-am-read-only`（或合併後的 `skyeye-push-write-only`）且回傳為 Cloudflare 阻擋頁而非 Alertmanager 回應；若任一項回傳 `200`/`400`/`422`，立即撤銷 token 或停用入口並修正 WAF 規則。

### 7. Token 輪替、撤銷與回滾

- **輪替**：每 180 天或到期前 2 週，建立新 Service Token → 加入 `SkyEye Alertmanager read` Service Auth policy 與舊 token 短暫並存 → 更新 M1 `0600` 檔案並確認 `GET /api/v2/alerts` 回 `200` → 再移除並撤銷舊 token（Cloudflare 的 Refresh 僅延展效期不換 secret）。完整步驟見 [`docs/operations.md`](../docs/operations.md#cf-access-service-token-skyeye-intake-read)。
- **緊急撤銷**：立即在 Zero Trust → **Access → Service Auth → Service Tokens** 撤銷 `skyeye-intake-read` 並移出 Access policy，驗證 `GET /api/v2/alerts` 立刻回 `403`。
- **回滾**：若需快速關閉入口，撤銷 token／停用 Access application 或刪除 `am-read.wanbrain.com` DNS CNAME（若 WAF 採方案 B 併入 `skyeye-push-write-only`，回滾時**只刪 `am-read.wanbrain.com` 子句**，不可整條停用），再透過經審查的 revert PR 與 `sudo docker compose up -d --force-recreate cloudflared` 移除 tunnel ingress。

## 驗證

```bash
# 從外部（例如你手機 4G 網路）
curl -v https://grafana.wanbrain.com
# 應該看到 302 redirect 到 Cloudflare Access login

# 過完 Google OAuth → 應該直接進 Grafana（不顯示 Grafana login 表單）
```
