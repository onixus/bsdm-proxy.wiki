<!-- Generated from the main repository. Edit the canonical docs file, not this Wiki page. -->

# Документация BSDM-Proxy

Каноническая документация проекта хранится в `README.md` и каталоге `docs/`.
[GitHub Wiki](https://github.com/onixus/bsdm-proxy/wiki) предоставляет
автоматически обновляемую навигацию по этим файлам.

Перед использованием опциональной функции проверьте
[матрицу зрелости](Project-Status).

## Начало работы

| Документ | Назначение |
|---|---|
| [**Production deployment (v1.0 GA)**](Getting-Started-Production-Deployment) | GA-скоуп, сайзинг, CA, секреты, мониторинг, бэкапы, обновление; Compose prod / Helm / systemd |
| [Deployment](Installation-Guide) | Docker Compose, native package и Kubernetes |
| [Пилот Hybrid (100 users)](Pilot-100-Users) | Selective MITM compose + acceptance checklist (#270) |
| [Pilot authentication](Pilot-Authentication) | Basic users file, smoke, OIDC out-of-scope note |
| [Pilot DNS sinkhole](Pilot-DNS-Sinkhole) | UDP first hop :5353, dig smoke, load-test DNS share |
| [Pilot alerts](Pilot-Alerts) | decision_source UX + alert-worker pilot rule pack |
| [Pilot ML](Pilot-ML) | Одна модель, write-back и smoke test |
| [Pilot agent](Pilot-Agent) | Phase C lab spike и приёмка |
| [Agent fleet](Pilot-Agent-Fleet) | MDM/GPO/Jamf packaging scaffolding |
| [BSDM Connect Client](Bsdm-Connect-Client) | Альтернативный клиент на Rust для AmneziaWG и BSDM |
| [Split Routing & Agent UI](Agent-UI-and-Split-Routing) | Разграничение маршрутов по доменам, PAC и мобильный UI |
| [Hybrid load-test profile](Load-Test-Selective-MITM) | 100-user SNI/MITM/DNS probe + results archive (#269) |
| [Control plane security](Control-Plane-Security) | Tokens, bind, network policy for pilot (#271) |
| [Backup & restore](Backup-and-Restore) | ClickHouse dumps + CA archive rollback drill |
| [Lite mode](Lite-Mode) | Proxy + SQLite без Kafka/ClickHouse |
| [Configuration](Configuration) | Основные переменные окружения |

## Архитектура

| Документ | Назначение |
|---|---|
| [Overview](Architecture-Overview) | Компоненты, request path и data flow |
| [Agent contract](Agent-Contract) | Спецификация взаимодействия локального агента v0.1 |
| [Capacity planning](Capacity-Planning) | Формулы, пилотный профиль и масштабирование |
| [Ресурсный профиль модулей](Module-Resource-Profile) | CPU, RAM и диск по каждому модулю: измерения и расчёты |
| [Performance](Performance-Tuning) | Benchmarks и production tuning |
| [Event pipeline](Architecture-Event-Pipeline) | Bounded async Kafka/HTTP delivery, overload и ordering |
| [Hierarchy](Hierarchical-Caching) | L1/L2, ICP, HTCP и peer selection |
| [Repository structure](Codebase-Structure) | Cargo workspace и инфраструктура |

## Функции proxy

| Документ | Зрелость |
|---|---|
| [Authentication](Authentication) | Basic — основной; LDAP/NTLM/Kerberos — beta; reverse-proxy OIDC — frozen |
| [ACL](ACL-Policy) | основной |
| [ACL в Admin Console](ACL-Admin-Console) | Policies: категории vs домены |
| [Categorization](Domain-Categorization) | основной/beta по источнику |
| [Control plane](Control-Plane-API) | REST — основной; gRPC — beta |
| [Certificate Pinning exceptions](Certificate-Pinning-Exceptions) | Управляемый bypass-реестр, reload и аудит |
| [Admin Console security](Admin-Console-Security) | Trust boundaries и mutation token gate |
| [PAC / WPAD server](Features-Pac-Server) | GA-скоуп v1.0 — отдельный listener, opt-in и hot reload bypass-файла |
| [Semantic cache](AI-Semantic-Cache) | beta |
| [DNS sinkhole, DoH, DoT](DNS-Sinkhole) | UDP/RPZ — основной; DoH/DoT — beta |
| [Threat intel collector](Threat-Intelligence-Collector) | beta — Shadow по умолчанию; opt-in enforcement по ADR 0008 |
| [WASM plugins](WASM-Plugins) | experimental (frozen) — Scope Freeze, не security boundary |
| [ICAP](ICAP-Inspection) | experimental (frozen) — Scope Freeze, не security boundary |
| [eBPF / XDP kernel filter](Features-Ebpf-Xdp) | beta (lab) — Day-1 пилота: OFF, не security boundary |

## Аналитика и detection

| Документ | Назначение |
|---|---|
| [ClickHouse retro-search](ClickHouse-RetroSearch) | Схема, ingest и Search API |
| [Threat alerting](Threat-Alerting) | alert-worker и SIEM webhook |
| [ML security](ML-Security) | Features, models и write-back |

## Эксплуатация и разработка

| Документ | Назначение |
|---|---|
| [Production readiness checklist](Ops-And-Dev-Production-Readiness-Checklist) | Go-live v1.0: требование → проверка → доказательство |
| [Runbook инцидентов](Ops-And-Dev-Runbook) | Proxy down, MITM breaker, компрометация CA, DNS, аналитика, откат релиза |
| [Upgrade guide 0.9.x → 1.0](Ops-And-Dev-Upgrade-Guide) | Изменения, требующие действий, и процедура миграции |
| [Kubernetes](Kubernetes-Deployment) | Helm и разделение data/analytics plane |
| [Control plane security](Control-Plane-Security) | Tokens, bind и network policy |
| [Backup & restore](Backup-and-Restore) | ClickHouse и MITM CA rollback drill |
| [Pilot go / no-go](Ops-And-Dev-Pilot-Go-No-Go-Template) | Шаблон решения по итогам 4-й недели пилота |
| [CA lifecycle](CA-Lifecycle) | Выпуск, ротация и отзыв CA |
| [Hybrid load test](Load-Test-Selective-MITM) | Selective MITM, DNS и auth workload |
| [Load-test results](Load-Test-Results) | Хранение и интерпретация отчётов |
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
- [ADR 0006: One supported operator console](ADR-0006-Single-Operator-Console)
- [ADR 0007: Safe selective MITM & circuit breaker](ADR-0007-MITM-Circuit-Breaker)
- [ADR 0008: Threat Intelligence Shadow Mode](ADR-0008-Threat-Intel-Shadow-Mode)
- [Roadmap](Roadmap)
- [Latest release notes (v1.0.0-rc.1)](Release-1.0.0-rc.1)
- [Release history](https://github.com/onixus/bsdm-proxy/tree/main/docs/releases)

Исторические release notes сохраняют версии и ограничения соответствующего
релиза. Их не следует использовать как актуальную deployment-инструкцию.

## По ролям

- **Production / DevOps:** Production deployment → Readiness checklist → Runbook → Upgrade guide.
- **Пилот / DevOps:** Pilot deployment → Configuration → Logging → Capacity.
- **Security / SOC:** Project status → ClickHouse → Alerting → ML.
- **Разработчик:** Architecture → Repository structure → Development.

## Правила

1. Код и `proxy/Cargo.toml` определяют текущую версию и доступные параметры.
2. `project-status.md` определяет зрелость функций.
3. Roadmap описывает планы, но не подтверждает production readiness.
4. Изменения в Wiki вносятся через канонические файлы этого каталога.
