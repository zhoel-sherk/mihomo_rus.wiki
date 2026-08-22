# Входящие подключения (Inbounds / Listeners) в Mihomo

Этот блок настраивается внутри секции `listeners:` (или через старые глобальные параметры вроде `mixed-port`). Он определяет, какие порты и протоколы Mihomo открывает на роутере для приема трафика от ваших локальных устройств, а также позволяет превратить сам роутер в полноценный зашифрованный сервер.

Официальное описание **общих полей** каждой записи в списке: [LISTENERS (en)](https://wiki.metacubex.one/en/config/inbound/listeners/) · [LISTENERS (zh)](https://wiki.metacubex.one/config/inbound/listeners/). Полные примеры по типам: [Inbound configuration](https://wiki.metacubex.one/en/config/inbound/).

---

### 1. Общие поля записи в `listeners:`

Поля из [страницы LISTENERS](https://wiki.metacubex.one/en/config/inbound/listeners/) применимы ко **всем** типам inbound (если для конкретного `type` нет своих специфических обязательных ключей):

*   **`name`** — уникальное имя слушателя. На него можно ссылаться в правилах [`IN-NAME`](https://wiki.metacubex.one/en/config/rules/#in-name).
*   **`type`** — вид inbound (`socks`, `http`, `mixed`, `redir`, `tproxy`, `tunnel`, `tun`, `shadowsocks`, `vmess`, `vless`, `trojan`, `tuic`, `shadowquic`, `anytls`, `sudoku`, `trusttunnel` и др.).
*   **`listen`** — адрес привязки (например, `0.0.0.0` или `127.0.0.1`). По умолчанию прослушивает все интерфейсы (`0.0.0.0`).
*   **`port`** — порт или **запись в формате `ports`** (несколько портов и диапазонов в одной строке, например: `114-514/810-1919,65530`).
*   **`rule`** — имя набора из корневого блока `sub-rules:`. Если указанное подправило **не найдено**, для этого inbound используются обычные глобальные **`rules:`**.
*   **`proxy`** — если не пусто, весь трафик с этого inbound сразу уходит на указанный **прокси или группу** мимо глобальных правил `rules:`.
*   **`udp`** — разрешение обработки UDP (`true` / `false`).
*   **`mux-option`** — настройки входящего мультиплексирования (sing-mux/smux): `max-connections`, `min-streams`, `max-streams`, `padding`, `statistic`, `only-tcp`, `brutal-opts`.

---

### 2. Локальные inbounds (прозрачное проксирование и локальные порты)

*   `type: socks` — классический прокси-порт SOCKS5.
*   `type: http` — стандартный HTTP/HTTPS прокси-порт.
*   `type: mixed` — комбинированный порт (автоматически определяет HTTP или SOCKS5 запрос). Самый удобный вариант для ручной настройки программ.
*   `type: redir` — порт для прозрачного перехвата только TCP-трафика с помощью системного механизма `iptables REDIRECT`.
*   `type: tproxy` — порт для полноценного прозрачного проксирования `TPROXY` (обрабатывает и TCP, и UDP трафик без потерь). Идеален для роутеров Keenetic/OpenWrt и связки с `nfqws2`.
*   `type: tunnel` — порт-туннель: весь входящий трафик пересылается на фиксированный `target:` (см. также корневой блок `tunnels:`).
*   `type: tun` — отдельный TUN-inbound в `listeners:` (отличается от корневого `tun:`): настраиваются `inet4-address` / `inet6-address`, `stack: gvisor|lwip`.

---

### 3. Серверные inbounds (роутер как прокси-сервер)

Mihomo умеет работать «в обратную сторону»: вы можете открыть порты наружу, чтобы безопасно подключаться к своему домашнему роутеру из внешней сети по зашифрованным протоколам.

*   `type: shadowsocks` — Shadowsocks-сервер (`cipher: 2022-blake3-aes-256-gcm`, `password`).
*   `type: vmess` / `type: vless` / `type: trojan` — современные серверы с поддержкой TLS/XTLS и **REALITY** (`reality-config` с полями `server-names`, `private-key`, `short-ids`, `max-time-difference` и `proxy`).
*   `type: shadowquic` — сервер ShadowQUIC на базе QUIC и JLS-аутентификации с поддержкой контроля перегрузок Brutal / BBR.
*   `type: tuic` (или `tuic-v4`, `tuic-v5`) — сверхбыстрый сервер TUIC на базе HTTP/3 (QUIC) с `congestion-controller: bbr`.
*   `type: anytls` / `type: sudoku` / `type: trusttunnel` — специализированные серверные протоколы обхода блокировок.

---

### 4. Комплексный пример конфигурации `listeners`

```yaml
listeners:
  # 1. Основной смешанный порт для локальных программ
  - name: mixed-local
    type: mixed
    port: 10810
    listen: 0.0.0.0
    udp: true

  # 2. Прозрачный TPROXY порт, куда XKeen заворачивает трафик сети
  - name: tproxy-routing
    type: tproxy
    port: 10812
    listen: 0.0.0.0
    udp: true

  # 3. Принудительный туннель: весь трафик на порт 10816 уходит строго на VPS
  - name: forced-vps-tunnel
    type: tunnel
    port: 10816
    network: [tcp, udp]
    target: google.com
    proxy: Riga-VLESS

  # 4. Входящий сервер ShadowQUIC для удалённого подключения к роутеру
  - name: inbound-shadowquic
    type: shadowquic
    port: 10443
    listen: 0.0.0.0
    users:
      - username: "myuser"
        password: "mypassword"
    congestion-controller: bbr
```

---

### 5. Запись входа не только через `listeners:`

На странице документации дополнительно описаны корневые поля **`ss-config`**, **`vmess-config`** (URI одной строкой) и блок **`tuic-server`** — по смыслу это тоже входящий трафик, но без отдельного элемента в массиве `listeners:`.
