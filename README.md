# HomiPlay Web Server

HomiPlay Web Server Docker image 透過 Nginx 提供 Web UI、HTTPS 與 HTTP redirect，並啟動 HomiPlay daemon。

## Image

- Image：`ghcr.io/homiplay/homiplay-webserver`
- Recommended tag：`1.1.5`
- Floating tag：`latest`
- Platforms：`linux/amd64`、`linux/arm64`
- Visibility：Private
- Registry：GitHub Container Registry（GHCR）
- Multi-platform index digest：`sha256:7675e2ef4a08935210621e17175a818922ef72f37ea8de809ce5c373872b7d96`
- linux/amd64 manifest：`sha256:6ef9747464e5228d82feec66f7633e6dad5833a2aec3bfeebdd2530eec3b8e02`
- linux/arm64 manifest：`sha256:0c068830110975557cbdf7bd4ad2700c5f2febb9f95b1c6368cfaf84771cedc4`

Image 已包含 Web Server daemon、Nginx、entrypoint 與必要 runtime。部署機不需要另外複製 HomiPlay 原始碼或 `.deb`。

## 系統需求

- Docker Engine 與 Docker Compose plugin
- amd64 或 arm64 Linux host
- 可使用 `privileged` container，因為 HomiPlay Web Server 需要 iptables/NAT
- 部署機能連線 `ghcr.io`
- GitHub classic PAT，至少具備 `read:packages` scope
- GitHub 帳號對 private package 具有讀取權限

## 1. 登入 GHCR

在 NAS 或部署機上互動式輸入 read-only token：

~~~bash
read -s GHCR_READ_TOKEN
printf '%s' "$GHCR_READ_TOKEN" | docker login ghcr.io \
  -u <GitHub username> --password-stdin
unset GHCR_READ_TOKEN
~~~

部署機只需要 `read:packages`，不要使用或保存 `write:packages` token。不要把 token 寫入 compose file、shell script、Git history 或 log。

## 2. 拉取固定版本

支援的 Docker host 會自動選擇自身架構的 manifest：

~~~bash
docker pull ghcr.io/homiplay/homiplay-webserver:1.1.5
~~~

需要明確指定平台時：

~~~bash
docker pull --platform linux/amd64 ghcr.io/homiplay/homiplay-webserver:1.1.5
docker pull --platform linux/arm64 ghcr.io/homiplay/homiplay-webserver:1.1.5
~~~

正式部署不要只依賴 `latest`。若要固定整個 multi-platform image index，可使用 digest：

~~~bash
docker pull ghcr.io/homiplay/homiplay-webserver@sha256:7675e2ef4a08935210621e17175a818922ef72f37ea8de809ce5c373872b7d96
~~~

## 3. 使用 Docker Compose

建立或更新 `compose.yaml`：

~~~yaml
services:
  homiplay:
    image: ghcr.io/homiplay/homiplay-webserver:1.1.5
    container_name: homiplay
    restart: unless-stopped
    privileged: true
    environment:
      MGMT_PORT_HTTP: "18081"
      NGINX_PORT_HTTP: "18080"
      NGINX_PORT_HTTPS: "18443"
    ports:
      - "18080:18080"
      - "18443:18443"
    volumes:
      - homiplay-data:/var/lib/homiplay
      - homiplay-logs:/var/log/homiplay
      - homiplay-nginx-ssl:/etc/nginx/ssl

volumes:
  homiplay-data:
  homiplay-logs:
  homiplay-nginx-ssl:
~~~

啟動：

~~~bash
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=200 homiplay
~~~

Volumes 用途：

- `/var/lib/homiplay`：Web Server runtime data
- `/var/log/homiplay`：HomiPlay logs
- `/etc/nginx/ssl`：HTTPS certificate；重建 container 時應保留

不需要把 `.deb` 複製到部署機；package 已經包含在 image 中。

## 4. Port 與 HTTPS

| Port | 用途 |
| --- | --- |
| 18080 | HTTP；會 redirect 到 HTTPS |
| 18443 | HTTPS Web UI |
| 18081 | HomiPlay daemon management port，僅供 container 內 Nginx proxy |

首次啟動若 SSL volume 沒有 certificate，entrypoint 會產生 self-signed certificate。因此瀏覽器可能顯示憑證不受信任。Production 環境應使用正式 certificate，或在前方配置可信任的 reverse proxy。

不要把 18081 直接公開到外部網路。

## 5. 部署驗證

~~~bash
curl -I http://<NAS_IP>:18080/
curl -k -I https://<NAS_IP>:18443/
docker exec homiplay nginx -t
docker exec homiplay pgrep -af 'homiplay|nginx'
docker compose logs --tail=200 homiplay
~~~

預期結果：

- HTTP 18080 回傳 301，`Location` 指向 HTTPS 18443
- HTTPS 18443 回傳 200 或正常 Web UI response
- `nginx -t` 顯示 `syntax is ok` 與 `test is successful`
- process list 同時看到 HomiPlay daemon 與 Nginx
- logs 顯示 HomiPlay Web Server 與 Nginx 正常啟動
- 若 logs 顯示 iptables backend 不可用，Home Center NAT 可能無法正常運作

## 6. 升級與回滾

升級前先記錄目前版本與 digest：

~~~bash
docker image inspect ghcr.io/homiplay/homiplay-webserver:1.1.5 --format '{{.RepoDigests}}'
~~~

升級到新固定 tag 時，修改 `compose.yaml` 的 image，再執行：

~~~bash
docker compose pull
docker compose up -d
docker compose ps
~~~

若新版本異常，將 image 改回上一個已驗證的固定 tag 或 digest：

~~~bash
docker compose pull
docker compose up -d
~~~

不要用 `latest` 作為回滾依據，因為 `latest` 可能已經指向新 image。

## 安全注意事項

- GHCR private package 使用 GitHub classic PAT。
- 發布端使用 `write:packages`；部署端使用 `read:packages`。
- Token 只透過 `read -s` 互動式輸入，不要寫入檔案或命令列參數。
- 不要把 SSH private key、GitHub password、PAT、cookie 或 session token 寫入 repository。
- `privileged` container 具有較高權限；啟用前確認 NAS Docker policy、firewall 與 kernel。
- HTTPS 使用 self-signed certificate 時，請勿把忽略 TLS 驗證當成長期 production 解法。
- 版本部署優先使用 `1.1.5` 或 digest，不要只使用 `latest`。
# HomiPlay Web Server

HomiPlay Web Server Docker image，透過 Nginx 提供 Web UI、HTTPS 與 HTTP redirect，並啟動 HomiPlay daemon。

## Image

- Image：ghcr.io/homiplay/homiplay-webserver
- Recommended tag：1.1.5
- Platform：linux/amd64
- Visibility：Private
- Registry：GitHub Container Registry（GHCR）
- Published digest：sha256:56b225fc50ebbeca3c27e7ac88d7b5dc1482a673b365f74a596725f3cbc7a817

本 image 已包含 Web Server daemon、Nginx、entrypoint 與必要 runtime。部署機不需要另外複製 HomiPlay 原始碼或 .deb。

## 系統需求

- Docker Engine 與 Docker Compose plugin
- amd64 Linux host
- 可使用 privileged container，因為 HomiPlay Web Server 需要 iptables/NAT
- 能連線 ghcr.io
- GitHub classic PAT，至少具備 read:packages scope
- Private package 需要 GitHub 帳號有 package 讀取權限

若 NAS 是 arm64，這個 image 不能直接執行。請改用 amd64 NAS，或另行發布 arm64/multi-platform image。

## 1. 登入 GHCR

在 NAS 或部署機上互動式輸入 read-only token：

~~~bash
read -s GHCR_READ_TOKEN
printf '%s' "$GHCR_READ_TOKEN" | docker login ghcr.io   -u <GitHub username> --password-stdin
unset GHCR_READ_TOKEN
~~~

部署機只需要 read:packages，不要使用或保存 write:packages token。不要把 token 寫入 compose file、shell script、Git history 或 log。

## 2. 拉取固定版本

~~~bash
docker pull --platform linux/amd64   ghcr.io/homiplay/homiplay-webserver:1.1.5
~~~

正式部署不要只依賴 latest。若需要完全固定內容，可使用 digest：

~~~bash
docker pull --platform linux/amd64   ghcr.io/homiplay/homiplay-webserver@sha256:56b225fc50ebbeca3c27e7ac88d7b5dc1482a673b365f74a596725f3cbc7a817
~~~

## 3. 使用 Docker Compose

建立或更新 compose.yaml：

~~~yaml
services:
  homiplay:
    image: ghcr.io/homiplay/homiplay-webserver:1.1.5
    container_name: homiplay
    restart: unless-stopped
    privileged: true
    environment:
      MGMT_PORT_HTTP: "18081"
      NGINX_PORT_HTTP: "18080"
      NGINX_PORT_HTTPS: "18443"
    ports:
      - "18080:18080"
      - "18443:18443"
    volumes:
      - homiplay-data:/var/lib/homiplay
      - homiplay-logs:/var/log/homiplay
      - homiplay-nginx-ssl:/etc/nginx/ssl

volumes:
  homiplay-data:
  homiplay-logs:
  homiplay-nginx-ssl:
~~~

啟動：

~~~bash
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=200 homiplay
~~~

Volumes 用途：

- /var/lib/homiplay：Web Server runtime data
- /var/log/homiplay：HomiPlay logs
- /etc/nginx/ssl：HTTPS certificate；重建 container 時應保留

## 4. Port 與 HTTPS

| Port | 用途 |
| --- | --- |
| 18080 | HTTP；會 redirect 到 HTTPS |
| 18443 | HTTPS Web UI |
| 18081 | HomiPlay daemon management port，僅供 container 內 Nginx proxy |

首次啟動若 SSL volume 沒有 certificate，entrypoint 會產生 self-signed certificate。因此瀏覽器可能顯示憑證不受信任。Production 環境應使用正式 certificate，或在前方配置可信任的 reverse proxy。

不要把 18081 直接公開到外部網路。

## 5. 部署驗證

~~~bash
curl -I http://<NAS_IP>:18080/
curl -k -I https://<NAS_IP>:18443/
docker exec homiplay nginx -t
docker exec homiplay pgrep -af 'homiplay|nginx'
docker compose logs --tail=200 homiplay
~~~

預期結果：

- HTTP 18080 回傳 301，Location 指向 HTTPS 18443
- HTTPS 18443 回傳 200 或正常 Web UI response
- nginx -t 顯示 syntax is ok 與 test is successful
- process list 同時看到 HomiPlay daemon 與 Nginx
- logs 顯示 HomiPlay Web Server 與 Nginx 正常啟動
- 若 logs 顯示 iptables backend 不可用，Home Center NAT 可能無法正常運作

## 6. 升級與回滾

升級前先記錄目前版本與 digest：

~~~bash
docker image inspect ghcr.io/homiplay/homiplay-webserver:1.1.5   --format '{{.RepoDigests}}'
~~~

升級到新固定 tag 時，修改 compose.yaml 的 image，再執行：

~~~bash
docker compose pull
docker compose up -d
docker compose ps
~~~

若新版本異常，將 image 改回上一個已驗證的固定 tag 或 digest：

~~~bash
docker compose pull
docker compose up -d
~~~

不要用 latest 作為回滾依據，因為 latest 可能已經指向新 image。

## 安全注意事項

- GHCR private package 使用 GitHub classic PAT。
- 發布端使用 write:packages；部署端使用 read:packages。
- Token 只透過 read -s 互動式輸入，不要寫入檔案或命令列參數。
- 不要把 SSH private key、GitHub password、PAT、cookie 或 session token 寫入 repository。
- privileged container 具有較高權限；啟用前確認 NAS Docker policy、firewall 與 kernel。
- HTTPS 使用 self-signed certificate 時，請勿把忽略 TLS 驗證當成長期 production 解法。
- 版本部署優先使用 1.1.5 或 digest，不要只使用 latest。

