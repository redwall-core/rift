English | [Русский](README.ru.md)

![Rift](assets/banner.png)

**Rift** is a lightweight native proxy client for Windows 10 and Windows 11 (x64) built on **Xray** and **[xwall](https://github.com/redwall-core/xwall)**. It combines standalone and multi-outbound group routing, visual per-app traffic flows, and built-in network diagnostics in a minimal interface designed for low background overhead.

[Website](https://rift.redwall.run) · [Releases](https://github.com/redwall-core/rift/releases/latest) · [Provider Docs](https://rift.redwall.run/docs) · [Support Bot](https://t.me/RiftClientBot) · [xwall Protocol](https://github.com/redwall-core/xwall)

---

## Features

- **Hybrid Standalone + Group Mode:** Switch seamlessly between flat server lists and Clash/Mihomo-style `proxy-groups` (`select`, `url-test`, `fallback`) with per-group outbound routing.
- **Dual-Core Protocol Support:** Native `Xray` (`VLESS` with `REALITY` / `XHTTP` / `XDRIVE`, `VMess` with `HTTPUpgrade` / `WS`, `Trojan`, `Shadowsocks`, `Hysteria2`, `WireGuard`) alongside `xwall` (`H2`, `XMINE`, `XDrop`).
- **3-Layer Rules, Domain DNS & App Flows:** Prioritized routing (User rules → Subscription rules → Base GeoData rules), per-domain DNS routing, and drag-and-drop **App Flows** to route running Windows applications to specific tunnels, groups, or `DIRECT`.
- **Proxy, TUN & Combined Interception:** System Proxy, system-wide `TUN` via an isolated `RiftTunService` with crash-safe DNS/route rollback, or **Both** simultaneously.
- **Built-In Diagnostics:** Dual TCP/proxy latency checks, speed test, 12-service availability & region check, live connection monitor with per-app VPN vs. Direct breakdown, and an offline route map with on-demand `tracert`.
- **Subscriptions & Protection:** Compatible with URI lists, Base64, Xray JSON, Clash/Mihomo YAML, Happ/Incy/3x-ui headers, `x-rift-config`, encrypted `RIFT1` envelopes, and compact `RSK1` subscription keys (DPAPI-protected on Windows).
- **Lightweight Mode:** Unloads the WebView UI when minimized to the system tray while keeping the core tunnel active.

---

## Download

Latest builds for **Windows 10 / 11 (x64)** are available in [Releases](https://github.com/redwall-core/rift/releases/tag/v1.0.0):

- **[Rift_1.0.0_x64-setup.exe](https://github.com/redwall-core/rift/releases/download/v1.0.0/Rift_1.0.0_x64-setup.exe)** — Standard installer (`Program Files`). Required to install and use the `RiftTunService` for `TUN` and `Both` modes.
- **[Rift_1.0.0_x64-portable.zip](https://github.com/redwall-core/rift/releases/download/v1.0.0/Rift_1.0.0_x64-portable.zip)** — Portable archive without installation. Runs in System Proxy mode (`RiftTunService` installation is restricted to `Program Files`).
- **[SHA256SUMS.txt](https://github.com/redwall-core/rift/releases/download/v1.0.0/SHA256SUMS.txt)** — SHA-256 checksums for release verification.

<details>
<summary>Windows SmartScreen & SHA-256 Verification</summary>

On early releases, Windows SmartScreen may display an unrecognized publisher warning. Verify the file hash in PowerShell before running:

```powershell
Get-FileHash -Algorithm SHA256 .\Rift_1.0.0_x64-setup.exe
```

Compare the output against `SHA256SUMS.txt` from the release page, then click **More info → Run anyway**.

</details>

---

## Screenshots

### Home
![Rift Home](assets/home.png)

### Servers (Standalone & Groups)
| Standalone | Proxy Groups |
|---|---|
| ![Rift Servers](assets/servers.png) | ![Rift Proxy Groups](assets/servers-groups.png) |

### Routing Rules & Visual App Flows
| 3-Layer Rules | App Flows |
|---|---|
| ![Rift Rules](assets/rules.png) | ![Rift App Flows](assets/rules-flows.png) |

### Connections & Offline Route Map
| Live Connections | Route Map & Traceroute |
|---|---|
| ![Rift Connections](assets/connections.png) | ![Rift Route Map](assets/connections-map.png) |

### Diagnostics, Settings & Logs
| Speed & Service Check | Settings |
|---|---|
| ![Rift Diagnostics](assets/test.png) | ![Rift Settings](assets/settings.png) |

---

## About This Repository

This repository is maintained for public releases, documentation, and issue tracking ([Issues](https://github.com/redwall-core/rift/issues)). The Rift client source code is closed-source; the underlying `xwall` transport protocol is open-source at [redwall-core/xwall](https://github.com/redwall-core/xwall).
