# Edge Layer: Caddy, Cloudflare CDN & Linux BBR Tuning

## 1. Production `Caddyfile` (Zero Double-Compression + Optimal Cache Headers)

Remove `tower_http::compression::CompressionLayer` from Axum and let Caddy compress JSON/static text once with `zstd` + `gzip`, while streaming binary routes raw:

```caddyfile
:8090 {
    # 1. Streaming video proxies: unbuffered, zero compression, exact Range/Content-Length
    handle /api/v1/playback/quark-* {
        reverse_proxy app-server:8080 {
            flush_interval -1
        }
    }

    # 2. Image proxy: already compressed WebP/JPEG, bypass Caddy encode
    handle /api/v1/media/image-proxy {
        reverse_proxy app-server:8080
    }

    # 3. Dynamic JSON APIs: single-pass zstd + gzip
    handle /api/* {
        encode zstd gzip
        reverse_proxy app-server:8080
    }

    # 4. OTA binaries / large downloads: raw passthrough preserves exact Content-Length for SHA-256 verification
    handle /downloads/* {
        root * /srv/www
        file_server
    }

    # 5. Content-hashed frontend bundles (Vite /assets/*): immutable 1-year cache
    handle /assets/* {
        header Cache-Control "public, max-age=31536000, immutable"
        encode zstd gzip
        root * /srv/www
        file_server
    }

    # 6. SPA shell (/index.html and client routes): always revalidate so deploys take effect immediately
    handle {
        header Cache-Control "no-cache"
        encode zstd gzip
        root * /srv/www
        try_files {path} /index.html
        file_server
    }
}
```

Reload without dropping connections:
```bash
docker exec <caddy-container> caddy reload --config /etc/caddy/Caddyfile
```

## 2. Unlocking Cloudflare Edge Cache for Extensionless Image Proxies

### Why It Misses by Default
Even when your origin returns `Cache-Control: public, max-age=604800, immutable`, Cloudflare only caches standard static file extensions by default. A proxy route like `/api/v1/media/image-proxy?url=...&w=360&fmt=webp` returns **`cf-cache-status: DYNAMIC`**—sending 100% of poster traffic back through your tunnel and origin VPS!

### 3-Step Cloudflare Cache Rule Fix
In Cloudflare Dashboard -> Zone -> **Caching -> Cache Rules -> Create rule**:
1. **Expression**: `URI Path` `starts with` `/api/v1/media/image-proxy`
2. **Cache eligibility**: `Eligible for cache`
3. **Edge TTL**: `Use cache-control header if present, bypass cache if not`
4. **Browser TTL**: `Respect origin TTL`

Verify with two consecutive `curl -sSI` calls:
- 1st request: `cf-cache-status: MISS`
- 2nd request: `cf-cache-status: HIT` (origin receives 0 requests, saving ~90% origin bandwidth and transcode CPU).

## 3. Linux Kernel TCP BBR + `fq` & `cloudflared` Tunnel Tuning

On Linux kernel >= 4.9 (verify `sysctl net.ipv4.tcp_available_congestion_control` includes `bbr`), persist to `/etc/sysctl.d/99-edge-tuning.conf`:

```ini
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
net.ipv4.tcp_fastopen = 3
net.core.somaxconn = 4096
```

Apply live without reboot:
```bash
sysctl -p /etc/sysctl.d/99-edge-tuning.conf
```

For `cloudflared` (`config.yml`):
- Keep `protocol: http2` in regions where ISP UDP/QUIC throttling is common.
- Increase `originRequest.keepAliveConnections` from `100` to `200`, set `noHappyEyeballs: true`, `connectTimeout: 10s`, `keepAliveTimeout: 90s`.
