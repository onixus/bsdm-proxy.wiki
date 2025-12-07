### Руководство по установке BSDM-Proxy v2.0

**BSDM-Proxy v2.0** — высокопроизводительный HTTPS-прокси на базе Hyper с quick_cache, интегрированный с Kafka и OpenSearch.

***

## Системные требования

### Минимальные
- **CPU**: 2 ядра
- **RAM**: 2GB
- **Диск**: 10GB свободного места
- **ОС**: Linux (Ubuntu 20.04+, Debian 11+, RHEL 8+), macOS, Windows (с WSL2)

### Рекомендуемые
- **CPU**: 4+ ядра
- **RAM**: 4GB+
- **Диск**: 20GB+ SSD
- **Сеть**: 1Gbps+

***

## Установка зависимостей

### Docker

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install -y docker.io docker-compose-v2
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
```

**RHEL/CentOS:**
```bash
sudo yum install -y docker docker-compose-plugin
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
```

**macOS:**
```bash
brew install docker docker-compose
```

### Rust (опционально)

Требуется только для локальной разработки:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
rustup toolchain install stable
rustup target add x86_64-unknown-linux-musl
```

***

## 🚀 Быстрый старт

### 1. Клонирование

```bash
git clone https://github.com/onixus/bsdm-proxy.git
cd bsdm-proxy
```

### 2. Генерация сертификатов

```bash
# Создаём директорию
mkdir -p certs && cd certs

# Генерируем Root CA (действителен 10 лет)
openssl genrsa -out ca.key 4096
openssl req -new -x509 -days 3650 -key ca.key -out ca.crt \
  -subj "/C=RU/ST=Moscow/L=Moscow/O=BSDM/CN=BSDM Root CA"

# Генерируем серверный сертификат (действителен 1 год)
openssl genrsa -out server.key 2048
openssl req -new -key server.key -out server.csr \
  -subj "/C=RU/ST=Moscow/L=Moscow/O=BSDM/CN=*.bsdm.local"
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key \
  -CAcreateserial -out server.crt -days 365 -sha256

cd ..
```

### 3. Запуск

```bash
# Запуск всех сервисов (Kafka, OpenSearch, Proxy, Indexer)
docker-compose up -d

# Проверка статуса
docker-compose ps

# Просмотр логов
docker-compose logs -f proxy
```

**Запущенные сервисы:**
- **Zookeeper** → `localhost:2181` (координация Kafka)
- **Kafka** → `localhost:9092` (очередь событий)
- **OpenSearch** → `localhost:9200` (поисковый движок)
- **BSDM-Proxy** → `localhost:1488` (HTTP/HTTPS прокси)
- **Cache-Indexer** → фоновый сервис (Kafka → OpenSearch)

### 4. Установка CA

Для работы MITM необходимо установить `certs/ca.crt` в доверенные корневые сертификаты:

#### Linux (Ubuntu/Debian)
```bash
sudo cp certs/ca.crt /usr/local/share/ca-certificates/bsdm-ca.crt
sudo update-ca-certificates
```

#### Linux (RHEL/CentOS)
```bash
sudo cp certs/ca.crt /etc/pki/ca-trust/source/anchors/
sudo update-ca-trust
```

#### macOS
```bash
sudo security add-trusted-cert -d -r trustRoot \
  -k /Library/Keychains/System.keychain certs/ca.crt
```

#### Windows
1. Открыть `certmgr.msc`
2. Перейти: **Доверенные корневые центры сертификации → Сертификаты**
3. Импортировать `certs/ca.crt`

#### Firefox (отдельное хранилище)
1. `Настройки → Приватность → Сертификаты → Просмотреть`
2. `Центры сертификации → Импортировать → ca.crt`
3. ✅ Отметить «Доверять при идентификации веб-сайтов»

### 5. Проверка

```bash
# Экспорт переменных окружения
export http_proxy=http://localhost:1488
export https_proxy=http://localhost:1488

# Тест через curl
curl -v https://httpbin.org/get

# Проверка кеширования (1-й запрос = MISS, 2-й = HIT)
time curl https://httpbin.org/delay/2  # ~2s
time curl https://httpbin.org/delay/2  # ~0.1s ⚡

# Проверка заголовка X-Cache-Status
curl -I https://httpbin.org/get | grep -i x-cache

# Статистика OpenSearch
curl "http://localhost:9200/http-cache/_count?pretty"

# Просмотр последних событий
curl "http://localhost:9200/http-cache/_search?pretty&size=5&sort=timestamp:desc"
```

**Ожидаемый результат:**
- ✅ Первый запрос: `X-Cache-Status: MISS`
- ✅ Второй запрос: `X-Cache-Status: HIT` (sub-миллисекундная задержка)
- ✅ События появляются в OpenSearch через 5-10 секунд

***

## Troubleshooting

### Прокси не запускается

```bash
# Проверка логов
docker-compose logs proxy

# Проверка портов
sudo netstat -tulpn | grep 1488

# Пересоздание контейнера
docker-compose down
docker-compose up -d proxy
```

### Ошибки сертификатов

```bash
# Проверка CA
openssl x509 -in certs/ca.crt -text -noout

# Удаление старых сертификатов
rm -rf certs/*.crt certs/*.key certs/*.csr certs/*.srl

# Регенерация (см. шаг 2)
```

### OpenSearch недоступен

```bash
# Проверка контейнера
docker-compose logs opensearch

# Увеличение лимитов виртуальной памяти (Linux)
sudo sysctl -w vm.max_map_count=262144
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf

# Перезапуск
docker-compose restart opensearch
```

### Kafka не принимает события

```bash
# Проверка топиков
docker-compose exec kafka kafka-topics.sh --list \
  --bootstrap-server localhost:9092

# Чтение сообщений
docker-compose exec kafka kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 \
  --topic cache-events --from-beginning --max-messages 10
```

***

## Примеры

### Python

```python
import requests

proxies = {
    'http': 'http://localhost:1488',
    'https': 'http://localhost:1488'
}

# Первый запрос (MISS)
response = requests.get('https://api.github.com/zen', proxies=proxies)
print(f"Status: {response.status_code}")
print(f"Cache: {response.headers.get('X-Cache-Status', 'N/A')}")

# Второй запрос (HIT, <1ms)
response = requests.get('https://api.github.com/zen', proxies=proxies)
print(f"Cache: {response.headers.get('X-Cache-Status', 'N/A')}")
```

### Node.js

```javascript
const axios = require('axios');

const config = {
  proxy: {
    protocol: 'http',
    host: 'localhost',
    port: 1488
  }
};

// Первый запрос
axios.get('https://httpbin.org/get', config)
  .then(res => {
    console.log('Cache:', res.headers['x-cache-status']);
  });

// Второй запрос (кешированный)
setTimeout(() => {
  axios.get('https://httpbin.org/get', config)
    .then(res => {
      console.log('Cache:', res.headers['x-cache-status']); // HIT
    });
}, 1000);
```

### curl с Basic Auth

```bash
# Прокси извлекает username для аналитики
curl -x http://localhost:1488 \
  -u user:pass \
  https://httpbin.org/basic-auth/user/pass

# Проверка user_id в OpenSearch
curl "http://localhost:9200/http-cache/_search?pretty" \
  -H 'Content-Type: application/json' -d'
{
  "query": { "term": { "username": "user" } }
}'
```

***

## Конфигурация

### Переменные окружения (proxy)

Настройте в `docker-compose.yml`:

```yaml
environment:
  - CACHE_CAPACITY=10000           # Размер L1 кеша (записей)
  - CACHE_TTL_SECONDS=3600         # TTL кеша (1 час)
  - MAX_CACHE_BODY_SIZE=10485760   # Макс. размер body (10MB)
  - KAFKA_BROKERS=kafka:9092       # Адреса Kafka
  - HTTP_PORT=1488                 # Порт прокси
  - RUST_LOG=info,bsdm_proxy=debug # Уровень логирования
```

### Производительность

**Высокая нагрузка (10k+ RPS):**
```yaml
proxy:
  environment:
    - CACHE_CAPACITY=100000
    - MAX_CACHE_BODY_SIZE=1048576  # 1MB - только малые ответы
  deploy:
    resources:
      limits:
        cpus: '4'
        memory: 4G
```

**Низкая память (<1GB RAM):**
```yaml
proxy:
  environment:
    - CACHE_CAPACITY=5000
    - CACHE_TTL_SECONDS=600
    - MAX_CACHE_BODY_SIZE=524288   # 512KB
```

***

## Дополнительные ссылки

- [[README.md](https://github.com/onixus/bsdm-proxy)](https://github.com/onixus/bsdm-proxy) — Основная документация
- [[Configuration Guide](https://github.com/onixus/bsdm-proxy/wiki/Configuration-Guide)](https://github.com/onixus/bsdm-proxy/wiki/Configuration-Guide) — Детальная настройка
- [[Performance Tuning](https://github.com/onixus/bsdm-proxy/wiki/Performance-Tuning)](https://github.com/onixus/bsdm-proxy/wiki/Performance-Tuning) — Оптимизация
- [[OpenSearch Queries](https://github.com/onixus/bsdm-proxy/wiki/OpenSearch-Queries)](https://github.com/onixus/bsdm-proxy/wiki/OpenSearch-Queries) — Примеры поисковых запросов

***

**Версия:** v2.0 (Hyper + quick_cache)  
**Обновлено:** Декабрь 2025