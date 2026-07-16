# Roadmap & Milestones

Полный документ: [docs/roadmap.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/roadmap.md)

**Цель проекта:** альтернатива Squid с ретропоиском и ML для аномалий, фишинга и C&C.

**Текущая версия:** [v0.5.0](Release-0.5.0) · M1–M4 ✅ · M5 next

---

## Обзор

| Milestone | Версия | Фокус | Статус |
|-----------|--------|-------|--------|
| **M1** Foundation | v0.2.x | Ядро прокси, ACL, observability, иерархия | ✅ Done |
| **M2** Squid parity | v0.3.x | L2, HTTP/2, ACL API, NTLM/Kerberos, hierarchy Phase 4 | ✅ Done |
| **M2.5** Data plane | v0.3.1–0.3.2 | Tiered L1, streaming MISS, P1 hot path | ✅ Done |
| **M3** Retro-search | v0.3.1+ | ClickHouse, Search API, Grafana, k8s CHI | ✅ Done |
| **M4** Threat analytics | **v0.5.0** | alert-worker, Shannon, beacon, Grafana/AM | ✅ Done |
| **M5** ML security | v1.0.x | ML anomaly, phishing, C&C detection | ~0% |

Стратегический трек (параллельно): [Lite → DX → Wasm → AI](https://github.com/onixus/bsdm-proxy/blob/main/docs/strategic-roadmap.md).

---

## M4 — Threat analytics ✅ (v0.5.0)

- Schema / threat_sources + categorization Prometheus metrics
- `alert-worker` → SIEM webhook (B19)
- `beacon_periodic` C&C heuristic (B18)
- Shannon / high-entropy domain heuristics
- Grafana Unified Alerting + Prometheus Alertmanager
- PhishTank API key wiring
- Threat / beacon / long-domain Grafana panels

Docs: [alerting.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/alerting.md)

---

## M5 — ML security

- Feature store, anomaly / phishing / C&C ML, optional inline score

---

## Блокеры

Реестр: [docs/BLOCKERS.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/BLOCKERS.md)

M4 closed: B16, B18, B19, B20 ✅ · B15 (ML worker) → M5

---

[← Home](Home)
