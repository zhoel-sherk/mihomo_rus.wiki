# Руководство по config.yaml Mihomo

> **Версия документа:** ориентир — ядро Mihomo **v1.19.x** и новее (проверяйте `mihomo -v` и [релизы](https://github.com/MetaCubeX/mihomo/releases): отдельные ключи и значения по умолчанию меняются между версиями).

Справочник по настройке ядра [Mihomo](https://github.com/MetaCubeX/mihomo) (Clash Meta). Официальная вики: [Configuration](https://wiki.metacubex.one/en/config/) (языки страниц в основном EN/ZH).

## С чего начать

- **Что за файл:** рабочая конфигурация Mihomo обычно называется `config.yaml` и лежит в **каталоге данных** ядра (параметр запуска `-d`; на Entware часто `/opt/etc/mihomo/`). На Keenetic фактический путь задаёт XKeen/обвязка — см. [`mihomo/info.txt`](https://github.com/zhoel-sherk/mihomo_rus/blob/main/mihomo/info.txt) в этом репозитории.
- **Как править:** сделайте резервную копию, отредактируйте YAML в редакторе с проверкой отступов, загрузите файл на роутер и **перезапустите** Mihomo. При синтаксической ошибке ядро выведет `Parse config error` и не поднимется — смотрите лог.
- **Дальше:** навигация по разделам слева. Типы исходящих узлов подробно — [вспомогательный документ](https://github.com/zhoel-sherk/mihomo_rus/blob/main/docs/ru/proxies.md); панели — [web-ui.md](https://github.com/zhoel-sherk/mihomo_rus/blob/main/docs/ru/web-ui.md).

## Быстрый старт (минимальный конфиг)

Готовый **публикуемый** пример без личных узлов — **[`mihomo/config.yaml`](https://github.com/zhoel-sherk/mihomo_rus/blob/main/mihomo/config.yaml)** (на устройстве его копируют как `config.yaml` в каталог `-d`). Ниже — укороченный скелет для ориентира (порты, `mode`, DNS, группа, `MATCH`):

```yaml
mixed-port: 10801
allow-lan: true
mode: rule
log-level: info
ipv6: false
find-process-mode: off

proxies: []          # сюда — ваш узел (см. docs/ru/proxies.md и VLESS)

proxy-groups:
  - name: PROXY
    type: select
    proxies:
      - DIRECT

rules:
  - MATCH,PROXY
```

Дополните `dns:`, `tproxy-port`, `rules` под свою схему (XKeen, nfqws) по разделам слева.

## Разделы документации

1. [Глобальная конфигурация (`general`)](General)
2. [Порты прокси (классические поля)](Proxy-Ports)
3. [Виртуальный интерфейс TUN](TUN)
4. [DNS: hosts + dns блок + схемы](DNS)
5. [Sniffer (перехват SNI/Host)](Sniffer)
6. [Входящие `listeners`](Listeners)
7. [Общие поля исходящих `proxies`](Proxies-Common)
8. [Группы `proxy-groups`](Proxy-Groups)
9. [Протокол VLESS](VLESS)
10. [Правила `rules` и rule-set](Rules)
11. [Провайдеры прокси](Proxy-Providers)
12. [Подправила `sub-rules`](Sub-Rules)
13. [Туннели `tunnels`](Tunnels)
14. [Совместная работа с nfqws2 (Keenetic)](nfqws2)
15. [Синхронизация времени `ntp`](NTP)
16. [Экспериментальные опции](Experimental)
