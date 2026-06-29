# Capacity Planning

Планирование ёмкости для корпоративного развёртывания BSDM-Proxy: кеш HTTP, pipeline логов (Kafka → OpenSearch), ресурсы кластера.

**Версия:** `0.2.3-test` · см. также [ТТХ / Specifications](Specifications)

---

## 1. Исходные данные (пример)

| Параметр | Значение |
|----------|----------|
| Пользователи | 5 000 |
| Серверы (исходящий HTTP) | 300 |
| Горячие логи (OpenSearch hot) | **14 дней** |
| Холодные логи (cold / frozen) | **28 дней** (4 недели) |
| Полный срок хранения событий | **42 дня** |

> Если холодный tier = **4 месяца** (120 дней), см. [§4](#4-хранение-логов-opensearch).

### Что попадает в логи

`CacheEvent` → Kafka → OpenSearch (`http-cache`): метаданные запроса **без тела ответа** (URL, method, status, user, IP, `response_size`, timing, `cache_status`). Почти каждый запрос через proxy, включая CONNECT.

| Тип события | Kafka JSON | Документ в OpenSearch |
|-------------|------------|------------------------|
| Cache HIT | ~450–700 B | ~0.8–1.2 KB |
| MISS / POST | ~1–3 KB | ~1.5–3 KB |
| **Среднее для расчёта** | **~800 B** | **~1.2 KB** |

---

## 2. Нагрузка (events/day и RPS)

### Модель

| Источник | Низкий | Средний ★ | Высокий |
|----------|--------|-----------|---------|
| 5 000 пользователей | 100 req/чел/день → **0.5M** | 200 → **1.0M** | 500 → **2.5M** |
| 300 серверов | 3 000 req/сервер/день → **0.9M** | 10 000 → **3.0M** | 30 000 → **9.0M** |
| **Итого events/day** | **~1.4M** | **~4.0M** | **~11.5M** |
| Средний RPS (10 ч) | ~40 | **~110** | ~320 |
| Пиковый RPS (×3) | ~120 | **~330** | ~960 |

★ **Референс для 5k users + 300 servers: ~4M событий/сутки, пик ~300–350 RPS.**

Формулы:

```
events_day = users × req_per_user + servers × req_per_server
avg_rps    = events_day / (active_hours × 3600)
peak_rps   ≈ avg_rps × 2.5…3
```

---

## 3. HTTP-кеш (L1 + Redis L2)

Кешируются только **GET/HEAD** (~60–70% трафика). Ключ: `SHA256(method:url)`.

### Рабочий набор (working set)

| Профиль | Уникальных URL в hot set | Средний объект в кеше |
|---------|--------------------------|------------------------|
| Корпоративный | **50k–200k** | 30–150 KB (с `CACHE_COMPRESSION=zstd`) |

### Рекомендуемые лимиты

См. [Specifications — рекомендуемые профили](Specifications#рекомендуемые-лимиты-кеша).

**Корпоративный / medium (5k users, 300 servers):**

```bash
CACHE_CAPACITY=100000
MAX_CACHE_BODY_SIZE=2097152      # 2 MB — не кешировать ISO/образы целиком
CACHE_TTL_SECONDS=7200
CACHE_COMPRESSION=zstd
CACHE_COMPRESS_MIN_BYTES=8192
CACHE_COMPRESS_ZSTD_LEVEL=3

REDIS_L2_ENABLED=true
REDIS_URL=redis://redis-primary:6379
REDIS_KEY_PREFIX=bsdm:http:
```

### Оценка RAM кеша

| Компонент | Формула | Средний сценарий |
|-----------|---------|------------------|
| **L1** (на 1 proxy) | занятые slots × avg body | **1–3 GB** реально; worst-case до 8 GB |
| **Redis L2** (кластер) | working set × avg body | **16–32 GB** RAM (primary + replica) |
| **Теор. max L1** | `CACHE_CAPACITY × MAX_CACHE_BODY_SIZE` | 100k × 2 MB = **200 GB** — недопустимо без лимита body |

**Практика:** 3–4 proxy × (L1 **2–4 GB**), Redis L2 **24–32 GB** primary.

---

## 4. Хранение логов (OpenSearch)

### Средний сценарий (4M events/day)

| Tier | Срок | Событий | Объём (×1.2 KB) | С репликой |
|------|------|---------|-----------------|------------|
| **Hot** | 14 дней | 56M | ~67 GB | **~130 GB** SSD |
| **Cold** | 28 дней | 112M | ~134 GB | **~134 GB** (1 копия) |
| **Итого 42 дня** | — | 168M | ~200 GB | **~260 GB** |

Формула:

```
docs_tier   = events_per_day × days
storage_gb  ≈ docs_tier × 1.2 KB × replica_factor / 1024³
```

### Cold = 4 месяца (120 дней)

| Tier | Событий | Объём |
|------|---------|-------|
| Hot 14d | 56M | ~130 GB SSD |
| Cold 120d | 480M | **~575 GB** frozen/S3 |

### Kafka (буфер, не архив)

```
kafka_day ≈ events_per_day × 800 B × 0.5 (snappy) ≈ 1.6 GB/день при 4M events
retention 7d → диск 15–50 GB на кластер
```

### OpenSearch — обязательные настройки для scale

Текущий default в коде: **1 shard, 0 replicas** — недостаточно.

| Параметр | Рекомендация (medium) |
|----------|----------------------|
| Shards | **3–6** на hot index |
| Replicas (hot) | **1** |
| ILM | hot 14d → warm/frozen 28d |
| Index | `http-cache-*` по дате (rollover) |

---

## 5. Архитектура (medium)

```
                    [ LB ]
          ┌─────────┼─────────┐
     proxy×3-4   (L1)    Redis L2
          │                    │
          └──────► Kafka ◄─────┘
                      │
              cache-indexer×2
                      │
         OpenSearch hot (14d) → cold (28d)
```

---

## 6. Ресурсы кластера

### Production (~4M events/day, пик ~350 RPS)

| Компонент | Кол-во | vCPU | RAM | Диск |
|-----------|--------|------|-----|------|
| **bsdm-proxy** | 4 | 8 | 16 GB | 50 GB SSD |
| **Redis L2** | 2 (pri+repl) | 4 | 32 GB | 100 GB SSD |
| **Kafka** | 3 | 4 | 16 GB | 200 GB SSD |
| **cache-indexer** | 2 | 2 | 4 GB | 20 GB |
| **OpenSearch hot** | 3 data | 8 | 64 GB (32 heap) | 300 GB NVMe |
| **OpenSearch cold** | 2 frozen | 4 | 32 GB | 500 GB HDD/S3 |
| **Prometheus/Grafana** | 1–2 | 4 | 8 GB | 100 GB |
| **Итого** | — | **~80 vCPU** | **~350 GB** | **~1.3 TB** |

Запас: **+25–30%** на пики и reindex.

### Бюджетный вариант (≤2M events/day)

| Компонент | Конфигурация |
|-----------|--------------|
| proxy | 3 × (4 vCPU, 8 GB) |
| Redis | 1 × 16 GB |
| Kafka | 3 × (4 vCPU, 8 GB) |
| OpenSearch | 2 × (16 GB heap, 200 GB SSD), cold → S3 snapshots |
| **Итого** | ~40 vCPU, ~150 GB RAM |

---

## 7. Сводная таблица лимитов

| Параметр | Lab / default | Corporate medium |
|----------|---------------|------------------|
| Proxy instances | 1 | **3–4** |
| `CACHE_CAPACITY` | 10 000 | **100 000** |
| `MAX_CACHE_BODY_SIZE` | 10 MB | **2 MB** |
| `CACHE_TTL_SECONDS` | 3600 | **7200** |
| `CACHE_COMPRESSION` | off | **zstd** |
| `REDIS_L2_ENABLED` | false | **true** |
| Kafka retention | — | **7 дней** |
| OS hot / cold | — | **14d / 28d** |
| Events/day | <100k | **~4M** |
| Peak RPS | <50 | **~350** |
| Disk (logs, 42d) | <10 GB | **~260 GB** |

---

## 8. Риски и gaps (v0.2.3-test)

1. Один shard OpenSearch в indexer — менять перед prod.
2. ILM hot/cold — настраивается в OpenSearch, не в proxy.
3. `categories` в indexer частично теряются (B11).
4. При >10M events/day — sampling или отдельный audit pipeline.
5. CONNECT + весь HTTP в одном индексе — быстрый рост; фильтрация на indexer.

---

## 9. Мониторинг ёмкости

| Метрика | Порог внимания |
|---------|----------------|
| `bsdm_proxy_cache_l2_errors_total` | рост → Redis |
| `bsdm_proxy_cache_entries` / `cache_size_bytes` | → 80% от лимита RAM |
| Kafka consumer lag (indexer) | >100k сообщений |
| OpenSearch `cluster.health` | yellow >15 min |
| `bsdm_proxy_request_duration_seconds` p95 | >2s при MITM |

---

[← Home](Home) · [ТТХ / Specifications](Specifications) · [Configuration](Configuration)
