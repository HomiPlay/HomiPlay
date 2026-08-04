# HomiPlay

[繁體中文](#繁體中文) | [English](#english)

---

## 繁體中文

本頁說明 HomiPlay Installer 與 Web Server Docker 的下載、平台選擇與部署方式。

### Installers

請從 [GitHub Releases](https://github.com/HomiPlay/HomiPlay/releases/latest) 開啟最新穩定版本。每次新版本發布時，Release tag 與檔名會帶入新版本號；只要維持既有命名規則，本 README 不需要因版本更新而修改。

Installer 命名格式：

| Installer | 作業系統 | CPU 架構 | 適用設備 |
| --- | --- | --- | --- |
| `HomiPlay-<VERSION>-Installer-AMD64.pkg` | macOS | Intel x86_64 / AMD64 | Intel Mac |
| `HomiPlay-<VERSION>-Installer-ARM64.pkg` | macOS | Apple Silicon ARM64 | M 系列及後續 Apple Silicon Mac |
| `HomiPlay-<VERSION>-Installer-AMD64.msi` | Windows | x86_64 / AMD64 / x64 | 一般 Intel 或 AMD Windows PC |
| `HomiPlay-<VERSION>-Installer-ARM64.msi` | Windows | ARM64 | Windows ARM 電腦 |
| `HomiPlay-<VERSION>-Installer-AMD64.deb` | Linux Desktop | x86_64 / AMD64 | Ubuntu/Debian Desktop x86_64 |
| `HomiPlay-<VERSION>-Installer-ARM64.deb` | Linux Desktop | ARM64 / aarch64 | Ubuntu/Debian Desktop ARM64 |

選擇規則：

- Intel Mac 使用 `AMD64.pkg`；Apple Silicon Mac 使用 `ARM64.pkg`。
- 一般 Intel/AMD Windows 電腦使用 `AMD64.msi`；Windows ARM 使用 `ARM64.msi`。
- Linux Desktop 依 CPU 架構選擇 `AMD64.deb` 或 `ARM64.deb`。
- `AMD64` 也常寫作 `x86_64` 或 `x64`；`ARM64` 也常寫作 `aarch64`。
- 以上 Linux `.deb` 是 Desktop installer，不是 Web Server installer。

下載特定版本時，把 `<release-version>` 替換成 GitHub Release 顯示的版本號，不含前面的 `v`：

~~~bash
export HOMIPLAY_VERSION="<release-version>"

curl -fLO "https://github.com/HomiPlay/HomiPlay/releases/download/v${HOMIPLAY_VERSION}/HomiPlay-${HOMIPLAY_VERSION}-Installer-AMD64.pkg"
~~~

下載後請依 GitHub Release 頁面提供的 SHA-256 值驗證檔案：

~~~bash
shasum -a 256 HomiPlay-${HOMIPLAY_VERSION}-Installer-AMD64.pkg
~~~

未來發布新版本時，請直接進入 [latest Release](https://github.com/HomiPlay/HomiPlay/releases/latest) 選擇對應檔案；不需要修改本 README。

### Web Server Docker

Web Server 不使用 GitHub Release 的 Linux `.deb`，而是使用獨立 GHCR multi-platform image：

~~~text
ghcr.io/homiplay/homiplay-webserver:<VERSION>
Platforms: linux/amd64, linux/arm64
~~~

部署機需求：

- Docker Engine 與 Docker Compose plugin
- amd64 或 arm64 Linux host
- 可使用 `privileged` container，因為 HomiPlay Web Server 需要 iptables/NAT
- 能連線 `ghcr.io`
- GitHub classic PAT，至少具備 `read:packages` scope
- GitHub 帳號對 private package 具有讀取權限

登入並拉取指定版本：

~~~bash
read -s GHCR_READ_TOKEN
printf '%s' "$GHCR_READ_TOKEN" | docker login ghcr.io \
  -u <GitHub username> --password-stdin
unset GHCR_READ_TOKEN

export HOMIPLAY_VERSION="<release-version>"
docker pull "ghcr.io/homiplay/homiplay-webserver:${HOMIPLAY_VERSION}"
~~~

不要把 `write:packages` token 放在部署機。正式部署優先使用固定版本 tag，不要只依賴浮動的 `latest`。

需要 digest pinning 時，先查看該版本的 registry digest：

~~~bash
docker buildx imagetools inspect "ghcr.io/homiplay/homiplay-webserver:${HOMIPLAY_VERSION}"
docker pull "ghcr.io/homiplay/homiplay-webserver@sha256:<verified-index-digest>"
~~~

Docker Compose 範例：

~~~yaml
services:
  homiplay:
    image: ghcr.io/homiplay/homiplay-webserver:${HOMIPLAY_VERSION}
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

啟動與驗證：

~~~bash
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=200 homiplay

curl -I http://<NAS_IP>:18080/
curl -k -I https://<NAS_IP>:18443/
docker exec homiplay nginx -t
docker exec homiplay pgrep -af 'homiplay|nginx'
~~~

預期 HTTP 18080 回傳 301 並 redirect 到 HTTPS 18443，HTTPS 18443 回傳 200，`nginx -t` 成功，process list 同時看到 HomiPlay daemon 與 Nginx。

首次啟動若 SSL volume 沒有 certificate，entrypoint 會產生 self-signed certificate。Production 環境應使用正式 certificate 或可信任的 reverse proxy。不要把 18081 直接公開到外部網路。

[切換到 English](#english)

---

## English

This page explains how to select, download, and deploy HomiPlay Installers and the Web Server Docker image.

### Installers

Open the [latest GitHub Release](https://github.com/HomiPlay/HomiPlay/releases/latest) to download the current stable version. Each release tag and asset filename carries its own version. As long as future releases keep the naming convention below, this README does not need to be edited for each new version.

Installer naming convention:

| Installer | Operating system | CPU architecture | Intended device |
| --- | --- | --- | --- |
| `HomiPlay-<VERSION>-Installer-AMD64.pkg` | macOS | Intel x86_64 / AMD64 | Intel Mac |
| `HomiPlay-<VERSION>-Installer-ARM64.pkg` | macOS | Apple Silicon ARM64 | M-series and later Apple Silicon Mac |
| `HomiPlay-<VERSION>-Installer-AMD64.msi` | Windows | x86_64 / AMD64 / x64 | Standard Intel or AMD Windows PC |
| `HomiPlay-<VERSION>-Installer-ARM64.msi` | Windows | ARM64 | Windows on ARM computer |
| `HomiPlay-<VERSION>-Installer-AMD64.deb` | Linux Desktop | x86_64 / AMD64 | Ubuntu/Debian Desktop x86_64 |
| `HomiPlay-<VERSION>-Installer-ARM64.deb` | Linux Desktop | ARM64 / aarch64 | Ubuntu/Debian Desktop ARM64 |

Selection rules:

- Use `AMD64.pkg` on an Intel Mac and `ARM64.pkg` on an Apple Silicon Mac.
- Use `AMD64.msi` on a standard Intel/AMD Windows PC and `ARM64.msi` on Windows ARM.
- On Linux Desktop, choose `AMD64.deb` or `ARM64.deb` according to the CPU architecture.
- `AMD64` is also called `x86_64` or Windows `x64`; `ARM64` is also called `aarch64`.
- These Linux `.deb` files are Desktop installers, not Web Server installers.

To download a specific version, replace `<release-version>` with the version shown by the GitHub Release, without the leading `v`:

~~~bash
export HOMIPLAY_VERSION="<release-version>"

curl -fLO "https://github.com/HomiPlay/HomiPlay/releases/download/v${HOMIPLAY_VERSION}/HomiPlay-${HOMIPLAY_VERSION}-Installer-AMD64.pkg"
~~~

Verify the downloaded file with the SHA-256 value shown on that GitHub Release page:

~~~bash
shasum -a 256 HomiPlay-${HOMIPLAY_VERSION}-Installer-AMD64.pkg
~~~

For future versions, open the [latest Release](https://github.com/HomiPlay/HomiPlay/releases/latest) and select the matching asset; no README change is required.

### Web Server Docker

Web Server Linux `.deb` files are intentionally separate from GitHub Release installers. Deploy Web Server from the GHCR multi-platform image:

~~~text
ghcr.io/homiplay/homiplay-webserver:<VERSION>
Platforms: linux/amd64, linux/arm64
~~~

Deployment requirements:

- Docker Engine and Docker Compose plugin
- An amd64 or arm64 Linux host
- Permission to run a `privileged` container because HomiPlay Web Server uses iptables/NAT
- Network access to `ghcr.io`
- A GitHub classic PAT with at least the `read:packages` scope
- GitHub account access to the private package

Log in and pull a fixed version:

~~~bash
read -s GHCR_READ_TOKEN
printf '%s' "$GHCR_READ_TOKEN" | docker login ghcr.io \
  -u <GitHub username> --password-stdin
unset GHCR_READ_TOKEN

export HOMIPLAY_VERSION="<release-version>"
docker pull "ghcr.io/homiplay/homiplay-webserver:${HOMIPLAY_VERSION}"
~~~

Do not store a `write:packages` token on a deployment host. Prefer a fixed version tag for production; do not rely only on the floating `latest` tag.

For digest pinning, inspect the registry digest for the selected version:

~~~bash
docker buildx imagetools inspect "ghcr.io/homiplay/homiplay-webserver:${HOMIPLAY_VERSION}"
docker pull "ghcr.io/homiplay/homiplay-webserver@sha256:<verified-index-digest>"
~~~

Docker Compose example:

~~~yaml
services:
  homiplay:
    image: ghcr.io/homiplay/homiplay-webserver:${HOMIPLAY_VERSION}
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

Start and verify:

~~~bash
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=200 homiplay

curl -I http://<NAS_IP>:18080/
curl -k -I https://<NAS_IP>:18443/
docker exec homiplay nginx -t
docker exec homiplay pgrep -af 'homiplay|nginx'
~~~

Expected results: HTTP 18080 returns 301 and redirects to HTTPS 18443, HTTPS 18443 returns 200, `nginx -t` succeeds, and the process list contains both the HomiPlay daemon and Nginx.

On first start, the entrypoint creates a self-signed certificate when the SSL volume has no certificate. Production deployments should use a trusted certificate or reverse proxy. Do not expose port 18081 directly to the public network.

[Switch to Traditional Chinese](#繁體中文)
