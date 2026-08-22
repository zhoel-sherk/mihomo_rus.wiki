# Входящие подключения (Listeners / Inbounds) в Mihomo

Секция `listeners:` настраивает входящие порты и серверные службы Mihomo. Она позволяет гибко открывать неограниченное число точек входа с индивидуальными правилами (`rule:`), принудительной отправкой в прокси (`proxy:`), а также запускать на роутере собственные зашифрованные серверы (ShadowQUIC, VLESS REALITY, TUIC) для безопасного подключения извне.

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
| `shadowsocks` | Shadowsocks сервер | `cipher: 2022-blake3-aes-256-gcm`, `password` |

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
