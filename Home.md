# BSDM-Proxy Wiki & Knowledge Base

Welcome to the official **BSDM-Proxy** Wiki and Documentation Hub.

> **BSDM-Proxy** is a high-performance corporate HTTPS forward proxy built in Rust featuring MITM TLS interception, ClickHouse retro-search analytics, ML threat detection, and transformation into a **Gartner SSE / SASE Platform**.

Current Version: **0.6.0** (`v0.6`) · [GitHub Repository](https://github.com/onixus/bsdm-proxy) · [Releases](https://github.com/onixus/bsdm-proxy/releases)

---

## 🗺️ Wiki Navigation Map

* **🚀 [[Getting Started & Installation|Installation-Guide]]** — Zero-compilation installer, Docker Compose, Systemd native
* **⚡ [[Standalone Lite Mode|Lite-Mode]]** — Proxy + SQLite Search API (no Kafka / ClickHouse required)
* **🏗️ [[Architecture Overview|Architecture-Overview]]** — Core architecture, data flows, and security model
* **🛡️ [[ACL Policy Engine|ACL-Policy]]** — Access control rules, TimeWindow, IP & domain matching
* **🔑 [[User Authentication|Authentication]]** — Basic, LDAP, NTLM, Kerberos mechanisms
* **🎮 [[Control Plane API|Control-Plane-API]]** — REST & gRPC Control Plane APIs
* **🌐 [[Domain Categorization|Domain-Categorization]]** — UT1 blacklists & domain classification
* **🧩 [[WASM Plugins & SDK|WASM-Plugins]]** — Wasmtime runtime, SDK `bsdm-wasm-sdk`, hot-reload
* **🔒 [[Encrypted DNS Sinkhole|DNS-Sinkhole]]** — UDP, DoH (RFC 8484) & DoT (RFC 7858) DNS gateways
* **🔍 [[ICAP Content Inspection|ICAP-Inspection]]** — ICAP (RFC 3507) AV & URL filtering integration
* **🤖 [[AI & LLM Semantic Cache|AI-Semantic-Cache]]** — Content-addressable AI caching with Qdrant Vector DB
* **📊 [[ClickHouse Retro-Search|ClickHouse-RetroSearch]]** — ClickHouse DDL, event indexer & `/api/search` API
* **🚨 [[Threat Alerting & Webhooks|Threat-Alerting]]** — `alert-worker`, C&C beacons, Shannon entropy, SIEM
* **🧠 [[ML Security & Feature Store|ML-Security]]** — UEBA, Phishing, C&C ML, Flight Risk, Threat Score Write-Back
* **🛠️ [[Developer Guide|Development-Guide]]** — Contributor guide, build, unit & E2E tests
* **☸️ [[Kubernetes & Helm|Kubernetes-Deployment]]** — K8s deployment, Helm chart & ClickHouse Operator (CHI)
* **📏 [[Capacity Planning|Capacity-Planning]]** — Hardware sizing & resource allocation
* **⚡ [[Performance Tuning|Performance-Tuning]]** — RPS tuning, zero-copy I/O & memory buffers
* **📊 [[Benchmarks|Benchmarks]]** — HTTP Archive Top 1k workload benchmarks
* **📋 [[Logging & Observability|Logging-and-Metrics]]** — Structured JSON logging & Prometheus metrics
* **🗺️ [[Master Roadmap (v0.6+ & SSE/SASE)|Roadmap]]** — Completed milestones & Q3 2026 – Q2 2027 work plan

---

## 🧭 Role-Based Quickstart

* **🔧 DevOps & System Administrators:**
  1. [[Quickstart Installation|Installation-Guide]]
  2. [[Lite Mode Deployment|Lite-Mode]]
  3. [[Capacity Planning|Capacity-Planning]]
  4. [[Kubernetes & Helm|Kubernetes-Deployment]]

* **🛡️ Security Analysts & SOC:**
  1. [[ClickHouse Retro-Search & API|ClickHouse-RetroSearch]]
  2. [[Threat Alerting & Webhooks|Threat-Alerting]]
  3. [[ML Security Models|ML-Security]]
  4. [[ACL Policy Engine|ACL-Policy]]

* **💻 Developers & Contributors:**
  1. [[Developer Guide|Development-Guide]]
  2. [[Architecture Overview|Architecture-Overview]]
  3. [[WASM Plugins & SDK|WASM-Plugins]]
  4. [[Benchmarks|Benchmarks]]
