# BSDM-Proxy Wiki

Высокопроизводительный кеширующий HTTPS-прокси на **Hyper** + **quick_cache** с MITM TLS, ACL, аутентификацией и интеграцией Kafka → ClickHouse, Prometheus, Grafana.

> **Текущая версия:** [`0.5.0`](https://github.com/onixus/bsdm-proxy/releases/tag/v0.5.0) (M4 — Threat analytics)  
> **Лицензия:** MIT · **Rust (сборка):** 1.88+

⚠️ MITM-прокси — только в корпоративной среде с согласия пользователей.

---

## Страницы wiki

| Страница | Описание |
|----------|----------|
| [Installation Guide](Installation-Guide) | Docker, native package, CA, проверка |
| [Configuration](Configuration) | Переменные окружения (L1/L2, hierarchy, auth, alerts) |
| [ТТХ / Specifications](Specifications) | Технические характеристики (порты, кеш, лимиты) |
| [Capacity Planning](Capacity-Planning) | Планирование ёмкости (корп. сценарии) |
| [Roadmap & Milestones](Roadmap) | M1–M4 ✅ · M5 next |
| [Release 0.5.0](Release-0.5.0) | **Текущий stable release** |
| [Release 0.3.0](Release-0.3.0) | Исторический M2 release |
| [Release 0.2.3-test](Release-0.2.3-test) | Исторический test pre-release |

## Документация в репозитории

| Документ | Содержание |
|----------|------------|
| [README](https://github.com/onixus/bsdm-proxy#readme) | Обзор, архитектура, быстрый старт |
| [CHANGELOG.md](https://github.com/onixus/bsdm-proxy/blob/main/CHANGELOG.md) | История изменений |
| [docs/releases/v0.5.0.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/releases/v0.5.0.md) | Release notes 0.5.0 |
| [docs/roadmap.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/roadmap.md) | Полный roadmap |
| [docs/alerting.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/alerting.md) | alert-worker + Grafana/AM |
| [docs/lite.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/lite.md) | Lite compose (без Kafka/CH) |
| [docs/authentication.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/authentication.md) | Basic / LDAP / NTLM / Kerberos |
| [docs/acl.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/acl.md) | ACL, TimeWindow, REST API |
| [docs/hierarchical-caching.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/hierarchical-caching.md) | ICP, HTCP, discovery, digest |
| [docs/development.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/development.md) | Сборка, CI, GitHub Release workflow |

---

## Возможности (кратко)

| Область | Статус |
|---------|--------|
| Forward proxy + MITM TLS | ✅ |
| L1 in-memory cache (`quick_cache`) | ✅ |
| Redis L2 cache | ✅ |
| Иерархический кеш (ICP, HTCP, peer fetch) | ✅ Phase 3–4 |
| Peer discovery + cache digest | ✅ Phase 4 |
| HTTP/2 upstream | ✅ |
| At-rest compression (zstd/brotli) | ✅ |
| Auth Basic / LDAP / **NTLM** / **Kerberos** | ✅ (SSO — feature flags) |
| LDAP groups after SSO | ✅ (`auth-all` + `LDAP_*`) |
| ACL + категоризация URL | ✅ |
| REST ACL API (`/api/acl/*`) | ✅ |
| Negative cache + revalidation | ✅ |
| Rate limiting per IP/user | ✅ |
| Kafka → cache-indexer → **ClickHouse** | ✅ |
| Search API `/api/search` | ✅ |
| Threat alerts (alert-worker, Shannon, beacon) | ✅ M4 |
| Grafana Unified Alerting + Alertmanager | ✅ M4 |
| Lite compose (SQLite indexer) | ✅ |
| Prometheus + Grafana | ✅ |

---

## Архитектура (упрощённо)

```
Клиент → Auth → ACL → L1 → [Redis L2] → [digest filter → ICP/HTCP → peer] → Upstream
                              ↓
                         Kafka → cache-indexer → ClickHouse
                              ↓
              proxy :9090/metrics → Prometheus → Grafana / Alertmanager
                              ↓
                    alert-worker → SIEM webhook (opt)
```

Порядок lookup: **L1 → L2 → hierarchy → origin**.

---

## Компоненты и порты

| Сервис | Порт | Описание |
|--------|------|----------|
| **proxy** | 1488 | HTTP forward proxy, MITM, кеш |
| **ICP** | 3130 (UDP) | Между cache peers |
| **HTCP** | 4827 (UDP) | Опционально вместо ICP (`HIERARCHY_USE_HTCP`) |
| **metrics** | 9090 | `/health`, `/ready`, `/metrics`, `/api/acl/*` |
| **cache-indexer** | 8080 | Kafka → ClickHouse, Search API |
| **alert-worker** | 8090 | CH rules → webhook (profile `alerts`) |
| **Kafka** | 9092 | Очередь событий кеша |
| **ClickHouse** | 8123 / 9000 | Analytics store |
| **Prometheus** | 9091 | Сбор метрик (host) |
| **Alertmanager** | 9093 | Routing M4 alerts |
| **Grafana** | 3000 | Дашборды + Unified Alerting |
| **Redis** | 6379 | L2 cache |

---

## Docker Compose стеки

| Файл | Назначение |
|------|------------|
| `docker-compose.yml` | Полный стек (+ Alertmanager; profile `alerts` → alert-worker) |
| `docker-compose.lite.yml` | Standalone proxy (+ optional SQLite indexer) |
| `docker-compose.test.yml` | Smoke-тесты |
| `docker-compose.hierarchy.yml` | Multi-instance hierarchy E2E |
| `docker-compose.redis-l2.yml` | Демо Redis L2 |

---

## Быстрая проверка

```bash
curl -x http://localhost:1488 https://httpbin.org/get
curl http://localhost:9090/health
curl http://localhost:9090/metrics | grep bsdm_proxy_cache
```

## Скачать релиз

**Stable:** [v0.5.0](https://github.com/onixus/bsdm-proxy/releases/tag/v0.5.0)  
Архивы: `bsdm-proxy-0.5.0-linux-x86_64.tar.gz`, `linux-aarch64` (если опубликован CI)

---

*Обновлено: 2026-07-16 · v0.5.0*
