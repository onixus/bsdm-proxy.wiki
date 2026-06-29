# Roadmap & Milestones

Полный документ: [docs/roadmap.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/roadmap.md)

**Цель проекта:** альтернатива Squid с ретропоиском и ML для аномалий, фишинга и C&C.

---

## Обзор

| Milestone | Версия | Фокус | Статус |
|-----------|--------|-------|--------|
| **M1** Foundation | v0.2.x | Ядро прокси, ACL, observability, иерархия | ✅ Done |
| **M2** Squid parity | v0.3.x | L2, HTTP/2, compression, полный ACL | ~45% |
| **M3** Retro-search | v0.4.x | OpenSearch dashboards, поиск по истории | ~15% |
| **M4** Threat analytics | v0.5.x | Rule-based алерты, C&C heuristics | ~5% |
| **M5** ML security | v1.0.x | ML anomaly, phishing, C&C detection | ~0% |

---

## M1 — Foundation ✅

- Hyper forward proxy + MITM TLS
- L1 cache, Kafka → OpenSearch
- Prometheus + Grafana
- Auth Basic/LDAP, ACL, categorization
- Hierarchy Phase 3 (ICP, peer fetch)
- Rate limiting, `ProxyService` в lib
- Release packaging, E2E/smoke tests

---

## M2 — Squid parity (в работе)

| Задача | Статус |
|--------|--------|
| Redis L2 cache | ✅ |
| HTTP/2 upstream client | ✅ |
| At-rest compression (zstd/brotli) | ✅ |
| ACL TimeWindow + group rules | ✅ |
| Hierarchy Prometheus metrics | ✅ |
| Hierarchy Phase 4 (discovery, digest, HTCP) | ❌ |
| NTLM auth | ❌ |
| Negative caching / cache refresh (B22) | ❌ |
| REST ACL API (`/api/acl/*`) | ❌ |

---

## M3 — Retro-search

- Расширить схему событий (`categories` в indexer — B11)
- Saved searches, search API, дашборды под HTTP-трафик (контейнер Dashboards в compose уже есть)

---

## M4 / M5

- Rule-based threat alerts, C&C beacon heuristics
- ML pipeline, anomaly scoring

---

## Блокеры B1–B25

Реестр: [docs/BLOCKERS.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/BLOCKERS.md)

Закрыты: B1–B7, B13 (docs), B14, B23, B24  
Открыты: B8–B12, B15–B22, B25

---

[← Home](Home)
