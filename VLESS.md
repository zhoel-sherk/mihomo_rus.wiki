# Протокол VLESS в Mihomo (XTLS Vision, REALITY, XHTTP)

Протокол **VLESS** — это высокопроизводительный облегченный транспортный протокол без встроенного шифрования (шифрование делегируется внешнему TLS-слою). В ядре Mihomo он является основным инструментом для обхода строгой цензуры благодаря поддержке технологий **XTLS Vision**, **REALITY**, постквантовой криптографии **ML-KEM-768** и транспорта **XHTTP (SplitHTTP)**.

```mermaid
flowchart LR
    C["Клиент"] -->|"uTLS ClientHello"| R["REALITY-фронт<br/>(чужой домен)"]
    R -->|"auth по public-key"| S["Ваш сервер"]
    R -->|"не прошёл auth"| Real["Настоящий сайт-маска"]
    S -->|"Vision / XHTTP / gRPC"| Out["Выход в интернет"]
```

---

## 1. Обязательные параметры (Core Fields)

| Параметр | Тип | Пример | Описание |
|----------|:---:|:------:|----------|
| `uuid` | `string` | `aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa` | Уникальный идентификатор пользователя (User ID). |
| `flow` | `string` | `xtls-rprx-vision` | Подпротокол XTLS Vision (защита от статистического анализа TLS). Для обычного VLESS поверх TLS поле `flow` оставляют пустым. |
| `packet-encoding` | `string` | `xudp` | Метод упаковки UDP-пакетов. **Настоятельно рекомендуется `xudp`** (стандарт Xray) — критически важно для онлайн-игр и голосовых каналов Discord без потерь пакетов. |
| `encryption` | `string` | `""` | Метод шифрования. Для VLESS всегда остаётся пустым `""`. |

---

## 2. Параметры маскировки TLS и REALITY

- `tls: true` — включение шифрования TLS (обязательно при использовании REALITY).
- `servername: mirror.yandex.ru` — адрес SNI (Server Name Indication). Домен доверенного сайта-маскировки.
- `client-fingerprint: chrome` — отпечаток браузера uTLS (`chrome`, `firefox`, `safari`, `edge`). Защищает от активного зондирования цензорами.
- `name-cert-verify: example.com` — проверяет конкретное имя DNSName в сертификате без изменения адреса SNI.
- `alpn` — список согласуемых протоколов прикладного уровня (`h2`, `http/1.1`).

---

## 3. Специфический блок REALITY (`reality-opts`)

Технология REALITY позволяет серверу использовать чужой TLS-сертификат популярного доверенного домена (Яндекс, Apple, Microsoft), полностью маскируя рукопожатие под обычный веб-серфинг.

| Параметр | Тип | Пример | Описание |
|----------|:---:|:------:|----------|
| `public-key` | `string` | `"YOUR_PUBLIC_KEY="` | Открытый криптографический ключ X25519 вашего VPS-сервера. |
| `short-id` | `string` | `"0123456789abcdef"` | Короткий шестнадцатеричный ID сессии сервера (может быть пустым `""`). |
| `support-x25519mlkem768` | `bool` | `true` | Включение постквантового гибридного обмена ключами (X25519 + ML-KEM-768 / Kyber). |
| `max-time-difference` | `int` | `60000` | Допустимая разница времени между клиентом и сервером в миллисекундах. |
| `proxy` | `string` | `EntryNode` | Прокси-узел для внешних проверок REALITY. |

---

## 4. Транспортный уровень (`network`) и XHTTP (SplitHTTP)

Помимо классического `network: tcp`, VLESS поддерживает альтернативные транспорты:

- `network: ws` — WebSocket с `ws-opts: { path: /ws, headers: {...} }`.
- `network: grpc` — gRPC с `grpc-opts: { grpc-service-name: "vless-grpc" }`.
- `network: xhttp` — **современный транспорт SplitHTTP/XHTTP**, разделяющий потоки загрузки и отдачи:
  ```yaml
  network: xhttp
  xhttp-opts:
    path: /splithttp-path
    host: cdn.example.com
    mode: stream-one           # Режимы: stream-one, stream-up, packet-up
  ```

---

## 5. Блокировка QUIC/UDP-443 в правилах

> [!TIP]
> При использовании `flow: xtls-rprx-vision` браузеры могут пытаться открывать сайты по протоколу HTTP/3 (QUIC/UDP на порт 443), который идёт мимо алгоритма Vision. Чтобы принудительно заставить браузеры использовать чистый TCP/TLS Vision, добавьте в `rules:` правило:
> ```yaml
> rules:
>   - AND,((NETWORK,UDP),(DST-PORT,443)),REJECT
> ```

---

## Практические эталонные конфигурации

### Вариант 1: VLESS + REALITY + XTLS Vision + Постквантовая защита

```yaml
proxies:
  - name: "VLESS-REALITY-PQ"
    type: vless
    server: 198.51.100.1
    port: 443
    uuid: "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa"
    flow: xtls-rprx-vision
    packet-encoding: xudp              # Оптимально для Discord и игр
    udp: true
    tls: true
    servername: mirror.yandex.ru       # Домен-маска
    client-fingerprint: chrome
    network: tcp
    smux:
      enabled: false                   # Для Vision мультиплексирование выключено
    reality-opts:
      public-key: "YOUR_REALITY_PUBLIC_KEY_HERE"
      short-id: "0123456789abcdef"
      support-x25519mlkem768: true     # Постквантовый обмен ключами
      max-time-difference: 60000
```

### Вариант 2: VLESS + XHTTP (SplitHTTP) через CDN

```yaml
proxies:
  - name: "VLESS-XHTTP-CDN"
    type: vless
    server: 198.51.100.2
    port: 443
    uuid: "bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb"
    tls: true
    servername: cdn.example.com
    client-fingerprint: edge
    network: xhttp
    xhttp-opts:
      path: /xhttp-endpoint
      host: cdn.example.com
      mode: stream-one
    udp: true
```
