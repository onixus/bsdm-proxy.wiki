# Руководство по установке BSDM-Proxy

## Системные требования

**Минимальные:**
- CPU: 2 ядра
- RAM: 4 GB
- Диск: 10 GB свободного места
- OS: Linux (Ubuntu 20.04+), macOS 11+, Windows 10/11 + WSL2

**Рекомендуемые для production:**
- CPU: 4+ ядра
- RAM: 8+ GB
- Диск: 50+ GB (SSD)
- Network: 1 Gbps+

## Установка зависимостей

### Docker

```bash
# Ubuntu/Debian
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER

# macOS
brew install --cask docker
```

### Rust (опционально)

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
```

## 🚀 Быстрый старт

### 1. Клонирование

```bash
git clone https://github.com/onixus/bsdm-proxy.git
cd bsdm-proxy
```

### 2. Генерация сертификатов

```bash
mkdir -p certs && cd certs
openssl genrsa -out ca.key 4096
openssl req -new -x509 -days 3650 -key ca.key -out ca.crt -subj "/C=RU/O=BSDM/CN=BSDM CA"
cd ..
```

### 3. Запуск

```bash
docker-compose up -d
docker-compose ps
```

### 4. Установка CA

```bash
# Linux
sudo cp certs/ca.crt /usr/local/share/ca-certificates/bsdm-ca.crt
sudo update-ca-certificates

# macOS  
sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain certs/ca.crt
```

### 5. Проверка

```bash
curl -x https://localhost:1488 https://httpbin.org/get
curl http://localhost:9200/http-cache/_count?pretty
```

## Troubleshooting

| Проблема | Решение |
|---------|----------|
| Docker не запускается | `docker-compose down -v && docker-compose up -d` |
| OpenSearch OOM | Увеличьте `OPENSEARCH_JAVA_OPTS=-Xms1g -Xmx1g` |
| Kafka timeout | `docker-compose restart kafka` |
| Сертификаты | `rm -rf certs/* && # повторите шаг 2` |

## Примеры

### Python
```python
import requests
proxies = {'https': 'https://localhost:1488'}
requests.get('https://example.com', proxies=proxies, verify='certs/ca.crt')
```

### Node.js
```javascript
const agent = new https.Agent({host: 'localhost', port: 1488, ca: fs.readFileSync('certs/ca.crt')});
```

---

[← Home](Home) | [Полный README](https://github.com/onixus/bsdm-proxy#readme)
