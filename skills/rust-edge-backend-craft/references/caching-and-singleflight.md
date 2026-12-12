# Caching, Single-Flight & PostgreSQL 18 Tuning

## 1. Public/Private Split Home Cache (0 SQL for Guests)

When a home endpoint returns shared discovery shelves alongside user-specific `continue_watching`, `watchlist`, and per-card `watchlist_status`:

1. Define a shared `HomePublicBundle { hot_pool: Vec<MediaCard>, chart_sections: Vec<HomeSection> }` cached in `moka::future::Cache<String, HomePublicBundle>` (`TTL = 180s`).
2. Hydrate public cards with `Uuid::nil()` so `watchlist_status` is always `None` and safe to share across all users.
3. Build via `cache.try_get_with(key, async { ... })` so concurrent cache misses coalesce into **one** DB query batch (single-flight).
4. On authenticated requests, run `load_home_public_bundle` in `tokio::try_join!` alongside the 3 lightweight user queries (`continue_watching`, `user_watchlist`, `watch_history`), then:
   - Reuse cached `MediaCard` entries to populate the user's watchlist shelf first, querying DB only for the few missing IDs.
   - Overlay `card.watchlist_status = user_wl_map.get(&card.id).cloned()` in memory in microseconds.
5. Invalidate `home_public_cache.invalidate_all()` whenever background chart refresh completes.

**Observed impact**: Origin `/api/v1/home` (145 KB JSON) dropped to **2.1–3.3 ms TTFB**.

## 2. Single-Flight Byte-Weighted Image Proxy Cache

A resizing WebP image proxy can easily OOM or saturate CPU if 50 clients load the same poster simultaneously. Combine three defenses:

```rust
let image_cache = Cache::builder()
    .weigher(|_k: &String, v: &(String, Bytes)| -> u32 {
        v.1.len().clamp(1, u32::MAX as usize) as u32
    })
    .max_capacity(128 * 1024 * 1024) // Strict 128 MiB upper bound
    .time_to_live(Duration::from_secs(2 * 60 * 60))
    .build();
```

1. **Coalesce with `try_get_with`**: 50 concurrent misses for the same `(url, width, fmt)` trigger only **1** upstream HTTP fetch and **1** WebP transcode.
2. **Gate CPU/RAM bursts**: Wrap `tokio::task::spawn_blocking(transcode_proxy_image)` inside `state.image_transcode_slots.acquire().await` (`Semaphore::new(4)` on 2 vCPU).
3. **Never cache redirect branches**: Handle static fallbacks or temporary redirects *before* entering `image_cache.try_get_with(...)`.
4. **Always tune auxiliary HTTP clients**:
   ```rust
   reqwest::Client::builder()
       .connect_timeout(Duration::from_secs(5))
       .timeout(Duration::from_secs(10))
       .tcp_nodelay(true)
       .pool_max_idle_per_host(32)
       .pool_idle_timeout(Duration::from_secs(90))
   ```

## 3. Eliminate Per-Request Seed/Integrity Scans

If an endpoint calls an idempotent bootstrapper like `ensure_seeded_catalog(&state)`:
```rust
static CATALOG_SEEDED: AtomicBool = AtomicBool::new(false);

pub async fn ensure_seeded_catalog(state: &AppState) -> AppResult<()> {
    if CATALOG_SEEDED.load(Ordering::Acquire) {
        return Ok(());
    }
    // Perform DB check / seed once...
    CATALOG_SEEDED.store(true, Ordering::Release);
    Ok(())
}
```
Checking `pg_stat_user_tables` (`seq_scan`) immediately exposes hidden per-request table scans like this.

## 4. PostgreSQL 18 + Container Memory Budget (Low-RAM VPS)

First measure actual hot dataset size:
```sql
SELECT relname, pg_size_pretty(pg_total_relation_size(relid)), n_live_tup, seq_scan, idx_scan
FROM pg_stat_user_tables
ORDER BY pg_total_relation_size(relid) DESC LIMIT 12;
```

When the active working set is `< 150 MB`, set `shared_buffers` larger than the hot dataset so the entire database stays 100% RAM-resident with zero random disk reads:

| VPS Spec | Postgres `mem_limit` / `shared_buffers` / `max_connections` | Rust Server `mem_limit` / `image_cache` / DB Pool | Caddy `mem_limit` |
| --- | --- | --- | --- |
| **2 vCPU / 1.6–2 GiB** | `640m` / `192MB` (`shm_size: 256mb`) / `48` | `450m` / `128 MiB` / `max: 20, min: 3` | `128m` |
| **2 vCPU / 4 GiB** | `1.2g` / `512MB` (`shm_size: 512mb`) / `80` | `1g` / `256 MiB` / `max: 24, min: 4` | `256m` |
| **4 vCPU / 8 GiB** | `2g` / `1GB` (`shm_size: 1gb`) / `120` | `2g` / `512 MiB` / `max: 32, min: 4` | `256m` |

Always include these SSD-friendly PG flags:
- `-c random_page_cost=1.1` (stops planner from preferring sequential scans over index lookups on SSD)
- `-c checkpoint_completion_target=0.9` (smooths WAL flush spikes)
- `-c effective_cache_size=<~70% of PG mem_limit>`
- `-c work_mem=6MB` (keep conservative relative to `max_connections`)

## 5. Multi-Node Offloading Pattern

When operating a modest public entry VPS (`aliyun`) + a larger compute/storage worker VPS (`worker`):
- Keep auth, user state, small hot catalog, and edge routing on the low-latency public VPS.
- Offload heavy multi-site VOD indexing, scraping, and secondary Postgres full-text/PGroonga search onto the larger worker VPS behind a shared secret header (`VOD_EDGE_TOKEN`).
- Keep video streams **direct-to-client** (HLS CDN / signed cloud drive direct links) so media bandwidth never traverses the entry VPS.
