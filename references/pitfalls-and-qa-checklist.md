# 15 Hard-Won Liquid Glass Pitfalls & Visual QA Checklist

Battle-tested regression catalog from 15 rounds of live-window visual QA and profiling. Apply the checks for the target platform and components.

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
   - *Fix*: Animate modals with vertical slide (`y` offset) + cached backdrop from Frame 1 at `opacity: 1.0` (fixed 50% card material-control tier directly on main FBO — not `tint=0.5`, CSS `opacity: 0.5`, or native `blur_mix=0.5`), with zero offscreen opacity ramp.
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
11. **Mid-Gray (`#999999`) Dark 0% Trap on Fixed-50% Overlays**:
    - *Cause*: Workspace at 0% over `#999999` picks dark ink, but a fixed 50% material-control dark overlay (tooltip/popover using card `0.50` tier) over `#999999` drops to dark luminance where dark ink falls below 3:1 contrast!
    - *Fix*: Always compute each fixed-50% overlay's luminance using its actual card `0.50` material-control curve and theme surface token composited over its own screen region (never hardcode `tint=0.5`).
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

## Part B: 11-Point Visual & Performance QA Checklist

Before declaring any Liquid Glass implementation done, capture real rendered frames (on Windows use WGC / `cua-driver`, **never** legacy `PrintWindow` which returns solid white on OpenGL swapchains!) and verify:

- [ ] **1. Light 0% / 35% / 100% Sweep**: Crystal clear at 0%, smooth blur at 35%, luminous tinted frost (no dead flat block) at 100%, zero inner dark meniscus or thick white halo.
- [ ] **2. Dark 0% / 35% / 100% Sweep**: Pure clear at 0% (extreme glare guarded), rich smoked obsidian at 35% (not washed-out grey), crisp white ink contrast throughout.
- [ ] **3. Elevation Hierarchy (`L1 < L3 < L3+ < L4`)**: Side-by-side verification in BOTH Light & Dark themes that L4 modals visibly dominate L3+ popovers/menus, which visibly lift above L1 base shell panels, with zero clipping seams.
- [ ] **4. `12px` Gutter Cleanliness**: Vertical/horizontal gaps between adjacent L1 shell panels stay clean with zero muddy shadow bleed across gutters.
- [ ] **5. Opposite-Color Split Backdrop & Seam Contrast**: Top half `#0A0F1E` / bottom half `#F5F8FC` (or diagonal black/white split) at Light 0% and 30%—simultaneous top overlay uses white ink, bottom button uses charcoal ink, both >= 4.5:1 contrast; when a card straddles a high-contrast light/dark boundary, verify headings and labels on both sides stay clearly legible without washing into muted mid-grey.
- [ ] **6. Mid-Gray `#999999` Dark 0% Check**: Workspace and fixed 50% material-control overlays (tooltip, context menu, modal using card `0.50` tier) each choose independent legible ink polarities.
- [ ] **7. Light → Dark → Light Roundtrip**: Returning to Light 25% produces bit-for-bit identical ink polarity as initial Light 25% (zero hysteresis drift). Theme toggles switch directly by default (`Sweep` wave only when explicitly requested).
- [ ] **8. Nested Floating Surfaces**: Floating bottom composer / FAB / popups render translucent glass (never black opaque rectangles).
- [ ] **9. Dynamic Resize & Fullscreen**: Image/video wallpaper adapts cleanly between 4:3, 16:9, ultrawide, and fullscreen without stretching or over-zooming.
- [ ] **10. Performance and fallback** — Check that settled surfaces stop scheduling frames. Measure idle and motion separately on target hardware. Disable GPU access and request reduced transparency, reduced motion and high contrast separately. Preserve readable text, focus, state and actions. Shader compilation alone proves no visual result.
- [ ] **Dialog close & focus ring** — Sample the title, buttons, pane and scrim through the entire exit. Reject any frame with a visible empty glass plate. Test early cancellation, Escape, outside press, primary action, reduced motion, focus return and reopening. Verify keyboard and auto-focus rings follow each control's rounded contour and remain clearly visible (reject unrounded default rectangular outlines on pills or action links). Confirm overlay resources are released once.
- [ ] **Popup close** — On Select, Menu, Dropdown and Popover, inspect the closing frames, especially the final button-sized silhouette. At least one label must remain visible wherever the overlay covers its trigger. Check rapid close → reopen, outside press, Escape focus restoration and reduced motion. Verify a stale timer cannot hide the reopened menu.
- [ ] **Capsule landing** — At DPR 1 deliberately sample a 380×56 test capsule at scale(.36,.62), then finish or cancel the animation. Without manually refreshing after release, expect the temporary 137×35 canvas to return to 380×56. Check actual alpha contours against two 28 px semicircles. Repeat with stacked notices, hover expansion, narrow screens, reduced motion and DPR scaling. Reject clipped shadows, visible covered labels or a stale texture.
- [ ] **Dark mode** — Check page, panel and raised surface separately. Verify primary, muted and accent text against the rendered background. Check menu focus, active controls, wallpaper extremes and return to light mode.
- [ ] **Card dispersion** — Slide monochrome diagonal stripes behind the card at 0%, 30% and 100%. Inspect the glass pixels without labels. A small red/blue split should move with the bent detail and disappear with refraction off. Reject a colored outline on uniform gray, separated copies in the center, or a sharp ring over a frosted face.
- [ ] **Card continuity regression** — Hold the scene fixed and replace the artwork with uniform mid-gray. Inspect a perpendicular pixel run from each edge through the first 24 CSS px, away from text and corners. After the thin outer glint, a dark trough or a second highlight that recovers toward the center indicates a false inner frame. Check light and dark at low and medium frost, then restore stripes and move the card to verify the bend survives. Test mirror on and off. Avoid a separate bevel band even with smooth interpolation.
- [ ] **11. Optical and gesture regression** — Compare the same viewport, artwork and scroll offset in both versions. At 0%, 26% and 68% frost slide diagonal stripes, sharp type and a photo behind the glass. Verify a continuous rim, a quiet face, no halo or duplicated stripe, and shadow clearance. Try card, workbench and menu separately. Toggle refraction and mirror independently. Check that overlays see the actual content and never their own output. Verify the requested [component states](component-recipes.md), including reversal, cancellation, duplicate activation, rejected actions, remount, keyboard and small viewport.

Verify notifications, dialogs and secondary menus against the fixed 50% card material-control tier (`{mode: "card", opacity: 0.50}`, never `tint=0.5`, CSS `opacity: 0.5`, or native `blur_mix=0.5`) in both themes at workspace slider positions 0%, 50% and 100%. Compare on the same underlying pixels. A changed backdrop may itself alter the result. Web card shadows have a separate floating profile. Test compact gutters on workbench surfaces. Keep platform verification boundaries explicit: Web Chromium checks validate the Web renderer only and never substitute for native GPU or macOS live-window verification.
