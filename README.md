<div align="center">

# Surn

### Deploy your applications on your own server.

A self-hosted deployment and operations panel, delivered as a single executable with an embedded web interface.

[![Latest release](https://img.shields.io/github/v/release/TolgaNogay/surn-releases?label=stable&color=0f766e)](https://github.com/TolgaNogay/surn-releases/releases/latest)
[![Platforms](https://img.shields.io/badge/platforms-Linux%20%7C%20macOS-0f766e)](#supported-platforms-and-downloads)
[![Architectures](https://img.shields.io/badge/architectures-amd64%20%7C%20arm64-0f766e)](#supported-platforms-and-downloads)

[Website](https://surn.dev) · [Documentation](https://surn.dev/docs) · [Downloads](https://github.com/TolgaNogay/surn-releases/releases/latest) · [Release history](https://github.com/TolgaNogay/surn-releases/releases) · [Türkçe](#türkçe-kullanım-rehberi)

</div>

---

## About this repository

This is the **public binary distribution repository** for Surn. Each release provides the executables and a `checksums.txt` file. The panel's source code and development toolchain are not included here.

**You do not need to clone a repository, sign in to GitHub, or install Go or Node.js to use a published binary.** The web panel is already embedded, and Surn stores panel data in SQLite instead of requiring a separate database server. Git and a running Docker engine are required to build and deploy your applications.

The latest stable release verified for this guide is **[v0.4.0](https://github.com/TolgaNogay/surn-releases/releases/tag/v0.4.0)**, published on December 22, 2026. The badge and `/releases/latest` links follow the newest stable release; version-pinned examples below deliberately use `v0.4.0`.

## Contents

- [What Surn does](#what-surn-does)
- [Quick start on Linux](#quick-start-on-linux)
- [Requirements and network access](#requirements-and-network-access)
- [Supported platforms and downloads](#supported-platforms-and-downloads)
- [Manual installation and checksum verification](#manual-installation-and-checksum-verification)
- [First login and first deployment](#first-login-and-first-deployment)
- [Configuration reference](#configuration-reference)
- [Service management and logs](#service-management-and-logs)
- [Panel HTTPS and reverse proxies](#panel-https-and-reverse-proxies)
- [Updating Surn](#updating-surn)
- [Backups and recovery](#backups-and-recovery)
- [CLI reference](#cli-reference)
- [Troubleshooting](#troubleshooting)
- [Frequently asked questions](#frequently-asked-questions)
- [Türkçe kullanım rehberi](#türkçe-kullanım-rehberi)

## What Surn does

| Area | Capabilities |
| --- | --- |
| Applications | Organize projects and environments; deploy Git repositories with a Dockerfile or a supported automatic build plan. |
| Deployments | Follow build logs, check readiness, switch traffic after a new version passes its health check, and roll back application releases. |
| Domains | Manage multiple domains, application routing, redirects and automatic HTTPS through Caddy. |
| Configuration | Manage app, project and global environment variables, build-time secrets and SSH deploy keys. |
| Operations | Inspect host/container resource use, application and deployment logs, container files and web terminal sessions. |
| Notifications | Configure delivery channels and inspect delivery history. |
| Account security | Use passwords, authenticator-based two-factor authentication, recovery codes, passkeys, sessions and audit records. |
| Panel backups | Schedule SQLite snapshots to local or S3 destinations with retention settings. |
| Updates | Check release information and install or schedule supported managed-service updates. |

### Added in v0.4.0

- **Application volume backups:** create, verify, download, restore and delete local managed-volume archives. Restoring requires password confirmation and creates a safety archive before changing data.
- **Scheduled application tasks:** configure cron schedules, time zones and timeouts, run commands on demand, pause schedules and inspect recent results.
- **Application tags and readiness checks:** organize apps and review saved configuration before starting a deployment.
- **Passkeys and required team 2FA:** use supported device authentication and enforce authenticator enrollment for teams.
- **Platform discovery:** inspect Coolify or Dokploy resources, or paste Compose configuration, to prepare a Surn draft. Discovery does not deploy or modify the source platform and does not import secrets.
- **More MCP monitoring tools**, an updated overview dashboard and a configurable support page.

Read the [complete v0.4.0 release notes](https://github.com/TolgaNogay/surn-releases/releases/tag/v0.4.0) for scope and limitations.

<details>
<summary>See the panel</summary>

### Projects and overview

![Surn project overview](https://surn.dev/screenshots/overview.png)

### Deployments and build logs

![Surn deployments and build logs](https://surn.dev/screenshots/deployments.png)

### Host and container resources

![Surn resource monitoring](https://surn.dev/screenshots/monitoring.png)

Screenshots show example data. For the current workflows, see the [user guide](https://surn.dev/docs).

</details>

## Quick start on Linux

Run on the server where you want Surn installed:

```bash
curl -fsSL https://surn.dev/install.sh | bash
```

To install **v0.4.0 specifically**, put the version on the `bash` side of the pipe:

```bash
curl -fsSL https://surn.dev/install.sh | SURN_VERSION=v0.4.0 bash
```

The installer:

1. Detects Linux/macOS and the machine architecture.
2. Requests `sudo` privileges when needed.
3. Installs Docker on Linux if it is missing.
4. Downloads the matching executable and `checksums.txt` from this repository.
5. Verifies the executable's SHA-256 checksum.
6. Installs the executable at `/usr/local/bin/surn`.
7. Creates and enables `surn.service` on Linux systems with systemd.
8. Prints the panel address and administrator setup link.

The installer does **not** install Git. Ensure Git is available before deploying a repository.

Check the installed version and service:

```bash
surn version
sudo systemctl status surn --no-pager
```

Use the printed setup link to create your administrator account. Do not publish or share that link. For an Internet-facing installation, configure [panel HTTPS](#panel-https-and-reverse-proxies) before using the panel over an untrusted network.

To inspect the installer before running it:

```bash
curl -fsSL https://surn.dev/install.sh -o surn-install.sh
less surn-install.sh
SURN_VERSION=v0.4.0 bash surn-install.sh
```

## Requirements and network access

| Requirement | Notes |
| --- | --- |
| Operating system | Linux for server deployments; macOS binaries are also provided for local use with a compatible Docker engine. |
| CPU | `amd64` / x86-64 or `arm64` / AArch64. |
| Shell and downloads | Bash, curl and standard system utilities for the installer. |
| Permissions | Root or sudo for `/usr/local/bin`, systemd setup and Docker installation. |
| Git | Required on the host for repository deployments. |
| Docker | A running, accessible Docker engine. On macOS, start OrbStack or Docker Desktop separately. |
| Persistent storage | Keep Surn's data directory and application volumes on persistent storage. |
| Capacity | Size CPU, RAM and free disk space for your builds, images, running apps and backups. Resource demand depends on the applications. |

The installer uses systemd when available. Without systemd, start Surn manually or configure your own process supervisor.

### Ports and outbound access

| Port or connection | Purpose |
| --- | --- |
| TCP `8000` by default | Panel access with the standard installer. Restrict access or put it behind HTTPS. |
| TCP `80` and `443` by default | Public HTTP/HTTPS for applications managed through Caddy. These ports must be available to the intended public proxy. |
| DNS | Application domains must resolve to the server receiving their traffic. |
| Outbound HTTPS | Needed for release downloads, repository access, image registries and configured integrations. |

`SURN_PORT` changes the installer's panel port. `SURN_HTTP_PORT` and `SURN_HTTPS_PORT` configure application traffic, not the panel port.

## Supported platforms and downloads

Choose an asset based on the target machine, not the computer you download it from.

| Target | Typical `uname -m` | Executable |
| --- | --- | --- |
| Linux x86-64 | `x86_64` | [surn-linux-amd64](https://github.com/TolgaNogay/surn-releases/releases/latest/download/surn-linux-amd64) |
| Linux ARM64 | `aarch64` / `arm64` | [surn-linux-arm64](https://github.com/TolgaNogay/surn-releases/releases/latest/download/surn-linux-arm64) |
| macOS Intel | `x86_64` | [surn-darwin-amd64](https://github.com/TolgaNogay/surn-releases/releases/latest/download/surn-darwin-amd64) |
| macOS Apple Silicon | `arm64` | [surn-darwin-arm64](https://github.com/TolgaNogay/surn-releases/releases/latest/download/surn-darwin-arm64) |

- [Latest checksums.txt](https://github.com/TolgaNogay/surn-releases/releases/latest/download/checksums.txt)
- [Pinned v0.4.0 downloads and notes](https://github.com/TolgaNogay/surn-releases/releases/tag/v0.4.0)
- [All releases](https://github.com/TolgaNogay/surn-releases/releases)

Assets are standalone executables, not `.tar.gz` archives. There is no Windows executable in the verified v0.4.0 asset set.

## Manual installation and checksum verification

Use this when you want to stage a specific executable yourself. The following example downloads **Linux amd64 v0.4.0**. Change `surn_asset` to the matching filename in the platform table for another target.

```bash
mkdir -p surn-download
cd surn-download

surn_release=v0.4.0
surn_asset=surn-linux-amd64
surn_base="https://github.com/TolgaNogay/surn-releases/releases/download/${surn_release}"

curl -fL "${surn_base}/${surn_asset}" -o "$surn_asset"
curl -fL "${surn_base}/checksums.txt" -o checksums.txt

awk -v asset="$surn_asset" '$2 == asset { print }' checksums.txt > selected-checksum.txt
test -s selected-checksum.txt
```

Verify the downloaded file **before executing or installing it**:

```bash
# Linux
sha256sum -c selected-checksum.txt
```

```bash
# macOS: use this instead of sha256sum
shasum -a 256 -c selected-checksum.txt
```

The selected executable must report `OK`. Stop if the checksum entry is missing or verification fails. Download the executable and checksum file from the **same release**.

For a **new installation**, install the verified executable:

```bash
chmod +x "$surn_asset"
./"$surn_asset" version
sudo install -m 0755 "$surn_asset" /usr/local/bin/surn
```

Manual installation does not create a service. To run in the foreground with a user-writable data directory:

```bash
# Linux
SURN_DATA_DIR="$HOME/.local/share/surn" surn serve
```

```bash
# macOS: start your Docker engine first
SURN_DATA_DIR="$HOME/.surn" surn serve
```

Foreground mode listens on `127.0.0.1:8000` by default. Docker access must be available to the user running Surn. Use the [update procedure](#updating-surn) when replacing an existing installation.

## First login and first deployment

1. Open the one-time administrator setup link printed by the installer or foreground process.
2. Create the initial administrator account. Public registration closes after the first administrator is created.
3. Set the correct public panel URL and configure HTTPS for remote use.
4. Create a project and an environment, such as `production`.
5. Add an application, its Git repository and its branch. Configure an SSH deploy key for private repositories.
6. Configure the internal application port and environment variables. The app must listen on `0.0.0.0` inside its container.
7. Add persistent storage for files that must survive a new deployment.
8. Add a domain and point its DNS records to the correct server.
9. Start deployment and follow the build and health-check logs.

Surn uses a repository's Dockerfile when present. Supported automatic build plans cover Next.js, Node.js, Go and static HTML projects. Use a Dockerfile for applications that need a custom build/runtime setup.

Traffic switches after the new container passes its health check. A passing health check does not validate every business operation in your app; choose a meaningful readiness endpoint.

## Configuration reference

### Installer options

Set these for the process running `install.sh`:

| Variable | Default | Purpose |
| --- | --- | --- |
| `SURN_VERSION` | `latest` | Release to download. Accepts `v0.4.0` or `0.4.0`. |
| `SURN_PORT` | `8000` | Panel port written into the generated service configuration. |
| `SURN_DATA_DIR` | `/var/lib/surn` | Data directory used by the installer. |

Example for a **fresh Linux installation** using a different panel port:

```bash
curl -fsSL https://surn.dev/install.sh | SURN_VERSION=v0.4.0 SURN_PORT=8080 bash
```

Changing `SURN_DATA_DIR` does not migrate an existing installation. Keep the same data directory during upgrades and account recovery.

### Runtime options

These configure `surn serve` and, where relevant, the recovery commands:

| Variable | Default | Purpose |
| --- | --- | --- |
| `SURN_ADDR` | `127.0.0.1:8000` | Panel bind address when running the binary directly. |
| `SURN_DATA_DIR` | Linux: `/var/lib/surn`; macOS: `~/.surn` | Panel database, encryption key and other panel-managed data. |
| `SURN_URL` | Derived from the listening address | Public panel URL used in generated links and origin checks. |
| `SURN_TRUSTED_PROXIES` | Empty; loopback inferred in a supported local HTTPS-proxy configuration | Comma-separated trusted proxy IPs/CIDRs; accepts `loopback` and `private`. Prefer the narrowest matching scope. |
| `SURN_TLS_CERT` | Empty | PEM certificate path for direct panel HTTPS. Must be used with `SURN_TLS_KEY`. |
| `SURN_TLS_KEY` | Empty | PEM private key path for direct panel HTTPS. Must be used with `SURN_TLS_CERT`. |
| `SURN_HTTP_PORT` | `80` | HTTP port for the application proxy. |
| `SURN_HTTPS_PORT` | `443` | HTTPS port for the application proxy. |

**Installer behavior differs from the binary default:** the generated Linux service binds to `0.0.0.0:${SURN_PORT}` and sets `SURN_URL` to the detected public IP over HTTP. Configure the service for your actual access model.

## Service management and logs

For Linux installations managed by the standard service:

```bash
sudo systemctl status surn --no-pager
sudo journalctl -u surn -n 100 --no-pager
sudo journalctl -u surn -f
```

Routine controls:

```bash
sudo systemctl restart surn
sudo systemctl stop surn
sudo systemctl start surn
```

Inspect the effective service configuration:

```bash
sudo systemctl cat surn
```

Use a systemd override for local configuration:

```bash
sudo systemctl edit surn
```

After changing an override:

```bash
sudo systemctl daemon-reload
sudo systemctl restart surn
```

## Panel HTTPS and reverse proxies

Application HTTPS and panel HTTPS are separate configurations. Connecting an app domain does not automatically secure the panel's administration address.

For an HTTPS reverse proxy on the same host, an example `surn.service` override is:

```ini
[Service]
Environment="SURN_ADDR=127.0.0.1:8000"
Environment="SURN_URL=https://panel.example.com"
Environment="SURN_TRUSTED_PROXIES=loopback"
```

Replace `panel.example.com`, then configure your existing HTTPS proxy to forward that hostname to `127.0.0.1:8000`. Preserve the original host/protocol information and support WebSocket upgrades for the web terminal. If the proxy is on another machine or inside a separate container network, use the actual reachable upstream and the actual trusted proxy addresses.

Surn's application proxy also uses ports `80` and `443` by default. Plan one coherent public proxy setup; do not start a second listener on occupied ports.

For direct TLS, provide both `SURN_TLS_CERT` and `SURN_TLS_KEY` and set an `https://` `SURN_URL`. Surn must be able to read the certificate and key. Passkeys need a compatible HTTPS origin, or `localhost` for development; registration using a plain IP address is not supported.

## Updating Surn

### Managed-service updates

For Linux installations actually running as `surn.service`, use the panel's update center when supported. It can install now or schedule an update. The updater downloads the selected release, verifies its checksum and reported version, creates a panel database backup, preserves the previous executable and restarts the service.

Automatic binary installation from the panel is not supported for arbitrary foreground processes, custom service names or macOS installations.

Before any upgrade, preserve your panel data and key, application volumes and external database backups. Read the target release notes for migrations and compatibility changes.

### Manual update of a systemd installation

1. Download and verify the desired executable using the [manual download steps](#manual-installation-and-checksum-verification). Do not replace the running executable yet.
2. Back up the current data and service configuration. Use your actual `SURN_DATA_DIR`.
3. Stop the panel, keep a copy of its executable, install the verified new executable and start it again.

For the standard Linux path, with `surn_asset` still pointing to your verified download:

```bash
sudo systemctl stop surn
sudo cp -p /usr/local/bin/surn /usr/local/bin/surn.before-update
sudo install -m 0755 "$surn_asset" /usr/local/bin/surn
sudo systemctl start surn

surn version
sudo systemctl status surn --no-pager
sudo journalctl -u surn -n 100 --no-pager
```

For a foreground or other supervised installation, stop the panel using its normal supervisor, replace the verified binary and restart with the same environment and data directory.

Re-running the installer is not a complete substitute for a controlled upgrade: it rewrites the generated service unit, and `systemctl enable --now` does not restart an already running service. Preserve custom configuration and explicitly restart when needed.

### Rollback considerations

Application release rollback and panel binary rollback are different operations. An application rollback does not undo database schema changes or restore persistent application data.

A previous panel binary may not understand a database migrated by a newer version. Do not assume replacing the executable alone is safe. Keep the matching pre-upgrade database, encryption key and configuration, and review the release notes before attempting a downgrade.

## Backups and recovery

### What needs backing up?

| Data | Backup approach | Scope |
| --- | --- | --- |
| Panel SQLite database | Panel backup settings; local or S3 targets, schedules and retention | Panel records and settings; not all host/application data. |
| `secret.key` | Separate protected backup with the corresponding panel data | Needed to open encrypted settings after recovery. A `.db` file alone is insufficient. |
| Managed application volume | App Backups in v0.4.0, plus a copy stored off the server | One supported local Docker volume per archive. |
| External databases, Compose volumes and bind mounts | Separate backup process appropriate to the data | Not covered by the app-volume feature. |
| Service/proxy configuration | Preserve systemd overrides, proxy configuration and certificate management details | Needed to reproduce the deployment environment. |

For a consistent filesystem copy of the standard panel data directory, stop the panel before archiving. This example writes a root-readable archive under `/root`:

```bash
sudo systemctl stop surn
sudo sh -c 'umask 077; tar -C /var/lib -czf "/root/surn-data-$(date +%Y%m%d-%H%M%S).tar.gz" surn'
sudo systemctl start surn
```

Adjust the source directory for custom installations. This archives panel data; Docker volumes and external databases still need their own backups. Store a protected copy off the server and verify your restore process before depending on it.

### Application backup and task limits in v0.4.0

- App backups support **local managed Docker volumes**. Stop the application before backing up or restoring its volume.
- Remote servers, Compose volumes and external bind mounts are outside the app-backup scope.
- Each archive covers one volume. App settings, environment variables, images and external databases are excluded.
- The compressed and uncompressed archive limits are **5 GiB**. Backups are local; download copies for protection from server loss.
- Scheduled/S3 application-volume backups are not provided by this feature. Panel SQLite backup scheduling is separate.
- Scheduled commands run in deployed local, non-Compose app containers. The image needs `sh`, `setsid`, `timeout` and writable `/tmp`.
- Task timeouts are **5–3600 seconds**. The latest **50** run records per task are retained, with bounded output. Missed runs while the panel is stopped are not replayed.

### Administrator recovery

Run recovery commands on the server with the **same data directory as the running panel**:

```bash
sudo env SURN_DATA_DIR=/var/lib/surn surn setup-link
sudo env SURN_DATA_DIR=/var/lib/surn surn reset-password
sudo env SURN_DATA_DIR=/var/lib/surn surn disable-2fa
```

These are separate actions: use only the command you need. `setup-link` is for initial administrator registration; it is not a password-reset link. `reset-password` changes the administrator password and signs out active sessions. `disable-2fa` is for losing access to both the authenticator and recovery codes.

An unexpected “no admin account” message often means the command is reading the wrong data directory. Check the service configuration before creating or changing another installation.

## CLI reference

| Command | Purpose |
| --- | --- |
| `surn version` | Print the installed version. |
| `surn serve` | Start the panel and its background workers. |
| `surn setup-link` | Show the initial administrator setup link. |
| `surn reset-password` | Interactively reset the administrator password and revoke sessions. |
| `surn disable-2fa` | Disable authenticator-based two-factor login for account recovery. |

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Download returns 404 | Confirm the release tag exists and the asset filename exactly matches the platform table. Use `v0.4.0`, not `v4`. |
| `Exec format error` / wrong CPU type | Check `uname -s` and `uname -m`; use the matching OS and architecture. |
| Checksum verification fails | Stop. Re-download the executable and checksums from the same release and verify again. |
| Permission denied in the data directory | Check the effective service user and `SURN_DATA_DIR`. The default Linux directory generally needs appropriate elevated ownership/access. |
| Docker is unavailable | Start the Docker engine and check whether the Surn process can access it. On macOS, start OrbStack or Docker Desktop first. |
| Git deployment fails | Check Git is installed, repository/branch spelling, SSH deploy-key access and build logs. |
| App starts but never becomes ready | Check the configured internal port, the app's `0.0.0.0` bind address and the health-check endpoint. |
| Panel cannot be reached | Check `systemctl status`, service logs, `SURN_ADDR`, firewall rules and the configured panel port. |
| Domain or certificate does not work | Check DNS records, application state, public proxy ownership and reachability of ports `80`/`443`. |
| Passkey registration is unavailable | Use a supported HTTPS hostname or localhost, check `SURN_URL`, and ensure passkeys are enabled. |
| Updated file but the old version still runs | Restart the actual service and check its `ExecStart`; it may still be running the previous process or another executable path. |
| Recovery says no administrator exists | Confirm recovery commands use the same data directory as the service. |
| Account reset seems unrelated to the panel | Inspect `systemctl cat surn` and verify `SURN_DATA_DIR` before making more changes. |

When reporting a problem, include the Surn version, OS/architecture, installation method, failed action and relevant redacted logs. Never include passwords, private keys, setup links, environment secrets or an unredacted data archive.

## Frequently asked questions

**Do I need Go, Node.js or an external database server?**

No. Published binaries include the panel and use SQLite. Git and Docker are required for deployments.

**Is cloning this repository enough to install the panel?**

No. It is a distribution repository. Use the installer or download a release executable.

**Is the self-hosted edition free?**

The website describes the core self-hosted panel and deployment features as free. See [current pricing and support options](https://surn.dev/pricing) for the offering.

**Will stopping the panel stop my applications?**

Application containers and the application proxy are separate processes. Stopping the panel normally leaves them running, but panel-driven deployments, scheduled commands and monitoring do not continue while the panel is stopped.

**Does “zero downtime” cover database migrations?**

No. Health-checked traffic switching does not make incompatible schema or data changes reversible. Plan application/database compatibility separately.

**Where should I look for current behavior and changes?**

Use the [documentation](https://surn.dev/docs) and the notes attached to the exact [release](https://github.com/TolgaNogay/surn-releases/releases) you are installing.

---

## Türkçe kullanım rehberi

### Bu depo ne içeriyor?

Bu depo Surn'un **herkese açık hazır çalıştırılabilir dosyalarını** ve `checksums.txt` doğrulama dosyasını dağıtır. Panelin kaynak kodunu içermez. Kurulum için özel kaynak depoyu klonlamana, GitHub'a giriş yapmana, Go veya Node.js kurmana gerek yoktur. Panelin arayüzü çalıştırılabilir dosyanın içindedir; panel verileri SQLite'ta saklanır.

Bu rehber hazırlanırken doğrulanan son kararlı sürüm **v0.4.0**'dır. Güncel sürüm için [Releases](https://github.com/TolgaNogay/surn-releases/releases/latest) sayfasını kontrol et.

### Linux'ta hızlı kurulum

En güncel kararlı sürüm:

```bash
curl -fsSL https://surn.dev/install.sh | bash
```

Özellikle v0.4.0:

```bash
curl -fsSL https://surn.dev/install.sh | SURN_VERSION=v0.4.0 bash
```

Kurulum betiği platformu algılar, uygun dosyayı indirir, SHA-256 kontrolünü yapar ve `/usr/local/bin/surn` yoluna kurar. Linux'ta Docker yoksa kurar; systemd varsa `surn.service` servisini oluşturur ve başlatır. Gerektiğinde sudo yetkisi ister. **Git'i ayrıca kurmalısın.**

Kurulum bitince terminaldeki panel adresini ve tek kullanımlık yönetici oluşturma bağlantısını aç. İlk yönetici oluşturulunca herkese açık kayıt kapanır. Kurulum bağlantısını paylaşma.

```bash
surn version
sudo systemctl status surn --no-pager
sudo journalctl -u surn -n 100 --no-pager
```

### Platform seçimi ve elle kurulum

| Sistem | Dosya |
| --- | --- |
| Linux Intel/AMD x86-64 | `surn-linux-amd64` |
| Linux ARM64 | `surn-linux-arm64` |
| macOS Intel | `surn-darwin-amd64` |
| macOS Apple Silicon | `surn-darwin-arm64` |

`uname -s` ve `uname -m` ile hedef sistemi kontrol et. [Dosyalar tablosundaki](#supported-platforms-and-downloads) bağlantılardan indir. Dosyalar arşiv değil, doğrudan çalıştırılabilir dosyadır.

[Elle kurulum bölümündeki](#manual-installation-and-checksum-verification) komutlarda sürüm ve platformu seç. Aynı sürümden `checksums.txt` indir; Linux'ta `sha256sum -c`, macOS'ta `shasum -a 256 -c` ile seçtiğin dosyayı doğrula. Kontrol başarısızsa dosyayı çalıştırma.

macOS'ta OrbStack veya Docker Desktop ayrıca çalışmalıdır. systemd olmayan kurulumlarda paneli ön planda veya kendi süreç yöneticinle başlat:

```bash
SURN_DATA_DIR="$HOME/.surn" surn serve
```

### İlk uygulamayı yayınlama

1. Yönetici hesabını oluştur, uzaktan erişim için panel HTTPS ayarlarını tamamla.
2. Proje ve ortam oluştur; uygulamanın Git deposunu ve dalını ekle.
3. Özel depo kullanıyorsan SSH dağıtım anahtarını yapılandır.
4. Container iç portunu, ortam değişkenlerini ve kalıcı depolamayı ayarla.
5. Uygulamanın container içinde `0.0.0.0` üzerinde dinlediğini doğrula.
6. Domainin DNS kayıtlarını doğru sunucuya yönlendir.
7. Yayınla ve derleme/sağlık kontrolü kayıtlarını izle.

Depoda Dockerfile varsa onunla derlenir. Desteklenen Next.js, Node.js, Go ve statik HTML projeleri için otomatik derleme planı kullanılabilir. Yeni sürüm sağlık kontrolünü geçmeden trafik ona aktarılmaz.

### Ayarlar ve ağ erişimi

- `SURN_VERSION`: Kurulumda indirilecek sürüm; varsayılan `latest`.
- `SURN_PORT`: Kurulum betiğinin panel portu; varsayılan `8000`.
- `SURN_ADDR`: Doğrudan çalıştırılan panelin dinleme adresi; varsayılan `127.0.0.1:8000`.
- `SURN_DATA_DIR`: Panel veri dizini; Linux'ta `/var/lib/surn`, macOS'ta `~/.surn`.
- `SURN_URL`: Bağlantılarda kullanılacak gerçek panel adresi.
- `SURN_TRUSTED_PROXIES`: Güvenilen ters proxy adresleri/ağları.
- `SURN_TLS_CERT` ve `SURN_TLS_KEY`: Doğrudan panel HTTPS kullanımı için birlikte verilir.
- `SURN_HTTP_PORT` / `SURN_HTTPS_PORT`: Uygulama proxy portları; varsayılan `80` / `443`.

**Kurulum betiği ile doğrudan çalıştırmanın varsayılanları farklıdır.** Betik Linux servisinde `0.0.0.0:8000` üzerinden HTTP erişimi açar. İnternete açık yönetim panelini HTTPS arkasına al ve erişimi sınırla. Uygulama domaini için otomatik HTTPS tanımlamak panel adresini kendiliğinden güvenli hale getirmez.

systemd ayarları için `sudo systemctl edit surn` kullan. Ardından `sudo systemctl daemon-reload` ve `sudo systemctl restart surn` çalıştır. Yerel HTTPS proxy örneği ve port çakışmaları için [panel HTTPS bölümüne](#panel-https-and-reverse-proxies) bak.

### Güncelleme

Standart Linux `surn.service` kurulumu için destekleniyorsa panelin güncelleme merkezini kullan. Şimdi yükleme veya zamanlama yapılabilir. macOS, özel servis adı ve ön planda çalıştırılan kurulumlar için elle güncelleme gerekir.

Elle güncellemede önce yeni dosyayı indirip doğrula; panel verisini, `secret.key` dosyasını ve servis ayarlarını yedekle. Servisi durdur, mevcut binary'nin kopyasını sakla, yeni binary'yi kur ve aynı veri diziniyle yeniden başlat. [Güncelleme bölümünde](#updating-surn) komutlar bulunur.

Kurulum betiğini tekrar çalıştırmak servis dosyasını yeniden yazar. Ayrıca `systemctl enable --now`, zaten çalışan bir servisi yeniden başlatmaz. Özel ayarlarını koru ve gerektiğinde açıkça yeniden başlat.

Yeni sürüm veritabanı şemasını değiştirmiş olabilir. Yalnızca eski binary'yi geri koymanın güvenli olduğunu varsayma; sürüm notlarını ve sürümle eşleşen veri yedeğini değerlendir.

### Yedekleme ve hesap kurtarma

**Panel yedeği ve uygulama verisi yedeği farklıdır.** Ayarlar → Yedekleme panelin SQLite veritabanı içindir. `secret.key` dosyasını da güvenli ve ayrı sakla; yalnızca `.db` dosyası şifreli ayarları kurtarmaya yetmez.

v0.4.0 uygulama yedekleri yerel, yönetilen Docker volume'leri içindir. Uygulamayı durdurup yedek al; her arşiv bir alanı kapsar ve boyut sınırı sıkıştırılmış/açılmış halde 5 GiB'dır. Uzak sunucular, Compose volume'leri, bind mount'lar, uygulama ayarları ve harici veritabanları bu kapsama girmez. Yerel arşivlerin kopyasını sunucu dışında sakla. Uygulama volume'leri için otomatik/S3 yedekleme bu özellikte yoktur.

Kurtarma için gereken tek komutu, servisin kullandığı veri diziniyle çalıştır:

```bash
# İlk yönetici hesabını oluşturma bağlantısı
sudo env SURN_DATA_DIR=/var/lib/surn surn setup-link

# Yönetici şifresini değiştirme; açık oturumlar kapanır
sudo env SURN_DATA_DIR=/var/lib/surn surn reset-password

# Doğrulayıcı ve yedek kodlar kaybolduğunda TOTP'yi kapatma
sudo env SURN_DATA_DIR=/var/lib/surn surn disable-2fa
```

Özel veri dizini kullanıyorsan `/var/lib/surn` yerine onu yaz. “Yönetici yok” hatasında önce `sudo systemctl cat surn` ile gerçek veri dizinini kontrol et.

### Sık karşılaşılan sorunlar

- **İndirme 404:** Sürüm etiketi `v0.4.0` olmalı; `v4` değil. Dosya adını platform tablosuyla karşılaştır.
- **Yanlış CPU/çalıştırma hatası:** İşletim sistemi ve mimariye uygun binary seç.
- **Docker bulunamıyor:** Docker motorunun çalıştığını ve Surn sürecinin erişebildiğini doğrula.
- **Yayın hazır olmuyor:** İç portu, `0.0.0.0` dinleme adresini ve sağlık kontrolü yolunu kontrol et.
- **Domain/HTTPS açılmıyor:** DNS'i, uygulamanın durumunu, proxy yapılandırmasını ve `80`/`443` portlarını kontrol et.
- **Güncellemeden sonra eski sürüm:** Gerçek servisi yeniden başlat; `ExecStart` yolunu ve `surn version` çıktısını kontrol et.
- **Passkey eklenmiyor:** HTTPS alan adı veya geliştirme için localhost kullan; `SURN_URL` ve passkey ayarını kontrol et.

Daha fazla bilgi: [Türkçe/İngilizce dokümantasyon](https://surn.dev/docs), [sürüm notları](https://github.com/TolgaNogay/surn-releases/releases) ve [fiyatlandırma/destek seçenekleri](https://surn.dev/pricing).
