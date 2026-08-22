# Совместная работа Mihomo и nfqws2 (Keenetic / Linux)

**nfqws2** (ветка **zapret**) работает на низком уровне очереди netfilter (**NFQUEUE**): модифицирует пакеты (десинхронизация, фрагментация заголовков, фейковые пакеты) для обхода DPI провайдера. **Mihomo** решает прикладную задачу маршрутизации: определяет, куда направить поток (**DIRECT**, прокси-сервер, **REJECT**), принимая трафик через **tproxy** или **TUN**.

Обе системы отлично работают совместно, если чётко разделить их роли и не допускать конкуренции за одни и те же действия.

---

## Архитектура прохождения сетевого пакета

```mermaid
flowchart TD
    ClientLAN["Клиент в локальной сети (ПК / Смартфон)"] --> NFTablePrerouting["nftables / iptables (PREROUTING)"]
    
    NFTablePrerouting --> CheckTarget{"Трафик подлежит обработке nfqws?"}
    CheckTarget -->|"Да (YouTube, Discord, etc.)"| NFQueue["Очередь NFQUEUE: nfqws2"]
    CheckTarget -->|"Нет"| CheckMihomo
    
    NFQueue -->|"Пакеты десинхронизированы"| CheckMihomo{"Маршрутизация в Mihomo?"}
    
    CheckMihomo -->|"Да (TPROXY порт 1181)"| MihomoCore["Mihomo: TPROXY Inbound"]
    CheckMihomo -->|"Нет (Чистый DIRECT)"| WANOutDirect["Прямой выход в WAN"]
    
    MihomoCore --> RulesCheck{"Проверка в rules:"}
    RulesCheck -->|"DIRECT"| WANOutDirect
    RulesCheck -->|"PROXY (VLESS / ShadowQUIC)"| VPSOut["Исходящий прокси VPS"]
    RulesCheck -->|"REJECT"| DropPacket["Сброс пакета (0 мс)"]
```

---

## Чек-лист предотвращения конфликтов

| Компонент | Рекомендуемая настройка | Почему это важно |
|-----------|------------------------|------------------|
| **`ipv6`** | `ipv6: false` | zapret/nfqws2 на роутере обычно оптимизирован под IPv4. Лишние AAAA-запросы могут уводить трафик мимо цепочки десинхронизации. |
| **`find-process-mode`** | `find-process-mode: off` | Процессы клиентских ПК за NAT роутер не видит; отключение проверки бережёт процессор. |
| **`fake-ip-filter`** | `real-ip` для доменов nfqws | nfqws строит сессию к реальному IP-адресу; подмена адреса на `198.18.x.x` ломает логику nfqws. |
| **`sniffer.skip-domain`** | `geosite:ru`, `geosite:youtube`, `geosite:discord` | Предотвращает перезапись адреса назначения снайфером поверх того, что уже изменил nfqws. |
| **`ip-version` у узлов** | `ip-version: ipv4` или `ipv4-prefer` | Гарантирует, что соединение с вашим VPS не пойдёт по непредсказуемому IPv6 маршруту. |
| **TUN vs TPROXY** | **Использовать TPROXY**, избегать `tun.auto-route: true` | `tun.auto-route` захватывает маршрут по умолчанию и перехватывает трафик до nfqws. |

---

## 1. Настройка DNS и Fake-IP для совместной работы

Для сервисов, которые nfqws обрабатывает напрямую (например, YouTube и Discord), необходимо предотвратить выдачу Fake-IP:

```yaml
dns:
  enable: true
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16

  # Выдавать реальные IP-адреса для доменов, обрабатываемых nfqws
  fake-ip-filter:
    - "+.youtube.com"
    - "+.googlevideo.com"
    - "+.ytimg.com"
    - "+.discord.gg"
    - "+.discord.com"
    - "+.discordapp.com"
    - "+.discordapp.net"
    - "+.lan"
    - "+.local"
```

---

## 2. Настройка Sniffer (Исключения `skip-domain`)

```yaml
sniffer:
  enable: true
  force-dns-mapping: true
  parse-pure-ip: true
  override-destination: true
  sniff:
    TLS:
      ports: [443, 8443]
    HTTP:
      ports: [80, 8080-8880]
      override-destination: true
    QUIC:
      ports: [443, 8443]

  # Запретить снайферу переопределять домены nfqws
  skip-domain:
    - 'geosite:google'
    - 'geosite:youtube'
    - 'geosite:discord'
    - 'geosite:ru'
```

---

## 3. Базовый порядок правил в блоке `rules:`

> [!IMPORTANT]
> Правила обрабатываются **строго сверху вниз**. Трафик, который должен обрабатываться через nfqws напрямую, должен попадать в правило **`DIRECT` раньше**, чем сработают общие правила отправки в прокси:

```yaml
rules:
  # 1. Локальная сеть роутера
  - IP-CIDR,192.168.0.0/16,DIRECT,no-resolve
  - IP-CIDR,10.0.0.0/8,DIRECT,no-resolve

  # 2. Сервисы, работающие через nfqws (напрямую в DIRECT)
  - GEOSITE,youtube,DIRECT
  - GEOSITE,discord,DIRECT
  - GEOSITE,category-gov-ru,DIRECT
  - GEOIP,RU,DIRECT,no-resolve

  # 3. Заблокированные ресурсы — на ваш зарубежный прокси
  - RULE-SET,antifilter-ip,PROXY,no-resolve
  - GEOSITE,google,PROXY
  - GEOSITE,telegram,PROXY

  # 4. Финальное правило
  - MATCH,DIRECT
```

---

## 4. Продвинутая селекция: Разделение трафика через Rematch и Sub-Rules

Часто возникает задача гибкого гибридного разделения: например, веб-интерфейс и чаты Discord/YouTube пустить напрямую через **`nfqws2` (`DIRECT`)**, а тяжелые голосовые UDP-каналы Discord (которые nfqws может не пробивать на мобильных или консолях) или специфические CDN направить в зашифрованный туннель на **VPS (`PROXY`)**.

Для этого используется псевдо-прокси `type: rematch` совместно с `REMATCH-NAME` или изолированными `sub-rules:`.

### Вариант А: Изоляция конвейера nfqws через `target-sub-rule`
Позволяет вынести все сложные правила проверки в компактное подправило:

```yaml
proxies:
  - name: "Node-VPS"
    type: vless
    server: 198.51.100.1
    port: 443
    uuid: "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa"
    flow: xtls-rprx-vision
    packet-encoding: xudp
    udp: true

  # Псевдо-прокси для перенаправления в подправило nfqws
  - name: "route-to-nfqws"
    type: rematch
    target-sub-rule: "nfqws_pipeline"

sub-rules:
  nfqws_pipeline:
    # 1. Голосовой трафик Discord (UDP) отправляем на VPS
    - AND,((DOMAIN-KEYWORD,discord),(NETWORK,UDP)),Node-VPS
    # 2. Веб-трафик Discord и YouTube пускаем напрямую в nfqws2
    - DOMAIN-SUFFIX,discord.com,DIRECT
    - DOMAIN-SUFFIX,discord.gg,DIRECT
    - DOMAIN-SUFFIX,youtube.com,DIRECT
    - DOMAIN-SUFFIX,googlevideo.com,DIRECT
    - MATCH,DIRECT

rules:
  # Направляем YouTube и Discord в специализированный изолированный конвейер
  - GEOSITE,youtube,route-to-nfqws
  - GEOSITE,discord,route-to-nfqws

  # Заблокированные ресурсы, которые nfqws не пробивает
  - GEOSITE,telegram,Node-VPS
  - GEOSITE,openai,Node-VPS

  - MATCH,DIRECT
```

### Вариант Б: Двухступенчатая маркировка через `target-rematch-name`

```yaml
proxies:
  - name: "mark-for-nfqws"
    type: rematch
    target-rematch-name: "zapret-direct"

rules:
  # --- ЭТАП 2: Обработка метки (ОБЯЗАТЕЛЬНО ВЫШЕ правил вызова rematch) ---
  - REMATCH-NAME,zapret-direct,DIRECT

  # --- ЭТАП 1: Первичная маркировка трафика под nfqws ---
  - GEOSITE,youtube,mark-for-nfqws
  - GEOSITE,discord,mark-for-nfqws

  # Остальные правила
  - GEOSITE,google,PROXY
  - MATCH,DIRECT
```

> [!CAUTION]
> **Защита от бесконечного цикла (зацикливания):**
> Правило `REMATCH-NAME,метка,ЦЕЛЬ` обязано располагаться **строго выше** правила, вызывающего псевдо-прокси `rematch`. Иначе на повторном проходе сессия снова попадёт в то же правило и образует бесконечный цикл.

---

## Диагностика и отладка связки

1. **Проверка nfqws:** Проверьте лог nfqws на наличие десинхронизированных пакетов.
2. **Проверка счётчиков nftables:** Убедитесь, что пакеты попадают в нужные цепочки:
   ```bash
   nft list table inet xkeen
   ```
3. **Логи Mihomo:** Временно включите `log-level: debug` в `config.yaml` и перезапустите ядро, чтобы отследить, по какому именно правилу направляется конкретная сессия.
