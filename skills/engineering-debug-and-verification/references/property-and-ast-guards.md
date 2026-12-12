# Property-Based Testing & Executable AST Guards

## 1. Full-Repo React Rules-of-Hooks AST Guard (Zero-Runtime Blank-Screen Prevention)

A single `useEffect` / `useMemo` / `useCallback` accidentally placed below an `if (loading) return <Spinner />;` compiles cleanly in TypeScript and crashes React at runtime (`Rendered more hooks than during the previous render`).

Embed an automated TypeScript AST test in your standard test suite using the `typescript` compiler API already in `devDependencies`:

```ts
import fs from 'node:fs';
import path from 'node:path';
import ts from 'typescript';
import test from 'node:test';
import assert from 'node:assert/strict';

function isHookCall(node: ts.Node): boolean {
  if (!ts.isCallExpression(node)) return false;
  const expr = node.expression;
  const name = ts.isIdentifier(expr)
    ? expr.text
    : ts.isPropertyAccessExpression(expr)
      ? expr.name.text
      : '';
  return /^use[A-Z0-9]/.test(name);
}

// Walk every React component body in src/:
// 1. Flag any hook called AFTER a top-level early `return` statement.
// 2. Flag any hook called inside `if`, `for`, `while`, `switch`, or conditional expressions.
```

Run natively with zero test-runner overhead (Node 22+):
```bash
node --experimental-strip-types --test tests/*.prop.test.ts
```

## 2. Host-Side C++ Property & Concurrency Stress Tests for Console Apps

Cross-compiling for Nintendo Switch takes 20–40 seconds and requires hardware or an emulator to run. Instead, design all non-rendering logic in platform-independent C++17 headers (`zf_cursor_motion.hpp`, `zf_spatial_nav.hpp`, `zf_preferences.hpp`, `zf_discover_taxonomy.hpp`, `zf_models.hpp`) and compile a single host test binary in < 1 second:

```bash
g++ -std=c++17 -O2 -Wall -Wextra \
  -Iclient/include -Ithird_party/nlohmann \
  -o /tmp/property_tests client/tests/property_tests.cpp && /tmp/property_tests
```

High-leverage invariants to assert in host tests:
1. **500-Round Re-Entrant `deletionPool` Simulation**: Simulate rapid `ZL/ZR` tab switches where deleting a parent pushes `ptrLock()`-held children back into `deletionPool`; assert **0 leaked nodes, 0 double-frees, 0 iterator invalidations**.
2. **10-Card Horizontal Scroll Visibility Proof**: For every index `i` in `0..9`, compute `target = computeHorizontalScrollTarget(...)` and assert `cardLeft(i) >= target && cardRight(i) <= target + viewportW` AND `0 <= target <= maxScroll`.
3. **Gliding Cursor Physics Bounds**: Assert short hops glide smoothly, hops `> kMaxGlideDistance` switch to soft-emerge (zero cross-screen streaking), and settled targets lock 1:1 with zero drift.
4. **Source-Level Regression Guards**: Scan client `.cpp`/`.hpp` files in the test binary to assert:
   - Zero legacy `brls::Button` widgets remain after visual unification;
   - `brls/highlight/background` is never set to near-white RGB (`>= 200, 200, 200`);
   - Every async tab API call passes a cancellable `weak_ptr` owner token.

## 3. Rust Pure-Unit & Cryptographic Vector Tests

Keep cryptographic signers, parsers, matchers, and rate limiters decoupled from `sqlx::PgPool` and live HTTP:
- Test custom `hmac_sha256` against official **RFC 4231** test vectors.
- Test rate limiters with injected `std::time::Instant` (no `sleep()` in tests!): verify cooldowns, rollback on transient error, brute-force lockout, and global daily circuit breaker in `< 1ms`.
- Test HLS ad-block stripping against **both** spliced-ad manifests and legitimate multi-part `#EXT-X-DISCONTINUITY` manifests.
- Test AES-GCM token encryption with **cross-user AAD tampering** to prove user A's ciphertext cannot decrypt under user B's AAD.
