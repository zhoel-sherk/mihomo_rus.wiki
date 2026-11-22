# Вложенные подправила (Sub-Rules) в Mihomo

Секция `sub-rules:` позволяет создавать независимые, изолированные списки правил маршрутизации. Они работают как «функции» или «подпрограммы» внутри сетевого движка Mihomo, предотвращая раздувание и замедление глобального блока `rules:`.

```mermaid
flowchart TD
    Packet["Соединение"] --> Main["rules: сверху вниз"]
    Main -->|"SUB-RULE,(условие),имя"| Sub["sub-rules.имя"]
    Sub -->|"внутренние правила"| Action["DIRECT / REJECT / PROXY"]
    Sub -->|"PASS"| Back["Возврат в rules:"]
    Sub -->|"PASS-RULE"| SubNext["Следующее правило этого же sub-rule"]
    Back --> Main
```

---

## 1. Синтаксис и структура

Подправила объявляются в корневом блоке `sub-rules:` под произвольными именами. Внутри каждого подправила используется стандартный синтаксис правил (`DOMAIN`, `IP-CIDR`, `GEOSITE`, `MATCH`):

```yaml
sub-rules:
  # Подправило 1: Изоляция офисной сети
  office_rules:
    - DOMAIN-SUFFIX,corp.internal,DIRECT
    - IP-CIDR,10.0.0.0/8,DIRECT,no-resolve
    - GEOSITE,category-ads-all,REJECT
    - MATCH,PROXY

  # Подправило 2: Строгая фильтрация TCP
  strict_tcp:
    - DOMAIN-KEYWORD,telemetry,REJECT
    - DOMAIN-KEYWORD,tracking,REJECT
    - MATCH,DIRECT

  # Подправило 3: Маршрутизация AI-сервисов
  ai_cluster:
    - DOMAIN-SUFFIX,openai.com,AI-PROXY
    - DOMAIN-SUFFIX,anthropic.com,AI-PROXY
    - DOMAIN-SUFFIX,claude.ai,AI-PROXY
    - MATCH,DIRECT
```

---

## 2. Сценарии вызова подправил

### Сценарий А: Вызов из глобального блока `rules:` (Ветвление)
Позволяет отправить трафик на проверку в подправило только при выполнении базового условия (`if/then` логика):

```yaml
rules:
  # Если протокол TCP — направить в strict_tcp
  - SUB-RULE,(NETWORK,tcp),strict_tcp

  # Если домен содержит openai или claude — направить в ai_cluster
  - SUB-RULE,(DOMAIN-KEYWORD,openai),ai_cluster
  - SUB-RULE,(DOMAIN-KEYWORD,claude),ai_cluster

  # Общие правила
  - GEOSITE,google,PROXY
  - MATCH,DIRECT
```

### Сценарий Б: Привязка к порту в блоке `listeners:`
Позволяет конкретному входящему порту обрабатывать трафик по индивидуальной логике, полностью минуя глобальный `rules:`:

```yaml
listeners:
  - name: guest-socks
    type: socks
    port: 10890
    listen: 127.0.0.1
    rule: office_rules           # Весь трафик порта идёт строго по office_rules
```

---

## 3. Преимущества производительности

> [!TIP]
> Использование `sub-rules` существенно снижает нагрузку на центральный процессор роутера. Вместо прогона каждого сетевого пакета через общий список из тысяч правил, ядро сразу отсекает неподходящие типы трафика и направляет сессию в компактный специализированный список.
