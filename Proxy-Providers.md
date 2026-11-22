# Провайдеры подписок (Proxy Providers) в Mihomo

Секция `proxy-providers:` предназначена для динамической загрузки, автоматического обновления, дешифрования по стандарту AGE и гибкой модификации пулов прокси-серверов из внешних источников (HTTP-подписки, локальные файлы, inline-списки).

---

## Архитектура конвейера обработки подписки

```mermaid
flowchart TD
    Source["Источник (HTTP URL / Локальный файл / Inline)"] --> DownloadStep["1. Загрузка файла (проверка ETag и size-limit)"]
    
    DownloadStep --> AgeDecrypt{"2. Зашифрован по стандарту AGE?"}
    AgeDecrypt -->|"Да (age-secret-key)"| DecryptAction["Расшифровка payload (x25519 / mlkem768)"]
    AgeDecrypt -->|"Нет"| StaticOverride
    
    DecryptAction --> StaticOverride["3. Статические переопределения (override: udp, prefix, etc.)"]
    
    StaticOverride --> DynamicExpr["4. Динамические выражения (override.override-expr: yq v4)"]
    
    DynamicExpr --> FilterStep["5. Фильтрация узлов (filter, exclude-filter, exclude-type)"]
    
    FilterStep --> HealthCheck["6. Контроль доступности (health-check)"]
    
    HealthCheck --> ReadyPool["7. Готовый пул узлов в proxy-groups (use:)"]
```

---

## 1. Базовые параметры управления

| Параметр | Тип | Пример | Описание |
|----------|:---:|:------:|----------|
| `type` | `string` | `http` | Тип источника: `http` (скачивание по URL), `file` (файл на диске), `inline` (встроенный список). |
| `url` | `string` | `"https://example.com/sub.yaml"` | Прямая ссылка на скачивание подписки. |
| `path` | `string` | `./providers/sub.yaml` | Путь сохранения файла на диске относительно каталога `-d`. |
| `interval` | `int` | `3600` | Интервал автоматического обновления в секундах (3600 = 1 час). |
| `proxy` | `string` | `DIRECT` | Прокси-узел или группа для скачивания подписки (если провайдер заблокирован: `proxy: Riga-VLESS`). |
| `size-limit` | `int` | `0` | Лимит размера скачиваемого файла в байтах (`0` — без ограничений). |
| `header` | `object` | `User-Agent: ["mihomo"]` | Кастомные HTTP-заголовки запроса. |

---

## 2. Защищённые подписки по стандарту AGE (`age-secret-key`)

Mihomo поддерживает автоматическую расшифровку зашифрованных ASCII Armor подписок стандарта [age-encryption.org/v1](https://age-encryption.org/v1):

- Поддерживаются стандартные получатели `x25519` и гибридные постквантовые получатели `mlkem768-x25519`.
- Ключ можно передать через параметр `age-secret-key: "AGE-SECRET-KEY-1..."`, аргумент CLI `-age-secret-key` или переменную среды `CLASH_AGE_SECRET_KEY`.

### Встроенные утилиты CLI ядра Mihomo:
```bash
# Генерация ключей:
mihomo age keygen              # Классический ключ X25519
mihomo age keygen-pq           # Постквантовый ключ ML-KEM-768 + X25519

# Экспорт публичного ключа из приватного:
mihomo age convert <secret_key>

# Шифрование и расшифровка файлов:
mihomo age encrypt <public_key> <input_file> <output_file>
mihomo age decrypt <secret_key> <input_file> <output_file>
```

---

## 3. Переопределение параметров серверов (`override`)

### А. Статические поля
- `override.additional-prefix: "VPS | "` — добавление префикса в начало имени каждого сервера.
- `override.udp: true` — принудительное включение UDP для всех узлов.
- `override.name-cert-verify: example.com` — переопределение проверяемого имени в сертификате.
- `override.dialer-proxy: ProxyName` — подключение всех серверов подписки через промежуточный прокси.
- `override.ip-version: ipv4-prefer` — приоритет IP-протокола (`dual`, `ipv4`, `ipv6`, `ipv4-prefer`).

### Б. Динамические выражения `override-expr` (Движок `yq v4`)
Выражения выполняются по очереди и позволяют производить любые трансформации данных на лету:

| Задача | Выражение `override-expr` |
|--------|---------------------------|
| Добавить префикс к имени | `'.name = "[VPS] " + .name'` |
| Очистить пробелы и перевести в верхний регистр | `'.name = (.name \| trim \| upcase)'` |
| Включить TLS только для узлов с портом 443 | `'(select(.port == 443) \| .tls) = true'` |
| Удалить небезопасный флаг | `'del(.skip-cert-verify)'` |
| Задать режим плагина | `'.plugin-opts.mode = "tls"'` |

> [!NOTE]
> Порядок конвейера: расшифровка/скачивание → `override` (статические поля) → `override-expr` (сверху вниз) → `filter`/`exclude-*` → health-check. Ключ CLI `-age-secret-key` (или `CLASH_AGE_SECRET_KEY`) расшифровывает **весь** `config.yaml`, а не подписку — не путайте с полем провайдера `age-secret-key`.

---

## 4. Фильтрация и регулярные выражения

- `filter` — регулярные выражения для отбора серверов по названию. Разделитель нескольких условий — **обратный апостроф** (`` ` ``):
  ```yaml
  filter: "(?i)riga|latvia`(?i)finland|helsinki"
  ```
- `exclude-filter` — регулярные выражения для исключения (разделитель `` ` ``):
  ```yaml
  exclude-filter: "RU|Russia`xxx|test"
  ```
- `exclude-type: "ss|http"` — исключение по типу протокола шифрования через `|`.

---

## Практический эталонный пример `proxy-providers`

```yaml
# =============================================================================
# ПРАКТИЧЕСКИЙ БЛОК PROXY-PROVIDERS (HTTP + AGE + yq v4)
# =============================================================================
proxy-providers:
  # 1. Основная HTTP подписка с автообновлением, фильтрацией и модификацией
  airport_main:
    type: http
    url: "https://example-provider.com/subscription.yaml"
    path: ./providers/airport_main.yaml
    interval: 3600
    proxy: DIRECT
    health-check:
      enable: true
      url: https://www.gstatic.com/generate_204
      interval: 300
      lazy: true
      expected-status: 204
    override:
      udp: true
      override-expr:
        - '.name = (.name | trim)'
        - '(select(.port == 443) | .tls) = true'
        - 'del(.skip-cert-verify)'
    filter: "(?i)germany|frankfurt`(?i)finland|helsinki`(?i)latvia"
    exclude-filter: "RU|Russia`test"
    exclude-type: "ss|http"

  # 2. Зашифрованная AGE подписка (x25519 / mlkem768)
  secure_subscription:
    type: http
    url: "https://secure-provider.com/sub.age"
    path: ./providers/secure_sub.yaml
    interval: 86400
    age-secret-key: "AGE-SECRET-KEY-1XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
    health-check:
      enable: true
      url: https://cp.cloudflare.com
      interval: 600
      lazy: true
```
