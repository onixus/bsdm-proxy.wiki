# Конфигурация BSDM-Proxy

**Версия:** `0.5.0` · Шаблон: [bsdm-proxy.env.example](https://github.com/onixus/bsdm-proxy/blob/main/packaging/config/bsdm-proxy.env.example) · Alerts: [alerting.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/alerting.md)

---

## Базовые

| Переменная | Default | Описание |
|-----------|---------|----------|
| `HTTP_PORT` | `1488` | Порт HTTP forward proxy |
| `METRICS_PORT` | `9090` | `/health`, `/ready`, `/metrics`, `/api/acl/*` |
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
| `MAX_CACHE_BODY_SIZE` | `10485760` | Макс. размер body (10 MB) |

Заголовок: `x-cache-status: HIT | L2-HIT | MISS | BYPASS | REVALIDATED`.

---

## Negative cache и revalidation

| Переменная | Default | Описание |
|-----------|---------|----------|
| `NEGATIVE_CACHE_ENABLED` | `false` | Кешировать upstream 403/404 |
| `NEGATIVE_CACHE_TTL_SECONDS` | `60` | TTL negative entry |

Поддержка `Cache-Control`, ETag / `If-Modified-Since`, ответ `304`.

---

## Redis L2

| Переменная | Default | Описание |
|-----------|---------|----------|
| `REDIS_L2_ENABLED` | `false` | Включить L2 |
| `REDIS_URL` | `redis://127.0.0.1:6379` | URL Redis |
| `REDIS_KEY_PREFIX` | `bsdm:http:` | Префикс ключей |

Порядок: **L1 → L2 → hierarchy → origin**.

---

## At-rest compression

| Переменная | Default | Описание |
|-----------|---------|----------|
| `CACHE_COMPRESSION` | `off` | `zstd`, `brotli`, `off` |
| `CACHE_COMPRESS_MIN_BYTES` | `1024` | Мин. размер для сжатия |
| `CACHE_COMPRESS_ZSTD_LEVEL` | `3` | Уровень Zstd (1–22) |

---

## Upstream HTTP/2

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
| `ICP_TIMEOUT_MS` | `100` | Таймаут ICP/HTCP (мс) |
| `ICP_MAX_SIBLING_QUERIES` | `10` | Макс. параллельных запросов |
| `PARENT_TIMEOUT_SECONDS` | `5` | HTTP timeout к peer |

### Phase 4 — digest, discovery, HTCP

| Переменная | Default | Описание |
|-----------|---------|----------|
| `HIERARCHY_DIGEST_ENABLED` | `true` | Фильтровать ICP/HTCP по Bloom digest |
| `HIERARCHY_DIGEST_BITS` | `65536` | Размер Bloom filter |
| `HIERARCHY_USE_HTCP` | `false` | HTCP вместо ICP для siblings |
| `HTCP_BIND` | `0.0.0.0:4827` | UDP bind HTCP server |
| `HTCP_PEER_PORT` | `4827` | Порт HTCP на siblings |
| `PEER_DISCOVERY_ENABLED` | `false` | Multicast auto-discovery |
| `PEER_DISCOVERY_MULTICAST` | `239.255.255.1:3131` | Multicast адрес |
| `PEER_DISCOVERY_INTERVAL_SECONDS` | `30` | Интервал beacon |

→ [hierarchical-caching.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/hierarchical-caching.md)

---

## Аутентификация

| Переменная | Default | Описание |
|-----------|---------|----------|
| `AUTH_ENABLED` | `false` | Включить proxy auth |
| `AUTH_BACKEND` | `basic` | `basic`, `ldap`, `ntlm`, `kerberos` |
| `AUTH_REALM` | `BSDM-Proxy` | Realm |
| `AUTH_CACHE_TTL` | `300` | TTL сессий (сек) |

**Сборка:** `--features auth-ldap | auth-ntlm | auth-kerberos | auth-all`

### LDAP (password auth)

| Переменная | Описание |
|-----------|----------|
| `LDAP_SERVERS` | Список LDAP URL |
| `LDAP_BASE_DN` | Base DN |
| `LDAP_BIND_DN`, `LDAP_BIND_PASSWORD` | Service account |
| `LDAP_USER_FILTER` | Фильтр пользователя |

### NTLM

| Переменная | Описание |
|-----------|----------|
| `NTLM_DOMAIN` | Домен AD |
| `NTLM_AUTH_HELPER` | Samba `ntlm_auth` (рекомендуется) |
| `NTLM_USERS_FILE` | Lab: user:password file |

### Kerberos

| Переменная | Описание |
|-----------|----------|
| `KRB5_KEYTAB` | Путь к keytab |
| `KRB5_SERVICE_PRINCIPAL` | `HTTP/host@REALM` |
| `KRB5_HOSTNAME` | Hostname сервиса |

### LDAP groups после NTLM/Kerberos

| Переменная | Описание |
|-----------|----------|
| `LDAP_GROUP_ENRICHMENT` | `true` (default при `LDAP_SERVERS`) |
| `LDAP_*` | Те же переменные + service bind |

→ [authentication.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/authentication.md)

---

## ACL и категоризация

| Переменная | Default | Описание |
|-----------|---------|----------|
| `ACL_ENABLED` | `false` | ACL engine |
| `ACL_DEFAULT_ACTION` | `allow` | `allow`, `deny`, `redirect` |
| `ACL_RULES_PATH` | — | JSON с правилами |
| `ACL_AUTO_RELOAD` | `false` | Hot reload |
| `ACL_API_TOKEN` | — | Bearer для `/api/acl/*` |
| `CATEGORIZATION_ENABLED` | `false` | URL categorization |

Поддерживаются **TimeWindow**, **group Principal** (LDAP `memberOf`), **REST API** на `METRICS_PORT`.

---

## Rate limiting

| Переменная | Default | Описание |
|-----------|---------|----------|
| `RATE_LIMIT_ENABLED` | `false` | Token bucket |
| `RATE_LIMIT_IP_RPS` | `100` | RPS на IP |
| `RATE_LIMIT_USER_RPS` | `50` | RPS на user |

---

## Alerting (M4)

| Переменная | Default | Описание |
|-----------|---------|----------|
| `ALERT_WEBHOOK_URL` | — | SIEM webhook (alert-worker + Alertmanager) |
| `ALERT_RULES` | all five | `blocked_burst,domain_burst,…` |
| `ALERT_SHANNON_MIN_BITS` | `3.5` | Shannon threshold |
| `ALERT_HIGH_ENTROPY_MODE` | `either` | `shannon` \| `legacy` \| `either` |
| `PHISHTANK_API_KEY` | — | PhishTank `app_key` |

Полный список: [docs/alerting.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/alerting.md) · [alert-worker.env.example](https://github.com/onixus/bsdm-proxy/blob/main/packaging/config/alert-worker.env.example)

---

[← Home](Home) · [Installation Guide](Installation-Guide) · [ТТХ](Specifications)
