# Production Debugging & Bottleneck Triage Playbook

## 1. Separate Edge/Tunnel Latency From Origin Latency

Always measure both layers before optimizing:

```bash
# Public edge (Cloudflare + Tunnel + Caddy + Backend)
for i in 1 2 3; do
  curl -sS -o /dev/null -w "edge #$i: %{http_code} ttfb=%{time_starttransfer}s total=%{time_total}s\n" \
    https://your-domain.example/api/v1/home
done

# Directly on the origin host (Caddy + Backend only)
ssh <origin-host> 'for i in 1 2 3; do
  curl -sS -o /dev/null -w "origin #$i: %{http_code} ttfb=%{time_starttransfer}s total=%{time_total}s\n" \
    http://127.0.0.1:8090/api/v1/home
done'
```

- If `origin` is `3ms` and `edge` is `1.5s`, the bottleneck is DNS/TLS/tunnel/edge routing—not your database.
- If `origin` is `> 200ms`, profile SQL queries, missing caches, or blocking work on the server.

## 2. Catch Silent CDN Cache Misses (`cf-cache-status`)

Inspect response headers on static bundles AND dynamic media/image proxies with two consecutive requests:

```bash
curl -sSI "https://your-domain.example/api/v1/media/image-proxy?url=..." \
  | grep -iE "HTTP/|cf-cache-status|cache-control|content-encoding|age:"
```

Red flags to catch immediately:
- `cf-cache-status: DYNAMIC` on an image proxy returning `Cache-Control: public, max-age=604800, immutable` -> missing Cloudflare Cache Rule.
- `content-encoding: gzip` on JPEG/WebP/`.nro` binary routes -> proxy wasting CPU trying to compress already-compressed bytes.
- Missing `immutable` on `/assets/*` or missing `no-cache` on `/` -> slow repeat loads or stale HTML after deploy.

## 3. Audit PostgreSQL Sequential Scans & Hot Working Set

Run a single 1-second diagnostic against live Postgres:

```sql
SELECT relname,
       pg_size_pretty(pg_total_relation_size(relid)) AS total_size,
       n_live_tup,
       seq_scan,
       idx_scan
FROM pg_stat_user_tables
ORDER BY pg_total_relation_size(relid) DESC
LIMIT 12;
```

What to look for:
- High `seq_scan` on tables like `media` or `media_sources` -> inspect code for `SELECT COUNT(*)` or background/bootstrap helpers accidentally invoked inside request handlers!
- Compare sum of hot table sizes against `SHOW shared_buffers;`: if hot data is `< 100 MB` and `shared_buffers` is `192 MB`, the database runs almost entirely from RAM.
- Check live runtime settings directly (never assume compose flags took effect until verified):
  ```sql
  SHOW shared_buffers; SHOW effective_cache_size; SHOW max_connections; SHOW random_page_cost;
  ```

## 4. Container Headroom, Kernel & Tunnel Health Check

```bash
ssh <origin-host> "
  nproc && free -h && df -h /
  docker stats --no-stream --format 'table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.MemPerc}}'
  sysctl net.core.somaxconn net.ipv4.tcp_congestion_control net.core.default_qdisc vm.swappiness
  systemctl status cloudflared --no-pager | head -n 15
"
```

Watch for:
- `Mem % > 80%` on Caddy or API server under modest load -> risk of OOM kill during traffic spikes or concurrent image transcodes.
- `tcp_congestion_control = cubic` on Linux >= 4.9 -> switch to `bbr` + `fq`.
- Frequent `context canceled` / `http2: stream closed` bursts in `cloudflared` logs -> check upstream timeouts and `keepAliveConnections`.

## 5. Safe Production End-to-End Verification Without Polluting Data

When verifying auth, session deduplication, or SMS flows against production:
1. Prefer a dedicated temporary test account (`tmp_verify_$$`) or the user's explicitly approved test phone number.
2. Verify both HTTP behavior (cookies, headers, status codes) AND database state (`user_sessions`, `device_fingerprint`, `ip_address`).
3. Always `DELETE` temporary test users immediately in the same script and remove `/tmp/*.cookies` jars.
4. When cleaning historical production rows (e.g., deduplicating old sessions), wrap all `UPDATE` statements in an explicit `BEGIN; ... COMMIT;` transaction, explicitly whitelist currently active session IDs (`NOT IN (...)`), and print the post-cleanup table immediately to verify zero accidental logouts.
