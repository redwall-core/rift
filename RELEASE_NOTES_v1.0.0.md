# Rift v1.0.0 (Windows x64)

First public release of **Rift** — a lightweight native proxy client for Windows 10 and Windows 11 (x64) powered by **Xray** and **xwall**.

## Highlights

- **Dual-Core Protocols:** `VLESS` (`REALITY`, `XHTTP`, `XDRIVE`), `VMess` (`HTTPUpgrade`, `WS`), `Trojan`, `Shadowsocks`, `Hysteria2`, `WireGuard`, plus `xwall` (`H2`, `XMINE`, `XDrop`).
- **Interception & Routing:** System Proxy, `TUN` (via isolated `RiftTunService` with crash-safe DNS/route rollback), and **Both**; `Rule`, `Global`, and `Direct` routing modes.
- **Hybrid Standalone + Groups:** Support for flat server lists and Clash/Mihomo `proxy-groups`, 3-layer routing rules, domain DNS routing, and drag-and-drop **App Flows** for Windows processes.
- **Subscriptions & Security:** URI, Base64, Xray JSON, Clash/Mihomo YAML, Happ/Incy/3x-ui headers, `x-rift-config`, encrypted `RIFT1` envelopes, and compact `RSK1` keys (DPAPI-protected on Windows).
- **Diagnostics & Efficiency:** Dual ping, speed test, 12-service availability & region check, live connection monitor with per-app VPN/Direct stats, offline route map with `tracert`, and **Lightweight Mode** in the system tray.

## Choosing a Build

- **`Rift_1.0.0_x64-setup.exe`** — Recommended installer (`Program Files`). Supports all modes including `TUN` and `Both`.
- **`Rift_1.0.0_x64-portable.zip`** — Portable archive without installation (System Proxy mode; `RiftTunService` requires installation in `Program Files`).

## Checksums (SHA-256)

```text
48dd6a45b40fe5152c34af2acaf9867192254fa36bb262b8364676fd9e83e115  Rift_1.0.0_x64-setup.exe
7eddf3a980f176e9a648fec3fe8176dd0df62e13c59ea394a5724851852339b1  Rift_1.0.0_x64-portable.zip
```
