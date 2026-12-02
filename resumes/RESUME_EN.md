# KARASEV KONSTANTIN VLADIMIROVICH
**Staff Systems, High-Load Infrastructure & AI Platform Architect**  
`markankamaransheogarat@gmail.com` · Telegram: `@amadeus1827` · GitHub: `github.com/markankamaransheogarat-sys` · Remote (US / EU / Global)

---

## SUMMARY
Staff-level Systems & AI Infrastructure Engineer specializing in **Rust (`#![forbid(unsafe_code)]`), Go, TypeScript, and Python** high-throughput backends, LLM cost/security gateways, distributed brokers, and supply-chain security tooling. Proven track record shipping production-grade OSS systems with cross-platform CI/CD releases and **30+ pull requests** across Tier-1 repositories (`mozilla/neqo`, `TabularisDB/tabularis`, `hiero-ledger/hiero-sdk-js`, `ubiquitarianism/leonida`, `MoonshotAI/kimi-code`, `openai/codex-security`).

---

## CORE TECHNICAL SKILLS
- **Languages & Runtimes**: Rust (Tokio, Axum, DashMap, Tree-sitter), Go (`pgx`, `net/http`, zero-alloc concurrency), Python (FastAPI, SQLAlchemy 2.0, raw `asyncpg`), Elixir / OTP (BEAM internals, ETS, `mix release`), TypeScript / React.
- **Infrastructure, Cloud & Data**: AWS (VPC, EKS, RDS, S3, IAM, Terraform), Kubernetes / Helm, Rancher (Fleet, RKE2/k3s), Ansible, Nginx, Docker, Jenkins / Bamboo / GitHub Actions, Git & Mercurial (`hg`), PostgreSQL (`SKIP LOCKED`, PgBouncer), MySQL 8.0 (InnoDB, GTID), ClickHouse, Redis Pub/Sub, Prometheus.
- **AI, Auth & Security**: L1/L2 semantic caching (SHA-256 + SimHash-64 + Sparse Cosine), MCP firewalls, prompt-injection WAF, AD/LDAPS, SAML 2.0 (XXE/XSW defense), Kerberos SPNEGO, AST supply-chain analysis (SARIF 2.1.0).

---

## FLAGSHIP SYSTEMS & PRODUCTS

### **Aegis AI Gateway (`aegis-llm-gateway`)** · Rust, Tokio, Axum, DashMap · `v0.2.0`
*Commercial-grade AI Cost & Security Reverse Proxy (OpenAI / Anthropic / Ollama)* · `github.com/markankamaransheogarat-sys/aegis-llm-gateway`
- Engineered a `#![forbid(unsafe_code)]` drop-in LLM gateway combining an **L1 SHA-256 exact cache** and **L2 64-bit SimHash + Top-32 Sparse Cosine** semantic cache (`>= 0.95` threshold) with bounded LRU/TTL eviction and real-time SSE teeing/replay.
- Implemented an **outbound security firewall & billing control plane**: scrubs leaked credentials (`sk-`, `AKIA`, `ghp_`, JWT, PEM) before prompts leave the VPC, blocks prompt injections (`403`), enforces per-key RPM rate limits & daily USD budgets (`429`), serves live `/admin` + `/metrics`, and auto-provisions signed Pro/Enterprise licenses via Stripe, YooKassa, and CryptoBot webhooks.

### **MCP Guard (`mcp-guard`)** · Rust, Tokio, Axum, Globset · `v0.2.0`
*Local Security Firewall & Capability Sandbox for Model Context Protocol (MCP) Servers* · `github.com/markankamaransheogarat-sys/mcp-guard`
- Built a `stdio` + SSE/HTTP reverse proxy enforcing ancestor-canonicalized path-jails (anti-symlink escape), SSRF & DNS-rebinding protection, JSON-RPC batch request WAF, `tools/list` schema filtering, and streaming secret/injection sanitization (`19/19` tests, Linux/macOS releases).

### **Dep-Xray (`dep-xray`)** · Rust, Tree-sitter AST, Reqwest · `v0.2.0`
*Behavioral AST Supply-Chain Diff Analyzer (`Cargo.lock`, `package-lock.json`, `pnpm-lock.yaml`)* · `github.com/markankamaransheogarat-sys/dep-xray`
- Concurrently fetches updated registry tarballs and runs `tree-sitter` AST behavioral diffing (Rust/JS/TS) plus `Cargo.toml` manifest checks (`DX015`/`DX016` custom `build.rs` / `proc-macro`), emitting SARIF 2.1.0, PR Markdown, and `.dep-xray.toml` baseline suppressions.

### **LLM Cache Edge & Tensor Gateway (`llm-cache-edge`, `tensor-gateway-rs`)** · Rust, Tokio
- **`llm-cache-edge` `v0.1.0`**: Sub-millisecond L1 (**178 ns**) / L2 SimHash (**1.72 µs** @ 1k) semantic proxy at **4.64M tokens/s** with Criterion microbenchmarks.
- **`tensor-gateway-rs`**: Orca-style continuous batching, PagedAttention 16-token block allocator with CoW sharing, and Radix prefix caching (`9,400+ tok/s`, `P50 TTFT: 2.24ms`).

### **BEAM, Cloud Infra, Enterprise SSO & DBA (`beam-pulse`, `forge-platform-infra`, `gatekeeper-sso`, `db-warden`)**
- **`beam-pulse`** (Elixir / OTP): Fault-tolerant event router & lock-free ETS rate limiter (`DynamicSupervisor`, zero-copy `ProcBin` refc diagnostics, ERTS scheduler/reduction `/metrics`, `mix release` in Alpine/K8s, **89,497 events/s**).
- **`forge-platform-infra`** (Terraform AWS, Ansible, Helm/K8s, Rancher Fleet/RKE2, Nginx, Jenkins/Bamboo): End-to-end IaC deploying VPC/EKS/RDS/S3, hardened Linux/Nginx/k3s nodes, PostgreSQL/MySQL StatefulSets, and multi-stage CI/CD pipelines.
- **`gatekeeper-sso`, `db-warden` & `vcs-drift`**: Zero-Trust Nginx `auth_request` bridge (RFC 4511 AD/LDAPS, XSW-hardened SAML 2.0, Kerberos SPNEGO), PostgreSQL/MySQL lock-tree forensics & AES-256-GCM S3 restore drills, and `hg ↔ git` mirror auditor.

### **Go & Python High-Concurrency Backends (`go-outbox-dispatcher`, `go-sse-gateway`, `optiforge`)** · Go, Python, PostgreSQL
- **`go-outbox-dispatcher` & `go-sse-gateway`**: Transactional webhook outbox worker using `pgx` `FOR UPDATE SKIP LOCKED` + per-host circuit breakers; zero-alloc SSE reverse proxy with 64-shard token-bucket rate limiting and atomic upstream failover.
- **`optiforge` & `market-columnar-engine`**: Enterprise FastAPI/PostgreSQL 16/Redis Pub/Sub planning platform (78 automated tests) and raw `asyncpg` + ClickHouse ingestion pipeline (**1.56M ord/s**).
---

## UPSTREAM OPEN-SOURCE CONTRIBUTIONS
- **`mozilla/neqo`** (Firefox QUIC/HTTP3 in Rust) & **`hiero-ledger/hiero-sdk-js`** (Linux Foundation): Core transport & SDK fixes merged upstream.
- **`TabularisDB/tabularis`** (Tauri v2 / Rust / React SQL workspace, 5k★): **8+ merged features** + SSH per-connection user override (`#1660`, 13/13 CI checks green).
- **`ubiquitarianism/leonida`** (Xbox→PC RDNA2/D3D12→Vulkan recompilation runtime): **4 active PRs** (`#908`, `#909`, `#910`, `#995` build-time supply-chain opt-in) + headless Tesla T4 Vulkan GPU test suite telemetry (`198/249` passed).
- **`MoonshotAI/kimi-code`** (4 active PRs) & **`openai/codex-security`** (2 active PRs): Agentic CLI/SDK correctness, Windows SSH path resolution, and Anthropic tool-use lowering.
