# Доменное снайпирование (Sniffer) в Mihomo

Блок **sniffer** отвечает за глубокий анализ сетевых пакетов на уровне L4/L7. Он извлекает реальное доменное имя (SNI в TLS, заголовок Host в HTTP или ServerName в QUIC) без расшифровки пользовательского контента, позволяя ядру точно сопоставить соединение с доменными правилами `rules:`.

---

## Архитектура работы Sniffer

```mermaid
flowchart TD
    ClientConn["Входящее соединение (по Fake-IP или чистому IP)"] --> SniffFilter{"1. Проверка адреса/домена в skip-* списках"}
    
    SniffFilter -->|"В списке skip-domain / skip-src"| DirectPass["Пропуск без снайпинга (Исходный IP:порт)"]
    SniffFilter -->|"Не в списке"| ProtocolDetect{"2. Определение порта и протокола"}
    
    ProtocolDetect -->|"Порт 443 (TLS)"| ParseTLS["Извлечение ClientHello SNI"]
    ProtocolDetect -->|"Порт 80 (HTTP)"| ParseHTTP["Извлечение заголовка Host:"]
    ProtocolDetect -->|"Порт 443 (QUIC/UDP)"| ParseQUIC["Извлечение QUIC Crypto SNI"]
    
    ParseTLS --> ApplyMapping["3. Сопоставление домена в сессию"]
    ParseHTTP --> ApplyMapping
    ParseQUIC --> ApplyMapping
    
    ApplyMapping --> MatchRules["4. Передача в блок правил rules: (DOMAIN, GEOSITE, etc.)"]
    DirectPass --> MatchRules
```

---

## 1. Глобальные параметры

| Параметр | Тип | По умолчанию | Описание |
|----------|:---:|:------------:|----------|
| `enable` | `bool` | `false` | Глобальное включение модуля снайпера. |
| `force-dns-mapping` | `bool` | `true` | Принудительное сопоставление IP с доменом при обращении по IP (критично для `redir-host` и `fake-ip`). |
| `parse-pure-ip` | `bool` | `true` | Анализировать «чистый» IP-трафик, у которого не было предварительного DNS-запроса от клиента. |
| `override-destination` | `bool` | `true` | Подменять IP-адрес назначения найденным доменным именем для маршрутизации. |

---

## 2. Протоколы анализа (`sniff:`)

Mihomo поддерживает независимую настройку портов и переопределения назначения для каждого протокола:

```yaml
sniffer:
  enable: true
  force-dns-mapping: true
  parse-pure-ip: true
  override-destination: true

  sniff:
    # Анализ стандартного шифрованного HTTPS (TLS ClientHello)
    TLS:
      ports: [443, 8443]

    # Анализ обычного незашифрованного веб-трафика
    HTTP:
      ports: [80, 8080-8880]
      override-destination: true

    # Анализ современного протокола HTTP/3 (QUIC Initial Packet)
    QUIC:
      ports: [443, 8443]
```

С **v1.19.30** `HTTP`-снайфер распознаёт ещё и **h2c** (HTTP/2 без TLS, включая HPACK-заголовки), а `QUIC` — **QUIC v2** (RFC 9369). Дополнительных ключей для этого не нужно, достаточно указать порты.

> [!NOTE]
> Старый список `sniffing: [HTTP, TLS, QUIC]` ещё читается для совместимости, но не даёт настроить порты и `override-destination` для каждого протокола. Используйте блок `sniff:` — `sniffing:` оставлен только для старых конфигов.

---

## 3. Тонкая фильтрация и совместимость с `nfqws2`

> [!TIP]
> **Почему важен `skip-domain` на роутере:**
> Когда трафик обрабатывается связкой `nfqws2 + Mihomo`, подмена адреса снайфером может сломать сессию nfqws. Поэтому домены, обход которых возложен на nfqws (YouTube, Discord, сайты Рунета), обязательно заносятся в `skip-domain`.

| Список | Пример | Описание |
|--------|--------|----------|
| `skip-domain` | `['geosite:ru', 'geosite:youtube', 'geosite:discord']` | Домены и категории GeoSite, которые снайферу **запрещено** модифицировать. |
| `force-domain` | `['+.v2ex.com', '+.google.com']` | Домены, которые снайфер обязан сканировать принудительно. |
| `skip-src-address` | `['192.168.1.50/32']` | Локальные IP-адреса клиентов в LAN, трафик которых исключён из анализа. |
| `skip-dst-address` | `['10.0.0.0/8', '192.168.0.0/16']` | Целевые внешние подсети, обращение к которым снайфер игнорирует. |

---

## Эталонная конфигурация блока `sniffer`

```yaml
# =============================================================================
# ЭТАЛОННЫЙ БЛОК SNIFFER (Keenetic + nfqws2 / Домашний роутер)
# =============================================================================
sniffer:
  enable: true
  force-dns-mapping: true
  parse-pure-ip: true
  override-destination: true

  # Настройка протоколов
  sniff:
    TLS:
      ports: [443, 8443]
    HTTP:
      ports: [80, 8080-8880]
      override-destination: true
    QUIC:
      ports: [443, 8443]

  # Исключения для предотвращения конфликтов с nfqws2 и локальными устройствами
  skip-domain:
    - 'geosite:google'
    - 'geosite:discord'
    - 'geosite:youtube'
    - 'geosite:ru'
    - 'Mijia Cloud'
    - '+.push.apple.com'

  # Исключение локальных сетей
  skip-dst-address:
    - 192.168.0.0/16
    - 10.0.0.0/8
```
