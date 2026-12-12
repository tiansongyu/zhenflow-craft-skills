# Native Switch (Borealis / Deko3D / libmpv) & Android TV (Media3) Patterns

## 1. Eliminating Rapid Tab-Switch Crashes & VRAM Leaks (Borealis + Deko3D)

Rapidly pressing `ZL / ZR` across async-loaded pages can trigger four interacting fatal bugs in C++ UI frameworks like Borealis. Defend against all four:

### Bug A: Re-Entrant `deletionPool` Iterator Invalidation & Double-Free
- **Cause**: Iterating `for (auto view : Application::deletionPool) { delete view; }` while `Box::~Box()` pushes `ptrLock()`-held child views back into `deletionPool` invalidates `std::deque` iterators (instant segfault) or discards newly queued children on overwrite (permanent View + GPU texture leak). Using `std::binary_search` on an unsorted `deque` causes duplicates -> double-free.
- **Fix**:
  1. Swap `std::deque<View*> pendingDelete; pendingDelete.swap(Application::deletionPool);` before iterating.
  2. Deduplicate `addToFreeQueue()` with `std::find` (not `std::binary_search`).
  3. Drain in a `while (!deletionPool.empty())` loop during `Application::exit()` after stopping background worker threads cleanly via `std::condition_variable` (never `sleep(500)`).

### Bug B: `ptrLock()` Zombie Containers Bypassing `deletionToken`
- **Cause**: `deletionToken` only flips in `~View()`. While a detached container is still `ptrLock()`-held, async HTTP callbacks see `deletionToken == false`, populate detached zombie views, and overwrite active UI pointers -> Use-After-Free on the next frame.
- **Fix**:
  1. Bind every tab's async API calls to a per-tab cancellation token (`std::shared_ptr<void>` owned by the activity, passed as `std::weak_ptr<void>`). Calling `tabRequest_.reset()` on tab switch immediately cancels queued/in-flight requests.
  2. Increment `tabGeneration_` and clear all raw transient pointers (`resetTabTransientState()`) before building the new tab.
  3. Inside UI sync callbacks, require `reqToken.lock() && gen == tabGeneration_ && container->getParent() != nullptr`.

### Bug C: Detached Image Views Holding or Allocating Deko3D Texture Descriptors
- **Fix**:
  1. Walk and release every image's GPU texture (`ZfImage::releaseSubtree(host)`) immediately *before* clearing the tab host—don't wait for frame-end deletion.
  2. Override `willDisappear()` on custom image views and guard async texture upload callbacks with `if (!getParent()) return;`.
  3. Prune expired weak tasks in the image fetch thread pool (`pruneExpired()`).

### Bug D: Deko3D GPU Synchronization & Command Buffer Overflow
- Use **triple buffering (`2 -> 3`)**, expand Deko3D image/data memory pools (`4M -> 32M` / `1M -> 4M`), add dynamic command-buffer growth on overflow, guard null texture allocations, call `waitIdle()` before releasing GPU resources, and expose `syncAfterExternalRender()` so `libmpv` and NanoVG never fight over GPU command queues.

## 2. Async Double-Buffered HTTP Range Streaming for `libmpv` (`QuarkRangeStream`)

When playing direct cloud MP4 URLs requiring custom headers (`Cookie`, `User-Agent`, `Referer`) via `mpv/stream_cb.h`:
- **Bounded 2 MiB blocks** (current active block + 1 prefetched block = **~4 MiB total RAM**, half the HTTP round-trips of 1 MiB blocks).
- **Immutable `RangeRequest` snapshot**: Copy URL + headers into `std::shared_ptr<const RangeRequest>` per stream instance so switching episodes cannot mutate headers of a closing demuxer thread.
- **Persistent keep-alive `CURL*` handle** on a dedicated prefetch thread with automatic retry (`maxRetries = 3`, fresh-connect on transient Wi-Fi drops) and an atomic `globalAbortEpoch` to abort blocking transfers instantaneously on stream switch or exit.

## 3. Bulletproof `libmpv` Episode EOF Auto-Next

1. **Pure Decision Function (`decideEofAutoPlay`)**:
   - Search local `seriesItems_` sorted by `(season, episode)` (isolating `season == 0` specials) for the next regular episode.
   - Fall back to backend `nextItemId_` only when local list lacks a successor, and explicitly reject `nextItemId == currentItemId` to prevent infinite single-episode replay loops.
2. **Unpause Before Switching Under `keep-open=yes`**:
   - At EOF, `libmpv` with `keep-open=yes` sets `pause=yes`. Always call `mpv_set_property_async(..., "pause", 0)` when loading the next episode URL so it begins playing immediately instead of stalling paused at `00:00`.
3. **Graceful Terminal State**:
   - On the final episode or a movie EOF, keep the OSD control bar pinned visible, sync 100% watch progress, display a clear completion hint (`Press A to Replay / B to Back`), and map `A` to seek back to `0` and resume.

## 4. Android TV (Jetpack Compose for TV + Media3) Highlights

- **Audio Compatibility**: Bundle `org.jellyfin.media3:media3-ffmpeg-decoder` alongside `androidx.media3` so 4K rips with EAC3 / AC3 / DTS / TrueHD / FLAC never play silently on TV boxes lacking passthrough.
- **Direct Client-to-CDN Cloud Playback**: Attach cloud cookies & `User-Agent` directly to `OkHttpDataSource` in Media3 so 0% of cloud video bandwidth routes through your backend server.
- **Low-RAM TV Box Image Cap**: Cap Coil 3 memory cache at `<= 18%` of heap + request `?w=360&fmt=webp` thumbnails so 2 GB RAM TV boxes never OOM on infinite poster grids.
- **Keep Upstream Patches Minimal & Reproducible**: Prefer pinning an upstream submodule commit + maintaining a small, idempotent patch file applied cleanly by the build script over maintaining a divergent fork—until framework edits exceed ~500+ lines or 15+ files.
