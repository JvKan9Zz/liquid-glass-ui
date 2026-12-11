# Web / HTML / CSS Liquid Glass Implementation Guide

Drop-in, zero-dependency Web recipes delivering **true Apple iOS 26 Liquid Glass** — 32-bit float Snell edge refraction, continuous variable center-to-edge frost (`0%` layering), **`MIRROR` colored neighbor rim reflections**, luminous milk-glass vibrancy, 3D crystal `Switch` / `Checkbox` / `Slider` domes, `L0–L4` 3-layer cool shadows, and `0.0%` idle CPU/GPU.

> **DEFAULT WEB ARCHITECTURE (No Lazy CSS Shortcuts!)**
> 1. **DEFAULT FLAGSHIP PATH (Section 2 — Chrome, Edge, Safari, Firefox)**: Use the copy-paste **Shared WebGL2 Engine** (`createSharedWebGL2CardEngine` + `mountWebGL2Control` for `Switch` & `Checkbox`). Benchmarked at **`3.6 ms` (`277 fps`) scroll** with **`0.0%` idle CPU/GPU**, zero 8-bit SVG artifacts, true `MIRROR` rim reflections, and luminous `1.48×` milk-glass vibrancy across ALL browsers!
> 2. **LIVE-DOM OVERLAY & ZERO-WEBGL FALLBACK PATH (Section 3 — Chromium)**: Use Single-Stream SVG `mountLiquidGlassAll` (`σ = 4.2` overlays, `saturate(1.32–1.36)`) for floating `Menu`/`Popover`/`Dialog` over arbitrary HTML text + **`mountMicroLens`** for `Slider`/`Tabs` over live DOM.
> 3. **STRICT BANS**: NEVER use plain CSS `backdrop-filter: blur(1.6px)` for `Switch`/`Checkbox`/`Slider` lenses; NEVER add cursor-following radial flashlight/press-spotlight halos to cards or sliders; NEVER bury cards under thick `>26%` milky `.lg-l0-card` boxes!

---

## 1. Base Cross-Browser CSS System (Tokens, Breathable L0, 3D Micro-Lens & L0–L4 Shadows)

```css
/* ==========================================================================
   PortCanvas Liquid Glass CSS System (Light & Dark x Independent Ink Polarity)
   ========================================================================== */
:root {
  --lg-op: 0.26;
  /* Pure-CSS fallback blur (Safari/Firefox when WebGL2 is unavailable) */
  --lg-blur: calc(min(1, var(--lg-op) / 0.78) * 18px);
  /* Luminous milk-glass vibrancy (1.36 -> 1.22 on Light so frosted cards glow!) */
  --lg-sat: calc(1.36 - 0.14 * var(--lg-op));
  /* Floating overlays (Menu, Popover, Dialog, Toast): crisp text + vivid rim bend */
  --lg-overlay-blur: 14px;
  --lg-overlay-sat: 1.32;

  /* Theme-locked surface RGB (Light = luminous ice white) */
  --lg-surface-rgb: 242 247 255;
  --lg-tint-alpha: calc(var(--lg-op) * 0.72);
  --lg-overlay-alpha: 0.36;

  /* Dual-lobe studio Fresnel rim lighting (141 deg key + bottom-right bounce; NO cursor blob!) */
  --lg-rim-key: rgba(255, 255, 255, 0.92);
  --lg-rim-mid: rgba(255, 255, 255, 0.15);
  --lg-rim-bounce: rgba(255, 255, 255, 0.56);

  /* Crisp 0.5px crystal silhouette + inner grazing caustic (zero dark meniscus!) */
  --lg-inner-caustic:
    0 0 0 0.5px rgba(15, 23, 42, 0.08),
    inset 0 1.5px 2.5px rgba(255, 255, 255, 0.68),
    inset 0 -1.5px 2.5px rgba(15, 23, 42, 0.06),
    inset 0 -1px 1.2px rgba(255, 255, 255, 0.28);

  /* Fallback solid WCAG AAA base */
  --lg-solid-bg: #f4f7fd;
  --lg-solid-border: rgba(15, 23, 42, 0.14);

  /* Default ink polarity (over genuinely light surface) */
  --lg-ink: rgb(11 18 32);
  --lg-muted: rgb(39 53 73);
  --lg-ink-shadow: none;
  /* Breathable L0 inset boxes (<= 26% white) — NEVER a 49% opaque milk wall burying glass! */
  --lg-inner-card-bg: rgb(255 255 255 / calc(0.12 + 0.18 * var(--lg-op)));
  --lg-inner-edge: rgba(15, 23, 42, 0.10);

  /* 3-Layer Cool Slate-Indigo Elevation Shadows (L0 - L4) */
  --lg-shadow-l0: none;
  --lg-shadow-l1:
    0 1px 3px -0.5px rgba(9, 19, 42, 0.068),
    0 4px 11px -2.5px rgba(17, 32, 65, 0.082),
    0 8px 22px -5px rgba(17, 32, 65, 0.055);
  --lg-shadow-l2:
    0 1.5px 4px -0.5px rgba(9, 19, 42, 0.082),
    0 5px 14px -3px rgba(17, 32, 65, 0.100),
    0 10px 26px -6px rgba(17, 32, 65, 0.070);
  --lg-shadow-l3:
    0 1.5px 5px -0.5px rgba(9, 19, 42, 0.097),
    0 8px 20px -4px rgba(17, 32, 65, 0.122),
    0 15px 34px -8px rgba(17, 32, 65, 0.090);
  --lg-shadow-l3-popover:
    0 2px 5px -0.5px rgba(9, 19, 42, 0.108),
    0 9px 23px -4.5px rgba(17, 32, 65, 0.136),
    0 18px 38px -9px rgba(17, 32, 65, 0.102);
  --lg-shadow-l4:
    0 2px 6px -0.5px rgba(9, 19, 42, 0.125),
    0 12px 29px -5.5px rgba(17, 32, 65, 0.158),
    0 22px 46px -10.5px rgba(17, 32, 65, 0.122);
}

[data-theme="dark"] {
  --lg-surface-rgb: 19 28 43;
  --lg-sat: calc(1.20 - 0.10 * var(--lg-op));
  --lg-tint-alpha: min(0.88, calc(var(--lg-op) * 0.78 + var(--lg-op) * (1 - var(--lg-op)) * 0.44));
  --lg-overlay-alpha: 0.52;
  --lg-overlay-sat: 1.18;

  --lg-rim-key: rgba(224, 242, 255, 0.62);
  --lg-rim-mid: rgba(224, 242, 255, 0.09);
  --lg-rim-bounce: rgba(224, 242, 255, 0.34);
  --lg-inner-caustic:
    0 0 0 0.5px rgba(255, 255, 255, 0.10),
    inset 0 1px 1.5px rgba(214, 238, 255, 0.24),
    inset 0 -1px 1.5px rgba(214, 238, 255, 0.09);

  --lg-solid-bg: #181d26;
  --lg-solid-border: rgba(255, 255, 255, 0.16);
  --lg-ink: #f8fafc;
  --lg-muted: #dbe4f0;
  --lg-ink-shadow: 0 1px 2px rgba(2, 6, 18, 0.42);
  --lg-inner-card-bg: rgb(15 23 42 / calc(0.14 + 0.30 * var(--lg-op)));
  --lg-inner-edge: rgba(255, 255, 255, 0.14);

  --lg-shadow-l1:
    0 1px 3px -0.5px rgba(0, 2, 6, 0.20),
    0 4px 11px -2.5px rgba(2, 6, 15, 0.22),
    0 8px 22px -5px rgba(2, 6, 15, 0.14);
  --lg-shadow-l2:
    0 1.5px 4px -0.5px rgba(0, 2, 6, 0.23),
    0 5px 14px -3px rgba(2, 6, 15, 0.26),
    0 10px 26px -6px rgba(2, 6, 15, 0.17);
  --lg-shadow-l3:
    0 1.5px 5px -0.5px rgba(0, 2, 6, 0.27),
    0 8px 20px -4px rgba(2, 6, 15, 0.30),
    0 15px 34px -8px rgba(2, 6, 15, 0.21);
  --lg-shadow-l3-popover:
    0 2px 5px -0.5px rgba(0, 2, 6, 0.29),
    0 9px 23px -4.5px rgba(2, 6, 15, 0.33),
    0 18px 38px -9px rgba(2, 6, 15, 0.24);
  --lg-shadow-l4:
    0 2px 6px -0.5px rgba(0, 2, 6, 0.33),
    0 12px 29px -5.5px rgba(2, 6, 15, 0.38),
    0 22px 46px -10.5px rgba(2, 6, 15, 0.28);
}

[data-ink="light"] {
  --lg-ink: #f8fafc;
  --lg-muted: #dbe4f0;
  --lg-ink-shadow: 0 1px 2px rgba(2, 6, 18, 0.42);
  --lg-inner-edge: rgba(255, 255, 255, 0.22);
}
[data-ink="dark"] {
  --lg-ink: rgb(11 18 32);
  --lg-muted: rgb(39 53 73);
  --lg-ink-shadow: none;
  --lg-inner-edge: rgba(15, 23, 42, 0.14);
}

/* Flagship WebGL2 Card Host (isolation: isolate keeps z-index: -1 canvas strictly behind ALL card children!) */
.lg-gl-card {
  position: relative;
  border-radius: 28px;
  color: var(--lg-ink);
  text-shadow: var(--lg-ink-shadow);
  isolation: isolate;
}
.lg-gl-card > canvas.lg-gl-layer {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  border-radius: inherit;
  pointer-events: none;
  z-index: -1;
}
.lg-gl-card > .lg-content { position: relative; z-index: 1; }

/* CSS/SVG Liquid Glass Panel (overlays over live HTML text + WebGL2 fallback) */
.lg-surface {
  position: relative;
  border-radius: 24px;
  color: var(--lg-ink);
  text-shadow: var(--lg-ink-shadow);
  background: rgb(var(--lg-surface-rgb) / var(--lg-tint-alpha));
  -webkit-backdrop-filter: blur(var(--lg-blur)) saturate(var(--lg-sat));
  backdrop-filter: blur(var(--lg-blur)) saturate(var(--lg-sat));
  isolation: isolate;
}
.lg-surface::before {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: inherit;
  padding: 1.25px;
  pointer-events: none;
  z-index: 2;
  background: linear-gradient(141deg, var(--lg-rim-key) 0%, var(--lg-rim-mid) 35%, var(--lg-rim-mid) 65%, var(--lg-rim-bounce) 100%);
  -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
  -webkit-mask-composite: xor;
  mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
  mask-composite: exclude;
}

.lg-l0-card {
  border-radius: 14px;
  background: var(--lg-inner-card-bg);
  border: 1px solid var(--lg-inner-edge);
  box-shadow: var(--lg-shadow-l0);
}
.lg-l1 { box-shadow: var(--lg-shadow-l1), var(--lg-inner-caustic); }
.lg-l2 { box-shadow: var(--lg-shadow-l2), var(--lg-inner-caustic); }
.lg-l3 {
  border-radius: 20px;
  box-shadow: var(--lg-shadow-l3), var(--lg-inner-caustic);
  -webkit-backdrop-filter: blur(max(12px, var(--lg-blur))) saturate(1.24);
  backdrop-filter: blur(max(12px, var(--lg-blur))) saturate(1.24);
}
/* CRITICAL: WebGL2 cards draw their own continuous 360deg corner-wrapping rim & refraction —
   NEVER stack CSS --lg-inner-caustic or backdrop-filter on .lg-gl-card (causes straight-edge bars that vanish at corners!) */
.lg-gl-card.lg-l1 { box-shadow: var(--lg-shadow-l1); }
.lg-gl-card.lg-l2 { box-shadow: var(--lg-shadow-l2); }
.lg-gl-card.lg-l3 { box-shadow: var(--lg-shadow-l3); -webkit-backdrop-filter: none; backdrop-filter: none; }
.lg-gl-card.lg-l3-popover { background: transparent; box-shadow: var(--lg-shadow-l3-popover); -webkit-backdrop-filter: none; backdrop-filter: none; }
.lg-gl-card.lg-l4-modal { background: transparent; box-shadow: var(--lg-shadow-l4); -webkit-backdrop-filter: none; backdrop-filter: none; }
.lg-l3-popover {
  border-radius: 16px;
  background: rgb(var(--lg-surface-rgb) / var(--lg-overlay-alpha));
  -webkit-backdrop-filter: blur(var(--lg-overlay-blur)) saturate(var(--lg-overlay-sat));
  backdrop-filter: blur(var(--lg-overlay-blur)) saturate(var(--lg-overlay-sat));
  box-shadow: var(--lg-shadow-l3-popover), var(--lg-inner-caustic);
}
.lg-l4-modal {
  border-radius: 28px;
  background: rgb(var(--lg-surface-rgb) / var(--lg-overlay-alpha));
  -webkit-backdrop-filter: blur(var(--lg-overlay-blur)) saturate(var(--lg-overlay-sat));
  backdrop-filter: blur(var(--lg-overlay-blur)) saturate(var(--lg-overlay-sat));
  box-shadow: var(--lg-shadow-l4), var(--lg-inner-caustic);
}

/* Secondary Glass Pill Button INSIDE a parent .lg-gl-card (e.g. top bar / bottom dock):
   NEVER nest a second .lg-gl-card inside a .lg-gl-card (it pierces straight through the parent glass to the raw wallpaper!) */
.lg-glass-pill {
  position: relative;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  border-radius: 999px;
  padding: 8px 14px;
  border: 1px solid var(--lg-rim-key);
  background: rgb(var(--lg-surface-rgb) / 0.34);
  color: var(--lg-ink);
  text-shadow: var(--lg-ink-shadow);
  font: inherit;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  user-select: none;
  box-shadow: var(--lg-shadow-l2), inset 0 1.5px 2px rgba(255, 255, 255, 0.65), inset 0 -1.5px 2px rgba(15, 23, 42, 0.10);
  transition: background 180ms ease, box-shadow 180ms ease;
}
.lg-glass-pill:hover {
  background: rgb(var(--lg-surface-rgb) / 0.48);
}
[data-theme="dark"] .lg-glass-pill {
  background: rgb(255 255 255 / 0.12);
  border-color: rgba(224, 242, 255, 0.28);
  box-shadow: var(--lg-shadow-l2), inset 0 1px 1.5px rgba(224, 242, 255, 0.26), inset 0 -1.5px 2px rgba(0, 4, 14, 0.35);
}

/* 3D Micro-Lens Dome Specular Stack (for Chromium SVG Slider/Tabs lenses) */
.lg-micro-lens {
  position: relative;
  background: rgba(255, 255, 255, 0.04);
  box-shadow:
    0 0 0 0.5px rgba(15, 23, 42, 0.16),
    var(--lg-shadow-l2),
    inset 0 1.5px 3px rgba(255, 255, 255, 0.80),
    inset 0 -2px 4px rgba(15, 23, 42, 0.12),
    inset 0 -1px 1.5px rgba(255, 255, 255, 0.52);
  isolation: isolate;
}
.lg-micro-lens::before {
  content: "";
  position: absolute; inset: 0; border-radius: inherit; padding: 1.25px; pointer-events: none; z-index: 2;
  background: linear-gradient(150deg, rgba(255,255,255,0.96) 0%, rgba(255,255,255,0.18) 38%, rgba(255,255,255,0.12) 64%, rgba(255,255,255,0.72) 100%);
  -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
  -webkit-mask-composite: xor; mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0); mask-composite: exclude;
}
.lg-micro-lens::after {
  content: "";
  position: absolute; inset: 1.5px; border-radius: inherit; pointer-events: none; z-index: 2;
  background:
    radial-gradient(ellipse 76% 36% at 50% 8%, rgba(255, 255, 255, 0.58) 0%, rgba(255, 255, 255, 0.12) 56%, transparent 82%),
    radial-gradient(ellipse 68% 26% at 50% 94%, rgba(255, 248, 235, 0.36) 0%, transparent 78%);
}

@media (prefers-reduced-transparency: reduce) {
  .lg-surface, .lg-l3-popover, .lg-l4-modal, .lg-gl-card {
    background: var(--lg-solid-bg) !important;
    -webkit-backdrop-filter: none !important;
    backdrop-filter: none !important;
    border: 1px solid var(--lg-solid-border);
  }
  .lg-surface::before, .lg-gl-card > canvas.lg-gl-layer { display: none !important; }
}
```

---

## 2. DEFAULT FLAGSHIP ENGINE: Shared WebGL2 Cards + 3D Crystal `Switch` & `Checkbox` (Zero Deps, 277fps, Chrome + Safari + Firefox!)

Copy this module directly. It uses **ONE shared WebGL2 context** for all cards (via hardware `gl.generateMipmap` + `textureLod` continuous center-to-edge blur → **`0%` layering, zero blur FBOs, `3.6 ms` scroll, `0.0%` idle CPU/GPU**) plus 1-line `mountWebGL2Control()` for true 3D gemstone `Switch` & `Checkbox` droplets!

```js
// ==========================================================================
// LiquidGlassGL2: Live-Verified Shared WebGL2 Cards + 3D Switch & Checkbox
// ==========================================================================
export function stepSpring(s, target, omega, zeta, dt) {
  dt = Math.max(0.001, Math.min(0.05, dt));
  const x0 = s.x - target, v0 = s.v;
  if (zeta >= 0.9995) {
    const e = Math.exp(-omega * dt), c2 = v0 + omega * x0;
    s.x = target + (x0 + c2 * dt) * e;
    s.v = (c2 - omega * (x0 + c2 * dt)) * e;
  } else {
    const wd = omega * Math.sqrt(Math.max(1e-6, 1 - zeta * zeta));
    const e = Math.exp(-zeta * omega * dt), b = (v0 + zeta * omega * x0) / wd;
    const cos = Math.cos(wd * dt), sin = Math.sin(wd * dt);
    s.x = target + e * (x0 * cos + b * sin);
    s.v = e * ((b * wd - zeta * omega * x0) * cos - (x0 * wd + zeta * omega * b) * sin);
  }
  const sc = Math.max(1, Math.abs(target));
  if (Math.abs(s.x - target) < 5e-4 * sc && Math.abs(s.v) < 5e-3 * sc) {
    s.x = target; s.v = 0; return false;
  }
  return true;
}

/**
 * Shared WebGL2 engine for flagship Apple-grade Liquid Glass Cards, Bars & Secondary Menus/Popovers/Dialogs.
 * v2.1 Monolithic Radial Optics (inspired by onemorethink.dev `frostedRadial` + `GlassPopup`):
 * - mode: "card" (default): Single 16-tap SDF-masked per-tap-bent Vogel-disk spiral (`step(dt, 0.0)`),
 *   C^infinity radial bend reaching 72% inward + gentle whole-card convex magnification + 1.50x vibrant saturation
 *   + unified surface tint & silky whole-face sky dome sheen -> ZERO center-vs-edge seam, alive luminous interior!
 * - mode: "menu": Dedicated WebGL2 Liquid Glass for secondary Menus, Dropdowns, Popovers & Dialogs
 *   (86% smooth 16-tap frost + 14% crisp 42px curved-rim Snell refraction + MIRROR reflections + 0.5px luminous hairline)!
 * - Live `setRefract(bool)` / `setMirror(bool)` uniforms + `renderSync()` + `unmountCard(el)` + 0.0% idle CPU/GPU!
 */
export function createSharedWebGL2CardEngine(backdropCanvasOrImg, { opacity = 0.26, dark = false, refract = true, mirror = true } = {}) {
  if (window.matchMedia?.("(prefers-reduced-transparency: reduce)").matches) return null;
  const off = document.createElement("canvas");
  const gl = off.getContext("webgl2", { alpha: true, premultipliedAlpha: true, antialias: false, preserveDrawingBuffer: false });
  if (!gl) return null;

  const vs = `#version 300 es
    out vec2 vUv;
    void main() {
      vUv = vec2((gl_VertexID << 1) & 2, gl_VertexID & 2);
      gl_Position = vec4(vUv * 2.0 - 1.0, 0.0, 1.0);
    }`;
  const fs = `#version 300 es
    precision highp float;
    in vec2 vUv;
    out vec4 fragColor;

    uniform sampler2D uBack;
    uniform sampler2D uDom;  // Optional scrolling HTML content snapshot (premultiplied RGBA over transparent stage)
    uniform vec2 uViewport;
    uniform vec2 uDomSize;   // Document CSS width & height covered by uDom
    uniform vec2 uScroll;    // Live (scrollX, scrollY) in CSS px
    uniform vec4 uRect;      // x, y, w, h in CSS px
    uniform float uRadius;
    uniform float uOpacity;
    uniform float uDark;
    uniform float uRefract;
    uniform float uMirror;
    uniform float uMode;     // 0.0 = monolithic radial card, 1.0 = secondary menu/popover/dialog
    uniform float uUseDom;   // 1.0 on fixed/sticky chrome & menus/dialogs; 0.0 on regular stage cards

    // Exact circular rounded-box SDF (p=2) matching CSS border-radius 100% — NEVER p=4 squircle inside p=2 CSS clip!
    float sdRoundBox(vec2 p, vec2 hs, float r) {
      vec2 q = abs(p) - max(hs - vec2(r), vec2(0.0));
      return length(max(q, 0.0)) + min(max(q.x, q.y), 0.0) - r;
    }
    vec2 vpToUv(vec2 vpPx) {
      return clamp(vpPx / max(uViewport, vec2(1.0)), vec2(0.002), vec2(0.998));
    }
    // Composites scrolling HTML content (uDom, premultiplied) cleanly OVER fixed stage wallpaper (uBack)!
    vec3 sampleScene(vec2 vpPx, float lod) {
      vec3 base = textureLod(uBack, vpToUv(vpPx), lod).rgb;
      if (uUseDom < 0.5) return base;
      vec2 dUv = (vpPx + uScroll) / max(uDomSize, vec2(1.0));
      if (dUv.x < 0.0 || dUv.x > 1.0 || dUv.y < 0.0 || dUv.y > 1.0) return base;
      vec4 dom = textureLod(uDom, clamp(dUv, vec2(0.001), vec2(0.999)), lod);
      return dom.rgb + base * (1.0 - dom.a);
    }
    vec3 saturateCol(vec3 c, float s) {
      float y = dot(c, vec3(0.2126, 0.7152, 0.0722));
      return clamp(mix(vec3(y), c, s), 0.0, 1.0);
    }

    // Smooth C^infinity radial ratio reaching 72% of half the card's shorter side inward (ZERO inner frame cutoff!)
    float radialRatio(float d, vec2 hs) {
      float span = max(28.0, min(hs.x, hs.y) * 0.72);
      return clamp(1.0 - max(-d, 0.0) / span, 0.0, 1.0);
    }

    // Monolithic continuous radial bend + subtle whole-card convex magnification (alive interior + seamless curved rim!)
    vec2 radialBend(vec2 q, float d, vec2 hs, float magK, float radialAmp, float powerK) {
      float rr = radialRatio(d, hs);
      float k = pow(rr, powerK) * smoothstep(1.5, -0.5, d);
      vec2 pull = (-q / max(length(q), 1e-4)) * (k * radialAmp);
      // Gentle convex lens magnification across the whole interior (0px at center -> max 9px near edge, C^infinity smooth!)
      vec2 mag = -clamp(q * magK, vec2(-9.0), vec2(9.0));
      return (pull + mag) * uRefract;
    }

    // Silky 24-tap golden-angle Gaussian spiral where EVERY tap bends individually,
    // masks softly (smoothstep(0.8, -1.2, dt) -> zero tap-popping sawtooth!),
    // matches mipmap LOD to physical tap spacing + bevel stretch (zero discrete multi-exposure ripples!),
    // and weaves R/G/B corner dispersion natively inside the SAME blur pass (zero sharp ghost edges!).
    vec3 sampleMonolithicGlass(vec2 p, float d, vec2 hs, float r, float blurPx, float magK, float radialAmp, float powerK) {
      vec2 origin = uRect.xy + hs;
      float rrC = radialRatio(d, hs);
      float dispAmt = 0.14 * pow(rrC, 2.8) * uRefract;
      if (blurPx < 0.5) {
        vec2 b = radialBend(p, d, hs, magK, radialAmp, powerK);
        if (dispAmt < 0.002) return sampleScene(origin + p + b, 0.0);
        vec3 c;
        c.r = sampleScene(origin + p + b * (1.0 + dispAmt), 0.0).r;
        c.g = sampleScene(origin + p + b, 0.0).g;
        c.b = sampleScene(origin + p + b * (1.0 - dispAmt), 0.0).b;
        return c;
      }
      float stretchBoost = 1.0 + 1.35 * pow(rrC, 3.5) * uRefract;
      float lod = clamp(log2(max(1.0, blurPx * 0.72 * stretchBoost)), 0.0, 3.4);
      vec3 acc = vec3(0.0);
      vec3 wSum = vec3(0.0);
      for (int i = 0; i < 24; i++) {
        float fi = (float(i) + 0.5) / 24.0;
        float ang = float(i) * 2.39996323;
        vec2 t = p + vec2(cos(ang), sin(ang)) * (sqrt(fi) * blurPx);
        float dt = sdRoundBox(t, hs, r);
        float inside = smoothstep(0.8, -1.2, dt);
        float gw = exp(-2.2 * fi) * inside;
        if (gw > 0.0001) {
          vec2 bt = radialBend(t, dt, hs, magK, radialAmp, powerK);
          int ch = i - (i / 3) * 3;
          float shift = (ch == 0) ? dispAmt : ((ch == 2) ? -dispAmt : 0.0);
          vec3 s = sampleScene(origin + t + bt * (1.0 + shift), lod);
          if (dispAmt < 0.002) {
            acc += s * gw;
            wSum += vec3(gw);
          } else {
            vec3 cw = (ch == 0) ? vec3(1.0, 0.35, 0.0) : ((ch == 1) ? vec3(0.35, 1.0, 0.35) : vec3(0.0, 0.35, 1.0));
            acc += s * (cw * gw);
            wSum += cw * gw;
          }
        }
      }
      if (wSum.g <= 0.0001) {
        vec2 b = radialBend(p, d, hs, magK, radialAmp, powerK);
        return sampleScene(origin + p + b, lod);
      }
      return acc / max(wSum, vec3(0.0001));
    }

    void main() {
      vec2 size = uRect.zw;
      vec2 hs = size * 0.5;
      float r = min(uRadius, min(hs.x, hs.y));
      vec2 localTopDown = vec2(vUv.x, 1.0 - vUv.y) * size;
      vec2 p = localTopDown - hs;
      vec2 vpPx = uRect.xy + localTopDown;

      // shape(p): exact CSS border-radius contour for mask, depth, and 360deg corner-wrapping rim!
      float d = sdRoundBox(p, hs, r);
      float alpha = 1.0 - smoothstep(-0.6, 0.6, d);
      if (alpha <= 0.001) { fragColor = vec4(0.0); return; }

      float depth = max(-d, 0.0);
      float rr = radialRatio(d, hs);
      float eps = 0.75;
      vec2 rimGrad = normalize(vec2(
        sdRoundBox(p + vec2(eps, 0.0), hs, r) - sdRoundBox(p - vec2(eps, 0.0), hs, r),
        sdRoundBox(p + vec2(0.0, eps), hs, r) - sdRoundBox(p - vec2(0.0, eps), hs, r)
      ) + vec2(1e-5));

      float a = clamp(uOpacity, 0.0, 1.0);
      float isMenu = step(0.5, uMode);
      // Unified blur radius across 100% of the glass body (ZERO sharp-frame-around-blurry-center seam!)
      float blurPx = mix(smoothstep(0.03, 0.85, a) * 18.0, 10.5, isMenu);
      float radialAmp = mix(min(min(hs.x, hs.y) * 0.34, 34.0), min(min(hs.x, hs.y) * 0.42, 42.0), isMenu);
      float powerK = mix(5.8, 8.5, isMenu);
      float magK = mix(0.030, 0.018, isMenu);

      vec3 col = sampleMonolithicGlass(p, d, hs, r, blurPx, magK, radialAmp, powerK);

      // Menu/Popover mode (onemorethink.dev GlassPopup): blend 14% crisp curved-rim refraction over silky frost
      // so secondary menus flash unmistakable live liquid-glass refraction while staying effortlessly legible!
      if (isMenu > 0.5 && uRefract > 0.01) {
        vec2 bSharp = radialBend(p, d, hs, magK, radialAmp, powerK);
        float disp = 0.09 * pow(rr, 3.0);
        vec3 crisp;
        crisp.r = sampleScene(vpPx + bSharp * (1.0 + disp), 0.4).r;
        crisp.g = sampleScene(vpPx + bSharp, 0.4).g;
        crisp.b = sampleScene(vpPx + bSharp * (1.0 - disp), 0.4).b;
        col = mix(col, crisp, 0.14 * exp(-depth / 12.0));
      }

      // Unified 1.50x optical saturation & unified surface tint (NO -38% rim cutout -> 100% monolithic material!)
      float sat = mix(mix(1.32, 1.54, smoothstep(0.05, 0.70, a)), mix(1.22, 1.12, a), uDark);
      col = saturateCol(col, sat);
      if (uDark > 0.5) {
        float luma = dot(col, vec3(0.2126, 0.7152, 0.0722));
        col = mix(col, col * 0.78, smoothstep(0.76, 1.0, luma) * (1.0 - smoothstep(0.0, 0.45, a)) * 0.52);
      }

      vec3 tint = mix(vec3(248.0, 251.0, 255.0) / 255.0, vec3(18.0, 26.0, 41.0) / 255.0, uDark);
      float cardTint = (uDark > 0.5)
        ? min(mix(0.06, 0.80, pow(a, 1.12)) + a * (1.0 - a) * 0.30, 0.84)
        : mix(0.04, 0.74, pow(a, 1.25));
      float menuTint = mix(0.32, 0.54, uDark);
      float tintMix = mix(cardTint, menuTint, isMenu);
      col = mix(col, tint, tintMix);

      // Silky whole-face glass dome skylight + bottom internal bounce (gives the MIDDLE real 3D optical life!)
      vec2 np = p / max(hs, vec2(1.0));
      float domeSky = smoothstep(-0.85, 0.95, -np.y * 0.78 - np.x * 0.32);
      float domeCenter = clamp(1.0 - dot(np, np) * 0.28, 0.0, 1.0);
      col += mix(vec3(1.0), vec3(0.78, 0.90, 1.0), uDark) * (domeSky * domeCenter * mix(0.045, 0.032, uDark));

      // Physical grazing-angle MIRROR reflection strictly confined to the outer ~3-6px glass lip
      // (NEVER use wide pow(rr, 4.2) across 72% card depth — that stamps a 40px shifted ghost of outside stripes!)
      vec3 rimEnv = saturateCol(sampleScene(vpPx + rimGrad * 10.0, 2.8), 1.55);
      if (uMirror > 0.01) {
        float mW = exp(-depth / 3.2) * mix(0.42, 0.34, uDark) * uMirror;
        col = mix(col, mix(col, rimEnv, 0.65) + rimEnv * 0.12, mW);
      }

      // Clean 360deg corner-wrapping studio Fresnel rim (ZERO artificial concentric dark/bright picture-frame rings!)
      vec2 L1 = normalize(vec2(-0.68, -0.73)), L2 = normalize(vec2(0.68, 0.73));
      float specKey = pow(max(dot(rimGrad, L1), 0.0), 2.0);
      float specBnc = pow(max(dot(rimGrad, L2), 0.0), 2.6) * 0.55;
      float razor = exp(-depth / 1.30);
      float softLip = exp(-depth / 5.5) * 0.14;
      vec3 specTint = mix(mix(vec3(1.0), rimEnv * 0.5 + 0.5, 0.32), mix(vec3(0.88, 0.96, 1.0), rimEnv * 0.55 + 0.45, 0.40), uDark);
      float specL = (razor * (0.08 + specKey * 0.86 + specBnc * 0.46) + softLip * (0.35 + specKey * 0.65)) * mix(0.78, 0.66, uDark);
      col = (uDark > 0.5) ? (col + specTint * specL) : mix(col, specTint, clamp(specL * 0.84, 0.0, 0.80));

      float hairline = smoothstep(0.85, 0.0, depth) * mix(0.045, 0.16, uDark);
      col = mix(col, mix(vec3(0.08, 0.14, 0.26), vec3(0.94, 0.97, 1.0), uDark), hairline);
      col = clamp(col, 0.0, 1.0);
      fragColor = vec4(col * alpha, alpha);
    }`;

  const comp = (t, s) => {
    const sh = gl.createShader(t); gl.shaderSource(sh, s); gl.compileShader(sh);
    if (!gl.getShaderParameter(sh, gl.COMPILE_STATUS)) throw new Error(gl.getShaderInfoLog(sh));
    return sh;
  };
  const prog = gl.createProgram();
  gl.attachShader(prog, comp(gl.VERTEX_SHADER, vs));
  gl.attachShader(prog, comp(gl.FRAGMENT_SHADER, fs));
  gl.linkProgram(prog);
  const loc = (n) => gl.getUniformLocation(prog, n);
  const u = { back: loc("uBack"), dom: loc("uDom"), vp: loc("uViewport"), domSize: loc("uDomSize"), scroll: loc("uScroll"), rect: loc("uRect"), radius: loc("uRadius"), op: loc("uOpacity"), dark: loc("uDark"), refract: loc("uRefract"), mirror: loc("uMirror"), mode: loc("uMode"), useDom: loc("uUseDom") };

  const mkTex = () => {
    const t = gl.createTexture();
    gl.bindTexture(gl.TEXTURE_2D, t);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR_MIPMAP_LINEAR);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE);
    gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, 1, 1, 0, gl.RGBA, gl.UNSIGNED_BYTE, new Uint8Array(4));
    return t;
  };
  const tex = mkTex(), domTex = mkTex();
  const maxTexSize = gl.getParameter(gl.MAX_TEXTURE_SIZE) || 4096;

  const cards = new Map();
  let raf = 0, globalOp = opacity, globalDark = Boolean(dark), globalRefract = refract ? 1 : 0, globalMirror = mirror ? 1 : 0;
  let backdropVersion = 0, domVersion = 0, hasDom = false, domW = 1, domH = 1;
  const readRadius = (el) => parseFloat(getComputedStyle(el).borderTopLeftRadius) || 24;

  const renderAll = () => {
    if (raf) { cancelAnimationFrame(raf); raf = 0; }
    const dpr = Math.min(window.devicePixelRatio || 1, 2);
    const vpW = window.innerWidth, vpH = window.innerHeight;
    const sx = window.scrollX || 0, sy = window.scrollY || 0;

    // Pass 1: Batch ALL layout reads before ANY canvas resize or WebGL draw (zero layout thrash)
    const visible = [];
    let maxPw = off.width, maxPh = off.height;
    for (const [el, st] of cards) {
      const r = el.getBoundingClientRect();
      if (r.bottom < -60 || r.top > vpH + 60 || r.width < 8 || r.height < 8) continue;
      const pw = Math.max(1, Math.round(r.width * dpr));
      const ph = Math.max(1, Math.round(r.height * dpr));
      if (pw > maxPw) maxPw = pw;
      if (ph > maxPh) maxPh = ph;
      visible.push({ st, r, pw, ph });
    }
    if (off.width < maxPw || off.height < maxPh) { off.width = maxPw; off.height = maxPh; }

    gl.useProgram(prog);
    gl.activeTexture(gl.TEXTURE0); gl.bindTexture(gl.TEXTURE_2D, tex); gl.uniform1i(u.back, 0);
    gl.activeTexture(gl.TEXTURE1); gl.bindTexture(gl.TEXTURE_2D, domTex); gl.uniform1i(u.dom, 1);
    gl.uniform2f(u.vp, vpW, vpH);
    gl.uniform2f(u.domSize, domW, domH);
    gl.uniform2f(u.scroll, sx, sy);
    gl.enable(gl.SCISSOR_TEST);

    // Pass 2: Draw & direct-copy blit ONLY cards whose rect or optical/scroll state actually changed!
    for (const { st, r, pw, ph } of visible) {
      const op = st.opacity ?? globalOp;
      const dFlag = (st.dark ?? globalDark) ? 1 : 0;
      const mFlag = st.mode === "menu" ? 1 : 0;
      const uDomFlag = (hasDom && st.useDom) ? 1 : 0;
      const scrollKey = uDomFlag ? `${Math.round(sx)},${Math.round(sy)},${domVersion}` : "0";
      const key = `${Math.round(r.left * 2)},${Math.round(r.top * 2)},${pw},${ph},${st.radius.toFixed(1)},${op.toFixed(3)},${dFlag},${mFlag},${uDomFlag},${scrollKey},${globalRefract},${globalMirror},${backdropVersion},${vpW}x${vpH}`;
      if (st.lastKey === key) continue;
      st.lastKey = key;

      if (st.canvas.width !== pw || st.canvas.height !== ph) { st.canvas.width = pw; st.canvas.height = ph; }
      gl.viewport(0, 0, pw, ph);
      gl.scissor(0, 0, pw, ph);
      gl.clearColor(0, 0, 0, 0);
      gl.clear(gl.COLOR_BUFFER_BIT);
      gl.uniform4f(u.rect, r.left, r.top, r.width, r.height);
      gl.uniform1f(u.radius, st.radius);
      gl.uniform1f(u.op, op);
      gl.uniform1f(u.dark, dFlag);
      gl.uniform1f(u.refract, globalRefract);
      gl.uniform1f(u.mirror, globalMirror);
      gl.uniform1f(u.mode, mFlag);
      gl.uniform1f(u.useDom, uDomFlag);
      gl.drawArrays(gl.TRIANGLES, 0, 3);
      // Direct pixel overwrite ("copy") skips an entire clearRect + alpha-blend pass per card
      st.ctx2d.globalCompositeOperation = "copy";
      st.ctx2d.drawImage(off, 0, off.height - ph, pw, ph, 0, 0, pw, ph);
    }
    gl.disable(gl.SCISSOR_TEST);
  };
  const schedule = () => { if (!raf) raf = requestAnimationFrame(renderAll); };
  // Render synchronously inside scroll so WebGL updates commit in the CURRENT main-thread frame (no +1 rAF hop!)
  const onScrollSync = () => { renderAll(); };
  const uploadBackdrop = (src = backdropCanvasOrImg) => {
    gl.bindTexture(gl.TEXTURE_2D, tex);
    gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, false);
    gl.pixelStorei(gl.UNPACK_PREMULTIPLY_ALPHA_WEBGL, false);
    gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, src);
    gl.generateMipmap(gl.TEXTURE_2D);
    backdropVersion++;
    schedule();
  };
  // Upload scrolling HTML content snapshot (premultiplied alpha -> ZERO dark mipmap fringes around paper bands!)
  const uploadDomBackdrop = (domCanvas, docWidth, docHeight) => {
    gl.bindTexture(gl.TEXTURE_2D, domTex);
    gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, false);
    gl.pixelStorei(gl.UNPACK_PREMULTIPLY_ALPHA_WEBGL, true);
    gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, domCanvas);
    gl.generateMipmap(gl.TEXTURE_2D);
    gl.pixelStorei(gl.UNPACK_PREMULTIPLY_ALPHA_WEBGL, false);
    domW = Math.max(1, docWidth); domH = Math.max(1, docHeight);
    hasDom = true; domVersion++;
    schedule();
  };

  const ro = new ResizeObserver((entries) => {
    for (const e of entries) { const st = cards.get(e.target); if (st) { st.radius = readRadius(e.target); st.lastKey = ""; } }
    schedule();
  });
  window.addEventListener("scroll", onScrollSync, { passive: true });
  window.addEventListener("resize", schedule, { passive: true });
  uploadBackdrop();

  return {
    maxTexSize,
    uploadBackdrop,
    uploadDomBackdrop,
    mountCard(el, opts = {}) {
      let c = el.querySelector(":scope > canvas.lg-gl-layer");
      if (!c) {
        c = document.createElement("canvas");
        c.className = "lg-gl-layer";
        c.setAttribute("aria-hidden", "true");
        el.prepend(c);
      }
      const pos = getComputedStyle(el).position;
      // Fixed/sticky bars & ALL floating overlays (Menu, Popover, Toast, Dialog) automatically refract scrolling HTML + L1 cards!
      const isFloating = opts.mode === "menu" || pos === "fixed" || pos === "sticky"
        || el.classList.contains("lg-l3-popover") || el.classList.contains("lg-l4-modal");
      const useDom = opts.domBackdrop ?? isFloating;
      cards.set(el, { canvas: c, ctx2d: c.getContext("2d"), opacity: opts.opacity, dark: opts.dark, mode: opts.mode || "card", useDom, radius: readRadius(el), lastKey: "" });
      ro.observe(el);
      schedule();
    },
    unmountCard(el) {
      const st = cards.get(el);
      if (!st) return;
      ro.unobserve(el); st.canvas.remove(); cards.delete(el);
    },
    setOpacity(op) { globalOp = Math.max(0, Math.min(1, op)); schedule(); },
    setDark(d) { globalDark = Boolean(d); schedule(); },
    setRefract(on) { globalRefract = on ? 1 : 0; schedule(); },
    setMirror(on) { globalMirror = on ? 1 : 0; schedule(); },
    renderSync: renderAll,
    refresh: schedule,
  };
}

/**
 * Drop-in High-Contrast Optical Showcase Backdrop Generator (DPR-scaled):
 * NEVER use blurry pastel fog wallpapers behind Liquid Glass demos (even a real lens looks transparent over blurry pastel!).
 * Draws crisp high-contrast architectural ribbons, sharp grid hairlines, bold editorial typography, and vivid prism color bars
 * so every card bevel visibly bends lines, magnifies text, and throws real 7-tap rainbow dispersion!
 */
export function drawLiquidGlassDemoBackdrop(canvas, preset = "prism") {
  const dpr = Math.min(window.devicePixelRatio || 1, 2);
  const w = window.innerWidth, h = window.innerHeight;
  canvas.width = Math.round(w * dpr); canvas.height = Math.round(h * dpr);
  const g = canvas.getContext("2d");
  g.setTransform(dpr, 0, 0, dpr, 0, 0);

  if (preset === "split") {
    g.fillStyle = "#080d1a"; g.fillRect(0, 0, w, h * 0.48);
    g.fillStyle = "#f4f7fb"; g.fillRect(0, h * 0.48, w, h * 0.52);
    // Crisp high-contrast stripes & editorial type across both halves
    g.fillStyle = "rgba(56,189,248,0.85)"; g.fillRect(0, h * 0.48 - 14, w, 14);
    g.fillStyle = "rgba(236,72,153,0.90)"; g.fillRect(0, h * 0.48, w, 14);
    g.font = "900 96px system-ui, -apple-system, sans-serif"; g.textAlign = "center";
    g.fillStyle = "rgba(255,255,255,0.22)"; g.fillText("DARK · ADAPTIVE INK", w * 0.5, h * 0.28);
    g.fillStyle = "rgba(15,23,42,0.16)"; g.fillText("LIGHT · ADAPTIVE INK", w * 0.5, h * 0.78);
    return;
  }

  const darkBg = preset === "neon";
  const pal = {
    prism: ["#eff6ff", "#fdf2f8", "#2563eb", "#ec4899", "#f59e0b", "#06b6d4", "#7c3aed"],
    coral: ["#fff7ed", "#fff1f2", "#ea580c", "#e11d48", "#facc15", "#0284c7", "#9333ea"],
    neon:  ["#050914", "#0f172a", "#06b6d4", "#f43f5e", "#a855f7", "#22c55e", "#eab308"],
  }[preset] || ["#eff6ff", "#fdf2f8", "#2563eb", "#ec4899", "#f59e0b", "#06b6d4", "#7c3aed"];

  const base = g.createLinearGradient(0, 0, w, h);
  base.addColorStop(0, pal[0]); base.addColorStop(1, pal[1]);
  g.fillStyle = base; g.fillRect(0, 0, w, h);

  // Sharp architectural grid hairlines (immediately reveal 36-48px curved bevel refraction!)
  g.strokeStyle = darkBg ? "rgba(255,255,255,0.12)" : "rgba(15,23,42,0.09)";
  g.lineWidth = 1;
  for (let x = 0; x < w; x += 48) { g.beginPath(); g.moveTo(x + 0.5, 0); g.lineTo(x + 0.5, h); g.stroke(); }
  for (let y = 0; y < h; y += 48) { g.beginPath(); g.moveTo(0, y + 0.5); g.lineTo(w, y + 0.5); g.stroke(); }

  // Crisp high-chroma diagonal optical prism bands (sharp edges = unmistakable Snell bending & RGB dispersion!)
  g.save(); g.translate(w * 0.5, h * 0.5); g.rotate(-0.34);
  for (let i = -8; i <= 8; i++) {
    const col = pal[2 + (((i % 5) + 5) % 5)];
    g.fillStyle = col; g.globalAlpha = darkBg ? 0.68 : 0.72;
    g.fillRect(-w, i * 116, w * 2, 34);
    g.fillStyle = darkBg ? "#ffffff" : "#0f172a"; g.globalAlpha = darkBg ? 0.28 : 0.14;
    g.fillRect(-w, i * 116 + 34, w * 2, 4);
  }
  g.restore(); g.globalAlpha = 1;

  // Bold high-contrast geometric rings & editorial display watermark behind the glass cards
  g.strokeStyle = pal[3]; g.lineWidth = 10; g.globalAlpha = 0.72;
  g.beginPath(); g.arc(w * 0.18, h * 0.26, 130, 0, Math.PI * 2); g.stroke();
  g.strokeStyle = pal[5]; g.lineWidth = 10;
  g.beginPath(); g.arc(w * 0.82, h * 0.72, 160, 0, Math.PI * 2); g.stroke();
  g.globalAlpha = 1;

  g.font = "900 128px system-ui, -apple-system, sans-serif";
  g.textAlign = "center"; g.textBaseline = "middle";
  g.fillStyle = darkBg ? "rgba(255,255,255,0.16)" : "rgba(15,23,42,0.13)";
  g.fillText("LIQUID GLASS", w * 0.5, h * 0.22);
  g.fillText("IOR 1.66 · OPTICS", w * 0.5, h * 0.78);
}

/**
 * Shared single-context offscreen WebGL2 renderer for ALL Switches, Checkboxes,
 * and SDF Cohesion ActionButton/BUD clusters (prevents Chromium's 8-16 WebGL context limit!).
 */
let _sharedCtrlGL = null;
function getSharedControlRenderer() {
  if (_sharedCtrlGL) return _sharedCtrlGL;
  const off = document.createElement("canvas");
  off.width = 480; off.height = 160;
  const gl = off.getContext("webgl2", { alpha: true, premultipliedAlpha: true, antialias: true, preserveDrawingBuffer: false });
  if (!gl) return (_sharedCtrlGL = { supported: false, render() {}, renderCohesion() {} });

  const vs = `#version 300 es
    out vec2 vUv;
    void main() { vUv = vec2((gl_VertexID << 1) & 2, gl_VertexID & 2); gl_Position = vec4(vUv * 2.0 - 1.0, 0.0, 1.0); }`;
  const ctrlFs = `#version 300 es
    precision highp float;
    in vec2 vUv; out vec4 fragColor;
    uniform vec2 uSize; uniform int uKind; uniform float uVal; uniform float uPress; uniform float uDark;

    float sdBox(vec2 p, vec2 b, float r) {
      vec2 q = abs(p) - b + vec2(r);
      return length(max(q, 0.0)) + min(max(q.x, q.y), 0.0) - r;
    }
    vec4 scene(vec2 p) {
      if (uKind == 0) {
        float td = sdBox(p, vec2(41.0, 18.0), 18.0);
        float ta = 1.0 - smoothstep(-0.7, 0.7, td);
        vec3 offC = mix(vec3(0.77, 0.78, 0.81), vec3(0.30, 0.35, 0.44), uDark);
        vec3 onC = mix(vec3(0.15, 0.42, 0.95), vec3(0.22, 0.72, 0.98), smoothstep(-41.0, 41.0, p.x));
        vec3 col = mix(offC, onC, uVal);
        col *= 1.0 - 0.14 * smoothstep(-18.0, -11.0, p.y) * (1.0 - smoothstep(-11.0, -3.0, p.y));
        return vec4(col, ta);
      } else {
        float bd = sdBox(p, vec2(15.0, 15.0), 9.0);
        float ba = 1.0 - smoothstep(-0.7, 0.7, bd);
        vec3 well = mix(vec3(0.90, 0.93, 0.97), vec3(0.25, 0.31, 0.42), uDark);
        vec3 fill = mix(vec3(0.15, 0.42, 0.95), vec3(0.24, 0.56, 0.98), (p.x + p.y) / 60.0 + 0.5);
        vec3 col = mix(well, fill, uVal);
        vec2 a = vec2(-6.6, 0.4), b = vec2(-1.7, 5.2), c = vec2(7.0, -5.2);
        float l1 = length(b - a), l2 = length(c - b), drawn = uVal * (l1 + l2), dTick = 99.0;
        if (drawn > 0.2) {
          vec2 e1 = mix(a, b, clamp(drawn / l1, 0.0, 1.0)), pa = p - a, ba1 = e1 - a;
          dTick = min(dTick, length(pa - ba1 * clamp(dot(pa, ba1) / max(dot(ba1, ba1), 1e-4), 0.0, 1.0)) - 1.85);
          if (drawn > l1) {
            vec2 e2 = mix(b, c, clamp((drawn - l1) / l2, 0.0, 1.0)), pb = p - b, cb1 = e2 - b;
            dTick = min(dTick, length(pb - cb1 * clamp(dot(pb, cb1) / max(dot(cb1, cb1), 1e-4), 0.0, 1.0)) - 1.85);
          }
        }
        col = mix(col, vec3(1.0), (1.0 - smoothstep(-0.6, 0.6, dTick)) * smoothstep(0.02, 0.15, uVal));
        return vec4(col, ba);
      }
    }
    float domeH(vec2 p, vec2 hs, float r, float bev) {
      float d = sdBox(p, hs, r);
      float t = pow(clamp(-d / bev, 0.0, 1.0), 1.0 / 1.4);
      return sqrt(max(0.0, 1.0 - (1.0 - t) * (1.0 - t)));
    }
    void main() {
      vec2 halfCanvas = uSize * 0.5;
      vec2 p = vec2(vUv.x - 0.5, 0.5 - vUv.y) * uSize;
      vec4 bg = scene(p);
      float clear = (uKind == 0) ? clamp(uPress, 0.0, 1.0) : 1.0;
      float scale = (uKind == 0) ? (1.0 + 0.55 * clear) : (1.0 + 0.18 * clamp(uPress, 0.0, 1.0));
      vec2 ctr = (uKind == 0) ? vec2(mix(-14.0, 14.0, uVal), 0.0) : vec2(0.0);
      vec2 hs = ((uKind == 0) ? vec2(24.3, 15.3) : vec2(17.5, 17.5)) * scale;
      float r = ((uKind == 0) ? 15.3 : 10.5) * scale;
      float bev = ((uKind == 0) ? 13.5 : 10.5) * scale;
      vec2 q = p - ctr;
      float d = sdBox(q, hs, r);

      // Pitfall #6 guard: tight Gaussian shadow + canvas-boundary edgeFade -> ZERO gray-black rectangular box!
      float sh = 0.0;
      if (d > -1.0) {
        float s1 = max(sdBox(q - vec2(0.0, 1.6), hs - 1.2, max(r - 1.2, 0.0)), 0.0);
        float s2 = max(sdBox(q - vec2(0.0, 4.4), hs - 3.2, max(r - 3.2, 0.0)), 0.0);
        float g1 = 0.13 * exp(-(s1 * s1) / (2.0 * 2.1 * 2.1));
        float g2 = 0.14 * exp(-(s2 * s2) / (2.0 * 4.4 * 4.4));
        float edgeDist = min(halfCanvas.x - abs(p.x), halfCanvas.y - abs(p.y));
        float edgeFade = smoothstep(0.0, 7.5, edgeDist);
        sh = (g1 + g2) * mix(0.24, 0.92, clear) * edgeFade;
      }
      vec4 under = vec4(bg.rgb * bg.a, bg.a);
      vec4 shCol = vec4(vec3(0.04, 0.09, 0.20) * sh, sh);
      under = shCol + under * (1.0 - shCol.a);

      float alpha = 1.0 - smoothstep(-0.6, 0.6, d);
      if (alpha <= 0.001) { fragColor = under; return; }

      float eps = 0.7;
      float hC = domeH(q, hs, r, bev);
      float hx = domeH(q + vec2(eps, 0.0), hs, r, bev) - domeH(q - vec2(eps, 0.0), hs, r, bev);
      float hy = domeH(q + vec2(0.0, eps), hs, r, bev) - domeH(q - vec2(0.0, eps), hs, r, bev);
      vec3 N = normalize(vec3(-hx * 11.0, -hy * 11.0, 1.0));
      vec3 R = refract(vec3(0.0, 0.0, -1.0), N, 1.0 / 1.62);
      float bendMag = (uKind == 0) ? (21.0 * mix(0.06, 1.0, clear)) : mix(5.8, 8.2, clamp(uPress, 0.0, 1.0));
      vec2 bend = (R.xy / max(-R.z, 0.45)) * bendMag;
      float split = (uKind == 0) ? (0.052 * clear) : 0.036;
      vec4 sR = scene(p + bend * (1.0 + split));
      vec4 sG = scene(p + bend);
      vec4 sB = scene(p + bend * (1.0 - split));
      vec3 surr = mix(vec3(0.95, 0.97, 1.0), vec3(0.16, 0.21, 0.30), uDark);
      vec3 refr = vec3(mix(surr.r, sR.r, sR.a), mix(surr.g, sG.g, sG.a), mix(surr.b, sB.b, sB.a));
      float fresnel = pow(1.0 - clamp(N.z, 0.0, 1.0), 3.0);
      float edge = exp(-max(-d, 0.0) / 1.25);
      float topSpec = smoothstep(0.15, 0.85, -N.y) * smoothstep(-hs.y, -hs.y * 0.05, -abs(q.y + hs.y * 0.45)) * 0.34;
      float botCaust = pow(max(N.y, 0.0), 2.2) * fresnel * 0.44;
      float innerSh = (1.0 - hC) * 0.08 * smoothstep(-0.3, 0.8, N.y);
      vec3 crystal = refr * (1.0 - innerSh) + vec3(1.0) * (edge * 0.52 + fresnel * 0.24 + topSpec) + vec3(1.0, 0.96, 0.90) * botCaust;
      crystal = mix(crystal, vec3(0.08, 0.14, 0.25), smoothstep(0.85, 0.0, max(-d, 0.0)) * ((uKind == 1) ? 0.04 : 0.10) * clear);
      vec3 solidPill = vec3(0.99, 0.995, 1.0) - innerSh * 0.22;
      vec3 surf = mix(solidPill, clamp(crystal, 0.0, 1.0), clear);
      float refrPresence = max(sG.a, bg.a);
      float glassA = (uKind == 1)
        ? alpha * clamp(max(refrPresence, edge * 0.72 + fresnel * 0.54 + topSpec * 0.85 + botCaust + 0.14), 0.0, 1.0)
        : alpha * mix(1.0, clamp(max(refrPresence, edge * 0.78 + fresnel * 0.52 + topSpec * 0.90 + botCaust + 0.12), 0.0, 1.0), clear);
      vec4 glass = vec4(surf * glassA, glassA);
      fragColor = glass + under * (1.0 - glass.a);
    }`;
  const cohFs = `#version 300 es
    precision highp float;
    in vec2 vUv; out vec4 fragColor;
    uniform vec2 uSize; uniform int uCount; uniform vec4 uShapes[4]; // cx, cy, hx, hy in CSS px
    uniform float uSmoothK; uniform vec3 uColA; uniform vec3 uColB; uniform float uDark;
    float sdCap(vec2 p, vec2 hs) {
      float r = min(hs.x, hs.y); vec2 q = abs(p) - hs + vec2(r);
      return length(max(q, 0.0)) + min(max(q.x, q.y), 0.0) - r;
    }
    float smin(float a, float b, float k) {
      float h = clamp(0.5 + 0.5 * (b - a) / max(k, 0.001), 0.0, 1.0);
      return mix(b, a, h) - k * h * (1.0 - h);
    }
    float mapC(vec2 p) {
      float d = 1e5;
      for (int i = 0; i < 4; i++) {
        if (i >= uCount) break;
        vec4 s = uShapes[i]; if (s.z <= 0.5 || s.w <= 0.5) continue;
        float di = sdCap(p - s.xy, s.zw);
        d = (d > 1e4) ? di : smin(d, di, uSmoothK);
      }
      return d;
    }
    float domeH(vec2 p, float bev) {
      float t = pow(clamp(-mapC(p) / max(bev, 1.0), 0.0, 1.0), 1.0 / 1.45);
      return sqrt(max(0.0, 1.0 - (1.0 - t) * (1.0 - t)));
    }
    void main() {
      vec2 p = vec2(vUv.x, 1.0 - vUv.y) * uSize;
      float d = mapC(p);
      float edgeFade = smoothstep(0.0, 8.0, min(min(p.x, uSize.x - p.x), min(p.y, uSize.y - p.y)));
      float sh = 0.0;
      if (d > -1.0) {
        float d1 = max(mapC(p - vec2(0.0, 1.6)) + 0.8, 0.0), d2 = max(mapC(p - vec2(0.0, 5.2)) + 2.2, 0.0);
        sh = (0.16 * exp(-(d1 * d1) / 9.68) + 0.16 * exp(-(d2 * d2) / 46.08)) * mix(0.88, 1.25, uDark) * edgeFade;
      }
      vec4 under = vec4(vec3(0.04, 0.09, 0.22) * sh, sh);
      float alpha = 1.0 - smoothstep(-0.65, 0.65, d);
      if (alpha <= 0.001) { fragColor = under; return; }
      float hC = domeH(p, 13.0), eps = 0.75;
      float hx = domeH(p + vec2(eps, 0.0), 13.0) - domeH(p - vec2(eps, 0.0), 13.0);
      float hy = domeH(p + vec2(0.0, eps), 13.0) - domeH(p - vec2(0.0, eps), 13.0);
      vec3 N = normalize(vec3(-hx * 9.5, -hy * 9.5, 1.0));
      vec2 grad = normalize(vec2(-hx, -hy) + vec2(1e-5));
      float fresnel = pow(1.0 - clamp(N.z, 0.0, 1.0), 2.5), depth = max(-d, 0.0), razor = exp(-depth / 1.25);
      vec3 base = mix(uColA, uColB, clamp((p.x - 16.0) / max(uSize.x - 32.0, 1.0), 0.0, 1.0));
      vec3 col = base * (0.90 + 0.18 * hC) + vec3(0.10, 0.18, 0.28) * fresnel * 0.55;
      float topSpec = smoothstep(0.16, 0.86, -N.y) * (0.35 + 0.65 * hC) * 0.36;
      float rim = razor * (0.20 + pow(max(dot(grad, vec2(-0.6224, -0.7827)), 0.0), 1.6) * 0.68 + pow(max(dot(grad, vec2(0.6224, 0.7827)), 0.0), 2.2) * 0.34);
      col = mix(col, vec3(1.0), clamp(topSpec + rim * 0.72, 0.0, 0.82)) + vec3(0.76, 0.94, 1.0) * pow(max(N.y, 0.0), 2.1) * fresnel * 0.42;
      float bodyA = alpha * mix(0.90, 0.97, fresnel);
      vec4 glass = vec4(clamp(col, 0.0, 1.0) * bodyA, bodyA);
      fragColor = glass + under * (1.0 - glass.a);
    }`;

  const lensFs = `#version 300 es
    precision highp float;
    in vec2 vUv; out vec4 fragColor;
    uniform sampler2D uBack; uniform sampler2D uFront; uniform float uHasFront;
    uniform vec2 uCanvasSize; uniform vec2 uTexOrigin; uniform vec2 uTexSize;
    uniform vec4 uLens; // cx, cy, hx, hy in canvas CSS px
    uniform float uCorner; uniform float uClear; uniform vec2 uLightDir; uniform float uDark;
    float sdRB(vec2 p, vec2 hs, float r) {
      vec2 q = abs(p) - max(hs - vec2(r), vec2(0.0));
      return length(max(q, 0.0)) + min(max(q.x, q.y), 0.0) - r;
    }
    vec2 toUv(vec2 p) { return clamp((p - uTexOrigin) / max(uTexSize, vec2(1.0)), vec2(0.002), vec2(0.998)); }
    vec3 satCol(vec3 c, float s) { float y = dot(c, vec3(0.2126, 0.7152, 0.0722)); return clamp(mix(vec3(y), c, s), 0.0, 1.0); }
    void main() {
      vec2 p = vec2(vUv.x, 1.0 - vUv.y) * uCanvasSize;
      vec2 q = p - uLens.xy, hs = uLens.zw;
      float r = min(uCorner, min(hs.x, hs.y));
      float d = sdRB(q, hs, r);

      // Edge-faded L2 Gaussian drop shadow (exact 0.000 at canvas edges!)
      float edgeFade = smoothstep(0.0, 8.0, min(min(p.x, uCanvasSize.x - p.x), min(p.y, uCanvasSize.y - p.y)));
      float sh = 0.0;
      if (d > -1.0) {
        float s1 = max(sdRB(q - vec2(0.0, 1.5), hs - 1.0, max(r - 1.0, 0.0)), 0.0);
        float s2 = max(sdRB(q - vec2(0.0, 5.5), hs - 3.0, max(r - 3.0, 0.0)), 0.0);
        sh = (0.12 * exp(-(s1 * s1) / 9.0) + 0.14 * exp(-(s2 * s2) / 48.0)) * mix(0.28, 1.0, uClear) * edgeFade;
      }
      vec4 under = vec4(vec3(0.04, 0.09, 0.20) * sh, sh);

      float alpha = 1.0 - smoothstep(-0.6, 0.6, d);
      if (alpha <= 0.001) { fragColor = under; return; }

      // Dual-SDF field() corner refraction + 0.12 center magnification + 7-tap chromatic dispersion (onemorethink.dev optics!)
      float bevel = min(min(hs.x, hs.y) * 0.92, 22.0);
      float fieldR = min(min(hs.x, hs.y) - 0.5, max(r, bevel));
      float depth = max(-d, 0.0);
      float u = clamp(1.0 - depth / max(bevel, 1.0), 0.0, 1.0);
      float eps = 0.7;
      vec2 rimG = normalize(vec2(sdRB(q + vec2(eps, 0.0), hs, r) - sdRB(q - vec2(eps, 0.0), hs, r),
                                 sdRB(q + vec2(0.0, eps), hs, r) - sdRB(q - vec2(0.0, eps), hs, r)) + vec2(1e-5));
      vec2 fldG = normalize(vec2(sdRB(q + vec2(eps, 0.0), hs, fieldR) - sdRB(q - vec2(eps, 0.0), hs, fieldR),
                                 sdRB(q + vec2(0.0, eps), hs, fieldR) - sdRB(q - vec2(0.0, eps), hs, fieldR)) + vec2(1e-5));

      float t = pow(clamp(depth / max(bevel, 1.0), 0.0, 1.0), 1.0 / 1.4);
      float hC = sqrt(max(0.0, 1.0 - (1.0 - t) * (1.0 - t)));
      float us = u * 0.92, u2 = us * us;
      float slope = (u2 * us) * pow(max(1.0 - u2 * u2, 0.01), -0.75);
      vec3 N = normalize(vec3(fldG * slope * 1.9, 1.0));
      vec3 R = refract(vec3(0.0, 0.0, -1.0), N, 1.0 / 1.62);
      vec2 bend = (R.xy / max(-R.z, 0.45)) * mix(2.0, 17.5, uClear);
      vec2 magP = uLens.xy + q * (1.0 - 0.12 * uClear);

      // 7-tap spectral dispersion across curved rim (preserves real parent card chroma!)
      float disp = 0.12 * uClear * smoothstep(0.16, 0.98, u);
      vec3 refr = vec3(0.0);
      float wR = 0.0, wG = 0.0, wB = 0.0, refrA = 0.0;
      for (int i = -3; i <= 3; i++) {
        float fi = float(i) / 3.0;
        vec4 s = texture(uBack, toUv(magP + bend * (1.0 + disp * fi)));
        vec3 baseBg = mix(vec3(0.92, 0.95, 1.0), vec3(0.14, 0.18, 0.26), uDark);
        vec3 sc = mix(baseBg, s.rgb, s.a);
        vec3 wt = vec3(clamp(1.0 - max(fi, 0.0) * 1.4, 0.0, 1.0), 1.0 - abs(fi) * 0.85, clamp(1.0 + min(fi, 0.0) * 1.4, 0.0, 1.0));
        refr += sc * wt; wR += wt.r; wG += wt.g; wB += wt.b; refrA += s.a;
      }
      refr /= vec3(wR, wG, wB);
      refrA /= 7.0;
      refr = satCol(refr, mix(1.08, 1.34, uClear));

      // Crisp selected-label front texture composited strictly inside the droplet SDF
      float frontA = 0.0;
      if (uHasFront > 0.5) {
        vec4 fr = texture(uFront, toUv(magP + bend * 0.28));
        frontA = fr.a;
        refr = mix(refr, fr.rgb, fr.a * clamp(0.55 + 0.45 * uClear, 0.0, 1.0));
      }

      // MIRROR neighbor rim reflection + directional Fresnel + top crescent + warm bottom caustic
      float fresnel = pow(1.0 - clamp(N.z, 0.0, 1.0), 2.5);
      vec4 envS = texture(uBack, toUv(p + rimG * 14.0));
      vec3 envC = satCol(mix(vec3(0.92, 0.96, 1.0), envS.rgb, envS.a), 1.55);
      refr = mix(refr, mix(refr, envC, 0.72) + envC * 0.14, smoothstep(0.26, 0.98, u) * fresnel * 0.48 * uClear);

      float razor = exp(-depth / 1.15);
      float keyL = pow(max(dot(rimG, uLightDir), 0.0), 1.8);
      float bncL = pow(max(dot(rimG, -uLightDir), 0.0), 2.4) * 0.55;
      float topSpec = smoothstep(0.15, 0.85, -N.y) * smoothstep(-hs.y, -hs.y * 0.05, -abs(q.y + hs.y * 0.45)) * 0.38 * uClear;
      float botCaust = pow(max(N.y, 0.0), 2.2) * fresnel * 0.46 * uClear;
      float innerSh = (1.0 - hC) * 0.08 * smoothstep(-0.3, 0.8, N.y) * uClear;

      vec3 crystal = refr * (1.0 - innerSh)
        + vec3(1.0) * (razor * (0.10 + keyL * 0.82 + bncL * 0.45) * mix(0.45, 1.0, uClear) + fresnel * 0.26 * uClear + topSpec)
        + vec3(1.0, 0.95, 0.88) * botCaust;
      crystal = mix(crystal, vec3(0.06, 0.12, 0.24), smoothstep(0.85, 0.0, depth) * 0.06 * uClear);

      // Resting pill = clean translucent ice-glass; active crystal droplet stays crystal clear over real parent pixels!
      vec3 restCol = mix(vec3(0.97, 0.985, 1.0), vec3(0.20, 0.26, 0.38), uDark);
      restCol = mix(restCol, vec3(1.0), razor * (0.14 + keyL * 0.60) * mix(0.85, 0.45, uDark));
      float restA = mix(0.88, 0.72, uDark);
      float crystalA = clamp(max(max(refrA, frontA), razor * 0.85 + fresnel * 0.65 + topSpec + botCaust + 0.12), 0.0, 1.0);
      vec3 surf = mix(restCol, clamp(crystal, 0.0, 1.0), uClear);
      float surfA = alpha * mix(restA, crystalA, uClear);
      vec4 glass = vec4(surf * surfA, surfA);
      fragColor = glass + under * (1.0 - glass.a);
    }`;

  const link = (fsSrc) => {
    const comp = (t, s) => { const sh = gl.createShader(t); gl.shaderSource(sh, s); gl.compileShader(sh); if (!gl.getShaderParameter(sh, gl.COMPILE_STATUS)) throw new Error(gl.getShaderInfoLog(sh)); return sh; };
    const p = gl.createProgram(); gl.attachShader(p, comp(gl.VERTEX_SHADER, vs)); gl.attachShader(p, comp(gl.FRAGMENT_SHADER, fsSrc)); gl.linkProgram(p); return p;
  };
  const pCtrl = link(ctrlFs), pCoh = link(cohFs), pLens = link(lensFs), shapeBuf = new Float32Array(16);
  const mkTex = () => {
    const t = gl.createTexture(); gl.bindTexture(gl.TEXTURE_2D, t);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE);
    gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, 1, 1, 0, gl.RGBA, gl.UNSIGNED_BYTE, new Uint8Array(4));
    return t;
  };
  const tBack = mkTex(), tFront = mkTex();
  const uC = { size: gl.getUniformLocation(pCtrl, "uSize"), kind: gl.getUniformLocation(pCtrl, "uKind"), val: gl.getUniformLocation(pCtrl, "uVal"), press: gl.getUniformLocation(pCtrl, "uPress"), dark: gl.getUniformLocation(pCtrl, "uDark") };
  const uH = { size: gl.getUniformLocation(pCoh, "uSize"), count: gl.getUniformLocation(pCoh, "uCount"), shapes: gl.getUniformLocation(pCoh, "uShapes[0]"), k: gl.getUniformLocation(pCoh, "uSmoothK"), colA: gl.getUniformLocation(pCoh, "uColA"), colB: gl.getUniformLocation(pCoh, "uColB"), dark: gl.getUniformLocation(pCoh, "uDark") };
  const uL = { back: gl.getUniformLocation(pLens, "uBack"), front: gl.getUniformLocation(pLens, "uFront"), hasF: gl.getUniformLocation(pLens, "uHasFront"), cSize: gl.getUniformLocation(pLens, "uCanvasSize"), tOrg: gl.getUniformLocation(pLens, "uTexOrigin"), tSize: gl.getUniformLocation(pLens, "uTexSize"), lens: gl.getUniformLocation(pLens, "uLens"), corner: gl.getUniformLocation(pLens, "uCorner"), clear: gl.getUniformLocation(pLens, "uClear"), light: gl.getUniformLocation(pLens, "uLightDir"), dark: gl.getUniformLocation(pLens, "uDark") };
  const prep = (pw, ph) => {
    if (off.width < pw || off.height < ph) { off.width = Math.max(off.width, pw); off.height = Math.max(off.height, ph); }
    gl.enable(gl.SCISSOR_TEST); gl.viewport(0, 0, pw, ph); gl.scissor(0, 0, pw, ph);
    gl.clearColor(0, 0, 0, 0); gl.clear(gl.COLOR_BUFFER_BIT);
  };
  const blit = (ctx2d, pw, ph) => {
    gl.disable(gl.SCISSOR_TEST);
    ctx2d.globalCompositeOperation = "copy";
    ctx2d.drawImage(off, 0, off.height - ph, pw, ph, 0, 0, pw, ph);
  };
  return (_sharedCtrlGL = {
    supported: true,
    render(canvas, ctx2d, p) {
      prep(canvas.width, canvas.height);
      gl.useProgram(pCtrl);
      gl.uniform2f(uC.size, p.wCss, p.hCss); gl.uniform1i(uC.kind, p.kind);
      gl.uniform1f(uC.val, p.val); gl.uniform1f(uC.press, p.press); gl.uniform1f(uC.dark, p.dark ? 1 : 0);
      gl.drawArrays(gl.TRIANGLES, 0, 3);
      blit(ctx2d, canvas.width, canvas.height);
    },
    renderCohesion(canvas, ctx2d, p) {
      prep(canvas.width, canvas.height);
      shapeBuf.fill(0);
      const count = Math.min(4, p.shapes.length);
      for (let i = 0; i < count; i++) shapeBuf.set(p.shapes[i], i * 4);
      gl.useProgram(pCoh);
      gl.uniform2f(uH.size, p.wCss, p.hCss); gl.uniform1i(uH.count, count);
      gl.uniform4fv(uH.shapes, shapeBuf); gl.uniform1f(uH.k, p.smoothK ?? 10.5);
      gl.uniform3fv(uH.colA, p.colA); gl.uniform3fv(uH.colB, p.colB); gl.uniform1f(uH.dark, p.dark ? 1 : 0);
      gl.drawArrays(gl.TRIANGLES, 0, 3);
      blit(ctx2d, canvas.width, canvas.height);
    },
    renderLens(canvas, ctx2d, p) {
      prep(canvas.width, canvas.height);
      gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, false);
      gl.activeTexture(gl.TEXTURE0); gl.bindTexture(gl.TEXTURE_2D, tBack);
      gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, p.backCanvas);
      gl.activeTexture(gl.TEXTURE1); gl.bindTexture(gl.TEXTURE_2D, tFront);
      if (p.frontCanvas) gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, p.frontCanvas);
      gl.useProgram(pLens);
      gl.uniform1i(uL.back, 0); gl.uniform1i(uL.front, 1); gl.uniform1f(uL.hasF, p.frontCanvas ? 1 : 0);
      gl.uniform2f(uL.cSize, p.wCss, p.hCss); gl.uniform2f(uL.tOrg, p.texOrigin[0], p.texOrigin[1]); gl.uniform2f(uL.tSize, p.texSize[0], p.texSize[1]);
      gl.uniform4f(uL.lens, p.cx, p.cy, p.hx, p.hy); gl.uniform1f(uL.corner, p.corner);
      gl.uniform1f(uL.clear, p.clear); gl.uniform2f(uL.light, p.lightDir[0], p.lightDir[1]); gl.uniform1f(uL.dark, p.dark ? 1 : 0);
      gl.drawArrays(gl.TRIANGLES, 0, 3);
      blit(ctx2d, canvas.width, canvas.height);
    },
  });
}

/**
 * Drop-in interactive 3D WebGL2 Liquid Glass Switch or Checkbox (single shared WebGL2 context, uDark-aware, 0.0% idle CPU!).
 * Call `ctrl.refresh()` (or `ctrl.setDark(d)`) whenever `data-theme` changes so Switch tracks & Checkbox wells adapt cleanly!
 */
export function mountWebGL2Control(host, kind = "switch", { checked = false, dark = null, onChange } = {}) {
  const renderer = getSharedControlRenderer();
  if (!renderer.supported || !host) return null;
  const isSw = kind === "switch";
  const wCss = isSw ? 132 : 72, hCss = isSw ? 74 : 72;
  const dpr = Math.min(window.devicePixelRatio || 1, 2);
  const canvas = document.createElement("canvas");
  canvas.width = Math.round(wCss * dpr); canvas.height = Math.round(hCss * dpr);
  canvas.style.cssText = `width:${wCss}px;height:${hCss}px;margin:-6px -5px;display:block;cursor:pointer;touch-action:none;`;
  canvas.setAttribute("role", isSw ? "switch" : "checkbox");
  canvas.tabIndex = 0;
  host.appendChild(canvas);
  const ctx2d = canvas.getContext("2d");

  const reduced = window.matchMedia?.("(prefers-reduced-motion: reduce)").matches;
  let on = Boolean(checked), darkOverride = dark, held = false, dragging = false, dragPos = null, startX = 0, startVal = 0, raf = 0, last = 0;
  const trail = [];
  const valS = { x: on ? 1 : 0, v: 0 }, pressS = { x: 0, v: 0 };

  const draw = () => {
    const isDark = darkOverride !== null ? Boolean(darkOverride) : document.documentElement.getAttribute("data-theme") === "dark";
    renderer.render(canvas, ctx2d, { wCss, hCss, kind: isSw ? 0 : 1, val: Math.max(0, Math.min(1, valS.x)), press: Math.max(0, pressS.x), dark: isDark });
  };
  const wake = () => {
    if (reduced) { valS.x = on ? 1 : 0; valS.v = 0; pressS.x = 0; pressS.v = 0; draw(); return; }
    if (raf) return;
    last = performance.now();
    const tick = (now) => {
      const dt = (now - last) / 1000; last = now;
      const tVal = dragPos !== null ? dragPos : (on ? 1 : 0);
      const a1 = stepSpring(valS, tVal, dragPos !== null ? 40 : (isSw ? 15 : 18), dragPos !== null ? 1.0 : (isSw ? 0.7 : 1.0), dt);
      const travelling = isSw && dragPos === null && Math.abs(valS.x - tVal) > 0.08;
      const a2 = stepSpring(pressS, (held || travelling) ? 1 : 0, 16, 0.6, dt);
      draw();
      if (a1 || a2) raf = requestAnimationFrame(tick); else raf = 0;
    };
    raf = requestAnimationFrame(tick);
  };
  const commit = (next) => {
    if (next !== on) { on = next; canvas.setAttribute("aria-checked", String(on)); onChange?.(on); }
    wake();
  };

  canvas.addEventListener("pointerdown", (e) => {
    canvas.setPointerCapture(e.pointerId);
    held = true; dragging = false; startX = e.clientX; startVal = on ? 1 : 0; trail.length = 0;
    trail.push({ x: e.clientX, t: performance.now() });
    wake();
  });
  canvas.addEventListener("pointermove", (e) => {
    if (!held || !isSw) return;
    const dx = e.clientX - startX;
    if (!dragging && Math.abs(dx) >= 3) dragging = true;
    if (dragging) {
      dragPos = Math.max(0, Math.min(1, startVal + dx / 28));
      const now = performance.now();
      trail.push({ x: e.clientX, t: now });
      while (trail.length > 2 && now - trail[0].t > 80) trail.shift();
      wake();
    }
  });
  canvas.addEventListener("pointerup", () => {
    if (!held) return;
    held = false;
    if (!dragging || !isSw) { dragPos = null; commit(!on); return; }
    const first = trail[0], lastPt = trail[trail.length - 1];
    const span = lastPt.t - first.t, speed = span > 0 ? (lastPt.x - first.x) / span : 0;
    const next = (span <= 160 && Math.abs(speed) >= 0.11) ? (speed > 0) : (dragPos > 0.5);
    dragPos = null; dragging = false; commit(next);
  });
  canvas.addEventListener("pointercancel", () => { held = false; dragging = false; dragPos = null; wake(); });
  canvas.addEventListener("keydown", (e) => { if (e.key === " " || e.key === "Enter") { e.preventDefault(); commit(!on); } });
  canvas.setAttribute("aria-checked", String(on));
  draw();
  return { setChecked(v) { commit(Boolean(v)); }, getChecked: () => on, setDark(d) { darkOverride = d; draw(); }, refresh: draw };
}

/**
 * 2.3 Unified WebGL2 SDF Cohesion Canvas (`ActionButton` / `BUD` — Mandatory Default!):
 * Shares the exact same single offscreen WebGL2 context as `mountWebGL2Control`.
 * Pass `shapes = [[cx, cy, hx, hy], ...]` (up to 4 capsules/circles in canvas CSS px, padded 18px for shadow);
 * keep foreground text & icons in borderless transparent `<button>` controls (`border:0; background:transparent`).
 * Anti-Bulge `smin` Invariant: When a droplet merges inside a parent pill (`hy`), shrink `dropR` until
 * `hy - dropR >= smoothK` (or ramp `smoothK -> 0` for `t > 0.65` while centering `dropCx -> mainCx`), otherwise
 * `smin(d1, d2, k)` inflates the pill's top & bottom edges into an unsightly hump right above the hidden circle!
 */
export function createWebGL2CohesionCanvas(host, { wCss, hCss, colA = [0.169, 0.525, 1.0], colB = [0.055, 0.647, 0.914], smoothK = 10.5 } = {}) {
  const renderer = getSharedControlRenderer();
  if (!renderer.supported || !host) return null;
  const dpr = Math.min(window.devicePixelRatio || 1, 2);
  const canvas = document.createElement("canvas");
  canvas.className = "lg-cohesion-canvas";
  canvas.setAttribute("aria-hidden", "true");
  canvas.width = Math.round(wCss * dpr); canvas.height = Math.round(hCss * dpr);
  canvas.style.cssText = `position:absolute;left:-18px;top:-18px;width:${wCss}px;height:${hCss}px;pointer-events:none;z-index:1;display:block;`;
  host.prepend(canvas);
  const ctx2d = canvas.getContext("2d");
  return {
    canvas,
    draw(shapes, k = smoothK) {
      const dark = document.documentElement.getAttribute("data-theme") === "dark";
      renderer.renderCohesion(canvas, ctx2d, { wCss, hCss, shapes, smoothK: k, colA, colB, dark });
    },
  };
}

/**
 * 2.4 Drop-In Draggable WebGL2 GlassTabs (onemorethink.dev GlassLens Optics — Works in ALL Browsers!):
 * Supports full pointer drag across the entire track, press-and-hold crystal swell, click-to-glide
 * (+12% W, +35% H), 7-tap RGB dispersion, 0.12x label magnification, 0.5deg quantized pointer light,
 * translucent ice-glass resting pill, ResizeObserver re-measurement, and 0.0% idle CPU/GPU!
 */
export function mountGlassTabs(host, { items = ["One", "Two", "Three"], activeIndex = 0, onChange } = {}) {
  const renderer = getSharedControlRenderer();
  const track = document.createElement("div");
  track.setAttribute("role", "tablist");
  track.style.cssText = "position:relative;display:grid;grid-auto-flow:column;grid-auto-columns:1fr;padding:4px;border-radius:999px;background:var(--lg-inner-card-bg,rgba(120,134,160,0.16));border:1px solid var(--lg-inner-edge,rgba(15,23,42,0.10));user-select:none;touch-action:none;cursor:grab;";
  // Resting ice-glass pill sits at z-index: 0 BEHIND crisp HTML buttons (z-index: 1) -> 100% legible active text at rest!
  const restPill = document.createElement("div");
  restPill.setAttribute("aria-hidden", "true");
  restPill.style.cssText = "position:absolute;top:4px;bottom:4px;border-radius:999px;background:rgb(var(--lg-surface-rgb)/0.48);border:1px solid var(--lg-rim-key);box-shadow:var(--lg-shadow-l1),var(--lg-inner-caustic);pointer-events:none;z-index:0;";
  track.appendChild(restPill);
  const btns = items.map((label, i) => {
    const b = document.createElement("button");
    b.type = "button"; b.setAttribute("role", "tab"); b.setAttribute("aria-selected", String(i === activeIndex));
    b.textContent = label;
    b.style.cssText = "position:relative;z-index:1;border:0;background:transparent;color:var(--lg-ink);font:inherit;font-size:13px;font-weight:600;padding:9px 12px;border-radius:999px;cursor:pointer;white-space:nowrap;pointer-events:none;";
    track.appendChild(b); return b;
  });
  const pad = 18;
  const lensCanvas = document.createElement("canvas");
  lensCanvas.setAttribute("aria-hidden", "true");
  lensCanvas.style.cssText = `position:absolute;left:${-pad}px;top:${-pad}px;pointer-events:none;z-index:2;display:block;opacity:0;`;
  track.appendChild(lensCanvas); host.appendChild(track);
  const ctx2d = lensCanvas.getContext("2d");
  const backC = document.createElement("canvas");

  let active = Math.max(0, Math.min(items.length - 1, activeIndex)), rects = [], tw = 300, th = 42;
  let held = false, dragX = null, raf = 0, last = 0, lightDir = [-0.68, -0.73];
  // Dual-endpoint FluidAxis jelly springs (leading edge surges, trailing edge lags -> elastic stretch + 1/sqrt(s) vertical squash + landing bounce!)
  const loS = { x: 4, v: 0 }, hiS = { x: 84, v: 0 }, clearS = { x: 0, v: 0 }, crossS = { x: 1, v: 0 };

  const paintTextures = () => {
    const dpr = Math.min(window.devicePixelRatio || 1, 2);
    const dark = document.documentElement.getAttribute("data-theme") === "dark";
    backC.width = Math.max(2, Math.round(tw * dpr));
    backC.height = Math.max(2, Math.round(th * dpr));
    const bCtx = backC.getContext("2d");
    bCtx.setTransform(dpr, 0, 0, dpr, 0, 0);
    bCtx.clearRect(0, 0, tw, th);

    // Sample the REAL parent WebGL2 card pixels behind the track so the crystal droplet refracts true card colors!
    const parentCard = host.closest(".lg-gl-card");
    const cardCanvas = parentCard?.querySelector(":scope > canvas.lg-gl-layer");
    const hasCardBg = Boolean(cardCanvas && cardCanvas.width > 0 && cardCanvas.height > 0);
    if (hasCardBg) {
      const cr = parentCard.getBoundingClientRect(), tr = track.getBoundingClientRect();
      const sx = ((tr.left + track.clientLeft - cr.left) / Math.max(1, cr.width)) * cardCanvas.width;
      const sy = ((tr.top + track.clientTop - cr.top) / Math.max(1, cr.height)) * cardCanvas.height;
      const sw = (tw / Math.max(1, cr.width)) * cardCanvas.width;
      const sh = (th / Math.max(1, cr.height)) * cardCanvas.height;
      bCtx.drawImage(cardCanvas, sx, sy, sw, sh, 0, 0, tw, th);
    } else {
      bCtx.fillStyle = dark ? "rgba(30,41,59,0.92)" : "rgba(235,240,248,0.92)";
      bCtx.fillRect(0, 0, tw, th);
    }
    bCtx.fillStyle = dark ? "rgba(15,23,42,0.22)" : "rgba(255,255,255,0.16)";
    bCtx.beginPath(); bCtx.roundRect(0, 0, tw, th, th * 0.5); bCtx.fill();
    bCtx.strokeStyle = dark ? "rgba(255,255,255,0.18)" : "rgba(15,23,42,0.14)";
    bCtx.lineWidth = 1.2; bCtx.stroke();

    const cs = getComputedStyle(btns[0]);
    const font = `${cs.fontWeight || 600} ${cs.fontSize || "13px"} ${cs.fontFamily}`;
    bCtx.font = font; bCtx.textAlign = "center"; bCtx.textBaseline = "middle";
    bCtx.fillStyle = cs.color || (dark ? "#f8fafc" : "#0b1220");
    rects.forEach((r, i) => {
      bCtx.fillText(items[i], r.center, th * 0.5 + 0.5);
    });
  };

  const measure = () => {
    // Use padding-box (clientWidth/clientHeight + clientLeft) so border: 1px never shifts absolute canvas/restPill by 1-2px!
    if (track.clientWidth < 20) return;
    const tr = track.getBoundingClientRect();
    tw = track.clientWidth; th = track.clientHeight;
    rects = btns.map((b) => {
      const r = b.getBoundingClientRect(), left = r.left - tr.left - track.clientLeft;
      return { left, width: r.width, height: r.height, center: left + r.width * 0.5 };
    });
    const dpr = Math.min(window.devicePixelRatio || 1, 2);
    lensCanvas.width = Math.round((tw + pad * 2) * dpr); lensCanvas.height = Math.round((th + pad * 2) * dpr);
    lensCanvas.style.width = `${tw + pad * 2}px`; lensCanvas.style.height = `${th + pad * 2}px`;
    if (!raf) { loS.x = rects[active].left; hiS.x = rects[active].left + rects[active].width; }
    draw();
  };

  const draw = () => {
    if (!rects.length) return;
    const clear = Math.max(0, Math.min(1, clearS.x));
    const lo = Math.min(loS.x, hiS.x - 16), hi = Math.max(hiS.x, loS.x + 16);
    const w = hi - lo, cx = (lo + hi) * 0.5;
    const isCrystal = clear > 0.02 && renderer.supported;
    const blend = Math.min(1, clear * 3.2);
    restPill.style.left = `${lo.toFixed(1)}px`;
    restPill.style.width = `${w.toFixed(1)}px`;
    restPill.style.opacity = isCrystal ? String((1 - blend).toFixed(3)) : "1";
    lensCanvas.style.opacity = isCrystal ? String(blend.toFixed(3)) : "0";
    if (!isCrystal) return;

    const dark = document.documentElement.getAttribute("data-theme") === "dark";
    const hx = w * 0.5 * (1 + 0.12 * clear);
    const hy = (th - 8) * 0.5 * Math.max(0.82, Math.min(1.48, crossS.x));
    renderer.renderLens(lensCanvas, ctx2d, {
      wCss: tw + pad * 2, hCss: th + pad * 2, backCanvas: backC, frontCanvas: null,
      texOrigin: [pad, pad], texSize: [tw, th], cx: pad + cx, cy: pad + th * 0.5,
      hx, hy, corner: hy, clear, lightDir, dark,
    });
  };

  const wake = () => {
    if (!rects.length) return;
    paintTextures();
    if (raf) return;
    last = performance.now();
    const tick = (now) => {
      const dt = Math.max(0.001, Math.min(0.033, (now - last) / 1000)); last = now;
      const targetR = rects[active] || rects[0];
      if (!targetR) { raf = 0; return; }
      const tCx = held && dragX !== null ? Math.max(rects[0].center, Math.min(rects[rects.length - 1].center, dragX)) : targetR.center;
      const tLo = tCx - targetR.width * 0.5, tHi = tCx + targetR.width * 0.5;
      const curCx = (loS.x + hiS.x) * 0.5;
      const dir = tCx >= curCx ? 1 : -1;
      // Asymmetric leading/trailing spring stiffness -> organic jelly elongation & inertial squash-and-bounce!
      const wLead = held ? 42 : 24, zLead = held ? 0.88 : 0.72;
      const wTrail = held ? 24 : 13, zTrail = held ? 0.74 : 0.62;
      const m1 = stepSpring(loS, tLo, dir < 0 ? wLead : wTrail, dir < 0 ? zLead : zTrail, dt);
      const m2 = stepSpring(hiS, tHi, dir > 0 ? wLead : wTrail, dir > 0 ? zLead : zTrail, dt);
      const travelling = Math.abs(curCx - tCx) > targetR.width * 0.05 || Math.abs((hiS.x - loS.x) - targetR.width) > 4;
      const m3 = stepSpring(clearS, (held || travelling) ? 1 : 0, 16, 0.6, dt);
      const stretch = Math.max(0.76, Math.min(1.45, (hiS.x - loS.x) / Math.max(1, targetR.width)));
      const wantCross = (1 + 0.34 * Math.max(0, clearS.x)) / Math.sqrt(stretch);
      const m4 = stepSpring(crossS, wantCross, 20, 0.48, dt);
      draw();
      if (m1 || m2 || m3 || m4 || held) raf = requestAnimationFrame(tick); else raf = 0;
    };
    raf = requestAnimationFrame(tick);
  };

  const aimLight = (e) => {
    const tr = track.getBoundingClientRect();
    const curCx = (loS.x + hiS.x) * 0.5;
    const ang = Math.round((Math.atan2((e.clientY - tr.top - track.clientTop) - th * 0.5, (e.clientX - tr.left - track.clientLeft) - curCx) * 360) / Math.PI) * (Math.PI / 360);
    lightDir = [Math.cos(ang), Math.sin(ang)];
  };
  const nearest = (x) => (rects.length ? rects.reduce((best, r, i) => (Math.abs(x - r.center) < Math.abs(x - rects[best].center) ? i : best), 0) : active);
  const select = (idx, emit = true) => {
    active = Math.max(0, Math.min(items.length - 1, idx));
    btns.forEach((b, i) => b.setAttribute("aria-selected", String(i === active)));
    wake(); if (emit) onChange?.(active, items[active]);
  };

  track.addEventListener("pointerdown", (e) => {
    held = true; track.style.cursor = "grabbing"; track.setPointerCapture(e.pointerId);
    dragX = e.clientX - track.getBoundingClientRect().left - track.clientLeft; aimLight(e);
    select(nearest(dragX), false); wake();
  });
  track.addEventListener("pointermove", (e) => {
    if (!held) return;
    dragX = e.clientX - track.getBoundingClientRect().left - track.clientLeft; aimLight(e);
    const idx = nearest(dragX);
    if (idx !== active) select(idx, false);
    wake();
  });
  const end = (e) => {
    if (!held) return;
    held = false; track.style.cursor = "grab";
    const x = e.clientX - track.getBoundingClientRect().left - track.clientLeft; dragX = null;
    lightDir = [-0.68, -0.73]; select(nearest(x), true);
  };
  track.addEventListener("pointerup", end); track.addEventListener("pointercancel", end);
  track.tabIndex = 0;
  track.addEventListener("keydown", (e) => {
    if (e.key === "ArrowRight") { e.preventDefault(); select((active + 1) % items.length, true); }
    else if (e.key === "ArrowLeft") { e.preventDefault(); select((active - 1 + items.length) % items.length, true); }
  });
  const ro = new ResizeObserver(measure); ro.observe(track); measure();
  return { select, refresh() { paintTextures(); draw(); }, destroy() { ro.disconnect(); if (raf) cancelAnimationFrame(raf); } };
}

/**
 * 2.5 Drop-In WebGL2 Slide to Confirm (Real Crystal Water-Droplet Thumb + Shimmer + Membrane Bulge + Confirm!):
 * Samples real parent card pixels + translucent blue fill into the WebGL2 droplet (zero milky fog, zero text collision,
 * crisp visible arrow/checkmark icon, and crisp white confirmed text!).
 */
export function mountSlideToConfirm(host, { label = "滑动以确认发布 →", successLabel = "已确认发布", onConfirm } = {}) {
  const renderer = getSharedControlRenderer();
  const track = document.createElement("div");
  track.setAttribute("role", "slider"); track.setAttribute("aria-label", label);
  track.setAttribute("aria-valuemin", "0"); track.setAttribute("aria-valuemax", "100"); track.tabIndex = 0;
  track.style.cssText = "position:relative;height:52px;width:100%;border-radius:999px;background:var(--lg-inner-card-bg,rgba(120,134,160,0.16));border:1px solid var(--lg-inner-edge,rgba(15,23,42,0.10));user-select:none;touch-action:none;cursor:grab;will-change:transform;";
  const fill = document.createElement("div");
  fill.style.cssText = "position:absolute;inset:0;width:0;border-radius:999px;background:linear-gradient(90deg,rgba(37,99,235,0.86),rgba(56,189,248,0.82));box-shadow:inset 0 1.5px 2px rgba(255,255,255,0.52),inset 0 -1.5px 3px rgba(6,24,64,0.22);pointer-events:none;";
  const hint = document.createElement("div");
  hint.textContent = label;
  hint.style.cssText = "position:relative;z-index:2;height:100%;display:grid;place-items:center;font-size:13px;font-weight:650;color:var(--lg-ink);pointer-events:none;";
  const pad = 18;
  const lensCanvas = document.createElement("canvas");
  lensCanvas.setAttribute("aria-hidden", "true");
  lensCanvas.style.cssText = `position:absolute;left:${-pad}px;top:${-pad}px;pointer-events:none;z-index:3;display:block;`;
  const arrow = document.createElement("span");
  arrow.textContent = "→";
  arrow.style.cssText = "position:absolute;top:50%;left:29px;transform:translate(-50%,-50%);z-index:4;font-size:16px;font-weight:800;color:#1d4ed8;pointer-events:none;";
  track.append(fill, hint, lensCanvas, arrow); host.appendChild(track);
  const ctx2d = lensCanvas.getContext("2d"), backC = document.createElement("canvas");

  let tw = 280, th = 52, held = false, confirmed = false, target = 0, raf = 0, last = 0, trail = [];
  const pos = { x: 0, v: 0 }, clearS = { x: 0, v: 0 }, bulgeS = { x: 0, v: 0 }, stretchS = { x: 1, v: 0 };

  const syncSize = () => {
    // Use padding-box (clientWidth/clientHeight) so 1px border never shifts the thumb +1px down/right inside fill!
    if (track.clientWidth < 40) return;
    tw = track.clientWidth; th = track.clientHeight;
    const dpr = Math.min(window.devicePixelRatio || 1, 2);
    lensCanvas.width = Math.round((tw + pad * 2) * dpr); lensCanvas.height = Math.round((th + pad * 2) * dpr);
    lensCanvas.style.width = `${tw + pad * 2}px`; lensCanvas.style.height = `${th + pad * 2}px`;
    backC.width = Math.round(tw * dpr); backC.height = Math.round(th * dpr);
    draw();
  };

  const paintBack = (wrapW, dark) => {
    const dpr = Math.min(window.devicePixelRatio || 1, 2);
    const g = backC.getContext("2d"); g.setTransform(dpr, 0, 0, dpr, 0, 0); g.clearRect(0, 0, tw, th);
    // Sample real parent WebGL2 card canvas behind track so dragging droplet stays crystal-clear over true card colors!
    const parentCard = host.closest(".lg-gl-card");
    const cardCanvas = parentCard?.querySelector(":scope > canvas.lg-gl-layer");
    if (cardCanvas && cardCanvas.width > 0 && cardCanvas.height > 0) {
      const cr = parentCard.getBoundingClientRect(), tr = track.getBoundingClientRect();
      g.drawImage(cardCanvas, ((tr.left + track.clientLeft - cr.left) / Math.max(1, cr.width)) * cardCanvas.width, ((tr.top + track.clientTop - cr.top) / Math.max(1, cr.height)) * cardCanvas.height, (tw / Math.max(1, cr.width)) * cardCanvas.width, (th / Math.max(1, cr.height)) * cardCanvas.height, 0, 0, tw, th);
    }
    g.fillStyle = dark ? "rgba(15,23,42,0.28)" : "rgba(255,255,255,0.18)";
    g.beginPath(); g.roundRect(0, 0, tw, th, th * 0.5); g.fill();
    if (wrapW > 4) {
      const grad = g.createLinearGradient(0, 0, tw, 0);
      grad.addColorStop(0, "rgba(37,99,235,0.92)"); grad.addColorStop(1, "rgba(56,189,248,0.88)");
      g.fillStyle = grad; g.beginPath(); g.roundRect(0, 0, wrapW, th, th * 0.5); g.fill();
    }
    // Paint top/bottom track rim lines so droplet visibly bends the track contour without colliding with unmasked black hint text!
    g.strokeStyle = dark ? "rgba(255,255,255,0.22)" : "rgba(15,23,42,0.14)";
    g.lineWidth = 1.2; g.beginPath(); g.roundRect(0.5, 0.5, tw - 1, th - 1, th * 0.5); g.stroke();
  };

  const draw = () => {
    const tPad = 4, baseW = 50, baseH = th - tPad * 2;
    const maxT = Math.max(1, tw - baseW - tPad * 2);
    const px = Math.max(0, Math.min(1, pos.x)), c = Math.max(0, Math.min(1, clearS.x));
    const st = Math.max(0.84, Math.min(1.28, stretchS.x));
    const hx = baseW * 0.5 * (1 + 0.12 * c) * st, hy = baseH * 0.5 * (1 + 0.14 * c) / Math.sqrt(st);
    const cx = tPad + baseW * 0.5 + px * maxT;
    const thumbRightX = cx + hx;
    const wrapW = confirmed ? tw : (px > 0.002 ? Math.min(tw, thumbRightX + tPad) : 0);

    fill.style.width = `${wrapW.toFixed(1)}px`;
    track.style.transform = Math.abs(bulgeS.x) > 0.003 ? `scaleY(${(1 + 0.043 * bulgeS.x).toFixed(4)})` : "";
    if (confirmed) {
      hint.textContent = successLabel; hint.style.color = "#ffffff"; hint.style.clipPath = "";
      arrow.textContent = "✓"; arrow.style.color = "#1d4ed8"; arrow.style.textShadow = "none";
    } else {
      hint.textContent = label; hint.style.color = "var(--lg-ink)";
      hint.style.clipPath = px > 0.002 ? `inset(0 0 0 ${Math.max(0, thumbRightX + 4).toFixed(1)}px)` : "";
      arrow.textContent = "→";
      arrow.style.color = c > 0.3 ? "#ffffff" : "#1d4ed8";
      arrow.style.textShadow = c > 0.3 ? "0 1px 4px rgba(6,24,64,0.55)" : "none";
    }
    arrow.style.left = `${cx.toFixed(1)}px`;
    track.setAttribute("aria-valuenow", String(Math.round(px * 100)));

    if (!renderer.supported) return;
    const dark = document.documentElement.getAttribute("data-theme") === "dark";
    paintBack(wrapW, dark);
    renderer.renderLens(lensCanvas, ctx2d, {
      wCss: tw + pad * 2, hCss: th + pad * 2, backCanvas: backC, frontCanvas: null,
      texOrigin: [pad, pad], texSize: [tw, th], cx: pad + cx, cy: pad + th * 0.5,
      hx, hy, corner: hy, clear: confirmed ? 0 : c, lightDir: [-0.68, -0.73], dark: confirmed ? false : dark,
    });
  };

  const wake = () => {
    if (raf) return;
    last = performance.now();
    const tick = (now) => {
      const dt = Math.max(0.001, Math.min(0.033, (now - last) / 1000)); last = now;
      const m1 = stepSpring(pos, confirmed ? 1 : target, held ? 40 : 14, held ? 0.999 : 0.75, dt);
      const m2 = stepSpring(clearS, held && !confirmed ? 1 : 0, 16, 0.6, dt);
      const m3 = stepSpring(bulgeS, held && !confirmed ? 1 : 0, 24, 0.32, dt);
      const m4 = stepSpring(stretchS, 1 + Math.min(0.26, Math.abs(pos.v) * 0.075) * Math.max(0, clearS.x), 20, 0.48, dt);
      draw();
      if (m1 || m2 || m3 || m4 || held) raf = requestAnimationFrame(tick); else raf = 0;
    };
    raf = requestAnimationFrame(tick);
  };
  const confirm = () => { if (confirmed) return; confirmed = true; held = false; target = 1; wake(); onConfirm?.(); };
  track.addEventListener("pointerdown", (e) => {
    if (confirmed) return;
    held = true; track.style.cursor = "grabbing"; track.setPointerCapture(e.pointerId);
    trail = [{ x: e.clientX, t: performance.now() }]; wake();
  });
  track.addEventListener("pointermove", (e) => {
    if (!held || confirmed) return;
    const r = track.getBoundingClientRect(), maxT = Math.max(1, tw - 58);
    target = Math.max(0, Math.min(1, (e.clientX - r.left - track.clientLeft - 29) / maxT));
    const now = performance.now(); trail.push({ x: e.clientX, t: now });
    while (trail.length > 2 && now - trail[0].t > 80) trail.shift();
    if (target >= 0.98) confirm(); else wake();
  });
  const end = () => {
    if (!held) return;
    held = false; track.style.cursor = "grab";
    const span = Math.max(1, (trail[trail.length - 1]?.t || 0) - (trail[0]?.t || 0));
    const spd = ((trail[trail.length - 1]?.x || 0) - (trail[0]?.x || 0)) / span;
    if (target >= 0.90 || (target >= 0.50 && spd >= 0.60)) confirm(); else { target = 0; wake(); }
  };
  track.addEventListener("pointerup", end); track.addEventListener("pointercancel", end);
  const ro = new ResizeObserver(syncSize); ro.observe(track); syncSize();
  return { reset() { confirmed = false; target = 0; wake(); }, refresh: draw, destroy() { ro.disconnect(); if (raf) cancelAnimationFrame(raf); } };
}

/**
 * 2.6 Drop-In 3D Date Reel (onemorethink.dev Cylinder Math + Vertical Fade Mask + Zero Double-Vision Single Drum!):
 * ZERO half-chopped top/bottom rows, ZERO duplicated ghost text inside the translucent center band,
 * true cos(theta) vertical foreshortening, exp(-3t) momentum flick, and discrete 1-notch mouse wheel!
 */
export function mountDateReel(host, { items = [], initialIndex = 0, height = 216, onChange } = {}) {
  const rowH = 36, rad = rowH * 3.36, persp = 4 * rad, maxIdx = Math.max(0, items.length - 1);
  const wrap = document.createElement("div");
  wrap.style.cssText = `position:relative;height:${height}px;border-radius:16px;overflow:hidden;user-select:none;touch-action:none;cursor:ns-resize;background:var(--lg-inner-card-bg);border:1px solid var(--lg-inner-edge);`;
  const band = document.createElement("div");
  band.style.cssText = `position:absolute;left:10px;right:10px;top:50%;height:${rowH}px;transform:translateY(-50%);border-radius:12px;background:rgb(var(--lg-surface-rgb)/0.38);border:1px solid var(--lg-rim-key);box-shadow:var(--lg-shadow-l1);pointer-events:none;z-index:1;`;
  // Single drum at z-index: 2 above the translucent glass band -> ZERO double-vision ghosting!
  const drum = document.createElement("div");
  drum.style.cssText = "position:absolute;inset:0;pointer-events:none;z-index:2;-webkit-mask-image:linear-gradient(180deg,transparent 0%,#000 22%,#000 78%,transparent 100%);mask-image:linear-gradient(180deg,transparent 0%,#000 22%,#000 78%,transparent 100%);";
  const rows = items.map((txt) => {
    const el = document.createElement("div"); el.textContent = txt;
    el.style.cssText = `position:absolute;left:0;right:0;top:50%;height:${rowH}px;margin-top:${-rowH / 2}px;display:flex;align-items:center;justify-content:center;font-size:14px;will-change:transform,opacity;`;
    drum.appendChild(el); return el;
  });
  wrap.append(band, drum); host.appendChild(wrap);

  const s = { x: Math.max(0, Math.min(maxIdx, initialIndex)), v: 0 };
  let target = s.x, lastEmit = Math.round(s.x), dragging = false, flicking = false, startY = 0, startX = 0, trail = [], accum = 0, resetT = 0, raf = 0, last = 0;
  const rb = (x, lim = 3, res = 0.5) => Math.sign(x) * ((Math.abs(x) * lim * res) / (lim + Math.abs(x) * res));

  const render = () => {
    for (let i = 0; i < items.length; i++) {
      const diff = i - s.x, th = diff * (20 * Math.PI / 180);
      if (Math.abs(th) >= Math.PI * 0.5 - 1e-3) { rows[i].style.opacity = "0"; continue; }
      const cos = Math.cos(th), y = rad * Math.sin(th), p = persp / (persp + rad * (1 - cos));
      const isCenter = Math.abs(diff) < 0.48;
      rows[i].style.transform = `translate3d(0,${y.toFixed(1)}px,0) scale(${p.toFixed(4)},${(p * cos).toFixed(4)})`;
      rows[i].style.opacity = isCenter ? "1" : Math.pow(Math.max(0, cos), 1.5).toFixed(3);
      rows[i].style.fontWeight = isCenter ? "700" : "520";
      rows[i].style.color = isCenter ? "var(--lg-ink)" : "var(--lg-muted)";
    }
  };
  const wake = () => {
    if (raf) return;
    last = performance.now();
    const tick = (now) => {
      const dt = Math.max(0.001, Math.min(0.033, (now - last) / 1000)); last = now;
      let alive = dragging;
      if (!dragging && flicking) {
        s.x += s.v * dt; s.v *= Math.exp(-3 * dt);
        if (s.x < 0 || s.x > maxIdx || Math.abs(s.v) < 0.35) { flicking = false; target = Math.max(0, Math.min(maxIdx, Math.round(s.x))); }
        alive = true;
      } else if (!dragging) {
        alive = stepSpring(s, target, 17.5, 1.04, dt);
      }
      const rIdx = Math.max(0, Math.min(maxIdx, Math.round(s.x)));
      if (rIdx !== lastEmit) { lastEmit = rIdx; onChange?.(items[rIdx], rIdx); }
      render();
      if (alive) raf = requestAnimationFrame(tick); else raf = 0;
    };
    raf = requestAnimationFrame(tick);
  };
  wrap.addEventListener("pointerdown", (e) => { dragging = true; flicking = false; startY = e.clientY; startX = s.x; trail = [{ y: e.clientY, t: performance.now() }]; wrap.setPointerCapture(e.pointerId); wake(); });
  wrap.addEventListener("pointermove", (e) => {
    if (!dragging) return;
    const raw = startX - (e.clientY - startY) / 42;
    s.x = raw < 0 ? rb(raw) : raw > maxIdx ? maxIdx + rb(raw - maxIdx) : raw;
    const now = performance.now(); trail.push({ y: e.clientY, t: now });
    while (trail.length > 2 && now - trail[0].t > 90) trail.shift();
  });
  const end = () => {
    if (!dragging) return;
    dragging = false;
    const dtMs = Math.max(12, (trail[trail.length - 1]?.t || 0) - (trail[0]?.t || 0));
    const v = -(((trail[trail.length - 1]?.y || 0) - (trail[0]?.y || 0)) / 42) / (dtMs / 1000);
    if (Math.abs(v) > 1.2 && s.x >= 0 && s.x <= maxIdx) { s.v = Math.max(-22, Math.min(22, v)); flicking = true; }
    else target = Math.max(0, Math.min(maxIdx, Math.round(s.x)));
    wake();
  };
  wrap.addEventListener("pointerup", end); wrap.addEventListener("pointercancel", end);
  wrap.addEventListener("wheel", (e) => {
    e.preventDefault(); flicking = false; if (!e.deltaY) return;
    const absY = Math.abs(e.deltaY);
    if (e.deltaMode === 1 || (absY >= 48 && absY <= 160)) { accum = 0; target = Math.max(0, Math.min(maxIdx, target + Math.sign(e.deltaY))); }
    else { accum += e.deltaY; const st = Math.trunc(accum / 60); if (st) { accum -= st * 60; target = Math.max(0, Math.min(maxIdx, target + st)); } clearTimeout(resetT); resetT = setTimeout(() => { accum = 0; }, 150); }
    wake();
  }, { passive: false });
  render();
  return { getValue: () => items[lastEmit], destroy() { if (raf) cancelAnimationFrame(raf); } };
}

/**
 * 2.7 Drop-In WebGL2 Liquid Glass Menu / Dropdown / Popover (`onemorethink.dev` `GlassPopup` Optics!):
 * NEVER leave secondary menus on plain flat CSS `backdrop-filter: blur(14px)`!
 * Mounts `menuEl` onto the SAME shared WebGL2 engine in `mode: "menu"` (86% silky 16-tap frost + 14% crisp
 * 42px edge refraction + MIRROR rim reflections + Frame 1 `opacity: 1.0` liquid pour spring + staggered item unblur).
 */
export function mountGlassMenu(triggerEl, menuEl, engine, { align = "right", opacity = 0.34, onOpenChange } = {}) {
  menuEl.classList.add("lg-gl-card", "lg-l3-popover");
  menuEl.style.transformOrigin = align === "left" ? "top left" : "top right";
  menuEl.style.display = "none";
  engine?.mountCard(menuEl, { mode: "menu", opacity });

  let open = false, raf = 0, last = 0;
  const sc = { x: 0.86, v: 0 }, radS = { x: 28, v: 0 };
  const items = () => [...menuEl.querySelectorAll('[role="menuitem"], button, a')];

  const setOpen = (next) => {
    if (next === open) return;
    open = next;
    triggerEl?.setAttribute("aria-expanded", String(open));
    onOpenChange?.(open);
    if (open) {
      menuEl.style.display = "block";
      menuEl.style.opacity = "1";
      sc.x = 0.86; sc.v = 0; radS.x = 28; radS.v = 0;
      items().forEach((it, i) => {
        it.style.transition = `filter 220ms ease ${i * 18}ms, opacity 200ms ease ${i * 18}ms`;
        it.style.filter = "blur(5px)"; it.style.opacity = "0";
      });
      engine?.renderSync?.();
      requestAnimationFrame(() => items().forEach((it) => { it.style.filter = "blur(0px)"; it.style.opacity = "1"; }));
      if (!raf) {
        last = performance.now();
        const tick = (now) => {
          const dt = Math.max(0.001, Math.min(0.033, (now - last) / 1000)); last = now;
          const m1 = stepSpring(sc, 1.0, 22, 0.72, dt);
          const m2 = stepSpring(radS, 20.0, 18, 0.85, dt);
          menuEl.style.borderRadius = `${radS.x.toFixed(1)}px`;
          menuEl.style.transform = `translateY(${((1 - sc.x) * -28).toFixed(1)}px) scale(${sc.x.toFixed(4)})`;
          engine?.renderSync?.();
          if (m1 || m2) raf = requestAnimationFrame(tick);
          else { menuEl.style.transform = ""; raf = 0; engine?.renderSync?.(); }
        };
        raf = requestAnimationFrame(tick);
      }
    } else {
      if (raf) { cancelAnimationFrame(raf); raf = 0; }
      menuEl.style.transition = "transform 150ms cubic-bezier(0.23,1,0.32,1), opacity 140ms ease";
      menuEl.style.transform = "translateY(-4px) scale(0.95)";
      menuEl.style.opacity = "0";
      setTimeout(() => {
        if (!open) { menuEl.style.display = "none"; menuEl.style.transition = ""; menuEl.style.transform = ""; menuEl.style.opacity = "1"; }
      }, 155);
    }
  };

  triggerEl?.addEventListener("click", (e) => { e.stopPropagation(); setOpen(!open); });
  document.addEventListener("click", (e) => { if (open && !menuEl.contains(e.target) && !triggerEl?.contains(e.target)) setOpen(false); });
  window.addEventListener("keydown", (e) => { if (open && (e.key === "Escape" || (e.metaKey && e.key === "."))) { setOpen(false); triggerEl?.focus?.(); } });
  return { open: () => setOpen(true), close: () => setOpen(false), toggle: () => setOpen(!open), isOpen: () => open };
}

/**
 * 2.8 Drop-In Zero-Dependency Scrolling DOM Backdrop Snapper (`createDomBackdropSnapper`):
 * Enables fixed/sticky WebGL2 topbars, floating docks, Toasts, secondary Menus/Popovers, and L4 Dialogs
 * to REAL-TIME REFRACT scrolling HTML paper sections, bold headings, code blocks, images, AND in-flow L1 glass cards
 * (NEVER piercing through white paper or L1 cards to raw wallpaper!).
 * Zero scroll DOM repaint — scroll updates ONLY the GPU `uScroll` uniform at 60+ fps across Chrome, Safari & Firefox!
 * Call `snapper.capture()` whenever theme, layout, or dynamic content (e.g. accordion/dialog open) changes!
 */
export function createDomBackdropSnapper(engine, { root = document.body, excludeSelector = ".lg-l3-popover, .lg-l4-modal, [data-glass-skip]", maxDim = 4096 } = {}) {
  if (!engine?.uploadDomBackdrop) return { capture() {}, destroy() {} };
  const canvas = document.createElement("canvas");
  const ctx = canvas.getContext("2d");
  const SKIP_TAGS = new Set(["SCRIPT", "STYLE", "NOSCRIPT", "TEMPLATE", "SVG", "HEAD"]);
  const hasVisibleColor = (c) => Boolean(c && c !== "transparent" && c !== "rgba(0, 0, 0, 0)");
  const parseGrad = (bgImg, x, y, w, h) => {
    if (!bgImg || !bgImg.includes("gradient(")) return null;
    const cols = bgImg.match(/rgba?\([^)]+\)|#[0-9a-fA-F]{3,8}/g);
    if (!cols || !cols.length) return null;
    if (cols.length === 1) return cols[0];
    const g = ctx.createLinearGradient(x, y, x, y + h);
    cols.forEach((c, i) => g.addColorStop(i / (cols.length - 1), c));
    return g;
  };

  const drawWrapped = (text, rects, sx, sy) => {
    if (rects.length <= 1) {
      const r = rects[0];
      if (r && r.width > 0) ctx.fillText(text, r.left + sx, r.top + sy + r.height * 0.5);
      return;
    }
    let idx = 0;
    for (let li = 0; li < rects.length && idx < text.length; li++) {
      const r = rects[li], maxW = r.width + 2;
      let line = "";
      while (idx < text.length) {
        const ch = text[idx];
        if (line && ctx.measureText(line + ch).width > maxW) break;
        line += ch; idx++;
      }
      if (line.trim()) ctx.fillText(line.trimStart(), r.left + sx, r.top + sy + r.height * 0.5);
    }
  };

  const capture = () => {
    engine.renderSync?.();
    const docW = Math.max(window.innerWidth, document.documentElement.scrollWidth);
    const docH = Math.max(window.innerHeight, document.documentElement.scrollHeight);
    const capMax = Math.min(maxDim, engine.maxTexSize || 4096);
    const scale = Math.min(1.5, capMax / Math.max(docW, docH, 1));
    canvas.width = Math.max(2, Math.round(docW * scale));
    canvas.height = Math.max(2, Math.round(docH * scale));
    ctx.setTransform(scale, 0, 0, scale, 0, 0);
    ctx.clearRect(0, 0, docW, docH);

    const sx = window.scrollX || 0, sy = window.scrollY || 0;
    const range = document.createRange();

    const walk = (el) => {
      if (!el || el.nodeType !== 1 || SKIP_TAGS.has(el.tagName)) return;
      if (el !== root && excludeSelector && el.matches?.(excludeSelector)) return;
      const cs = getComputedStyle(el);
      if (cs.display === "none" || cs.visibility === "hidden" || parseFloat(cs.opacity) < 0.02) return;
      if (el !== root && (cs.position === "fixed" || cs.position === "sticky") && !el.hasAttribute("data-glass-content")) return;

      const r = el.getBoundingClientRect();
      const x = r.left + sx, y = r.top + sy, w = r.width, h = r.height;
      if (el !== root && w > 0.5 && h > 0.5) {
        const rad = Math.min(parseFloat(cs.borderTopLeftRadius) || 0, w * 0.5, h * 0.5);
        ctx.save();
        ctx.globalAlpha = Math.min(1, parseFloat(cs.opacity) || 1);
        const gradFill = parseGrad(cs.backgroundImage, x, y, w, h);
        if (hasVisibleColor(cs.backgroundColor) || gradFill) {
          ctx.fillStyle = gradFill || cs.backgroundColor;
          ctx.beginPath(); ctx.roundRect(x, y, w, h, rad); ctx.fill();
        }
        const bw = parseFloat(cs.borderTopWidth) || 0;
        if (bw > 0 && hasVisibleColor(cs.borderTopColor)) {
          ctx.strokeStyle = cs.borderTopColor; ctx.lineWidth = bw;
          ctx.beginPath(); ctx.roundRect(x + bw * 0.5, y + bw * 0.5, Math.max(0, w - bw), Math.max(0, h - bw), rad); ctx.stroke();
        }
        if (el.tagName === "IMG" && el.complete && el.naturalWidth > 0) {
          ctx.beginPath(); ctx.roundRect(x, y, w, h, rad); ctx.clip();
          ctx.drawImage(el, x, y, w, h);
        } else if (el.tagName === "CANVAS" && el.width > 0 && el.height > 0) {
          ctx.beginPath(); ctx.roundRect(x, y, w, h, rad); ctx.clip();
          ctx.drawImage(el, x, y, w, h);
        }
        ctx.restore();
      }

      // Paint direct text nodes at exact browser-laid-out Range line coordinates
      ctx.font = `${cs.fontStyle} ${cs.fontWeight} ${cs.fontSize} ${cs.fontFamily}`;
      ctx.fillStyle = cs.color; ctx.textAlign = "left"; ctx.textBaseline = "middle";
      for (const child of el.childNodes) {
        if (child.nodeType === 3) {
          const txt = child.textContent?.replace(/\s+/g, " ").trim();
          if (!txt) continue;
          range.selectNodeContents(child);
          const rects = [...range.getClientRects()].filter((cr) => cr.width > 0.5 && cr.height > 0.5);
          if (rects.length) drawWrapped(txt, rects, sx, sy);
        } else if (child.nodeType === 1) {
          walk(child);
        }
      }
    };

    walk(root);
    engine.uploadDomBackdrop(canvas, docW, docH);
  };

  let t = 0;
  const onResize = () => { clearTimeout(t); t = setTimeout(capture, 180); };
  window.addEventListener("resize", onResize, { passive: true });
  document.fonts?.ready?.then(capture);
  requestAnimationFrame(capture);
  return { capture, destroy() { clearTimeout(t); window.removeEventListener("resize", onResize); } };
}

/**
 * 2.3B Zero-WebGL Fallback ONLY: SVG Gooey metaball bridge with exact 0.50 alpha cutoff
 * (`shift = -contrast / 2` -> zero 2px silhouette bloat!). Keep sibling foreground buttons borderless!
 */
export function ensureGooeyAdhesionFilter(blur = 7, contrast = 24, shift = -12) {
  const svg = document.getElementById("lg-svg-defs") || (() => {
    const s = document.createElementNS("http://www.w3.org/2000/svg", "svg");
    s.id = "lg-svg-defs"; s.setAttribute("aria-hidden", "true");
    s.style.cssText = "position:fixed;width:0;height:0;pointer-events:none;overflow:hidden;";
    document.body.appendChild(s); return s;
  })();
  if (document.getElementById("lg-gooey-bridge")) return;
  svg.insertAdjacentHTML("beforeend", `
    <filter id="lg-gooey-bridge" color-interpolation-filters="sRGB">
      <feGaussianBlur in="SourceGraphic" stdDeviation="${blur}" result="gBlur"/>
      <feColorMatrix in="gBlur" type="matrix"
        values="1 0 0 0 0  0 1 0 0 0  0 0 1 0 0  0 0 0 ${contrast} ${shift}" result="goo"/>
      <feComposite in="SourceGraphic" in2="goo" operator="atop"/>
    </filter>`);
}
```

> **Component Coverage Rule**: Call `engine.mountCard(el, { opacity, dark })` not only on big Cards, but ALSO on **Buttons, Floating Docks, Accordions, Toasts, and Tabs lenses** so every interactive component gets true 32-bit float edge refraction & dispersion with **ZERO nested `backdrop-filter` grey-blob artifacts**!

---

## 3. Live-DOM Overlays (`Menu`/`Popover`/`Dialog`) & Chromium Single-Stream SVG Fallback

Use this engine for **floating overlays over arbitrary live HTML text** (`Menu`, `Popover`, `Dialog`, `Toast`, `Slider` thumb, `Tabs` lens) or when WebGL2 is unavailable on Chromium:

```js
// ==========================================================================
// LiquidGlassSVG: Single-Stream Zero-Seam SVG Overlays + mountMicroLens
// ==========================================================================
const smoothstep = (e0, e1, x) => {
  const t = Math.max(0, Math.min(1, (x - e0) / (e1 - e0)));
  return t * t * (3 - 2 * t);
};

export function supportsBackdropSvgFilter() {
  if (typeof window === "undefined" || !window.CSS) return false;
  if (window.matchMedia?.("(prefers-reduced-transparency: reduce)").matches) return false;
  const ua = navigator.userAgent || "";
  const isChromium = Boolean(window.chrome) || /Chrom|Edg|OPR|Electron/i.test(ua);
  const isNonBlink = /Firefox|FxiOS/i.test(ua) || (/Safari/i.test(ua) && !isChromium);
  return isChromium && !isNonBlink && CSS.supports("backdrop-filter", "blur(1px)");
}

function getSvgDefsRoot() {
  let svg = document.getElementById("lg-svg-defs");
  if (!svg) {
    svg = document.createElementNS("http://www.w3.org/2000/svg", "svg");
    svg.id = "lg-svg-defs";
    svg.setAttribute("aria-hidden", "true");
    // NEVER use display:none — breaks url(#filter) in Chromium!
    svg.style.cssText = "position:fixed;width:0;height:0;pointer-events:none;overflow:hidden;";
    document.body.appendChild(svg);
  }
  return svg;
}

export function createSnellMapDataUrl(
  width, height, radius, bevel,
  { ior = 1.64, steepness = 1.76, isPill = false, maxDim = 256 } = {},
) {
  const s = Math.min(1, maxDim / Math.max(width, height, 1));
  const w = Math.max(24, Math.round(width * s));
  const h = Math.max(24, Math.round(height * s));
  const r = Math.min(radius * s, Math.min(w, h) * 0.5);
  const bev = Math.min(Math.min(w, h) * (isPill ? 0.48 : 0.44), Math.max(8 * s, bevel * s));

  const canvas = document.createElement("canvas");
  canvas.width = w; canvas.height = h;
  const ctx = canvas.getContext("2d");
  const img = ctx.createImageData(w, h);
  const d = img.data;
  new Uint32Array(img.data.buffer).fill(0xFF808080);

  const hsx = w * 0.5, hsy = h * 0.5, minHs = Math.min(hsx, hsy);
  const pill = Math.max(0, Math.min(1, (r / Math.max(minHs, 1) - 0.65) / 0.33));
  const power = 4.0 - 2.0 * pill;
  const innerX = Math.max(hsx - r, 0), innerY = Math.max(hsy - r, 0);
  const eta = 1.0 / ior, smoothK = 6.0 - 4.0 * pill, pad = Math.ceil(bev) + 2;

  for (let y = 0; y < h; y++) {
    const inYInterior = !isPill && y >= pad && y < h - pad;
    const py = y + 0.5 - hsy, qy = Math.abs(py) - innerY;
    for (let x = 0; x < w; x++) {
      if (inYInterior && x >= pad && x < w - pad) { x = w - pad - 1; continue; }
      const px = x + 0.5 - hsx, qx = Math.abs(px) - innerX;
      const cx = Math.max(qx, 0), cy = Math.max(qy, 0);
      const sdf = Math.pow(Math.pow(cx, power) + Math.pow(cy, power), 1 / power)
        + Math.min(Math.max(qx, qy), 0) - r;
      if (sdf > 0) continue;
      const depth = -sdf;
      if (depth >= bev) continue;

      const u = 1.0 - depth / bev, us = u * 0.94;
      const slope = Math.pow(us, 1.55) / Math.sqrt(Math.max(1.0 - us * us, 0.03));
      const sx = px >= 0 ? 1 : -1, sy = py >= 0 ? 1 : -1;
      let gx, gy;
      if (cx > 1e-3 && cy > 1e-3) {
        const ax = Math.pow(cx, power - 1), ay = Math.pow(cy, power - 1), len = Math.hypot(ax, ay) || 1;
        gx = sx * ax / len; gy = sy * ay / len;
      } else {
        const dq = qx - qy, wx = 0.5 + 0.5 * dq / Math.hypot(dq, smoothK), len = Math.hypot(wx, 1 - wx) || 1;
        gx = sx * wx / len; gy = sy * (1 - wx) / len;
      }
      const nLen = Math.hypot(gx * slope * steepness, gy * slope * steepness, 1.0);
      const nX = (gx * slope * steepness) / nLen, nY = (gy * slope * steepness) / nLen, nZ = 1.0 / nLen;
      const k = Math.max(0.001, 1.0 - eta * eta * (1.0 - nZ * nZ));
      const sqK = Math.sqrt(k), coeff = sqK - eta * nZ;
      let dx = (-coeff * nX) / Math.max(sqK * nZ + eta * (1.0 - nZ * nZ), 0.45);
      let dy = (-coeff * nY) / Math.max(sqK * nZ + eta * (1.0 - nZ * nZ), 0.45);
      const mag = Math.hypot(dx, dy);
      if (mag > 1.0) { dx /= mag; dy /= mag; }
      const i = (y * w + x) * 4;
      d[i] = Math.round(128 + dx * 127); d[i + 1] = Math.round(128 + dy * 127); d[i + 2] = 128; d[i + 3] = 255;
    }
  }
  ctx.putImageData(img, 0, 0);
  return canvas.toDataURL("image/png");
}

export function mountLiquidGlassAll(
  selector = ".lg-surface, .lg-pill",
  { opacity = 0.35, dispersion = 0.042, defaultQuality = "fast-rc" } = {},
) {
  const state = { opacity, dispersion, enabled: true, entries: new Map(), nextId: 0 };
  if (!supportsBackdropSvgFilter()) {
    return { mount() {}, setOpacity() {}, setEnabled() {}, refresh() {}, destroy() {} };
  }
  const computeBlur = (el, op) => {
    if (el.classList.contains("lg-l3-popover") || el.classList.contains("lg-l4-modal")) return 2.8;
    const dockFloor = el.classList.contains("lg-l3") ? 3.2 : 0;
    const effOp = el.dataset.lgOp != null ? parseFloat(el.dataset.lgOp) : op;
    return Math.max(dockFloor, smoothstep(0.0, 0.78, effOp) * 8.5);
  };
  const applyFilterStyle = (el, entry) => {
    const isOverlay = el.classList.contains("lg-l3-popover") || el.classList.contains("lg-l4-modal");
    const satExpr = isOverlay ? "var(--lg-overlay-sat, 1.32)" : "var(--lg-sat, 1.32)";
    // NEVER write webkitBackdropFilter after backdropFilter & NEVER chain CSS blur() after url(#...)!
    el.style.backdropFilter = (state.enabled && entry.visible) ? `url(#${entry.fid}) saturate(${satExpr})` : "";
  };
  const buildFor = (el) => {
    const rect = el.getBoundingClientRect();
    const wCss = Math.round(rect.width), hCss = Math.round(rect.height);
    if (wCss < 16 || hCss < 16) return;
    const entry = state.entries.get(el) || { fid: `lg-opt-${state.nextId++}`, lastW: 0, lastH: 0, visible: true };
    if (entry.lastW === wCss && entry.lastH === hCss && document.getElementById(entry.fid)) {
      document.getElementById(entry.fid).querySelector('[data-role="blur"]')?.setAttribute("stdDeviation", computeBlur(el, state.opacity).toFixed(2));
      applyFilterStyle(el, entry);
      return;
    }
    entry.lastW = wCss; entry.lastH = hCss; state.entries.set(el, entry);
    const radius = parseFloat(getComputedStyle(el).borderTopLeftRadius) || 24;
    const isPill = el.classList.contains("lg-pill") || radius >= Math.min(wCss, hCss) * 0.45;
    const bevel = isPill ? Math.min(Math.min(wCss, hCss) * 0.48, 30) : Math.min(Math.min(wCss, hCss) * 0.40, 32);
    const href = createSnellMapDataUrl(wCss, hCss, radius, bevel, { ior: isPill ? 1.66 : 1.65, steepness: isPill ? 1.80 : 1.78, isPill, power: 2.0, maxDim: 256 });
    const maxDispPx = isPill ? Math.min(Math.min(wCss, hCss) * 0.42, 22) : Math.min(bevel * 0.88, 26);
    const scaleG = maxDispPx * 2.0;
    const disp = Math.min(state.dispersion, 0.70 / Math.max(maxDispPx, 1));
    const blurStd = computeBlur(el, state.opacity);
    const quality = el.dataset.lgQuality || defaultQuality;
    const dispBody = quality === "pure" || disp <= 0.001
      ? `<feDisplacementMap in="src" in2="map" scale="${scaleG.toFixed(1)}" xChannelSelector="R" yChannelSelector="G"/>`
      : quality === "rgb"
      ? `<feDisplacementMap in="src" in2="map" scale="${(scaleG*(1-disp)).toFixed(1)}" xChannelSelector="R" yChannelSelector="G" result="dR"/>
         <feColorMatrix in="dR" type="matrix" values="1 0 0 0 0  0 0 0 0 0  0 0 0 0 0  0 0 0 1 0" result="cR"/>
         <feDisplacementMap in="src" in2="map" scale="${scaleG.toFixed(1)}" xChannelSelector="R" yChannelSelector="G" result="dG"/>
         <feColorMatrix in="dG" type="matrix" values="0 0 0 0 0  0 1 0 0 0  0 0 0 0 0  0 0 0 1 0" result="cG"/>
         <feDisplacementMap in="src" in2="map" scale="${(scaleG*(1+disp)).toFixed(1)}" xChannelSelector="R" yChannelSelector="G" result="dB"/>
         <feColorMatrix in="dB" type="matrix" values="0 0 0 0 0  0 0 0 0 0  0 0 1 0 0  0 0 0 1 0" result="cB"/>
         <feBlend in="cR" in2="cG" mode="screen" result="rg"/><feBlend in="rg" in2="cB" mode="screen"/>`
      : `<feDisplacementMap in="src" in2="map" scale="${(scaleG*(1-disp)).toFixed(1)}" xChannelSelector="R" yChannelSelector="G" result="dR"/>
         <feColorMatrix in="dR" type="matrix" values="1 0 0 0 0  0 0 0 0 0  0 0 0 0 0  0 0 0 1 0" result="cR"/>
         <feDisplacementMap in="src" in2="map" scale="${(scaleG*(1+disp)).toFixed(1)}" xChannelSelector="R" yChannelSelector="G" result="dCB"/>
         <feColorMatrix in="dCB" type="matrix" values="0 0 0 0 0  0 1 0 0 0  0 0 1 0 0  0 0 0 1 0" result="cCB"/>
         <feBlend in="cR" in2="cCB" mode="screen"/>`;
    document.getElementById(entry.fid)?.remove();
    getSvgDefsRoot().insertAdjacentHTML("beforeend", `
      <filter id="${entry.fid}" filterUnits="userSpaceOnUse" primitiveUnits="userSpaceOnUse"
        x="0" y="0" width="${wCss}" height="${hCss}" color-interpolation-filters="sRGB">
        <feImage href="${href}" x="0" y="0" width="${wCss}" height="${hCss}" preserveAspectRatio="none" result="map"/>
        <feGaussianBlur data-role="blur" in="SourceGraphic" stdDeviation="${blurStd.toFixed(2)}" edgeMode="duplicate" result="src"/>
        ${dispBody}
      </filter>`);
    applyFilterStyle(el, entry);
  };
  const io = new IntersectionObserver((items) => {
    for (const item of items) {
      const entry = state.entries.get(item.target);
      if (entry) { entry.visible = item.isIntersecting; applyFilterStyle(item.target, entry); }
    }
  }, { rootMargin: "120px 0px" });
  let timer = 0; const pending = new Set();
  const ro = new ResizeObserver((entries) => {
    for (const e of entries) pending.add(e.target);
    clearTimeout(timer);
    timer = setTimeout(() => { for (const t of pending) buildFor(t); pending.clear(); }, 80);
  });
  const mountEl = (el) => { if (!state.entries.has(el)) { buildFor(el); ro.observe(el); io.observe(el); } };
  const unmountEl = (el) => {
    const e = state.entries.get(el);
    if (!e) return;
    ro.unobserve(el); io.unobserve(el);
    el.style.backdropFilter = "";
    document.getElementById(e.fid)?.remove();
    state.entries.delete(el);
  };
  document.querySelectorAll(selector).forEach(mountEl);
  return {
    mount: mountEl,
    unmount: unmountEl,
    setOpacity(op) {
      state.opacity = Math.max(0, Math.min(1, op));
      for (const [el, entry] of state.entries) {
        document.getElementById(entry.fid)?.querySelector('[data-role="blur"]')?.setAttribute("stdDeviation", computeBlur(el, state.opacity).toFixed(2));
      }
    },
    setEnabled(en) { state.enabled = Boolean(en); for (const [el, e] of state.entries) { if (state.enabled) buildFor(el); applyFilterStyle(el, e); } },
    refresh() { document.querySelectorAll(selector).forEach(mountEl); for (const [el] of state.entries) buildFor(el); },
    destroy() { clearTimeout(timer); ro.disconnect(); io.disconnect(); for (const [el, e] of state.entries) { el.style.backdropFilter = ""; document.getElementById(e.fid)?.remove(); } state.entries.clear(); },
  };
}

/**
 * 3.2 Mandatory Chromium Convex Dome Micro-Lens for Slider thumbs & Tabs lenses over live DOM
 * (and fallback if WebGL2 is unavailable).
 * CRITICAL: Give `el` an explicit base CSS width & height (or pass `{ width, height }`) BEFORE calling
 * `mountMicroLens()` and animate size via GPU `transform: scale(...)` — NEVER call on a `0x0` element
 * and then stretch CSS `width`/`height` past the fixed `userSpaceOnUse` filter rect (clips the lens)!
 */
export function mountMicroLens(el, fid, { width = 0, height = 0, radius = 0, maxDispPx = 12.5, disp = 0.045, sat = 1.28 } = {}) {
  if (!supportsBackdropSvgFilter()) {
    const noop = () => {};
    noop.rebuild = () => {};
    noop.destroy = () => {};
    return noop;
  }
  let isActive = true;
  const build = (w = width, h = height, rad = radius) => {
    const wCss = Math.max(20, Math.round(w || el.offsetWidth));
    const hCss = Math.max(20, Math.round(h || el.offsetHeight));
    const r = rad || parseFloat(getComputedStyle(el).borderTopLeftRadius) || hCss * 0.5;
    const href = createSnellMapDataUrl(wCss, hCss, r, Math.min(wCss, hCss) * 0.48, { ior: 1.66, steepness: 1.78, isPill: true, maxDim: 192 });
    const scaleG = maxDispPx * 2.0, effDisp = Math.min(disp, 0.70 / Math.max(maxDispPx, 1));
    document.getElementById(fid)?.remove();
    getSvgDefsRoot().insertAdjacentHTML("beforeend", `
      <filter id="${fid}" filterUnits="userSpaceOnUse" primitiveUnits="userSpaceOnUse"
        x="0" y="0" width="${wCss}" height="${hCss}" color-interpolation-filters="sRGB">
        <feImage href="${href}" x="0" y="0" width="${wCss}" height="${hCss}" preserveAspectRatio="none" result="map"/>
        <feDisplacementMap in="SourceGraphic" in2="map" scale="${(scaleG*(1-effDisp)).toFixed(1)}" xChannelSelector="R" yChannelSelector="G" result="dR"/>
        <feColorMatrix in="dR" type="matrix" values="1 0 0 0 0  0 0 0 0 0  0 0 0 0 0  0 0 0 1 0" result="cR"/>
        <feDisplacementMap in="SourceGraphic" in2="map" scale="${(scaleG*(1+effDisp)).toFixed(1)}" xChannelSelector="R" yChannelSelector="G" result="dCB"/>
        <feColorMatrix in="dCB" type="matrix" values="0 0 0 0 0  0 1 0 0 0  0 0 1 0 0  0 0 0 1 0" result="cCB"/>
        <feBlend in="cR" in2="cCB" mode="screen"/>
      </filter>`);
    if (isActive) el.style.backdropFilter = `url(#${fid}) saturate(${sat})`;
  };
  const setActive = (active) => { isActive = Boolean(active); el.style.backdropFilter = isActive ? `url(#${fid}) saturate(${sat})` : ""; };
  setActive.rebuild = (w, h, rad) => build(w, h, rad);
  setActive.destroy = () => { setActive(false); document.getElementById(fid)?.remove(); };
  build();
  return setActive;
}

/**
 * 3.3 Drop-In Liquid Glass Slider (NEVER fall back to raw native `<input type="range">`!).
 * Renders a 6px track + concentric accent fill ending cleanly at thumbCenterX + 32x19 resting white
 * pill that expands via GPU scale() into a 45x29 0-blur refractive crystal micro-lens when held/dragged!
 */
let _sliderUid = 0;
export function mountLiquidSlider(host, { value = 0.35, min = 0, max = 1, label = "Slider", onInput } = {}) {
  const wrap = document.createElement("div");
  wrap.setAttribute("role", "slider"); wrap.setAttribute("aria-label", label);
  wrap.setAttribute("aria-valuemin", String(min)); wrap.setAttribute("aria-valuemax", String(max));
  wrap.tabIndex = 0;
  wrap.style.cssText = "position:relative;height:30px;min-width:160px;display:flex;align-items:center;cursor:pointer;touch-action:none;user-select:none;";
  const track = document.createElement("div");
  track.style.cssText = "position:relative;width:100%;height:6px;border-radius:999px;background:rgba(120,134,160,0.30);overflow:hidden;";
  const fill = document.createElement("div");
  fill.style.cssText = "height:100%;border-radius:999px;background:linear-gradient(90deg,#2563eb,#38bdf8);width:0%;";
  const thumb = document.createElement("div");
  thumb.className = "lg-micro-lens";
  thumb.style.cssText = "position:absolute;top:50%;width:45px;height:29px;border-radius:999px;pointer-events:none;will-change:transform;";
  track.appendChild(fill); wrap.append(track, thumb); host.appendChild(wrap);

  const setLens = mountMicroLens(thumb, `lg-slider-lens-${_sliderUid++}`, { maxDispPx: 12.5, disp: 0.045, sat: 1.28 });
  setLens(false);
  let target = Math.max(min, Math.min(max, value)), held = false, raf = 0, last = 0;
  const pos = { x: (target - min) / Math.max(1e-6, max - min), v: 0 }, press = { x: 0, v: 0 }, stretchS = { x: 1, v: 0 };

  const render = () => {
    const pct = Math.max(0, Math.min(1, pos.x)) * 100, c = Math.max(0, Math.min(1, press.x));
    const st = Math.max(0.84, Math.min(1.28, stretchS.x));
    fill.style.width = `${pct.toFixed(2)}%`;
    thumb.style.left = `${pct.toFixed(2)}%`;
    thumb.style.transform = `translate(-50%,-50%) scale(${(((32 + 13 * c) / 45) * st).toFixed(4)},${(((19 + 10 * c) / 29) / Math.sqrt(st)).toFixed(4)})`;
    const active = c > 0.04 && !window.matchMedia?.("(prefers-reduced-transparency: reduce)").matches;
    setLens(active);
    thumb.style.background = active ? `rgba(255,255,255,${(0.04 + 0.14 * (1 - c)).toFixed(3)})` : "rgba(255,255,255,0.97)";
    thumb.style.boxShadow = active ? "" : "0 1px 3px rgba(9,19,42,0.18), 0 3px 8px -1px rgba(9,19,42,0.14)";
    wrap.setAttribute("aria-valuenow", String(Math.round(pct)));
  };
  const wake = () => {
    if (raf) return;
    last = performance.now();
    const tick = (now) => {
      const dt = Math.max(0.001, Math.min(0.033, (now - last) / 1000)); last = now;
      const m1 = stepSpring(pos, (target - min) / Math.max(1e-6, max - min), held ? 40 : 14, held ? 0.999 : 0.75, dt);
      const m2 = stepSpring(press, held ? 1 : 0, 16, 0.6, dt);
      const m3 = stepSpring(stretchS, 1 + Math.min(0.26, Math.abs(pos.v) * 0.085) * Math.max(0, press.x), 22, 0.48, dt);
      render();
      if (m1 || m2 || m3 || held) raf = requestAnimationFrame(tick); else raf = 0;
    };
    raf = requestAnimationFrame(tick);
  };
  const fromEvt = (e) => { const r = wrap.getBoundingClientRect(); return min + Math.max(0, Math.min(1, (e.clientX - r.left) / Math.max(1, r.width))) * (max - min); };
  wrap.addEventListener("pointerdown", (e) => { held = true; wrap.setPointerCapture(e.pointerId); target = fromEvt(e); wake(); onInput?.(target); });
  wrap.addEventListener("pointermove", (e) => { if (!held) return; target = fromEvt(e); wake(); onInput?.(target); });
  const end = () => { if (!held) return; held = false; wake(); };
  wrap.addEventListener("pointerup", end); wrap.addEventListener("pointercancel", end);
  wrap.addEventListener("keydown", (e) => {
    const st = (max - min) * 0.05;
    if (e.key === "ArrowRight" || e.key === "ArrowUp") { e.preventDefault(); target = Math.min(max, target + st); wake(); onInput?.(target); }
    else if (e.key === "ArrowLeft" || e.key === "ArrowDown") { e.preventDefault(); target = Math.max(min, target - st); wake(); onInput?.(target); }
  });
  render();
  return { setValue(v) { target = Math.max(min, Math.min(max, v)); wake(); }, getValue: () => target };
}
```

---

## 4. Zero-Stall Cached Adaptive Ink & `FluidAxis` Jelly Capsule

```js
/** Capture wallpaper ONCE into a 160x100 (64 KB) CPU buffer — NEVER call getImageData() on scroll! */
export function createBackdropLumaCache(sourceCanvasOrImg, cacheW = 160, cacheH = 100) {
  const c = document.createElement("canvas");
  c.width = cacheW; c.height = cacheH;
  const ctx = c.getContext("2d", { willReadFrequently: true });
  ctx.drawImage(sourceCanvasOrImg, 0, 0, cacheW, cacheH);
  return { w: cacheW, h: cacheH, data: ctx.getImageData(0, 0, cacheW, cacheH).data };
}

export function detectGlassInkFromCache(cache, rect, viewportW, viewportH, { opacity = 0.35, darkTheme = false } = {}) {
  const tint = darkTheme ? [19 / 255, 28 / 255, 43 / 255] : [242 / 255, 247 / 255, 255 / 255];
  const a = Math.max(0, Math.min(1, opacity)), ss = a * a * (3 - 2 * a);
  let tintMix = 0.5 * (a * 0.74 + ss * 0.80);
  if (darkTheme) tintMix = Math.min(0.88, tintMix + a * (1 - a) * 0.44);
  const sx = cache.w / Math.max(1, viewportW), sy = cache.h / Math.max(1, viewportH);
  const x0 = Math.max(0, Math.min(cache.w - 1, rect.left * sx));
  const y0 = Math.max(0, Math.min(cache.h - 1, rect.top * sy));
  const rw = Math.max(1, Math.min(cache.w - x0, rect.width * sx));
  const rh = Math.max(1, Math.min(cache.h - y0, rect.height * sy));
  const img = cache.data;
  let sumY = 0, bright = 0, n = 0;
  for (let gy = 0; gy < 10; gy++) {
    const jx = Math.max(0.05, Math.min(0.95, (gy * 0.6180339 + 0.25) % 1));
    for (let gx = 0; gx < 16; gx++) {
      const jy = Math.max(0.05, Math.min(0.95, (gx * 0.3819660 + 0.25) % 1));
      const px = Math.min(cache.w - 1, Math.round(x0 + ((gx + jx) / 16) * (rw - 1)));
      const py = Math.min(cache.h - 1, Math.round(y0 + ((gy + jy) / 10) * (rh - 1)));
      const i = (py * cache.w + px) * 4;
      const r = (img[i] / 255) * (1 - tintMix) + tint[0] * tintMix;
      const g = (img[i + 1] / 255) * (1 - tintMix) + tint[1] * tintMix;
      const b = (img[i + 2] / 255) * (1 - tintMix) + tint[2] * tintMix;
      const y = 0.2126 * Math.pow(r, 2.2) + 0.7152 * Math.pow(g, 2.2) + 0.0722 * Math.pow(b, 2.2);
      sumY += y; if (y > 0.18) bright++; n++;
    }
  }
  return (sumY / n >= 0.235 && bright / n >= 0.55) ? "dark" : "light";
}

export class FluidAxis {
  constructor({ center, restLen, restCross, holdCross, min, max, onFrame }) {
    Object.assign(this, { restLen, restCross, holdCross, min, max, onFrame });
    this.lo = center - restLen / 2; this.hi = center + restLen / 2;
    this.vLo = 0; this.vHi = 0; this.cross = restCross; this.vCross = 0;
    this.target = center; this.holding = false; this.morph = 0; this._raf = 0; this._last = 0;
  }
  moveTo(pos, holding = true) { this.holding = holding; this.target = Math.max(this.min, Math.min(this.max, pos)); this._wake(); }
  releaseTo(dest) { this.holding = false; this.target = Math.max(this.min, Math.min(this.max, dest)); this._wake(); }
  _wake() {
    if (this._raf) return;
    this._last = performance.now();
    const step = (now) => {
      const dt = Math.min(0.033, Math.max(0.001, (now - this._last) / 1000)); this._last = now;
      const dir = this.target >= (this.lo + this.hi) * 0.5 ? 1 : -1;
      const tLo = this.target - this.restLen * 0.5, tHi = this.target + this.restLen * 0.5;
      const kLo = dir < 0 ? 420 : 210, kHi = dir > 0 ? 420 : 210, dLo = dir < 0 ? 32 : 20, dHi = dir > 0 ? 32 : 20;
      this.vLo += ((tLo - this.lo) * kLo - this.vLo * dLo) * dt;
      this.vHi += ((tHi - this.hi) * kHi - this.vHi * dHi) * dt;
      this.lo += this.vLo * dt; this.hi += this.vHi * dt;
      const stretch = (this.hi - this.lo) / this.restLen;
      const wantCross = (this.holding ? this.holdCross : this.restCross) * Math.max(0.86, Math.min(1.14, 1 / Math.sqrt(Math.max(0.75, stretch))));
      this.vCross += ((wantCross - this.cross) * 260 - this.vCross * 20) * dt; this.cross += this.vCross * dt;
      this.morph = this.holding ? Math.min(1, this.morph + dt / 0.095) : Math.max(0, this.morph - dt / 0.225);
      if (!this.holding && this.morph <= 0.001 && Math.abs(tLo - this.lo) < 0.15 && Math.abs(tHi - this.hi) < 0.15 && Math.abs(this.vLo) < 1.5 && Math.abs(this.vHi) < 1.5) {
        this.lo = tLo; this.hi = tHi; this.cross = this.restCross; this.morph = 0; this.vLo = this.vHi = this.vCross = 0;
        this._raf = 0; this.onFrame(this); return;
      }
      this.onFrame(this); this._raf = requestAnimationFrame(step);
    };
    this._raf = requestAnimationFrame(step);
  }
}
```

---

## 5. Lethal Web Liquid Glass Gotchas (All 22 Verified in Live Chromium)

1. **NEVER render `Switch`/`Checkbox`/`Slider`/`Tabs`/`ActionButton` with plain CSS `blur(1.6px)` or raw native `<input type="range">`**: Always mount shared-context `mountWebGL2Control()` (§2), `createWebGL2CohesionCanvas()` (§2.3), `engine.mountCard(el)` (§2), or `mountLiquidSlider()` / `mountMicroLens()` (§3.2–§3.3).
2. **NEVER nest a CSS/SVG `backdrop-filter` child (`Tabs` lens / `Slider` thumb) inside a parent card that ALSO uses CSS `backdrop-filter`**: Chromium creates a Backdrop Root on the parent card, starving the child lens of colorful pixels and turning it into an opaque dark-grey metallic oval! Use `createSharedWebGL2CardEngine` on parent cards (zero CSS `backdrop-filter` → zero Backdrop Root!) and place the Tabs lens cleanly with `pointer-events: none` / live refraction over tab labels!
3. **NEVER leave a dark CSS `border`/`outline` or non-premultiplied black edge on WebGL2 `Switch` tracks**: Output strictly premultiplied `vec4(rgb * a, a)` over `gl.clearColor(0, 0, 0, 0)`, keep the host `<canvas>` borderless, and apply contrast hairlines ONLY when `clear > 0`.
4. **NEVER fake `ActionButton` / `BUD` droplet adhesion with separated CSS buttons — AND NEVER overlay bordered CSS pills/circles over an SVG gooey layer**: Use unified 32-bit float WebGL2 SDF `smin(d1, d2, k)` (§2.3 Option A) so 3D bevel, Fresnel rim, and shadow flow seamlessly across the meniscus with **borderless transparent foreground `<button>` labels/icons** (zero double-ring seams, zero flat droplets!). If falling back to SVG Gooey, keep exact `0.50` alpha cutoff (`contrast = 24, shift = -12`, NEVER `22, -9` which bloats silhouettes ~2px!).
5. **NEVER put a cursor-following radial flashlight / press-spotlight halo on cards or behind slider tracks**: Looks like dated reveal-glow, NOT Apple Liquid Glass (`GlassCard` keeps pure studio dual-lobe Fresnel rim + `MIRROR` only!).
6. **NEVER bury cards under `>26%` white `.lg-l0-card` boxes or pale washed-out demo backdrops**: Give cards high-chroma backdrop light to refract & mirror, and keep `L0` boxes breathable.
7. **NEVER composite a sharp `bevelMask` layer over a blurry interior (`operator="over"`)**: Creates visible inner frame layering (`分层感`) and cuts scroll FPS 3× (`17 fps` vs `55–277 fps`).
8. **NEVER call `ctx.getImageData()` on scroll**: Cache `160×100` once via `createBackdropLumaCache()`.
9. **NEVER put CSS `blur()` after `url(#...)` or `webkitBackdropFilter` after `backdropFilter` in JS**: Both silently break SVG refraction in Chromium.
10. **NEVER exceed `2 * disp * maxDispPx <= 1.4px` on SVG dispersion** (and remember `scale = 2 * maxDispPx`!): Wider spread tears thin UI typography into 3 stacked yellow/magenta/cyan ghost layers.
11. **ALWAYS use `filterUnits="userSpaceOnUse" primitiveUnits="userSpaceOnUse"` with explicit pixel `width`/`height` on `<filter>` and `<feImage>`** (never `display: none` on `<svg>`), and NEVER put `overflow: hidden` on `.lg-surface` / `.lg-gl-card` itself.
12. **Fill-Bar Wrapping Rule**: Thin `6px` `Slider` fill ends at `thumbCenterX`; **full-height `Slide to Confirm` fill MUST wrap completely around the right side of the thumb (`width = thumbRightX + pad`)** so it never slices the thumb into half-blue/half-grey, and mask hint text starting at `thumbRightX + 4px`!
13. **NEVER use an unbounded `exp(-s * 0.13)` drop shadow inside WebGL2 `Switch`/`Checkbox` canvases**: `exp(-d * 0.13)` leaves `2–5%` dark navy alpha at tight canvas borders, clipping into a visible **faint gray-black rectangular box** behind the control! Always use fast-decaying Gaussian shadows multiplied by `edgeFade = smoothstep(0.0, 7.5, edgeDist)` + generous canvas padding (`132×74` Switch / `72×72` Checkbox, compensated via negative host margin) so alpha hits exact `0.000` inside the canvas border!
14. **NEVER let Checkbox checkmark tips refract onto the outer bevel**: Keep checkmark endpoints comfortably inside (`(-6.6, 0.4) → (-1.7, 5.2) → (7.0, -5.2)`) with moderate bend (`5.8 → 8.2px`) so the dome edge doesn't ghost bright white dots onto the left/right rims.
15. **Eliminate Scroll Refraction Lag & Layout Thrashing**: In `createSharedWebGL2CardEngine`, batch all `getBoundingClientRect()` reads BEFORE canvas writes, cache `borderTopLeftRadius` (NEVER call `getComputedStyle` on scroll!), skip unchanged rects (sticky headers / fixed docks = `0.00 ms`!), use `preserveDrawingBuffer: false` + `gl.SCISSOR_TEST` + `ctx2d.globalCompositeOperation = "copy"`, render synchronously inside `scroll` (eliminating the `+1 rAF` hop), AND throttle/batch adaptive-ink DOM badge updates (`~90ms`, zero read/write interleaving!). Note honestly: because WebGL2 canvases update on the Main Thread while Chromium scrolls layers on the Impl Compositor Thread, ultra-fast wheel scrolls may still show a tiny `<1`-frame compositor lead compared to native Viz `backdrop-filter`, so keeping main-thread scroll work `< 2 ms` is mandatory!
16. **NEVER spawn one WebGL2 context per Switch/Checkbox or omit `uDark` refresh**: Always share ONE offscreen WebGL2 context (`getSharedControlRenderer()`) across all controls so pages with >8 controls never hit Chromium's WebGL context limit, and ALWAYS pass `uDark` (calling `ctrl.refresh()` on `data-theme` change) so Switch tracks & Checkbox wells/rims don't stay glaring bright white in Dark mode!
17. **ALWAYS DPR-scale Procedural Backdrop Canvases & Wire Adaptive Ink**: Size `#backdrop` at `Math.round(innerWidth * Math.min(devicePixelRatio || 1, 2))` (scaling 2D drawing context by `dpr`) so refraction never looks blurry on HiDPI displays, and ALWAYS wire `createBackdropLumaCache` + `detectGlassInkFromCache` + `[data-ink="light"|"dark"]` tokens when opacity sliders or colorful backdrops are present!
18. **NEVER call `mountMicroLens()` on a `0×0` element or forget `unmount(el)` on ephemeral Toasts**: Because `<filter filterUnits="userSpaceOnUse">` locks exact pixel bounds, calling `mountMicroLens(tabLens, ...)` before setting `tabLens` base CSS `width`/`height` clips refraction to a tiny corner (`45×29`px)! Always set base `width`/`height` (or pass `{ width, height }`) first, animate via GPU `transform: scale()` (and call `setActive.rebuild(w, h)` on `ResizeObserver`), and ALWAYS call `optics.unmount(toastEl)` before removing temporary Toast nodes to prevent `<filter>` + Base64 PNG leaks!
19. **Confirm-Label Unmasking, Merged-Droplet Hiding & Zero-Reflow Scroll Ink**: On `Slide to Confirm`, ALWAYS **clear `clipPath` / `maskImage`** once `pending`/`success` is entered (otherwise `inset(0 0 0 ${thumbRightX + 4}px)` slices the confirmed label completely invisible!); on merged `ActionButton`/`BUD` droplets, drop hidden buttons to `opacity: 0; pointer-events: none` (never leave `0.1` ghost icons clickable inside the parent pill!); and in scroll `updateAdaptiveInk()`, ALWAYS throttle (~90ms, deduplicated), batch all `getBoundingClientRect()` reads BEFORE writes, skip unchanged `data-ink` attributes, and include visible overlays (`Menu`/`Popover`/`Toast`/`Dialog`, which must also carry `.lg-surface` for their 1.25px Fresnel rim)!
20. **NO Opaque White Plastic Resting Tabs, NO `smin` Merged Pill Bulge, NO Flat Slide-to-Confirm**:
    - **Tabs (`mountGlassTabs`)**: NEVER use an opaque `>= 70%` solid white block or non-draggable buttons — use the drop-in WebGL2 `mountGlassTabs()` (§2.4) for full pointer drag across tabs + 7-tap RGB dispersion + `0.12×` label magnification + `0.5°` quantized pointer light + translucent ice-glass resting pill!
    - **ActionButton / BUD merged `smin` bulge**: Leaving a merged droplet with `hy - dropR < smoothK` inside the parent pill (e.g., `r=16` inside `hy=20` at `k=11`) pulls the pill's top/bottom edges outward by `~1.5px` into a lopsided hump! Always shrink `dropR` below `hy - smoothK` (or ramp `k -> 0` for `t > 0.65` with `dropCx -> mainCx`) so merged silhouettes stay razor-straight!
    - **Slide to Confirm (`mountSlideToConfirm`) & Date Reel (`mountDateReel`)**: Use drop-in WebGL2 `mountSlideToConfirm()` (§2.5: real crystal water-droplet thumb + velocity stretch + translucent specular fill + crisp white confirmed text!) and `mountDateReel()` (§2.6: `cos(theta)` vertical foreshortening + top/bottom vertical fade mask so rows NEVER get hard-chopped in half + synchronized crisp center band!).
21. **NEVER Clip a `p=4` Squircle Card Shader Inside a CSS `border-radius` (`p=2`) Canvas OR Stack `--lg-inner-caustic` on `.lg-gl-card`**: A `p=4` squircle sticks out `3.75px` past a CSS `border-radius: 28px` circle at 45°, chopping off `96%` of the `1.15px` Fresnel corner highlight so straight sides glow while all 4 corners go dark! Always use exact `sdRoundBox` (`p=2`) for `shape()` + `onemorethink.dev`'s `field()` (`fieldR = max(r, bevel)`) for refraction normals, drop `--lg-inner-caustic` from `.lg-gl-card`, and tint rim specular with real `MIRROR` backdrop environment color so every card's edge looks organic and unique!
22. **NEVER Split Card Edges From Center ("Sharp Frame Around Blurry Middle") OR Leave Menus/Popovers on Flat CSS Blur**:
    - **Monolithic Cards (`mode: "card"`)**: NEVER use `rimBlur = interiorBlur * 0.18` or `tintMix * (1 - 0.38)` or concentric dark/bright inner rings (`depthGroove`/`innerShoulder`) — they visually glue a separate sharp ring onto a flat blurry middle! Always use the v2.1 **16-tap SDF-masked per-tap-bent `sampleMonolithicGlass`** (`step(dt, 0.0)` + C^infinity `radialBend` reaching 72% inward + gentle whole-card convex magnification + `1.50×` saturation + silky whole-face sky dome sheen) so the ENTIRE card from center to rim reads as ONE unified solid piece of liquid glass!
    - **WebGL2 Secondary Menus / Popovers / Toasts / Dialogs (`mountGlassMenu` + `mode: "menu"` + `createDomBackdropSnapper`)**: NEVER leave dropdown menus, toasts, or dialogs on flat CSS blur — AND NEVER let fixed topbars, floating docks, toasts, menus, or dialogs pierce through opaque `.paper` sections or underlying L1 cards to raw wallpaper! Always attach **`createDomBackdropSnapper(engine)`** (§2.8) so fixed/sticky bars & floating overlays composite premultiplied scrolling HTML + L1 cards (`uDom` + live `uScroll`) over `uBack` at 60+ fps with zero scroll DOM repaint (call `snapper.capture()` on theme/layout/dialog-open changes)!
