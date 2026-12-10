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
| **Web / HTML / CSS / React / Vue / Electron** | **Default Flagship (All Browsers — Chrome, Safari, Firefox)**: Use the copy-paste **Shared WebGL2 Engine** (`createSharedWebGL2CardEngine` mounted on Cards, Panels, Buttons, Docks, Accordions, Toasts, & Tabs lenses — hardware mipmap continuous blur, `MIRROR`, `1.48×` vibrancy, `0%` layering, **NO CSS `backdrop-filter` Backdrop Root!**) + `mountWebGL2Control` (`Switch`/`Checkbox`) + **`mountWebGL2Cohesion` / SVG Gooey bridge** (`ActionButton`/`BUD` true liquid adhesion!). Use Chromium Single-Stream SVG (`mountLiquidGlassAll` `σ=4.2` + `mountMicroLens`) ONLY for floating overlays over live HTML text or WebGL2-unavailable fallback (NEVER nest SVG `backdrop-filter` inside another `backdrop-filter` card!). | [web-html-css.md](./references/web-html-css.md) |
| **Native GPU (Rust / C++ / Python / Java / C# / Flutter — OpenGL 3.3, GLES 3.0, WGSL, SkSL, Impeller)** | Inline Z-order local capture (`glBlitFramebuffer` / `ShaderEffectSource` / `ImageFilter.shader`) + 640px Dual-Kawase blur + single-pass SDF Snell refraction, `MIRROR` rim reflections, & 3-layer Gaussian-CDF shadow | [optical-shader-glsl.md](./references/optical-shader-glsl.md) + [cross-language-bindings.md](./references/cross-language-bindings.md) |
| **Desktop Languages (`Python`, `C++`, `Java/Kotlin`, `C#`, `Flutter`)** | Tier 1 GPU shader wherever OpenGL/SkSL/HLSL/Impeller is available; Tier 2 frosted blur + 1.25px Fresnel rim + L0–L4 cool shadows + zero-dependency `FluidAxis` & `c^2.2` adaptive ink | [cross-language-bindings.md](./references/cross-language-bindings.md) |
| **macOS 13–26+ Native Desktop** | OS-native `NSGlassEffectView` (macOS 26+) / `NSVisualEffectView` (macOS 13–25) behind a transparent renderer; register every primary panel AND secondary modal rect with AppKit | [pitfalls-and-qa-checklist.md](./references/pitfalls-and-qa-checklist.md) |

---

## 2. Core Optical Principles & `L0–L4` Shadow Hierarchy

1. **Continuous `0% → 100%` Optical Curve**: `0%` = crystal clear (zero white fog); `0% → 72%` = smooth blur ramp; `100%` = luminous vibrant milk-glass (`1.36–1.48×` light saturation, never dead flat grey). Dark mode applies perceptual gamma compensation (`+ a*(1-a)*0.44` over bright backdrops) + `protectExtremeGlare`. Secondary overlays (`Menu`, `Popover`, `Dialog`, `Toast`) lock crisp readability (`36%` light / `52%` dark, `σ ≈ 4.2`) independent of the workspace opacity slider.
2. **Flat Distortion-Free Interior + Curved Bevel + `MIRROR` Rim**: Keep text centers 100% undistorted; confine non-inverting Snell refraction (`ior = 1.62–1.66`) to the outer `18–28px` bevel with tight sub-stroke RGB dispersion (`<= 1.4px` spread) and outward `MIRROR` neighbor color reflections + razor-thin `1.25px` dual-lobe studio Fresnel rim + `0.5px` outer silhouette hairline.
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

1. **NO Fake CSS Controls & NO Nested `backdrop-filter` Grey-Blob Trap**: NEVER render `Switch`, `Checkbox`, `Slider`, `Tabs`, `Buttons`, `ActionButton`, or `BUD` as flat CSS `blur(1.6px)`/solid divs, and **NEVER nest a CSS/SVG `backdrop-filter` child lens (`Tabs`/`Slider`) inside a parent card that also uses CSS `backdrop-filter`** (Chromium's Backdrop Root starves the child and turns it opaque dark grey!). Mount `createSharedWebGL2CardEngine().mountCard(el)` across cards & interactive surfaces (zero parent Backdrop Root!), use `mountWebGL2Control()` for Switch/Checkbox (zero dark track outline/premultiplied black fringe!), and use **SDF `melt()` / SVG Gooey adhesion** for `ActionButton`/`BUD` so droplets genuinely fuse with a liquid meniscus!
2. **NO Cursor-Following Flashlight / Spotlight Blobs on Cards or Sliders**: NEVER put a big radial white spotlight / hover-glow blob following the pointer across cards or behind slider thumbs! Cards use pure studio dual-lobe Fresnel rim lighting + `MIRROR` rim reflections only (`cursorLight = false`, `glow = 0`).
3. **NO Thick Milky `L0` Boxes Burying Glass & NO Washed-Out Grey Demo Backdrops**: Keep inner `.lg-l0-card` fills light & breathable (`<= 26%` white opacity) so the glass card breathes; on showcases/demos, place vivid high-chroma color shapes/imagery behind the glass so Snell refraction and `MIRROR` have real light to bend!
4. **NO Heavy Milk Blur Killing Overlay Refraction**: NEVER set `Menu`/`Popover`/`Dialog` overlays to `σ > 5` + `48%+` opaque white (it erases refraction back into flat frost). Keep overlays at `σ ≈ 4.2`, `36%` light tint (`52%` dark), `saturate(1.32)`, and **Frame 1 `opacity = 1.0`** on GPU/compositor modals (Pitfall #4).
5. **NO Dual-Zone `bevelMask` Layering, NO Post-Blur, NO 3-Layer CMY Text Tearing**: On SVG fallbacks, NEVER alpha-composite a sharp `bevelMask` over a blurry interior (`分层感` + 17fps), NEVER chain CSS `blur()` after `url(#...)`, NEVER write `webkitBackdropFilter` after `backdropFilter` in JS, and clamp RGB dispersion spread `2 * disp * maxDispPx <= 1.4px`.
6. **NO Misaligned Slider/Slide-to-Confirm Fill Bars or Sliced Hint Text**: On a **thin `6px` `Slider`**, terminate fill cleanly at `thumbCenterX` (showing blue|grey seam refracting through the lens). On a **full-height `Slide to Confirm` capsule**, the fill bar MUST **wrap completely around the right side of the thumb (`width = thumbRightX + pad`, concentric `border-radius: 999px`)** — NEVER stop at `thumbCenterX` slicing the thumb into half-blue/half-grey! Mask/clip hint text starting at **`thumbRightX + 4px`** so zero letters ghost or get half-sliced behind the arrow.
7. **NO Scroll GPU Readbacks & NO Spinning Idle Loops**: NEVER call `ctx.getImageData()` inside `scroll` handlers (use `160×100` cached RAM buffer); halt every `requestAnimationFrame` / `QTimer` / spring loop completely at rest (`0.0%` idle CPU/GPU).

---

## 4. Implementation Workflow & Pre-Delivery Gate

1. **Map Surfaces & Layout Rhythm**: Assign `L0–L4` elevation tiers and apply `8px` control / `12px` row & panel / `16px` padding spacing ([interaction-and-adaptive-ink.md](./references/interaction-and-adaptive-ink.md)).
2. **Wire Primary Glass Optics**:
   - **Web**: Drop in `createSharedWebGL2CardEngine()` + `mountWebGL2Control()` ([web-html-css.md §2](./references/web-html-css.md)) for flagship Cards, `Switch`, & `Checkbox`; wire `mountLiquidGlassAll` (`σ=4.2`) + `mountMicroLens` (§3) for live-DOM overlays/Slider/Tabs.
   - **Native GPU / Desktop Languages**: Wire `BLUR_FRAG` + `GLASS_V2_FRAG` (+ `MIRROR` + 3-layer Gaussian-CDF shadows) via [optical-shader-glsl.md](./references/optical-shader-glsl.md) & [cross-language-bindings.md](./references/cross-language-bindings.md).
3. **Wire Analytical Spring Choreography & Adaptive Ink**: Use exact closed-form `stepSpring(ω, ζ)` (default to `QUICK` tempo on productivity/workbench apps; full choreography in [component-choreography.md](./references/component-choreography.md)) and cached linear-sRGB ink detection.
4. **Harden Accessibility & Performance**: Support `prefers-reduced-transparency` / `prefers-reduced-motion` / `fallback_mode` WCAG AAA fallbacks and `0.0%` idle loop shutdown.
5. **Mandatory Pre-Delivery 5-Second Gate (Audit Your Code BEFORE Replying!)**:
   - Confirm ZERO `.lg-switch-knob` / `.lg-checkbox-cap` / `.lg-slider-thumb` / `.lg-tab-lens` / `ActionButton` uses plain CSS `blur(...)` or nested CSS `backdrop-filter` inside a `backdrop-filter` card (no dark-grey metallic tabs lens, no dark border around Switch track, and real `melt()`/Gooey liquid adhesion on `ActionButton`/`BUD`!).
   - Confirm ZERO card/slider has a cursor-following radial flashlight/press-glow spotlight.
   - Confirm ZERO `.lg-l0-card` exceeds `~26%` white opacity and ZERO overlay uses `σ > 5`.
   - Confirm ZERO `bevelMask` / `operator="over"` SVG compositing and ZERO `getImageData()` inside `scroll`.
   - Confirm `Slide to Confirm` fill bar wraps cleanly around `thumbRightX + pad` (zero half-blue/half-grey split through the thumb) and hint text masks cleanly at `thumbRightX + 4px`, then verify all 11 visual checks in [pitfalls-and-qa-checklist.md](./references/pitfalls-and-qa-checklist.md).

---

## 5. Deep-Dive References (Load On Demand)

- **Web Flagship Shared-WebGL2 Engine, Chromium SVG `mountMicroLens` & CSS System**: [references/web-html-css.md](./references/web-html-css.md)
- **Component Choreography & Analytical Springs (`Checkbox`, `Switch`, `Menu`, `Dropdown`, `Popover`, `Dialog`, `ActionButton`, `Tabs`, `Toast`, `Accordion`, `SlideToConfirm`)**: [references/component-choreography.md](./references/component-choreography.md)
- **GPU Optical Shader (`GLSL 330/ES 300`), `MIRROR`, `COHESION` & iGPU Pipeline**: [references/optical-shader-glsl.md](./references/optical-shader-glsl.md)
- **Multi-Language Bindings (`Python`, `C++`, `Java/Kotlin`, `C#`, `Flutter`)**: [references/cross-language-bindings.md](./references/cross-language-bindings.md)
- **3-Layer Shadow Math, Elevation Curves & Drop-In Tokens**: [references/multi-layer-shadows.md](./references/multi-layer-shadows.md)
- **Jelly Capsule Physics (`FluidAxis`), Layout Rhythm & Adaptive Ink**: [references/interaction-and-adaptive-ink.md](./references/interaction-and-adaptive-ink.md)
- **15 Hard-Won Pitfalls & 11-Point Visual QA Checklist**: [references/pitfalls-and-qa-checklist.md](./references/pitfalls-and-qa-checklist.md)
