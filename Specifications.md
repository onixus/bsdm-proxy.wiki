# ТТХ (технические характеристики)

**Версия:** `0.5.0` · **Дата:** 2026-07-16

---

## Общие сведения

| Параметр | Значение |
|----------|----------|
| Назначение | Корпоративный HTTPS forward proxy с кешированием, MITM TLS, ACL, threat analytics |
| Язык / runtime | Rust (edition 2021), Tokio async |
| Мин. Rust (сборка) | **1.88+** (root `Dockerfile` / CI) |
| Лицензия | MIT |
| Бинарники | `proxy`, `cache-indexer`, `alert-worker` |
| Release-пакет | `bsdm-proxy-0.5.0-linux-<arch>.tar.gz` (x86_64, aarch64) |

**Сборка из исходников (Debian/Ubuntu):** `libssl-dev`, `pkg-config`, `cmake`, `librdkafka-dev`, `libclang-dev`  
Для at-rest compression (zstd): `zstd-sys` (нужен `cmake`).

---

## Системные требования

Требования **зависят от сценария**. Не путайте «только proxy» и полный `docker compose.yml` (ClickHouse + Kafka + мониторинг).

| Профиль | CPU | RAM | Диск | Примечание |
|---------|-----|-----|------|------------|
| **Proxy only** (systemd / release-пакет, defaults) | 1–2 ядра | **2 GB** | 5 GB | `CACHE_CAPACITY=10000` |
| **Proxy only** (production) | 4+ ядра | **4–8 GB** | 20+ GB SSD | Зависит от L1 лимитов |
| **Lite compose** | 1–2 ядра | **2–4 GB** | 10 GB | без Kafka/CH |
| **Docker full stack** (`docker-compose.yml`) | 4 ядра | **8 GB** (мин.), **16 GB** рек. | **30+ GB** SSD | Kafka + ClickHouse + Grafana/AM |
| **Proxy + ClickHouse + Redis L2** | 4+ ядра | **16+ GB** | **100+ GB** SSD | рост `bsdm.http_cache` |
| **Redis L2 demo** | 2 ядра | **4 GB** | 10 GB | 2 proxy + Redis |

**Сеть (production):** 1 Gbps+ на прокси-инстанс при MITM TLS и сотнях+ одновременных сессий.

### Оценка RAM кеша L1 (ориентир)

При мелких ответах: `10 000` entries ≈ **1.2 MB**, `100 000` ≈ **12 MB**.  
At-rest compression (`CACHE_COMPRESSION=zstd`) снижает RAM/Redis при крупных телах.

### Диск

| Компонент | Ориентир |
|-----------|----------|
| Бинарники + конфиг | < 100 MB |
| Docker-образы (full stack) | ~5–8 GB |
| ClickHouse data | растёт с объёмом Kafka-событий; закладывайте **десятки–сотни GB** |
| SSD | рекомендуется для ClickHouse/Kafka; для proxy-only допустим HDD при низкой нагрузке |

---

## Сетевые порты

### Proxy (на инстанс)

| Порт | Протокол | Сервис | Env |
|------|----------|--------|-----|
| **1488** | TCP HTTP | Forward proxy (в т.ч. CONNECT) | `HTTP_PORT` |
| **9090** | TCP HTTP | `/health`, `/ready`, `/metrics` | `METRICS_PORT` |
| **3130** | UDP | ICP server (если иерархия) | `ICP_BIND` |
| **4827** | UDP | HTCP server (если `HIERARCHY_USE_HTCP`) | `HTCP_BIND` |
| **3131** | UDP multicast | Peer discovery beacons | `PEER_DISCOVERY_MULTICAST` |

### Инфраструктура (`docker-compose.yml`)

| Порт (host) | Сервис |
|-------------|--------|
| 9092 | Kafka |
| 8123 / 9000 | ClickHouse |
| 8080 | cache-indexer (Search API) |
| 8090 | alert-worker (profile `alerts`) |
| 9091 | Prometheus |
| 9093 | Alertmanager |
| 3000 | Grafana |
| 6379 | Redis (только `docker-compose.redis-l2.yml`) |

---

## Протоколы и трафик

| Возможность | Статус |
|-------------|--------|
| HTTP forward proxy | ✅ |
| HTTPS через proxy (`CONNECT`) | ✅ |
| MITM TLS (порты upstream **443**, **8443**) | ✅ (`MITM_ENABLED`) |
| Upstream HTTP/1.1 | ✅ (default) |
| Upstream HTTP/2 (ALPN h2) | ✅ (`UPSTREAM_HTTP2_ENABLED=false` по умолчанию) |
| Сжатие ответов клиенту (`Accept-Encoding`) | ❌ |
| At-rest сжатие в кеше (zstd/brotli) | ✅ (`CACHE_COMPRESSION=off` по умолчанию) |

---

## Кеширование

| Уровень | Технология | Ключ | TTL |
|---------|------------|------|-----|
| **L1** | `quick_cache` in-memory | `SHA256(method:url)` | `CACHE_TTL_SECONDS` (3600) |
| **L2** | Redis (`REDIS_L2_ENABLED`) | `REDIS_KEY_PREFIX` + тот же hash | остаток TTL записи |
| **Hierarchy** | ICP / HTCP + HTTP peer fetch | L1 lookup по URL | — |
| **Cache digest** | Bloom filter | Фильтрация ICP/HTCP запросов | `HIERARCHY_DIGEST_*` |
| **Negative cache** | In-memory | 403/404 upstream | `NEGATIVE_CACHE_TTL_SECONDS` |

**Порядок lookup:** L1 → L2 → hierarchy (digest → ICP/HTCP → parent) → origin (с revalidation).

**Cacheable:** методы `GET`, `HEAD`; статусы 200, 203, 204, 206, 300, 301, 404, 405, 410, 414, 501.

**Заголовки:** `x-cache-status`: `HIT`, `L2-HIT`, `MISS`, `BYPASS`, `REVALIDATED`.

### Defaults в коде (lab / dev)

| Параметр | Default |
|----------|---------|
| `CACHE_CAPACITY` | 10 000 записей |
| `CACHE_TTL_SECONDS` | 3600 |
| `MAX_CACHE_BODY_SIZE` | 10 485 760 (10 MiB) |
| `CACHE_COMPRESSION` | off |

Теор. max L1 RAM: `CACHE_CAPACITY × MAX_CACHE_BODY_SIZE` (до **~100 GB** при defaults — задайте лимиты осознанно).

### Рекомендуемые лимиты кеша

| Профиль | `CACHE_CAPACITY` | `MAX_CACHE_BODY_SIZE` | `CACHE_TTL` | `CACHE_COMPRESSION` | `REDIS_L2` |
|---------|------------------|----------------------|-------------|---------------------|------------|
| **Lab / dev** | 10 000 | 10 MB | 3600 | off | off |
| **Малый prod** (~0.5–1.5k users) | 50 000 | 4 MB | 3600 | zstd | опционально |
| **Corporate medium** (~5k users) | **100 000** | **2 MB** | **7200** | **zstd** | **on** |
| **Экономия RAM** | 5 000 | 512 KB | 600 | off | off |

Corporate medium — полный расчёт (estimate): [Capacity Planning](Capacity-Planning).

```bash
# Corporate medium (фрагмент env)
CACHE_CAPACITY=100000
MAX_CACHE_BODY_SIZE=2097152
CACHE_TTL_SECONDS=7200
CACHE_COMPRESSION=zstd
CACHE_COMPRESS_MIN_BYTES=8192
REDIS_L2_ENABLED=true
```

---

## Безопасность и политики

| Компонент | Реализация | Примечание |
|-----------|------------|------------|
| Proxy auth Basic | ✅ | `AUTH_ENABLED`, `AUTH_BACKEND=basic` |
| Proxy auth LDAP | ✅ | `--features auth-ldap` |
| NTLM | ✅ | `--features auth-ntlm`, `NTLM_AUTH_HELPER` (рекомендуется) |
| Kerberos / SPNEGO | ✅ | `--features auth-kerberos`, `KRB5_KEYTAB` |
| LDAP groups после SSO | ✅ | `--features auth-all`, `LDAP_GROUP_ENRICHMENT` |
| ACL | ✅ | domain, URL, regex, category, IP, user, **TimeWindow**, **group** |
| URL categorization | ✅ | Shallalist, URLhaus, PhishTank, custom DB |
| Rate limiting | ✅ | Token bucket per IP / user (`RATE_LIMIT_*`) |
| REST ACL API | ✅ | `ACL_API_TOKEN`, `/api/acl/*` на `METRICS_PORT` |
| Negative cache + revalidation | ✅ | `NEGATIVE_CACHE_*`, ETag / `304` |

---

## Наблюдаемость

| Endpoint | Ответ |
|----------|-------|
| `GET /health` | `{"status":"ok"}` |
| `GET /ready` | `ready` / `draining` |
| `GET /metrics` | Prometheus text format |
| `/api/acl/*` | REST ACL CRUD (Bearer `ACL_API_TOKEN`) |

**Метрики:** 30+ серий (request, cache L1/L2, upstream, Kafka, ACL, rate limit, hierarchy `bsdm_proxy_hierarchy_*`, negative cache).

---

## Переменные окружения (сводка defaults)

См. [Configuration](Configuration). Критичные defaults:

| Переменная | Default |
|-----------|---------|
| `HTTP_PORT` | 1488 |
| `METRICS_PORT` | 9090 |
| `MITM_ENABLED` | true |
| `CACHE_CAPACITY` | 10000 |
| `CACHE_TTL_SECONDS` | 3600 |
| `REDIS_L2_ENABLED` | false |
| `UPSTREAM_HTTP2_ENABLED` | false |
| `CACHE_COMPRESSION` | off |
| `HIERARCHY_ENABLED` | false |
| `RATE_LIMIT_ENABLED` | false |
| `AUTH_ENABLED` | false |
| `RUST_LOG` (env.example) | `info,bsdm_proxy=info` |

---

## Docker-образы (инфраструктура)

| Компонент | Образ |
|-----------|-------|
| Kafka | `confluentinc/cp-kafka:7.9.8` |
| Zookeeper | `confluentinc/cp-zookeeper:7.9.8` |
| ClickHouse | `clickhouse/clickhouse-server:24.12` |
| Prometheus | `prom/prometheus:v3.12.0` |
| Alertmanager | `prom/alertmanager:v0.28.1` |
| Grafana | `grafana/grafana:12.3.8` |

Proxy / cache-indexer / alert-worker в compose собираются из локального `Dockerfile`.

---

## Ограничения текущей версии

- NTLM против AD: рекомендуется `NTLM_AUTH_HELPER` (Samba `ntlm_auth`)
- Kerberos: корректный keytab и SPN (`HTTP/hostname@REALM`); feature `auth-kerberos` — AGPL dep
- HTCP — упрощённый wire format (не полный RFC 2756)
- Peer discovery без аутентификации multicast (lab / доверенная сеть)
- Soft `session_id` пока per-node (не shared между репликами)
- ML inline scoring — M5

---

[← Home](Home) · [Configuration](Configuration) · [Release 0.5.0](Release-0.5.0)
