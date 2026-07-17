# Capacity Planning

Планирование ёмкости для корпоративного развёртывания BSDM-Proxy: кеш HTTP, pipeline логов (Kafka → ClickHouse), ресурсы кластера.

**Версия:** `0.5.0` · канон в репо: [docs/capacity-planning.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/capacity-planning.md) · [ТТХ / Specifications](Specifications)

---

## Статус цифр

Таблицы ниже — **estimate / planning sketch**, не результат нагрузочного прогона на N пользователей.
Peak RPS — **прокси-запросы / CacheEvent**, не page loads.

## Референс-сценарий (corporate medium)

| Параметр | Значение | Как получено |
|----------|----------|--------------|
| Пользователи | 5 000 | сценарий-ориентир |
| Серверы (endpoints) | 300 | сценарий-ориентир |
| Hot logs (ClickHouse) | 42 дня | политика хранения |
| Cold logs | 28 дней | политика хранения |
| Events/day | ~4M | ≈ 800 событий/user/day × 5k |
| Avg RPS | ~46 | 4M / 86 400 |
| Peak RPS | ~330–350 | ≈ ×7–8 к среднему |

## Профили кеша

| Профиль | Пользователи | `CACHE_CAPACITY` | `MAX_CACHE_BODY_SIZE` | `CACHE_TTL` | `CACHE_COMPRESSION` | `REDIS_L2` |
|---------|--------------|------------------|----------------------|-------------|---------------------|------------|
| Lab / dev | — | 10 000 | 10 MB | 3600 | off | off |
| **Малый prod** | **~0.5–1.5k** | **50 000** | **4 MB** | **3600** | **zstd** | **optional** |
| Corporate medium | ~5k | 100 000 | 2 MB | 7200 | zstd | on |
| Экономия RAM | lab / edge | 5 000 | 512 KB | 600 | off | off |

```bash
CACHE_CAPACITY=100000
MAX_CACHE_BODY_SIZE=2097152
CACHE_TTL_SECONDS=7200
CACHE_COMPRESSION=zstd
REDIS_L2_ENABLED=true
```

## Ресурсы: corporate medium (~4M events/day)

vCPU / RAM / диск — **на один инстанс**.

| Компонент | Кол-во | vCPU / инст. | RAM / инст. | Диск / инст. |
|-----------|--------|--------------|-------------|--------------|
| bsdm-proxy | 4 | 8 | 16 GB | 50 GB SSD |
| Redis L2 | 2 | 4 | 32 GB | 100 GB |
| Kafka | 3 | 4 | 16 GB | 200 GB |
| ClickHouse | 1 или 3 | 8 | 32 GB | 500 GB NVMe |

| Итого | vCPU | RAM | Диск |
|-------|------|-----|------|
| **CH ×1** | **60** | **208 GB** | **~1.5 TB** |
| **CH ×3** | **76** | **272 GB** | **~2.5 TB** |

Monitoring — отдельно (~2–4 vCPU / 4–8 GB). Тяжесть рефа — Kafka + ClickHouse + Redis; data plane при ~350 RPS легче 4×8 vCPU (запас под MITM/ACL/рост).

## Ресурсы: малый prod (~1k users)

Peak **~60–70 RPS**, **~0.8M** events/day.

| Вариант | Состав | vCPU | RAM | Диск |
|---------|--------|------|-----|------|
| **Lite SWG** | 2× proxy за LB | ~8 | ~16 GB | ~80 GB SSD |
| **Полный** | 2× proxy + Kafka 1–3 + CH×1 | ~20–30 | ~50–80 GB | ~0.5 TB |

Proxy на инстанс: **4 vCPU / 8 GB / 40 GB SSD**. Redis L2 при ~1k не обязателен.

---

## Kubernetes

См. [k8s-architecture.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/k8s-architecture.md) и Helm [`charts/bsdm/`](https://github.com/onixus/bsdm-proxy/tree/main/charts/bsdm).

---

[← Home](Home)
