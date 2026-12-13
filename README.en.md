# Liquid Glass UI — Agent Skill

[中文](./README.md) | [English](./README.en.md)

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-liquid--glass--ui-2563eb?style=flat-square)](./SKILL.md)
[![Version](https://img.shields.io/badge/Version-v2.3.0-0ea5e9?style=flat-square)](./SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-0f172a?style=flat-square)](./LICENSE)
[![Languages](https://img.shields.io/badge/Languages-Rust%20%7C%20C%2B%2B%20%7C%20Python%20%7C%20Java%20%7C%20C%23%20%7C%20Flutter%20%7C%20Web-0284c7?style=flat-square)](#multi-language--cross-platform-support-matrix)

A cross-platform Agent Skill derived from [PortCanvas](https://github.com/JvKan9Zz/PortCanvas). Use it to implement and check glass surfaces, controls, elevation and motion.

## What's New in v2.3.0

- [22 component recipes](references/component-recipes.md) define sampled surfaces, moving geometry, semantic states, and recovery paths, clearly distinguishing shipped helpers from host-composed patterns.
- [Web integration](references/web-html-css.md) uses standalone runtime assets [glass.mjs](assets/glass.mjs) and [glass.css](assets/glass.css) directly (keep `assets/` with the skill). Standalone cards use continuous radial optics, uniform tint, prism dispersion at low frost, and wider floating shadows; dense panels use `workbench`; floating overlays use the fixed 50% card material tier (`{ mode: "card", opacity: 0.50 }`), `popupHandoff` collapse handoff, and unified single-surface Dialog exit.
- Cross-platform semantic alignment: dark mode defines its own 3-tier palette (`#121418` / `#1B1E24` / `#252931`); native GPU routes preserve 640px Dual-Kawase blur, flat-interior early-out, inline Z-order capture, and macOS AppKit materials. The Web shader approximates refraction with radial sampling; verify visual and performance results on each target platform separately.

## Installation

`SKILL.md`, `assets/` and `references/` live at the repository root so both CLI installers and direct `git clone` work immediately:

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

- **Web** · Build a draggable liquid glass volume card with a slider and mute switch.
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
| **Web** | Shared WebGL2 · card / workbench / menu | SVG · CSS · native HTML |

---

## Repository Structure (Progressive Disclosure)

| File | Purpose |
| --- | --- |
| [`SKILL.md`](./SKILL.md) | Workflow, surface selection, and verification principles |
| [`assets/glass.mjs`](./assets/glass.mjs) & [`assets/glass.css`](./assets/glass.css) | **Web source of truth**: shared WebGL2 engine (`card` / `workbench` / `menu`), 3D controls, `FluidAxis`, `popupHandoff`, `createDomBackdropSnapper`, and Light/Dark CSS tokens |
| [`references/component-recipes.md`](./references/component-recipes.md) | **22 component recipes**: sampled surfaces, motion geometry, interactive states, recovery rules, and helper coverage |
| [`references/web-html-css.md`](./references/web-html-css.md) | Web integration, profile selection, `popupHandoff`, capsule geometry, and fallbacks |
| [`references/cross-language-bindings.md`](./references/cross-language-bindings.md) | **Multi-Language Migration Guide (Rust, C++, Python, Java/Kotlin, C#, Flutter)**: framework routing, shader dialect map, and zero-dependency `FluidAxis` / `stepSpring` / linear-sRGB ink examples |
| [`references/optical-shader-glsl.md`](./references/optical-shader-glsl.md) | Native GPU pipeline (GLSL 330 / ES 300): 640px Dual-Kawase blur, flat-interior early-out, Snell refraction, grazing-lip `MIRROR`, `card`/`workbench` profiles, and performance boundaries |
| [`references/multi-layer-shadows.md`](./references/multi-layer-shadows.md) | Analytical 3-layer Gaussian-CDF shadow math, premultiplied composition, small-widget scaling, and drop-in CSS/toolkit tokens |
| [`references/component-choreography.md`](./references/component-choreography.md) | **Component Choreography & Analytical Springs**: exact `stepSpring(ω, ζ)`, `QUICK` tempo, and state machines for core controls and overlays |
| [`references/interaction-and-adaptive-ink.md`](./references/interaction-and-adaptive-ink.md) | iOS 26/27 press morph, `FluidAxis` jelly capsules, dark 3-tier palette, `8/12/16px` layout rhythm, and linear-sRGB adaptive ink |
| [`references/pitfalls-and-qa-checklist.md`](./references/pitfalls-and-qa-checklist.md) | 15 production regression pitfalls + visual, refraction, overlay-exit, focus-ring, and performance QA checklist |

---

## Credits & License

- Core GPU pipeline, 3-layer analytical shadows, and iGPU optimizations distilled from [**PortCanvas**](https://github.com/JvKan9Zz/PortCanvas).
- `v1.1.0` living-glass rim optics (`MIRROR`, `cursorLight`/`GLOW`, `COHESION`), button `PULL`, and single shared WebGL2 architecture insights inspired by [**bilalgursen/liquid-glass**](https://github.com/bilalgursen/liquid-glass) (MIT).
- Released under the [MIT License](./LICENSE).
