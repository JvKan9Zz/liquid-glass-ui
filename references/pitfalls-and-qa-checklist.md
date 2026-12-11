# 15 Hard-Won Liquid Glass Pitfalls & Visual QA Checklist

Battle-tested regression catalog from 15 rounds of live-window visual QA and profiling. Audit every single item before shipping.

---

## Part A: 15 Production Pitfalls to Avoid

1. **Thick White Inner Rim / Halo (`2–10px` overexposed border)**:
   - *Cause*: Wide `inner_rim` or low-exponent caustic (`u^2`–`u^4`) plus `1px` toolkit `border-width`.
   - *Fix*: Disable toolkit borders when GPU glass is active; keep Fresnel rim razor-thin (`exp(-depth / ~1.0)`) and bevel caustic tightly confined (`u^11`).
2. **Dark Inner Meniscus Band at Low/Mid Opacity**:
   - *Cause*: Subtracting luminance along the inner bevel edge (`meniscus` darkening) creates an artificial grey frame on uniform pastel wallpapers.
   - *Fix*: Keep center and bevel tint/luminance 100% uniform (`refract_delta == 0` on flat colors).
3. **Opaque Black Box Inside Rounded Containers (`clip: true` Offscreen FBO Trap)**:
   - *Cause*: Nested glass elements (e.g., floating AI composer or FAB) sitting inside a `clip: true` rounded parent render into an offscreen clip FBO whose background is transparent black `(0,0,0,0)`—capturing from that FBO turns glass pitch black!
   - *Fix*: Avoid unnecessary outer `clip: true` around floating glass panels, AND make the renderer propagate the parent/screen `backdrop_target` FBO into rounded-rect clip layers.
4. **Opacity Fade-In Pop/Darkening Jump on Modals & Menus**:
   - *Cause*: Wrapping a glass modal or context menu in a `< 1.0` parent opacity animation triggers a temporary offscreen FBO layer that lacks the screen backdrop or snaps when opacity hits `1.0`.
   - *Fix*: Animate modals with vertical slide (`y` offset) + cached backdrop from Frame 1 at `opacity: 1.0` (fixed 50% glass directly on main FBO), with zero offscreen opacity ramp.
5. **Single-Layer Shadows Looking Flat or Bleeding Into `12px` Gutters**:
   - *Cause*: One `smoothstep^3` or single `box-shadow` with `0` spread and identical padding for shell panels and modals.
   - *Fix*: Use the 3-layer analytical Gaussian-CDF shadow with negative spread (`in2`, `in3`) and distinct `L0–L4` elevation tiers. Cap backdrop VRAM capture padding at `<= 28px` even when L4 modal `shadow_pad = 56px`.
6. **Rectangular Shadow Clipping Seam (Native GPU & WebGL2 `Switch`/`Checkbox` Canvases)**:
   - *Cause*: Gaussian or unbounded exponential (`exp(-s * 0.13)`) shadow tail still >1% alpha at the edge of `draw_rect = widget + shadow_pad` or a tight WebGL2 control `<canvas>`, appearing as a faint gray-black rectangular box behind the control.
   - *Fix*: Use tight Gaussian shadows + multiply by `edge_fade = smoothstep(0.0, 7.5, edgeDist)` (or `1.0 - smoothstep(shadow_pad * 0.80, shadow_pad, box_out)`) with generous canvas margin so alpha reaches exact `0.000` inside `draw_rect`.
7. **Oversized Shadows on Tiny `34px` FABs / `18px` Slider Thumbs**:
   - *Cause*: Using full modal-scale `inset` and `y3` offsets on tiny widgets collapses their shadow core or casts an awkwardly wide shadow.
   - *Fix*: Clamp insets to `min_hs * (0.12 / 0.24 / 0.36)` and scale long tails by `size_s = clamp(min_hs / 22.0, 0.48, 1.0)`.
8. **Light → Dark → Light Theme Flip Getting Stuck on White Text**:
   - *Cause*: Feeding explicit theme toggles through a stateful hysteresis evaluator leaves the old polarity trapped inside the `[0.235, 0.275]` deadzone.
   - *Fix*: Use stateless `eval_adaptive_dark_deterministic` for all explicit user control changes; reserve EMA + hysteresis strictly for live video frames.
9. **Light-Mode Cards Turning Dark Slate Over Dark Wallpapers**:
   - *Cause*: Driving card fill RGB from `effective_dark` instead of `theme.dark`.
   - *Fix*: Lock surface RGB to Theme (`white` in Light, `obsidian` in Dark) and use `effective_dark` only for foreground ink/icons and slight alpha tuning.
10. **Simultaneous Opposite-Color Overlays Sharing One Polarity**:
    - *Cause*: Reporting only one floating rect when both a top preview card (over dark wallpaper) and a bottom button (over light wallpaper) are visible simultaneously.
    - *Fix*: Give every simultaneously visible floating surface its own rect + polarity property.
11. **Mid-Gray (`#999999`) Dark 0% Trap on 50% Overlays**:
    - *Cause*: Workspace at 0% over `#999999` picks dark ink, but a 50% dark-tinted tooltip/popover over `#999999` drops to dark luminance where dark ink falls below 3:1 contrast!
    - *Fix*: Always compute each 50% overlay's luminance using its actual `50%` dark/light tint composited over its own screen region.
12. **Punching Through Parent Frosted Glass (`cutout_local`) on High Opacity**:
    - *Cause*: Punching a hole through an `80%` Light frosted sidebar under a sliding bubble exposes raw dark wallpaper beneath black adaptive text.
    - *Fix*: Keep parent glass intact underneath sliding pills (`cutout = None`) in production multi-theme apps.
13. **Video Wallpaper Aspect-Ratio Distortion & CPU Burn**:
    - *Cause*: Storing a pre-cropped image or locking video crop to the non-fullscreen window aspect ratio distorts badly on fullscreen/resize; software MF decode + CPU scaling burns 250%+ CPU at 1440p.
    - *Fix*: Keep uncropped source (up to `2560px`) and dynamically recompute cover crop from `(source_aspect, window_aspect, saved_focus, saved_zoom)` on every resize; attach D3D11 DXGI device manager (`MF_SOURCE_READER_D3D_MANAGER`) + `IMF2DBuffer::Lock2D` + AVX2/SSSE3 BGRA→RGBA + 1-slot buffer pool + in-place `glTexSubImage2D` texture reuse.
14. **VRAM Leak on Modal Close / Window Minimize**:
    - *Cause*: High-water-mark capture/blur/overlay FBO caches never release after Settings closes or the app minimizes.
    - *Fix*: Immediately reclaim overlay cache on modal close, auto-reclaim large temporary textures after 12 idle frames, and release all GPU caches when hidden/minimized.
15. **Cross-Platform macOS Strategy (Plan B)**:
    - *Cause*: Porting a custom OpenGL glass shader to macOS fights AppKit compositing, hurts battery, and breaks native macOS 26 Tahoe aesthetic.
    - *Fix*: Keep macOS on OS-native `NSGlassEffectView` (macOS 26+) / `NSVisualEffectView` (macOS 13–25), register EVERY secondary modal rect with AppKit, respect macOS `Reduce Transparency` / `Reduce Motion` system policies, and share all non-shader feature/UX upgrades seamlessly.

---

## Part B: Mandatory 10-Point Visual & Performance QA Checklist

Before declaring any Liquid Glass implementation done, capture real rendered frames (on Windows use WGC / `cua-driver`, **never** legacy `PrintWindow` which returns solid white on OpenGL swapchains!) and verify:

- [ ] **1. Light 0% / 35% / 100% Sweep**: Crystal clear at 0%, smooth blur at 35%, luminous tinted frost (no dead flat block) at 100%, zero inner dark meniscus or thick white halo.
- [ ] **2. Dark 0% / 35% / 100% Sweep**: Pure clear at 0% (extreme glare guarded), rich smoked obsidian at 35% (not washed-out grey), crisp white ink contrast throughout.
- [ ] **3. Elevation Hierarchy (`L1 < L3 < L3+ < L4`)**: Side-by-side verification in BOTH Light & Dark themes that L4 modals visibly dominate L3+ popovers/menus, which visibly lift above L1 base shell panels, with zero clipping seams.
- [ ] **4. `12px` Gutter Cleanliness**: Vertical/horizontal gaps between adjacent L1 shell panels stay clean with zero muddy shadow bleed across gutters.
- [ ] **5. Opposite-Color Split Backdrop**: Top half `#0A0F1E` / bottom half `#F5F8FC` at Light 0%—simultaneous top overlay uses white ink, bottom button uses charcoal ink, both >= 4.5:1 contrast.
- [ ] **6. Mid-Gray `#999999` Dark 0% Check**: Workspace and fixed-50% overlays (tooltip, context menu, modal) each choose independent legible ink polarities.
- [ ] **7. Light → Dark → Light Roundtrip**: Returning to Light 25% produces bit-for-bit identical ink polarity as initial Light 25% (zero hysteresis drift).
- [ ] **8. Nested Floating Surfaces**: Floating bottom composer / FAB / popups render translucent glass (never black opaque rectangles).
- [ ] **9. Dynamic Resize & Fullscreen**: Image/video wallpaper adapts cleanly between 4:3, 16:9, ultrawide, and fullscreen without stretching or over-zooming.
- [ ] **10. Performance & Fallback Proof**: Resting idle CPU = `0.0%` & GPU 3D = `0.0%`; OS Reduce Transparency / capture-failure fallback renders crisp WCAG AAA readable cards on Frame 1.
- [ ] **11. True Thick Liquid Glass vs. Transparent Box, Corner-Continuous Rims, Liquid Adhesion & 60fps Proof (Web & GPU)**: Inspect rendered pixels over **sharp high-contrast stripes, grids, and display typography** (`drawLiquidGlassDemoBackdrop()`) at `0%`, `26%`, and `72%` opacity—verify cards are **UNMISTAKABLY thick curved liquid glass** (NOT unblurred transparent boxes!): **9-tap Vogel-disk smooth blur** in the interior at `26%+`, **36–48px visible convex Snell edge bending & 7-tap RGB chromatic dispersion** along the `24–38px` curved bevel, **3D rim volume** (outer razor specular lip + inner bevel caustic shoulder + dark-side glass thickness groove + `MIRROR` neighbor reflections) wrapping continuously **around all 4 rounded corners** (`sdRoundBox` `p=2` + dual-SDF `field()`, NO `--lg-inner-caustic`, `z-index: -1` canvas, NO nested `.lg-gl-card` buttons inside `.lg-gl-card` — use `.lg-glass-pill`!), overlays stay readable & refractive (`σ ≈ 4.2`, `36%` tint), `Switch`/`Checkbox` have ZERO gray-black rectangular shadow box & ZERO Checkbox rim-ghost notches, **`Tabs` (`mountGlassTabs`) are fully pointer-draggable across tabs with crisp unwashed active text at rest (`z-index: 0` ice-glass pill behind HTML buttons) and real WebGL2 7-tap crystal droplet magnification/refraction over real parent card pixels mid-drag**, `ActionButton`/`BUD` use unified WebGL2 SDF `smin` with `hy - dropR >= smoothK` / `k → 0` on merge (ZERO merged top/bottom hump!), **`Slide to Confirm` (`mountSlideToConfirm`) has padding-box concentric 4px margins (`clientWidth`/`clientHeight`), a real WebGL2 crystal dragging droplet sampling parent card pixels + visible arrow icon + translucent specular full-wrap fill bar (`thumbRightX + pad`) + crisp white confirmed text + bright glass checkmark badge**, **`Date Reel` (`mountDateReel`) has ZERO half-chopped top/bottom rows, ZERO double-vision ghosting inside the center band (single `z-index: 2` drum over translucent `z-index: 1` band), true `cos(theta)` foreshortening & 1-row-per-notch mouse wheel**, **ZERO cursor-following flashlight blobs on cards/sliders**, **ZERO inner picture-frame seam (`分层感`)**, and `0.0%` idle CPU/GPU.
