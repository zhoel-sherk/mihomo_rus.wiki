# Правила маршрутизации (Routing Rules) в Mihomo

Секция `rules:` задаёт логику маршрутизации сетевого трафика. Правила обрабатываются ядром **строго сверху вниз до первого совпадения**. Как только пакет удовлетворяет условию правила, он немедленно отправляется на указанную цель (**DIRECT**, **REJECT**, имя прокси-группы или подправило), а все строки ниже полностью игнорируются.

---

## Архитектура обработки правил

```mermaid
flowchart TD
    InPacket["Входящий сетевой пакет"] --> Rule1{"1. Правило 1 (SUB-RULE / REMATCH-NAME / DOMAIN)"}
    
    Rule1 -->|"Совпало (SUB-RULE)"| BranchSubRule["Вход в подправило sub-rules:"]
    Rule1 -->|"Совпало (REMATCH-NAME)"| RouteRematch["Отправка в специализированную группу"]
    Rule1 -->|"Не совпало"| Rule2{"2. Правило 2 (GEOSITE / RULE-SET)"}
    
    Rule2 -->|"Совпало"| RouteTarget["Отправка: DIRECT / REJECT / PROXY"]
    Rule2 -->|"Не совпало"| Rule3{"3. Правило 3 (IP-CIDR / GEOIP)"}
    
    Rule3 -->|"Совпало"| RouteTarget
    Rule3 -->|"Не совпало"| RuleFinal{"Финальное правило MATCH"}
    
    RuleFinal --> MatchAction["Безусловное действие по умолчанию (MATCH,DIRECT / MATCH,PROXY)"]
```

---

## 1. Категории селекторов правил

### А. Фильтрация доменов (Domain Matching)
- `DOMAIN,example.com,DIRECT` — точное совпадение доменного имени.
- `DOMAIN-SUFFIX,google.com,PROXY` — совпадение по суффиксу (`google.com`, `mail.google.com`, но **не** `fake-google.com`).
- `DOMAIN-KEYWORD,openai,PROXY` — вхождение ключевого слова в любую часть домена.
- `DOMAIN-WILDCARD,*.microsoft.com,PROXY` — маска подстановки (`*` — любые символы, `?` — один символ).
- `DOMAIN-REGEX,^api.*\.com$,PROXY` — сопоставление по регулярному выражению RegEx.
- `GEOSITE,youtube,PROXY` — сопоставление со встроенной базой категорий доменов `geosite.dat`.

### Б. Фильтрация IP-адресов назначения (Destination IP)
- `IP-CIDR,127.0.0.0/8,DIRECT,no-resolve` — проверка попадания IP в подсеть IPv4.
- `IP-CIDR6,2620:0:2d0:200::7/32,PROXY,no-resolve` — проверка подсети IPv6.
- `IP-ASN,13335,DIRECT,no-resolve` — фильтрация по номеру автономной системы (ASN) Cloudflare / провайдеров.
- `GEOIP,RU,DIRECT,no-resolve` — проверка страны целевого IP по базе `geoip.dat` (двухбуквенный ISO код страны).

### В. Параметры источника (Source Filters)
- `SRC-IP-CIDR,192.168.1.50/32,DIRECT` — привязка правила к конкретному локальному IP-адресу клиента в LAN.
- `SRC-GEOIP,RU,DIRECT` — страна происхождения клиента.
- `SRC-PORT,7777,DIRECT` — исходящий порт клиентского устройства.

### Г. Сетевые порты и протоколы (Ports & Protocols)
- `DST-PORT,80,DIRECT` — целевой порт (поддерживает диапазоны: `50000-65535`).
- `NETWORK,udp,DIRECT` — тип протокола (`tcp` или `udp`).
- `DSCP,4,DIRECT` — совпадение по полю DSCP в IP-заголовке.

### Д. Входящие метаданные и Rematch
- `IN-NAME,mixed-lan,PROXY` — имя входящего слушателя из `listeners:`.
- `IN-TYPE,SOCKS,PROXY` — входящий протокол (`SOCKS`, `HTTP`, `TPROXY`).
- `IN-USER,username,PROXY` — имя пользователя, прошедшего авторизацию.
- `REMATCH-NAME,streaming,STREAMING-GROUP` — проверка метки, установленной псевдо-прокси `type: rematch`.

### Е. Логические операторы (AND, OR, NOT)
Позволяют объединять несколько условий. **Обязательно следите за парными круглыми скобками:**
- `AND,((NETWORK,UDP),(DST-PORT,443)),REJECT` — оператор «И» (оба условия выполнены).
- `OR,((DOMAIN,baidu.com),(NETWORK,UDP)),DIRECT` — оператор «ИЛИ» (хотя бы одно условие).
- `NOT,((DOMAIN,baidu.com)),PROXY` — оператор «НЕ» (инверсия условия).

---

### Ж. Пропуск правила: `PASS` и `PASS-RULE`
Встроенные исходы, которые не отправляют трафик, а **продолжают** сопоставление:
- `DOMAIN-SUFFIX,example.com,PASS` — правило считается совпавшим, текущая ветка пропускается, проверка идёт дальше по списку.
- `DOMAIN-SUFFIX,example.com,PASS-RULE` — отличие проявляется внутри `sub-rules`: `PASS-RULE` не выходит из подправила, а пропускает только текущую ветку и продолжает проверку остальных правил этого же `sub-rule`. `PASS` в той же ситуации завершает подправило и возвращает управление основным `rules:`.

> [!TIP]
> `PASS` удобен, чтобы «перехватить» домен в подправиле и отдать его основным правилам; `PASS-RULE` — чтобы пропустить одно условие внутри подправила, не выходя из него.

> [!WARNING]
> **Ловушка UDP (не описано в апстрим-доках, PR #237).** Если у выбранного узла нет UDP, запрос **не** получает `REJECT`: сопоставление продолжается, `MATCH` тоже пропускается, и пакет уходит через `DIRECT` — наружу светится реальный IP (типичная WebRTC-утечка). В debug-логе это видно как `node UDP is not supported`. Страховка — правило после `MATCH`, которое ловит оставшийся UDP:
>
> ```yaml
> rules:
>   - MATCH,PROXY
>   - NETWORK,UDP,REJECT
> ```
>
> Обратная сторона: вместе с QUIC-трафиком так режется и легитимный UDP (игры, VoIP) у узлов без UDP — включайте, только если такие узлы у вас основные.

---

## 2. Дополнительные параметры: `no-resolve` и `src`

Дописываются в конце строки правила через запятую:

- `no-resolve` — **предотвращает запуск DNS-резолва**. Обязателен для IP-правил (`IP-CIDR`, `GEOIP`, `IP-ASN`), чтобы избежать лишних задержек и утечек DNS-запросов.
- `src` — инвертирует сопоставление целевого IP на IP-адрес источника пакета.

---

## 3. Сторонние списки правил (Rule-Providers)

| Проект | Назначение |
|--------|------------|
| [**antifilter.download**](https://antifilter.download/) | Официальные текстовые списки блокировок (`allyouneed.lst`, `ipsum.lst`, `domains.lst`, `format: text`). |
| [**zkeenip-rulesets**](https://github.com/zxc-rv/zkeenip-rulesets) | Бинарные скомпилированные `.mrs` подсети CDN/хостингов (`cloudflare@ipcidr`, `google@ipcidr`). |
| [**ad-filter**](https://github.com/zxc-rv/ad-filter) | Доменные списки блокировки рекламы Hagezi Pro в формате `adlist.mrs`. |

---

## Практические наборы правил

### Набор 1: Домашний роутер (Keenetic + XKeen + nfqws2)

```yaml
rules:
  # 1. Защита от утечек QUIC в обход TLS Vision
  - AND,((NETWORK,UDP),(DST-PORT,443)),REJECT

  # 2. Локальная сеть
  - IP-CIDR,192.168.0.0/16,DIRECT,no-resolve
  - IP-CIDR,10.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,127.0.0.0/8,DIRECT,no-resolve

  # 3. Домены nfqws2 (напрямую в DIRECT)
  - GEOSITE,youtube,DIRECT
  - GEOSITE,discord,DIRECT
  - GEOSITE,category-gov-ru,DIRECT
  - GEOIP,RU,DIRECT,no-resolve

  # 4. Заблокированные ресурсы
  - RULE-SET,antifilter-ip,PROXY,no-resolve
  - GEOSITE,google,PROXY
  - GEOSITE,telegram,PROXY

  # 5. Финальное правило
  - MATCH,DIRECT
```

### Набор 2: Внешние списки `.mrs` и `antifilter.download`

```yaml
rules:
  # Блокировка рекламы
  - RULE-SET,adlist,REJECT

  # Исключения локальной сети
  - IP-CIDR,192.168.0.0/16,DIRECT,no-resolve

  # Списки antifilter и zkeenip
  - RULE-SET,antifilter-domains,PROXY
  - RULE-SET,antifilter-ip,PROXY,no-resolve
  - RULE-SET,cloudflare@ipcidr,PROXY,no-resolve
  - RULE-SET,google@ipcidr,PROXY,no-resolve

  - MATCH,DIRECT
```
