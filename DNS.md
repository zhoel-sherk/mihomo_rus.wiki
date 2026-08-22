# DNS: Hosts, встроенный резолвер и Fake-IP в Mihomo

Встроенный DNS-модуль Mihomo задаётся корневым ключом `dns:`. Он отвечает за то, какими серверами, по каким протоколам (UDP, DoT, DoH, DoQ) и в каком режиме резолвятся доменные имена для приложений, внутренних процессов ядра и правил маршрутизации.

---

## Архитектура полного цикла обработки DNS-запроса

```mermaid
flowchart TD
    ClientReq["DNS Запрос от клиента / приложения"] --> CheckHosts{"1. Проверка блока hosts и системного hosts"}
    
    CheckHosts -->|"Совпадение найдено"| ReturnStatic["Возврат статического IP (0 мс)"]
    CheckHosts -->|"Не найдено"| CheckPolicy{"2. Совпадение в nameserver-policy?"}
    
    CheckPolicy -->|"Да (geosite / domain)"| ExecPolicy["Запрос к целевому DNS / rcode://"]
    CheckPolicy -->|"Нет"| CheckEnhanced{"3. Режим enhanced-mode"}
    
    CheckEnhanced -->|"fake-ip (если не в fake-ip-filter)"| ReturnFake["Выдача Fake-IP (198.18.x.x) клиенту"]
    CheckEnhanced -->|"redir-host / real-ip"| QueryNameserver["4. Запрос к основному nameserver"]
    
    QueryNameserver --> CheckFilter{"5. Проверка ответа через fallback-filter"}
    CheckFilter -->|"Ответ чистый"| ReturnReal["Возврат реального IP"]
    CheckFilter -->|"Ответ загрязнен (IP в ipcidr / geoip)"| QueryFallback["6. Запрос к fallback серверам"]
    QueryFallback --> ReturnFallback["Возврат очищенного IP"]
```

---

## 1. Внутренний блок `dns.hosts` (IP-Pinning и локальный DNS)

Блок `hosts:` является встроенным аналогом системного `/etc/hosts`. Он жестко связывает домен с конкретным IP-адресом и мгновенно возвращает ответ:

```yaml
dns:
  enable: true
  use-hosts: true           # Читать внутренний блок hosts:
  use-system-hosts: true    # Учитывать системный файл /etc/hosts ОС роутера
  hosts:
    # 1. Локальные устройства
    'router.lan': 192.168.1.1
    'nas.home': 192.168.1.10

    # 2. Маски поддоменов (+.domain охватывает корень и все поддомены)
    '+.local': 127.0.0.1

    # 3. Мгновенная блокировка телеметрии на уровне процессора (Null-routing)
    '*.telemetry.microsoft.com': 0.0.0.0
    '*.doubleclick.net': 0.0.0.0

    # 4. IP-Pinning (прямой обход DNS-блокировок без VPS)
    'unblocked-site.org': 185.199.108.153
```

---

## 2. Режимы обработки: `fake-ip` vs `redir-host`

| Свойство | Режим `fake-ip` | Режим `redir-host` |
|----------|:---------------:|:------------------:|
| **Как работает** | Клиент получает мгновенный фиктивный адрес из пула `198.18.0.0/16`. Реальный IP ядро резолвит только при необходимости. | Клиент ждёт реального DNS-ответа от удалённого резолвера. |
| **Скорость отклика DNS** | **Мгновенно (0–1 мс)** | Зависит от задержки до DNS-сервера (20–100 мс) |
| **Сопоставление доменов** | **100% точность** для правил `DOMAIN`, `GEOSITE`, `RULE-SET` | Требует sniffer при прямом обращении по IP |
| **Совместимость с nfqws** | Требует исключений в `fake-ip-filter` для доменов nfqws | Полная совместимость «из коробки» |

> [!TIP]
> Режим `fake-ip` является стандартом де-факто для современных конфигов Mihomo. Для исключения доменов, которые должны получать только реальный IP-адрес, используйте список `fake-ip-filter`.

---

## 3. Цепочки и роли DNS-серверов

| Секция | Роль и назначение | Пример адреса |
|--------|-------------------|---------------|
| `default-nameserver` | **Bootstrap DNS.** Резолвит IP-адреса самих DoH/DoT/DoQ серверов. Должен содержать только прямые IP. | `8.8.8.8`, `tls://223.5.5.5:853` |
| `nameserver` | **Основные серверы.** Обрабатывают обычные пользовательские запросы. | `https://dns.google/dns-query`, `quic://dns.adguard-dns.com:784` |
| `fallback` | **Резервные серверы.** Опрашиваются, если основной сервер недоступен или его ответ отфильтрован `fallback-filter`. | `https://1.1.1.1/dns-query#h3=true`, `tls://dns.quad9.net:853` |
| `direct-nameserver` | **DNS для режима DIRECT.** Начиная с версии v1.19.10 работает как для TCP, так и для UDP соединений. | `system`, `https://common.dot.dns.yandex.net/dns-query` |
| `proxy-server-nameserver` | **DNS для узлов прокси.** Резолвит домены ваших VPS серверов в обход fake-ip. | `1.1.1.1`, `8.8.8.8` |
| `nameserver-policy` | **Селективная маршрутизация DNS.** Перенаправляет конкретные категории доменов на выделенные серверы. | `"geosite:ru": 77.88.8.8` |

---

## 4. Параметры в строке DNS-сервера (`#` и `&`)

В URI серверов можно передавать параметры тонкой настройки:

- `#ProxyName` — отправка DNS-запроса через указанный прокси-узел или группу.
- `#RULES` — отправка DNS-запроса в соответствии с общими правилами маршрутизации `rules:`.
- `&h3=true` — принудительное включение HTTP/3 для DoH серверов.
- `&name-cert-verify=example.com` — проверка конкретного DNSName в сертификате без изменения адреса подключения.
- `&ecs=1.2.3.0/24` — отправка EDNS Client Subnet для геооптимизации ответов CDN.

---

## 5. Оптимизация `fallback-lazy-query` и виртуальная схема `rcode://`

- `fallback-lazy-query: true` — ядро **не отправляет** параллельный запрос в `fallback`, а ждёт ответа от `nameserver`. Запрос в `fallback` идёт только при загрязнении ответа (экономит трафик и RTT).
- `rcode://name_error` — специальная виртуальная схема для мгновенного локального отклонения запросов (sinkholing) без обращения к сети. Доступные коды: `name_error` (NXDOMAIN), `refused`, `format_error`, `server_failure`, `not_implemented`, `success`.

---

## Эталонная конфигурация DNS для роутера

```yaml
# =============================================================================
# ЭТАЛОННЫЙ БЛОК DNS (Fake-IP + DoH/DoQ + Fallback + rcode Sinkhole)
# =============================================================================
dns:
  enable: true
  listen: 0.0.0.0:1053
  ipv6: false
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  prefer-h3: false
  cache-algorithm: arc
  use-hosts: true
  use-system-hosts: true

  # Bootstrap DNS для резолва DoH серверов
  default-nameserver:
    - 8.8.8.8
    - 1.1.1.1
    - tls://223.5.5.5:853

  # Основные быстрые защищённые резолверы
  nameserver:
    - https://dns.google/dns-query
    - https://1.1.1.1/dns-query#name-cert-verify=cloudflare-dns.com
    - quic://dns.adguard-dns.com:784

  # Запасной зарубежный контур
  fallback:
    - https://8.8.8.8/dns-query#h3=true
    - tls://dns.quad9.net:853

  # Оптимизация: опрашивать fallback ТОЛЬКО при отравлении основного ответа
  fallback-lazy-query: true

  # Фильтрация отравленных DNS-ответов
  fallback-filter:
    geoip: true
    geoip-code: RU
    ipcidr:
      - 240.0.0.0/4
      - 0.0.0.0/32
      - 127.0.0.1/32
      - 100.64.0.0/10

  # Выборочные политики DNS по доменам
  nameserver-policy:
    # Российские сервисы резолвим через Яндекс DNS напрямую
    "geosite:category-gov-ru,private":
      - https://common.dot.dns.yandex.net/dns-query
      - 77.88.8.8

    # Мгновенное локальное уничтожение рекламы через rcode NXDOMAIN
    "geosite:category-ads-all":
      - rcode://name_error

  # DNS для резолва доменов ваших прокси VPS
  proxy-server-nameserver:
    - https://1.1.1.1/dns-query
    - 8.8.8.8

  # Исключения из Fake-IP (всегда выдавать настоящий IP)
  fake-ip-filter:
    - "+.lan"
    - "+.local"
    - "+.msftconnecttest.com"
    - "connectivitycheck.gstatic.com"
```
