---
name: liquid-glass-ui
description: >-
  Design, implement, tune, and visually audit Apple-inspired Liquid Glass UI and
  physically grounded multi-layer elevation shadows across Web (Shared WebGL2
  GLSL ES 3.00 flagship cards & 3D Switch/Checkbox/Slider droplets, plus
  Chromium zero-seam SVG overlays), native GPU renderers (OpenGL/GLES/WGSL/
  Metal/SkSL/Slint/FemtoVG), desktop languages (Rust, C++, Python PySide6/PyQt6/
  moderngl, Java/Kotlin Compose/LWJGL/JavaFX/Swing, C# Avalonia/WinUI, Flutter
  Impeller), and macOS native NSGlassEffectView. Use whenever the user asks to
  build or polish Liquid Glass cards, panels, Switch/Checkbox/Slider/Tabs/Menu/
  Dropdown/Popover/Dialog/ActionButton components, Snell edge refraction,
  chromatic dispersion, MIRROR rim reflections, L0-L4 multi-layer shadows, or
  adaptive light/dark ink over wallpapers or video.
---

# Liquid Glass UI & Multi-Layer Elevation Shadow System

Production-verified blueprint distilled from 15 rounds of native GPU optical tuning, iGPU profiling, and live Chromium WebGL2/SVG pixel & FPS verification (`3.6 ms` / `277 fps` WebGL2 scroll, `0.0%` idle CPU/GPU).

---

## 1. Choose the Right Rendering Strategy First (Single Default Per Stack)

| Target Platform / Language / Stack | Mandatory Default Approach | Reference |
| --- | --- | --- |
| **Web / HTML / CSS / React / Vue / Electron** | **Default Flagship (All Browsers — Chrome, Safari, Firefox)**: Use the copy-paste **Shared WebGL2 Engine** (`createSharedWebGL2CardEngine` v2.2 with **`mode: "card"`** monolithic 16-tap SDF-masked per-tap-bent `radialBend` reaching 72% inward + gentle whole-card convex magnification + silky dome sheen + `1.50×` vibrancy — **ZERO center-vs-edge seam!** — **`mode: "menu"` + `mountGlassMenu()`** for real WebGL2 Liquid Glass Menus/Popovers/Toasts/Dialogs, AND **`createDomBackdropSnapper(engine)`** so fixed topbars, floating docks, toasts, menus & dialogs REAL-TIME refract scrolling HTML paper, headings, images & underlying L1 cards via GPU `uScroll` instead of piercing through to raw wallpaper! **NO nested `.lg-gl-card` buttons** — use `.lg-glass-pill`!) + `drawLiquidGlassDemoBackdrop()` + single-context WebGL2 controls: `mountWebGL2Control`, `mountGlassTabs` (`FluidAxis` jelly stretch/squash), `mountSlideToConfirm`, `createWebGL2CohesionCanvas`, `mountLiquidSlider`, and `mountDateReel`. | [web-html-css.md](./references/web-html-css.md) |
| **Native GPU (Rust / C++ / Python / Java / C# / Flutter — OpenGL 3.3, GLES 3.0, WGSL, SkSL, Impeller)** | Inline Z-order local capture (`glBlitFramebuffer` / `ShaderEffectSource` / `ImageFilter.shader`) + 640px Dual-Kawase blur + single-pass SDF Snell refraction, `MIRROR` rim reflections, & 3-layer Gaussian-CDF shadow | [optical-shader-glsl.md](./references/optical-shader-glsl.md) + [cross-language-bindings.md](./references/cross-language-bindings.md) |
| **Desktop Languages (`Python`, `C++`, `Java/Kotlin`, `C#`, `Flutter`)** | Tier 1 GPU shader wherever OpenGL/SkSL/HLSL/Impeller is available; Tier 2 frosted blur + 1.25px Fresnel rim + L0–L4 cool shadows + zero-dependency `FluidAxis` & `c^2.2` adaptive ink | [cross-language-bindings.md](./references/cross-language-bindings.md) |
| **macOS 13–26+ Native Desktop** | OS-native `NSGlassEffectView` (macOS 26+) / `NSVisualEffectView` (macOS 13–25) behind a transparent renderer; register every primary panel AND secondary modal rect with AppKit | [pitfalls-and-qa-checklist.md](./references/pitfalls-and-qa-checklist.md) |

---

## 2. Apple HIG Architectural Discipline, Optical Principles & `L0–L4` Shadows

0. **Apple HIG Two-Layer Discipline, `Regular`/`Clear` Variants & Restraint (HIG 2025/2026)**:
   - **Two Layers Only (`Content Layer` vs. `Functional Layer`)**: Keep the **Content Layer** (articles, lists, feeds, media, primary data canvases) on clean opaque or standard surfaces with vivid, sharp, scrollable content — **NEVER bury an entire app in full-screen static "glass on glass" bento walls!** Reserve **Liquid Glass** for the **Functional Layer** floating above content (toolbars, tab bars, sidebars, floating docks, popovers, sheets, dialogs) plus **transient interactive controls** (`Switch`, `Slider`, `Tabs`, `SlideToConfirm`) that morph into crystal droplets only while manipulated.
   - **`Regular` vs. `Clear` Variants & `35%` Bright-Media Dimming**: Use **`Regular`** (`26–68%` 9-tap Vogel-disk frost) for text-heavy bars, sidebars, popovers, and busy backgrounds; reserve **`Clear`** (`0–15%`) strictly over photos, video, and rich media (adding an optional **`~35%` dark dimming layer** beneath Clear glass over bright media to protect >= 4.5:1 legibility).
   - **Scroll Edge Effect & Color/Target Restraint**: Softly fade/blur scrolling content where it meets a floating glass bar (never paint a solid backing strip under a glass bar); keep glass itself colorless with **monochrome adaptive labels**, cap tinted primary actions at **1–2 per view** (put brand color in the content layer so glass picks it up naturally), enforce hit targets (**`44×44 pt`** mobile / **`28×28 pt`** desktop), and honor `prefers-contrast: more` alongside `prefers-reduced-transparency` / `prefers-reduced-motion`.
1. **Continuous `0% → 100%` Monolithic Optical Curve (`mode: "card"` & `mode: "menu"`)**: `0%` = pure thick crystal lens (`0px` blur, continuous radial bend + subtle rim dispersion); `26%` (default Apple Liquid Glass sweet spot) → `100%` = **ONE unified 16-tap SDF-masked per-tap-bent frosted optical medium** (`step(dt, 0.0)`, uniform blur & unified tint from center to rim — NEVER a sharp unblurred ring glued onto a blurry flat middle!). Secondary overlays (`Menu`, `Dropdown`, `Popover`, `Dialog`) MUST use **`mountGlassMenu()` / `engine.mountCard(el, { mode: "menu" })`** (86% silky frost + 14% crisp `42px` edge refraction + `MIRROR` + liquid pour spring) instead of flat CSS blur!
2. **Whole-Surface Monolithic Glass Body (Alive Interior + $C^\infty$ Radial Rim)**: Never leave the middle of a card dead flat while only bending an outer 35px frame! Use `radialRatio` reaching **72% of half the card's shorter side inward** (`pow(rr, 5.8)` smooth $C^\infty$ pull) + gentle whole-card convex magnification (`~3%`) + `1.50×` vibrant saturation + silky whole-face sky dome sheen + continuous `MIRROR` edge reflections + 360° corner-wrapping Fresnel rim (`sdRoundBox` `p=2`, zero artificial dark/bright concentric rings).
3. **Decoupled Theme RGB vs. Per-Region Adaptive Ink**: Light theme ALWAYS uses ice white (`#F2F7FF`); Dark theme ALWAYS uses obsidian (`#131C2B`). Foreground ink polarity (`white` vs. `charcoal`) is computed independently per region from actual composited linear-sRGB luminance (`c^2.2`, `16×10` golden-ratio sampling; deterministic on user actions, EMA + hysteresis only on live video).
4. **Default 5-Tier Multi-Layer Cool Shadows (`L0–L4`)**: Never use a single grey drop shadow. Combine **Contact AO + Negative-Spread Directional Key + Long-Tail Atmospheric Ambient** in cool slate-indigo (`#0A162C` Light) / obsidian-navy (`#020610` Dark), keeping `12px` card gutters clean:
   - **L0 (`0.0`, `0px`)**: Inset sub-cards/fields (breathable `<= 26%` fill + `1px` hairline, zero outer shadow)
   - **L1 (`1.0`, `24px`)**: Base shell panels, nav rail, headers (`12px` gutters stay spotless)
   - **L2 (`0→1.6`, `18–22px`)**: Pressed buttons, sliding jelly pills, `Switch`/`Slider` active crystal droplets
   - **L3 (`2.4`, `32px`)**: Floating docks, bottom scroll-through composers, floating toolbars
   - **L3+ (`2.95`, `36px`)**: Menus, popovers, dropdowns, tooltips, FABs, toasts
   - **L4 (`3.8`, `56px`)**: Top-level dialogs & settings sheets (cap backdrop VRAM capture pad `<= 28px`!)

Exact shadow math & CSS tokens: [multi-layer-shadows.md](./references/multi-layer-shadows.md).

---

## 3. Seven Non-Negotiable Anti-Patterns (HARD BANS — Never Violate!)

1. **NO Fake CSS/Native Controls, NO Corner-Clipped Card Rims & NO Nested `backdrop-filter` Grey-Blob Trap**: NEVER render `Switch`, `Checkbox`, `Slider`, `Tabs`, `SlideToConfirm`, `Buttons`, `ActionButton`, or `BUD` as flat CSS `blur(1.6px)` divs or raw native `<input type="range">`, NEVER clip a `p=4` squircle shader inside a CSS `border-radius` (`p=2`) canvas (chops 96% of corner highlights!) or stack CSS `--lg-inner-caustic` on `.lg-gl-card`, and **NEVER nest a CSS/SVG `backdrop-filter` child lens inside a parent card that also uses CSS `backdrop-filter`**! Use `createSharedWebGL2CardEngine()` (`sdRoundBox` + dual-SDF `field()` + color-reactive `MIRROR` rims), shared-context `mountWebGL2Control()`, **`mountGlassTabs()`** (draggable WebGL2 crystal water-droplet `GlassLens`!), **`mountSlideToConfirm()`** (WebGL2 crystal droplet + confirm state!), `mountLiquidSlider()`, `createWebGL2CohesionCanvas()`, and `mountDateReel()`!
2. **NO Cursor-Following Flashlight / Spotlight Blobs on Cards or Sliders**: NEVER put a big radial white spotlight / hover-glow blob following the pointer across cards or behind slider thumbs! Cards use pure studio dual-lobe Fresnel rim lighting + `MIRROR` rim reflections only (`cursorLight = false`, `glow = 0`).
3. **NO Flat "Transparent Box" Demos (Blurry Pastel Wallpapers, Nested `.lg-gl-card` Buttons, or Heavy `L0` Boxes)**: Even a real crystal lens looks like plain transparent plastic over a blurry pastel gradient! On showcases/demos, ALWAYS place **crisp high-contrast sharp edges, architectural grids, bold editorial typography, or vivid photography** behind the glass (use `drawLiquidGlassDemoBackdrop()`), leave generous backdrop breathing room around floating glass cards, keep inner `.lg-l0-card` fills subtle (`<= 22%`), **NEVER nest a `.lg-gl-card` button inside a `.lg-gl-card` toolbar/dock** (use `.lg-glass-pill` instead so buttons don't pierce through the parent bar into invisible wireframes!), and wire optical toggle switches directly to `engine.setRefract()` / `engine.setMirror()`!
4. **NO Heavy Milk Blur Killing Overlay Refraction**: NEVER set `Menu`/`Popover`/`Dialog` overlays to `σ > 5` + `48%+` opaque white (it erases refraction back into flat frost). Keep overlays at `σ ≈ 4.2`, `36%` light tint (`52%` dark), `saturate(1.32)`, and **Frame 1 `opacity = 1.0`** on GPU/compositor modals (Pitfall #4).
5. **NO Dual-Zone `bevelMask` Layering, NO Post-Blur, NO 3-Layer CMY Text Tearing**: On SVG fallbacks, NEVER alpha-composite a sharp `bevelMask` over a blurry interior (`分层感` + 17fps), NEVER chain CSS `blur()` after `url(#...)`, NEVER write `webkitBackdropFilter` after `backdropFilter` in JS, and clamp RGB dispersion spread `2 * disp * maxDispPx <= 1.4px`.
6. **NO Flat-Plastic Slide-to-Confirm, Misaligned Fill Bars, or Sliced Hint Text**: On a **thin `6px` `Slider`**, terminate fill cleanly at `thumbCenterX` (showing blue|grey seam refracting through the lens). On a **full-height `Slide to Confirm` capsule**, the thumb MUST switch into a **`.lg-micro-lens` + `mountMicroLens()` translucent crystal refractive dome while dragged** (NEVER a flat opaque white circle!), the fill bar MUST use translucent glossy liquid shading (inner top specular + bottom caustic) AND **wrap completely around the right side of the thumb (`width = thumbRightX + pad`, concentric `border-radius: 999px`)** — NEVER stop at `thumbCenterX`! Mask/clip hint text starting at **`thumbRightX + 4px`** during `idle` drag and clear the mask immediately on `pending`/`success`.
7. **NO Scroll GPU Readbacks & NO Spinning Idle Loops**: NEVER call `ctx.getImageData()` inside `scroll` handlers (use `160×100` cached RAM buffer); halt every `requestAnimationFrame` / `QTimer` / spring loop completely at rest (`0.0%` idle CPU/GPU).

---

## 4. Implementation Workflow & Pre-Delivery Gate

1. **Map Surfaces & Layout Rhythm**: Assign `L0–L4` elevation tiers and apply `8px` control / `12px` row & panel / `16px` padding spacing ([interaction-and-adaptive-ink.md](./references/interaction-and-adaptive-ink.md)).
2. **Wire Primary Glass Optics**:
   - **Web**: Drop in `createSharedWebGL2CardEngine()` (exact `sdRoundBox` + `field()` dual-SDF, zero `--lg-inner-caustic` on `.lg-gl-card`) + single-context `mountWebGL2Control()` (`uDark` refresh on theme switch), **`mountGlassTabs()`** (full pointer drag + WebGL2 7-tap droplet lens), **`mountSlideToConfirm()`** (WebGL2 crystal droplet + shimmer + white-text confirm), `createWebGL2CohesionCanvas()`, `mountLiquidSlider()`, & **`mountDateReel()`** ([web-html-css.md §2–§3](./references/web-html-css.md)); wire `mountLiquidGlassAll` (`σ=4.2` + `unmount`) for live-DOM overlays. Always size procedural backdrop `<canvas>` at `Math.min(devicePixelRatio || 1, 2)` and wire `createBackdropLumaCache` + `detectGlassInkFromCache` (+ `[data-ink]` CSS tokens) whenever opacity or backdrop varies!
   - **Native GPU / Desktop Languages**: Wire `BLUR_FRAG` + `GLASS_V2_FRAG` (+ `MIRROR` + 3-layer Gaussian-CDF shadows) via [optical-shader-glsl.md](./references/optical-shader-glsl.md) & [cross-language-bindings.md](./references/cross-language-bindings.md).
3. **Wire Analytical Spring Choreography & Adaptive Ink**: Use exact closed-form `stepSpring(ω, ζ)` (default to `QUICK` tempo on productivity/workbench apps; full choreography in [component-choreography.md](./references/component-choreography.md)) and cached linear-sRGB ink detection.
4. **Harden Accessibility & Performance**: Support `prefers-reduced-transparency` / `prefers-reduced-motion` / `fallback_mode` WCAG AAA fallbacks and `0.0%` idle loop shutdown.
5. **Mandatory Pre-Delivery 5-Second Gate (Audit Your Code BEFORE Replying!)**:
   - Confirm **Monolithic v2.2 Cards + Scrolling DOM Refraction on Topbars/Menus/Toasts/Dialogs**: cards use `createSharedWebGL2CardEngine()` (`mode: "card"` 16-tap SDF-masked `radialBend` with ZERO center-vs-edge seam), secondary Menus/Popovers/Toasts/Dialogs use **`mountGlassMenu()` / `mode: "menu"`**, AND **`createDomBackdropSnapper(engine)`** is wired (calling `snapper.capture()` on theme/layout/dialog-open changes) so fixed topbars, floating docks, toasts, menus, and L4 dialogs refract REAL scrolling HTML content & underlying L1 cards instead of piercing straight through to raw wallpaper! ZERO nested `.lg-gl-card` inside `.lg-gl-card` (use `.lg-glass-pill`), and Snell/MIRROR switches wire to `engine.setRefract()` / `engine.setMirror()`.
   - Confirm ZERO corner-clipped card highlights (`sdRoundBox` matching CSS `border-radius` + `field()` dual-SDF + NO `--lg-inner-caustic` stacked on `.lg-gl-card`!) and `z-index: -1` on `canvas.lg-gl-layer` inside `isolation: isolate`.
   - Confirm **Volume-Preserving Jelly Inertia Physics (`扩大 + 拉伸 + 压缩 + 惯性回弹`)**: `mountGlassTabs()` uses dual-endpoint `FluidAxis` coupled springs (`loS`/`hiS` leading surge + trailing lag + `1 / sqrt(stretch)` vertical squash & landing bounce), and `mountLiquidSlider()` & `mountSlideToConfirm()` drive damped underdamped `stretchS` springs (`hx *= st`, `hy /= sqrt(st)`), while `Switch` (`mountWebGL2Control`) keeps clean isotropic `1.55×` crystal expansion without horizontal squishing!
   - Confirm **Apple HIG Two-Layer & Restraint Discipline**: Liquid Glass floats on the functional/navigation layer (or transient manipulated controls) over sharp scrolling content rather than stacking static "glass on glass" everywhere, max `1–2` tinted primary buttons per view, `44×44pt` mobile / `28×28pt` desktop hit targets, and `~35%` dimming considered behind Clear glass over bright media.
   - Confirm ZERO raw `<input type="range">` sliders, ZERO non-draggable or flat-white Tabs (use draggable WebGL2 `mountGlassTabs()`!), ZERO flat-white `Slide to Confirm` thumbs or black-on-blue confirmed text (use WebGL2 `mountSlideToConfirm()`!), ZERO half-chopped top/bottom Date Reel rows (use `mountDateReel()` with `cos^1.5` + vertical fade mask + dual-layer center band!), and ZERO `smin` merged-pill humps (`hy - dropR >= k` / `k → 0`).
   - Confirm backdrop `<canvas>` uses DPR scaling (`Math.min(devicePixelRatio || 1, 2)`), `createBackdropLumaCache` + `[data-ink]` tokens are wired on variable-opacity/vivid backdrops, and every card button has proper `L2` shadow + spring press feedback.
   - Confirm ZERO card/slider has a cursor-following radial flashlight/press-glow spotlight.
   - Confirm ZERO `.lg-l0-card` exceeds `~26%` white opacity and ZERO overlay uses `σ > 5`.
   - Confirm ZERO `bevelMask` / `operator="over"` SVG compositing and ZERO `getImageData()` inside `scroll`.
   - Confirm `Slide to Confirm` uses `.lg-micro-lens` + `mountMicroLens()` on its dragging thumb + translucent specular fill bar wrapping `thumbRightX + pad` + hint mask at `thumbRightX + 4px` (cleared on confirm!), then verify all 11 visual checks in [pitfalls-and-qa-checklist.md](./references/pitfalls-and-qa-checklist.md).

---

## 5. Deep-Dive References (Load On Demand)

- **Web Flagship Shared-WebGL2 Engine, Chromium SVG `mountMicroLens` & CSS System**: [references/web-html-css.md](./references/web-html-css.md)
- **Component Choreography & Analytical Springs (`Checkbox`, `Switch`, `Menu`, `Dropdown`, `Popover`, `Dialog`, `ActionButton`, `Tabs`, `Toast`, `Accordion`, `SlideToConfirm`)**: [references/component-choreography.md](./references/component-choreography.md)
- **GPU Optical Shader (`GLSL 330/ES 300`), `MIRROR`, `COHESION` & iGPU Pipeline**: [references/optical-shader-glsl.md](./references/optical-shader-glsl.md)
- **Multi-Language Bindings (`Python`, `C++`, `Java/Kotlin`, `C#`, `Flutter`)**: [references/cross-language-bindings.md](./references/cross-language-bindings.md)
- **3-Layer Shadow Math, Elevation Curves & Drop-In Tokens**: [references/multi-layer-shadows.md](./references/multi-layer-shadows.md)
- **Jelly Capsule Physics (`FluidAxis`), Layout Rhythm & Adaptive Ink**: [references/interaction-and-adaptive-ink.md](./references/interaction-and-adaptive-ink.md)
- **15 Hard-Won Pitfalls & 11-Point Visual QA Checklist**: [references/pitfalls-and-qa-checklist.md](./references/pitfalls-and-qa-checklist.md)
