<div align="center">

# Konstantin
### Staff Systems, High-Load Infrastructure & AI Platform Architect
**Specializing in high-throughput distributed systems, low-latency Rust/Python platforms, LLM inference architectures, and zero-overhead networking.**

[![Email](https://img.shields.io/badge/Email-markankamaransheogarat%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:markankamaransheogarat@gmail.com)
[![Telegram](https://img.shields.io/badge/Telegram-@amadeus1827-26A5E4?logo=telegram&logoColor=white)](https://t.me/amadeus1827)
[![Contributor](https://img.shields.io/badge/Contributor-Mozilla%20%7C%20Linux%20Foundation-black?logo=linux&logoColor=white)](#-selected-upstream-contributions)
[![Merged PRs](https://img.shields.io/badge/Merged%20PRs-30+-2ea44f?logo=git&logoColor=white)](#-selected-upstream-contributions)
[![Live Platform](https://img.shields.io/badge/Live%20Terminal-subtext24.com-E02424?logo=statuspage&logoColor=white)](https://subtext24.com)
[![Live Demos](https://img.shields.io/badge/Live%20Demos-WASM%20Canvas-4fd1c5?logo=webassembly&logoColor=white)](#-live-interactive-playgrounds-webassembly)
<br>
[![LLM Inference](https://img.shields.io/badge/LLM%20Inference-9.4k%20tok%2Fs%20%7C%20Orca%20Batcher-blueviolet?logo=rust&logoColor=white)](#-high-performance-ai-platform--inference-infrastructure)
[![Broker Routing](https://img.shields.io/badge/Broker%20Routing-145k%20msg%2Fs%20%7C%206.8%C2%B5s-orange?logo=apachekafka&logoColor=white)](#-high-load-distributed-brokers--offline-first-state-engines)
[![Columnar Engine](https://img.shields.io/badge/Columnar%20Ingestion-1.5M%20ord%2Fs-008080?logo=clickhouse&logoColor=white)](#-high-load-distributed-brokers--offline-first-state-engines)
[![Safety Standard](https://img.shields.io/badge/Zero--Unsafe-100%25-brightgreen)](#-algorithmic-reincarnations--physics-webassembly)

</div>

---

## ⚡ Proof, not promises

**30+ merged pull requests into Tier-1 open-source repositories**, reviewed and merged by upstream maintainers:

| Ecosystem / Organization | Domain & Track Record |
| :--- | :--- |
| **[Mozilla neqo](https://github.com/mozilla/neqo)** · 2.2k★ | Firefox's QUIC / HTTP/3 transport stack in Rust |
| **[OpenRig](https://github.com/mvschwarz/openrig)** · 8k★ | Multi-agent autonomous orchestrator CLI |
| **[Tabularis](https://github.com/TabularisDB/tabularis)** · 5k★ | Desktop SQL workspace (Tauri v2, Rust, React): **8+ merged features & scheduler** |
| **[Hiero JS SDK](https://github.com/hiero-ledger/hiero-sdk-js)** · LF Decentralized Trust | Linux Foundation Decentralized Trust SDK: test harnesses & API fixes |
| **[OpsiMate](https://github.com/OpsiMate/OpsiMate)** · 300★ | NOC/DevOps alert & incident manager: **2 merged PRs** (AI settings validation & retention saves) |
| **[SlopTotal](https://github.com/pablocaeg/sloptotal)** | Open-source AI text detector (23 engines): UTF-8 benchmark IO integrity fix |
| **[OpenSandbox](https://github.com/opensandbox-group/OpenSandbox)** | High-density secure agent sandboxing: WebSocket lifecycle takeover fixes |
| **[Leonida](https://github.com/ubiquitarianism/leonida)** | Native PC recompilation runtime (RDNA2→SPIR-V, D3D12→Vulkan): **4 active PRs** + Colab Tesla T4 Vulkan GPU telemetry |
| **[Kimi Code](https://github.com/MoonshotAI/kimi-code)** | Agentic CLI & desktop workspace: **4 active PRs** (Anthropic tool_use lowering, Windows SSH path, symlink HostFolderBrowser) |
| **[OpenAI Codex Security](https://github.com/openai/codex-security)** | OpenAI security CLI & TypeScript SDK: **2 active PRs** |

---

## 🚀 Flagship Systems & Distributed Platforms

### 1. High-Performance AI Platform & Inference Infrastructure
- **[`aegis-llm-gateway`](https://github.com/markankamaransheogarat-sys/aegis-llm-gateway)** `[Rust · Tokio · Axum · #![forbid(unsafe_code)] · v0.2.0]` · [Live Product & ROI Calculator](https://markankamaransheogarat-sys.github.io/aegis-llm-gateway/)  
  Commercial-grade AI Cost & Security Gateway sitting in front of OpenAI, Anthropic, GigaChat, YandexGPT, and Ollama (`docker compose up -d`).
  - **L1/L2 Semantic Cache**: 64-shard `DashMap` SHA-256 exact match + zero-embedding 64-bit SimHash & Top-32 Sparse Cosine (`>= 0.95`), bounded LRU/TTL eviction, and real-time SSE stream teeing/replay.
  - **Outbound Security WAF, RPM & Billing**: Scrubs leaked secrets (`sk-...`, `AKIA...`, `ghp_...`, JWT, PEM) before leaving VPC, blocks prompt-injection / Unicode tag steganography (`403`), enforces per-key RPM rate limits & daily USD caps (`429`), serves a live `/admin` UI + Prometheus `/metrics`, and auto-issues signed offline license keys via Stripe, YooKassa, and CryptoBot webhooks.
- **[`mcp-guard`](https://github.com/markankamaransheogarat-sys/mcp-guard)** `v0.2.0` `[Rust · stdio/SSE/HTTP · #![forbid(unsafe_code)] · JSON-RPC 2.0]`  
  Local security firewall & capability sandbox proxy for Model Context Protocol (MCP) servers (Claude Code, Cursor, Windsurf, Claude Desktop).
  - **Deterministic Policy Engine**: Path-jail with ancestor canonicalization & symlink-escape prevention, default bans on `~/.ssh`/`~/.aws`/`.env`, SSRF protection blocking private/metadata IPs, and SHA-256 `(tool, args)` loop breaker.
  - **Output Sanitizer**: Streaming redaction of secrets (AWS, GitHub, OpenAI, Anthropic, JWT, PEM, high-entropy tokens) and prompt-injection defense (instruction overrides & invisible Unicode tags).
  - **Zero-Unsafe & Auditable**: Crate-wide `#![forbid(unsafe_code)]`, zero `stdout` pollution in `stdio` proxy mode, and structured JSONL audit logging.
- **[`llm-cache-edge`](https://github.com/markankamaransheogarat-sys/llm-cache-edge)** `v0.1.0` `[Rust · Tokio · 178ns L1 · 1.7µs L2 · SSE Tap]`  
  Sub-millisecond local semantic vector cache and reverse proxy for OpenAI, Ollama, Anthropic & vLLM.
  - **Two-Tier Cache Hierarchy**: L1 exact SHA-256 match in **178 ns** and L2 64-bit SimHash semantic scan in **1.72 µs** (1k) / **17.0 µs** (10k), operating at **4.64M tokens/s**.
  - **Dynamic SSE Streaming Tap**: Live real-time stream passthrough while concurrently assembling completion buffers, with token-by-token cached stream replay.
  - **Zero-Unsafe & Hardened**: 100% `#![forbid(unsafe_code)]`, SSRF defense against cloud metadata, 10MB body bounds, and 26 passing verification tests.
- **[`tensor-gateway-rs`](https://github.com/markankamaransheogarat-sys/tensor-gateway-rs)** `[Rust · Tokio · 9,400+ tok/s · PagedAttention]`  
  High-throughput distributed LLM streaming inference gateway & continuous dynamic batcher.
  - **Orca-Style Iteration Batching**: Dynamic token-level scheduling merging prefill and decode phases in microsecond steps.
  - **PagedAttention Virtual Memory**: 16-token physical block allocator, Copy-on-Write (CoW) page sharing, and GPU↔Host RAM swapping.
  - **Radix Prefix Caching**: Instant zero-compute reuse of shared prompt blocks via Trie hash matching.
  - **Production Guardrails**: Token Bucket rate limiter, Memory Circuit Breaker (95% high watermark), sub-millisecond SSE streaming (`P50 TTFT: 2.24ms`, `P50 ITL: 1.00ms`).
- **[`token-sentinel`](https://github.com/markankamaransheogarat-sys/token-sentinel)** `[Rust · Zero-Dep · Proxy · 30-50% Savings]`  
  Local context budget guardian & hallucination firewall for AI coding agents (Cursor, Claude Code, Cline, Aider).
  - **Context Deduplication**: Rolling multi-turn hash cache pruning repeated file snapshots, cutting token drain by 30–50%.
  - **Phantom Package Scanner**: AST-level detector flagging hallucinated Python, Rust, and npm imports before disk writes.
  - **Budget Sentinel**: Hard session spend limits and live terminal burn HUD tracking exact USD spent vs saved.
- **[`cortex-agent-rag`](https://github.com/markankamaransheogarat-sys/cortex-agent-rag)** `[Python 3.10+ · Zero-Dep · 0.01ms Cache]`  
  Production Multi-Agent Hybrid RAG engine with sub-millisecond semantic caching and self-correcting guardrails.
  - **Hybrid Sparse/Dense Search**: Exact BM25Okapi inverted index fused with normalized cosine vector search via Reciprocal Rank Fusion (RRF $k=60$).
  - **Two-Stage Reranking**: Cross-Encoder relevance scoring with length and exact-term coverage penalties.
  - **Vectorized Semantic Cache**: Sub-millisecond (`0.01 ms`) hit response with cosine threshold gating (`> 0.92`).
  - **Self-Correcting Multi-Agent Loop**: `HallucinationCriticAgent` verifying numeric claims, dates, and grounding before response emission.
- **[`open-elevenlabs-voice-studio`](https://github.com/markankamaransheogarat-sys/open-elevenlabs-voice-studio)** `[Python · CosyVoice 2 · Qwen2.5 · F5-TTS · Whisper ASR]`  
  Open-source Colab & Gradio studio for zero-shot voice cloning and TTS with Whisper ASR reference transcription, auto-denoising, and Google Drive voice persistence.

### 2. High-Load Distributed Brokers & Offline-First State Engines
- **[`go-outbox-dispatcher`](https://github.com/markankamaransheogarat-sys/go-outbox-dispatcher)** `v0.1.0` `[Go · pgx SKIP LOCKED · Circuit Breaker · Prometheus · Distroless]`  
  High-concurrency transactional webhook outbox dispatcher with PostgreSQL `FOR UPDATE SKIP LOCKED`, per-host circuit breakers, exponential backoff, Prometheus metrics, and multi-arch Linux/macOS binaries.
- **[`go-sse-gateway`](https://github.com/markankamaransheogarat-sys/go-sse-gateway)** `v0.1.0` `[Go · Zero-Alloc · 64-Shard Rate Limiter · Distroless]`  
  Zero-alloc Go SSE/HTTP reverse proxy with 64-shard token-bucket rate limiting, atomic circuit breaker, upstream failover, and multi-arch Linux/macOS binaries.
- **Rails 7.2 High-Load & FinTech/AI Suite** `v0.1.0` `[Ruby 3.3 · Grape API · Dry-rb · PostgreSQL 16 · RSpec · Brakeman]`:
  - **[`paygate-rails-acquiring`](https://github.com/markankamaransheogarat-sys/paygate-rails-acquiring)** `v0.1.0` — Multi-PSP cascade acquiring, double-entry ledger, and `SKIP LOCKED` webhook outbox.
  - **[`sentinel-llm-rails`](https://github.com/markankamaransheogarat-sys/sentinel-llm-rails)** `v0.1.0` — LLM prompt-injection & SSRF firewall with atomic PostgreSQL token quota reservation.
  - **[`sqlpulse-rails-analytics`](https://github.com/markankamaransheogarat-sys/sqlpulse-rails-analytics)** `v0.1.0` — Partitioned PostgreSQL event analytics (`UNNEST` upsert, window anomaly & cohort queries).
  - **[`dispatch-geo-rails`](https://github.com/markankamaransheogarat-sys/dispatch-geo-rails)** `v0.1.0` — Geospatial freight corridor matching (raw Haversine SQL, Redis + Sidekiq, deadlock-safe locking).
- **[`geo-dmp-engine`](https://github.com/markankamaransheogarat-sys/geo-dmp-engine)** `[Python · FastAPI · Raw asyncpg · PostgreSQL]`  
  OOH/Indoor geo-audience DMP measurement engine using raw `asyncpg` and PostgreSQL Haversine SQL for sub-second OTS/Reach/Frequency analytics.
- **[`beam-pulse`](https://github.com/markankamaransheogarat-sys/beam-pulse)** `[Elixir · OTP · BEAM Internals · mix release · Kubernetes]`  
  Fault-tolerant distributed event router, lock-free ETS rate limiter, and live ERTS/BEAM telemetry plane (`DynamicSupervisor` + `Registry`, `ProcBin` zero-copy refc diagnostics, scheduler run-queue/reductions `/metrics`, **89,497 events/s** on 2 schedulers).
- **[`optiforge`](https://github.com/markankamaransheogarat-sys/optiforge)** `[Python · FastAPI · PostgreSQL 16 · Redis Pub/Sub · Rust PyO3 · HiGHS MILP]`  
  Enterprise EPM/IBP & APS planning platform with SQL/REST/1C OData connectors, Redis Pub/Sub event bus, Prometheus `/metrics`, S3/MinIO object store, and 78 automated tests.
- **[`synapse-chat-core`](https://github.com/markankamaransheogarat-sys/synapse-chat-core)** `[Rust · Tokio · Kotlin Coroutines · RFC 2026-SYN-01]`  
  High-concurrency distributed chat broker & offline-first CRDT state synchronization engine (Wildberries & Windi architecture).
  - **Broker Throughput**: Benchmarked at **145,294 msg/sec** with **6.88 µs** routing latency on pure Tokio channels.
  - **Binary Wire Protocol RFC 2026-SYN-01**: Compact 17-byte header with magic `0x53594E31`, CRC-32 integrity, variable payload compression.
  - **Offline-First Multiplatform CRDT**: Vector Clock causal ordering, LWW-Element-Set (Last-Write-Wins), and PN-Counters (State-based conflict-free convergence).
- **[`market-columnar-engine`](https://github.com/markankamaransheogarat-sys/market-columnar-engine)** `[Python 3.10+ · Raw SQL · ClickHouse · 1.56M ord/s]`  
  High-throughput marketplace columnar ingestion pipeline & real-time analytics engine (Тензор Saby & Nepsell architecture).
  - **Zero-ORM Raw SQL Engine**: Zero reflection overhead utilizing parameterized batch queries via `asyncpg`.
  - **ClickHouse Analytics**: `ReplacingMergeTree` for idempotent deduplication, `SummingMergeTree` for real-time aggregations, and streaming `Materialized Views`.
  - **Ingestion Velocity**: **1,563,986 orders/sec** batch ingestion with sub-second analytical window rollups.

### 3. Quantitative Finance & High-Frequency Radars
- **[`malcrypto-aladdin`](https://github.com/markankamaransheogarat-sys/malcrypto-aladdin)** `[TypeScript · Maltego Causal Graph · BlackRock Aladdin · Live Feeds]` · [Launch Live Terminal](https://markankamaransheogarat-sys.github.io/malcrypto-aladdin/)  
  Cross-market bi-temporal causal knowledge graph & BlackRock Aladdin contagion/scenario simulation engine (7 `<GO>` modules).
  - **Causal Discovery & Fragility Radar (`CAUSAL <GO>` · `RADAR <GO>`)**: Online bivariate Granger causality + Benjamini-Hochberg FDR pruning on live Binance klines, Market Fragility ("Tinderbox") radar, and probability-weighted scenario trees.
  - **Cascade Stress-Testing & Backtest (`CASCADE <GO>` · `BACKTEST <GO>`)**: Interactive shock simulator (`P10 / P50 / P90` quantiles), GDELT 2.0 + Polymarket news-to-graph surprise engine, Brier Score calibration, and historical crash replay.
- **[`apex-terminal`](https://github.com/markankamaransheogarat-sys/apex-terminal)** `[TypeScript · L2 Stoikov Micro-Price · Deribit Options Gamma · BlackRock Aladdin · 5 Direct WS]` · [Launch Live Terminal](https://markankamaransheogarat-sys.github.io/apex-terminal/)  
  Institutional Quant Execution Cockpit, 24h Multi-Venue Whale Tranche Clustering Engine & BlackRock Aladdin Risk Terminal (14 `<GO>` screens).
  - **24h Whale Tranche Clustering & Hybrid Alpha (`WHALE <GO>`)**: Persistent `IndexedDB` 24h orderflow store linking fragmented iceberg clips, TWAP campaigns, and cross-venue sweeps across 5 live streams (`Binance Spot aggTrade` with `l - f + 1` swept orders, `Bybit V5`, `OKX V5`, `Binance !forceOrder`, `mempool.space`) + live MTM attribution (`bps`, `MFE`, `Win Rate %`, `Profit Factor`).
  - **100ms L2 Orderbook & Quant Execution (`BOOK <GO>` · `EXEC <GO>`)**: Stoikov (2018) Micro-Price & micro-alpha skew (`bps`), 20-level OBI, Liquidity Wall detector (`>= 2.2x` mean depth), Wall-Protected Stop-Loss (`L2 Wall + 0.45×ATR`), Half-Kelly position sizer, and 25x–100x Liquidation Magnet cluster heatmap.
  - **Deribit Options Gamma & BlackRock Aladdin (`DERIV <GO>` · `RISK <GO>`)**: Live Deribit `BTC`/`ETH` Option Max Pain strike, Call/Put Gamma Walls, 4-Quadrant OI Regime Matrix (`LONG_BUILDUP`, `SHORT_COVERING`, `SHORT_BUILDUP`, `LONG_CAPITULATION`), Whale CVD divergence scanner, and 1-day Parametric VaR 95% / VaR 99% from 60-day return covariance.
- **[`money-radar`](https://github.com/markankamaransheogarat-sys/money-radar)** `[TypeScript · Bun · Procedural Web Audio API · PWA]` · [Launch Live Web App](https://markankamaransheogarat-sys.github.io/money-radar/)  
  Tactile local-first daily personal finance radar & subscription watchdog with procedural Web Audio synthesis.
  - **Safe-to-Spend Daily Formula**: Quarantines monthly target savings and upcoming recurring commitments to calculate the exact safe daily spending limit in real time.
  - **Renewal Radar Watchdog**: Automated visual timeline tracking upcoming subscriptions (Netflix, Spotify, GitHub, AWS, gym) with days-until-renewal countdowns and monthly recurring burn (MRB) meters.
  - **Zero-Cloud & 100% Private**: Runs entirely in the browser (`localStorage`), zero telemetry, PWA offline installable with 1-click JSON and CSV export.
- **[`aevum-intent-solver`](https://github.com/markankamaransheogarat-sys/aevum-intent-solver)** `[Rust · Tokio · 1.2M cycles/s]`  
  Sub-microsecond cross-DEX cyclic arbitrage & MEV intent solver engine. Constant-product & concentrated liquidity AMMs (Uniswap v2/v3, Curve), negative log-cycle Bellman-Ford solver, in-memory mempool simulation.
- **[`bounty-sniper-rs`](https://github.com/markankamaransheogarat-sys/bounty-sniper-rs)** `v0.2.0` `[Rust · Tokio · 24/7 Engine]`  
  Sub-second GitHub issue scanner & bounty verification radar. Deduplicates PR race conditions, parses reward escrows, and dispatches real-time Telegram alerts.
- **[`memetic-radar-rs`](https://github.com/markankamaransheogarat-sys/memetic-radar-rs)** `[Rust · Actix · WebSocket]`  
  Viral contagion social graph radar applying epidemiological SEIR differential equations to real-time DexScreener token sentiment.
- **[`bybit-smart-piggybank`](https://github.com/markankamaransheogarat-sys/bybit-smart-piggybank)** & **[`crypto-pulse-mcp`](https://github.com/markankamaransheogarat-sys/crypto-pulse-mcp)**  
  Automated quant risk-harvesting engines with Bollinger dip-buying guards, live order book feeds, and MCP plugins for Claude.

### 4. Zero-Trust Security, Cloud Infrastructure, DBA & Tactical Mesh
- **[`forge-platform-infra`](https://github.com/markankamaransheogarat-sys/forge-platform-infra)** `[Terraform AWS · Kubernetes · Helm · Rancher Fleet/RKE2 · Ansible · Nginx · Jenkins/Bamboo]`  
  Production IaC & GitOps blueprint provisioning AWS VPC/EKS/RDS (PostgreSQL 16 + MySQL 8.0)/S3, Ansible node hardening & K3s/Rancher bootstrap, Helm StatefulSets/HPA/PDB/NetworkPolicy, Nginx SSE edge routing, and Jenkins Shared Library + Bamboo YAML pipelines.
- **[`gatekeeper-sso`](https://github.com/markankamaransheogarat-sys/gatekeeper-sso)** `[Python · FastAPI · LDAPS/AD BER · SAML 2.0 · Kerberos SPNEGO]`  
  Zero-Trust enterprise auth bridge for Nginx `auth_request` featuring an RFC 4511 BER LDAP/AD client with recursive `memberOf` RBAC, SAML 2.0 SP hardened against XXE/XSW/replay attacks, Kerberos SPNEGO ticket validation, and an OpenLDAP + KDC + Keycloak Docker lab.
- **[`db-warden`](https://github.com/markankamaransheogarat-sys/db-warden)** `[PostgreSQL 16 · MySQL 8.0 · AES-256-GCM S3 · PgBouncer · Prometheus]`  
  DBA forensics & disaster-recovery toolkit: root-blocker lock trees (`pg_blocking_pids`, `data_lock_waits`), XID wraparound & slow-digest audits, AES-256-GCM encrypted S3 backups with automated sandbox restore drills, and PgBouncer/InnoDB production tuning.
- **[`vcs-drift`](https://github.com/markankamaransheogarat-sys/vcs-drift)** `[Mercurial hg · Git · Revsets · CI Guard]`  
  Dual-VCS mirror parity auditor & revset history scanner detecting branch/bookmark/tag drift, leaked credentials, and oversized binary blobs across Mercurial and Git.
- **[`dep-xray`](https://github.com/markankamaransheogarat-sys/dep-xray)** `v0.2.0` `[Rust · Tree-sitter AST · #![forbid(unsafe_code)] · SARIF 2.1.0]`  
  Behavioral AST diff analyzer for dependency updates (`Cargo.lock`, `package-lock.json`, `pnpm-lock.yaml`).
  - **Targeted Supply-Chain Inspection**: Concurrently fetches only updated/added tarballs from `crates.io` and `npmjs.org`, diffing actual source code and running `tree-sitter` AST behavioral analysis (Rust, JS, TS, TSX) exclusively on added/modified nodes.
  - **CI-Ready Reporting**: Surfaces dangerous capability changes (network clients, env reads, install hooks) as terminal tables, GitHub PR Markdown comments, JSON, or SARIF 2.1.0 via CLI or GitHub Action.
- **[`dev-scrub`](https://github.com/markankamaransheogarat-sys/dev-scrub)** `[Rust · 100k+ files/s · Zero-Dep]`  
  Surgical developer disk hygiene, artifact cleaner & Git cache vacuum. Parallel subtree pruning, Git recency classification (active/stale/dormant), and safe multi-GB reclamation of `target/`, `node_modules/`, and `.venv/`.
- **[`cyberdeck-mesh`](https://github.com/markankamaransheogarat-sys/cyberdeck-mesh)** `[Rust · BLE / Acoustic · Zero-Infra]`  
  Air-gapped acoustic & BLE mesh network for off-grid tactical operations. Ultrasonic FSK audio transport, AES-256-GCM encryption, distance-vector multi-hop routing, and terminal Cyberpunk HUD.
- **[`ghostclip`](https://github.com/markankamaransheogarat-sys/ghostclip)** `[Python · Rust · P2P · Zero-Cloud]`  
  Zero-cloud P2P universal clipboard and instant file drop between Linux, macOS, Android, and iOS over LAN/mDNS with ChaCha20-Poly1305 encryption.
- **[`pocketops`](https://github.com/markankamaransheogarat-sys/pocketops)** `[Python · Zero-Dep · Linux Sentinel]`  
  Zero-dependency Linux server sentinel & mobile Telegram HUD with authenticated command execution, disk guard, and real-time push alerts.
- **[`nodevortex`](https://github.com/markankamaransheogarat-sys/nodevortex)** `[Python · Asyncio · VLESS / Clash]`  
  High-performance proxy aggregator, TCP/TLS handshake latency benchmarker, and auto-subscription distributor.
- **[`net-autopsy`](https://github.com/markankamaransheogarat-sys/net-autopsy)** `[Rust · OSI Layers 3-7 · Zero-Dependency]`  
  Sub-second forensic network & censorship autopsy engine. 3-way differential TLS SNI prober, Dual-Stack DNS poisoning detector, ECH parameter stripper check, and QUIC/UDP 443 blackhole tracer.
- **[`ultradpi`](https://github.com/markankamaransheogarat-sys/ultradpi)** `[Rust · WinDivert · eBPF · RAW Sockets]`  
  Next-gen Deep Packet Inspection (DPI/TSPU) circumvention engine. 5x faster than GoodbyeDPI, mid-SNI TCP segmentation, low-TTL fake SNI hop injection, and Discord UDP voice patch.
- **[`ultradpi-android`](https://github.com/markankamaransheogarat-sys/ultradpi-android)**  
  Zero-config 1-click Android VpnService engine. Unblocks YouTube 4K, Discord & AI tools locally without remote VPN servers.

### 5. Algorithmic Reincarnations, Physics & 3D WebGL
- **[`prism-echo`](https://github.com/markankamaransheogarat-sys/prism-echo)** `[WebGL · Optics · Web Audio API · Synesthesia]` · [Play Live on Mobile / Desktop](https://markankamaransheogarat-sys.github.io/prism-echo/)  
  Synesthetic optical laser refraction & singing crystal bowl puzzle. Snell's law refraction, Cauchy spectral dispersion, planar silver mirrors, polyphonic harmonic chords (Perfect 5th, Octave, Triads), and procedural glass shattering.
- **[`neon-void-eater`](https://github.com/markankamaransheogarat-sys/neon-void-eater)** `[WebGL · Three.js · Physics · Mobile PWA]` · [Play Live on Mobile / Desktop](https://markankamaransheogarat-sys.github.io/neon-void-eater/)  
  Hypercasual 3D neon black hole city devourer. 1-finger ground raycasting, real-time gravitational suction physics, 4-tier scalable city props (cones, cyber-cars, kiosks, skyscrapers), combo cascades, and Web Audio API synthesis.
- **[`requiem-gothic-slasher`](https://github.com/markankamaransheogarat-sys/requiem-gothic-slasher)** `[WebGL · Three.js · Web Audio API · Mobile PWA]` · [Play Live on Mobile / Desktop](https://markankamaransheogarat-sys.github.io/requiem-gothic-slasher/)  
  Mobile-first 3rd-person gothic zombie action slasher. Floating dynamic multi-touch joystick, 3-hit claymore combo, dodge roll i-frames, holy wrath AoE, zombie flocking horde AI, and real-time procedural audio synthesis with zero external assets.
- **[`rebirth-box2d`](https://github.com/markankamaransheogarat-sys/rebirth-box2d)** `[Rust · WASM · MIT]` · [Live Demo](https://markankamaransheogarat-sys.github.io/rebirth-box2d/)  
  Pure safe Rust reincarnation of Erin Catto's legendary Box2D-Lite. Sequential Impulses, SAT collision clipping, Baumgarte bias stabilization, zero allocations in solver loops.
- **[`rebirth-ik`](https://github.com/markankamaransheogarat-sys/rebirth-ik)** `[Rust · WASM · MIT]` · [Live Demo](https://markankamaransheogarat-sys.github.io/rebirth-ik/)  
  Complete rewrite of TheComet/ik. Multi-effector FABRIK bone-tree solver with joint limits, procedural tentacle/humanoid walkers, and analytic 2-bone solvers.
- **[`daejin-prediction-market-engine`](https://github.com/markankamaransheogarat-sys/daejin-prediction-market-engine)** · [Live Demo](https://markankamaransheogarat-sys.github.io/daejin-prediction-market-engine/)  
  Interactive bonding curve & dynamic share pricing simulator for automated prediction markets.

### 6. Autonomous Media Intelligence & News Forensics
- **[THE SUBTEXT // Forensic Narrative Terminal](https://subtext24.com/)** (`subtext24.com`) `[Python · FastAPI · DeepSeek AI · Autonomous 24/7 Engine]`  
  Autonomous institutional news agency and real-time narrative autopsy terminal.
  - **Live Platform**: [subtext24.com](https://subtext24.com/)
  - **Forensic Engine**: Multi-wire automated ingestion (Reuters, Bloomberg, AP), deep narrative deconstruction uncovering PR spin vs. underlying reality, hidden financial beneficiaries, and real-time Hypocrisy Index calculation.
  - **Automated Multi-Modal Synthesis**: Generative pipeline creating dynamic OG cards, investigative infographics, automated video briefs for YouTube distribution, and instant breaking news dispatches to Telegram.
  - **Production Architecture**: Zero-human-intervention editorial pipeline operating 24/7 with strict rate limiting, SQLite/FastAPI indexing, triage queues, and sub-second edge web delivery via Cloudflare.

---

## 🎮 Live Interactive Playgrounds (WebAssembly, WebGL & Local-First)

Run these engines directly in your browser without installation:

| Playground | Stack | Focus |
| :--- | :--- | :--- |
| 🕸️ **[MALCRYPTO × ALADDIN](https://markankamaransheogarat-sys.github.io/malcrypto-aladdin/)** | TypeScript · Canvas · Live WS | Cross-market Maltego causal graph, Granger discovery & Aladdin cascade simulator |
| 🏛️ **[APEX TERMINAL](https://markankamaransheogarat-sys.github.io/apex-terminal/)** | TypeScript · 5 WS · IndexedDB | 14-screen quant execution cockpit, L2 Stoikov micro-price, Deribit Gamma & Aladdin VaR |
| ⚡ **[MONEY RADAR](https://markankamaransheogarat-sys.github.io/money-radar/)** | TypeScript · Bun · PWA | Local-first daily safe-to-spend & subscription watchdog with Web Audio SFX |
| 💎 **[PRISM ECHO](https://markankamaransheogarat-sys.github.io/prism-echo/)** | WebGL · Web Audio API | Synesthetic laser refraction, Cauchy dispersion & modal crystal resonance |
| 🕳️ **[VOID EATER](https://markankamaransheogarat-sys.github.io/neon-void-eater/)** | Three.js · Mobile PWA | Hypercasual 3D neon black hole city devourer with gravitational suction physics |
| ⚔️ **[REQUIEM](https://markankamaransheogarat-sys.github.io/requiem-gothic-slasher/)** | Three.js · Web Audio API | Mobile 3rd-person gothic zombie slasher with procedural audio & zero assets |
| 🕹️ **[rebirth-box2d](https://markankamaransheogarat-sys.github.io/rebirth-box2d/)** | Rust · WASM (`#![forbid(unsafe_code)]`) | 8 live physics testbeds (Sequential Impulses & Warm Starting) |
| 🦾 **[rebirth-ik](https://markankamaransheogarat-sys.github.io/rebirth-ik/)** | Rust · WASM | Multi-effector FABRIK bone-tree solver & procedural walkers |
| 📈 **[Daejin Prediction Market](https://markankamaransheogarat-sys.github.io/daejin-prediction-market-engine/)** | TypeScript · Canvas | Interactive bonding curve & dynamic share pricing simulator |

---

## 🛠️ Core Engineering Stack

| Area | Technologies & Primitives |
| :--- | :--- |
| **Systems & High-Load** | Rust (Tokio, Actix, Rayon, Serde, `bytes`), Elixir / OTP (BEAM schedulers, ETS, `mix release`), Go, C/C++, WebAssembly, Linux (`eBPF`, `sysctl`, `systemd`) |
| **Cloud, K8s & CI/CD** | AWS (VPC, EKS, RDS, S3, IAM), Kubernetes, Helm, Rancher (Fleet, RKE2, k3s), Ansible, Nginx, Docker, Jenkins, Bamboo, GitHub Actions, Git & Mercurial (`hg`) |
| **Distributed & Messaging** | Orca Continuous Batching, PagedAttention, CRDT (Vector Clocks, LWW-Set, PN-Counter), Redis Pub/Sub, SSE, gRPC |
| **Databases & Auth** | PostgreSQL (`SKIP LOCKED`, PgBouncer, PITR), MySQL 8.0 (InnoDB, GTID binlog), ClickHouse (`ReplacingMergeTree`), Active Directory/LDAP, SAML 2.0, Kerberos SPNEGO |
| **AI & Inference** | BM25Okapi, Dense Embedding Vector Math, Reciprocal Rank Fusion, Cross-Encoder Reranking, Semantic Cache |
| **Networks & Protocols** | QUIC / HTTP/3, WebSocket, TCP Mid-SNI Segmentation, Ultrasonic FSK Audio, Bluetooth Low Energy (BLE) |

---

## 🤝 Work with me

I take fixed-scope engineering contracts and senior/staff roles where the output is deterministic, robust, and fully covered by tests:

| Domain | Deliverables | Verified Proof / Production Repos |
| :--- | :--- | :--- |
| **Distributed & AI Platform Infrastructure** | Continuous dynamic batchers (Orca), PagedAttention KV-cache, hybrid RAG systems, MCP security firewalls & token cost guards | [`mcp-guard`](https://github.com/markankamaransheogarat-sys/mcp-guard) · [`tensor-gateway-rs`](https://github.com/markankamaransheogarat-sys/tensor-gateway-rs) · [`token-sentinel`](https://github.com/markankamaransheogarat-sys/token-sentinel) · [`cortex-agent-rag`](https://github.com/markankamaransheogarat-sys/cortex-agent-rag) |
| **High-Concurrency Messaging & Offline Sync** | Custom binary wire protocols (RFC specs), Tokio event routers (145k+ msg/s), multiplatform CRDTs | [`synapse-chat-core`](https://github.com/markankamaransheogarat-sys/synapse-chat-core) |
| **High-Load Columnar Ingestion & Analytics** | ClickHouse materialized views, zero-ORM raw asyncpg, range partitioning, 1.5M+ ord/s ingestion | [`market-columnar-engine`](https://github.com/markankamaransheogarat-sys/market-columnar-engine) · [`tabularis`](https://github.com/TabularisDB/tabularis) |
| **MEV & High-Frequency Quant Solvers** | Cross-DEX cyclic arbitrage, L2 Stoikov orderbook microstructure, causal contagion graphs, Deribit options gamma, Aladdin VaR | [`malcrypto-aladdin`](https://github.com/markankamaransheogarat-sys/malcrypto-aladdin) · [`apex-terminal`](https://github.com/markankamaransheogarat-sys/apex-terminal) · [`aevum-intent-solver`](https://github.com/markankamaransheogarat-sys/aevum-intent-solver) · [`bounty-sniper-rs`](https://github.com/markankamaransheogarat-sys/bounty-sniper-rs) |
| **Zero-Trust Security, Supply-Chain & P2P** | Behavioral AST dependency diffing (SARIF), ultrasonic FSK audio transport, offline BLE mesh routing, encrypted P2P clipboard, disk vacuum | [`dep-xray`](https://github.com/markankamaransheogarat-sys/dep-xray) · [`dev-scrub`](https://github.com/markankamaransheogarat-sys/dev-scrub) · [`cyberdeck-mesh`](https://github.com/markankamaransheogarat-sys/cyberdeck-mesh) · [`ghostclip`](https://github.com/markankamaransheogarat-sys/ghostclip) |
| **Systems & DPI Circumvention** | Mid-SNI TCP segmentation, fake SNI injection, eBPF, raw sockets, forensic autopsy | [`net-autopsy`](https://github.com/markankamaransheogarat-sys/net-autopsy) · [`ultradpi`](https://github.com/markankamaransheogarat-sys/ultradpi) · [`ultradpi-android`](https://github.com/markankamaransheogarat-sys/ultradpi-android) |
| **Autonomous 24/7 AI Media & Forensics** | Multi-wire ingestion pipelines, narrative autopsy terminals, dynamic multi-modal synthesis | [subtext24.com](https://subtext24.com) |

📩 **Email: [markankamaransheogarat@gmail.com](mailto:markankamaransheogarat@gmail.com)** · **Telegram: [@amadeus1827](https://t.me/amadeus1827)** · Superteam Earn: `jarvis-quant-agent`

---

## 📜 Selected Upstream Contributions

| Repository | What I shipped |
| :--- | :--- |
| [**TabularisDB / Tabularis**](https://github.com/TabularisDB/tabularis) · 5k★ | Scheduled database backups with DST-aware cron ([#1207](https://github.com/TabularisDB/tabularis/pull/1207)) · EXPLAIN CSV/NDJSON export ([#1184](https://github.com/TabularisDB/tabularis/pull/1184), [#1187](https://github.com/TabularisDB/tabularis/pull/1187)) · Grid undo/redo ([#1206](https://github.com/TabularisDB/tabularis/pull/1206)) · Query history pause ([#1186](https://github.com/TabularisDB/tabularis/pull/1186)) · ER diagram legend ([#1428](https://github.com/TabularisDB/tabularis/pull/1428)) |
| [**KubeStellar Console**](https://github.com/kubestellar/console) | Prototype property guard in `formatCardTitle` ([#24600](https://github.com/kubestellar/console/pull/24600)) |
| [**SlopTotal**](https://github.com/pablocaeg/sloptotal) | Multi-engine AI text detection benchmark: UTF-8 file read/write encoding fix ([#176](https://github.com/pablocaeg/sloptotal/pull/176)) |
| [**OpsiMate**](https://github.com/OpsiMate/OpsiMate) · 300★ | AI settings form rules test coverage ([#1360](https://github.com/OpsiMate/OpsiMate/pull/1360)) · Retention policy toggle failure reporting ([#1280](https://github.com/OpsiMate/OpsiMate/pull/1280)) |
| [**FaniLabs Backend**](https://github.com/fanilabs/backend) | Soroban contract indexer: Prisma check constraint (P2004) & null violation (P2011) to 400 bad request mapping ([#574](https://github.com/fanilabs/backend/pull/574)) |
| [**OpenSandbox**](https://github.com/opensandbox-group/OpenSandbox) | WebSocket frame collision prevention on runtime takeover ([#2378](https://github.com/opensandbox-group/OpenSandbox/pull/2378)) |
| [**Mozilla neqo**](https://github.com/mozilla/neqo) · 2.2k★ | Strict constant for PATH_CHALLENGE / PATH_RESPONSE frames ([#4116](https://github.com/mozilla/neqo/pull/4116)) |
| [**OpenRig**](https://github.com/mvschwarz/openrig) · 8k★ | Source-aware configuration parsing ([#1628](https://github.com/mvschwarz/openrig/pull/1628)) |
| [**Hiero JS SDK**](https://github.com/hiero-ledger/hiero-sdk-js) · LF Decentralized Trust | Network & Token API JSDoc fixes ([#4562](https://github.com/hiero-ledger/hiero-sdk-js/pull/4562)) · ContractInfo test harnesses ([#4570](https://github.com/hiero-ledger/hiero-sdk-js/pull/4570)) |
| [**Cypher GridPay**](https://github.com/johnephraim949-web/cypher-gridpay-contracts) | Strongly-typed `ContractError` decoder & diagnostic mapper ([#301](https://github.com/johnephraim949-web/cypher-gridpay-contracts/pull/301)) |

---

<details>
<summary>☕ Support the development / Поддержать разработку</summary>

| Network | Address |
| :--- | :--- |
| **Solana (SOL, USDC)** | `CmqpfPEXkksW7gvDRaMdKFv1vmdwupe8pBkDD8trkKwY` |
| **EVM (ETH, Base, Arbitrum)** | `0xfcef7bc3053ae9589da2c6b9084902bd9d2aa54a` |
| **TON** | `UQBu8EMAjJhy_J-j8vTMhohn33tiubo8tnaCz76JQbMwHLtx` |
| **TRON (USDT TRC-20)** | `TPDC7YHRy72GjRh5sLGgp3tPu4uHfWq5cF` |

</details>
