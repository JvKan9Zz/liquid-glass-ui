# Liquid Glass UI — Agent Skill

[中文](./README.md) | [English](./README.en.md)

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-liquid--glass--ui-2563eb?style=flat-square)](./SKILL.md)
[![Version](https://img.shields.io/badge/Version-v1.3.1-0ea5e9?style=flat-square)](./SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-0f172a?style=flat-square)](./LICENSE)
[![Languages](https://img.shields.io/badge/Languages-Rust%20%7C%20C%2B%2B%20%7C%20Python%20%7C%20Java%20%7C%20C%23%20%7C%20Flutter%20%7C%20Web-0284c7?style=flat-square)](#multi-language--cross-platform-support-matrix)

A production-verified, multi-language **Apple-inspired Liquid Glass UI & `L0–L4` Multi-Layer Elevation Shadow** Agent Skill—distilled from 15 rounds of live-window optical tuning and iGPU profiling on [PortCanvas](https://github.com/JvKan9Zz/PortCanvas), live Chromium pixel/FPS benchmarking, and living-glass interaction insights from [`bilalgursen/liquid-glass`](https://github.com/bilalgursen/liquid-glass).

Instead of generating flat `backdrop-filter: blur()` frosted boxes, agents equipped with this skill build **authentic 3D Snell edge refraction, sub-stroke chromatic dispersion (`<= 1.5px`), neighbor rim color mirroring (`MIRROR`), cursor-reactive rim light (`cursorLight`/`GLOW`), negative-spread `L0–L4` 3-layer shadows, `FluidAxis` jelly capsules & tactile button `PULL`, and linear-sRGB adaptive ink** across **Web, Python, C++, Java/Kotlin, C#, Flutter, Rust, and macOS**.

---

## Key Highlights

1. **True Optical Edge Refraction, Sub-Stroke Dispersion & Living Rim Optics**
   - **Native GPU / Cross-Language Shaders (`GLSL 330 / ES 300 / SkSL / WGSL / HLSL / Impeller`)**: Inline Z-order VRAM capture, 640px-capped Dual-Kawase blur pyramid, pre-SDF fast path skipping ~85% flat interior pixels, and zero-mean chromatic dispersion carry.
   - **Living Glass Optics (New in `v1.1.0`)**: Zero-extra-FBO **`MIRROR` colored neighbor rim reflections** reusing the already-captured outer `blurred` halo, **`cursorLight` & `GLOW`** hover/press highlights (`0%` idle redraws), luminous milk-glass frosted saturation curve, and optional **`COHESION` SDF meniscus fusion** for adjacent grouped toolbar buttons (`<= 6px` gap).
   - **Web / HTML / CSS (`v1.3.1` Flagship-by-Default — Benchmarked `277 fps` Scroll, `0.0%` Idle)**:
     - **Drop-in, zero-dependency Shared WebGL2 Flagship Engine by default** (`createSharedWebGL2CardEngine().mountCard(el)` across Cards, Panels, Buttons, Docks, Accordions, Toasts, & Tabs lenses with hardware mipmap continuous blur, `0%` layering, zero nested-`backdrop-filter` grey-blob trap, `MIRROR` colored rim bounce, `1.48×` luminous milk-glass; 1-line `mountWebGL2Control` zero-dark-rim 3D crystal `Switch`/`Checkbox` droplets; and `ensureGooeyAdhesionFilter()` / SDF `melt()` liquid adhesion for `ActionButton`/`BUD` across **Chrome, Edge, Safari, and Firefox**);
     - Paired with Chromium Single-Stream SVG (`σ=4.2` overlays + `mountMicroLens`) for floating menus/dialogs over live HTML text (never nesting `backdrop-filter` inside `backdrop-filter` cards);
     - Enforced by **7 top-level Hard Anti-Patterns** in `SKILL.md` (zero fake CSS `blur(1.6px)` controls, zero nested-`backdrop-filter` dark-grey Tabs lenses or Switch dark track borders, zero cursor-following flashlight blobs on cards/sliders, zero thick milky `L0` walls, and full-wrap `Slide to Confirm` fill bar `width = thumbRightX + pad` + `thumbRightX + 4px` hint mask) + a mandatory pre-delivery code audit gate so even a 1-sentence prompt yields flagship results.
2. **Multi-Language Support Out of the Box (New [`cross-language-bindings.md`](./references/cross-language-bindings.md))**
   - Covers **Python (`PySide6`/`PyQt6`/`moderngl`), C++ (`Dear ImGui`/`Qt 6`/`SDL`/`Skia`), Java & Kotlin (`Compose Skiko`/`LWJGL`/`JavaFX`/`Swing`), C# (`Avalonia`/`SkiaSharp`/`WinUI 3`), Flutter (`Impeller ImageFilter.shader`), Rust (`Slint`/`FemtoVG`/`wgpu`), macOS native `NSGlassEffectView`, and Web**, with zero-dependency Python / C++17 / Java / JS implementations of `FluidAxis` and `16×10` linear-sRGB adaptive ink detection.
3. **Continuous `0% → 100%` Optical Curve & Decoupled Surface/Ink Polarity**
   - Crystal clear at `0%`, smooth frost ramp `0% → 72%`, luminous frosted vibrancy at `100%`, dark-mode gamma compensation, fixed `50%` overlay readability guardrail, and per-region linear-sRGB ($Y = c^{2.2}$) ink polarity backed by zero-stall `160×100` cached sampling.
4. **Default 5-Tier Multi-Layer Shadow Hierarchy (`L0–L4`) + `8/12/16px` Layout Grammar**
   - **Contact AO + Negative-Spread Directional Key + Long-Tail Atmospheric Ambient** in cool slate-indigo / obsidian-navy hues—keeping `12px` card gutters spotless across both GPU analytical Gaussian-CDF shaders and CSS/toolkit tokens.
5. **Complete Liquid Component Choreography & Analytical Springs (New in `v1.2.0`: [`component-choreography.md`](./references/component-choreography.md))**
   - Exact closed-form `stepSpring(ω, ζ)` + `rubberBand` solver, full `SPRINGS` preset catalog, and `QUICK` tempo tuned for responsive workbenches;
   - Complete state machines & timings for **`Checkbox`** (1.2× overhanging clear cap + spring-drawn tick), **`Switch`** (opaque resting pill → 1.55× clear refractive lens while held OR travelling + flick velocity snap), **`Slider` / `Tabs`** (resting flat → travelling crystal lens + `GLOW_BRIEF`), **`Button`** (`PULL` + `COHESION` + `GlassSwap`), **`Action Button`** (`BUD` staggered droplet budding), **`Menu` / `Dropdown` / `Popover`** (asymmetrical liquid pour / `GOOEY` neck detach / multi-spring `MORPH`), **`Dialog`** (centered spring scale + focus trap + `Cmd+.` + Frame-1 `opacity=1` GPU rule), **`Toast` / `Accordion` / `Slide to Confirm` / `Date Reel` / `Sweep`** — all halting at **0.0% idle CPU/GPU**.

---

## Installation

`SKILL.md` and `references/` live at the repository root so both CLI installers and direct `git clone` work immediately:

### Option 1: `skills` CLI

```bash
npx skills add JvKan9Zz/liquid-glass-ui
```

### Option 2: Antigravity (Global)

```bash
git clone https://github.com/JvKan9Zz/liquid-glass-ui.git ~/.gemini/config/skills/liquid-glass-ui
```

### Option 3: Project-Shared (Antigravity / Codex / Cursor)

```bash
git clone https://github.com/JvKan9Zz/liquid-glass-ui.git .agents/skills/liquid-glass-ui
```

### Option 4: Claude Code

```bash
git clone https://github.com/JvKan9Zz/liquid-glass-ui.git .claude/skills/liquid-glass-ui
# Or user-global:
git clone https://github.com/JvKan9Zz/liquid-glass-ui.git ~/.claude/skills/liquid-glass-ui
```

---

## Example Prompts

- **Web**: *"Use `liquid-glass-ui` to build a web dashboard with zero-seam Snell edge refraction, sub-stroke chromatic dispersion, L0–L4 shadows, and an elastic jelly navigation bar."*
- **Python**: *"Follow `liquid-glass-ui` to build a PySide6 + QOpenGLWidget Liquid Glass dashboard with Light/Dark switching and adaptive ink legibility."*
- **C++**: *"Use `liquid-glass-ui` (`cross-language-bindings.md`) to add inline Z-order Liquid Glass, `MIRROR` rim reflections, and 3-layer shadows to our Dear ImGui OpenGL3 panels."*
- **Java / Kotlin**: *"Apply `liquid-glass-ui` to implement Liquid Glass cards and L0–L4 elevation hierarchy in Compose Desktop (Skiko SkSL) or JavaFX."*

---

## Multi-Language & Cross-Platform Support Matrix

| Language / Platform | Tier 1 (True GPU Refraction + Dispersion) | Tier 2 (2D Toolkit Graceful Fallback) |
| --- | --- | --- |
| **Rust** | FemtoVG / Slint / wgpu / egui (inline `glBlitFramebuffer` + Dual-Kawase + `GLASS_V2_FRAG`) | WCAG AAA solid high-contrast fallback |
| **C++** | Dear ImGui (`ImDrawList::AddCallback`) / Qt 6 (`QOpenGLWidget` / QML `ShaderEffect`) / SDL+GL / Skia `SkRuntimeEffect` | Qt `QPainter` cached blur + 3-layer shadows + C++17 `FluidAxis` |
| **Python** | PySide6 / PyQt6 (`QOpenGLWidget` / Qt Quick 6 `ShaderEffect` + `qsb`) / `moderngl` + `glfw` | PySide6 `QPainter` / CustomTkinter cached blur + Python `FluidAxis` & adaptive ink |
| **Java / Kotlin** | Compose Multiplatform Desktop (Skiko `RuntimeEffect` SkSL) / LWJGL 3 / JOGL | JavaFX (3-layer `DropShadow` + cached blur) / Swing `Graphics2D` + Java `FluidAxis` |
| **C# / .NET** | Avalonia UI / MAUI (`SkiaSharp.SKRuntimeEffect`) / Silk.NET / WinUI 3 + Win2D HLSL | WinUI 3 `DesktopAcrylicController` / WPF multi-layer shadows |
| **Flutter / Dart** | Flutter 3.24+ Impeller (`BackdropFilter(filter: ImageFilter.shader(...))`) | `ImageFilter.blur` + negative-spread `BoxShadow` L0–L4 |
| **macOS 13–26+** | OS-native `NSGlassEffectView` / `NSVisualEffectView` (Plan B) | Automatic OS `Reduce Transparency` policy sync |
| **Web (HTML/CSS/JS/React)** | Chrome/Edge/Electron: Single-stream zero-seam SVG `<filter>`; Cross-browser (incl. Safari/Firefox): Single Shared WebGL2 Context | Safari/Firefox pure-DOM graceful CSS `blur()` + inner caustic + 1.25px Fresnel rim + L0–L4 shadows |

---

## Repository Structure (Progressive Disclosure)

| File | Purpose |
| --- | --- |
| [`SKILL.md`](./SKILL.md) | Master workflow: multi-language decision matrix, core & living optical rules, `L0–L4` shadow table, and 5-step guide |
| [`references/cross-language-bindings.md`](./references/cross-language-bindings.md) | **Multi-Language Guide (Python, C++, Java/Kotlin, C#, Flutter)**: framework routing, shader dialect map, and zero-dependency `FluidAxis` + linear-sRGB ink code |
| [`references/optical-shader-glsl.md`](./references/optical-shader-glsl.md) | Production GLSL 330 / ES 300 pipeline: Dual-Kawase blur, ~85% flat fast path, Snell refraction, **`MIRROR` rim reflections, `cursorLight`/`GLOW`, and `COHESION` fusion** |
| [`references/web-html-css.md`](./references/web-html-css.md) | Complete Web toolkit: theme/ink tokens, **zero-seam 60fps single-stream SVG engine (`<= 1.5px` sub-stroke dispersion)**, `160×100` cached ink sampler, and **Shared-WebGL2 architecture** |
| [`references/multi-layer-shadows.md`](./references/multi-layer-shadows.md) | Analytical 3-layer Gaussian-CDF shadow math, premultiplied composition, small-widget scaling, and drop-in CSS/toolkit tokens |
| [`references/component-choreography.md`](./references/component-choreography.md) | **Component Choreography & Analytical Springs (New in `v1.2.0`)**: exact `stepSpring(ω, ζ)`, `QUICK` tempo, and full state machines for `Checkbox`, `Switch`, `Slider`, `Tabs`, `Button`, `Action Button (BUD)`, `Menu`, `Dropdown (GOOEY)`, `Popover (MORPH)`, `Dialog`, `Toast`, `Accordion`, `Slide to Confirm`, `Date Reel`, & `Sweep` |
| [`references/interaction-and-adaptive-ink.md`](./references/interaction-and-adaptive-ink.md) | iOS 26/27 press morph, `FluidAxis` jelly capsules, `8/12/16px` layout rhythm, and linear-sRGB adaptive ink |
| [`references/pitfalls-and-qa-checklist.md`](./references/pitfalls-and-qa-checklist.md) | 15 production regression pitfalls + mandatory 11-point visual, refraction, and performance QA checklist |

---

## Credits & License

- Core GPU pipeline, 3-layer analytical shadows, and iGPU optimizations distilled from [**PortCanvas**](https://github.com/JvKan9Zz/PortCanvas).
- `v1.1.0` living-glass rim optics (`MIRROR`, `cursorLight`/`GLOW`, `COHESION`), button `PULL`, and single shared WebGL2 architecture insights inspired by [**bilalgursen/liquid-glass**](https://github.com/bilalgursen/liquid-glass) (MIT).
- Released under the [MIT License](./LICENSE).
