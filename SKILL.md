---
name: liquid-glass-ui
description: >-
  Design, implement, tune, and visually audit Apple-inspired Liquid Glass UI and
  physically grounded multi-layer elevation shadows across native GPU renderers
  (OpenGL/GLES/WGSL/Metal/FemtoVG/Slint), macOS native NSGlassEffectView, and
  Web/CSS apps. Use whenever the user asks to build or polish Liquid Glass
  panels, frosted refraction, iOS 26/27 elastic jelly pills/sliders, multi-layer
  card shadows (L0-L4 elevation hierarchy), adaptive light/dark ink over
  wallpapers or video, or iGPU-friendly glass performance optimization.
---

# Liquid Glass UI & Multi-Layer Elevation Shadow System

Production-verified blueprint distilled from 15 rounds of optical tuning, iGPU profiling, and visual QA. Designed to deliver authentic crystal refraction, zero muddy edges, crisp adaptive text legibility, and clear `L0–L4` spatial elevation at minimal GPU/CPU cost (0.0% idle CPU, <1.5 ms frame time on laptop iGPUs).

---

## 1. Choose the Right Rendering Strategy First

| Target Platform / Stack | Recommended Approach | Reference |
| --- | --- | --- |
| **Native GPU (OpenGL 3.3 / GLES 3.0 / WGSL / Slint / Skia / Custom Engine)** | Inline Z-order local framebuffer capture (`glBlitFramebuffer`) + Dual-Kawase blur pyramid + single-pass SDF bevel refraction & 3-layer analytical Gaussian-CDF shadow | [optical-shader-glsl.md](./references/optical-shader-glsl.md) |
| **macOS 13–26+ Native Desktop** | Keep OS-native `NSGlassEffectView` (macOS 26+) / `NSVisualEffectView` (macOS 13–25) behind a transparent renderer; map every primary panel AND secondary modal rect into AppKit | [pitfalls-and-qa-checklist.md](./references/pitfalls-and-qa-checklist.md) |
| **Web / HTML / CSS / React / Vue / Electron** | **Zero-Seam Single-Stream SVG `<filter>` Snell Refraction + Chromatic Dispersion** (`backdrop-filter: url(#...)`, 1 pre-blur + 2-ch `"fast-rc"` / 3-ch `"rgb"`, `256px` normal maps, `IntersectionObserver` culling, NO dual-zone `bevelMask` seam, NO post-blur!) + 1.25px Fresnel rim + inner caustic + 3-layer CSS tokens (`--lg-shadow-l1..l4`) + cached `160×100` ink sampler + JS `FluidAxis` (graceful CSS fallback on Safari/Firefox; full GLSL in WebGL2) | [web-html-css.md](./references/web-html-css.md) |

---

## 2. Core Optical Design Principles (Non-Negotiable)

1. **Single Continuous `0% → 100%` Clear-to-Tinted Curve (No Sudden Solid Snap)**
   - `0%`: Crystal-clear lens (`blur = 0`, `tint = 0`, crisp 1px optical rim, zero forced white fog).
   - `0% → 72%`: Smooth `smoothstep` Dual-Kawase blur ramp (`base_blur = smoothstep(0.0, 0.72, amount) * 0.96`).
   - `100%`: Luminous tinted frosted glass (~83% light / ~88% dark veil) retaining subtle ambient color temperature and rim highlight—never a flat dead opaque slab.
   - **Dark-Mode Gamma Compensation**: Apply smooth `a * (1 - a) * 0.34` perceptual tint boost on dark tints so `25%–75%` dark glass stays rich smoked obsidian over bright wallpapers while `0%` stays crystal clear.
   - **Secondary Overlays Fixed at `50%`**: Settings panels, modals, context menus, dropdowns, tooltips, and toasts use a fixed `50%` glass opacity with a readability blur guardrail (`blur_mix >= 0.58`), independent of the user's workspace opacity slider.

2. **Flat Distortion-Free Interior + Compact Curved Optical Bevel**
   - Keep text interiors 100% undistorted; confine Snell refraction (`ior = 1.62–1.68`, `steepness = 1.78–1.88`) strictly to the compact outer bevel (`14–24px`).
   - **Zero Inner Dark Meniscus & Zero Thick White Ring**: Never darken the inner bevel or draw an `8–10px` white border. Use uniform center-to-bevel opacity, **zero-mean refraction/dispersion carry** through frosted tint, and a **razor-thin `1.0–1.5px` dual-lobe Fresnel specular glint** (`exp(-depth / ~1.0)` + tight `u^11` outer caustic).

3. **Strict Separation of Theme Surface RGB vs. Foreground Ink Polarity**
   - Light theme ALWAYS uses luminous white/ice surface RGB (`#F2F7FF`); Dark theme ALWAYS uses deep obsidian RGB (`#131C2B`).
   - Foreground ink polarity (`white` vs. `charcoal`) is chosen **independently per region** from actual composited linear-sRGB luminance (`c^2.2`). Never flip a Light-mode glass card to a black slab just because the wallpaper behind it is dark!
   - Full sampling, deterministic vs. video hysteresis, and multi-overlay rules: [interaction-and-adaptive-ink.md](./references/interaction-and-adaptive-ink.md).

---

## 3. Default 5-Tier Multi-Layer Shadow Hierarchy (`L0–L4`)

Never use a single-layer linear/cubic drop shadow across all UI layers. Combine **3 optical shadow bands** in one analytical Gaussian-CDF pass (GPU shader) or 3 CSS `box-shadow` layers (Web), using **cool hue-tinted shadow colors** (slate-indigo `#0A162C` on Light; obsidian-navy `#020610` on Dark—never muddy neutral grey):

- **Layer 1 · Contact AO**: Tiny Y offset (`0.8–2.0px`), micro-inset, tight sigma (`1.8–3.0px`) — anchors the glass silhouette crisply against the backdrop.
- **Layer 2 · Directional Key Cast**: Overhead soft key light (`Y: 3.5–12px`) with **negative spread** (`inset: 2.6–5.5px`) so shadow drops cleanly downward without bulging dirty wings into side gutters.
- **Layer 3 · Atmospheric Ambient**: Wide, low-alpha long-tail diffusion (`Y: 8–22px`, `sigma: 11–22px`, deep negative spread `inset: 4.8–10.5px`) with smooth outer boundary feathering (`edge_fade`) so it hits exact `0.0` before the draw-rect edge.

| Tier | UI Elements | `elevation` | `shadow_pad` | Visual Role |
| --- | --- | :---: | :---: | --- |
| **L0 · Inset** | Inner sub-cards, form fields, list rows | `0.0` | `0px` | Grounded flush inside parent glass (subtle 1px hairline + translucent fill, zero outer shadow) |
| **L1 · Base Shell** | Nav rail, top header, main work area, docked drawer | `1.0` | `24px` | Calmly grounded over wallpaper; stays completely clean inside `12px` panel gutters |
| **L2 · Active Crystal** | Pressed buttons, sliding nav jelly pill, `LiquidSlider` thumb, segmented pill | `0→1.6` | `18–22px` | Dynamically lifts with `clarity_morph (0→1)` while held/dragged; melts smoothly to 0 on release |
| **L3 · Floating Dock** | Scroll-through bottom composer, queued tray, floating toolbar | `2.4` | `32px` | Clearly floats over scrolling content underneath |
| **L3+ · Popover** | Context menus, dropdowns, tooltips, FABs, preview cards, toasts | `2.95` | `36px` | Sharp floating separation over cards and docks |
| **L4 · Top Modal** | Settings sheet, confirmation dialogs, diff/config modals | `3.8` | `56px` | Dominant Z-stack elevation over blurred/dimmed workbench |

Exact GLSL Gaussian-CDF equations, premultiplied energy-conserving composition, small-widget scaling, and drop-in CSS tokens: [multi-layer-shadows.md](./references/multi-layer-shadows.md).

---

## 4. Implementation Workflow

Follow this exact sequence when building or upgrading a UI to this system:

1. **Map Surfaces to Elevation & Opacity Slots**: Assign every container/widget to `L0–L4` and separate wallpaper-backed shells (user opacity `0–100%`) from UI-backed floating overlays (fixed `50%` + blur guardrail).
2. **Implement the Glass + 3-Layer Shadow Pass**:
   - GPU apps: integrate the shader & fast-paths from [optical-shader-glsl.md](./references/optical-shader-glsl.md) and [multi-layer-shadows.md](./references/multi-layer-shadows.md). Cap backdrop capture padding to `<= 28px` (never expand capture/blur FBO to `56px` modal `shadow_pad`!).
   - Web/HTML/CSS apps: wire the full CSS system, 1.25px Fresnel rim, inner grazing caustic, **mandatory Chromium Single-Stream Zero-Seam Snell Refraction + Chromatic Dispersion SVG engine (`mountLiquidGlassAll` with `256px` maps, `"fast-rc"` default / `"rgb"` hero, `IntersectionObserver` culling — NEVER dual-zone `bevelMask` layering, NEVER post-blur after `url(#...)`, NEVER `getImageData()` on scroll)**, and vanilla JS helpers from [web-html-css.md](./references/web-html-css.md) + [multi-layer-shadows.md](./references/multi-layer-shadows.md).
3. **Wire Interactive Physics & Adaptive Ink**:
   - Add outward elastic press swell (`1.045–1.06`) + `clarity_morph → 1.0` crystal transparency on active controls and `FluidAxis` two-endpoint jelly capsules for tab/nav bars ([interaction-and-adaptive-ink.md](./references/interaction-and-adaptive-ink.md)).
   - Wire per-region adaptive ink polarity (deterministic on explicit user changes; EMA + hysteresis on live video) and ensure simultaneously visible floating surfaces report independent regions.
4. **Harden Fallbacks & iGPU Performance**:
   - Enable the pre-SDF flat interior fast path (~85% of pixels skip `pow()` SDF/bevel/shadow math).
   - Cap blur downsample pyramid long edge to `640px`, reuse persistent backdrop caches (Slot 1 static wallpaper, Slot 2 settled modal), and reclaim overlay textures immediately on close/minimize.
   - Provide an automatic readable WCAG AAA fallback (`fallback_mode`) if GPU capture fails or OS Reduce Transparency / High Contrast is enabled.
5. **Run Mandatory Visual & Functional QA**:
   - Verify all 10 checks in [pitfalls-and-qa-checklist.md](./references/pitfalls-and-qa-checklist.md) (Light/Dark × `0%/35%/50%/100%`, `L1 < L3+ < L4` comparison, `12px` gutter cleanliness, opposite-color split backdrop, Light→Dark→Light determinism, zero idle CPU/GPU).

---

## 5. Deep-Dive References (Load On Demand)

- **GPU Optical Shader & iGPU Architecture**: [references/optical-shader-glsl.md](./references/optical-shader-glsl.md)
- **Web / HTML / CSS, Single-Stream Snell Refraction & 60fps Dispersion**: [references/web-html-css.md](./references/web-html-css.md)
- **3-Layer Shadow Math, Elevation Curves & CSS Tokens**: [references/multi-layer-shadows.md](./references/multi-layer-shadows.md)
- **Jelly Capsule Physics, Press Morph & Adaptive Ink**: [references/interaction-and-adaptive-ink.md](./references/interaction-and-adaptive-ink.md)
- **15 Hard-Won Pitfalls & Visual QA Checklist**: [references/pitfalls-and-qa-checklist.md](./references/pitfalls-and-qa-checklist.md)
