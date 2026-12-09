# Liquid Glass UI — Agent Skill

[中文](./README.md) | [English](./README.en.md)

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-liquid--glass--ui-2563eb?style=flat-square)](./SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-0f172a?style=flat-square)](./LICENSE)
[![Platforms](https://img.shields.io/badge/Platforms-OpenGL%20%7C%20WebGL2%20%7C%20Web%20CSS%2FSVG%20%7C%20macOS-0284c7?style=flat-square)](#platform--browser-support-matrix)

A production-verified **Apple-inspired Liquid Glass UI & `L0–L4` Multi-Layer Elevation Shadow** Agent Skill distilled from 15 rounds of live-window optical tuning, iGPU profiling on [PortCanvas](https://github.com/JvKan9Zz/PortCanvas), and live Chromium pixel/FPS benchmarking.

Instead of generating flat `backdrop-filter: blur()` frosted boxes, agents equipped with this skill build **authentic 3D Snell edge refraction, chromatic dispersion, zero-seam single-stream optics, razor-thin 1.25px dual-lobe Fresnel rims, negative-spread 3-layer elevation shadows, `FluidAxis` elastic jelly capsules, and linear-sRGB adaptive ink polarity**.

---

## Key Highlights

1. **True Optical Edge Refraction & Chromatic Dispersion (Not Plain Frosted Glass)**
   - **Native GPU / WebGL2 (`GLSL 330 / ES 300`)**: Inline Z-order VRAM capture, 640px-capped Dual-Kawase blur pyramid, pre-SDF fast path skipping ~85% flat interior pixels, and zero-mean chromatic dispersion carry.
   - **Web / HTML / CSS (Chromium-Verified)**: **Zero-Seam Single-Stream $C^2$-Continuous SVG `<filter>` Engine** (1 pre-displacement blur → `256px` normal map → 3D Snell refraction + 2-channel `"fast-rc"` / 3-channel `"rgb"` prismatic dispersion → automatic `IntersectionObserver` viewport culling). Eliminates dual-zone bevel layering/seams completely and lifts live 16-card Chromium scroll performance from `17.3 fps` to `55–60 fps`.
2. **Continuous `0% → 100%` Optical Curve & Decoupled Surface/Ink Polarity**
   - Crystal clear at `0%` (zero white fog), smooth frost ramp across `0% → 72%`, luminous tinted glass at `100%`, dark-mode perceptual gamma compensation, and fixed `50%` readability guardrail for secondary modals/popovers/menus.
   - Theme surface RGB (`#F2F7FF` ice white in Light; `#131C2B` obsidian in Dark) is strictly separated from per-region foreground ink polarity (`16×10` golden-ratio linear-sRGB $Y = c^{2.2}$ sampling, backed by a zero-stall `160×100` offscreen cache on Web).
3. **Default 5-Tier Multi-Layer Shadow Hierarchy (`L0–L4`)**
   - **Contact AO + Negative-Spread Directional Key + Long-Tail Atmospheric Ambient** in cool slate-indigo / obsidian-navy hues — keeping `12px` card gutters completely clean across both GPU analytical Gaussian-CDF shaders and drop-in CSS variables.
4. **iOS 26/27 Elastic Interaction Physics**
   - Outward elastic press swell (`1.045–1.06×`) with crystal clarity morph, two-endpoint coupled `FluidAxis` jelly capsules, and refractive slider thumbs — auto-halting at **0.0% idle CPU/GPU**.
5. **15 Hard-Won Production Pitfalls + 11-Point Mandatory QA Checklist**
   - Prevents offscreen `clip: true` black boxes, post-blur refraction erasure, missing `±0.5` SVG displacement scale factor, `webkitBackdropFilter` alias clobbering, dual-zone bevel ghosting, `#999999` mid-gray traps, and missing accessibility fallbacks.

---

## Installation

`SKILL.md` and `references/` live at the repository root so both CLI installers and direct `git clone` work out of the box:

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

- *"Use `liquid-glass-ui` to build a web dashboard with genuine curved Snell edge refraction, chromatic dispersion, L0–L4 multi-layer shadows, Light/Dark switching, 0–100% opacity slider, and an elastic jelly navigation pill."*
- *"Audit and upgrade my existing cards with `liquid-glass-ui` so adjacent 12px gutters stay clean and L1/L3+/L4 elevation hierarchy is unmistakable."*
- *"Follow `liquid-glass-ui` (`optical-shader-glsl.md`) to implement an iGPU-friendly Dual-Kawase Liquid Glass & 3-layer Gaussian-CDF shadow pass in our OpenGL / WebGL2 renderer."*

---

## Platform & Browser Support Matrix

| Platform / Engine | Strategy | Refraction & Dispersion | Shadows & Physics |
| --- | --- | :---: | :---: |
| **OpenGL 3.3 / GLES 3.0 / WebGL2 / WGSL / Metal** | Inline local capture + Dual-Kawase + single-pass optical shader | ✅ Full 3D Snell + RGB dispersion | ✅ Analytical 3-layer Gaussian-CDF + `FluidAxis` |
| **macOS 13–26+ Native** | OS-native `NSGlassEffectView` / `NSVisualEffectView` (Plan B) | ✅ Native macOS Liquid Glass | ✅ Native shadows + Accessibility policy sync |
| **Chrome / Edge / Arc / Brave / Electron / WebView2** | Single-stream SVG `<filter>` (`backdrop-filter: url(#...)`) + viewport culling | ✅ Live DOM curved refraction + dispersion | ✅ CSS `L0–L4` shadows + JS `FluidAxis` |
| **Safari / Firefox (Pure DOM)** | Graceful CSS `backdrop-filter: blur() saturate()` + inner caustic + Fresnel rim | ⚠️ Engine does not yet support SVG `url(#...)` in `backdrop-filter` (use WebGL2 for cross-browser refraction) | ✅ Full shadows, Fresnel rim, physics & adaptive ink |

---

## Repository Structure (Progressive Disclosure)

| File | Purpose |
| --- | --- |
| [`SKILL.md`](./SKILL.md) | Master workflow: platform decision matrix, non-negotiable optical rules, `L0–L4` shadow table, and 5-step implementation guide |
| [`references/web-html-css.md`](./references/web-html-css.md) | Complete Web / HTML / CSS toolkit: theme/ink decoupled CSS tokens, 1.25px Fresnel rim, **zero-seam 60fps single-stream Snell + dispersion SVG engine**, `160×100` cached ink detector, and `FluidAxis` |
| [`references/optical-shader-glsl.md`](./references/optical-shader-glsl.md) | Production GLSL 330 / ES 300 pipeline: Dual-Kawase blur, squircle SDF, ~85% flat interior fast path, non-inverting Snell refraction, zero-mean dispersion carry, and persistent backdrop caches |
| [`references/multi-layer-shadows.md`](./references/multi-layer-shadows.md) | Analytical 3-layer Gaussian-CDF shadow math, premultiplied energy-conserving composition, small-widget scaling, outer feathering, and drop-in CSS `L0–L4` shadow tokens |
| [`references/interaction-and-adaptive-ink.md`](./references/interaction-and-adaptive-ink.md) | iOS 26/27 elastic press swell & crystal morph, two-endpoint `FluidAxis` jelly capsule physics, deterministic vs. video hysteresis adaptive ink, and independent multi-overlay polarity |
| [`references/pitfalls-and-qa-checklist.md`](./references/pitfalls-and-qa-checklist.md) | 15 production regression pitfalls + mandatory 11-point visual, refraction, and performance QA checklist |

---

## Credits & License

- Distilled from real-world optical & iGPU engineering in [**PortCanvas**](https://github.com/JvKan9Zz/PortCanvas).
- Released under the [MIT License](./LICENSE).
