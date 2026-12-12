---
name: engineering-debug-and-verification
description: >-
  Evidence-driven debugging, executable invariant verification, and zero-regression deployment
  playbooks across Web (React/TypeScript), Rust/PostgreSQL/Docker, and native C++ console apps.
  Use when diagnosing production latency/caching/crash bugs, converting fragile prose rules into
  AST or property-based tests, or safely deploying web assets, Docker images, and signed OTA builds.
---

# Engineering Debug & Verification

Apply this skill whenever diagnosing hard-to-reproduce crashes/performance bottlenecks, writing regression guards for complex UI/backend state machines, or releasing changes to live production servers.

## Core Methodology

1. **Extract Pure Logic -> Test Invariants Locally in Milliseconds**:
   - Never rely solely on manual UI clicks or slow console/device builds to verify state machines.
   - Keep motion physics, horizontal scroll math, EOF auto-next logic, pointer/touch tap rules, rate limiters, and HLS parsers in header-only C++ / pure TypeScript / pure Rust modules with zero UI or network dependencies.
   - Run full host-side property suites (`g++ -Wall -Wextra`, `node --experimental-strip-types --test`, `cargo test`) on every change before compiling target binaries or deploying.
2. **Turn Repeated Human Mistakes Into Executable AST / Source Guards**:
   - If a bug class can crash production silently (e.g., React hooks placed after an early `return`, opaque white theme highlight obscuring white dialog text, legacy unstyled widgets creeping back in), write a deterministic AST or source-invariant test that fails CI immediately.
3. **Always Split Origin vs. Edge Measurements When Debugging Latency**:
   - Measure **both** `https://domain` (through CDN/tunnel) AND `http://127.0.0.1:<port>` (directly on origin). This instantly separates network/CDN/tunnel latency from SQL/CPU bottlenecks.
   - Inspect live evidence before guessing: `cf-cache-status`, `pg_stat_user_tables` (`seq_scan` vs `idx_scan`), `docker stats --no-stream`, and exact `curl -D -` headers.
4. **Never Ship Unverified Deploys or Clobber Persistent Server Assets**:
   - Every deploy ends with live endpoint probes (`HTTP 200`, headers, health JSON, SHA-256) and zero leftover temporary test accounts.
   - Protect co-located server assets (e.g., Switch OTA binaries under `web-dist/downloads/`) with explicit `rsync --exclude` rules and verify they survive every frontend sync.

## Progressive Reference Map

- **Property-Based Tests & TypeScript AST Invariants**: [references/property-and-ast-guards.md](./references/property-and-ast-guards.md)
  - Full-`src/` TypeScript AST Rules-of-Hooks checker, zero-dependency Node native TS tests, C++ host stress tests (500-round `deletionPool` re-entrancy simulation), Rust RFC test vectors
- **Production Debugging & Bottleneck Triage Playbook**: [references/production-debugging-playbook.md](./references/production-debugging-playbook.md)
  - 60-second production triage commands (origin vs. edge TTFB, `cf-cache-status`, PG `seq_scan` audit, Docker memory & PG runtime `SHOW`, real-IP/session auditing, safe transactional DB cleanup)
- **Safe Release, Submodule Patching & Signed OTA Playbook**: [references/safe-release-and-ota.md](./references/safe-release-and-ota.md)
  - Submodule + idempotent patch workflow, `rsync --delete --exclude` guardrails, zero-downtime Caddy reload, Ed25519 signed OTA release & verification checklist, secret hygiene gates
