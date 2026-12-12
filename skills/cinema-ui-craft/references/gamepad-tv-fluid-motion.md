# Gamepad, Console (Switch) & Android TV 10-Foot UI Patterns

## 1. Unified Magic Morph Gliding Focus Ring

Instead of letting each widget draw a static boxy border that teleports abruptly across the screen, draw a **single top-level vector focus ring** (e.g., NanoVG overlay) driven by frame-rate-independent exponential damping:

```cpp
inline float clampDt(float dt) {
    return (dt > 0.0f) ? std::min(dt, 0.05f) : 0.0f;
}

// Frame-rate independent exponential damping (zero overshoot, silky at 60fps)
inline float expDamp(float current, float target, float speed, float dt) {
    float cdt = clampDt(dt);
    if (cdt <= 0.0f) return current;
    float alpha = 1.0f - std::exp(-speed * cdt);
    return current + (target - current) * alpha;
}
```

### Three Motion Modes (Preventing "Flying Ring" Fatigue)
1. **Short/Medium Hops (`dist <= 540px`)**: Smoothly interpolate `(x, y, w, h, radius)` at `speed ≈ 24.0` (~130ms settle).
2. **Long Cross-Screen Jumps or Tab Switches (`dist > 540px` or explicit `requestSoftEmerge()`)**: Teleport geometry immediately to target and perform a calm **in-place soft emerge** (`opacity: 0 -> 1`, `scale: 0.965 -> 1.0`). Never streak a giant white rectangle diagonally across half the screen.
3. **Settled Lock**: Once within `kSettleEpsilon (0.75px)`, snap and lock 1:1 to the focused view's live bounding box so scrolling lists and card hover lifts (`0 -> -5px`) have zero trailing ghost lag.
4. **Edge Bump Feedback**: When a directional press hits a navigation boundary, apply a subtle `±5px` directional impulse that decays exponentially (`speed ≈ 26.0`), giving tactile confirmation without breaking layout.

## 2. Shared Liquid Glass Capsule Nav Bar & 120ms Tab Debounce

When switching top-level tabs via shoulder buttons (`ZL / ZR`):
- Render a **single shared frosted-glass pill** behind the active tab label that slides smoothly and morphs width to the target tab immediately on press.
- **Debounce heavy page construction by 120ms**: Rapidly tapping `ZR` across 3 tabs glides the top capsule instantly without flashing or building intermediate pages; once input pauses for 120ms, construct the destination tab with a directional `±24px` slide + fade-in.

## 3. Silent Focus Sink & Anti-Focus-Steal Pattern

### The Async Focus Hijack Problem
When switching via `ZL / ZR` from content area A to an async-loading tab B:
- If you move focus to the top nav bar while B loads and then force focus down to B's first card when data arrives, the cursor visibly jumps up and slams back down—or worse, hijacks focus if the user intentionally pressed `↑` to navigate the top bar while waiting!

### The Solution
1. While tab B loads asynchronously, park focus on an invisible, borderless **`ZfFocusSink`** inside the content container (suppressing top-bar jump).
2. Track a generation counter (`tabGeneration_`) and whether focus is still on the sink (`focus == focusSink`).
3. When async data arrives: **only move focus to the first card if `tabGeneration_` still matches AND focus is still on `focusSink`** (or the user hasn't manually moved to the top bar). Otherwise, render content silently without stealing focus.

## 4. Horizontal Carousel Visibility Math (Never Let Focus Escape the Viewport)

### Framework Pitfall to Watch For
In UI frameworks like Borealis, `HScrollingFrame::setContentView()` marks the content container as `detached()` (just like internal scrollbars). Filtering child views with `!child->isDetached()` returns `nullptr`, silently disabling horizontal scrolling for every shelf! Always cache a direct pointer to the assigned content view.

### Clamped Center-Seeking Target Formula
Given viewport width $V$, total content width $C$, and focused item bounds $[L, R]$:

$$
\text{target} = \text{clamp}\!\left(\frac{L + R}{2} - \frac{V}{2},\; 0,\; \max(0, C - V)\right)
$$

This guarantees:
- Every selected card—from index `0` to `N-1`—stays 100% visible inside the viewport.
- Left and right ends flush cleanly to screen margins with zero dead black overhang.

## 5. Console & TV Input Ergonomics

- **QR + 6-Digit Pairing Code as Primary Login**: Display an H-level error-correction QR code alongside a large 6-character code (`ABCDEF`), polling every 2s. Keep controller username/password input as a secondary button.
- **Zero-Pain 10-Foot Search**: Pair a 6×6 `A-Z / 0-9` Pinyin initial keypad (hitting a backend `pinyin_abbr` index so 2 clicks like `KB` find《狂飙》) with two immediately clickable empty-state sections: **Recent Searches** (persisted locally, max 8 + one-click clear) and **Trending Searches** (reused from home charts).
- **Accelerated D-Pad Seek**: Pressing `← / →` repeatedly steps through `10s -> 30s -> 60s` with a floating translucent target-timestamp preview pill.
- **Pre-EOF Next Episode Pill & One-Click Skip Intro**: At `remaining <= 20s`, float a non-intrusive bottom-right pill (`Next: Ep X · Press A`). During opening credits, float a `+90s Skip Intro` pill (duration configurable `60s / 90s / 120s`).
- **Dynamic Sub-Filter Rebuilds Without Dangling Focus**: Before clearing and rebuilding dynamic Region/Genre filter chips when switching categories, explicitly move focus to a stable parent chip (`moveFocusOutOf(container, fallbackChip)`), then clear and reset horizontal scroll offset.

## 6. Theme & Dialog Contrast Traps

Always verify toolkit rendering source code for highlight fills:
- Borealis `View::drawHighlight()` uses `brls/highlight/background` RGB while overriding alpha with `highlightAlpha` (`1.0` at full focus). Setting `nvgRGBA(255, 255, 255, 16)` renders **opaque `#FFFFFF`**, completely obscuring white dialog text (`Cancel / Exit`).
- Fix: Set `brls/highlight/background` to deep graphite (`#202028`) paired with a crisp white outline border, and add an automated regression test forbidding near-white highlight backgrounds.
