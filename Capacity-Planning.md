# Capacity Planning

Планирование ёмкости для корпоративного развёртывания BSDM-Proxy: кеш HTTP, pipeline логов (Kafka → ClickHouse), ресурсы кластера.

**Версия:** `0.5.0` · см. также [ТТХ / Specifications](Specifications) · [docs/capacity-planning.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/capacity-planning.md)

---

## Референс-сценарий

| Параметр | Значение |
|----------|----------|
| Пользователи | 5 000 |
| Серверы | 300 |
| Hot logs (ClickHouse) | 42 дня (TTL) |
| Cold logs | 28 дней |
| Events/day (medium) | ~4M |
| Peak RPS | ~330–350 |

`CacheEvent` → Kafka → ClickHouse (`bsdm.http_cache`): метаданные запроса **без тела ответа**.

---

## Рекомендуемые лимиты кеша

| Профиль | `CACHE_CAPACITY` | `MAX_CACHE_BODY_SIZE` | `CACHE_TTL` | `CACHE_COMPRESSION` | `REDIS_L2` |
|---------|------------------|----------------------|-------------|---------------------|------------|
| Lab / dev | 10 000 | 10 MB | 3600 | off | off |
| Малый prod | 50 000 | 4 MB | 3600 | zstd | optional |
| **Corporate medium** | **100 000** | **2 MB** | **7200** | **zstd** | **on** |
| Экономия RAM | 5 000 | 512 KB | 600 | off | off |

```bash
CACHE_CAPACITY=100000
MAX_CACHE_BODY_SIZE=2097152
CACHE_TTL_SECONDS=7200
CACHE_COMPRESSION=zstd
REDIS_L2_ENABLED=true
```

---

## Ресурсы (medium, ~4M events/day)

| Компонент | Кол-во | vCPU | RAM | Диск |
|-----------|--------|------|-----|------|
| bsdm-proxy | 4 | 8 | 16 GB | 50 GB SSD |
| Redis L2 | 2 | 4 | 32 GB | 100 GB |
| Kafka | 3 | 4 | 16 GB | 200 GB |
| ClickHouse | 1–3 | 8 | 32 GB | 500 GB NVMe |
| **Итого** | — | ~80 | ~350 GB | ~1.3 TB |

Alertmanager / Grafana / Prometheus — обычно на monitoring-нодах (небольшие CPU/RAM).

---

## Kubernetes

См. [k8s-architecture.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/k8s-architecture.md) и Helm [`charts/bsdm/`](https://github.com/onixus/bsdm-proxy/tree/main/charts/bsdm).

---

[← Home](Home)
