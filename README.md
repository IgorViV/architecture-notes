# architecture-notes

Software Architect Study Plan (Rust) — 36-Week Checklist 2027

Parameters

· Period: January – September 2027 (36 study weeks + buffer weeks)
· Schedule: 3 sessions/week — Mon / Wed / Fri, 2 hours each
· Total: ~117 sessions
· Buffer weeks: after every 4th study week (wk. 5, 14, 25, 30, 35) — no new material
· Markup: - [ ] planned · - [x] done · - [~] cancelled/moved

💡 Each session = 60 min theory + 60 min practice. End every session with a commit to architecture-notes.

---

🧱 Stage 1: Architectural Foundation (Weeks 1–8)

Week 1 (Jan 04–10) — Architecture basics

□ Mon Jan 04 — Ch. 1: what is architecture → notes: 4 aspects
□ Wed Jan 06 — Ch. 2: architectural thinking → review current project
□ Fri Jan 08 — Ch. 3: modularity → C4 Level 2 of pet project

Week 2 (Jan 11–17) — Characteristics

□ Mon Jan 11 — Ch. 4: architectural characteristics → list for pet project
□ Wed Jan 13 — Ch. 5: identifying → "interview" an imaginary client
□ Fri Jan 15 — Ch. 6: measuring → metrics for 3 characteristics

Week 3 (Jan 18–24) — Components

□ Mon Jan 18 — Ch. 7: component architecture → split pet project
□ Wed Jan 20 — Ch. 8: component boundaries → ADR-001
□ Fri Jan 22 — Ch. 9: documentation → first ADR from template

Week 4 (Jan 25–31) — Monolith vs distributed

□ Mon Jan 25 — Ch. 10: monolith vs distributed → compare 2 approaches
□ Wed Jan 27 — Ch. 11: monolith patterns (layered, modular)
□ Fri Jan 29 — Ch. 12: microservices → service split diagram

Week 5 (Feb 01–07) — 🟡 BUFFER

□ Mon Feb 01 — Catch up on Stage 1 backlog
□ Wed Feb 03 — Refactor notes and diagrams
□ Fri Feb 05 — Review chapters 1–12

Week 6 (Feb 08–14) — Architecture styles

□ Mon Feb 08 — Ch. 13: event-driven → event diagram for pet project
□ Wed Feb 10 — Ch. 14: space-based and service orchestration
□ Fri Feb 12 — Ch. 15: choosing a style → comparison matrix of 3 styles

Week 7 (Feb 15–21) — Documentation & evolution

□ Mon Feb 15 — Ch. 16: ADRs and docs → ADR-002 (style choice)
□ Wed Feb 17 — Ch. 17: diagrams → C4 Level 3 of key component
□ Fri Feb 19 — Ch. 18: evolution → migration plan monolith → modular

Week 8 (Feb 22–28) — Teams + mini-project

□ Mon Feb 22 — Ch. 19–20: teams and pipelines → CI/CD diagram
□ Wed Feb 24 — Ch. 21: architectural catastrophe → antipatterns
□ Fri Feb 26 — Mini-project: "URL shortener service" on paper

Week 9 (Mar 01–07) — 🏁 Stage 1 defense

□ Mon Mar 01 — Record a 10-min video justifying decisions
□ Wed Mar 03 — Review: find weak spots in your project
□ Fri Mar 05 — Stage retrospective: what to re-read

---

🌐 Stage 2: System Design (Weeks 10–20)

Book: "System Design Interview" (Alex Xu) + Tokio docs, Send/Sync

Week 10 (Mar 08–14) — Scaling & concurrency

□ Mon Mar 08 ⚠️ holiday — Ch. 1–2: scaling, CAP → notes
□ Wed Mar 10 — Ch. 3–4: load balancing, caching → cache layer diagram
□ Fri Mar 12 — Rust: Send/Sync, Arc<Mutex> vs Arc<RwLock> → example

Week 11 (Mar 15–21) — Sharding, rate limiter

□ Mon Mar 15 — Ch. 5–6: sharding, replication → diagram
□ Wed Mar 17 — Ch. 7: rate limiter → start token bucket in Rust
□ Fri Mar 19 — Rust: continue rate limiter, storage trait abstraction

Week 12 (Mar 22–28) — Hashing, ID generator

□ Mon Mar 22 — Ch. 8: consistent hashing → implement in Rust
□ Wed Mar 24 — Ch. 9: unique ID → Snowflake ID in Rust
□ Fri Mar 26 — Tests for rate limiter and ID generator

Week 13 (Mar 29–Apr 04) — URL shortener

□ Mon Mar 29 — Ch. 10: URL shortener → design on paper
□ Wed Mar 31 — Rust: implementation (Axum + SQLx)
□ Fri Apr 02 — Continue + cache (Redis)

Week 14 (Apr 05–11) — 🟡 BUFFER

□ Mon Apr 05 — Catch up on Stage 2 backlog
□ Wed Apr 07 — Refactor rate limiter/ID/shortener code
□ Fri Apr 09 — Review chapters 1–10

Week 15 (Apr 12–18) — Web crawler, Tokio

□ Mon Apr 12 — Ch. 11: web crawler → architecture diagram
□ Wed Apr 14 — Rust: Tokio — spawn, JoinHandle, select! → examples
□ Fri Apr 16 — Refactor crawler skeleton on Tokio

Week 16 (Apr 19–25) — Notifications + observability

□ Mon Apr 19 — Ch. 12: notification system → queue diagram
□ Wed Apr 21 — Rust: tracing → logging in URL shortener
□ Fri Apr 23 — Metrics: Prometheus + metrics crate

Week 17 (Apr 26–May 02) — News feed, gRPC

□ Mon Apr 26 — Ch. 13: news feed → design on paper
□ Wed Apr 28 — Rust: feed service API (Tonic/gRPC)
□ Fri Apr 30 — gRPC service prototype

Week 18 (May 03–09) — Chat system

□ Mon May 03 ⚠️ holidays — Ch. 14: chat system → WebSocket diagram
□ Wed May 05 — Rust: Axum WebSocket + broadcast → prototype
□ Fri May 07 — Continue chat, add rooms

Week 19 (May 10–16) — Autocomplete + trie

□ Mon May 10 ⚠️ holiday — Ch. 15: search autocomplete → trie + cache design
□ Wed May 12 — Rust: implement trie
□ Fri May 14 — Trie benchmarks (criterion)

Week 20 (May 17–23) — Storage + review

□ Mon May 17 — Ch. 16: YouTube/Drive → storage design
□ Wed May 19 — Rust: chunked upload API → prototype
□ Fri May 21 — Review: 5 key problems, quick walkthrough

Week 21 (May 24–30) — 🏁 Mock interview + retro

□ Mon May 24 — Mock interview: design a system in 45 min
□ Wed May 26 — Analyze mock interview mistakes
□ Fri May 28 — Collect diagrams into portfolio, update ADRs, plan follow-ups

---

🦀 Stage 3: Idiomatic Rust (Weeks 22–28)

"Idiomatic Rust", "Design Patterns in Rust", rust-architecture.com

Week 22 (May 31–Jun 06) — Builder, type-state, newtype

□ Mon May 31 — Builder pattern → refactor config
□ Wed Jun 02 — Type-state pattern → compile-time validation
□ Fri Jun 04 — Newtype pattern → domain typing (ID, Email)

Week 23 (Jun 07–13) — Strategy, observer, repository

□ Mon Jun 07 — Strategy: generics vs dyn Trait → benchmark
□ Wed Jun 09 — Observer: Tokio channels vs broadcast
□ Fri Jun 11 — Repository pattern via traits → DB abstraction

Week 24 (Jun 14–20) — Hexagonal

□ Mon Jun 14 — Hexagonal: ports and adapters → diagram
□ Wed Jun 16 — Refactor pet project to hexagonal
□ Fri Jun 18 — In-memory adapter for tests

Week 25 (Jun 21–27) — 🟡 BUFFER

□ Mon Jun 21 — Catch up on Stage 3 backlog
□ Wed Jun 23 — Refactor using patterns
□ Fri Jun 25 — Review weeks 22–24

Week 26 (Jun 28–Jul 04) — DI & errors

□ Mon Jun 28 — DI in Rust: why not like Java → examples
□ Wed Jun 30 — Errors as architecture: thiserror vs anyhow
□ Fri Jul 02 — Refactor error handling in pet project

Week 27 (Jul 05–11) — CQRS + event sourcing

□ Mon Jul 05 — CQRS: split read/write models
□ Wed Jul 07 — Event sourcing → prototype in Rust
□ Fri Jul 09 — Continue event sourcing + snapshots

Week 28 (Jul 12–18) — unsafe, FFI, workspace

□ Mon Jul 12 — unsafe: when justified → isolate in a module
□ Wed Jul 14 — FFI: call a C library → mini-example
□ Fri Jul 16 — Workspace structure + faster builds (sccache)

Week 29 (Jul 19–25) — 🏁 Stage 3 retro

□ Mon Jul 19 — Audit unsafe in your projects
□ Wed Jul 21 — Update diagrams with patterns
□ Fri Jul 23 — ADR-003: "Idiomatic Rust in our project"

---

🚀 Stage 4: Production & Operations (Weeks 30–36)

"Rust in Production" + deploy pet project to Kubernetes

Week 30 (Jul 26–Aug 01) — 🟡 BUFFER + kickoff

□ Mon Jul 26 — Catch up on Stages 2–3 backlog
□ Wed Jul 28 — Ch. 1–2: structure of large Rust codebases → audit
□ Fri Jul 30 — Docker: multi-stage build → Dockerfile

Week 31 (Aug 02–08) — Docker + k8s

□ Mon Aug 02 — Image optimization (distroless, cargo-chef)
□ Wed Aug 04 — Kubernetes: Deployment + Service for pet project
□ Fri Aug 06 — ConfigMap/Secret → extract config

Week 32 (Aug 09–15) — Helm + observability

□ Mon Aug 09 — Helm chart for pet project
□ Wed Aug 11 — tracing + OpenTelemetry → set up
□ Fri Aug 13 — Prometheus + Grafana → dashboard

Week 33 (Aug 16–22) — Alerts + debugging + profiling

□ Mon Aug 16 — Alerting: 3 alerts
□ Wed Aug 18 — Ch. 3–4: concurrency debugging → deadlock cases
□ Fri Aug 20 — Profiling: perf, flamegraph → profile pet project

Week 34 (Aug 23–29) — CI/CD + load testing

□ Mon Aug 23 — Optimize based on profiling results
□ Wed Aug 25 — CI/CD: GitHub Actions (test, clippy, fmt, audit)
□ Fri Aug 27 — cargo-deny, cargo-audit + auto-deploy to k8s

Week 35 (Aug 30–Sep 05) — 🟡 BUFFER + load tests

□ Mon Aug 30 — Load testing: wrk/k6 → run
□ Wed Sep 01 — Analyze results → find bottleneck
□ Fri Sep 03 — Fix bottleneck, re-run test

Week 36 (Sep 06–12) — 🏁 Final project

□ Mon Sep 06 — Assemble everything: diagrams, ADRs, code, deploy
□ Wed Sep 08 — Record a 15-min project presentation
□ Fri Sep 10 — Review with a colleague/mentor

Week 37 (Sep 13–19) — 🏁 Full-plan retro

□ Mon Sep 13 — Skills checklist → retrospective
□ Wed Sep 15 — Update resume and GitHub portfolio
□ Fri Sep 17 — Plan for the next 6 months

---

📊 Summary

Parameter Value
Study weeks 36
Buffer weeks 7 (wk. 5, 14, 25, 30, 35 + retros)
Total sessions ~117
Holidays accounted Mar 08, May 03, May 10
Format Mon / Wed / Fri × 2 h

✅ Final checklist (end of 36 weeks)

□ 3+ ADRs justifying decisions
□ C4 diagrams (L1–L3) for pet project
□ Implemented: rate limiter, URL shortener, trie, chat prototype
□ Pet project deployed to k8s with logging, metrics, alerts
□ CI/CD with clippy, fmt, audit, auto-deploy
□ 1 system design mock interview completed
□ 15-min architecture presentation recorded

---

🔧 How to use

1. Marking: - [x] — done, - [~] — moved/cancelled
2. Topics: replace "Ch. N" with actual topics as you go
3. Slip: if a week doesn't go well — shift the whole plan by a week (don't skip)
4. Buffers: every 4 weeks — catch up and refactor only
5. Progress: count - [x] vs - [ ]

💡 Better to go through 30 weeks deeply than 36 weeks superficially.
