---
name: media-streaming-resilience
description: >-
  Cross-platform video playback reliability, self-healing failover, HLS ad stripping,
  and console/TV native playback optimization (Web HTML5/HLS.js, Nintendo Switch libmpv + Deko3D + Borealis,
  and Android TV Media3 + FFmpeg). Use when building resilient streaming players, fixing black screens,
  stalls, EOF auto-next hangs, memory/VRAM leaks during rapid navigation, or custom Range streaming.
---

# Media Streaming Resilience

Apply this skill when engineering video playback pipelines, native console/TV media apps, or stream proxy/failover subsystems where smooth recovery and zero crashes under hostile network or hardware constraints are mandatory.

## Core Reliability Principles

1. **Detect Real Playback Failure—Not Just Error Events**:
   - Many broken streams emit zero `video.onerror` events (e.g., audio-only black screen caused by unsupported HEVC/10-bit profiles, or infinite buffering stalls).
   - Monitor decoded frames / `videoWidth` (3.5s audio-only black-screen detector) and playback time progression (15s stall watchdog) to trigger automatic multi-tier failover: downgrade quality -> switch alternate source -> fallback route.
2. **Respect User Intent via Explicit State-Machine Invariants**:
   - **Auto-play vs. User Pause**: Auto-resume on buffer readiness ONLY when `!userPaused && isPaused && !isEnded && !isUserSeeking`. Never override an explicit pause.
   - **Manual Subtitle Disable**: Once a user turns subtitles off (`subtitleUserDisabled = true`), asynchronous online subtitle fetches MUST NOT silently re-enable subtitles.
   - **Watch History Hygiene**: Enforce an effective watch threshold (e.g., `>= 8s`) before recording history, and treat `>= 92%` completion as finished.
3. **Never Gate Episode Auto-Next on a Single Optional Field**:
   - Resolve the next episode locally from the sorted episode list first (handling cross-season jumps and isolating `season == 0` specials), falling back to server-provided `nextItemId` only when missing—and reject self-referential IDs.
   - Under `libmpv` with `keep-open=yes`, EOF automatically forces `pause=yes`; always explicitly send `pause=0` when switching streams so the next episode starts playing immediately instead of freezing on frame 0.
4. **Prevent Memory/VRAM Leaks & Use-After-Free on Constrained Hardware**:
   - On Nintendo Switch (Deko3D + Borealis), cancel in-flight tab HTTP requests via `weak_ptr` tokens + generation checks, immediately release GPU textures for detached view subtrees before destruction, and fix upstream `deletionPool` re-entrant iteration bugs.
   - Use bounded double-buffered async HTTP Range prefetching (`2 MiB` blocks, ~4 MiB total RAM) for cloud MP4 fallback streams so seeking is snappy without exhausting console memory.

## Progressive Reference Map

- **Web Player Self-Healing, HLS Ad Stripping & Subtitle State Machines**: [references/web-player-self-healing.md](./references/web-player-self-healing.md)
  - 3-tier stall/black-screen failover, HLS `#EXT-X-DISCONTINUITY` ad-block stripping with safety guards, persisted player prefs, next-episode background prefetch
- **Native Switch (Deko3D / Borealis / libmpv) & Android TV (Media3) Engineering**: [references/native-switch-tv-playback.md](./references/native-switch-tv-playback.md)
  - Borealis `deletionPool` iterator invalidation & UAF fix, Deko3D triple-buffering & external mpv sync, `QuarkRangeStream` async double-buffering, Switch 1080p/AV1 hardware guard, Android TV Media3 + Jellyfin FFmpeg audio decoder
