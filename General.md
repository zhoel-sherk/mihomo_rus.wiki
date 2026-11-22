# Глобальная конфигурация Mihomo (General Configuration)

Корневой блок параметров располагается в самом начале конфигурационного файла `config.yaml`. Он управляет глобальным поведением ядра Mihomo: сетевым доступом из локальной сети (LAN), системными лимитами, ведением логов, REST API панелей управления и оптимизацией оперативной памяти.

```mermaid
flowchart TD
    Config["config.yaml"] --> Global["Общие: mode, ports, log-level, ipv6"]
    Config --> DNS["dns: + sniffer:"]
    Config --> Proxies["proxies: + proxy-providers:"]
    Config --> Groups["proxy-groups:"]
    Config --> Rules["rules: + sub-rules: + rule-providers:"]
    Config --> Inbounds["listeners: + tun: + tunnels:"]
    Global --> Engine["Ядро Mihomo"]
    DNS --> Engine
    Proxies --> Engine
    Groups --> Engine
    Rules --> Engine
    Inbounds --> Engine
```

---

## 1. Доступ из локальной сети (LAN Settings)

Управляет возможностью устройств домашней сети (ПК, смартфонов, Smart TV) подключаться к прокси-портам Mihomo.

| Параметр | Тип | По умолчанию | Описание |
|----------|:---:|:------------:|----------|
| `allow-lan` | `bool` | `false` | Разрешает сетевым устройствам в LAN выходить в интернет через порты роутера. |
| `bind-address` | `string` | `"*"` | Интерфейс привязки. Значение `"*"` слушает все доступные IP-адреса роутера. |
| `lan-allowed-ips` | `list` | `[0.0.0.0/0, ::/0]` | Белый список подсетей, которым разрешён доступ к портам прокси. |
| `lan-disallowed-ips` | `list` | `[]` | Чёрный список подсетей/IP (имеет приоритет над белым списком). |
| `authentication` | `list` | `[]` | Список учётных записей в формате `"логин:пароль"` для HTTP/SOCKS прокси. |
| `skip-auth-prefixes` | `list` | `[]` | Подсети-исключения (например `127.0.0.1/8`, `192.168.1.0/24`), где пароль не запрашивается. |

> [!TIP]
> Для изоляции гостевой сети задайте в `lan-allowed-ips` только доверенную подсеть (например `192.168.1.0/24`), чтобы устройства из изолированных сегментов не могли использовать прокси роутера.

---

## 2. Режимы работы и системные параметры

| Параметр | Значения | Рекомендация | Описание |
|----------|----------|:------------:|----------|
| `mode` | `rule`, `global`, `direct` | `rule` | Основной режим работы. В режиме `rule` трафик маршрутизируется строго по списку `rules:`. |
| `log-level` | `debug`, `info`, `warning`, `error`, `silent` | `warning` | Уровень детализации логов. На роутерах рекомендуется `warning`/`error`, чтобы не нагружать флеш-память и CPU. |
| `ipv6` | `bool` | `false` | Включение обработки IPv6. **Строго рекомендуется `false`** при использовании `zapret/nfqws2`. |
| `find-process-mode` | `always`, `strict`, `off` | `off` | Режим определения процессов. На роутерах рекомендуется `off`: ядро не видит процессы клиентских ПК за NAT. |

---

## 3. Энергосбережение и TCP Keep-Alive

Параметры оптимизируют поддержание постоянных TCP-соединений и снижают энергопотребление подключённых мобильных устройств:

- `keep-alive-interval: 15` — интервал (в секундах) отправки контрольных пакетов TCP Keep-Alive.
- `keep-alive-idle: 15` — время простоя сессии перед первой отправкой Keep-Alive.
- `disable-keep-alive: false` — запрет на полное отключение Keep-Alive пакетов.

---

## 4. Внешнее управление и RESTful API

Секция обеспечивает интеграцию со сторонними веб-панелями управления ([**Metacubexd**](https://github.com/MetaCubeX/metacubexd), [**Yacd-meta**](https://github.com/MetaCubeX/Yacd-meta), [**Zashboard**](https://github.com/Zephyruso/zashboard)).

| Параметр | Пример | Описание |
|----------|--------|----------|
| `external-controller` | `0.0.0.0:9090` | Адрес и порт REST API для внешних панелей (для локального доступа: `127.0.0.1:9090`). |
| `secret` | `"SecretKey123"` | Секретный токен авторизации веб-панели к API роутера. |
| `external-doh-server` | `/dns-query` | Запуск встроенного DoH-резолвера прямо на порту API *(не требует авторизации по secret)*. |
| `external-controller-routing-mark` | `0` | Цифровой fwmark для сокетов API в Linux (предотвращает захват API-трафика в туннели). |
| `external-controller-cors` | `allow-origins: ["*"]` | Настройки CORS для подключения веб-панелей с внешних доменов. |
| `external-ui` | `/opt/etc/mihomo/ui` | Локальный путь к статическим файлам распакованной веб-панели. |
| `external-ui-name` | `metacubexd` | Имя подкаталога веб-интерфейса при скачивании архива. |
| `external-ui-url` | `https://github.com/.../zip` | Ссылка для автоматического скачивания/обновления файлов веб-панели. |

> [!WARNING]
> **Безопасность каталогов (`SAFE_PATHS`):**
> Если папка `external-ui` или локальные файлы провайдеров (`proxy-providers`, `rule-providers`) находятся за пределами каталога запуска ядра (`-d`), ядро заблокирует к ним доступ. Для разрешения добавьте пути в переменную окружения `SAFE_PATHS` (разделитель — `;` в Windows и `:` в Linux).

---

## 5. Оптимизация сетевого стека и кэширование профиля

```yaml
# Единый расчет задержки: устраняет погрешность измерения RTT между TCP и QUIC
unified-delay: true

# Параллельное TCP-подключение: одновременный запрос к нескольким IP ответа DNS (побеждает быстрый)
tcp-concurrent: true

# Привязка исходящего трафика к сетевому интерфейсу интернет-провайдера (опционально)
# interface-name: eth0

# Цифровая метка исходящих пакетов (fwmark) для интеграции с nftables/iptables
routing-mark: 0x1face

# Сохранение состояния профиля между перезагрузками
profile:
  store-selected: true      # Запоминать выбранный пользователем прокси в группах
  store-fake-ip: true       # Кэшировать таблицу fake-ip на диске, сохраняя выданные IP
```

---

## 6. Управление базами GEO-данных (Критично для памяти роутеров)

Mihomo использует базы данных `GeoIP` (сопоставление IP со странами) и `GeoSite` (сопоставление доменов с категориями сервисов).

| Параметр | Значение | Важность | Описание |
|----------|:--------:|:--------:|----------|
| `geodata-loader` | `memconservative` | **Критично** | Режим экономии ОЗУ. Удерживает базы на флешке, подгружая в память только нужные части. Предотвращает падение ядра по `OOM Panic` на слабых роутерах. |
| `geodata-mode` | `false` | Высокая | При `false` GeoIP читается из компактной базы `geoip.metadb` (MMDB), а `geosite` — из `geosite.dat`. |
| `geo-auto-update` | `false` | Средняя | Автообновление баз ядром. При использовании **XKeen** ставьте `false` (XKeen сам обновляет базы по расписанию cron). |
| `geo-update-interval` | `24` | Средняя | Интервал проверки обновлений баз в часах (при `geo-auto-update: true`). |
| `global-ua` | `clash.meta` | Низкая | User-Agent при обращении ядра к внешним серверам. |

---

## 7. TLS для HTTPS API и Encrypted Client Hello (ECH)

При включении `external-controller-tls` в корневом блоке `tls:` прописываются сертификаты:

```yaml
tls:
  certificate: /opt/etc/mihomo/cert.pem
  private-key: /opt/etc/mihomo/key.pem
  ech-key: |-
    -----BEGIN ECH KEYS-----
    ...
    -----END ECH KEYS-----
```

> [!NOTE]
> Начиная с версии **v1.19.18**, ядро автоматически перезагружает обновлённые TLS-сертификаты с диска без перезапуска процесса Mihomo. Глобальный параметр `client-fingerprint` устарел — отпечатки браузеров теперь настраиваются внутри каждого прокси-узла.

---

## Эталонная конфигурация корневого блока для роутера

```yaml
# =============================================================================
# ЭТАЛОННЫЙ КОРНЕВОЙ БЛОК GENERAL (Роутер Keenetic / Linux)
# =============================================================================
allow-lan: true
bind-address: "*"
mode: rule
log-level: warning
ipv6: false
find-process-mode: off

# Оптимизация сети
unified-delay: true
tcp-concurrent: true
routing-mark: 0x1face

# RESTful API для веб-панелей управления
external-controller: 0.0.0.0:9090
secret: "YourSecurePassword123"
external-doh-server: /dns-query
external-controller-cors:
  allow-origins:
    - "*"
  allow-private-network: true

# Экономия памяти и GEO-базы
geodata-mode: false
geodata-loader: memconservative
geo-auto-update: false

# Кэширование профиля
profile:
  store-selected: true
  store-fake-ip: true
```
