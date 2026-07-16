# Release 0.2.3-test

> **Superseded by [Release 0.5.0](Release-0.5.0)** — используйте v0.5.0 для новых развёртываний (ранее supersede: 0.3.0).

**Тип:** тестовый pre-release  
**Дата:** 2026-06-29  
**Скачать:** [v0.2.3-test](https://github.com/onixus/bsdm-proxy/releases/tag/v0.2.3-test)

> ⚠️ Для внутреннего тестирования. Не production без оценки рисков.

Полные release notes: [docs/releases/v0.2.3-test.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/releases/v0.2.3-test.md)

---

## Что нового

### M2

| Функция | Env |
|---------|-----|
| Redis L2 cache | `REDIS_L2_ENABLED` |
| HTTP/2 upstream | `UPSTREAM_HTTP2_ENABLED` |
| At-rest compression | `CACHE_COMPRESSION=zstd\|brotli` |

### Включено из M1

- Rate limiting (`RATE_LIMIT_*`)
- ACL TimeWindow + group Principal
- Hierarchy metrics (`bsdm_proxy_hierarchy_*`)
- `ProxyService` в lib

---

## Установка

```bash
wget https://github.com/onixus/bsdm-proxy/releases/download/v0.2.3-test/bsdm-proxy-0.2.3test-linux-x86_64.tar.gz
tar xzf bsdm-proxy-0.2.3test-linux-x86_64.tar.gz
cd bsdm-proxy-0.2.3test-linux-x86_64
sudo ./install.sh --create-user --systemd
```

---

## Миграция с 0.2.2b

1. `sudo systemctl stop bsdm-proxy`
2. Установить новый пакет
3. Новые env опциональны (defaults = off)
4. `sudo systemctl start bsdm-proxy`

---

## Известные ограничения

- NTLM не реализован
- REST ACL API не реализован
- Negative caching / refresh — нет
- Hierarchy Phase 4 — нет

---

[← Home](Home) · [Installation Guide](Installation-Guide)
