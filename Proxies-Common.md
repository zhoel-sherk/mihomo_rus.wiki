# Общие параметры исходящих прокси-узлов (Proxies / Common Fields)

Каждый прокси-узел в массиве `proxies:` конфигурационного файла `config.yaml` описывает исходящий сервер (VPS). Помимо уникальных протокольных полей (VLESS, Shadowsocks, ShadowQUIC, WireGuard), ядро Mihomo предоставляет единый набор фундаментальных настроек сетевого уровня и управления трафиком.

> [!NOTE]
> Полный русскоязычный справочник по всем поддерживаемым протоколам и их специализированным ключам находится в файле [**`docs/ru/proxies.md`**](https://github.com/zhoel-sherk/mihomo_rus/blob/main/docs/ru/proxies.md).

---

## 1. Базовые обязательные поля (Core Fields)

| Параметр | Тип | Пример | Описание |
|----------|:---:|:------:|----------|
| `name` | `string` | `"Riga-VLESS"` | Уникальное имя узла для отображения в Web-UI и привязки к группам `proxy-groups:`. |
| `type` | `string` | `vless` | Тип протокола (`vless`, `ss`, `shadowquic`, `hysteria2`, `wireguard`, `trojan`, `zerotier`...). |
| `server` | `string` | `198.51.100.1` | IP-адрес или доменное имя целевого сервера. |
| `port` | `int` | `443` | Порт целевого сервиса на сервере. |

---

## 2. Сетевые параметры и интерфейсы

- `ip-version` — версия IP-протокола для подключения к серверу (`dual`, `ipv4`, `ipv6`, `ipv4-prefer`, `ipv6-prefer`). Для роутеров со связкой nfqws рекомендуется `ipv4` или `ipv4-prefer`.
- `udp: true` — разрешение на пропуск UDP-трафика через данный прокси-узел.
- `interface-name: eth0` — принудительная привязка подключения к конкретной сетевой карте роутера.
- `routing-mark: 1234` — наложение цифрового маркера (fwmark Linux) на исходящие сокеты узла.
- `tfo: false` — включение TCP Fast Open (передача данных в первом SYN-пакете рукопожатия).
- `mptcp: false` — активация Multipath TCP (параллельное использование нескольких каналов связи, например WAN + 4G-модем).

---

## 3. Цепочки проксирования (`dialer-proxy`)

Параметр `dialer-proxy` позволяет пропустить трафик к вашему серверу через промежуточный прокси-узел («Матрёшка» из прокси):

```mermaid
flowchart LR
    Client["Клиент (Роутер)"] -->|"Соединение 1"| EntryProxy["Входной узел (dialer-proxy: Node-EU)"]
    EntryProxy -->|"Соединение 2 (Зашифровано)"| ExitProxy["Целевой узел (Node-US)"]
    ExitProxy -->|"Выход в интернет"| TargetWeb["Целевой веб-сайт"]
```

```yaml
proxies:
  # 1. Промежуточный входной узел
  - name: "Node-EU-Entry"
    type: ss
    server: 198.51.100.10
    port: 8388
    cipher: 2022-blake3-aes-256-gcm
    password: "entrypassword"

  # 2. Финальный узел, подключающийся через Node-EU-Entry
  - name: "Node-US-Exit"
    type: vless
    server: 198.51.100.20
    port: 443
    uuid: "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa"
    dialer-proxy: "Node-EU-Entry"       # Трафик пойдет цепочкой через Node-EU
    tls: true
    servername: mirror.yandex.ru
```

---

## 4. Мультиплексирование потоков (`smux`)

Блок `smux:` упаковывает множество мелких TCP-потоков (запросы браузера к картинкам, скриптам) в **один постоянный TCP-туннель**, снимая нагрузку на CPU роутера и устраняя задержки повторных рукопожатий:

```yaml
smux:
  enabled: true
  protocol: h2mux             # Протоколы: h2mux (рекомендуется), yamux, smux
  max-connections: 4          # Максимальное число параллельных базовых туннелей
  min-streams: 4              # Порог внутренних потоков для создания нового туннеля
  max-streams: 128            # Максимальный лимит потоков в одном сокете
  padding: true               # Случайный мусорный размер заголовков против анализа DPI
  statistic: false            # Раздельное отображение служебных сокетов в панели
  only-tcp: false             # Не мультиплексировать UDP-пакеты
```

> [!WARNING]
> Для протокола **VLESS с `flow: xtls-rprx-vision`** мультиплексирование **обязано быть выключено** (`smux.enabled: false`), так как алгоритм Vision анализирует размеры отдельных пакетов оригинального TLS-потока.

---

## 5. Скоростное ускорение TCP Brutal (`brutal-opts`)

Алгоритм контроля перегрузок Brutal предназначен для каналов с высоким процентом потерь пакетов (искусственный шейпинг провайдера):

```yaml
brutal-opts:
  enabled: true
  up: 50                      # Заявленная скорость отдачи вашего тарифа (Mbps)
  down: 100                   # Заявленная скорость загрузки вашего тарифа (Mbps)
```

---

## 6. Встроенный L3 стек (`ip-stack`) и оверлейные сети ZeroTier

Для протоколов 3-го сетевого уровня (**ZeroTier, WireGuard, OpenVPN, MASQUE**) ядро Mihomo использует встроенный пользовательский стек TCP/IP `ip-stack`. Он позволяет работать с виртуальными IP-сетями **без создания системных интерфейсов в ОС и без правки iptables/маршрутов**.

```yaml
ip-stack:
  mode: auto                 # Режимы: auto, gvisor, mips (нативный быстрый стек)
  congestion-controller: bbr # Алгоритм контроля перегрузок: bbr, cubic, reno, bbr3
```

### Встроенный узел ZeroTier (`type: zerotier`)

Mihomo выступает полноценным пиром сети ZeroTier прямо внутри своего процесса.

```mermaid
flowchart LR
    ClientLAN["Устройства в домашней LAN"] --> MihomoEngine["Ядро Mihomo"]
    
    subgraph MihomoProcess [Процесс Mihomo]
        MihomoEngine --> RuleMatch{"Правило rules: IP-CIDR,10.147.x.x"}
        RuleMatch -->|"ZeroTier-Office"| InternalZT["Встроенный ZeroTier Client"]
        InternalZT --> IPStack["Стек ip-stack (gVisor/BBR)"]
    end
    
    IPStack -->|"Прямой P2P UDP / TCP Fallback"| RemoteNode["Удаленный офис / ПК / NAS (ZeroTier)"]
```

#### Разбор параметров узла `zerotier`:

| Параметр | Тип | Пример | Описание |
|----------|:---:|:------:|----------|
| `network` | `string` | `"8056c2e21c000001"` | **16-значный ID сети** из панели управления ZeroTier Central. |
| `state-dir` | `string` | `/opt/etc/mihomo/zt-node` | **Папка для сохранения ключей ноды (`identity.secret`).** Критично для роутера: предотвращает смену Node ID при перезагрузках и повторную авторизацию в веб-панели ZeroTier. |
| `mtu` | `int` | `1400` | MTU виртуальной оверлейной сети ZeroTier. |
| `physical-mtu` | `int` | `1432` | Реальный физический MTU для внешних UDP-пакетов. |
| `tcp-fallback-mode` | `string` | `auto` | Поведение при блокировке UDP (`auto`, `force`, `disable`). При `auto` автоматически переключается на TCP-реле ZeroTier при закрытом UDP. |
| `planet` | `string` | `./planet` | Путь к кастомному файлу корневых серверов Planet (для полностью приватных сетей). |
| `orbit` | `list` | `[{id: ..., seed: ...}]` | Подключение собственных серверов-ретрансляторов Moon. |
| `low-bandwidth` | `bool` | `false` | Оптимизация служебного трафика для медленных IoT/спутниковых каналов. |
| `encrypted-hello` | `bool` | `false` | Маскировка стартовых пакетов хэндшейка ZeroTier от анализа DPI. |

#### Практический пример: Объединение домашней сети с серверами офиса

```yaml
proxies:
  # 1. Встроенный клиент ZeroTier (доступ к офисной подсети 10.147.20.0/24)
  - name: "ZT-OFFICE"
    type: zerotier
    network: "8056c2e21c000001"
    state-dir: /opt/etc/mihomo/zt-state
    udp: true
    ip-stack:
      mode: auto
      congestion-controller: bbr
    tcp-fallback-mode: auto

  # 2. Обычный VPS для заблокированных сайтов
  - name: "Node-VPS"
    type: vless
    server: 198.51.100.1
    port: 443
    uuid: "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa"
    tls: true
    servername: mirror.yandex.ru

proxy-groups:
  - name: OFFICE
    type: select
    proxies:
      - ZT-OFFICE
      - DIRECT

  - name: PROXY
    type: select
    proxies:
      - Node-VPS
      - DIRECT

rules:
  # Запросы к офисным серверам, базам данных и внутренним хостам — в ZeroTier
  - IP-CIDR,10.147.20.0/24,OFFICE,no-resolve
  - DOMAIN-SUFFIX,office.internal,OFFICE

  # Заблокированные ресурсы интернета — через VPS
  - GEOSITE,telegram,PROXY
  - GEOSITE,openai,PROXY

  # Всё остальное — напрямую
  - MATCH,DIRECT
```

> [!TIP]
> При такой схеме любое устройство в домашней сети (ноутбук, смартфон, Smart TV) получает прозрачный доступ к офисным серверам по адресам `10.147.20.x` без необходимости устанавливать клиент ZeroTier на каждое клиентское устройство.
