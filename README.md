# HomiPlay Web Server

[繁體中文](#繁體中文) | [English](#english)

---

## 繁體中文

HomiPlay Web Server Docker image 透過 Nginx 提供 Web UI、HTTPS 與 HTTP redirect，並啟動 HomiPlay daemon。

### Image

- Image：`ghcr.io/homiplay/homiplay-webserver`
- 建議版本：`1.1.5`
- 支援平台：`linux/amd64`、`linux/arm64`
- Visibility：Private
- Registry：GitHub Container Registry（GHCR）
- Multi-platform index digest：`sha256:7675e2ef4a08935210621e17175a818922ef72f37ea8de809ce5c373872b7d96`
- linux/amd64 manifest：`sha256:6ef9747464e5228d82feec66f7633e6dad5833a2aec3bfeebdd2530eec3b8e02`
- linux/arm64 manifest：`sha256:0c068830110975557cbdf7bd4ad2700c5f2febb9f95b1c6368cfaf84771cedc4`

Image 已包含 Web Server daemon、Nginx、entrypoint 與必要 runtime。部署機不需要另外複製 HomiPlay 原始碼或 `.deb`。

### 系統需求

- Docker Engine 與 Docker Compose plugin
- amd64 或 arm64 Linux host
- 可使用 `privileged` container，因為 HomiPlay Web Server 需要 iptables/NAT
- 部署機能連線 `ghcr.io`
- GitHub classic PAT，至少具備 `read:packages` scope
- GitHub 帳號對 private package 具有讀取權限

### 1. 登入 GHCR

在 NAS 或部署機上互動式輸入 read-only token：

~~~bash
read -s GHCR_READ_TOKEN
printf '%s' "$GHCR_READ_TOKEN" | docker login ghcr.io \
  -u <GitHub username> --password-stdin
unset GHCR_READ_TOKEN
~~~

部署機只需要 `read:packages`，不要使用或保存 `write:packages` token。不要把 token 寫入 compose file、shell script、Git history 或 log。

### 2. 拉取固定版本

Docker host 會自動選擇自身架構的 manifest：

~~~bash
docker pull ghcr.io/homiplay/homiplay-webserver:1.1.5
~~~

需要明確指定平台時：

~~~bash
docker pull --platform linux/amd64 ghcr.io/homiplay/homiplay-webserver:1.1.5
docker pull --platform linux/arm64 ghcr.io/homiplay/homiplay-webserver:1.1.5
~~~

需要固定整個 multi-platform image index 時：

~~~bash
docker pull ghcr.io/homiplay/homiplay-webserver@sha256:7675e2ef4a08935210621e17175a818922ef72f37ea8de809ce5c373872b7d96
~~~

### 3. 使用 Docker Compose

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

### 4. Port、HTTPS 與部署驗證

| Port | 用途 |
| --- | --- |
| 18080 | HTTP；會 redirect 到 HTTPS |
| 18443 | HTTPS Web UI |
| 18081 | HomiPlay daemon management port，僅供 container 內 Nginx proxy |

驗證：

~~~bash
curl -I http://<NAS_IP>:18080/
curl -k -I https://<NAS_IP>:18443/
docker exec homiplay nginx -t
docker exec homiplay pgrep -af 'homiplay|nginx'
docker compose logs --tail=200 homiplay
~~~

預期 HTTP 18080 回傳 301、HTTPS 18443 回傳 200、`nginx -t` 成功，並且 process list 同時看到 HomiPlay daemon 與 Nginx。若 logs 顯示 iptables backend 不可用，Home Center NAT 可能無法正常運作。

首次啟動若 SSL volume 沒有 certificate，entrypoint 會產生 self-signed certificate。Production 環境應使用正式 certificate，或在前方配置可信任的 reverse proxy。不要把 18081 直接公開到外部網路。

### 5. 升級、回滾與安全

升級前先記錄目前版本與 digest：

~~~bash
docker image inspect ghcr.io/homiplay/homiplay-webserver:1.1.5 --format '{{.RepoDigests}}'
~~~

升級到新固定 tag 時，修改 `compose.yaml` 的 image，再執行：

~~~bash
docker compose pull
docker compose up -d
~~~

異常時改回上一個已驗證的固定 tag 或 digest。不要用 `latest` 作為回滾依據。

- 發布端使用 `write:packages`；部署端使用 `read:packages`
- Token 只透過 `read -s` 互動式輸入，不要寫入檔案或命令列參數
- 不要把 SSH private key、GitHub password、PAT、cookie 或 session token 寫入 repository
- `privileged` container 具有較高權限；啟用前確認 NAS Docker policy、firewall 與 kernel
- HTTPS 使用 self-signed certificate 時，不要把忽略 TLS 驗證當成長期 production 解法

[切換到 English](#english)

---

## English

HomiPlay Web Server Docker image provides the Web UI, HTTPS, and HTTP redirect through Nginx, and starts the HomiPlay daemon.

### Image

- Image: `ghcr.io/homiplay/homiplay-webserver`
- Recommended version: `1.1.5`
- Supported platforms: `linux/amd64`, `linux/arm64`
- Visibility: Private
- Registry: GitHub Container Registry (GHCR)
- Multi-platform index digest: `sha256:7675e2ef4a08935210621e17175a818922ef72f37ea8de809ce5c373872b7d96`
- linux/amd64 manifest: `sha256:6ef9747464e5228d82feec66f7633e6dad5833a2aec3bfeebdd2530eec3b8e02`
- linux/arm64 manifest: `sha256:0c068830110975557cbdf7bd4ad2700c5f2febb9f95b1c6368cfaf84771cedc4`

The image includes the Web Server daemon, Nginx, entrypoint, and required runtime. Deployment hosts do not need HomiPlay source code or the `.deb` package.

### Requirements

- Docker Engine and Docker Compose plugin
- An amd64 or arm64 Linux host
- Permission to run a `privileged` container because HomiPlay Web Server uses iptables/NAT
- Network access to `ghcr.io`
- A GitHub classic PAT with at least the `read:packages` scope
- GitHub account access to this private package

### 1. Log in to GHCR

Enter a read-only token interactively on the NAS or deployment host:

~~~bash
read -s GHCR_READ_TOKEN
printf '%s' "$GHCR_READ_TOKEN" | docker login ghcr.io \
  -u <GitHub username> --password-stdin
unset GHCR_READ_TOKEN
~~~

The deployment host only needs `read:packages`. Do not use or store a `write:packages` token there. Never put tokens in compose files, shell scripts, Git history, or logs.

### 2. Pull a fixed version

Docker automatically selects the manifest for the host architecture:

~~~bash
docker pull ghcr.io/homiplay/homiplay-webserver:1.1.5
~~~

To select a platform explicitly:

~~~bash
docker pull --platform linux/amd64 ghcr.io/homiplay/homiplay-webserver:1.1.5
docker pull --platform linux/arm64 ghcr.io/homiplay/homiplay-webserver:1.1.5
~~~

To pin the complete multi-platform image index:

~~~bash
docker pull ghcr.io/homiplay/homiplay-webserver@sha256:7675e2ef4a08935210621e17175a818922ef72f37ea8de809ce5c373872b7d96
~~~

### 3. Deploy with Docker Compose

Create or update `compose.yaml`:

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

Start the service:

~~~bash
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=200 homiplay
~~~

Volume purposes:

- `/var/lib/homiplay`: Web Server runtime data
- `/var/log/homiplay`: HomiPlay logs
- `/etc/nginx/ssl`: HTTPS certificate; keep this volume when recreating the container

Do not copy the `.deb` package to the deployment host; it is already included in the image.

### 4. Ports, HTTPS, and deployment verification

| Port | Purpose |
| --- | --- |
| 18080 | HTTP; redirects to HTTPS |
| 18443 | HTTPS Web UI |
| 18081 | HomiPlay daemon management port, proxied only through Nginx inside the container |

Verify the deployment:

~~~bash
curl -I http://<NAS_IP>:18080/
curl -k -I https://<NAS_IP>:18443/
docker exec homiplay nginx -t
docker exec homiplay pgrep -af 'homiplay|nginx'
docker compose logs --tail=200 homiplay
~~~

Expected results: HTTP 18080 returns 301, HTTPS 18443 returns 200, `nginx -t` succeeds, and the process list contains both the HomiPlay daemon and Nginx. If logs report that no iptables backend is available, Home Center NAT may not work.

On first start, the entrypoint creates a self-signed certificate when the SSL volume has no certificate. Production deployments should use a trusted certificate or a trusted reverse proxy. Do not expose port 18081 directly to the public network.

### 5. Upgrade, rollback, and security

Record the current version and digest before upgrading:

~~~bash
docker image inspect ghcr.io/homiplay/homiplay-webserver:1.1.5 --format '{{.RepoDigests}}'
~~~

To upgrade, change the image in `compose.yaml` to a new fixed tag and run:

~~~bash
docker compose pull
docker compose up -d
~~~

If the new version is unhealthy, change back to a previously verified fixed tag or digest. Do not use `latest` as a rollback reference.

- Use `write:packages` on the publishing side and `read:packages` on deployment hosts
- Enter tokens only through interactive `read -s`; never store them in files or command-line arguments
- Never put SSH private keys, GitHub passwords, PATs, cookies, or session tokens in the repository
- `privileged` containers have elevated access; review NAS Docker policy, firewall, and kernel requirements
- Do not treat disabled TLS verification for a self-signed certificate as a long-term production solution

[切換到繁體中文](#繁體中文)
