---
name: liquid-glass-ui
description: >-
  Design, implement, tune, and visually audit Apple-inspired Liquid Glass UI and
  physically grounded multi-layer elevation shadows across native GPU renderers
  (OpenGL/GLES/WGSL/Metal/SkSL/Slint/FemtoVG), desktop languages (Rust, C++,
  Python PySide6/PyQt6/moderngl, Java/Kotlin Compose/LWJGL/JavaFX/Swing, C#
  Avalonia/WinUI, Flutter Impeller), macOS native NSGlassEffectView, and Web
  (HTML/CSS/SVG/WebGL2/React/Vue/Electron). Use whenever the user asks to build
  or polish Liquid Glass panels, Snell edge refraction, chromatic dispersion,
  neighbor rim mirroring, cursor-reactive rim glow, iOS 26/27 elastic jelly
  pills/sliders, liquid Checkbox/Switch/Menu/Dropdown/Popover/Dialog/ActionButton
  choreography & damped spring physics, multi-layer card shadows (L0-L4 elevation
  hierarchy), adaptive light/dark ink over wallpapers or video, or iGPU-friendly
  glass optimization.
---

# Liquid Glass UI & Multi-Layer Elevation Shadow System

Production-verified blueprint distilled from 15 rounds of optical tuning, iGPU profiling, live Chromium pixel/FPS benchmarking, and WebGL2 Living Glass analysis. Delivers authentic crystal Snell refraction, sub-stroke chromatic dispersion, living rim optics (`MIRROR` + `cursorLight`), zero muddy edges, crisp adaptive text legibility, and clear `L0–L4` spatial elevation at minimal GPU/CPU cost (0.0% idle CPU, <1.5 ms frame time on laptop iGPUs).

---

## 1. Choose the Right Rendering Strategy First

| Target Platform / Language / Stack | Recommended Approach | Reference |
| --- | --- | --- |
| **Native GPU (Rust / C++ / Python / Java / C# / Flutter — OpenGL 3.3, GLES 3.0, WebGL2, WGSL, SkSL, Impeller)** | Inline Z-order local capture (`glBlitFramebuffer` / `ShaderEffectSource` / `ImageFilter.shader`) + 640px Dual-Kawase blur + single-pass SDF Snell refraction, `MIRROR` rim reflections, `cursorLight`, & 3-layer Gaussian-CDF shadow | [optical-shader-glsl.md](./references/optical-shader-glsl.md) + [cross-language-bindings.md](./references/cross-language-bindings.md) |
| **Python (`PySide6`/`PyQt6`/`moderngl`), C++ (`ImGui`/`Qt6`/`SDL`/`Skia`), Java/Kotlin (`Compose Skiko`/`LWJGL`/`JavaFX`/`Swing`), C# (`Avalonia`/`WinUI`), Flutter** | Use Tier 1 GPU shader wherever the toolkit exposes OpenGL/SkSL/HLSL/Impeller; fall back cleanly to Tier 2 frosted blur + 1.25px Fresnel rim + L0–L4 shadows + native `FluidAxis` & `c^2.2` adaptive ink (zero-dependency code provided per language) | [cross-language-bindings.md](./references/cross-language-bindings.md) |
| **macOS 13–26+ Native Desktop** | Keep OS-native `NSGlassEffectView` (macOS 26+) / `NSVisualEffectView` (macOS 13–25) behind a transparent renderer; map every primary panel AND secondary modal rect into AppKit | [pitfalls-and-qa-checklist.md](./references/pitfalls-and-qa-checklist.md) |
| **Web / HTML / CSS / React / Vue / Electron** | **Flagship (All Browsers)**: Single Shared **WebGL2 GLSL ES 3.00** (32-bit float cards with `MIRROR` + variable edge blur + 3D dome `Switch`/`Checkbox`/`Slider` lenses). **Lightweight Live-DOM (Chromium)**: Single-Stream SVG (`mountLiquidGlassAll` with luminous `saturate(1.32–1.36)` & `σ=4.2` overlays + **mandatory `mountMicroLens`** on `Switch`/`Checkbox`/`Slider`/`Tabs` — NEVER plain CSS `blur(1.6px)` on lenses!) | [web-html-css.md](./references/web-html-css.md) |

---

## 2. Core Optical Design Principles (Non-Negotiable)

1. **Single Continuous `0% → 100%` Clear-to-Tinted Curve (No Sudden Solid Snap)**
   - `0%`: Crystal-clear lens (`blur = 0`, `tint = 0`, crisp 1px optical rim, zero forced white fog).
   - `0% → 72%`: Smooth `smoothstep` Dual-Kawase blur ramp (`base_blur = smoothstep(0.0, 0.72, amount) * 0.96`).
   - `100%`: Luminous tinted frosted glass (~83% light / ~88% dark veil) retaining warm luminous backdrop vibrancy (`1.18–1.32` light-mode frosted saturation) and crisp rim highlight—never a flat dead grey slab.
   - **Dark-Mode Gamma Compensation**: Smooth `a * (1 - a) * 0.34` tint boost on dark tints + soft-knee `protectExtremeGlare` at low opacity.
   - **Secondary Overlays Fixed at `50%`**: Modals, context menus, dropdowns, tooltips, and toasts lock `50%` opacity + blur readability guardrail (`blur_mix >= 0.58`), independent of the workspace opacity slider.

2. **Flat Distortion-Free Interior + Compact Curved Bevel + Living Rim Optics**
   - Keep text interiors 100% undistorted; confine non-inverting Snell refraction (`ior = 1.60–1.68`) strictly to the compact outer bevel (`14–24px`), and keep RGB chromatic dispersion tight (`<= 1.5px` R-to-B spread on thin UI text so glyphs never tear into 3-layer CMY ghost copies).
   - **Zero Inner Dark Meniscus & Zero Thick White Ring**: Never darken the inner bevel or draw an `8–10px` white border. Use uniform center-to-bevel opacity, zero-mean refraction/dispersion carry, and a razor-thin `1.0–1.5px` dual-lobe Fresnel specular glint (`exp(-depth / ~1.0)` + tight `u^11` caustic).
   - **Living Glass Optics (GPU Tier, Near-Zero Cost)**: Reuse the already-captured outer `18–28px` `blurred` halo along `+grad` for **`MIRROR` colored neighbor rim reflections**, subtly lean specular rim light toward hovered pointers (**`cursorLight`**) with short-lived click bloom (**`GLOW`**), and optionally bridge adjacent grouped toolbar buttons (`<= 6px` gap) via SDF **`COHESION`** (`melt`).

3. **Strict Separation of Theme Surface RGB vs. Foreground Ink Polarity**
   - Light theme ALWAYS uses luminous white/ice surface RGB (`#F2F7FF`); Dark theme ALWAYS uses deep obsidian RGB (`#131C2B`).
   - Foreground ink polarity (`white` vs. `charcoal`) is computed **independently per region** from actual composited linear-sRGB luminance (`c^2.2`). Never flip a Light-mode glass card to a black slab over dark wallpapers!
   - Full sampling, deterministic vs. video hysteresis, multi-overlay rules, and `8/12/16px` layout spacing grammar: [interaction-and-adaptive-ink.md](./references/interaction-and-adaptive-ink.md).

---

## 3. Default 5-Tier Multi-Layer Shadow Hierarchy (`L0–L4`)

Never use a single-layer drop shadow across all UI layers. Combine **3 optical shadow bands** in one analytical Gaussian-CDF pass (GPU shader) or 3 toolkit/CSS layers, using **cool hue-tinted shadow colors** (slate-indigo `#0A162C` on Light; obsidian-navy `#020610` on Dark—never muddy neutral grey):

- **Layer 1 · Contact AO**: Tiny Y offset (`0.8–2.0px`), micro-inset, tight sigma (`1.8–3.0px`) — anchors the glass silhouette crisply.
- **Layer 2 · Directional Key Cast**: Overhead soft key light (`Y: 3.5–12px`) with **negative spread** (`inset: 2.6–5.5px`) so shadow drops cleanly downward without dirty side wings in `12px` gutters.
- **Layer 3 · Atmospheric Ambient**: Wide, low-alpha long-tail diffusion (`Y: 8–22px`, `sigma: 11–22px`, deep negative spread `inset: 4.8–10.5px`) with smooth outer feathering (`edge_fade`) hitting exact `0.0` before the draw-rect edge.

| Tier | UI Elements | `elevation` | `shadow_pad` | Visual Role |
| --- | --- | :---: | :---: | --- |
| **L0 · Inset** | Inner sub-cards, form fields, list rows | `0.0` | `0px` | Grounded flush inside parent glass (subtle 1px hairline + translucent fill, zero outer shadow) |
| **L1 · Base Shell** | Nav rail, top header, main work area, docked drawer | `1.0` | `24px` | Calmly grounded over wallpaper; stays completely clean inside `12px` panel gutters |
| **L2 · Active Crystal** | Pressed buttons, sliding nav jelly pill, `LiquidSlider` thumb, segmented pill | `0→1.6` | `18–22px` | Dynamically lifts with `clarity_morph (0→1)` while held/dragged; melts smoothly to 0 on release |
| **L3 · Floating Dock** | Scroll-through bottom composer, queued tray, floating toolbar | `2.4` | `32px` | Clearly floats over scrolling content underneath |
| **L3+ · Popover** | Context menus, dropdowns, tooltips, FABs, preview cards, toasts | `2.95` | `36px` | Sharp floating separation over cards and docks |
| **L4 · Top Modal** | Settings sheet, confirmation dialogs, diff/config modals | `3.8` | `56px` | Dominant Z-stack elevation over blurred/dimmed workbench |

Exact GLSL Gaussian-CDF equations, premultiplied energy-conserving composition, small-widget scaling, and drop-in CSS/toolkit tokens: [multi-layer-shadows.md](./references/multi-layer-shadows.md).

---

## 4. Implementation Workflow

Follow this exact sequence when building or upgrading a UI to this system:

1. **Map Surfaces to Elevation & Opacity Slots**: Assign every container/widget to `L0–L4`, separate wallpaper-backed shells (`0–100%`) from UI-backed floating overlays (fixed `50%` + blur guardrail), and apply the `8px / 12px / 16px` spacing rhythm.
2. **Implement the Glass + 3-Layer Shadow Pass**:
   - **GPU apps (Rust/C++/Python/Java/C#/Flutter)**: Integrate `BLUR_FRAG`, `GLASS_V2_FRAG` (+ optional `MIRROR`/`cursorLight`), and 3-layer Gaussian-CDF shadows from [optical-shader-glsl.md](./references/optical-shader-glsl.md), [multi-layer-shadows.md](./references/multi-layer-shadows.md), and [cross-language-bindings.md](./references/cross-language-bindings.md). Cap backdrop capture padding to `<= 28px` (never expand capture/blur FBO to `56px` modal `shadow_pad`!).
   - **Web/HTML/CSS apps**: For flagship visual parity with native GPU glass (especially `Switch`/`Checkbox`/`Slider` droplets & luminous `MIRROR` cards across all browsers), use the **Shared WebGL2 GLSL ES 3.00** path ([web-html-css.md §5](./references/web-html-css.md)). For zero-WebGL Chromium DOM apps, mount **BOTH** `mountLiquidGlassAll` (luminous `saturate(1.32–1.36)`, `σ=4.2` overlays, breathable `L0` cards) **AND `mountMicroLens`** on `Switch`/`Checkbox`/`Slider`/`Tabs`!
3. **Wire Interactive Physics, Component Choreography & Adaptive Ink**:
   - Use exact analytical damped springs (`stepSpring` + `SPRINGS` presets; default to `QUICK` tempo on desktop workbenches) for Checkbox clear-cap + dash-draw, Switch `1.55×` travelling clear lens, Slider/Tabs `GlassLens`, Button `PULL`/`COHESION`/`GLOW`, Action Button `BUD`, Menu asymmetrical liquid pour, Dropdown `GOOEY`, Popover `MORPH`, and centered Dialog spring scale (Frame 1 `opacity = 1.0` on GPU glass!) ([component-choreography.md](./references/component-choreography.md) + [interaction-and-adaptive-ink.md](./references/interaction-and-adaptive-ink.md)).
   - Wire per-region adaptive ink polarity (deterministic on explicit changes; EMA + hysteresis on live video; cached `160×100` RAM buffer on Web/2D toolkits — NEVER per-scroll GPU readback!).
4. **Harden Fallbacks & iGPU Performance**:
   - Keep the pre-SDF flat interior fast path (~85% of pixels), `640px` Dual-Kawase downsample cap, persistent backdrop caches, immediate overlay cache reclaim, `0.0%` idle timer/rAF shutdown, and WCAG AAA fallback (`fallback_mode` / `prefers-reduced-transparency`).
5. **Run Mandatory Visual & Functional QA**:
   - Verify all **11 checks** in [pitfalls-and-qa-checklist.md](./references/pitfalls-and-qa-checklist.md) (Light/Dark × `0%/35%/50%/100%`, `L1 < L3+ < L4`, `12px` gutter cleanliness, opposite-color split backdrop, `#999999` mid-gray, Light→Dark→Light determinism, zero idle CPU/GPU, and true zero-seam edge refraction + sub-stroke dispersion at 60fps).

---

## 5. Deep-Dive References (Load On Demand)

- **GPU Optical Shader, Living Glass Optics (`MIRROR`/`cursorLight`/`COHESION`) & iGPU Pipeline**: [references/optical-shader-glsl.md](./references/optical-shader-glsl.md)
- **Multi-Language Bindings (Python, C++, Java/Kotlin, C#, Flutter)**: [references/cross-language-bindings.md](./references/cross-language-bindings.md)
- **Web / HTML / CSS, Zero-Seam 60fps SVG Refraction & Shared-WebGL2 Guide**: [references/web-html-css.md](./references/web-html-css.md)
- **3-Layer Shadow Math, Elevation Curves & Drop-In Tokens**: [references/multi-layer-shadows.md](./references/multi-layer-shadows.md)
- **Component Choreography & Analytical Springs (`Checkbox`, `Switch`, `Menu`, `Dropdown`, `Popover`, `Dialog`, `ActionButton`, `Tabs`, `Toast`, `Accordion`, `SlideToConfirm`)**: [references/component-choreography.md](./references/component-choreography.md)
- **Jelly Capsule Physics (`FluidAxis`), Press Morph & Adaptive Ink**: [references/interaction-and-adaptive-ink.md](./references/interaction-and-adaptive-ink.md)
- **15 Hard-Won Pitfalls & 11-Point Visual QA Checklist**: [references/pitfalls-and-qa-checklist.md](./references/pitfalls-and-qa-checklist.md)
