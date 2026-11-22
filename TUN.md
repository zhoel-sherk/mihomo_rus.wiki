# Виртуальный сетевой интерфейс TUN в Mihomo

Блок **tun** создаёт в операционной системе виртуальный сетевой адаптер (L3 виртуальную сетевую карту). Mihomo перехватывает через неё весь системный трафик устройства, позволяя работать в режиме прозрачного VPN без ручной настройки прокси в отдельных приложениях.

---

## Архитектура: TUN vs TPROXY на роутере

```mermaid
flowchart TD
    subgraph ClientTraffic [Клиентский трафик]
        LAN[Устройства LAN / Приложения ПК]
    end

    subgraph RouterSchemes [Схемы перехвата]
        direction TB
        subgraph SchemeTproxy [Схема 1: TPROXY на роутере Keenetic]
            Netfilter[iptables / nftables] -->|Маркировка и TPROXY| MihomoTproxy[Mihomo: tproxy-inbound]
        end

        subgraph SchemeTUN [Схема 2: Виртуальный адаптер TUN]
            VirtualNIC[Виртуальный адаптер utun0] -->|auto-route: захват шлюза| MihomoTUN[Mihomo: стек TUN]
        end
    end

    subgraph CoreEngine [Ядро Mihomo]
        RulesEngine[Маршрутизация rules:] --> Outbound[Исходящий узел / DIRECT]
    end

    LAN --> SchemeTproxy
    LAN --> SchemeTUN
    MihomoTproxy --> RulesEngine
    MihomoTUN --> RulesEngine
```

> [!CAUTION]
> **Критическое предупреждение для пользователей Keenetic + XKeen + nfqws:**
> Включение `auto-route: true` в блоке `tun:` на домашнем роутере заменяет **шлюз по умолчанию (default gateway)** всей операционной системы. Это разрушает цепочку **`nftables -> nfqws -> tproxy`** и приводит к петлям маршрутизации или падению интернета.
> **На Keenetic стандартным решением является прозрачный [TPROXY](Proxy-Ports), а НЕ глобальный `tun.auto-route`.** Блок TUN обычно используют на ПК (Windows, macOS), выделенных Linux-серверах или в режиме селективной маршрутизации по IP-наборам (`route-address-set`).

---

## 1. Базовые параметры активации

| Параметр | Тип | По умолчанию | Описание |
|----------|:---:|:------------:|----------|
| `enable` | `bool` | `false` | Глобальное включение виртуального адаптера TUN. |
| `device` | `string` | `utun0` (macOS), `Mihomo` (Win) | Имя создаваемого сетевого интерфейса. На macOS имя обязано начинаться с `utun` (`utun0`, `utun1`). |
| `mtu` | `int` | `9000` | Максимальный размер передаваемого блока данных (MTU). |
| `strict-route` | `bool` | `false` | Строгий контроль маршрутизации. Защищает от утечек DNS через другие адаптеры на Windows и блокирует доступ к неподдерживаемым сетям на Linux. |
| `auto-detect-interface` | `bool` | `true` | Автоматическое определение основного физического WAN-интерфейса провайдера. |

---

## 2. Выбор сетевого стека (`stack`)

Параметр `stack` определяет программный движок, обрабатывающий пакеты внутри адаптера TUN:

| Режим стека | Производительность | Потребление CPU/RAM | Описание |
|-------------|:------------------:|:-------------------:|----------|
| `mips` | **Высокая** | Низкое | **Стек по умолчанию с v1.19.32.** Собственный TCP/IP-стек Mihomo, лёгкий и быстрый; поддерживает `congestion-controller`. |
| `mixed` | **Максимальная** | **Оптимальное** | Гибрид: системный стек ОС для TCP и изолированный `gvisor` для UDP. |
| `system` | Высокая | Минимальное | Нативный стек ядра Linux. Быстрый, но требует ручной настройки файрвола на некоторых системах. |
| `gvisor` | Средняя | Повышенное | Пользовательский стек Go. Полная изоляция трафика, но повышенный расход CPU на переключение контекста. |

Рекомендация апстрима: по умолчанию используйте `mips`; `system` или `mixed` — если есть проблемы совместимости. `congestion-controller` действует при стеке `mips` (`cubic` по умолчанию, `reno`, `bbr`, `bbr3`):

```yaml
tun:
  enable: true
  stack: mips
  congestion-controller: bbr
```

---

## 3. Автоматизация маршрутизации и DNS Hijack

- `auto-route: true` — автоматически добавляет маршруты в системную таблицу ОС для направления всего трафика в адаптер TUN.
- `auto-redirect: true` — *(только Linux)* автоматически настраивает цепочки `nftables` для прозрачного перехвата TCP-сессий (требует `auto-route: true`).
- `dns-hijack` — список адресов/портов для безусловного перехвата DNS-запросов во внутренний DNS-модуль Mihomo:
  ```yaml
  dns-hijack:
    - any:53
    - tcp://any:53
  ```

### `dns-mode` (с v1.19.33)

Что делать с системным DNS после поднятия адаптера:

| Значение | Поведение |
|----------|-----------|
| `disabled` | Не трогать системный DNS. |
| `native` | Системный DNS указывает на адрес TUN-интерфейса (внутренний резолвер Mihomo). |
| `hijack` | Принудительно забирать трафик на порт 53 у любых DNS-серверов (`strict-route` нужен на Windows, `auto-redirect` — на Linux). |

Если ключ не задан: Windows и Linux используют `hijack` при включённом `auto-route` (иначе `disabled`), macOS — `disabled`. На Keenetic с TPROXY обычно оставляют `disabled`: DNS уже перехвачен правилами XKeen.

```yaml
tun:
  enable: true
  stack: mips
  auto-route: true
  dns-mode: hijack       # disabled / native / hijack
  dns-hijack:
    - any:53
```

---

## 4. Тонкие сетевые настройки Linux и аппаратное ускорение

| Параметр | Значение | Описание |
|----------|:--------:|----------|
| `gso` | `true` | Generic Segmentation Offload (GSO). Снижает нагрузку на процессор за счёт нарезки крупных пакетов чипом сетевой карты. |
| `gso-max-size` | `65536` | Максимальный размер пакета для механизма GSO в байтах. |
| `udp-timeout` | `300` | Таймаут неактивных UDP-сессий в секундах (по умолчанию 5 минут). |
| `endpoint-independent-nat` | `false` | Независимый от конечной точки NAT (Full Cone NAT). Включайте только при явной необходимости для специфических игр/VoIP. |

---

## 5. Фильтрация сетей, MAC-адресов и пользователей

```yaml
tun:
  enable: true
  stack: mixed
  auto-route: true
  auto-detect-interface: true

  # Исключение локальных сетей (чтобы не терять доступ к роутеру, NAS и принтерам)
  route-exclude-address:
    - 192.168.0.0/16
    - 10.0.0.0/8
    - fc00::/7

  # То же, но наборами rule-set (Linux nftables)
  # route-exclude-address-set:
  #   - local-subnets

  # Только трафик с этих/не с этих интерфейсов (Linux)
  # include-interface:
  #   - br-lan
  # exclude-interface:
  #   - wan

  # Выборочный роутинг: направлять в TUN только подсети из именованных rule-set (Linux nftables)
  # route-address-set:
  #   - vpn-subnets

  # Фильтрация по MAC-адресам устройств в LAN (только Linux)
  # include-mac-address:
  #   - "00:11:22:33:44:55"
  # exclude-mac-address:
  #   - "AA:BB:CC:DD:EE:FF"
```

---

## 6. Поля для тонкой настройки

Эти ключи есть в коде ядра, но в апстрим-доках не описаны. По умолчанию их лучше не трогать.

| Параметр | По умолчанию | Назначение |
|----------|:------------:|------------|
| `file-descriptor` | `0` | Использовать уже открытый fd TUN (Android VPNService, встраиваемые прошивки) вместо создания интерфейса по имени. |
| `icmp-timeout` | как в sing-tun | Время жизни ICMP-сессии (пинг через TUN), секунды. |
| `disable-icmp-forwarding` | `false` | Не пропускать ICMP в стек — пинг до TUN-адреса не отвечает. |
| `recvmsgx` | **`true`** | Пакетный приём через `recvmmsg` (Linux). Выключать только для отладки. |
| `sendmsgx` | **`false`** | Пакетная отправка через `sendmmsg`. В текущей реализации при многопоточных загрузках может подвешивать ядро — включайте осознанно. |
| `processors-per-channel` | `1` | Число обработчиков на канал стека `mips`: `1` экономит RAM, больше — пиковая скорость. |
| `loopback-address` | — | Список адресов, которые считать локальными (loopback) для TUN. |

> [!NOTE]
> `sendmsgx: true` и `processors-per-channel` — компромисс «скорость против памяти». На роутере с 128–256 МБ RAM оставляйте значения по умолчанию: комментарий в коде прямо предупреждает о возможном зависании ядра при многопоточных загрузках с включённым `sendmsgx`.

---

## Практические готовые конфигурации

### Вариант 1: Полный TUN-режим для ПК или Linux-сервера

```yaml
tun:
  enable: true
  stack: mips
  device: utun0
  auto-route: true
  auto-redirect: true
  auto-detect-interface: true
  strict-route: true
  mtu: 9000
  gso: true
  gso-max-size: 65536
  udp-timeout: 300
  congestion-controller: bbr
  dns-hijack:
    - any:53
    - tcp://any:53
  route-exclude-address:
    - 192.168.0.0/16
    - 10.0.0.0/8
    - 127.0.0.1/32
    - fc00::/7
```

### Вариант 2: Селективный TUN-режим на роутере (по наборам IP)

```yaml
tun:
  enable: true
  stack: mixed
  device: utun0
  auto-route: true
  auto-redirect: true
  strict-route: false
  mtu: 9000
  route-address-set:
    - zkeenip-blocked-ips
  dns-hijack:
    - any:53
```
