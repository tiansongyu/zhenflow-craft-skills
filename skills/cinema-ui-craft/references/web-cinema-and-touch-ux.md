# Web Cinema, Mobile Touch & In-Car UI Patterns

## 1. OLED Dark Cinema Token System

Use a restrained dark palette that lets artwork carry color while keeping chrome calm and legible:

```css
:root {
  --cinema-bg: #08090C;              /* Near-OLED black canvas */
  --cinema-surface: #141720;         /* Card & panel elevation */
  --cinema-glass: rgba(20, 23, 32, 0.78);
  --cinema-glass-strong: rgba(14, 17, 25, 0.90);
  --cinema-text-primary: #F8FAFC;
  --cinema-text-secondary: #94A3B8;
  --cinema-accent: #6E8EFB;          /* Primary interactive accent */
  --cinema-highspeed: #34D399;       /* Secondary semantic badge (e.g. direct high-speed channel) */
}
```

### Typography & Motion Guardrails
- **Zero-blocking system font stack**: `-apple-system, BlinkMacSystemFont, "SF Pro Display", "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", "Noto Sans CJK SC", "Segoe UI", sans-serif`. Avoid external `<link>` to Google Fonts when serving mainland China or latency-sensitive networks.
- **Numeric alignment**: Always apply `font-variant-numeric: tabular-nums` to timestamps, countdowns, bitrate/QoE readouts, and admin KPI tables so numbers never jitter frame-to-frame.
- **Reduced motion**: Always wrap hover scale lifts (`scale(1.035)`) and Hero Ken Burns (`scale(1.01) -> scale(1.075)` over `9s`) inside `@media (prefers-reduced-motion: reduce)` fallbacks.
- **Safe areas & touch ergonomics**:
  - Set `min-height: 100dvh` (not `100vh`) to handle mobile browser address bars.
  - Set `touch-action: manipulation` on `button, a` to eliminate 300ms double-tap zoom delay.
  - Apply `padding-left/right/bottom: env(safe-area-inset-*, 0px)` on both root body and fullscreen player containers.

## 2. Touch vs. Mouse Dual-Mode Player Controls (Eliminating Synthetic `mousemove` Bugs)

### The Classic Bug
On mobile/tablet browsers, tapping the video surface fires `touchstart -> touchend`, and **immediately synthesizes a compatibility `mousemove` event**. If your container binds `onMouseMove={() => showControls()}` while your tap handler waits ~240ms to distinguish single-tap from double-tap:
1. Synthetic `mousemove` sets `controlsVisible = true` on finger-up;
2. 240ms later, the single-tap callback reads `controlsVisible === true` and flips it right back to `false`!
Result: **Controls flash briefly while touching, then vanish the moment the finger lifts.**

### The Clean Architecture
Extract pure decision helpers and branch strictly on `PointerEvent.pointerType`:

```ts
export const TOUCH_MOUSE_SYNTHESIS_GUARD_MS = 800;

export function shouldRevealControlsOnPointerMove(params: {
  pointerType: string;
  nowMs: number;
  lastTouchMs: number;
}): boolean {
  if (params.pointerType !== 'mouse') return false;
  return params.nowMs - params.lastTouchMs >= TOUCH_MOUSE_SYNTHESIS_GUARD_MS;
}

export function shouldAutoHideControls(params: {
  inputMode: 'mouse' | 'touch';
  isPlaying: boolean;
  drawerOpen: boolean;
}): boolean {
  if (params.inputMode === 'touch') return false; // Touch stays visible until tapped again
  return params.isPlaying && !params.drawerOpen;
}

export function nextControlsVisibilityOnTouchTap(params: {
  controlsVisible: boolean;
  hasOpenPopover: boolean;
}): { controlsVisible: boolean; closePopovers: boolean } {
  if (params.hasOpenPopover) {
    return { controlsVisible: true, closePopovers: true };
  }
  return { controlsVisible: !params.controlsVisible, closePopovers: false };
}
```

**Interaction rules**:
- **Touch**: Tap video surface -> show controls persistently (cancel any hide timer); interacting with play/pause, volume, progress bar, or fullscreen keeps controls visible; tapping empty video surface again hides them. Preserve double-tap left/right (`±10s`), double-tap center (play/pause), long-press (`2.0x`), and horizontal swipe seek.
- **Mouse**: Moving real mouse reveals controls and arms an auto-hide timer while playing (paused or open drawer keeps controls visible).

## 3. Native + Web Fullscreen Player CSS

Handle both standard Fullscreen API and iOS/mobile CSS-fallback web fullscreen uniformly:

```css
.player-shell:fullscreen,
.player-shell:-webkit-full-screen,
.player-shell.web-fullscreen {
  width: 100vw !important;
  height: 100dvh !important;
  max-width: none !important;
  max-height: none !important;
  aspect-ratio: auto !important;
  border: 0 !important;
  border-radius: 0 !important;
  background: #000 !important;
  display: flex !important;
  align-items: center !important;
  justify-content: center !important;
}
```

## 4. Compact Multi-Facet Filter Dock & Taxonomy Design

When presenting rich catalog filters (Category × Region × Genre × Year × Sort) without pushing posters off the first screen:
- **Collapse controls into a single frosted dock (~130px total height)** that scrolls away naturally with the poster grid:
  - Row 1: Primary category tabs on the left + inline compact pills (`Sort`, `Year`, `Reset`) on the right—do not allocate dedicated rows for Sort/Year.
  - Row 2 & Row 3: Category-specific Region and Genre single-line horizontal rails.
- **Category-aware compatibility**: Switching categories keeps the selected Region if valid in the new category (e.g., `Anime · Japan -> Series · Japan`), and automatically resets incompatible Region/Genre filters + resets pagination to page 1.
- **Data-backed labels**: Never expose filter tags that yield 0 items in the backing taxonomy; map friendly UI labels (e.g., `日常休闲`) to verified upstream tags (`日常`).
- **Delete dead toggles**: If a filter (such as "playable only" when on-demand resolution makes all titles playable) confuses users or filters poorly, remove it completely.

## 5. Resilient Artwork & Zero-Jank Media Cards

- Route external posters through a resizing WebP proxy (`?w=360&fmt=webp` for portrait cards, `?w=640&fmt=webp` for landscape cards).
- Implement a **3-tier artwork fallback**: WebP thumbnail -> original URL -> deterministic gradient typographic poster card (title + year), so broken upstream CDNs never leave ugly broken-image icons.
- Use `scroll-snap-type: x proximity` with hidden or hairline scrollbars on horizontal shelves.

## 6. In-Car / Touch-First Mode Ergonomics

- Minimum touch target `>= 56px × 56px` with generous spacing to survive vehicle vibration.
- Strip secondary navigation clutter down to 3–4 giant actions (Continue Watching, Search, Library, Player).
- Auto-dim ambient UI chrome during playback; keep play/pause, episode skip, and exit reachable in one tap.
