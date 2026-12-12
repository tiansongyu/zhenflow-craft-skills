---
name: cinema-ui-craft
description: >-
  Multi-device cinema UI/UX engineering patterns distilled from a production cross-platform
  streaming system (Web, Mobile Touch, In-Car, Nintendo Switch, and Android TV). Use when
  designing or refining dark OLED media interfaces, pointer/touch dual-mode video controls,
  gamepad/D-Pad spatial navigation, fluid focus rings, or auditing user-facing friction.
---

# Cinema UI Craft

Apply this skill when building or auditing media, TV, console, mobile, or dark-mode glassmorphic interfaces where visual restraint, zero-latency perceived navigation, and input-device fidelity matter.

## Core Design Principles

1. **Zero Lies in UI Affordances**:
   - Every primary CTA must match its label verbatim. Never label a button "立即播放 / Play Now" if it only navigates to a detail page; separate "Play Now" (direct playback) from "Details".
   - Never render placebo settings toggles whose values are ignored by the runtime. Either wire every preference to live behavior or remove the toggle.
   - Footer/OSD shortcut hints must reflect actual bound keys—neither missing high-value shortcuts nor advertising dead ones.
2. **Perceived Zero-Latency Transitions (0ms First Paint)**:
   - Pass already-loaded card metadata (title, poster, backdrop, rating, year) via route state / activity constructor so detail screens render an instant hero skeleton at 0ms while episodes and sources hydrate asynchronously.
   - Use Stale-While-Revalidate local snapshots for home feeds so cold starts show real posters immediately and refresh silently in the background.
   - Never block first paint with external font CDNs (e.g., `fonts.googleapis.com`) in regions where they stall; use calibrated system font stacks.
3. **One Visual Language to the Last Millimeter**:
   - Eliminate default framework widgets (e.g., raw square `brls::Button` or unstyled native dialogs) from secondary screens, drawers, and modals. Unify border radius (`14px` cards, full-pill buttons), OLED deep black canvas (`#08090C`), and translucent glass surfaces.
   - Guard against framework theme traps: inspect whether the UI toolkit strips alpha channels on focus backgrounds before setting translucent white highlights (e.g., Borealis `brls/highlight/background` ignores alpha and paints opaque white, hiding white button text).
4. **Input-First Ergonomics Across Surfaces**:
   - **Touch vs. Mouse**: Never rely on `mousemove` for player control visibility on touchscreens (mobile browsers synthesize `mousemove` after `touchend`, fighting tap toggles). Branch strictly on `PointerEvent.pointerType`.
   - **Gamepad / TV Remote**: Default login to QR code + 6-digit short code (phone approves in 3s); demote on-screen password typing to a secondary option. Provide a 6×6 Pinyin initial keyboard + recent searches + hot tags on search screens.
   - **Silent Background Checks**: Never greet users with engineering health/update splash screens when no update exists; run lightweight manifest checks silently and surface UI only when action is required.

## Progressive Reference Map

Read only the reference matching your current task:

- **Web, Mobile Touch & Car Mode UI/UX**: [references/web-cinema-and-touch-ux.md](./references/web-cinema-and-touch-ux.md)
  - OLED dark tokens, frosted glass tiers, Ken Burns hero motion, `prefers-reduced-motion`
  - Touch-persistent vs. mouse-auto-hide player controls & synthetic `mousemove` debounce guard
  - Resilient image loading (WebP proxy + 3-tier fallback), fullscreen safe-area CSS, compact multi-facet filter docks
- **Gamepad, Switch & Android TV Fluid UI**: [references/gamepad-tv-fluid-motion.md](./references/gamepad-tv-fluid-motion.md)
  - Frame-rate-independent Magic Morph gliding cursor + cross-screen soft-emerge threshold + edge bump feedback
  - Shared liquid glass capsule nav bar, 120ms tab-switch debounce, silent focus sink anti-steal pattern
  - Horizontal carousel auto-centering math & detached content-view pitfalls

## Review Checklist Before Shipping Any UI Change

- [ ] No external blocking font requests in `index.html`.
- [ ] All "Play / Continue Watching" cards launch playback directly (with secondary access to details).
- [ ] Touch tap toggles player controls persistently; mouse hover auto-hides after inactivity.
- [ ] Focus/hover states preserve >= 4.5:1 text contrast on dark and light surfaces (especially confirm dialogs).
- [ ] Horizontal rails clamp scroll targets cleanly to `[0, contentWidth - viewportWidth]` so focused items never leave the viewport.
- [ ] All preferences persisted and sanitized with numeric bounds & enum validation.
