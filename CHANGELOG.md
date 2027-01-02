# Changelog

All notable changes to **Rift** are documented in this file.

## [1.1.5] — 2027-01-02

### Android (`v1.1.5`)
- **Dedicated 1×1 Home Screen Widget (`Rift 1×1`):** Added a standalone native `1×1` power-button widget alongside the main adaptive widget so OEM launchers that prevent shrinking wider widgets (including Xiaomi HyperOS / MIUI and Samsung One UI) offer a true one-cell toggle styled with your active app or subscription theme, plus a dedicated one-tap pin shortcut in Settings.

### Windows x64 (`v1.1.5`)
- **Unified Version Parity:** Rebuilt with Xray-core `v26.12.31` to keep Windows and Android release versioning aligned.

#### Checksums (SHA-256)
```text
be6640aca8221b5bff57501c9158d22caf4e0e4b1ff051488d4e4184c14964d2  Rift_1.1.5_x64-setup.exe
3ce3f5ee4687b77a14fda6c339a3cc9e452a2470ccce4438c2fe084aa290daea  Rift_1.1.5_x64-portable.zip
f2a5501b2bb432bf4878e5b0814b1a1cacdc7bb34a90b04d6f5d2a33a6bc584e  Rift_1.1.5_android-universal.apk
eaa0b384928e63b78155b2b2c1eb4f38f31412232c60727fcf666aa95d41f6ff  Rift_1.1.5_android-arm64-v8a.apk
5ef69e1414cb0040338e373704a9866fdce230c5d33b18ce67248d534d280f72  Rift_1.1.5_android-armeabi-v7a.apk
aa125617fbd399f290da9ca089a190fd17fe17e768d9d407f6e51c07eb276ef2  Rift_1.1.5_android-x86_64.apk
```

---

## [1.1.4] — 2027-01-02

### Windows x64 & Android (`v1.1.4`)
- **Xray-core `v26.12.31`:** Upgraded the embedded Xray engine to `v26.12.31` with upstream stability, transport (HTTP/2, WebSocket, gRPC, WireGuard/MASQUE), and routing improvements.
- **XDRIVE Unified Endpoints & Database Backends:** Full support for Xray `v26.12.31` XDRIVE unified `endpoint` syntax and database transports (`PostgreSQL`, `MySQL`, `Redis`), with automatic backwards-compatible migration for existing S3 XDRIVE subscriptions and automatic TUN route exclusion for carrier endpoints.

### Android (`v1.1.4`)
- **1×1 Mini Home Screen Widget:** The Rift home screen widget can now be resized all the way down to `1×1`, switching cleanly into a minimalist centered one-tap power button styled with your active app or subscription theme.

#### Checksums (SHA-256)
```text
0301bd98e37689489d0121f25f14a3943c5fafc6bd65e9a93fc9f6c5e8b0e1a1  Rift_1.1.4_x64-setup.exe
8b3343836e3244bbd92401c3c7b6897cb9d2c74421fc1a5f282fb0a95d7f0dfd  Rift_1.1.4_x64-portable.zip
920a587a80bd70e2d889f489cb4f6a15499e8a5eca9d2d2363598b76610f0bda  Rift_1.1.4_android-universal.apk
483bab80430c96ec81b7e77fd5ceb5441851e80ad1cf94b85d5009c1b1288e18  Rift_1.1.4_android-arm64-v8a.apk
9ffea56d735f0528b777064b2e0da2e73efff80d7f307850e65dba464a1a459c  Rift_1.1.4_android-armeabi-v7a.apk
3e92e8cea8e4472faff040dfd4e5e2e0c934114b4ec22bc401e41cd7ee83824c  Rift_1.1.4_android-x86_64.apk
```

---

## [1.1.3] — 2027-01-02

### Windows x64 & Android (`v1.1.3`)
- **Provider Auto-Update Interval & Per-Subscription Controls:** Background auto-update now automatically honors each subscription's `profile-update-interval` header (instead of always falling back to the global 6h timer), and both Windows and Android now expose per-subscription auto-update controls (`Auto / On / Off` + custom interval) showing the provider's recommended interval.
- **Accurate Server & Group Counts:** Subscription badges now count real visible servers (excluding informational notice/warning/tip cards), and group headers now count only resolved visible selectable entries instead of raw group array lengths.
- **First-Import Panel Parity:** On initial subscription import, Rift now automatically applies the provider's `preferred_mode` (`grouped` / `standalone`) and `default_mode` (`rule` / `global` / `direct`) without overwriting user preferences on later refreshes.

### Windows x64 (`v1.1.3`)
- **UI & Defaults Polish:** Fixed the QR/Share modal header alignment so the title and icon sit flush with the modal body, wired the subscription card clock icon directly to per-subscription options, and ensured auto-update defaults to enabled on fresh installs.

### Android (`v1.1.3`)
- **Widget Corner Alignment & Localized Units:** Matched the adaptive home screen widget's background corner radius pixel-for-pixel to its `20dp` vector border (eliminating corner gaps across all sizes) and localized hour suffixes (`ч`, `год`, `Std.`, `sa`, `小时`, `ساعت`, `h`) across all 8 languages.

#### Checksums (SHA-256)
```text
429640b9f73842253499cd8b055958dfe9b53e24aba86fa5f881237491585db7  Rift_1.1.3_x64-setup.exe
ee47e1cce4a34e4dc2b3780f12a04d9cdd08ecdb7f60ec9f5a3fa396eae2f86a  Rift_1.1.3_x64-portable.zip
2a6e473adc460c8974ab02a8d1f4f4542564d6eff4441ecd241998a96ce261b6  Rift_1.1.3_android-universal.apk
2d11350135206cf646c421cce1646be8557356f7a13c98b3496900c8448c12fa  Rift_1.1.3_android-arm64-v8a.apk
6a4d80235b06cafefa6d436c0bd459642724debf6c6d038d4b316bc0ea37fa3d  Rift_1.1.3_android-armeabi-v7a.apk
fa29a4cd25f3e5e7bc4ac7946f0e91261522810b77817b9c09c8bb7b2cefb691  Rift_1.1.3_android-x86_64.apk
```

---

## [1.1.2] — 2027-01-02

### Windows x64 & Android (`v1.1.2`)
- **20 Themes & Compact Selectors:** Added 12 new themes — including **Cyberpunk**, **Synthwave**, **Sakura**, **Crimson**, **Amber CRT**, **Ocean**, **Forest**, **Sunset**, **Lavender**, **Sepia**, **Monochrome OLED**, and **High Contrast** — grouped cleanly inside a compact 4-slot selector for both themes and languages, with full WCAG contrast polish across all light, dark, and OLED palettes.
- **Automatic User-Agent Fallback:** Enabled automatic User-Agent fallback by default (with a dedicated toggle accessible outside Developer Mode) so subscriptions from providers that reject unknown clients import seamlessly without manual setup.
- **Persistent Update Indicator:** Added an always-visible update badge in the title bar / top header alongside a more prominent update banner on the Home screen so new releases are never missed.
- **About & Community Links:** Added a direct `@RiftVPN` Telegram channel link alongside `rift.redwall.run`, plus clipboard fallback when no external browser is available.
- **Localization & Accessibility:** Fixed truncated hotkey hints and narrow-screen button layouts, eliminated remaining untranslated strings across all 8 languages, and improved keyboard, screen-reader, and Persian RTL support.

### Windows x64 (`v1.1.2`)
- **TUN Service Recovery & Pipe Resilience:** Hardened communication with the background TUN service so transient spikes, idle wakeups, or abrupt disconnects recover cleanly without leaving stale tunnels or surfacing pipe errors.

### Android (`v1.1.2`)
- **Adaptive Home Screen Widget:** Redesigned the widget to adapt cleanly to every size (`2x1`–`5x1`, `2x2`–`3x3`, `2x3`) with inline ping on compact rows, balanced spacing on multi-row layouts, one-tap pin from Settings, and OEM-safe tap-to-connect fallback.
- **Instant Startup Theme & OEM Stability:** Eliminated the dark-theme flash on app launch, fixed Settings screen crashes on certain devices, replaced missing arrow glyphs on older fonts with crisp vector icons, fixed IPv6 DNS blackholing for websites/YouTube in TUN mode, and enabled transient handover wake-lock protection across all OEMs.

#### Checksums (SHA-256)
```text
c04462753af932de3dd33428e4b41d0a0ad62bfdec637d943968c4f27bfc7a41  Rift_1.1.2_x64-setup.exe
99b4eb506e945f0e7bd98d73d63248e1007b294031f55b1d520f9d6e6e48bc41  Rift_1.1.2_x64-portable.zip
ef789f1f4bd79bd841b9aa32b16d6ed2446ec11ca88dee9ff2ed862eaa7a72d8  Rift_1.1.2_android-universal.apk
5948fccaedfd46933b136c3b7a56eab15be4ebf6d3bf6a0929e60434263f8266  Rift_1.1.2_android-arm64-v8a.apk
5b00f2912830fb3b092d128b46915771096d542b06068a0de1622bec43d42d21  Rift_1.1.2_android-armeabi-v7a.apk
dbdd105f133e581ba89d4fe0d16f43b84041d043c82ffcddb9c60d4343be34cb  Rift_1.1.2_android-x86_64.apk
```

---

## [1.1.1] — 2027-01-01

### Windows x64 & Android (`v1.1.1`)
- **Instant DNS Resolution in TUN Mode:** Eliminated 4-second timeouts on IPv4-only domains (`AAAA` queries) and 12-second stalls on non-IP DNS queries (`HTTPS`/`SVCB`/`SRV`/`TXT`), dramatically speeding up app startup, web browsing, and game connections.
- **Reliable Update Check (Windows):** Fixed false "Update server unavailable" errors caused by the `AAAA` DNS stall and tight timeout.

### Android (`v1.1.1`)
- **Zero-Drop Background & Screen-On Stability:** Fixed spontaneous disconnects in games (e.g. Clash Royale) and messengers (Telegram) caused by background secondary-network flapping and screen-on events resetting active sockets.

#### Checksums (SHA-256)
```text
b2a336861eab94efa48858580bb542a747c8b9917ce418bdd1dcb8dceea4eb92  Rift_1.1.1_x64-setup.exe
b42b908c195181777c2b499b6fea7f241de45ba8ab686b8e994fb74ffccb40bd  Rift_1.1.1_x64-portable.zip
cade9dedb710b7ec6dee8d8c0d669cce6c65f098f2f4ec8798d83f5deeee24b8  Rift_1.1.1_android-universal.apk
4066a90e161aeba50eb8f7502d60a3a8a9558090fb5b66f3652a7a21a2654c7c  Rift_1.1.1_android-arm64-v8a.apk
7a28be801eaad7a090155f24c09a44554ac78f0df6dc49089f7a78929617deaf  Rift_1.1.1_android-armeabi-v7a.apk
c7105924946595133061ed99531047dc9b6d11c2114bf2d24df08f25c5f67779  Rift_1.1.1_android-x86_64.apk
```

---

## [1.1.0] — 2026-12-31

### Windows x64 & Android (`v1.1.0`)
- **User-Agent & Device Constructor (Developer Settings):** Added a built-in User-Agent and device identity constructor with presets (`Happ`, `Incy`, `Clash Mi`, `FlClash`, `Koala Clash`, `Clash Verge Rev`, `v2rayNG`, `v2rayN`, `Hiddify`, `Shadowrocket`, or custom) and optional device headers (`x-hwid`, `x-device-*`) to work with providers that restrict specific clients or devices.
- **Faster Tunnels & Lower Latency:** Optimized data streaming, UDP handling, connection keepalive, and DNS resolution for lower gaming ping and more stable throughput; added an opt-in TCP Fast Open toggle in Developer Settings.
- **Connection Reliability:** Eliminated brief periodic reconnects and stale sockets after sleep/wake or Wi-Fi ↔ mobile network switches, improved tunnel health monitoring, and fixed editable inputs in Developer Settings.
- **Security Hardening:** Hardened subscription, geodata, and backup handling, isolated Portable mode data on Windows, and upgraded `RIFT1` sealed-envelope key derivation.
- **UI, Themes & Localization:** Polished Light, Pastel, and RTL themes, improved modal accessibility, and updated all 8 supported languages.

### Android (`v1.1.0`)
- **Home Screen Widget:** Added a minimalist Liquid Glass home screen widget displaying connection state, active server, and ping with one-tap toggle — automatically styled with your active subscription's theme.
- **Battery & Background Stability:** Reduced UI redraw overhead during active sessions and improved background VPN resilience across Android 8–16 and OEM battery managers.

#### Checksums (SHA-256)
```text
f07db445ec5d7f23856b9772d8c5624896208a615b7c9b8d8a0ad7b48faae476  Rift_1.1.0_x64-setup.exe
080e7c0f38668bd5c435de666c20e56b8704284e9b151bc6933a1b19bccfaf67  Rift_1.1.0_x64-portable.zip
71738dcb51dfeb195852af6de82778038359e79ae95c8edcfbe7e679fc39e4ff  Rift_1.1.0_android-universal.apk
a6c5aa6573e13274b0c1a4dcd0ac76e4b3de93529ce681ebc3e21115f85446c1  Rift_1.1.0_android-arm64-v8a.apk
4f6f266efd2d86562903a774e6787be1a8ec99ffb4031781015dda19fc7b8d73  Rift_1.1.0_android-armeabi-v7a.apk
c4fba50edc6ea62d7abb83a85446eda09d639ec6377634ff5e7f555c7612770b  Rift_1.1.0_android-x86_64.apk
```

---

## [1.0.6] — 2026-12-30

### Windows x64 & Android (`v1.0.6`)
- **RIFT1 Sealed Envelope XDRIVE & Full DNS Parity:** Extended `SealedPayload` to parse `xrayConfigs` (with automatic deduplication against URI nodes and full support for XDRIVE-only sealed subscriptions) and top-level `dns` (`remote`, `direct`, `fake_dns`, and `rules`), bringing RIFT1 encrypted subscriptions to full 1:1 parity with plain mode and native 3x-ui integration.

#### Checksums (SHA-256)
```text
d791814c4d9493d2eed6159bbe5228e51f988616549aad69341771de259efec8  Rift_1.0.6_x64-setup.exe
3a0ded3fd7a1fdae77cdbabf56beffe697524a731a8979a32c125f94d07e7e87  Rift_1.0.6_x64-portable.zip
2c537eb16219d10dc0df2e560eb197c4f846553c07e16cc2f07a1cb360a9e7b6  Rift_1.0.6_android-universal.apk
68d224df4d62c74b6e1580c2bec461b059eb76cd53c6502ed4643ee3c01fbffd  Rift_1.0.6_android-arm64-v8a.apk
0743df2379362c4cc28da3a5788f9bc3a55123d27ff60de4a3ac5107c21aad0c  Rift_1.0.6_android-armeabi-v7a.apk
c4d504f6da58e6367f96aff45999a8b28b100f8089eb40d2b0c1ea34fd5a12cf  Rift_1.0.6_android-x86_64.apk
```

---

## [1.0.5] — 2026-12-30

### Windows x64 & Android (`v1.0.5`)
- **Interactive Emoji-Trigger Cards in Groups & Standalone Modes:** Fixed emoji-trigger info cards (`🔔` notice, `⚠️` warning, `❓` tip) in **Groups** mode on both Desktop and Android, with distinct icons and accent colors per category (amber warning, sky-blue notice, violet tip), non-clickable/non-draggable behavior, and multiline **Title + Description** formatting (`\n`).
- **Reliable Group Drag-and-Drop Persistence:** `ReorderProxyGroup` now atomically switches the subscription's sort mode to `custom` before applying `GroupProxyOrder`, preventing manual server reordering in Groups mode from being ignored when the subscription was previously in `sub_order` mode.

### Windows x64 (`v1.0.5`)
- **Stable Server Drag-and-Drop:** Refactored `ServersView` pointer drag tracking to use a ref-backed drop target with `pointerup` hit-test fallback instead of re-registering window listeners on every hover change, fixing drops that highlighted target cards without saving the new order.

### Android (`v1.0.5`)
- **Live Visual Drag-and-Drop Reordering:** Rebuilt server drag-and-drop with `PointerEventPass.Initial` gesture ownership, smooth live slot swapping with 110 ms oscillation hysteresis, opaque lifted card styling, optimistic ordering during IPC save, and `suspend` profile reload so server order never snaps back on subsequent taps or app restarts.
- **Home Quick Server Picker in Groups Mode:** Selecting a server from the Home screen's quick-picker sheet in **Groups** mode now updates the primary proxy group (e.g. `База`) and reconnects immediately, matching the Servers tab behavior 1:1.
- **Speedtest Full-Mode Traffic Warning:** Added the high-traffic amber warning banner when **Full** speedtest mode is selected (all 8 locales), matching Desktop parity.

#### Checksums (SHA-256)
```text
001a725e79cb7001d02da5a815edaa994557075449d1cc6ef581ad603a39a372  Rift_1.0.5_x64-setup.exe
ed4fc2b7e0ef0dbe1811eb70e629c66e34bb21f538874b759f39f67e323d5b5d  Rift_1.0.5_x64-portable.zip
7c16462f50c8654c01f2120b1587596060158b0adfbd4778227326153927317d  Rift_1.0.5_android-universal.apk
908fec334580a29075efe026c290fb221275dedb526b564481e90ee3062bb430  Rift_1.0.5_android-arm64-v8a.apk
085471ddceac77a75ab66cc894fc3626719ce5ddd03b95e94f8234889ba291de  Rift_1.0.5_android-armeabi-v7a.apk
0f7b26278f119bc335f2120b1587596060158b0adfbd4778227326153927317d  Rift_1.0.5_android-x86_64.apk
```

---

## [1.0.4] — 2026-12-30

### Windows x64 & Android (`v1.0.4`)
- **Xray JSON Flat VMess Support (`VMess + HTTPUpgrade` / Xray v26):** Updated the Xray JSON subscription parser to support both classic `vnext[]` and modern flat Xray v26 `vmess` outbound settings (`address`, `port`, `id`, `security`), fixing VMess servers in JSON subscriptions (including mixed `XDRIVE` + `VMess` subscriptions) that previously fell back to unresolved group placeholders.
- **Subscription Order Reset (`sub_order`):** Switching a subscription's sort mode back to **Subscription order** now clears saved manual group reorder overlays (`GroupProxyOrder` / `CustomNodeOrder`) so newly added servers appear at their exact provider-defined positions instead of at the end of the group.

### Android (`v1.0.4`)
- **Vector Country Flags:** Added crisp vector rendering for the European Union flag (`🇪🇺 EU`) along with 13 additional country flags (`EE`, `LV`, `LT`, `AT`, `CZ`, `NO`, `ES`, `SG`, `HK`, `CA`, `KZ`, `RO`, `BG`).

#### Checksums (SHA-256)
```text
350baccd8feaa79915cfeec26ebc3f014df70faf602d84c56d0435fbcb7c2cbc  Rift_1.0.4_x64-setup.exe
92dfadbee7cf8e63ab6df6574ba233e3b53056b4fb96f5e29997f8c77b867259  Rift_1.0.4_x64-portable.zip
7def3845361032fbb8a46c5b12e1f244ace987f970bca1570375cbaa2e844cf9  Rift_1.0.4_android-universal.apk
ae6d5dd296c3c67a7ef674106bb5f71a7b585a5d83db61599dc277765bfe8f7b  Rift_1.0.4_android-arm64-v8a.apk
a1c2d0e717892335e48bd4fed0a5b60abe0c52bf507f2a8b03986f1ce6c82825  Rift_1.0.4_android-armeabi-v7a.apk
e44d80c853cae158027b019e6b12e79eaf144730eecb439d5b65e714e96e421b  Rift_1.0.4_android-x86_64.apk
```

---

## [1.0.3] — 2026-12-30

### Android (`v1.0.3`)
- **Subscription Card Themes (`remote_config.theme`):** Fixed Android subscription deserialization so provider-supplied `x-rift-config` / `x-rift-config-url` Liquid Glass themes (`bgGradient`, `borderColor`, `accentColor`, `cardBgColor`, `progressFromColor` / `progressToColor`, `bannerBgColor`, etc.) apply on both Home and Servers screens when **Allow subscription theme** is enabled.
- **Vector Icons & Styles for Custom Action Buttons:** Mapped all 12 provider button icon keys (`globe`, `send`, `message-circle`, `shield`, `credit-card`, `life-buoy`, `zap`, `star`, `bell`, `external-link`, `sparkles`, `book-open`) to crisp Material vector icons instead of raw text labels, and added full support for all 5 button styles (`glass`, `accent`, `success`, `warning`, `danger`).

#### Checksums (SHA-256)
```text
1a3c98f182e4f5b99fd0185827cea6d172b0ac3474b5657f85dbb5630cad365e  Rift_1.0.3_android-universal.apk
6d33cbce847dc148d3eca7b7a2c9952cef12e1e15387cf16b4b8533c778e6b0a  Rift_1.0.3_android-arm64-v8a.apk
f0ecd99d8bd07bbcd8f8a135912d69957b6c7c61a3b109215dac9d26fcc430ce  Rift_1.0.3_android-armeabi-v7a.apk
456dfaff70bab07ec46050c6fd64a136faf5b632444c918ac0508d6228d5fd21  Rift_1.0.3_android-x86_64.apk
```

---

## [1.0.2] — 2026-12-29

### Windows x64 (`v1.0.2`)
- **High-Throughput TUN & Zero-Bottleneck Speedtest:** Raised default virtual TUN `MTU` to `9000` (6× fewer userspace gVisor packets per MB), removed HTTP/2 single-TCP multiplexing and per-chunk mutex contention in the built-in Speedtest (now 6 independent TCP streams with 256 KB buffers and server-confirmed upload chunks so mid-test and final upload Mbps match accurately), and preserved `buf.TimeoutReader` delegation in `conntrack`.
- **Compact 3-Column Home Layout:** Preserved the 3-column Home layout down to `860px` width (fixing single-column collapse on `1280–1366px` screens and `1920×1080` at `125–150%` Windows DPI scaling), and placed the connect crystal first on narrow windows.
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
9419cbe4738ca58121be691a83d76f811c506ff9f2d59556463da4c90d497f47  Rift_1.0.2_x64-setup.exe
6654983581ead501bad9d5ac06b9ff5f540405dce934e4376b2871a7ba66e3fb  Rift_1.0.2_x64-portable.zip
ddb2381eb5f178cea34465a09aec725fd33f5a37c8c682e18a9379f127754c1f  Rift_1.0.2_android-universal.apk
5fca6d4cfe15c151aefea97f11d1e84a2d41a527da3dc9a2223e253f8f4f9123  Rift_1.0.2_android-arm64-v8a.apk
11389af57419a363d32da2c13fca1c16f546a4f9b76bb44c8acf559e9291c482  Rift_1.0.2_android-armeabi-v7a.apk
a2155675a3f7540172dce1ad618ddfe0e5195b8dc0c0151bfe4dec003818dccb  Rift_1.0.2_android-x86_64.apk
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
