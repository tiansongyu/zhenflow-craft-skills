---
name: rust-edge-backend-craft
description: >-
  High-efficiency Rust (Axum + SQLx + Moka) + PostgreSQL 18 + Caddy + Cloudflare Tunnel
  backend engineering and resource tuning patterns for modest VPS hardware (e.g., 2 vCPU / 1.6-4 GB RAM).
  Use when designing low-latency caching, single-flight coalescing, session/device deduplication,
  zero-SDK HMAC API signing, rate limiting, or optimizing container memory and edge CDN caching.
---

# Rust Edge Backend Craft

Apply this skill when building or tuning a Rust web backend + PostgreSQL + reverse proxy + Cloudflare edge stack to sustain hundreds of concurrent users on minimal cloud resources.

## Architectural Rules of Thumb

1. **Split Public & Private State Before Caching**:
   - Never cache raw personalized API responses globally, and never skip caching public shelves just because cards contain a user-specific flag (e.g., `watchlist_status`).
   - Cache the heavy public dataset hydrated with `Uuid::nil()` using single-flight `moka::future::Cache::try_get_with`, then overlay the lightweight per-user map in memory. Anonymous traffic hits **0 SQL**; authenticated traffic cuts SQL queries in half.
2. **Eliminate Hidden Startup Checks From Hot Request Paths**:
   - Guard one-time seed/migration/cleanup helpers (`ensure_seeded_catalog`) behind a process-wide `AtomicBool` (set after first DB confirmation). Calling `SELECT COUNT(*)` or table cleanups on every request creates silent full-table `seq_scan` pressure under load.
3. **Bound Everything That Allocates Memory or CPU**:
   - Every in-memory cache must have an explicit capacity or byte weigher (`image_cache`, `subtitle_cache`, `clean_m3u8_cache`, `json_cache`).
   - Wrap CPU-heavy blocking tasks (image WebP transcoding, Argon2 hashing) in `tokio::task::spawn_blocking` AND gate concurrent image transcodes with a `tokio::sync::Semaphore` plus single-flight coalescing.
   - Configure every `reqwest::Client` (including auxiliary image/subtitle clients) with explicit `connect_timeout`, `timeout`, `tcp_nodelay(true)`, `pool_max_idle_per_host`, and `pool_idle_timeout`.
4. **Never Double-Compress & Always Offload Static/Image Bytes to the Edge**:
   - Compress JSON/text **once** at the outer proxy (Caddy `encode zstd gzip`), not in both Axum `CompressionLayer` and Caddy.
   - Explicitly bypass compression on binary media/image/OTA routes (`/api/v1/media/image-proxy`, `/downloads/*`, streaming proxies).
   - Verify `cf-cache-status` on image proxy routes: Cloudflare treats extensionless query URLs as `DYNAMIC` by default until you add an explicit Cache Rule.
5. **Keep Sessions Clean, Deduplicated & Cost-Protected**:
   - Issue a persistent `HttpOnly` device fingerprint cookie (`zf_device_id`) that survives logout so re-login from the same browser atomically replaces its prior session instead of leaking 365-day ghost rows.
   - Cache auth lookups (`60s` TTL) with explicit invalidation on logout/revoke/disable, and throttle `last_used_at` heartbeats (`60s` TTL cache) so online-user analytics never create write amplification on `user_sessions`.
   - Protect paid third-party APIs (like SMS OTP) with multi-layer rate limiting (per-phone cooldown + daily cap + per-IP hourly cap + **global 24h circuit breaker** + verify brute-force lockout).

## Progressive Reference Map

- **Caching, Single-Flight & PostgreSQL 18 Tuning**: [references/caching-and-singleflight.md](./references/caching-and-singleflight.md)
  - Public/private split home cache, Moka byte-weighted single-flight image proxy, `AtomicBool` cold-check bypass, PG18 memory residency & container budget table
- **Auth, Device Deduplication, Real-Time Online & Security**: [references/auth-session-and-security.md](./references/auth-session-and-security.md)
  - `zf_device_id` cookie lifecycle, transactional session replacement, friendly UA parsing, `CF-Connecting-IP` extraction, throttled 15-min online tracking, pure-Rust RFC 2104 HMAC-SHA256 / ACS3 signing, SSRF redirect guards
- **Caddy, Cloudflare Edge Cache & Linux BBR Tuning**: [references/edge-caddy-cloudflare-bbr.md](./references/edge-caddy-cloudflare-bbr.md)
  - Production `Caddyfile` route split, immutable asset headers, Cloudflare Cache Rule recipe for `/api/v1/media/image-proxy`, kernel TCP BBR + `fq` + `cloudflared` tuning
