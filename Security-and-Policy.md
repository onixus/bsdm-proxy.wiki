<!-- Generated from the main repository. Edit the canonical docs file, not this Wiki page. -->

# Безопасность и политики

Механизмы enforcement и их эксплуатационные ограничения.

| Страница | Назначение |
|---|---|
| [Authentication](Authentication) | Basic/OIDC и beta enterprise backends. |
| [ACL](ACL-Policy) | Правила доступа, reload и persist. |
| [Categorization](Domain-Categorization) | UT1, локальные и online threat feeds. |
| [Certificate pinning](Certificate-Pinning-Exceptions) | Управляемые MITM bypass-исключения. |
| [TI collector](Threat-Intelligence-Collector) | Сбор IOC-фидов: плагины источников, расписание, метрики. |
| [Control plane API](Control-Plane-API) | REST/gRPC endpoints и auth model. |
| [Admin Console security](Admin-Console-Security) | Trust boundaries и mutation token gate. |
| [DNS sinkhole](DNS-Sinkhole) | RPZ filtering, UDP, DoH и DoT. |
| [Semantic cache](AI-Semantic-Cache) | Exact и vector near-hit cache. |
| [WASM plugins](WASM-Plugins) | Замороженный experimental extension path. |
| [ICAP inspection](ICAP-Inspection) | Замороженный REQMOD/RESPMOD adapter. |
| [Политики в Admin Console](ACL-Admin-Console) | Живой CRUD ACL на порту метрик. |
| [TI architecture](Threat-Intelligence-Architecture) | Архитектура модуля threat intelligence: ingestion и enforcement. |
| [TI integration](Threat-Intelligence-Integration) | Встраивание IOC-фидов в pipeline фильтрации. |
| [DNS RPZ platform (plan)](DNS-RPZ-Platform-Plan) | Проектный план платформы DNS-блокировок по IOC-фидам. |
| [RPZ deployment (plan)](RPZ-Deployment-Plan) | План развёртывания DNS RPZ-блокировок. |
| [TI collector agent (spec)](Threat-Intelligence-Collector-Agent) | Спецификация агента сбора и нормализации phishing IOC. |
| [TI agent backlog](Threat-Intelligence-Agent-Backlog) | Бэклог автоматизации TI-пайплайна; не статус готовности. |
| [TI roadmap](Threat-Intelligence-Roadmap) | Планы развития TI-контура; не подтверждение готовности. |
| [eBPF / XDP kernel packet filter (lab)](Features-Ebpf-Xdp) | Автоматически включённый документ; добавьте курируемое описание в PAGES. |
| [Built-in PAC / WPAD server](Features-Pac-Server) | Автоматически включённый документ; добавьте курируемое описание в PAGES. |

Перед эксплуатацией сверяйте зрелость функций с [Project status](Project-Status).
