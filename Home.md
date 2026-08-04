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
| [Пилот Hybrid (100 users)](Pilot-100-Users) | Selective MITM compose + acceptance checklist (#270) |
| [Pilot authentication](https://github.com/onixus/bsdm-proxy/blob/main/docs/getting-started/pilot-auth.md) | Basic users file, smoke, OIDC out-of-scope note |
| [Pilot DNS sinkhole](https://github.com/onixus/bsdm-proxy/blob/main/docs/getting-started/pilot-dns.md) | UDP first hop :5353, dig smoke, load-test DNS share |
| [Pilot alerts](https://github.com/onixus/bsdm-proxy/blob/main/docs/getting-started/pilot-alerts.md) | decision_source UX + alert-worker pilot rule pack |
| [Hybrid load-test profile](Load-Test-Selective-MITM) | 100-user SNI/MITM/DNS probe + results archive (#269) |
| [Control plane security](https://github.com/onixus/bsdm-proxy/blob/main/docs/ops-and-dev/control-plane-security.md) | Tokens, bind, network policy for pilot (#271) |
| [Backup & restore](https://github.com/onixus/bsdm-proxy/blob/main/docs/ops-and-dev/backup-restore.md) | ClickHouse dumps + CA archive rollback drill |
| [Lite mode](Lite-Mode) | Proxy + SQLite без Kafka/ClickHouse |
| [Configuration](Configuration) | Основные переменные окружения |

## Архитектура

| Документ | Назначение |
|---|---|
| [Overview](Architecture-Overview) | Компоненты, request path и data flow |
| [Agent contract](Agent-Contract) | Спецификация взаимодействия локального агента v0.1 |
| [Capacity planning](Capacity-Planning) | Формулы, пилотный профиль и масштабирование |
| [Performance](Performance-Tuning) | Benchmarks и production tuning |
| [Hierarchy](Hierarchical-Caching) | L1/L2, ICP, HTCP и peer selection |
| [Repository structure](Codebase-Structure) | Cargo workspace и инфраструктура |

## Функции proxy

| Документ | Зрелость |
|---|---|
| [Authentication](Authentication) | Basic/OIDC — основной; LDAP/NTLM/Kerberos — beta |
| [ACL](ACL-Policy) | основной |
| [Categorization](Domain-Categorization) | основной/beta по источнику |
| [Control plane](Control-Plane-API) | REST — основной; gRPC — beta |
| [Certificate Pinning exceptions](https://github.com/onixus/bsdm-proxy/blob/main/docs/features/certificate-pinning.md) | Управляемый bypass-реестр, reload и аудит |
| [Semantic cache](AI-Semantic-Cache) | beta |
| [DNS sinkhole, DoH, DoT](DNS-Sinkhole) | основной |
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

- [ADR 0001: Tiered sharded L1](ADR-0001-Tiered-Sharded-L1-Cache)
- [ADR 0002: ClickHouse analytics](ADR-0002-ClickHouse-Analytics)
- [ADR 0003: ML feature store](ADR-0003-ML-Worker-Feature-Store)
- [ADR 0004: DNS sinkhole](ADR-0004-DNS-Sinkhole-Sidecar)
- [ADR 0005: Local policy agent](ADR-0005-Local-Policy-Agent-vs-Tunnel-First)
- [ADR 0006: One supported operator console](https://github.com/onixus/bsdm-proxy/blob/main/docs/adr/0006-single-operator-console.md)
- [Roadmap](Roadmap)
- [Release notes (v0.9.1)](https://github.com/onixus/bsdm-proxy/blob/main/docs/releases/v0.9.1.md)
- [Release notes (v0.9.0)](https://github.com/onixus/bsdm-proxy/blob/main/docs/releases/v0.9.0.md)
- [Release notes (v0.8.0)](Release-0.8.0)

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
