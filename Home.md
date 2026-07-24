<!-- Generated from the main repository. Edit the canonical docs file, not this Wiki page. -->

# Документация BSDM-Proxy

Каноническая документация проекта хранится в `README.md` и каталоге `docs/`.
GitHub Wiki является автоматически обновляемым зеркалом этих файлов.

Перед использованием опциональной функции проверьте
[матрицу зрелости](Project-Status).

## Начало работы

| Документ | Назначение |
|---|---|
| [Deployment](Installation-Guide) | Docker Compose, native package и Kubernetes |
| [Пилот на 100 пользователей](Pilot-100-Users) | 12 vCPU / 24 GiB / 200 GB, хранение до 5 суток |
| [Lite mode](Lite-Mode) | Proxy + SQLite без Kafka/ClickHouse |
| [Configuration](Configuration) | Основные переменные окружения |

## Архитектура

| Документ | Назначение |
|---|---|
| [Overview](Architecture-Overview) | Компоненты, request path и data flow |
| [Capacity planning](Capacity-Planning) | Формулы, пилотный профиль и масштабирование |
| [Performance](Performance-Tuning) | Benchmarks и production tuning |
| [Hierarchy](Hierarchical-Caching) | L1/L2, ICP, HTCP и peer selection |
| [Repository structure](Codebase-Structure) | Cargo workspace и инфраструктура |

## Функции proxy

| Документ | Зрелость |
|---|---|
| [Authentication](Authentication) | Basic — основной; LDAP/NTLM/Kerberos — beta |
| [ACL](ACL-Policy) | основной |
| [Categorization](Domain-Categorization) | основной/beta по источнику |
| [Control plane](Control-Plane-API) | REST — основной; gRPC — beta |
| [Semantic cache](AI-Semantic-Cache) | beta |
| [DNS sinkhole, DoH, DoT](DNS-Sinkhole) | beta |
| [WASM plugins](WASM-Plugins) | experimental |
| [ICAP](ICAP-Inspection) | experimental |

## Аналитика и detection

| Документ | Назначение |
|---|---|
| [ClickHouse retro-search](ClickHouse-RetroSearch) | Схема, ingest и Search API |
| [Threat alerting](Threat-Alerting) | alert-worker и SIEM webhook |
| [ML security](ML-Security) | Features, models и write-back |

## Эксплуатация и разработка

| Документ | Назначение |
|---|---|
| [Kubernetes](Kubernetes-Deployment) | Helm и разделение data/analytics plane |
| [Logging and metrics](Logging-and-Metrics) | Логи, Prometheus и диагностика |
| [Benchmarks](Benchmarks) | Методика и опубликованные результаты |
| [Development](Development-Guide) | Build, test и release workflow |
| [Licensing](Licensing) | Third-party licenses |
| [Documentation maintenance](Documentation-Maintenance) | Правила обновления и Wiki sync |

## Архитектурные решения и история

- [ADR 0001: Tiered sharded L1](https://github.com/onixus/bsdm-proxy/blob/main/docs/adr/0001-tiered-sharded-l1-cache.md)
- [ADR 0002: ClickHouse analytics](https://github.com/onixus/bsdm-proxy/blob/main/docs/adr/0002-clickhouse-analytics.md)
- [ADR 0003: ML feature store](https://github.com/onixus/bsdm-proxy/blob/main/docs/adr/0003-ml-worker-feature-store.md)
- [ADR 0004: DNS sinkhole](https://github.com/onixus/bsdm-proxy/blob/main/docs/adr/0004-dns-sinkhole-sidecar.md)
- [Roadmap](Roadmap)
- [Release notes](https://github.com/onixus/bsdm-proxy/tree/main/docs/releases)

Исторические release notes сохраняют версии и ограничения соответствующего
релиза. Их не следует использовать как актуальную deployment-инструкцию.

## По ролям

- **Пилот / DevOps:** Pilot deployment → Configuration → Logging → Capacity.
- **Security / SOC:** Project status → ClickHouse → Alerting → ML.
- **Разработчик:** Architecture → Repository structure → Development.

## Правила

1. Код и `proxy/Cargo.toml` определяют текущую версию и доступные параметры.
2. `project-status.md` определяет зрелость функций.
3. Roadmap описывает планы, но не подтверждает production readiness.
4. Изменения в Wiki вносятся через канонические файлы этого каталога.
