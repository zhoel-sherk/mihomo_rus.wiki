# Входящие подключения (Listeners / Inbounds) в Mihomo

Секция `listeners:` настраивает входящие порты и серверные службы Mihomo. Она позволяет гибко открывать неограниченное число точек входа с индивидуальными правилами (`rule:`), принудительной отправкой в прокси (`proxy:`), а также запускать на роутере собственные зашифрованные серверы (ShadowQUIC, VLESS REALITY, TUIC) для безопасного подключения извне.

```mermaid
flowchart LR
    LAN["LAN-клиенты"] --> Mixed["mixed / socks / http"]
    Kernel["nftables / iptables"] --> TP["tproxy / redir"]
    Phone["Смартфон извне"] --> Srv["shadowquic / vless / snell / ss"]
    Mixed --> Out["proxy: или rules:"]
    TP --> Out
    Srv --> Out
```

---

## 1. Общие параметры записи в `listeners:`

Каждый элемент списка `listeners:` поддерживает следующий набор фундаментальных полей:

| Параметр | Тип | Пример | Описание |
|----------|:---:|:------:|----------|
| `name` | `string` | `mixed-in` | Уникальное имя слушателя (можно использовать в правилах `IN-NAME`). |
| `type` | `string` | `mixed` | Тип входящего адаптера (`mixed`, `socks`, `http`, `tproxy`, `redir`, `tunnel`, `shadowquic`, `vless`, `tuic` и др.). |
| `listen` | `string` | `0.0.0.0` | Адрес прослушивания (`0.0.0.0` — все интерфейсы, `127.0.0.1` — только локально). |
| `port` | `int / string` | `10808` | Порт или список/диапазон портов (например `10800-10810,65530`). |
| `udp` | `bool` | `true` | Разрешение обработки UDP-трафика. |
| `rule` | `string` | `office_rules` | Привязка слушателя к изолированному подправилу из блока `sub-rules:`. |
| `proxy` | `string` | `PROXY` | Принудительная отправка всего трафика этого слушателя в указанный прокси-узел или группу в обход блока `rules:`. |
| `mux-option` | `object` | `{...}` | Настройки входящего мультиплексирования потоков. |

---

## 2. Типы локальных слушателей (Local Inbounds)

- `mixed` — **комбинированный порт.** Автоматически определяет входящий протокол (HTTP или SOCKS5). Самый удобный порт для клиентских ПК и приложений.
- `socks` — классический сервер SOCKS4 / SOCKS4a / SOCKS5.
- `http` — классический сервер HTTP / HTTPS прокси.
- `tproxy` — прозрачный перехватчик сетевого трафика (TCP + UDP) через `TPROXY` для Linux и роутеров Keenetic/OpenWrt.
- `redir` — прозрачный перехватчик TCP через механизм `REDIRECT`.
- `tunnel` — проброс всех подключений на один фиксированный адрес (`target: 1.1.1.1:53`).

---

## 3. Серверные службы (роутер как прокси-сервер)

Mihomo позволяет превратить роутер в сервер для удалённого подключения смартфона или ноутбука из внешней сети:

| Тип сервера | Протокол и особенности | Ключевые параметры |
|-------------|------------------------|--------------------|
| `shadowquic` | QUIC + встроенная JLS-аутентификация + BBR | `users`, `congestion-controller: bbr`, `quic-versions: [v1]` |
| `vless` | VLESS + XTLS Vision + REALITY маскировка | `users.uuid`, `flow: xtls-rprx-vision`, `reality-config` |
| `vmess` / `trojan` | VMess / Trojan с поддержкой TLS и REALITY | `users`, `reality-config` |
| `tuic` (`tuic-v4`/`v5`) | Сверхбыстрый QUIC сервер | `users.token`, `congestion-controller: bbr` |
| `shadowsocks` | Shadowsocks сервер, в том числе многопользовательский | `cipher: 2022-blake3-aes-256-gcm`, `password`, `users` |
| `snell` | Surge Snell v1–v6 | `psk`, `version`, `mode` (v6) |
| `mieru` | Mieru (TCP/UDP) | `users`, `transport`, `tcp-idle-timeout` |

### Многопользовательский Shadowsocks (v1.19.34)

Поле `users` превращает один порт в несколько аккаунтов: имя пользователя потом можно использовать в правиле `IN-USER` или в `hash-key: in-user` у `load-balance`.

```yaml
listeners:
  - name: ss-multi
    type: shadowsocks
    port: 10001
    listen: 0.0.0.0
    cipher: 2022-blake3-aes-256-gcm
    password: "server-psk-base64"       # PSK сервера для 2022-blake3-*
    users:
      alice: "user-psk-base64"          # клиент подключается паролем serverPSK:userPSK
      bob: "another-user-psk-base64"
    udp: true
```

- Поддерживаются только AEAD-шифры и `2022-blake3-aes-*`.
- Для `2022-blake3-*` пароль клиента — `serverPSK:userPSK`; для обычных AEAD поле `password` оставляют пустым.
- У AEAD-пакетов нет идентификатора пользователя: сервер перебирает пароли всех пользователей, поэтому при большом числе аккаунтов выбирайте `2022-blake3-aes-*`.

> [!NOTE]
> **Не описано в апстрим-доках (v1.19.34):** PSK теперь генерирует само ядро — `mihomo generate ss-password <128|256|512>` выводит base64-строку нужной длины (128 — для `aes-128`, 256 — для `aes-256`/`chacha20`, 512 — для пары сервер+пользователь в `2022-blake3`). На роутере это удобнее, чем `openssl rand --base64`.

### Mieru: закрытие простаивающих TCP

С v1.19.34 у `mieru`-листенера есть `tcp-idle-timeout` (секунды, минимум 60): базовое TCP-соединение закрывается, когда оба направления простаивают дольше указанного времени.

```yaml
  - name: mieru-in
    type: mieru
    port: 10818
    transport: TCP
    users:
      user1: "password"
    tcp-idle-timeout: 1800
```

---

## 4. Настройка входящего мультиплексирования (`mux-option`)

```yaml
mux-option:
  max-connections: 4          # Максимальное число параллельных TCP соединений
  min-streams: 4              # Порог внутренних потоков для открытия нового сокета
  max-streams: 128            # Лимит потоков в одном сокете
  padding: true               # Рандомизация размера служебных пакетов
  statistic: false            # Раздельная статистика мультиплексированных соединений
  only-tcp: false             # Мультиплексировать только TCP
```

---

## Практический пример конфигурации `listeners:`

```yaml
# =============================================================================
# ПРАКТИЧЕСКИЙ БЛОК LISTENERS (Локальные входы + Серверы)
# =============================================================================
listeners:
  # 1. Смешанный порт для браузеров и ПК в домашней сети
  - name: mixed-lan
    type: mixed
    port: 10808
    listen: 0.0.0.0
    udp: true

  # 2. Прозрачный TPROXY порт (цель для правил nftables / XKeen)
  - name: tproxy-inbound
    type: tproxy
    port: 10812
    listen: 0.0.0.0
    udp: true

  # 3. Серверный вход ShadowQUIC (для подключения смартфона через мобильный интернет)
  - name: shadowquic-server
    type: shadowquic
    port: 10443
    listen: 0.0.0.0
    users:
      - username: "my-phone"
        password: "SuperSecretQuicPassword"
    congestion-controller: bbr
    quic-versions: [v1]

  # 4. Серверный вход VLESS REALITY (маскировка роутера под Яндекс)
  - name: vless-reality-server
    type: vless
    port: 31238
    listen: 0.0.0.0
    users:
      - uuid: "11111111-2222-3333-4444-555555555555"
        flow: xtls-rprx-vision
    reality-config:
      server-names:
        - "mirror.yandex.ru"
      private-key: "YOUR_SERVER_REALITY_PRIVATE_KEY"
      short-ids:
        - "0123456789abcdef"
      max-time-difference: 60000

  # 5. Выделенный порт с принудительным роутингом через VPS
  - name: direct-vpn-port
    type: mixed
    port: 10820
    listen: 0.0.0.0
    proxy: PROXY
```
