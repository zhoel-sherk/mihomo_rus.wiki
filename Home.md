# Руководство по конфигурации Mihomo (Clash Meta)

> [!NOTE]
> **Версия документа:** сверено с ядром Mihomo **v1.19.34** (11.11.2026) и [исходниками Meta-Docs](https://github.com/MetaCubeX/Meta-Docs) от 15.11.2026. Проверяйте `mihomo -v` и [релизы](https://github.com/MetaCubeX/mihomo/releases): отдельные ключи и значения по умолчанию меняются между версиями.

## Что нового в v1.19.31–v1.19.34

| Возможность | Где описано |
|-------------|-------------|
| `tun: dns-mode` (`disabled` / `native` / `hijack`) | [TUN](TUN) |
| Стек `mips` по умолчанию, `congestion-controller` для TUN | [TUN](TUN) |
| `load-balance: hash-key: in-user` | [Proxy-Groups](Proxy-Groups) |
| Многопользовательский Shadowsocks (`users`), Snell v6, `mieru: tcp-idle-timeout` | [Listeners](Listeners) |
| EasyTier (`type: easytier`) | [Proxies-Common](Proxies-Common) |
| `zerotier: identity-secret` | [Proxies-Common](Proxies-Common) |
| `PASS-RULE`, снайпинг h2c и QUIC v2 | [Rules](Rules), [Sniffer](Sniffer) |

Полный русскоязычный справочник по настройке и практической эксплуатации ядра [Mihomo](https://github.com/MetaCubeX/mihomo) (форк Clash Meta) для домашних роутеров (Keenetic, OpenWrt, Entware), серверов и ПК.

---

## Быстрый старт

### 1. Где находится конфигурация
Рабочий файл настроек называется `config.yaml` и располагается в рабочем каталоге данных ядра (параметр запуска `-d`; на Keenetic/Entware обычно `/opt/etc/mihomo/`). На Keenetic фактический путь задаётся обвязкой XKeen — см. [`mihomo/info.txt`](https://github.com/zhoel-sherk/mihomo_rus/blob/main/mihomo/info.txt).

### 2. Базовый скелет `config.yaml`
Ниже приведён минимальный рабочий каркас без персональных данных:

```yaml
# Основные параметры
mixed-port: 10801
allow-lan: true
mode: rule
log-level: info
ipv6: false
find-process-mode: off

# Исходящие узлы (заполняются вашими серверами)
proxies: []

# Группы переключения
proxy-groups:
  - name: PROXY
    type: select
    proxies:
      - DIRECT

# Правила маршрутизации
rules:
  - MATCH,PROXY
```

---

## Тематические разделы документации

| Раздел | Описание | Сложность |
|--------|----------|:---------:|
| [Глобальная конфигурация (`General`)](General) | Системные флаги, доступ LAN, память `memconservative`, REST API, Geo-базы | Базовый |
| [Классические порты (`Proxy-Ports`)](Proxy-Ports) | Глобальные порты `mixed-port`, `socks-port`, `tproxy-port`, `redir-port` | Базовый |
| [Виртуальный адаптер (`TUN`)](TUN) | L3 перехват сети, `stack: mips`, `dns-mode`, `strict-route`, авто-редирект, фильтры MAC/CIDR | Продвинутый |
| [DNS и Fake-IP (`DNS`)](DNS) | Встроенный резолвер, Hosts, Fake-IP, DoH/DoT/DoQ, `nameserver-policy`, fallback | Средний |
| [Снайпер доменов (`Sniffer`)](Sniffer) | Перехват SNI/Host из пакетов TLS/HTTP/QUIC для сопоставления с правилами | Средний |
| [Входящие порты (`Listeners`)](Listeners) | Многопортовые входы, прозрачный `tproxy`, серверные inbounds (`shadowquic`, `vless`) | Продвинутый |
| [Общие поля узлов (`Proxies-Common`)](Proxies-Common) | Цепочки `dialer-proxy`, мультиплексирование `smux`, разгон TCP Brutal | Средний |
| [Протокол VLESS (`VLESS`)](VLESS) | XTLS Vision, маскировка REALITY, постквантовый ML-KEM-768, транспорт XHTTP | Продвинутый |
| [Группы узлов (`Proxy-Groups`)](Proxy-Groups) | `select`, `url-test`, `fallback`, `load-balance`, регулярные выражения `filter` | Средний |
| [Провайдеры подписок (`Proxy-Providers`)](Proxy-Providers) | Автоскачивание подписок, расшифровка AGE, модификация через `yq v4` | Продвинутый |
| [Правила маршрутизации (`Rules`)](Rules) | Логика `rules:`, типы Domain/IP/Port/ASN, операторы AND/OR/NOT, `RULE-SET` | Средний |
| [Вложенные подправила (`Sub-Rules`)](Sub-Rules) | Изолированные подпрограммы правил для портов и протоколов | Продвинутый |
| [Прямые туннели (`Tunnels`)](Tunnels) | Форвардинг портов на удалённые хосты через прокси или напрямую | Средний |
| [Интеграция с `nfqws2` (Keenetic)](nfqws2) | Безопасное разделение зон ответственности между zapret и Mihomo | Продвинутый |
| [Синхронизация времени (`NTP`)](NTP) | Встроенный клиент времени для защиты от сбоев рукопожатий TLS | Базовый |
| [Экспериментальные флаги (`Experimental`)](Experimental) | Аппаратный GSO, контроль перегрузок ECN, конвертер IP4P | Экспертный |

---

## Практические готовые примеры (Каталог `mihomo/examples/`)

В репозитории проекта собраны проверенные готовые шаблоны конфигураций:

- [`scenario-01-dns-policies.yaml`](https://github.com/zhoel-sherk/mihomo_rus/blob/main/mihomo/examples/scenario-01-dns-policies.yaml) — тонкая настройка DNS, DoQ, DoH, rcode sinkholing рекламы.
- [`scenario-02-tun-dns-hijack.yaml`](https://github.com/zhoel-sherk/mihomo_rus/blob/main/mihomo/examples/scenario-02-tun-dns-hijack.yaml) — виртуальный интерфейс TUN, `strict-route`, `auto-redirect`.
- [`scenario-03-proxy-providers-url-test.yaml`](https://github.com/zhoel-sherk/mihomo_rus/blob/main/mihomo/examples/scenario-03-proxy-providers-url-test.yaml) — подписки, AGE-шифрование, трансформация через yq v4.
- [`scenario-04-sub-rules-tunnels-ntp.yaml`](https://github.com/zhoel-sherk/mihomo_rus/blob/main/mihomo/examples/scenario-04-sub-rules-tunnels-ntp.yaml) — подправила, туннели портов и NTP.
- [`scenario-05-listeners-auth.yaml`](https://github.com/zhoel-sherk/mihomo_rus/blob/main/mihomo/examples/scenario-05-listeners-auth.yaml) — мульти-слушатели, TPROXY, серверные входы ShadowQUIC и VLESS.
- [`scenario-06-zkeenip-rulesets.yaml`](https://github.com/zhoel-sherk/mihomo_rus/blob/main/mihomo/examples/scenario-06-zkeenip-rulesets.yaml) — внешние списки antifilter.download и zkeenip `.mrs`.
- [`scenario-07-ad-filter-mrs.yaml`](https://github.com/zhoel-sherk/mihomo_rus/blob/main/mihomo/examples/scenario-07-ad-filter-mrs.yaml) — блокировка рекламы через Hagezi Pro `.mrs`.
- [`scenario-08-vless-reality-xhttp-modern.yaml`](https://github.com/zhoel-sherk/mihomo_rus/blob/main/mihomo/examples/scenario-08-vless-reality-xhttp-modern.yaml) — VLESS REALITY + Vision + XHTTP + ML-KEM + ECH.
- [`scenario-09-shadowquic-hysteria2-quic.yaml`](https://github.com/zhoel-sherk/mihomo_rus/blob/main/mihomo/examples/scenario-09-shadowquic-hysteria2-quic.yaml) — QUIC-протоколы (ShadowQUIC, Hysteria2 Port Hopping, BBR).
- [`scenario-10-l3-wireguard-zerotier-ipstack.yaml`](https://github.com/zhoel-sherk/mihomo_rus/blob/main/mihomo/examples/scenario-10-l3-wireguard-zerotier-ipstack.yaml) — L3 туннели (WireGuard AmneziaWG, ZeroTier, ip-stack).
- [`scenario-11-rematch-advanced-routing.yaml`](https://github.com/zhoel-sherk/mihomo_rus/blob/main/mihomo/examples/scenario-11-rematch-advanced-routing.yaml) — динамическая разметка маршрутов Rematch.

---

## Дополнительные справочники

- [Справочник по протоколам исходящих прокси (`docs/ru/proxies.md`)](https://github.com/zhoel-sherk/mihomo_rus/blob/main/docs/ru/proxies.md) — полный список поддерживаемых типов узлов и всех их параметров.
- [Трекер Alpha (`docs/ru/alpha-watch.md`)](https://github.com/zhoel-sherk/mihomo_rus/blob/main/docs/ru/alpha-watch.md) — что уже есть в следующем релизе, но ещё не в стабильном.
- [Панели управления Web-UI (`docs/ru/web-ui.md`)](https://github.com/zhoel-sherk/mihomo_rus/blob/main/docs/ru/web-ui.md) — настройка Yacd-meta, Metacubexd, Zashboard и REST API.
- [Управление Geo-файлами (`mihomo/README-GEO.md`)](https://github.com/zhoel-sherk/mihomo_rus/blob/main/mihomo/README-GEO.md) — GeoSite, GeoIP и MMDB базы данных.
