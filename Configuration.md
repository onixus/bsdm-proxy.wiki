# Конфигурация BSDM-Proxy

Справочник по переменным окружения. Шаблон: [packaging/config/bsdm-proxy.env.example](https://github.com/onixus/bsdm-proxy/blob/main/packaging/config/bsdm-proxy.env.example)

---

## Базовые

| Переменная | Default | Описание |
|-----------|---------|----------|
| `HTTP_PORT` | `1488` | Порт HTTP forward proxy |
| `METRICS_PORT` | `9090` | `/health`, `/ready`, `/metrics` |
| `MITM_ENABLED` | `true` | MITM TLS (порты 443, 8443) |
| `SHUTDOWN_TIMEOUT_SECONDS` | `30` | Graceful shutdown |
| `UPSTREAM_CA_CERT` | — | PEM CA для доверия upstream (lab/tests) |
| `RUST_LOG` | см. [logging.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/logging.md) | Фильтр логов |

CA для MITM: `/certs/ca.key`, `/certs/ca.crt` (или `./certs/`).

---

## Кеш L1

| Переменная | Default | Описание |
|-----------|---------|----------|
| `CACHE_CAPACITY` | `10000` | Макс. записей L1 |
| `CACHE_TTL_SECONDS` | `3600` | TTL всех записей (сек) |
| `MAX_CACHE_BODY_SIZE` | `10485760` | Макс. размер body для кеширования (10 MB) |

Заголовок ответа: `x-cache-status: HIT | MISS | BYPASS | L2-HIT`.

---

## Redis L2 (M2)

Распределённый кеш между инстансами. Порядок: **L1 → L2 → hierarchy → origin**.

| Переменная | Default | Описание |
|-----------|---------|----------|
| `REDIS_L2_ENABLED` | `false` | Включить L2 |
| `REDIS_URL` | `redis://127.0.0.1:6379` | URL Redis |
| `REDIS_KEY_PREFIX` | `bsdm:http:` | Префикс ключей (`SHA256(method:url)`) |

Метрики: `bsdm_proxy_cache_l2_hits_total`, `bsdm_proxy_cache_l2_misses_total`, `bsdm_proxy_cache_l2_errors_total`.

Демо: `docker compose -f docker-compose.redis-l2.yml up -d --build`

Корпоративные лимиты (5k users, 300 servers): [Capacity Planning](Capacity-Planning).

---

## At-rest compression (M2)

Сжатие тел в L1/L2. Клиент получает **распакованный** ответ.

| Переменная | Default | Описание |
|-----------|---------|----------|
| `CACHE_COMPRESSION` | `off` | `zstd`, `brotli`, `off` |
| `CACHE_COMPRESS_MIN_BYTES` | `1024` | Мин. размер для сжатия |
| `CACHE_COMPRESS_ZSTD_LEVEL` | `3` | Уровень Zstd (1–22) |

Ответы с `Content-Encoding` не сжимаются повторно.

---

## Upstream HTTP/2 (M2)

| Переменная | Default | Описание |
|-----------|---------|----------|
| `UPSTREAM_HTTP2_ENABLED` | `false` | ALPN `h2` на TLS upstream |

---

## Иерархический кеш

| Переменная | Default | Описание |
|-----------|---------|----------|
| `HIERARCHY_ENABLED` | `false` | Включить иерархию |
| `CACHE_PARENTS` | — | `host:port[:weight]` |
| `CACHE_SIBLINGS` | — | `host:port[:weight][:icp_port]` |
| `CACHE_SELECTION_STRATEGY` | `round-robin` | `round-robin`, `weighted`, `closest`, `hash` |
| `ICP_BIND` | `0.0.0.0:3130` | UDP bind ICP server |
| `ICP_CLIENT_BIND` | `0.0.0.0:0` | Bind ICP-клиента |
| `ICP_PEER_PORT` | `3130` | ICP-порт siblings по умолчанию |
| `ICP_TIMEOUT_MS` | `100` | Таймаут ICP (мс) |
| `ICP_SERVER_ENABLED` | `true` | Запускать локальный ICP server |
| `ICP_MAX_SIBLING_QUERIES` | `10` | Макс. параллельных ICP-запросов |
| `PARENT_TIMEOUT_SECONDS` | `5` | HTTP timeout к peer |

→ [hierarchical-caching.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/hierarchical-caching.md)

---

## Аутентификация

| Переменная | Default | Описание |
|-----------|---------|----------|
| `AUTH_ENABLED` | `false` | Включить proxy auth |
| `AUTH_BACKEND` | `basic` | `basic`, `ldap` (**сборка** `--features auth-ldap`). **`ntlm` не реализован** |
| `AUTH_REALM` | `BSDM-Proxy` | Realm |
| `AUTH_CACHE_TTL` | `300` | TTL сессий (сек) |

---

## ACL и категоризация

| Переменная | Default | Описание |
|-----------|---------|----------|
| `ACL_ENABLED` | `false` | ACL engine |
| `ACL_DEFAULT_ACTION` | `allow` | `allow`, `deny`, `redirect` |
| `ACL_RULES_PATH` | — | JSON с правилами |
| `ACL_AUTO_RELOAD` | `false` | Hot reload |
| `CATEGORIZATION_ENABLED` | `false` | URL categorization |

Поддерживаются **TimeWindow** (`HH:MM`) и **group Principal** (LDAP `memberOf`).

---

## Rate limiting

| Переменная | Default | Описание |
|-----------|---------|----------|
| `RATE_LIMIT_ENABLED` | `false` | Token bucket |
| `RATE_LIMIT_IP_RPS` | `100` | RPS на IP |
| `RATE_LIMIT_IP_BURST` | `200` | Burst IP |
| `RATE_LIMIT_USER_RPS` | `50` | RPS на user |
| `RATE_LIMIT_USER_BURST` | `100` | Burst user |
| `RATE_LIMIT_MAX_KEYS` | `10000` | Макс. ключей |

Метрика: `bsdm_proxy_rate_limit_rejected_total`.

---

## Cache-indexer

| Переменная | Default | Описание |
|-----------|---------|----------|
| `KAFKA_BROKERS` | `kafka:9092` | Брокеры |
| `KAFKA_TOPIC` | `cache-events` | Топик |
| `OPENSEARCH_URL` | `http://opensearch:9200` | OpenSearch |

---

[← Home](Home) · [Installation Guide](Installation-Guide) · [ТТХ](Specifications)
