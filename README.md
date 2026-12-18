# HomiPlay

[繁體中文](#繁體中文) | [English](#english)

---

## 繁體中文

### HomiPlay 是什麼？

HomiPlay 是跨平台的安全遠端連線工具，讓你把家中與外部的個人裝置連成可安全使用的私有網路。登入同一個 HomiPlay 帳號後，你可以從外部連回家中電腦、NAS、家庭伺服器與其他區域網路設備；連線透過 HomiPlay 加密通道，不必把服務公開到 Internet，也不必自行設定固定 IP、Port Forwarding 或維護傳統 VPN。

### 可以做什麼？

- **遠端桌面**：從外部操作家中電腦，支援整個螢幕或指定應用程式視窗分享、應用程式層級分享權限、Linux 登入畫面遠端連線，以及選用的系統音訊與剪貼簿同步，適合遠端工作、技術支援、電腦管理與遠端遊戲。
- **終端機**：遠端執行指令、維護家中服務與處理系統工作。
- **檔案快傳**：在個人裝置與好友之間快速傳送檔案。
- **服務**：自動整理遠端裝置上的 NAS 管理頁、媒體伺服器、印表機等服務，直接從列表開啟，不必記住 IP 與 Port。
- **家庭中心**：指定家中一台已安裝 HomiPlay 的裝置作為家中網路入口；開啟「透過家庭中心保護」後，可存取無法安裝 HomiPlay 的 NAS、印表機、PlayStation、Xbox 等區域網路設備。
- **裝置分享與好友清單**：將指定設備安全分享給信任的對象，彈性控制遠端桌面、終端機與檔案傳輸權限，並透過統一的好友清單管理常用聯絡人。
- **HomiCloud (Beta) 瀏覽器遠端存取（Pro）**：不需在外部裝置安裝客戶端，透過瀏覽器與 Magic Link 登入即可存取已授權設備的遠端桌面與終端機。
- **HomiCloud AI 連線與內建 AI Agent（Pro）**：將相容的外部 AI 助手或內建 AI Agent 安全連線至已授權設備，可限定存取資料夾與權限組合，並支援一鍵撤銷連線與安全活動紀錄。

### 怎麼使用？

1. 在外部裝置與家中電腦安裝對應的 HomiPlay Installer；若需要家中長時間在線的節點，可在 QNAP / Synology / ASUSTOR NAS 安裝對應的原生 NAS Installer，或在 NAS／常駐 Linux 主機部署本 README 後面的 Web Server Docker。
2. 在所有裝置登入同一個 HomiPlay 帳號。
3. 直接使用遠端桌面、終端機、檔案快傳或裝置分享；需要存取家中網路時，指定家庭中心，並在外部裝置開啟「透過家庭中心保護」。
4. 要使用家中服務時，從服務列表找到對應的服務並開啟；服務連線會走 HomiPlay 加密通道。
5. 若需要在未安裝客戶端的裝置上臨時連線，或串接外部 AI 助手，可於桌面版啟用 **HomiCloud**（Pro 功能）。
6. 在帳號選單的 **檢查更新** 中，可依需求切換 **Stable（穩定版）** 與 **Beta（測試版）** 更新頻道。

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
| `HomiPlay_<VERSION>_x86_64.qpkg` | QNAP NAS (QTS / QuTS hero) | x86_64 / AMD64 | Intel / AMD 處理器 QNAP NAS |
| `HomiPlay_<VERSION>_arm_64.qpkg` | QNAP NAS (QTS / QuTS hero) | ARM64 / aarch64 | 64 位元 ARM 處理器 QNAP NAS |
| `HomiPlay-x86_64-<VERSION>-<BUILD>.spk` | Synology NAS (DSM 7.2+) | x86_64 / AMD64 | Intel / AMD 處理器 Synology NAS |
| `HomiPlay-armv8-<VERSION>-<BUILD>.spk` | Synology NAS (DSM 7.2+) | ARM64 / armv8 | 64 位元 ARM 處理器 Synology NAS |
| `HomiPlay-armv7-<VERSION>-<BUILD>.spk` | Synology NAS (DSM 7.0+) | ARMv7 | 32 位元 ARM 處理器 Synology NAS（如 DS215j） |
| `HomiPlay_<VERSION>_x86-64.apk` | ASUSTOR NAS (ADM) | x86_64 / AMD64 | Intel / AMD 處理器 ASUSTOR NAS |
| `HomiPlay_<VERSION>_arm64.apk` | ASUSTOR NAS (ADM) | ARM64 / aarch64 | 64 位元 ARM 處理器 ASUSTOR NAS |

選擇規則：

- Intel Mac 使用 `AMD64.pkg`（或 `x64.pkg`）；Apple Silicon Mac 使用 `ARM64.pkg`。
- 一般 Intel/AMD Windows 電腦使用 `AMD64.msi`（或 `x64.msi`）；Windows ARM 使用 `ARM64.msi`。
- Linux Desktop 依 CPU 架構選擇 `AMD64.deb`（或 `x64.deb`）或 `ARM64.deb`。
- QNAP NAS 依 CPU 架構選擇 `x86_64.qpkg` 或 `arm_64.qpkg`，透過 App Center 手動安裝。
- Synology NAS 依 CPU 架構選擇 `x86_64`、`armv8` 或 `armv7` 的 `.spk`（`<BUILD>` 例如 `0001`），透過套件中心（Package Center）手動安裝。
- ASUSTOR NAS 依 CPU 架構選擇 `x86-64.apk` 或 `arm64.apk`，透過 App Central 手動安裝。
- `AMD64` 與 `x64` 皆指 Intel / AMD 64 位元架構（依版本命名規則而定）；`ARM64` 也常寫作 `aarch64`。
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

### NAS 原生套件

若使用 QNAP、Synology 或 ASUSTOR NAS，建議直接安裝對應的原生套件，不需自行維護 Docker 設定：

- **QNAP NAS（QTS / QuTS hero 5.x）**：支援 `x86_64` 與 `ARM64` 機型。透過 App Center 手動安裝 `.qpkg`（若系統提示未簽章，請先在 App Center 設定中允許安裝無有效數位簽章的應用程式）。安裝後可直接從 QTS 桌面開啟 HomiPlay，不必額外開放區域網路連接埠，並支援原地更新且保留設定與資料。
- **Synology NAS（DSM 7.2+ / 7.0+）**：支援 DSM 7.2 以上的 `x86_64`、`armv8` 機型，以及 DSM 7.0／7.1 的 `armv7` 機型。透過套件中心（Package Center）手動安裝 `.spk`，並依 DSM 桌面介面指引完成管理員授權。新安裝預設關閉自動更新通知，需要升級時可於介面手動檢查並下載新版 `.spk`，再透過套件中心手動安裝。
- **ASUSTOR NAS（ADM 5.0+）**：支援 `x86-64` 與 `ARM64` 機型。透過 App Central 手動安裝或升級 `.apk`（升級時保留既有設定與資料），安裝後可從 ADM 桌面開啟管理介面（預設埠 `28080`），且 ADM 入口會自動出現在「服務」清單以便遠端連線。請在 NAS 防火牆將管理埠限制於受信任的區域網路，勿直接暴露到公開網際網路。

若您的 NAS 機型不在上述支援範圍，或偏好容器化管理，可改用下方的 **Web Server Docker**。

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

### 啟動時自動登入 HomiPlay

若希望 Web Server 容器啟動時自動登入 HomiPlay，可在啟動前設定以下環境變數：

~~~bash
export HOMIPLAY_LOGIN_EMAIL='you@example.com'
read -r -s -p 'HomiPlay password: ' HOMIPLAY_LOGIN_PASSWORD
printf '\n'
export HOMIPLAY_LOGIN_PASSWORD
~~~

`HOMIPLAY_LOGIN_EMAIL` 與 `HOMIPLAY_LOGIN_PASSWORD` 為 HomiPlay 帳號與密碼（非 Linux 或 Docker registry 帳密），兩者須同時設定；留空則停用自動登入。

- 若容器內已登入同一帳號，啟動時會自動略過；若已登入其他帳號，請先於 Web UI 登出。
- 自動登入失敗時不會關閉 Web UI，仍可透過網頁手動登入或重啟容器重試。
- 帳密不會寫入日誌，但具 Docker 管理權限者可檢視容器環境變數，請勿將實際密碼提交到 Git。啟動完成後可執行 `unset HOMIPLAY_LOGIN_EMAIL HOMIPLAY_LOGIN_PASSWORD` 清除目前 shell 變數；若日後修改帳密，須重建容器（Compose 使用 `docker compose up -d --force-recreate`），僅重啟不會套用新值。

Docker run 範例：

以下範例使用 Linux host network，因此不需要 `-p`；請把 `<release-version>` 替換成要部署的固定版本：

~~~bash
export HOMIPLAY_VERSION="<release-version>"
sudo mkdir -p /srv/homiplay/{data,logs,ssl}

docker run -d \
  --name homiplay \
  --restart unless-stopped \
  --privileged \
  --network host \
  -e HOMIPLAY_LOGIN_EMAIL \
  -e HOMIPLAY_LOGIN_PASSWORD \
  -e MGMT_PORT_HTTP=18081 \
  -e NGINX_PORT_HTTP=18080 \
  -e NGINX_PORT_HTTPS=18443 \
  -e NGINX_LISTEN_IP=127.0.0.1 \
  -v /srv/homiplay/data:/var/lib/homiplay \
  -v /srv/homiplay/logs:/var/log/homiplay \
  -v /srv/homiplay/ssl:/etc/nginx/ssl \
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
| `-e HOMIPLAY_LOGIN_EMAIL` | 將 shell 中的 HomiPlay Email 傳入 container，供啟動時自動登入。 |
| `-e HOMIPLAY_LOGIN_PASSWORD` | 將 shell 中的密碼傳入 container；須與 Email 一起設定。 |
| `-e MGMT_PORT_HTTP=18081` | 設定 HomiPlay daemon 的管理 HTTP port。此 port 不應直接公開到外部網路。 |
| `-e NGINX_PORT_HTTP=18080` | 設定 Nginx HTTP port；通常用來回傳 HTTP redirect 到 HTTPS。 |
| `-e NGINX_PORT_HTTPS=18443` | 設定 Nginx HTTPS port；外部使用者透過此 port 存取 Web Server。 |
| `-e NGINX_LISTEN_IP=127.0.0.1` | 設定 Nginx 綁定的 IPv4 位址。建議在 host mode 下改為內網 IP（如 `172.30.1.23`）或 `127.0.0.1` 以避免對外暴露（此時會自動移除 IPv6 `[::]` 監聽）；格式不合法時 container 會啟動失敗。 |
| `-v /srv/homiplay/data:/var/lib/homiplay` | 將 HomiPlay 執行資料與設定持久化到宿主機資料夾，重建 container 後仍可保留。 |
| `-v /srv/homiplay/logs:/var/log/homiplay` | 將 HomiPlay daemon 與服務 log 持久化到宿主機資料夾。 |
| `-v /srv/homiplay/ssl:/etc/nginx/ssl` | 將 Nginx certificate 與 SSL 檔案持久化；首次啟動若沒有 certificate，entrypoint 會建立 self-signed certificate。 |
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
      HOMIPLAY_LOGIN_EMAIL: "${HOMIPLAY_LOGIN_EMAIL:-}"
      HOMIPLAY_LOGIN_PASSWORD: "${HOMIPLAY_LOGIN_PASSWORD:-}"
      MGMT_PORT_HTTP: "18081"
      NGINX_PORT_HTTP: "18080"
      NGINX_PORT_HTTPS: "18443"
      # Nginx bind IPv4: 0.0.0.0 (all), 127.0.0.1 (local only) or a host IP
      NGINX_LISTEN_IP: "127.0.0.1"
    volumes:
      - /srv/homiplay/data:/var/lib/homiplay
      - /srv/homiplay/logs:/var/log/homiplay
      - /srv/homiplay/ssl:/etc/nginx/ssl
~~~

### 掛載宿主機資料夾

以上範例使用 bind mount：冒號左側是 **Docker host 的絕對路徑**，右側是 container 內的路徑。請依 NAS／主機的實際位置調整 `/srv/homiplay`，並先建立目錄：

~~~bash
sudo mkdir -p /srv/homiplay/{data,logs,ssl}
~~~

若要讓 HomiPlay 存取宿主機的其他資料夾，在 `docker run` 加上：

~~~bash
-v /volume1/shared:/mnt/shared
~~~

或加到 Compose 的 `services.homiplay.volumes`：

~~~yaml
      - /volume1/shared:/mnt/shared
~~~

在 HomiPlay 中選擇 container 路徑 `/mnt/shared`；`/volume1/shared` 請替換成宿主機上既有的資料夾。預設可讀寫，僅需讀取時改為 `/volume1/shared:/mnt/shared:ro`。宿主機的權限／ACL 也必須允許存取。掛載資料夾不會自動變成分享項目，仍需在 HomiPlay 設定分享或接收位置。

既有 named volume 的資料不會自動搬到 bind mount；切換前請先備份並搬移資料。`docker compose down -v` 不會刪除宿主機 bind mount 資料夾內的檔案。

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

- **Remote Desktop**: control a home computer from outside with full-screen or application-window sharing, app-scoped sharing permissions, remote access to the Linux login screen, and optional system audio and clipboard sync—ideal for remote work, support, administration, and remote gaming.
- **Terminal**: run commands remotely, maintain home services and handle system tasks.
- **File Drop**: move files quickly between your personal devices and friends.
- **Services**: discover NAS admin pages, media servers, printers and other services on a remote device, then open them without remembering IP addresses or ports.
- **Home Center**: designate a HomiPlay device at home as the gateway into your home network. With Protect by Home Center enabled on another device, reach LAN devices that cannot install HomiPlay, including NAS devices, printers, PlayStation and Xbox consoles.
- **Share Machine & Friends**: share selected devices securely with trusted contacts, control Remote Desktop, Terminal, and File Transfer permissions per device, and manage contacts in a unified Friends list.
- **HomiCloud (Beta) Browser Remote Access (Pro)**: open authorized Remote Desktop and Terminal sessions directly in a browser with Magic Link sign-in—no client installation needed on the external device.
- **HomiCloud AI Connections & Built-In AI Agent (Pro)**: connect compatible external AI assistants or the built-in AI Agent to authorized devices with folder boundaries, capability presets, one-click revocation, and security activity logs.

### How do you use it?

1. Install the appropriate HomiPlay Installer on your outside device and home computer; for an always-on home node, install the native NAS package on a QNAP, Synology, or ASUSTOR NAS, or deploy the Web Server Docker described later in this README on a NAS or Linux host.
2. Sign in to the same HomiPlay account on all devices.
3. Use Remote Desktop, Terminal, File Drop, or Share Machine directly. To reach your home network, choose a Home Center and enable Protect by Home Center on the outside device.
4. To use a home service, find it in Services and open it; the connection runs through HomiPlay's encrypted tunnel.
5. For browser-based access without installing an app, or to connect external AI assistants, enable **HomiCloud** from the desktop app (Pro feature).
6. In the account menu under **Check for Update**, switch between **Stable** and **Beta** release channels as needed.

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
| `HomiPlay_<VERSION>_x86_64.qpkg` | QNAP NAS (QTS / QuTS hero) | x86_64 / AMD64 | Intel / AMD QNAP NAS |
| `HomiPlay_<VERSION>_arm_64.qpkg` | QNAP NAS (QTS / QuTS hero) | ARM64 / aarch64 | 64-bit ARM QNAP NAS |
| `HomiPlay-x86_64-<VERSION>-<BUILD>.spk` | Synology NAS (DSM 7.2+) | x86_64 / AMD64 | Intel / AMD Synology NAS |
| `HomiPlay-armv8-<VERSION>-<BUILD>.spk` | Synology NAS (DSM 7.2+) | ARM64 / armv8 | 64-bit ARM Synology NAS |
| `HomiPlay-armv7-<VERSION>-<BUILD>.spk` | Synology NAS (DSM 7.0+) | ARMv7 | 32-bit ARM Synology NAS (e.g., DS215j) |
| `HomiPlay_<VERSION>_x86-64.apk` | ASUSTOR NAS (ADM) | x86_64 / AMD64 | Intel / AMD ASUSTOR NAS |
| `HomiPlay_<VERSION>_arm64.apk` | ASUSTOR NAS (ADM) | ARM64 / aarch64 | 64-bit ARM ASUSTOR NAS |

Selection rules:

- Use `AMD64.pkg` (or `x64.pkg`) on an Intel Mac and `ARM64.pkg` on an Apple Silicon Mac.
- Use `AMD64.msi` (or `x64.msi`) on a standard Intel/AMD Windows PC and `ARM64.msi` on Windows ARM.
- On Linux Desktop, choose `AMD64.deb` (or `x64.deb`) or `ARM64.deb` according to the CPU architecture.
- On QNAP NAS, choose `x86_64.qpkg` or `arm_64.qpkg` according to CPU architecture and install manually in App Center.
- On Synology NAS, choose the `x86_64`, `armv8`, or `armv7` `.spk` (`<BUILD>`, e.g., `0001`) and install manually in Package Center.
- On ASUSTOR NAS, choose `x86-64.apk` or `arm64.apk` and install manually in App Central.
- Both `AMD64` and `x64` refer to 64-bit Intel/AMD architecture (depending on release naming); `ARM64` is also called `aarch64`.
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

### Native NAS Packages

If you use a QNAP, Synology, or ASUSTOR NAS, installing the native package is the easiest way to run HomiPlay without managing Docker yourself:

- **QNAP NAS (QTS / QuTS hero 5.x)**: supports `x86_64` and `ARM64` models. Install the `.qpkg` manually in App Center (enable installing applications without a valid digital signature in App Center settings if prompted). Open HomiPlay directly inside the QTS desktop without opening an extra LAN port; in-place updates preserve settings and data.
- **Synology NAS (DSM 7.2+ / 7.0+)**: supports `x86_64` and `armv8` on DSM 7.2+, and `armv7` on DSM 7.0/7.1. Install the `.spk` manually in Package Center and follow the administrator approval prompt in DSM. Automatic update notifications are off by default on new installs; check for and download newer `.spk` releases from the UI, then install manually in Package Center.
- **ASUSTOR NAS (ADM 5.0+)**: supports `x86-64` and `ARM64` models. Install or upgrade the `.apk` manually in App Central while retaining existing settings and data. Open HomiPlay from the ADM desktop shortcut (default port `28080`); the ADM portal is automatically listed in Services for remote access. Restrict the management port to trusted LAN addresses in your NAS firewall and avoid exposing it directly to the public Internet.

If your NAS model is not listed above or you prefer containerized deployment, use **Web Server Docker** below.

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

### Sign in to HomiPlay automatically on startup

To sign in automatically when the Web Server container starts, set these environment variables before starting:

~~~bash
export HOMIPLAY_LOGIN_EMAIL='you@example.com'
read -r -s -p 'HomiPlay password: ' HOMIPLAY_LOGIN_PASSWORD
printf '\n'
export HOMIPLAY_LOGIN_PASSWORD
~~~

`HOMIPLAY_LOGIN_EMAIL` and `HOMIPLAY_LOGIN_PASSWORD` are your HomiPlay account credentials (not Linux or Docker registry credentials). Set both together; leaving both empty disables automatic sign-in.

- If the same account is already signed in, startup sign-in is skipped. If a different account is signed in, log out in the Web UI first.
- If automatic sign-in fails, the Web UI remains available for manual sign-in or a container restart to retry.
- Credentials are not written to logs, but Docker administrators can inspect container environment variables; do not commit real passwords to Git. After startup, run `unset HOMIPLAY_LOGIN_EMAIL HOMIPLAY_LOGIN_PASSWORD` to clear the current shell variables. Recreate the container after changing credentials (`docker compose up -d --force-recreate` for Compose); restarting alone does not apply new values.

Docker run example:

This example uses the Linux host network, so no `-p` options are needed. Replace `<release-version>` with the fixed version to deploy:

~~~bash
export HOMIPLAY_VERSION="<release-version>"
sudo mkdir -p /srv/homiplay/{data,logs,ssl}

docker run -d \
  --name homiplay \
  --restart unless-stopped \
  --privileged \
  --network host \
  -e HOMIPLAY_LOGIN_EMAIL \
  -e HOMIPLAY_LOGIN_PASSWORD \
  -e MGMT_PORT_HTTP=18081 \
  -e NGINX_PORT_HTTP=18080 \
  -e NGINX_PORT_HTTPS=18443 \
  -e NGINX_LISTEN_IP=127.0.0.1 \
  -v /srv/homiplay/data:/var/lib/homiplay \
  -v /srv/homiplay/logs:/var/log/homiplay \
  -v /srv/homiplay/ssl:/etc/nginx/ssl \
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
| `-e HOMIPLAY_LOGIN_EMAIL` | Passes the HomiPlay email from the shell into the container for startup login. |
| `-e HOMIPLAY_LOGIN_PASSWORD` | Passes the password from the shell into the container; set it together with the email. |
| `-e MGMT_PORT_HTTP=18081` | Sets the HomiPlay daemon management HTTP port. Do not expose this port directly to the public network. |
| `-e NGINX_PORT_HTTP=18080` | Sets the Nginx HTTP port, normally used to redirect HTTP requests to HTTPS. |
| `-e NGINX_PORT_HTTPS=18443` | Sets the Nginx HTTPS port used by external clients to access the Web Server. |
| `-e NGINX_LISTEN_IP=127.0.0.1` | Sets the IPv4 address Nginx binds to; the image default is `0.0.0.0` (all IPv4 interfaces plus IPv6 `[::]`), while this example uses `127.0.0.1` (loopback only). In host mode, consider setting a LAN IP (e.g., `172.30.1.23`) or `127.0.0.1` to avoid public exposure (which also drops the IPv6 `[::]` listener); the container fails to start if the IPv4 format is invalid. |
| `-v /srv/homiplay/data:/var/lib/homiplay` | Persists HomiPlay runtime data and configuration in a host directory so it survives container recreation. |
| `-v /srv/homiplay/logs:/var/log/homiplay` | Persists HomiPlay daemon and service logs in a host directory. |
| `-v /srv/homiplay/ssl:/etc/nginx/ssl` | Persists Nginx certificates and SSL files; the entrypoint creates a self-signed certificate on first start when no certificate exists. |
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
      HOMIPLAY_LOGIN_EMAIL: "${HOMIPLAY_LOGIN_EMAIL:-}"
      HOMIPLAY_LOGIN_PASSWORD: "${HOMIPLAY_LOGIN_PASSWORD:-}"
      MGMT_PORT_HTTP: "18081"
      NGINX_PORT_HTTP: "18080"
      NGINX_PORT_HTTPS: "18443"
      # Nginx bind IPv4: 0.0.0.0 (all), 127.0.0.1 (local only) or a host IP
      NGINX_LISTEN_IP: "127.0.0.1"
    volumes:
      - /srv/homiplay/data:/var/lib/homiplay
      - /srv/homiplay/logs:/var/log/homiplay
      - /srv/homiplay/ssl:/etc/nginx/ssl
~~~

### Mount host directories

The examples above use bind mounts: the left side of `:` is an **absolute path on the Docker host**, and the right side is the path inside the container. Replace `/srv/homiplay` with the actual NAS/host location and create the directories first:

~~~bash
sudo mkdir -p /srv/homiplay/{data,logs,ssl}
~~~

To let HomiPlay access another host directory, add this to `docker run`:

~~~bash
-v /volume1/shared:/mnt/shared
~~~

Or add it under Compose's `services.homiplay.volumes`:

~~~yaml
      - /volume1/shared:/mnt/shared
~~~

Select the container path `/mnt/shared` in HomiPlay. Replace `/volume1/shared` with an existing directory on the host. Access is read/write by default; use `/volume1/shared:/mnt/shared:ro` for read-only access. Host permissions/ACLs must also allow access. Mounting a directory does not automatically share it; configure its share or receive location in HomiPlay.

Existing named-volume data is not copied to a bind mount automatically; back up and migrate it before switching. `docker compose down -v` does not delete files in host bind-mount directories.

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
