# Changelog

All notable changes to **Rift** are documented in this file.

## [1.0.3] — 2026-12-29

### Windows x64 (`v1.0.3`)
- **Zero-Drop Live Routing & App Proxy Reload:** Changing routing rules, DNS rules, or per-app proxy modes (`Off` / `Bypass` / `Only Selected`) now updates the active router and connection tracker in-place without tearing down live outbound tunnels or dropping active games/sessions.
- **Target Group Selection in User Rules:** Added direct selection of active subscription proxy groups in the **Add Rule → Action** dropdown alongside `PROXY`, `DIRECT`, and `BLOCK`.
- **Cross-Platform Update Checker:** Desktop update checks now filter out Android-only releases (`android-*` / `.apk`-only) when querying GitHub Releases.

### Android (`v1.0.0` — Initial Release)
- **Native Kotlin + Jetpack Compose (Liquid Glass):** Full feature parity with Rift Desktop across Home, Servers (Standalone & Groups, Grid/List, multi-step drag reorder, sorting, custom server injection), Test (speed test + 12-service availability & region check), Rules (3-layer routing, DNS rules, App Proxy, App Flows, GeoData), Connections (Active/Closed/By App + offline route map), and Logs.
- **Isolated `:vpn` Process & Battery Efficiency:** Dedicated `:vpn` `VpnService` process with `GOMEMLIMIT=32MiB`, `GOGC=35`, screen-off idle pause, 60 s idle watchdog, bounded transient WakeLock, and **16 KB ELF + APK page alignment** for Android 15+.
- **All Major Architectures:** Ships signed APKs for `universal` (all Android 8.0+ devices), `arm64-v8a`, `armeabi-v7a`, and `x86_64`.
- **Offline QR Scanner & Live Notification:** Built-in CameraX + ZXing QR import (zero Google Play Services dependency), Quick Settings Tile, Android 13+ notification permission flow, and live speed/traffic/latency VPN notification.
- **Android GeoData & Bootstrap DNS Fix:** Added protected bootstrap DNS fallback (`1.1.1.1` / `8.8.8.8` / `77.88.8.8`) for Go's pure-Go resolver on Android so `geosite.dat` / `geoip.dat` updates and latency/traceroute checks work reliably without `/etc/resolv.conf`.

#### Checksums (SHA-256)
```text
48feb620e1b9f63eeba83cd41ca22d3084ca410eb48f57a3df969be03750d887  Rift_1.0.3_x64-setup.exe
67f6809ab032ad880a3633d7c9b77cab0831cfe8012ba825b90356d6bd7b6a06  Rift_1.0.3_x64-portable.zip
a81ef21af5b60a10dc425a8e077950658f1b4635eec89fe95c55a1961c0cabe4  Rift_1.0.0_android-universal.apk
d57afbfbcbb599a478df33934090382a87465e46725f034e0bf3a6092bfd1b6d  Rift_1.0.0_android-arm64-v8a.apk
adbf4040fef0e3f18f422b95e00b81624d80bffc22b93a8bed057f96ad1d060a  Rift_1.0.0_android-armeabi-v7a.apk
95a0a92b6408609bb0cfa85f090d09d8f60032b2244a191e6731ba7e3f95b7e9  Rift_1.0.0_android-x86_64.apk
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
