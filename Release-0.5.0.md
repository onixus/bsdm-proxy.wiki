# Release 0.5.0

**Тип:** stable (M4 Threat analytics)  
**Дата:** 2026-07-16  
**Полные notes:** [docs/releases/v0.5.0.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/releases/v0.5.0.md)

## Highlights

- **alert-worker** — ClickHouse rules → SIEM webhook
- **beacon_periodic** + **Shannon** high-entropy heuristics
- **Grafana Unified Alerting** + **Alertmanager**
- **Lite compose** + SQLite/memory indexer
- PhishTank API key, categorization metrics, strategic roadmap

## Скачать

[GitHub Releases → v0.5.0](https://github.com/onixus/bsdm-proxy/releases/tag/v0.5.0)

```bash
wget https://github.com/onixus/bsdm-proxy/releases/download/v0.5.0/bsdm-proxy-0.5.0-linux-x86_64.tar.gz
tar xzf bsdm-proxy-0.5.0-linux-x86_64.tar.gz
cd bsdm-proxy-0.5.0-linux-x86_64
cat VERSION   # 0.5.0
sudo ./install.sh --create-user --systemd
```

## Compose

```bash
ALERT_WEBHOOK_URL=https://siem.example/hooks/bsdm docker compose up -d --build
docker compose --profile alerts up -d --build alert-worker
```

Grafana Alerting: http://localhost:3000/alerting/list (folder **BSDM M4**)  
Alertmanager: http://localhost:9093

## Upgrade с 0.3.x

Breaking config: **нет**. Новые опциональные сервисы: `alertmanager`, `alert-worker`, Lite path.

---

[← Home](Home) · [Installation Guide](Installation-Guide) · [Roadmap](Roadmap)
