# Changelog

All notable changes to **Rift** are documented in this file.

## [1.0.2] — 2026-12-29

### Windows x64 (`v1.0.2`)
- **High-Throughput TUN & Zero-Bottleneck Speedtest:** Raised default virtual TUN `MTU` to `9000` (6× fewer userspace gVisor packets per MB), removed HTTP/2 single-TCP multiplexing and per-chunk mutex contention in the built-in Speedtest (now 6 independent TCP streams with 256 KB buffers), and preserved `buf.TimeoutReader` delegation in `conntrack`.
- **Zero-Drop Live Routing & App Proxy Reload:** Changing routing rules, DNS rules, or per-app proxy modes (`Off` / `Bypass` / `Only Selected`) now updates the active router and connection tracker in-place without tearing down live outbound tunnels or dropping active games/sessions.
- **Target Group Selection in User Rules:** Added direct selection of active subscription proxy groups in the **Add Rule → Action** dropdown alongside `PROXY`, `DIRECT`, and `BLOCK`.
- **Cross-Platform Update Checker:** Desktop update checks now filter out Android-only releases (`android-*` / `.apk`-only) when querying GitHub Releases.

### Android (`v1.0.2` — Initial Public Release)
- **Native Kotlin + Jetpack Compose (Liquid Glass):** Full feature parity with Rift Desktop across Home, Servers (Standalone & Groups, Grid/List, multi-step drag reorder, sorting, custom server injection), Test (6-stream speed test + 12-service availability & region check), Rules (3-layer routing, DNS rules, App Proxy, App Flows, GeoData), Connections (Active/Closed/By App + offline route map), and Logs.
- **Isolated `:vpn` Process, MTU 9000 & Battery Efficiency:** Dedicated `:vpn` `VpnService` process with `MTU = 9000`, `GOMEMLIMIT=32MiB`, `GOGC=35`, screen-off idle pause, 60 s idle watchdog, bounded transient WakeLock, and **16 KB ELF + APK page alignment** for Android 15+.
- **All Major Architectures:** Ships signed APKs for `universal` (all Android 8.0+ devices), `arm64-v8a`, `armeabi-v7a`, and `x86_64`.
- **Offline QR Scanner & Live Notification:** Built-in CameraX + ZXing QR import (zero Google Play Services dependency), Quick Settings Tile, Android 13+ notification permission flow, and live speed/traffic/latency VPN notification.
- **Android GeoData & Bootstrap DNS Fix:** Added protected bootstrap DNS fallback (`1.1.1.1` / `8.8.8.8` / `77.88.8.8`) for Go's pure-Go resolver on Android so `geosite.dat` / `geoip.dat` updates and latency/traceroute checks work reliably without `/etc/resolv.conf`.

#### Checksums (SHA-256)
```text
f65c5d2171ed0fb9a55b11fb25f5c5ea96c4eef49e40615c1e41b315d3b895c3  Rift_1.0.2_x64-setup.exe
c67cd09fe44772164f6da954d8a513b5918f4148d34ec784613a0786cc471634  Rift_1.0.2_x64-portable.zip
557253d4f8aaa1d38278a32f33438477be122734f9533a58d02e28378e685db9  Rift_1.0.2_android-universal.apk
b767330a44c81de57a0bad8dcb61db7e6d850f5d3594f878a21354c1061d952f  Rift_1.0.2_android-arm64-v8a.apk
3fa7b293990a88576d813c01d3e49fc0c6be4b7e67c05a414955e0a3b2d379f1  Rift_1.0.2_android-armeabi-v7a.apk
74ce6ae8dbf67a2b034f9f53cf87a12a18dfaa4f9765222536d560eedcecf3f4  Rift_1.0.2_android-x86_64.apk
```

---

## [1.0.1] — 2026-12-28

### Windows x64
- **Native Maximized Window & Auto-Hide Taskbar:** Replaced exclusive fullscreen startup with native maximized mode so the Windows taskbar (including auto-hide taskbar) works on mouse hover; `F11` toggles true fullscreen. Eliminated the 1px white bottom sliver on Windows 11 via Win32 non-client painting (`SetWindowSubclass`).
- **Pure TUN Health & Live Telemetry:** Fixed false *"Tunnel not responding"* alerts in standalone `TUN` mode, added live traffic/connection counters and watchdog monitoring for pure `TUN`, and hardened `--tun-worker` crash detection in `RiftTunService`.
- **Conflicting Proxy Client Detection:** Added a dismissible Home warning banner when competing proxy clients (Clash Verge, Mihomo, v2rayN, Hiddify, NekoBox, sing-box, etc.) or competing local proxy ports are active.
- **Autostart, Silent Start & Single-Instance Focus:** Wired **Launch with Windows** directly to Windows autostart (`--minimized`), fixed shortcut activation bringing Rift out of the tray / LightWeight Mode, and prevented duplicate `onOpen` runs on window recreate.
- **UI & Installer Polish:** Migrated the Home crystal button to a 4×-supersampled HiDPI `<canvas>` for crisp edges at any DPI/zoom, added silent update notifications with a Home banner, converted the 12-service check to an async streaming worker pool, refined `Dark`/`Midnight`/`Light`/`Pastel` themes, and updated the NSIS installer with 7 languages and dark Liquid Glass artwork while preserving `RiftTunService` on upgrade.
- **Security Hardening:** Added explicit confirmation before executing external `rift://` deep links, protected unrecovered `sysproxy-backup.json` snapshots from accidental deletion, stripped `LANAuthPass` from backups, and masked HWID in diagnostic reports.

#### Checksums (SHA-256)
```text
9f1bdc9d8d082374c1f502b0b908b2ffed5fbb9ba31344955e7c105d0227d77f  Rift_1.0.1_x64-setup.exe
0387ea06dcca9d59a43ba5cb1b6ad81e8ea9f7bec8275d424e9d9cd4dff8cd73  Rift_1.0.1_x64-portable.zip
```

---

## [1.0.0] — 2026-12-27

### Windows x64
- **Dual-Core Protocols:** `VLESS` (`REALITY`, `XHTTP`, `XDRIVE`), `VMess` (`HTTPUpgrade`, `WS`), `Trojan`, `Shadowsocks`, `Hysteria2`, `WireGuard`, plus `xwall` (`H2`, `XMINE`, `XDrop`).
- **Interception & Routing:** System Proxy, `TUN` (via isolated `RiftTunService` with crash-safe DNS/route rollback), and **Both**; `Rule`, `Global`, and `Direct` routing modes.
- **Hybrid Standalone + Groups:** Support for flat server lists and Clash/Mihomo `proxy-groups`, 3-layer routing rules, domain DNS routing, and drag-and-drop **App Flows** for Windows processes.
- **Subscriptions & Security:** URI, Base64, Xray JSON, Clash/Mihomo YAML, Happ/Incy/3x-ui headers, `x-rift-config`, encrypted `RIFT1` envelopes, and compact `RSK1` keys (DPAPI-protected on Windows).
- **Diagnostics & Efficiency:** Dual ping, speed test, 12-service availability & region check, live connection monitor with per-app VPN/Direct stats, offline route map with `tracert`, and **Lightweight Mode** in the system tray.

#### Checksums (SHA-256)
```text
48dd6a45b40fe5152c34af2acaf9867192254fa36bb262b8364676fd9e83e115  Rift_1.0.0_x64-setup.exe
7eddf3a980f176e9a648fec3fe8176dd0df62e13c59ea394a5724851852339b1  Rift_1.0.0_x64-portable.zip
```
