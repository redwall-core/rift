# Rift v1.0.0 (Windows x64)

Первый публичный релиз **Rift** — лёгкого нативного прокси-клиента для Windows 10 / 11 (x64) на базе ядер **Xray** и **xwall**.

## Основные возможности

- Поддержка протоколов `VLESS` (`REALITY`, `XHTTP`, `XDRIVE`), `VMess` (`HTTPUpgrade`, `WS`), `Trojan`, `Shadowsocks`, `Hysteria2`, `WireGuard`, а также `xwall` (`H2`, `XMINE`, `XDrop`).
- Режимы перехвата **Прокси**, **TUN** (через службу `RiftTunService` с автоматическим откатом DNS и маршрутов) и **Вместе**.
- Одиночный и групповой режимы (`proxy-groups`), 3-слойный редактор правил маршрутизации и DNS, выбор приложений на Windows.
- Импорт URI, Base64, Xray JSON, Clash/Mihomo YAML, `x-rift-config`, `RIFT1` Sealed Envelope и компактных ключей `RSK1`.
- Встроенная диагностика (двойной пинг, тест скорости, проверка 12 сервисов, монитор соединений) и Экономный режим с выгрузкой UI в трее.

## Какую сборку выбрать

- **`Rift_1.0.0_x64-setup.exe`** — рекомендуемый установщик в `Program Files`. Поддерживает все режимы, включая `TUN` и «Вместе».
- **`Rift_1.0.0_x64-portable.zip`** — портативный архив без установки (режим Системного прокси; установка системной службы `RiftTunService` требует установки в `Program Files`).

## Контрольные суммы (SHA-256)

```text
39e3fd0a6296c7196a12f8b414c733d52f3b65499b5ffb5deb350f30ad1d1c19  Rift_1.0.0_x64-setup.exe
30e42948352420d50a7654ea78a6ce6ce2f58b8c5cccb43641d3c4cc1e3ccc2a  Rift_1.0.0_x64-portable.zip
```
