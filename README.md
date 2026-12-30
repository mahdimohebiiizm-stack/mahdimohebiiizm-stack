<div align="left">

## Mahdi Mohebi Nia

**Software Architect & Full-Stack Systems Engineer** · Kerman, Iran *(Remote-Ready)*

[![Portfolio](https://img.shields.io/badge/Portfolio_(5_Locales)-mahdi--portfolio--cyan.vercel.app-0F172A?style=flat-square&logo=vercel&logoColor=F59E0B)](https://mahdi-portfolio-cyan.vercel.app/en)
[![ATS Resume](https://img.shields.io/badge/Resume-ATS_PDF-1E293B?style=flat-square&logo=adobeacrobatreader&logoColor=F59E0B)](https://mahdi-portfolio-cyan.vercel.app/Mahdi_Mohebi_Nia_Resume_ATS.pdf)
[![Contact](https://img.shields.io/badge/Technical_Inquiry-Direct_Contact-F59E0B?style=flat-square&logoColor=020617)](https://mahdi-portfolio-cyan.vercel.app/en#contact)

</div>

I build multi-tenant backends, distributed commercial platforms, offline-first mobile apps, and hardware-to-cloud IoT diagnostics. Most of my work focuses on places where data correctness and operational reliability cannot be left to convention: database-enforced tenant isolation, contention-safe writes, encrypted local persistence, and reproducible verification.

---

### Selected Systems

| System | What It Solves & Stack | Audited Production & Verification Scope | Links |
| :--- | :--- | :--- | :--- |
| **[Meridian](https://github.com/mahdimohebiiizm-stack/meridian-architecture)** `v4.1.0` | Multi-tenant booking OS, immutable ledger & FinOps-governed AI copilot.<br>`NestJS 11` · `Fastify 5` · `Next.js 15` · `PostgreSQL 16` · `PgBouncer` · `Redis 7` · `Nginx TLS 1.3` | `61` tables (`55` `FORCE RLS` + `6` control-plane), `23` SQL migrations, `10` immutability triggers (`SQLSTATE 55000`), `OpenAPI 3.3.0` (`157` paths / `173` ops), `137` test files / `384` tests, `CodeQL` `0` alerts, OIDC SSO (`7/7` Red-Team closed), live `k6` (`6.89ms` read p95, `337×` write p95 speedup), live DR drill, `403` infra checks & `3-2-1-1-0` `AES-256-GCM` dual-S3 launch kit. | [Architecture Showcase](https://github.com/mahdimohebiiizm-stack/meridian-architecture) · [UI Gallery](https://mahdi-portfolio-cyan.vercel.app/en#meridian) |
| **[Elevator Ecosystem](https://github.com/mahdimohebiiizm-stack/elevator-ecosystem)** `v1.1.0` | Polyglot commercial ERP, storefront & offline-first field technician platform.<br>`FastAPI` · `Next.js 14` · `Flutter 3` · `PostgreSQL 16` · `Redis 7` · `gRPC` · `Docker` | Isolated Dual-DB (`0` cross-DB SQL, `17` Alembic migrations), Zero-Trust S2S Staff Sync (`bcrypt` + `hmac.compare_digest`), Redis 7 atomic Lua Redlock, Transactional Outbox (`SKIP LOCKED`), `83+` REST endpoints + `2` gRPC RPCs, `40` test files / `146` tests. | [Architecture Showcase](https://github.com/mahdimohebiiizm-stack/elevator-ecosystem) · [Live Web Portal](https://web-portal-ivory-nine.vercel.app/) |
| **[IoT Elevator Telemetry](https://github.com/mahdimohebiiizm-stack/elevator-iot-telemetry)** `DSEA 2026` | Non-intrusive hardware-to-cloud elevator sensing & real-time diagnostics.<br>`C++` · `Arduino` · `Mosquitto MQTT` · `FastAPI` · `Nginx` · `Flutter 3` · `Proteus VSM` | Peer-reviewed **DSEA 2026** paper (`ISC: 05260-86330`), 8-channel `PC817` opto-isolation (`< 2 ms` bit-masking, `0%` error), `15–45 ms` local WebSocket HIL telemetry, `38` fault codes, `30 s` hardware watchdog, `.iotbak` Encrypt-then-MAC (`PBKDF2-100k + AES-256-CBC + HMAC-SHA256`). | [Architecture & Paper](https://github.com/mahdimohebiiizm-stack/elevator-iot-telemetry) · [DSEA Certificate](https://mahdi-portfolio-cyan.vercel.app/en#iot-telemetry) |
| **[TaskFlow Workspace](https://github.com/mahdimohebiiizm-stack/taskflow-app)** `v1.0.0` | Offline-first personal task & focus engine with encrypted local storage.<br>`Flutter` · `Dart` · `Clean Architecture` · `BLoC` · `SQLCipher AES-256` · `GetIt` | Local-first encrypted SQLite (`SQLCipher AES-256` + Hardware KeyStore/Keychain), strict Clean Architecture + BLoC separation, `33` test files / `119` automated Dart tests, 3-ABI Android APKs. | [Open Source (MIT)](https://github.com/mahdimohebiiizm-stack/taskflow-app) · [v1.0.0 APKs](https://github.com/mahdimohebiiizm-stack/taskflow-app/releases/tag/v1.0.0) |
| **EdgeNet** | Unified web network access control, quota portal & multi-WAN orchestration for resource-constrained edge appliances.<br>`Go` · `React` · `TypeScript` · `SQLite` · `WireGuard` · `REST & SSE` · `PWA` | Operational edge management plane with captive/quota portal, multi-WAN & VPN orchestration, `2FA`/`RBAC` real-time telemetry dashboards, and offline `RTL/LTR PWA`. | [UI Gallery & Walkthrough](https://mahdi-portfolio-cyan.vercel.app/en#edgenet-platform) |
| **[Portfolio Platform](https://github.com/mahdimohebiiizm-stack/mahdi-portfolio)** | 5-language engineering showcase & offline-capable PWA.<br>`Next.js 16.5` · `React 19` · `TypeScript (Strict)` · `Tailwind CSS v4` · `Serwist` | Zero-dependency i18n (`en`, `fa`, `ar`, `zh`, `ru`), strict CSP + 6 production security headers, `JSON-LD` structured data, native `<dialog>` gallery lightbox, automated CI gate. | [Open Source (MIT)](https://github.com/mahdimohebiiizm-stack/mahdi-portfolio) · [Live Site](https://mahdi-portfolio-cyan.vercel.app/en) |

---

### How This Account Is Structured

- **Architecture Showcases (`meridian-architecture`, `elevator-ecosystem`, `elevator-iot-telemetry`):** Commercial and research source code stays private, while the engineering evidence stays public — ADRs, database/security invariants, load & DR verification dossiers, and sanitized UI captures kept in 1:1 sync with production `HEAD`.
- **Open-Source Repositories (`taskflow-app`, `mahdi-portfolio`):** Full `MIT` source code, test suites, CI pipelines, and release builds.

---

### Engineering Principles I Default To

- **Enforce invariants at the lowest possible layer.** Tenant boundaries live in PostgreSQL `FORCE RLS`, booking conflicts in `btree_gist` exclusion constraints, and ledger integrity in `SQLSTATE 55000` immutability triggers — not in application-layer assumptions.
- **Prove resilience under real execution.** Concurrency fixes are validated with `k6` contention runs, backup pipelines with full restore + tamper-rejection DR drills, and security surfaces with SAST (`CodeQL`) and red-team test cases.
- **Design for imperfect networks and constrained hardware.** Whether a technician's phone loses signal in an elevator shaft or an edge appliance runs on tight RAM/flash budgets, offline queues, bounded retries, and local encrypted storage are first-class architecture — not afterthoughts.

---

### Primary Tooling

| Layer | Technologies |
| :--- | :--- |
| **Backend & Data** | `TypeScript (Strict)` · `NestJS` · `Fastify` · `Go` · `Python` · `FastAPI` · `PostgreSQL 16 (RLS / GiST)` · `PgBouncer` · `Redis 7 (Lua / Redlock)` · `SQLite / SQLCipher` · `gRPC` · `OpenAPI 3.3` |
| **Frontend & Mobile** | `Next.js 15/16` · `React 19` · `Tailwind CSS v4` · `PWA (Serwist)` · `RTL/LTR i18n` · `Flutter 3` · `Dart` · `BLoC` |
| **Security, Ops & IoT** | `Docker` · `Nginx TLS 1.3` · `Alertmanager` · `k6` · `CodeQL` · `GitHub Actions` · `OIDC / RBAC / 2FA` · `C++` · `Arduino / ESP32` · `MQTT / WebSockets` · `Proteus VSM` · `Network OS & Routing` |

---

### Publication & Education

- **Peer-Reviewed Paper — DSEA 2026 (Nov 2026):** *Hardware-in-the-Loop Sensing & Real-Time Diagnostics Architecture for Industrial Elevator Telemetry* — `ISC: 05260-86330` · `DOR: 20.1001.2.0526086330.1405.3.1.17.7`
- **Education:** B.Sc. in Computer Engineering, Vali-e-Asr University of Rafsanjan
