# КАРАСЁВ КОНСТАНТИН ВЛАДИМИРОВИЧ (KARASEV KONSTANTIN VLADIMIROVICH)
**Staff / Principal Backend & High-Load Systems Architect (Rust / Go / Python / AI Infra)**  
`markankamaransheogarat@gmail.com` · Telegram: `@amadeus1827` · GitHub: `github.com/markankamaransheogarat-sys` · Удалённо / Релокация

---

## ПРОФИЛЬ
Системный и High-Load архитектор с фокусом на **высоконагруженные распределённые бэкенды, low-latency прокси и AI-инфраструктуру** на **Rust (`#![forbid(unsafe_code)]`), Go, Python (`FastAPI`/`asyncpg`) и TypeScript**. Проектирую отказоустойчивые системы с измеримой производительностью, сквозной наблюдаемостью (Prometheus) и строгими гарантиями безопасности. Автор **30+ pull requests** в крупные международные open-source проекты (`mozilla/neqo`, `TabularisDB/tabularis`, `ubiquitarianism/leonida`, `MoonshotAI/kimi-code`, `openai/codex-security`).

---

## КЛЮЧЕВОЙ СТЕК
- **Языки и рантаймы**: Rust (Tokio, Axum, DashMap, Tree-sitter), Go (`pgx`, `net/http`, zero-alloc), Python (FastAPI, SQLAlchemy 2.0, `asyncpg`), Elixir/OTP (BEAM, ETS, `DynamicSupervisor`, `mix release`), TypeScript / React.
- **Хранилища, брокеры и SSO**: PostgreSQL (`SKIP LOCKED`, `pg_stat_statements`, PgBouncer), MySQL 8.0 (InnoDB, GTID), ClickHouse (`ReplacingMergeTree`), Redis Pub/Sub, Active Directory / LDAPS, SAML 2.0, Kerberos SPNEGO.
- **Инфраструктура, Cloud и AppSec**: Linux, AWS (VPC, EKS, RDS, S3, IAM, Terraform), Kubernetes / Helm, Rancher (Fleet, RKE2/k3s), Ansible, Nginx, Docker, Jenkins / Bamboo / GitHub Actions, Git & Mercurial (`hg`), Prometheus, AST/SARIF 2.1.0.

---

## КЛЮЧЕВЫЕ СИСТЕМЫ И ПРОЕКТЫ

### **1. Высоконагруженные брокеры, БД и гео-аналитика**
- **`synapse-chat-core`** *(Rust, Tokio, CRDT)*: Распределённый чат-брокер и offline-first движок синхронизации состояний (Vector Clocks, LWW-Element-Set, PN-Counters) с бинарным протоколом **RFC 2026-SYN-01** — пропускная способность **145,294 msg/s** при задержке маршрутизации **6.88 µs**.
- **`market-columnar-engine`** *(Python, raw asyncpg, ClickHouse)*: Колоночный конвейер приёма и аналитики маркетплейс-заказов без ORM на параметризованном SQL + `ReplacingMergeTree`/`SummingMergeTree` — скорость загрузки **1,563,986 ord/s**.
- **`go-outbox-dispatcher`** *(Go, pgx, Prometheus)*: Транзакционный outbox-диспетчер вебхуков на `FOR UPDATE SKIP LOCKED` с per-host circuit breaker и экспоненциальным backoff.
- **`go-sse-gateway`** *(Go)*: Zero-alloc SSE/HTTP reverse proxy с 64-шардовым token-bucket rate limiter и атомарным failover апстримов.
- **`geo-dmp-engine`** & **`optiforge`** *(Python, FastAPI, asyncpg, PostgreSQL 16, Redis Pub/Sub)*: OOH/Indoor гео-аналитика (`Haversine` SQL) и enterprise EPM/APS-платформа планирования (SQL/REST/1С интеграции, Redis Pub/Sub, S3, Prometheus, 78 автотестов).
- **`beam-pulse`** *(Elixir, OTP, BEAM)*: Отказоустойчивый роутер событий и lock-free ETS rate limiter (`DynamicSupervisor`, zero-copy `ProcBin` refc-диагностика, ERTS schedulers/reductions `/metrics`, `mix release`, **89,497 events/s**).

### **2. Облачная инфраструктура, K8s / Rancher, SSO и DBA**
- **`forge-platform-infra`** *(AWS Terraform, Ansible, Helm/K8s, Rancher Fleet/RKE2, Nginx, Jenkins/Bamboo)*: Полный IaC-стек (VPC, EKS, RDS Postgres/MySQL, S3), Ansible-роли (hardening, Docker, Nginx edge SSE, k3s), Helm StatefulSets/HPA/NetworkPolicy, Jenkins Shared Library и Bamboo specs.
- **`gatekeeper-sso`** *(Python, FastAPI, LDAPS, SAML 2.0, Kerberos SPNEGO)*: Zero-Trust auth-мост для Nginx `auth_request` — RFC 4511 BER LDAP/AD-клиент (маппинг `memberOf` → RBAC), SAML 2.0 с защитой от XXE/XSW/replay и валидация Kerberos `Negotiate`.
- **`db-warden`** & **`vcs-drift`**: DBA-диагностика блокировок/бэкапов PostgreSQL и MySQL 8.0 (AES-256-GCM в S3 + verify-restore прогон) и аудитор зеркал/истории `Mercurial (hg) ↔ Git`.

### **2. AI-инфраструктура и снижение стоимости LLM API**
- **`aegis-llm-gateway` `v0.2.0`** *(Rust, Tokio, Axum)* · [Live-витрина и ROI-калькулятор](https://markankamaransheogarat-sys.github.io/aegis-llm-gateway/):
  - Промышленный шлюз перед OpenAI/Anthropic/GigaChat/Ollama: **L1 SHA-256** + **L2 64-bit SimHash & Sparse Cosine** кэш, экономия 40–70% токен-бюджета, потоковый SSE tee/replay.
  - Встроенный **WAF и control plane**: авто-редакция утечек секретов (`sk-`, `AKIA`, `ghp_`, JWT, PEM) до выхода из VPC, блокировка prompt-injection (`403`), per-key RPM rate limits + дневные USD-лимиты (`429`), live-панель `/admin`, Prometheus `/metrics` и автовыдача лицензий через Stripe / ЮKassa / CryptoBot.
- **`llm-cache-edge` `v0.1.0`** & **`tensor-gateway-rs`** *(Rust, Tokio)*: Sub-ms кэш (**178 ns** L1 / **1.72 µs** L2, **4.64M tok/s**) и inference-шлюз с continuous batching, PagedAttention и Radix prefix caching (**9,400+ tok/s**).

### **3. Информационная безопасность и FinTech / Quant**
- **`mcp-guard` `v0.2.0`** *(Rust)*: Firewall и capability-sandbox для MCP-серверов (`stdio`/SSE/HTTP): path-jail (защита от symlink escape), SSRF + DNS-rebinding фильтр, защита JSON-RPC batch-запросов, фильтрация `tools/list`, `/_mcp_guard/metrics`.
- **`dep-xray` `v0.2.0`** *(Rust, Tree-sitter AST)*: Поведенческий AST-анализатор обновлений зависимостей (`Cargo.lock`, `package-lock.json`, `pnpm-lock.yaml`) с правилами `Cargo.toml` (`DX015`/`DX016`), политикой `.dep-xray.toml` и выгрузкой SARIF 2.1.0.
- **`malcrypto-aladdin`** & **`bounty-sniper-rs` `v0.2.0`**: 24/7 граф причинно-следственных связей (Granger causality, Sharpe/Sortino, VaR, GitHub Actions Watchdog) и высокочастотный Rust-сканер баунти.

---

## OPEN-SOURCE ВКЛАД
- **`mozilla/neqo`** *(QUIC/HTTP3 на Rust)* и **`hiero-ledger/hiero-sdk-js`** *(Linux Foundation)*: принятые PR в транспортный слой и SDK.
- **`TabularisDB/tabularis`** *(Tauri v2 / Rust / React, 5k★)*: **8+ влитых фич** и доработок (включая SSH user override `#1660`, 13/13 зелёных проверок CI).
- **`ubiquitarianism/leonida`** *(RDNA2→SPIR-V, D3D12→Vulkan)*: **4 активных PR** (`#908`, `#909`, `#910`, `#995`) и GPU-телеметрия на Tesla T4 (`198/249` тестов).
- **`MoonshotAI/kimi-code`** (4 PR) и **`openai/codex-security`** (2 PR).
