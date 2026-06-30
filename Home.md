# BSDM-Proxy Wiki

Высокопроизводительный кеширующий HTTPS-прокси на **Hyper** + **quick_cache** с MITM TLS, ACL, аутентификацией и интеграцией Kafka → OpenSearch, Prometheus, Grafana.

> **Текущая версия:** [`0.3.0`](https://github.com/onixus/bsdm-proxy/releases/tag/v0.3.0) (M2 — Squid parity)  
> **Лицензия:** MIT · **Rust (сборка):** 1.83+ (рекомендуется 1.85)

⚠️ MITM-прокси — только в корпоративной среде с согласия пользователей.

---

## Страницы wiki

| Страница | Описание |
|----------|----------|
| [Installation Guide](Installation-Guide) | Docker, native package, CA, проверка |
| [Configuration](Configuration) | Переменные окружения (L1/L2, hierarchy, auth) |
| [ТТХ / Specifications](Specifications) | Технические характеристики (порты, кеш, лимиты) |
| [Capacity Planning](Capacity-Planning) | **Планирование ёмкости (корп. сценарии)** |
| [Roadmap & Milestones](Roadmap) | M1 ✅ · M2 ✅ · M3–M5 |
| [Release 0.3.0](Release-0.3.0) | Текущий stable release |
| [Release 0.2.3-test](Release-0.2.3-test) | Предыдущий test pre-release |

## Документация в репозитории

| Документ | Содержание |
|----------|------------|
| [README](https://github.com/onixus/bsdm-proxy#readme) | Обзор, архитектура, быстрый старт |
| [CHANGELOG.md](https://github.com/onixus/bsdm-proxy/blob/main/CHANGELOG.md) | История изменений |
| [docs/releases/v0.3.0.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/releases/v0.3.0.md) | Release notes 0.3.0 |
| [docs/roadmap.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/roadmap.md) | Полный roadmap |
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
| Kafka → cache-indexer → OpenSearch | ✅ |
| Prometheus + Grafana | ✅ |

---

## Архитектура (упрощённо)

```
Клиент → Auth → ACL → L1 → [Redis L2] → [digest filter → ICP/HTCP → peer] → Upstream
                              ↓
                         Kafka → cache-indexer → OpenSearch
                              ↓
              proxy :9090/metrics → Prometheus → Grafana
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
| **cache-indexer** | — | Kafka → OpenSearch |
| **Kafka** | 9092 | Очередь событий кеша |
| **OpenSearch** | 9200 | Поиск и аналитика |
| **Prometheus** | 9091 | Сбор метрик (host) |
| **Grafana** | 3000 | Дашборды |
| **Redis** | 6379 | L2 cache |

---

## Docker Compose стеки

| Файл | Назначение |
|------|------------|
| `docker-compose.yml` | Полный стек |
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

**Stable:** [v0.3.0](https://github.com/onixus/bsdm-proxy/releases/tag/v0.3.0)  
Архивы: `bsdm-proxy-0.3.0-linux-x86_64.tar.gz`, `linux-aarch64` (если опубликован CI)

---

*Обновлено: 2026-06-30 · v0.3.0*
