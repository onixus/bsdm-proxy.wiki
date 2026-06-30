# Руководство по установке BSDM-Proxy

**Версия:** `0.3.0` · [Release notes](Release-0.3.0)

---

## Системные требования

> Полная таблица по сценариям: [ТТХ / Specifications](Specifications#системные-требования)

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

OpenSearch в compose выделен **1 GB heap** (`OPENSEARCH_JAVA_OPTS=-Xms1g -Xmx1g`); 4 GB RAM на весь хост **недостаточно**.

### Proxy + OpenSearch + Redis L2 на одном хосте

- **RAM:** 16+ GB  
- **Диск:** 100+ GB SSD (рост индекса `http-cache`)  
- **Сеть:** 1 Gbps+

---

## Способ 1: Release-пакет (рекомендуется для Linux)

### Скачать

[GitHub Releases → v0.3.0](https://github.com/onixus/bsdm-proxy/releases/tag/v0.3.0)

```bash
wget https://github.com/onixus/bsdm-proxy/releases/download/v0.3.0/bsdm-proxy-0.3.0-linux-x86_64.tar.gz
tar xzf bsdm-proxy-0.3.0-linux-x86_64.tar.gz
cd bsdm-proxy-0.3.0-linux-x86_64
cat VERSION   # 0.3.0
```

Архитектура **aarch64** (если опубликован CI): `bsdm-proxy-0.3.0-linux-aarch64.tar.gz`

### Установка

```bash
sudo ./install.sh --create-user --systemd
sudo cp /path/to/ca.key /path/to/ca.crt /certs/
sudo chown bsdm-proxy:bsdm-proxy /certs/ca.*
sudo chmod 600 /certs/ca.key
sudo systemctl start bsdm-proxy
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
# zstd (для CACHE_COMPRESSION) — через crate zstd-sys, нужен cmake
./scripts/build-package.sh
# → dist/bsdm-proxy-0.3.0-linux-<arch>.tar.gz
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
mkdir -p certs && cd certs
openssl genrsa -out ca.key 4096
openssl req -new -x509 -days 3650 -key ca.key -out ca.crt \
  -subj "/C=RU/ST=Moscow/L=Moscow/O=BSDM/CN=BSDM Root CA"
cd ..
```

### 3. Запуск

```bash
docker compose up -d
docker compose ps
```

**Дополнительные стеки:**

```bash
# Redis L2 demo (2 proxy + Redis)
docker compose -f docker-compose.redis-l2.yml up -d --build

# Hierarchy E2E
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
curl http://localhost:5601/api/status   # OpenSearch Dashboards (полный стек)
```

---

## Способ 3: Сборка из исходников (dev)

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env

sudo apt-get install -y libssl-dev pkg-config cmake librdkafka-dev libclang-dev
# zstd (для CACHE_COMPRESSION) — через crate zstd-sys, нужен cmake

git clone https://github.com/onixus/bsdm-proxy.git
cd bsdm-proxy
cargo build --release -p bsdm-proxy --bin proxy -p cache-indexer --bin cache-indexer

# NTLM / Kerberos / LDAP groups (SSO)
cargo build --release -p bsdm-proxy --bin proxy --features auth-all
```

Бинарники: `target/release/proxy`, `target/release/cache-indexer`

Требуется **Rust 1.83+** (рекомендуется 1.85, см. root `Dockerfile`).

---

## Основные переменные окружения

Полный список: [Configuration](Configuration) · [bsdm-proxy.env.example](https://github.com/onixus/bsdm-proxy/blob/main/packaging/config/bsdm-proxy.env.example)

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
| `PEER_DISCOVERY_ENABLED` | `false` | Multicast discovery siblings |
| `HIERARCHY_USE_HTCP` | `false` | HTCP вместо ICP |
| `NEGATIVE_CACHE_ENABLED` | `false` | Кеш 403/404 |
| `AUTH_ENABLED` | `false` | Proxy auth (Basic/LDAP/NTLM/Kerberos) |
| `ACL_API_TOKEN` | — | Bearer для `/api/acl/*` |
| `RATE_LIMIT_ENABLED` | `false` | Rate limiting |
| `RUST_LOG` | `info,bsdm_proxy=info` | Логирование |

---

## Troubleshooting

| Проблема | Решение |
|---------|----------|
| Docker не стартует | `docker compose down -v && docker compose up -d` |
| OpenSearch OOM | `OPENSEARCH_JAVA_OPTS=-Xms1g -Xmx1g` |
| Kafka timeout | `docker compose restart kafka` |
| Proxy unhealthy | `curl http://localhost:9090/health` · `journalctl -u bsdm-proxy` |
| MITM ошибки TLS | Проверьте CA в `/certs/` и доверие на клиенте |
| L2 не работает | `REDIS_L2_ENABLED=true`, Redis доступен по `REDIS_URL` |
| `x-cache-status: L2-HIT` не появляется | Перезапуск proxy сбрасыает L1; проверьте Redis ключи |

---

## Примеры клиентов

### Python

```python
import requests

proxies = {"http": "http://localhost:1488", "https": "http://localhost:1488"}
requests.get("https://example.com", proxies=proxies, verify="certs/ca.crt")
```

### curl с Basic Auth

```bash
curl -x http://localhost:1488 -U user:pass https://example.com/
```

---

[← Home](Home) · [Configuration](Configuration) · [ТТХ](Specifications) · [Release 0.3.0](Release-0.3.0)
