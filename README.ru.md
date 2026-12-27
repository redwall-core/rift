[English](README.md) | Русский

![Rift](assets/banner.png)

**Rift** — лёгкий нативный прокси-клиент для Windows 10 и Windows 11 (x64) на базе **Xray** и **[xwall](https://github.com/redwall-core/xwall)**. Клиент объединяет одиночный и групповой режимы маршрутизации, визуальные потоки приложений и встроенную диагностику сети при минимальном потреблении ресурсов в фоне.

[Сайт](https://rift.redwall.run) · [Релизы](https://github.com/redwall-core/rift/releases/latest) · [Документация провайдерам](https://rift.redwall.run/docs) · [Бот поддержки](https://t.me/RiftClientBot) · [Протокол xwall](https://github.com/redwall-core/xwall)

---

## Возможности

- **Гибридный режим (Обычный + Группы):** мгновенное переключение между плоским списком серверов и группами в стиле Clash/Mihomo (`select`, `url-test`, `fallback`) с независимой маршрутизацией по группам.
- **Два ядра в одном клиенте:** поддержка `Xray` (`VLESS` с `REALITY` / `XHTTP` / `XDRIVE`, `VMess` с `HTTPUpgrade` / `WS`, `Trojan`, `Shadowsocks`, `Hysteria2`, `WireGuard`) и транспортов `xwall` (`H2`, `XMINE`, `XDrop`).
- **3-слойные правила, DNS по доменам и «Потоки»:** приоритетные правила (Пользовательские → Подписка → Базовые GeoData), DNS-маршрутизация по доменам и визуальные **Потоки приложений** (drag-and-drop процессов Windows в нужный туннель, группу или `DIRECT`).
- **Прокси, TUN и режим «Вместе»:** Системный прокси, системный `TUN` через изолированную службу `RiftTunService` с откатом DNS и маршрутов при сбоях, либо оба режима одновременно.
- **Встроенная диагностика:** двойная проверка задержки, тест скорости, проверка доступности и региона 12 сервисов, монитор соединений со статистикой по приложениям (VPN / Напрямую) и офлайн-карта маршрутов с трассировкой (`tracert`).
- **Подписки и защита:** совместимость со списками URI, Base64, Xray JSON, Clash/Mihomo YAML, заголовками Happ/Incy/3x-ui, `x-rift-config`, защищёнными конвертами `RIFT1` и компактными ключами `RSK1` (шифрование скрытых конфигов через Windows DPAPI).
- **Экономный режим:** выгрузка интерфейса WebView при сворачивании в системный трей без прерывания работы туннеля.

---

## Скачать

Актуальные сборки для **Windows 10 / 11 (x64)** публикуются в разделе [Releases](https://github.com/redwall-core/rift/releases/tag/v1.0.0):

- **[Rift_1.0.0_x64-setup.exe](https://github.com/redwall-core/rift/releases/download/v1.0.0/Rift_1.0.0_x64-setup.exe)** — стандартный установщик в `Program Files`. Необходим для установки и работы службы `RiftTunService` (режимы `TUN` и «Вместе»).
- **[Rift_1.0.0_x64-portable.zip](https://github.com/redwall-core/rift/releases/download/v1.0.0/Rift_1.0.0_x64-portable.zip)** — портативный архив без установки. Работает в режиме Системного прокси (установка службы `RiftTunService` разрешена только из `Program Files`).
- **[SHA256SUMS.txt](https://github.com/redwall-core/rift/releases/download/v1.0.0/SHA256SUMS.txt)** — контрольные суммы SHA-256 для проверки целостности.

<details>
<summary>Windows SmartScreen и проверка SHA-256</summary>

На ранних релизах Windows SmartScreen может показать предупреждение о неизвестном издателе. Сверьте контрольную сумму файла в PowerShell перед запуском:

```powershell
Get-FileHash -Algorithm SHA256 .\Rift_1.0.0_x64-setup.exe
```

Сравните полученный хеш с `SHA256SUMS.txt` на странице релиза, затем нажмите **«Подробнее» → «Выполнить в любом случае»**.

</details>

---

## Скриншоты

### Главный экран
![Главный экран Rift](assets/home.png)

### Серверы (Обычный режим и Группы)
| Обычный режим | Группы маршрутизации |
|---|---|
| ![Экран серверов Rift](assets/servers.png) | ![Группы прокси Rift](assets/servers-groups.png) |

### Правила маршрутизации и Потоки приложений
| 3-слойные правила | Потоки приложений |
|---|---|
| ![Экран правил Rift](assets/rules.png) | ![Потоки приложений Rift](assets/rules-flows.png) |

### Соединения и Офлайн-карта маршрутов
| Живые соединения | Карта маршрутов и трассировка |
|---|---|
| ![Экран соединений Rift](assets/connections.png) | ![Карта маршрутов Rift](assets/connections-map.png) |

### Диагностика и Настройки
| Тест скорости и 12 сервисов | Настройки |
|---|---|
| ![Экран диагностики Rift](assets/test.png) | ![Экран настроек Rift](assets/settings.png) |

---

## О репозитории

Этот репозиторий предназначен для публикации релизов, документации и отслеживания ошибок ([Issues](https://github.com/redwall-core/rift/issues)). Исходный код клиента Rift закрыт; транспортный протокол `xwall` открыт в [redwall-core/xwall](https://github.com/redwall-core/xwall).
