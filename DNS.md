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

### 2.1 Тонкие параметры Fake-IP и кэша

| Параметр | По умолчанию | Назначение |
|----------|:------------:|------------|
| `fake-ip-filter-mode` | `blacklist` | `whitelist` — fake-ip выдаётся только совпавшим; `rule` — `fake-ip-filter` работает как правила (`GEOSITE`, `RULE-SET`, `DOMAIN`, `MATCH`). |
| `fake-ip-ttl` | `1` | TTL отдаваемых fake-ip; менять без необходимости не стоит. |
| `prefer-h3` | `false` | DoH-запросы через HTTP/3. Быстрее на «рваных» каналах. |
| `cache-algorithm` | `lru` | `lru` или `arc`; `arc` даёт лучший hit-rate ценой памяти. |
| `cache-max-size` | `4096` | Размер DNS-кэша в записях. На роутере со 128 МБ RAM уменьшите. |
| `use-system-hosts` | `true` | Учитывать системный `/etc/hosts` роутера. |
| `listen-routing-mark` | — | Linux: fwmark на слушающий сокет DNS (для policy routing). |

> [!NOTE]
> `fake-ip-filter-mode: rule` — самый гибкий вариант: список `fake-ip-filter` становится обычным набором правил, где последним действием указывается `fake-ip` (или `real-ip`/`skip`).

> [!WARNING]
> `respect-rules: true` (DNS-запросы через прокси) и `prefer-h3` вместе не рекомендуются: H3-соединения к DNS теряют часть маршрутной информации.

---

## 3. Цепочки и роли DNS-серверов

| Секция | Роль и назначение | Пример адреса |
|--------|-------------------|---------------|
| `default-nameserver` | **Bootstrap DNS.** Резолвит IP-адреса самих DoH/DoT/DoQ серверов. Должен содержать **прямые IP-адреса** (либо `system` — системный DNS). | `8.8.8.8`, `tls://223.5.5.5:853` |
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

## 5. Оптимизация DNS: Ленивые запросы (`fallback-lazy-query`)

### Проблема классической схемы (Параллельный опрос)
В старых версиях Clash/Mihomo ядро отправляло параллельные запросы одновременно во все серверы `nameserver` и `fallback`. На домашних роутерах это вызывало:
1. **Двойную нагрузку на CPU:** Роутер забивался разбором параллельных ответов.
2. **Задержки и зависания (Race Conditions):** Если провайдер сбрасывал TLS-сессии к зарубежным серверам `fallback`, ядро ждало их завершения, задерживая открытие даже обычных российских сайтов.
3. **Лишний подозрительный трафик:** Непрерывный поток зашифрованных DNS-запросов за рубеж привлекал внимание ТСПУ провайдера.

### Решение: `fallback-lazy-query: true` (Последовательный опрос)

> [!NOTE]
> **Частые ошибки (PR Meta-Docs #223).** `fallback-lazy-query` — ключ **уровня `dns:`**, а не вложенный в `fallback-filter`; в чужом примере легко положить его не туда. `enhanced-mode` принимает ещё и `normal` (без fake-ip и redir-host), а в `default-nameserver` допустим `system`.

```mermaid
flowchart TD
    Client["DNS Запрос от браузера"] --> Core["Mihomo DNS Engine"]
    
    subgraph LazyPipeline ["Последовательный конвейер (fallback-lazy-query: true)"]
        Core -->|"1. Запрос ТОЛЬКО в nameserver"| NS["nameserver (Быстрый DoH / DoT) ~10 мс"]
        NS --> Filter{"2. Проверка ответа (fallback-filter)"}
        
        Filter -->|"Чистый ответ (95% запросов)"| InstantReturn["Мгновенный ответ клиенту (10 мс)"]
        Filter -->|"Загрязнен (Bogon / IP блокировки)"| FallbackQuery["3. ТОЛЬКО ТЕПЕРЬ запрос в fallback"]
        FallbackQuery --> FB["fallback (Чистый зарубежный DoH)"]
    end
```

При включении `fallback-lazy-query: true`:
* **95%+ запросов** завершаются мгновенно (5–15 мс) ответом от первого же локального `nameserver`.
* Запасной зарубежный контур `fallback` опрашивается **только тогда, когда ответ `nameserver` загрязнён** (попал в `ipcidr` или не прошёл гео-фильтр).

---

## 6. Sinkholing рекламы через схему `rcode://`

Классические способы блокировки рекламы имеют серьезные недостатки:
* `DOMAIN,ads.com,REJECT` в `rules:` — DNS успешно резолвит IP, браузер пытается открыть сайт, соединение сбрасывается, и браузер делает ещё 3–5 повторных попыток, подвешивая загрузку страницы.
* `'*.ads.com': 0.0.0.0` в `hosts:` — браузер пытается подключиться к `0.0.0.0:443`, ждёт 3–5 секунд системного TCP-таймаута, создавая пустые висящие блоки.

### Решение: Виртуальная схема `rcode://name_error`

В блоке `nameserver-policy` списки рекламы связываются с виртуальной схемой `rcode://`:

```yaml
nameserver-policy:
  "geosite:category-ads-all":
    - rcode://name_error
```

* **Как это работает:** Mihomo мгновенно (за 0 мс) возвращает стандартизированный DNS-ответ **`NXDOMAIN` (Non-Existent Domain / RCODE 3)**.
* **Результат:** Браузер сразу понимает, что такого домена не существует, **не отправляет TCP-пакеты** и не ждёт таймаутов. Страницы загружаются без задержек и пустых фреймов.

#### Доступные коды схемы `rcode://`:
| Код | DNS RCODE | Назначение |
|-----|:---------:|------------|
| `rcode://name_error` | `NXDOMAIN` (3) | **Рекомендуется для рекламы.** Домен не существует. |
| `rcode://refused` | `REFUSED` (5) | Запрос отклонен сервером. |
| `rcode://server_failure` | `SERVFAIL` (2) | Временная ошибка сервера. |
| `rcode://format_error` | `FORMERR` (1) | Ошибка формата запроса. |
| `rcode://not_implemented` | `NOTIMP` (4) | Функция не поддерживается. |
| `rcode://success` | `NOERROR` (0) | Успешный пустой ответ. |

---

## 7. Чек-лист решения проблем с резолвом на роутере

| Симптом / Ошибка | Причина | Как исправить |
|------------------|---------|---------------|
| **Вечная загрузка при старте ядра** | Доменные имена в `default-nameserver` | Указывайте в `default-nameserver` **прямые IP-адреса** (`8.8.8.8`, `1.1.1.1`) или `system`. |
| **VPS-сервер уходит в бесконечный цикл** | Домен VPS резолвится через Fake-IP | Пропишите `proxy-server-nameserver` с реальными DNS серверами. |
| **«Нет подключения к интернету» на смартфонах/ПК** | Fake-IP для системных проверок | Добавьте `msftconnecttest.com` и `connectivitycheck.gstatic.com` в `fake-ip-filter`. |
| **Долгая задержка перед открытием сайтов** | Параллельный опрос fallback серверов | Включите `fallback-lazy-query: true`. |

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

  # 1. BOOTSTRAP DNS: Только прямые IP для резолва DoH/DoT серверов
  default-nameserver:
    - 8.8.8.8
    - 1.1.1.1
    - 77.88.8.8
    - tls://223.5.5.5:853

  # 2. ОСНОВНЫЕ РЕЗОЛВЕРЫ: Быстрый защищённый пул
  nameserver:
    - https://dns.google/dns-query
    - https://1.1.1.1/dns-query#name-cert-verify=cloudflare-dns.com
    - quic://dns.adguard-dns.com:784

  # 3. ЗАПАСНОЙ ЗАРУБЕЖНЫЙ КОНТУР
  fallback:
    - https://8.8.8.8/dns-query#h3=true
    - tls://dns.quad9.net:853

  # 4. ЛЕНИВЫЕ ЗАПРОСЫ: Опрашивать fallback ТОЛЬКО при отравлении ответа nameserver
  fallback-lazy-query: true

  # 5. ФИЛЬТРАЦИЯ ОТРАВЛЕННЫХ DNS-ОТВЕТОВ
  fallback-filter:
    geoip: true
    geoip-code: RU
    ipcidr:
      - 240.0.0.0/4
      - 0.0.0.0/32
      - 127.0.0.1/32
      - 100.64.0.0/10

  # 6. СЕЛЕКТИВНЫЕ ПОЛИТИКИ И SINKHOLING РЕКЛАМЫ
  nameserver-policy:
    # Мгновенное уничтожение рекламы без сетевых задержек и таймаутов
    "geosite:category-ads-all":
      - rcode://name_error

    # Российские сервисы резолвим через быстрый Яндекс DNS напрямую
    "geosite:category-gov-ru,private":
      - https://common.dot.dns.yandex.net/dns-query
      - 77.88.8.8

  # 7. DNS ДЛЯ РЕЗОЛВА ДОМЕНОВ ВАШИХ VPS СЕРВЕРОВ
  proxy-server-nameserver:
    - https://1.1.1.1/dns-query
    - 8.8.8.8

  # 8. ИСКЛЮЧЕНИЯ ИЗ FAKE-IP (Служебные проверки и локальная сеть)
  fake-ip-filter:
    - "+.lan"
    - "+.local"
    - "+.msftconnecttest.com"
    - "connectivitycheck.gstatic.com"
    - "connectivitycheck.android.com"
    - "+.pool.ntp.org"
    - "time.apple.com"
```
