# Auth, Session Deduplication, Online Presence & Security

## 1. Persistent Device Fingerprint Cookie (`zf_device_id`) & Zero-Ghost Sessions

### Problem
If every login unconditionally executes `INSERT INTO user_sessions`, re-logging in from the same browser or re-pairing the same console leaves 365-day unrevoked ghost sessions—inflating device counts in admin portals.

### Solution
1. Add `device_fingerprint TEXT` to `user_sessions` with a partial active index:
   ```sql
   CREATE INDEX IF NOT EXISTS idx_user_sessions_user_device_fp_active
       ON user_sessions (user_id, device_fingerprint)
       WHERE revoked_at IS NULL AND device_fingerprint IS NOT NULL;
   ```
2. Issue a 2-year `HttpOnly; SameSite=Lax; Path=/` cookie `zf_device_id` on register, login, and refresh. **Never clear `zf_device_id` on logout.**
3. Inside the login transaction, before inserting the new session, revoke matching active sessions for that `user_id` and return their IDs:
   - Session matching the incoming `zf_refresh_token` cookie hash;
   - Any active session with the same `(user_id, device_fingerprint)`;
   - For non-web clients (console/TV/desktop) without a cookie jar, any active session with the same `(user_id, device_type, device_name)`.
4. After `tx.commit()`, call `state.auth_cache.invalidate(&(user.id, old_sid))` for every revoked session ID.
5. On `/auth/refresh`, backfill `device_fingerprint = COALESCE(device_fingerprint, $new_id)` and `ip_address = COALESCE($ip, ip_address)` so pre-existing sessions seamlessly migrate.

## 2. Friendly Device Names & True Client IP Behind Cloudflare

- **Avoid storing truncated raw User-Agents** (e.g., `Mozilla/5.0 (Macintosh; Intel Mac OS X...`):
  - If client-sent `device_name` looks like a UA string (possibly truncated at 64 chars by the frontend), prefer the untruncated HTTP `User-Agent` header to parse concise labels (`macOS · Chrome`, `iPhone · Safari`, `iPad · Safari`, `Windows · Edge`).
  - Preserve explicit app/console names like `Nintendo Switch` verbatim; infer `device_type = "switch"` from QR pairing names containing `"switch"` instead of hardcoding `"android_tv"`.
- **Real IP header precedence**:
  ```
  cf-connecting-ip -> true-client-ip -> first(x-forwarded-for) -> x-real-ip
  ```
  Without prioritizing `cf-connecting-ip`, Docker + Cloudflare Tunnel records the Docker bridge IP (`172.x.0.1`) for every user.

## 3. 60s Auth Cache + Throttled Real-Time Online Presence

Distinguish three metrics clearly in admin analytics (never conflate 365-day valid tokens with "currently online"):
- **Online Now (`15m` window)**: `revoked_at IS NULL AND expires_at > now() AND last_used_at >= now() - interval '15 minutes'` (`COUNT(DISTINCT user_id)` for online users, `COUNT(*)` for online devices).
- **24h DAU**: `COUNT(DISTINCT user_id)` where `last_used_at >= now() - interval '24 hours'`.
- **Valid Login Credentials**: `revoked_at IS NULL AND expires_at > now()`.

To keep `last_used_at` fresh without hammering PostgreSQL on every API call:
- Set `auth_cache` TTL to **`60s`** (with active invalidation on logout, admin revoke, disable, password reset).
- Keep a separate `session_touch_cache: Cache<Uuid, ()>` (`TTL = 60s`). On each authenticated request:
  ```rust
  if state.session_touch_cache.get(&session_id).await.is_none() {
      state.session_touch_cache.insert(session_id, ()).await;
      tokio::spawn(async move {
          let _ = sqlx::query(
              "UPDATE user_sessions SET last_used_at = now() WHERE id = $1 AND revoked_at IS NULL"
          ).bind(session_id).execute(&db).await;
      });
  }
  ```
Result: At most 1 asynchronous heartbeat write per active session per minute, zero request-path latency added.

## 4. Zero-SDK Pure-Rust Cloud API Signing & Paid-API Cost Protection

When integrating cloud APIs (such as Aliyun OpenAPI V3 `ACS3-HMAC-SHA256` for SMS OTP):
- Implement RFC 2104 HMAC-SHA256 + RFC 3986 percent-encoding directly in ~80 lines of pure Rust (zero heavy SDK dependencies, deterministic RFC 4231 test vectors).
- Validate upstream semantic success explicitly (e.g., verify `Code == "OK" && Model.VerifyResult == "PASS"`, not merely HTTP 200).
- Wrap every paid endpoint with a 5-layer in-memory rate limiter (`SmsRateLimiter`):
  1. Per-phone cooldown (`60s`)
  2. Per-phone daily cap (`10 / 24h`)
  3. Per-IP hourly cap (`20 / 1h`)
  4. **Global daily circuit breaker** (env-configurable, e.g. `50 / 24h`—hard cap against SMS bombing bill shock)
  5. Verification brute-force lock (`8` consecutive failures -> lockout)
  - Roll back quota counters if the upstream API fails due to transient network error (never roll back on rate-limit errors).

## 5. Secrets & SSRF Hardening

- **Secrets via mounted files only (`*_FILE`)**: Read DB URLs, JWT secrets, AES-GCM master keys, and cloud AK/SK from Docker secret files (`chmod 600` on host). Never put credentials in compose YAML, `.env` tracked by git, or image layers.
- **Per-user AAD encryption**: Encrypt third-party cloud tokens with AES-256-GCM binding `user_id` as AAD so ciphertext cannot be transplanted across users.
- **SSRF-safe redirect policies**: On every outbound proxy client (`image_http`, `subtitle_http`), attach a custom `reqwest::redirect::Policy` that re-validates every redirect hop against the domain allowlist and blocks private/loopback/metadata IP ranges (`127.0.0.0/8`, `10.0.0.0/8`, `169.254.169.254`, `::1`).
- **Exact CORS origin checks**: Parse `Origin` with `Url::parse` and compare exact `host_str()`, rejecting prefix spoofs like `http://1.2.3.4.evil.com` or URLs containing userinfo.
