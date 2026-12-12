# Web Player Self-Healing, HLS Ad Stripping & State Invariants

## 1. Multi-Tier Playback Watchdog & Failover

Never assume `<video>` error events catch every broken stream. Combine three orthogonal detectors:

1. **Black-Screen / Audio-Only Detector (~3.5s)**:
   - If playback time advances (`currentTime > 0`) while `video.videoWidth === 0` or decoded video frames stay flat for ~3.5s (common when a browser receives unsupported HEVC/10-bit or corrupted mux), flag the current tier/source as unplayable on this device and trigger automatic failover.
2. **Stall / Buffering Watchdog (15s)**:
   - Track last observed `currentTime` while `!paused && !seeking`. If time fails to advance for 15s despite active buffering, escalate through 3 failover levels:
     - **Tier 1**: Re-seek micro-nudge or reload current HLS level / lower quality rung.
     - **Tier 2**: Switch to next healthy candidate source from ranked source pool (preferring higher resolution + lower measured latency).
     - **Tier 3**: Fall back to proxy/alternate channel or surface one-click source switcher + "Report broken source" blacklist action.
3. **Device Codec Guard (Server + Client)**:
   - Down-rank or strip 4K / AV1 / incompatible HDR streams for constrained clients (e.g., Nintendo Switch hardware decoder guard caps to 1080p H.264/H.265).

## 2. Safe HLS Ad-Block Stripping (`clean-m3u8`)

Many third-party HLS VOD playlists splice mid-roll ads behind `#EXT-X-DISCONTINUITY` boundaries:
- Parse master playlists recursively and resolve relative segment URIs against the upstream CDN base URL so the player fetches `.ts` chunks **directly from the CDN** (zero media bytes proxied through your server).
- Detect spliced ad blocks via discontinuity segments whose duration pattern, host/path prefix, or sequence breaks away from the main content series.
- **Critical Safety Guard**: Never strip segments if the remaining content ratio falls below a strict safety threshold—legitimate multi-part / chaptered playlists also use `#EXT-X-DISCONTINUITY`. Always cache cleaned manifests (`clean_m3u8_cache`, 5-min TTL, bounded bytes) and cover both spliced-ad and legitimate-discontinuity playlists with unit tests.

## 3. Player State-Machine Invariants

Keep all player policy decisions in pure TypeScript modules (`playerPrefs.ts`, `playbackHealth.ts`) separate from React effects:

- **Persisted & Sanitized Preferences**:
  - Persist `volume`, `muted`, `playbackRate`, `aspectMode` (`contain | cover | 16:9`), `autoNext`, `skipIntroSec`, and subtitle styling (`fontSize`, `color`, `bg`, `position`, `offsetSec`) in `localStorage`.
  - Always sanitize on load with numeric clamps (`volume: [0, 1]`, `playbackRate: [0.5, 2.0]`, `subOffsetSec: [-30, 30]`, `skipIntroSec: [0, 180]`) and strict enum allowlists so corrupt storage never breaks playback.
- **Manual Subtitle Disable Invariant**:
  ```ts
  export function shouldAutoEnableSubtitle(p: {
    userDisabled: boolean;
    activeSubId: string | null;
    hasQuarkSub: boolean;
  }): boolean {
    return !p.userDisabled && !p.activeSubId && p.hasQuarkSub;
  }
  ```
  Prevents async online subtitle responses from overriding a user who explicitly clicked "Turn off subtitles".
- **Auto-Skip Intro & Pre-EOF Next Episode**:
  - `shouldAutoSkipIntro` triggers **only** when `enabled && isEpisodic && !alreadySkipped && currentSec < 15 && durationSec > skipIntroSec * 2`—never on movies and never when resuming mid-episode.
  - Background-prefetch the next episode's playback plan ~10 seconds into playback (cached server-side in `resolved_plan_cache` with 180s TTL), and display a non-intrusive "Next Episode" countdown overlay when `remaining <= 20s`.
- **SRT / ASS -> WebVTT Conversion**:
  - Convert cloud-drive `.srt` / `.ass` subtitles server-side to clean WebVTT (stripping ASS style override tags like `{\pos(...)}` and normalizing timestamps), cached in a bounded byte-weighted `subtitle_cache` (`8 MiB`, 6h TTL).
