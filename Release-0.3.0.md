# Release 0.3.0

> **Superseded by [Release 0.5.0](Release-0.5.0)** — используйте v0.5.0 для новых развёртываний.

**Тип:** stable release (Milestone M2 — Squid parity)  
**Дата:** 2026-06-30  
**Скачать:** [v0.3.0](https://github.com/onixus/bsdm-proxy/releases/tag/v0.3.0)

Полные release notes: [docs/releases/v0.3.0.md](https://github.com/onixus/bsdm-proxy/blob/main/docs/releases/v0.3.0.md) · [CHANGELOG](https://github.com/onixus/bsdm-proxy/blob/main/CHANGELOG.md)

---

## Что нового (с 0.2.3-test)

### Иерархия — Phase 4

| Функция | Env |
|---------|-----|
| Peer discovery | `PEER_DISCOVERY_*` |
| Cache digest (Bloom) | `HIERARCHY_DIGEST_*` |
| HTCP (опционально) | `HIERARCHY_USE_HTCP`, `HTCP_*` |

### Аутентификация

| Функция | Сборка / env |
|---------|--------------|
| NTLM | `--features auth-ntlm`, `NTLM_AUTH_HELPER` |
| Kerberos / SPNEGO | `--features auth-kerberos`, `KRB5_KEYTAB` |
| LDAP groups после SSO | `--features auth-all`, `LDAP_*` + service bind |

### ACL и кеш

| Функция | Env |
|---------|-----|
| REST ACL API | `ACL_API_TOKEN`, `/api/acl/*` |
| Negative cache | `NEGATIVE_CACHE_*` |
| Cache revalidation | `Cache-Control`, ETag, `304` |

### Уже в 0.2.3-test

Redis L2, HTTP/2 upstream, compression, rate limiting, ACL TimeWindow/group, hierarchy Phase 3.

---

## Установка

```bash
wget https://github.com/onixus/bsdm-proxy/releases/download/v0.3.0/bsdm-proxy-0.3.0-linux-x86_64.tar.gz
tar xzf bsdm-proxy-0.3.0-linux-x86_64.tar.gz
cd bsdm-proxy-0.3.0-linux-x86_64
sudo ./install.sh --create-user --systemd
cat VERSION   # 0.3.0
```

Сборка с SSO:

```bash
cargo build --release -p bsdm-proxy --bin proxy --features auth-all
```

---

## Миграция с 0.2.3-test

1. `sudo systemctl stop bsdm-proxy`
2. Установить пакет `0.3.0`
3. Новые env опциональны (defaults безопасны)
4. Для NTLM/Kerberos — пересобрать с `--features auth-all`
5. `sudo systemctl start bsdm-proxy`

---

## Публикация релиза (maintainers)

```bash
git tag -a v0.3.0 -m "BSDM-Proxy v0.3.0"
git push origin v0.3.0
```

GitHub Actions **Release** workflow публикует tar.gz автоматически.

---

[← Home](Home) · [Installation Guide](Installation-Guide) · [Configuration](Configuration)
