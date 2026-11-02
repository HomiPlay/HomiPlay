# HomiPlay

[繁體中文](#繁體中文) | [English](#english)

---

## 繁體中文

### HomiPlay 是什麼？

HomiPlay 是跨平台的安全遠端連線工具，讓你把家中與外部的個人裝置連成可安全使用的私有網路。登入同一個 HomiPlay 帳號後，你可以從外部連回家中電腦、NAS、家庭伺服器與其他區域網路設備；連線透過 HomiPlay 加密通道，不必把服務公開到 Internet，也不必自行設定固定 IP、Port Forwarding 或維護傳統 VPN。

### 可以做什麼？

- **遠端桌面**：從外部操作家中電腦，適合遠端工作、技術支援、電腦管理與遠端遊戲。
- **終端機**：遠端執行指令、維護家中服務與處理系統工作。
- **檔案快傳**：在個人裝置之間傳送檔案。
- **服務**：自動整理遠端裝置上的 NAS 管理頁、媒體伺服器、印表機等服務，直接從列表開啟，不必記住 IP 與 Port。
- **家庭中心**：指定家中一台已安裝 HomiPlay 的裝置作為家中網路入口；開啟「透過家庭中心保護」後，可存取無法安裝 HomiPlay 的 NAS、印表機、PlayStation、Xbox 等區域網路設備。

### 怎麼使用？

1. 在外部裝置與家中電腦安裝對應的 HomiPlay Installer；若需要家中長時間在線的節點，可在 NAS 或常駐 Linux 主機部署本 README 後面的 Web Server Docker。
2. 在所有裝置登入同一個 HomiPlay 帳號。
3. 直接使用遠端桌面、終端機或檔案快傳；需要存取家中網路時，指定家庭中心，並在外部裝置開啟「透過家庭中心保護」。
4. 要使用家中服務時，從服務列表找到對應的服務並開啟；服務連線會走 HomiPlay 加密通道。

### 適合哪些使用場景？

- 外出時遠端工作、操作家中電腦或存取檔案。
- 管理 NAS、家庭伺服器、自架服務、印表機與其他區域網路設備。
- 從外部連線到無法安裝 HomiPlay 的 PlayStation、Xbox 等遊戲主機，延續家中的遊戲體驗。
- 透過家中節點使用家庭網路，不必公開內部服務或自行維護複雜的 VPN 設定。

Free 與 Pro 的最新功能、限制與方案，請參考 [HomiPlay Pro](https://homiplay.io/pro/)；本 README 只說明產品用途與部署方法。

本頁說明 HomiPlay Installer 與 Web Server Docker 的下載、平台選擇與部署方式。

### Installers

請從 [GitHub Releases](https://github.com/HomiPlay/HomiPlay/releases/latest) 開啟最新穩定版本。每次新版本發布時，Release tag 與檔名會帶入新版本號；只要維持既有命名規則，本 README 不需要因版本更新而修改。

本 repository 與 GHCR package 都是 Public，GitHub Release assets 與 Docker image 可直接下載，不需要 GitHub login 或 token。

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
- GHCR package 為 Public，不需要 GitHub login、PAT 或 `read:packages` token

直接拉取指定版本：

~~~bash
export HOMIPLAY_VERSION="<release-version>"
docker pull "ghcr.io/homiplay/homiplay-webserver:${HOMIPLAY_VERSION}"
~~~

GHCR package 為 Public，因此下載與部署不需要 GitHub login 或 token。正式部署優先使用固定版本 tag，不要只依賴浮動的 `latest`。

需要 digest pinning 時，先查看該版本的 registry digest：

~~~bash
docker buildx imagetools inspect "ghcr.io/homiplay/homiplay-webserver:${HOMIPLAY_VERSION}"
docker pull "ghcr.io/homiplay/homiplay-webserver@sha256:<verified-index-digest>"
~~~

Docker run 範例：

以下範例使用 Linux host network，因此不需要 `-p`；請把 `<release-version>` 替換成要部署的固定版本：

~~~bash
export HOMIPLAY_VERSION="<release-version>"

docker run -d \
  --name homiplay \
  --restart unless-stopped \
  --privileged \
  --network host \
  -e MGMT_PORT_HTTP=18081 \
  -e NGINX_PORT_HTTP=18080 \
  -e NGINX_PORT_HTTPS=18443 \
  -e NGINX_LISTEN_IP=127.0.0.1 \
  -v homiplay-data:/var/lib/homiplay \
  -v homiplay-logs:/var/log/homiplay \
  -v homiplay-nginx-ssl:/etc/nginx/ssl \
  "ghcr.io/homiplay/homiplay-webserver:$HOMIPLAY_VERSION"
~~~

若 image 已經下載到本機並標記為 `homiplay:latest`，最後一行可改為 `homiplay:latest`。正式環境建議使用固定版本 tag，或使用 digest pinning。

`docker run` 參數說明：

| 參數 | 中文說明 |
| --- | --- |
| `export HOMIPLAY_VERSION=...` | 設定要部署的 GHCR image 版本；只影響 shell 變數，不會把 credential 寫入 image。 |
| `docker run` | 建立並啟動一個新的 container。 |
| `-d` | detached mode：讓 container 在背景執行，並回傳 container ID。 |
| `--name homiplay` | 將 container 命名為 `homiplay`，方便後續使用 `docker logs`、`docker exec` 與 `docker stop`。 |
| `--restart unless-stopped` | Docker 或主機重啟後自動啟動；只有手動停止 container 時才不會自動恢復。 |
| `--privileged` | 提供 container 額外的 kernel capabilities，讓 HomiPlay Web Server 執行 iptables/NAT；只應在可信任主機使用。 |
| `--network host` | 使用 Linux host network，container 直接使用主機網路，因此不需要 `-p`；Docker Desktop 的 host network 行為可能不同。 |
| `-e MGMT_PORT_HTTP=18081` | 設定 HomiPlay daemon 的管理 HTTP port。此 port 不應直接公開到外部網路。 |
| `-e NGINX_PORT_HTTP=18080` | 設定 Nginx HTTP port；通常用來回傳 HTTP redirect 到 HTTPS。 |
| `-e NGINX_PORT_HTTPS=18443` | 設定 Nginx HTTPS port；外部使用者透過此 port 存取 Web Server。 |
| `-e NGINX_LISTEN_IP=127.0.0.1` | 設定 Nginx 綁定的 IPv4 位址。建議在 host mode 下改為內網 IP（如 `172.30.1.23`）或 `127.0.0.1` 以避免對外暴露（此時會自動移除 IPv6 `[::]` 監聽）；格式不合法時 container 會啟動失敗。 |
| `-v homiplay-data:/var/lib/homiplay` | 將 HomiPlay 執行資料與設定持久化到 Docker named volume，重建 container 後仍可保留。 |
| `-v homiplay-logs:/var/log/homiplay` | 將 HomiPlay daemon 與服務 log 持久化到 Docker named volume。 |
| `-v homiplay-nginx-ssl:/etc/nginx/ssl` | 將 Nginx certificate 與 SSL 檔案持久化；首次啟動若沒有 certificate，entrypoint 會建立 self-signed certificate。 |
| `ghcr.io/homiplay/homiplay-webserver:$HOMIPLAY_VERSION` | 要執行的 GHCR image 與固定版本 tag。正式部署不要只依賴 `latest`。 |
| 行尾的 `\` | Shell 換行符號，不是 Docker 參數；移除換行後仍是同一個 `docker run` 命令。 |

使用 `--network host` 時不要另外加入 `-p`；本 README 的 Docker Compose 範例同樣使用 host mode，透過 `network_mode: host`，因此不需要 `ports`。

Docker Compose 範例：

此 Compose 範例使用 host mode；`network_mode: host` 等同於 `docker run --network host`，因此不需要 `ports`。此設定主要適用 Linux host。

~~~yaml
services:
  homiplay:
    image: ghcr.io/homiplay/homiplay-webserver:${HOMIPLAY_VERSION}
    container_name: homiplay
    restart: unless-stopped
    privileged: true
    network_mode: host
    environment:
      MGMT_PORT_HTTP: "18081"
      NGINX_PORT_HTTP: "18080"
      NGINX_PORT_HTTPS: "18443"
      # Nginx bind IPv4: 0.0.0.0 (all), 127.0.0.1 (local only) or a host IP
      NGINX_LISTEN_IP: "127.0.0.1"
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

以下 `<HOST_IP>` 代表部署 HomiPlay Web Server 的主機 IP；主機可以是 NAS、Linux server 或其他 Docker host。

~~~bash
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=200 homiplay

curl -I http://<HOST_IP>:18080/
curl -k -I https://<HOST_IP>:18443/
docker exec homiplay nginx -t
docker exec homiplay pgrep -af 'homiplay|nginx'
~~~

預期 HTTP 18080 回傳 301 並 redirect 到 HTTPS 18443，HTTPS 18443 回傳 200，`nginx -t` 成功，process list 同時看到 HomiPlay daemon 與 Nginx。

首次啟動若 SSL volume 沒有 certificate，entrypoint 會產生 self-signed certificate。Production 環境應使用正式 certificate 或可信任的 reverse proxy。不要把 18081 直接公開到外部網路。

[切換到 English](#english)

---

## English

### What is HomiPlay?

HomiPlay is a cross-platform secure remote access tool that connects your home and personal devices into a private network you can use safely from anywhere. Sign in with the same HomiPlay account to reach home computers, NAS devices, home servers and other LAN devices from outside your home. Connections use HomiPlay's encrypted tunnel, so you do not need to expose services to the public Internet, configure port forwarding or maintain a traditional VPN yourself.

### What can you do with it?

- **Remote Desktop**: control a home computer from outside for remote work, support, administration and remote gaming.
- **Terminal**: run commands remotely, maintain home services and handle system tasks.
- **File Drop**: move files between your personal devices.
- **Services**: discover NAS admin pages, media servers, printers and other services on a remote device, then open them without remembering IP addresses or ports.
- **Home Center**: designate a HomiPlay device at home as the gateway into your home network. With Protect by Home Center enabled on another device, reach LAN devices that cannot install HomiPlay, including NAS devices, printers, PlayStation and Xbox consoles.

### How do you use it?

1. Install the appropriate HomiPlay Installer on your outside device and home computer; for an always-on home node, deploy the Web Server Docker described later in this README on a NAS or Linux host.
2. Sign in to the same HomiPlay account on all devices.
3. Use Remote Desktop, Terminal or File Drop directly. To reach your home network, choose a Home Center and enable Protect by Home Center on the outside device.
4. To use a home service, find it in Services and open it; the connection runs through HomiPlay's encrypted tunnel.

### Where is it useful?

- Remote work, home-computer access and file access while travelling or away from home.
- Managing a NAS, home server, self-hosted service, printer or other LAN device.
- Reaching PlayStation, Xbox and other consoles that cannot install HomiPlay, so you can continue playing from outside home.
- Using your home network without publishing internal services or maintaining a complex VPN setup yourself.

For current Free vs. Pro features, limits and plan details, see [HomiPlay Pro](https://homiplay.io/pro/). This README focuses on product usage and deployment.

This page explains how to select, download, and deploy HomiPlay Installers and the Web Server Docker image.

### Installers

Open the [latest GitHub Release](https://github.com/HomiPlay/HomiPlay/releases/latest) to download the current stable version. Each release tag and asset filename carries its own version. As long as future releases keep the naming convention below, this README does not need to be edited for each new version.

This repository and its GHCR package are public, so GitHub Release assets and the Docker image can be downloaded without a GitHub login or token.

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
- The GHCR package is public, so no GitHub login, PAT, or `read:packages` token is required

Pull a fixed version directly:

~~~bash
export HOMIPLAY_VERSION="<release-version>"
docker pull "ghcr.io/homiplay/homiplay-webserver:${HOMIPLAY_VERSION}"
~~~

The GHCR package is public, so downloading and deploying it does not require a GitHub login or token. Prefer a fixed version tag for production; do not rely only on the floating `latest` tag.

For digest pinning, inspect the registry digest for the selected version:

~~~bash
docker buildx imagetools inspect "ghcr.io/homiplay/homiplay-webserver:${HOMIPLAY_VERSION}"
docker pull "ghcr.io/homiplay/homiplay-webserver@sha256:<verified-index-digest>"
~~~

Docker run example:

This example uses the Linux host network, so no `-p` options are needed. Replace `<release-version>` with the fixed version to deploy:

~~~bash
export HOMIPLAY_VERSION="<release-version>"

docker run -d \
  --name homiplay \
  --restart unless-stopped \
  --privileged \
  --network host \
  -e MGMT_PORT_HTTP=18081 \
  -e NGINX_PORT_HTTP=18080 \
  -e NGINX_PORT_HTTPS=18443 \
  -e NGINX_LISTEN_IP=127.0.0.1 \
  -v homiplay-data:/var/lib/homiplay \
  -v homiplay-logs:/var/log/homiplay \
  -v homiplay-nginx-ssl:/etc/nginx/ssl \
  "ghcr.io/homiplay/homiplay-webserver:$HOMIPLAY_VERSION"
~~~

If the image has already been pulled locally and tagged as `homiplay:latest`, the last line can be changed to `homiplay:latest`. For production, use a fixed version tag or pin the image by digest.

`docker run` parameter reference:

| Parameter | English description |
| --- | --- |
| `export HOMIPLAY_VERSION=...` | Sets the GHCR image version to deploy; it only affects the shell variable and does not put credentials into the image. |
| `docker run` | Creates and starts a new container. |
| `-d` | Detached mode: runs the container in the background and returns its container ID. |
| `--name homiplay` | Names the container `homiplay`, making `docker logs`, `docker exec`, and `docker stop` easier to use. |
| `--restart unless-stopped` | Starts the container again after Docker or host restart, unless the container was manually stopped. |
| `--privileged` | Gives the container additional kernel capabilities so HomiPlay Web Server can use iptables/NAT; use only on a trusted host. |
| `--network host` | Uses the Linux host network, so the container shares the host network and does not need `-p`; host-network behavior may differ on Docker Desktop. |
| `-e MGMT_PORT_HTTP=18081` | Sets the HomiPlay daemon management HTTP port. Do not expose this port directly to the public network. |
| `-e NGINX_PORT_HTTP=18080` | Sets the Nginx HTTP port, normally used to redirect HTTP requests to HTTPS. |
| `-e NGINX_PORT_HTTPS=18443` | Sets the Nginx HTTPS port used by external clients to access the Web Server. |
| `-e NGINX_LISTEN_IP=127.0.0.1` | Sets the IPv4 address Nginx binds to; defaults to `127.0.0.1` (listens on all IPv4 interfaces and keeps IPv6 `[::]`). In host mode, consider setting a LAN IP (e.g., `172.30.1.23`) or `127.0.0.1` to avoid public exposure (which also drops the IPv6 `[::]` listener); the container fails to start if the IPv4 format is invalid. |
| `-v homiplay-data:/var/lib/homiplay` | Persists HomiPlay runtime data and configuration in a Docker named volume so it survives container recreation. |
| `-v homiplay-logs:/var/log/homiplay` | Persists HomiPlay daemon and service logs in a Docker named volume. |
| `-v homiplay-nginx-ssl:/etc/nginx/ssl` | Persists Nginx certificates and SSL files; the entrypoint creates a self-signed certificate on first start when no certificate exists. |
| `ghcr.io/homiplay/homiplay-webserver:$HOMIPLAY_VERSION` | The GHCR image and fixed version tag to run. Do not rely only on `latest` for production. |
| The trailing `\` | A shell line-continuation character, not a Docker parameter; removing the line breaks still leaves one `docker run` command. |

When using `--network host`, do not add `-p`. The Docker Compose example in this README also uses host mode through `network_mode: host`, so it does not need a `ports` section.

Docker Compose example:

This Compose example uses host mode. `network_mode: host` is equivalent to `docker run --network host`, so no `ports` section is needed. This is intended primarily for Linux hosts.

~~~yaml
services:
  homiplay:
    image: ghcr.io/homiplay/homiplay-webserver:${HOMIPLAY_VERSION}
    container_name: homiplay
    restart: unless-stopped
    privileged: true
    network_mode: host
    environment:
      MGMT_PORT_HTTP: "18081"
      NGINX_PORT_HTTP: "18080"
      NGINX_PORT_HTTPS: "18443"
      # Nginx bind IPv4: 0.0.0.0 (all), 127.0.0.1 (local only) or a host IP
      NGINX_LISTEN_IP: "127.0.0.1"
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

`<HOST_IP>` is the IP address of the host running HomiPlay Web Server; this can be a NAS, Linux server, or another Docker host.

~~~bash
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=200 homiplay

curl -I http://<HOST_IP>:18080/
curl -k -I https://<HOST_IP>:18443/
docker exec homiplay nginx -t
docker exec homiplay pgrep -af 'homiplay|nginx'
~~~

Expected results: HTTP 18080 returns 301 and redirects to HTTPS 18443, HTTPS 18443 returns 200, `nginx -t` succeeds, and the process list contains both the HomiPlay daemon and Nginx.

On first start, the entrypoint creates a self-signed certificate when the SSL volume has no certificate. Production deployments should use a trusted certificate or reverse proxy. Do not expose port 18081 directly to the public network.

[Switch to Traditional Chinese](#繁體中文)
