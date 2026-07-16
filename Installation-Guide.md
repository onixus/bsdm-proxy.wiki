# Руководство по установке BSDM-Proxy

**Версия:** `0.5.0` · [Release notes](Release-0.5.0)

---

## Системные требования

> Полная таблица по сценариям: [ТТХ / Specifications](Specifications#системные-требования) · [Capacity Planning](Capacity-Planning)

### Proxy only (release-пакет / systemd)

| | Минимум | Production |
|---|---------|------------|
| **CPU** | 1–2 ядра | 4+ ядра |
| **RAM** | 2 GB | 4–8 GB |
| **Диск** | 5 GB | 20+ GB SSD |
| **OS** | Linux (Ubuntu 20.04+), macOS 11+, WSL2 | — |

Экономия RAM (менее 1 GB): `CACHE_CAPACITY=5000`, `MAX_CACHE_BODY_SIZE=524288`

### Docker Compose full stack (`docker-compose.yml`)

| | Минимум | Рекомендуется |
|---|---------|---------------|
| **CPU** | 4 ядра | 4–8 ядер |
| **RAM** | **8 GB** | **16 GB** |
| **Диск** | **30 GB** SSD | 50+ GB SSD |

Стек включает Kafka, ClickHouse, Prometheus, Alertmanager, Grafana. Lite-вариант без analytics: `docker-compose.lite.yml`.

### Proxy + ClickHouse + Redis L2 на одном хосте

- **RAM:** 16+ GB  
- **Диск:** 100+ GB SSD (рост `bsdm.http_cache`)  
- **Сеть:** 1 Gbps+

---

## Способ 1: Release-пакет (рекомендуется для Linux)

### Скачать

[GitHub Releases → v0.5.0](https://github.com/onixus/bsdm-proxy/releases/tag/v0.5.0)

```bash
wget https://github.com/onixus/bsdm-proxy/releases/download/v0.5.0/bsdm-proxy-0.5.0-linux-x86_64.tar.gz
tar xzf bsdm-proxy-0.5.0-linux-x86_64.tar.gz
cd bsdm-proxy-0.5.0-linux-x86_64
cat VERSION   # 0.5.0
```

Архитектура **aarch64** (если опубликован CI): `bsdm-proxy-0.5.0-linux-aarch64.tar.gz`

### Установка

```bash
sudo ./install.sh --create-user --systemd
sudo cp /path/to/ca.key /path/to/ca.crt /certs/
sudo chown bsdm-proxy:bsdm-proxy /certs/ca.*
sudo chmod 600 /certs/ca.key
sudo systemctl start bsdm-proxy
# optional: bsdm-cache-indexer, bsdm-alert-worker
```

### Проверка

```bash
curl http://127.0.0.1:9090/health
curl http://127.0.0.1:9090/metrics | head
journalctl -u bsdm-proxy -f
```

### Сборка пакета из исходников

```bash
git clone https://github.com/onixus/bsdm-proxy.git
cd bsdm-proxy
sudo apt-get install -y libssl-dev pkg-config cmake librdkafka-dev libclang-dev
./scripts/build-package.sh
# → dist/bsdm-proxy-0.5.0-linux-<arch>.tar.gz
```

---

## Способ 2: Docker Compose

### 1. Клонирование

```bash
git clone https://github.com/onixus/bsdm-proxy.git
cd bsdm-proxy
```

### 2. Генерация CA для MITM

```bash
./scripts/gen-ca.sh
# или вручную:
mkdir -p certs && cd certs
openssl genrsa -out ca.key 4096
openssl req -new -x509 -days 3650 -key ca.key -out ca.crt \
  -subj "/C=RU/ST=Moscow/L=Moscow/O=BSDM/CN=BSDM Root CA"
cd ..
```

### 3. Запуск

```bash
# Полный стек (ClickHouse + Grafana + Alertmanager)
ALERT_WEBHOOK_URL=https://siem.example/hooks/bsdm docker compose up -d --build

# SIEM alert-worker
docker compose --profile alerts up -d --build alert-worker

# Lite (без Kafka/CH)
docker compose -f docker-compose.lite.yml up -d --build
```

**Дополнительные стеки:**

```bash
docker compose -f docker-compose.redis-l2.yml up -d --build
docker compose -f docker-compose.hierarchy.yml up -d --build
```

### 4. Установка CA на клиенте

```bash
# Linux
sudo cp certs/ca.crt /usr/local/share/ca-certificates/bsdm-ca.crt
sudo update-ca-certificates

# macOS
sudo security add-trusted-cert -d -r trustRoot \
  -k /Library/Keychains/System.keychain certs/ca.crt
```

### 5. Проверка

```bash
curl -x http://localhost:1488 https://httpbin.org/get
curl http://localhost:9090/health
curl http://localhost:9090/metrics | grep bsdm_proxy
curl http://localhost:8080/health            # cache-indexer
curl http://localhost:3000/api/health        # Grafana
curl http://localhost:9093/-/healthy         # Alertmanager
```

---

## Способ 3: Сборка из исходников (dev)

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env

sudo apt-get install -y libssl-dev pkg-config cmake librdkafka-dev libclang-dev

git clone https://github.com/onixus/bsdm-proxy.git
cd bsdm-proxy
cargo build --release \
  -p bsdm-proxy --bin proxy \
  -p cache-indexer --bin cache-indexer \
  -p alert-worker --bin alert-worker

# NTLM / Kerberos / LDAP groups (SSO)
cargo build --release -p bsdm-proxy --bin proxy --features auth-all
```

Бинарники: `target/release/proxy`, `target/release/cache-indexer`, `target/release/alert-worker`

Требуется **Rust 1.88+** (см. root `Dockerfile`).

---

## Основные переменные окружения

Полный список: [Configuration](Configuration) · [bsdm-proxy.env.example](https://github.com/onixus/bsdm-proxy/blob/main/packaging/config/bsdm-proxy.env.example) · [alerting.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/alerting.md)

| Переменная | Default | Описание |
|-----------|---------|----------|
| `HTTP_PORT` | `1488` | Порт proxy |
| `METRICS_PORT` | `9090` | Health / metrics |
| `MITM_ENABLED` | `true` | MITM для 443/8443 |
| `CACHE_CAPACITY` | `10000` | L1 entries |
| `CACHE_TTL_SECONDS` | `3600` | TTL кеша |
| `REDIS_L2_ENABLED` | `false` | Redis L2 |
| `UPSTREAM_HTTP2_ENABLED` | `false` | HTTP/2 ALPN upstream |
| `CACHE_COMPRESSION` | `off` | `zstd` / `brotli` / `off` |
| `HIERARCHY_ENABLED` | `false` | ICP + peer fetch |
| `AUTH_ENABLED` | `false` | Proxy auth |
| `ALERT_WEBHOOK_URL` | — | SIEM webhook (alert-worker / Alertmanager) |
| `PHISHTANK_API_KEY` | — | PhishTank `app_key` |
| `RUST_LOG` | `info,bsdm_proxy=info` | Логирование |

---

## Troubleshooting

| Проблема | Решение |
|---------|----------|
| Docker не стартует | `docker compose down -v && docker compose up -d` |
| ClickHouse unhealthy | `curl http://localhost:8123/ping` · логи `clickhouse` |
| Kafka timeout | `docker compose restart kafka` |
| Proxy unhealthy | `curl http://localhost:9090/health` · `journalctl -u bsdm-proxy` |
| MITM ошибки TLS | Проверьте CA в `/certs/` и доверие на клиенте |
| L2 не работает | `REDIS_L2_ENABLED=true`, Redis доступен по `REDIS_URL` |
| Alerts не уходят | Задайте `ALERT_WEBHOOK_URL`; проверьте `:9093` и profile `alerts` |

---

[← Home](Home) · [Configuration](Configuration) · [ТТХ](Specifications) · [Release 0.5.0](Release-0.5.0)
