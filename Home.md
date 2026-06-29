# BSDM-Proxy Wiki

Высокопроизводительный кеширующий HTTPS-прокси на **Hyper** + **quick_cache** с MITM TLS, ACL, аутентификацией и интеграцией Kafka → OpenSearch, Prometheus, Grafana.

> **Текущая версия:** [`0.2.3-test`](https://github.com/onixus/bsdm-proxy/releases/tag/v0.2.3-test) (тестовый pre-release)  
> **Лицензия:** MIT · **Rust (сборка):** 1.83+ (рекомендуется 1.85)

⚠️ MITM-прокси — только в корпоративной среде с согласия пользователей.

---

## Страницы wiki

| Страница | Описание |
|----------|----------|
| [Installation Guide](Installation-Guide) | Docker, native package, CA, проверка |
| [Configuration](Configuration) | Переменные окружения (L1/L2, M2) |
| [ТТХ / Specifications](Specifications) | Технические характеристики (порты, кеш, лимиты) |
| [Capacity Planning](Capacity-Planning) | **Планирование ёмкости (корп. сценарии)** |
| [Roadmap & Milestones](Roadmap) | M1 ✅ · M2 ~45% · M3–M5 |
| [Release 0.2.3-test](Release-0.2.3-test) | Changelog тестового релиза |

## Документация в репозитории

| Документ | Содержание |
|----------|------------|
| [README](https://github.com/onixus/bsdm-proxy#readme) | Обзор, архитектура, быстрый старт |
| [docs/README.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/README.md) | Оглавление всей документации |
| [docs/releases/v0.2.3-test.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/releases/v0.2.3-test.md) | Release notes |
| [docs/roadmap.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/roadmap.md) | Полный roadmap |
| [docs/authentication.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/authentication.md) | Basic / LDAP (NTLM — не реализован) |
| [docs/acl.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/acl.md) | ACL, TimeWindow, group rules |
| [docs/logging.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/logging.md) | `RUST_LOG`, профили |
| [docs/hierarchical-caching.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/hierarchical-caching.md) | ICP, parent/sibling peers |
| [packaging/README.md](https://github.com/onixus/bsdm-proxy/blob/main/packaging/README.md) | Release-пакет + systemd |

---

## Возможности (кратко)

| Область | Статус |
|---------|--------|
| Forward proxy + MITM TLS | ✅ |
| L1 in-memory cache (`quick_cache`) | ✅ |
| Redis L2 cache (`REDIS_L2_ENABLED`) | ✅ M2 |
| Иерархический кеш (ICP, peer fetch) | ✅ Phase 3 |
| HTTP/2 upstream (`UPSTREAM_HTTP2_ENABLED`) | ✅ M2 |
| At-rest compression (`CACHE_COMPRESSION`) | ✅ M2 |
| Auth Basic / LDAP | ✅ |
| ACL + категоризация URL | ✅ |
| Rate limiting per IP/user | ✅ |
| Kafka → cache-indexer → OpenSearch | ✅ |
| Prometheus + Grafana | ✅ |
| NTLM auth | ❌ M2 backlog |
| REST ACL API (`/api/acl/*`) | ❌ M2 backlog |
| Hierarchy Phase 4 (discovery, digest) | ❌ M2 backlog |

---

## Архитектура (упрощённо)

```
Клиент → Auth → ACL → L1 → [Redis L2] → [ICP → peer] → Upstream (HTTP/1.1 или HTTP/2)
                              ↓
                         Kafka → cache-indexer → OpenSearch
                              ↓
              proxy :9090/metrics → Prometheus :9091 → Grafana :3000
```

Порядок lookup: **L1 → L2 → hierarchy → origin**.

---

## Компоненты и порты

| Сервис | Порт | Описание |
|--------|------|----------|
| **proxy** | 1488 | HTTP forward proxy, MITM, кеш |
| **ICP** | 3130 (UDP) | Между cache peers (`HIERARCHY_ENABLED=true`) |
| **metrics** | 9090 | `/health`, `/ready`, `/metrics` |
| **cache-indexer** | — | Kafka → OpenSearch |
| **Kafka** | 9092 | Очередь событий кеша |
| **OpenSearch** | 9200 | Поиск и аналитика |
| **OpenSearch Dashboards** | 5601 | UI OpenSearch (в полном compose) |
| **Prometheus** | 9091 | Сбор метрик (host; в контейнере :9090) |
| **Grafana** | 3000 | Дашборды (`admin` / `admin`) |
| **Redis** | 6379 | L2 cache (`docker-compose.redis-l2.yml`) |

---

## Docker Compose стеки

| Файл | Назначение |
|------|------------|
| `docker-compose.yml` | Полный стек |
| `docker-compose.test.yml` | Smoke-тесты |
| `docker-compose.hierarchy.yml` | Multi-instance hierarchy E2E |
| `docker-compose.redis-l2.yml` | Демо Redis L2 (2 proxy + Redis) |

---

## Версии Docker-образов (инфраструктура)

| Сервис | Образ |
|--------|-------|
| Kafka | `confluentinc/cp-kafka:7.9.8` |
| Zookeeper | `confluentinc/cp-zookeeper:7.9.8` |
| OpenSearch | `opensearchproject/opensearch:3.7.0` |
| OpenSearch Dashboards | `opensearchproject/opensearch-dashboards:3.7.0` |
| Prometheus | `prom/prometheus:v3.12.0` |
| Grafana | `grafana/grafana:12.3.8` |

---

## Быстрая проверка

```bash
curl -x http://localhost:1488 https://httpbin.org/get
curl http://localhost:9090/health
curl http://localhost:9090/metrics | grep bsdm_proxy_cache
```

## Скачать релиз

Pre-release: [v0.2.3-test](https://github.com/onixus/bsdm-proxy/releases/tag/v0.2.3-test)  
Архив: `bsdm-proxy-0.2.3test-linux-x86_64.tar.gz`

---

*Обновлено: 2026-06-29 · v0.2.3-test*
