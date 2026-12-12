# Safe Release, Submodule Patching & Signed OTA Playbook

## 1. Zero-Clobber Frontend Deploys (`rsync --exclude`)

When a static web root (`/srv/www` / `web-dist/`) also hosts persistent downloadable artifacts (such as console OTA binaries under `downloads/ota/`):

```bash
# 1. Run all property + AST tests and strict TypeScript production build first
node --experimental-strip-types --test tests/*.prop.test.ts
npm run build

# 2. ALWAYS exclude persistent subdirectories when using --delete
rsync -avz --delete --exclude='downloads' dist/ <host>:/path/to/web-dist/

# 3. Verify both new web bundle AND untouched persistent assets return HTTP 200
curl -fsSI https://your-domain.example/ | head -n 6
curl -fsS  https://your-domain.example/downloads/ota/latest.json | head -c 160
```

## 2. Rolling Backend Docker Deploys & Hot Proxy Reloads

```bash
# 1. Test + zero-warning release compile
cargo test -p <server-crate> --lib
cargo build --release -p <server-crate>

# 2. Build slim runtime image and stream over SSH
docker build -f deploy/Dockerfile.runtime -t <server-image>:latest .
docker save <server-image>:latest | gzip | ssh <host> "
  gunzip | docker load &&
  cd /path/to/deploy &&
  docker compose -f compose.yaml up -d <server-service>
"

# 3. Important: Updating a bind-mounted Caddyfile does NOT recreate the Caddy container!
# Always trigger an explicit zero-downtime reload after syncing Caddyfile:
ssh <host> "docker exec <caddy-container> caddy reload --config /etc/caddy/Caddyfile"
```

## 3. Submodule + Idempotent Patch vs. Fork Decision Rule

Prefer **pinning an upstream git submodule commit + keeping a repository patch file** over maintaining a separate fork when:
- Total changes stay concise (`< ~500 lines` across `< 15 files`);
- Changes are mostly stability bugfixes or hardware tuning rather than public API rewrites;
- Only 1 project consumes the patched dependency.

In your build script:
- Apply the patch idempotently (`git apply --check patch` -> apply; else verify `git apply --reverse --check patch` succeeds).
- **Fail fast on mismatch**: If neither forward nor reverse check passes, exit non-zero immediately instead of printing a warning and silently building an unpatched binary.
- Keep the working submodule diff byte-identical to the committed patch file (`diff -u <(git -C library/foo diff) patches/foo.patch`).

## 4. Signed Console OTA & Silent Startup Checks

- **Cryptographic Integrity**: Sign every release binary's SHA-256 + version + byte size with an offline **Ed25519** private key; embed only the public key in the client binary.
- **Silent Startup Check**: On app launch, fetch only the tiny signed JSON manifest (`~4 KB`) asynchronously in the background. Enter the app immediately—never block launch with an engineering progress modal when already up to date. Present an upgrade card only when `UpdateAvailable` is verified, and expose a manual "Check for Updates" entry in Settings.
- **Post-Publish Verification**: After uploading the binary and `latest.json`, confirm:
  1. `latest.json` parses cleanly and advertises the exact new version, byte size, and SHA-256;
  2. `curl -sSI` on the binary URL returns `HTTP/2 200` with matching `Content-Length` (and no proxy compression mangling).

## 5. Pre-Commit Secret Hygiene Gate

Before pushing any code or skill repository to GitHub, run a leak check across the working tree and staged diffs:
```bash
git grep -nE '(LTAI[A-Za-z0-9]{12,}|AKIA[0-9A-Z]{16}|BEGIN (RSA |EC |OPENSSH )?PRIVATE KEY|ghp_[A-Za-z0-9]{20,})' || echo "CLEAN"
```
Never store real API keys, production passwords, private IPs, or personal phone numbers in repositories.
