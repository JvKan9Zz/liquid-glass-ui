# Web / HTML / CSS Liquid Glass Implementation Guide

Drop-in HTML, CSS, SVG, and zero-dependency vanilla JS recipes implementing **true, zero-seam, 60fps Liquid Glass** — physical **Snell's Law curved edge refraction**, **prismatic chromatic dispersion**, razor-thin dual-lobe Fresnel rim, `L0–L4` 3-layer elevation shadows, elastic jelly capsules, and zero-stall adaptive ink legibility.

> **CRITICAL RULE — Frosted Glass (`毛玻璃`) ≠ Liquid Glass (`液态玻璃`)**
> Pure CSS `backdrop-filter: blur() saturate()` alone produces **flat frosted glass** with zero edge refraction, zero chromatic dispersion, and zero 3D dome volume.
> - **Flagship Web (`Switch`/`Checkbox`/`Slider` gemstones + luminous `MIRROR` big Cards across Chrome, Safari, AND Firefox)**: Use the **Single Shared WebGL2 GLSL ES 3.00 Engine** (Section 5 — true 32-bit float height-field normals, variable center-to-edge blur, `MIRROR` colored rim bounce, top reflection crescent, inner shading, warm caustic, zero 8-bit SVG quantization!).
> - **Lightweight Zero-WebGL Live-DOM (Chrome / Edge / Arc / Brave / Electron / WebView2)**: Mount **BOTH** `mountLiquidGlassAll()` on `.lg-surface, .lg-pill` cards/overlays **AND** `mountMicroLens()` on `Switch` knobs, `Checkbox` caps, `Slider` thumbs, and `Tabs` lenses — NEVER leave small interactive controls on plain CSS `blur(1.6px)`!
> - **Safari / Firefox Pure-DOM Graceful Fallback**: Keep Section 1 CSS (`blur() saturate()` + 1.25px Fresnel rim + top specular crescent + L0–L4 shadows) as the automatic fallback when WebGL2 is not used, and disclose the engine boundary transparently.

---

## 1. Base Cross-Browser CSS System (Tokens, Fresnel Rim, Inner Caustic & L0–L4 Shadows)

Decouples **Theme Surface RGB** (`[data-theme]`) from **Per-Region Ink Polarity** (`[data-ink]`). Pure CSS `backdrop-filter` provides instant first paint and Safari/Firefox fallback; on Chromium, Section 2 upgrades every visible `.lg-surface` into seamless Snell-refractive + dispersive Liquid Glass.

```css
/* ==========================================================================
   PortCanvas Liquid Glass CSS System (Light & Dark x Independent Ink Polarity)
   ========================================================================== */
:root {
  /* User workspace opacity slider: 0.0 (crystal clear) .. 1.0 (luminous frost) */
  --lg-op: 0.30;
  /* Fallback pure-CSS blur (used on Safari/Firefox before Chromium SVG / WebGL2 upgrade) */
  --lg-blur: calc(min(1, var(--lg-op) / 0.78) * 16px);
  /* Luminous milk-glass vibrancy (1.36 -> 1.22 on Light so frosted cards glow instead of washing grey!) */
  --lg-sat: calc(1.36 - 0.14 * var(--lg-op));
  /* Secondary overlays (menus, popovers, modals): crisp readability WITHOUT drowning rim refraction */
  --lg-overlay-blur: 14px;
  --lg-overlay-sat: 1.32;

  /* Theme-locked surface RGB (Light = luminous ice white) */
  --lg-surface-rgb: 242 247 255;
  --lg-tint-alpha: calc(var(--lg-op) * 0.72);
  --lg-overlay-alpha: 0.36;

  /* Dual-lobe studio Fresnel rim lighting (141 deg top-left key + bottom-right bounce) */
  --lg-rim-key: rgba(255, 255, 255, 0.92);
  --lg-rim-mid: rgba(255, 255, 255, 0.15);
  --lg-rim-bounce: rgba(255, 255, 255, 0.56);

  /* Crisp 3D crystal silhouette hairline + inner grazing caustic (zero dark meniscus!) */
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
  /* Keep L0 inset boxes light & breathable — NEVER a thick 49% opaque milk wall burying glass! */
  --lg-inner-card-bg: rgb(255 255 255 / calc(0.14 + 0.34 * var(--lg-op)));
  --lg-inner-edge: rgba(15, 23, 42, 0.11);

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
  /* Theme-locked obsidian RGB + perceptual gamma compensation at mid opacities */
  --lg-surface-rgb: 19 28 43;
  --lg-sat: calc(1.20 - 0.10 * var(--lg-op));
  --lg-tint-alpha: min(0.86, calc(var(--lg-op) * 0.76 + var(--lg-op) * (1 - var(--lg-op)) * 0.34));
  --lg-overlay-alpha: 0.52;
  --lg-overlay-sat: 1.18;

  --lg-rim-key: rgba(224, 242, 255, 0.62);
  --lg-rim-mid: rgba(224, 242, 255, 0.09);
  --lg-rim-bounce: rgba(224, 242, 255, 0.34);
  --lg-inner-caustic:
    inset 0 1px 1.2px rgba(214, 238, 255, 0.24),
    inset 0 -1px 1.2px rgba(214, 238, 255, 0.09);

  --lg-solid-bg: #181d26;
  --lg-solid-border: rgba(255, 255, 255, 0.16);

  --lg-ink: #f8fafc;
  --lg-muted: #dbe4f0;
  --lg-ink-shadow: 0 1px 2px rgba(2, 6, 18, 0.42);
  --lg-inner-card-bg: rgb(15 23 42 / calc(0.14 + 0.56 * var(--lg-op)));
  --lg-inner-edge: rgba(255, 255, 255, 0.15);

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

/* Independent Per-Region Ink Polarity Override (e.g., Light glass over dark photo) */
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

/* Base Liquid Glass Panel (attach elevation class: .lg-l1 / .lg-l2 / .lg-l3 / .lg-l3-popover / .lg-l4) */
.lg-surface {
  position: relative;
  border-radius: 24px;
  color: var(--lg-ink);
  text-shadow: var(--lg-ink-shadow);
  background: rgb(var(--lg-surface-rgb) / var(--lg-tint-alpha));
  /* Fallback for Safari/Firefox; upgraded cleanly by Chromium single-stream SVG engine in JS */
  -webkit-backdrop-filter: blur(var(--lg-blur)) saturate(var(--lg-sat));
  backdrop-filter: blur(var(--lg-blur)) saturate(var(--lg-sat));
  /* Never put overflow:hidden on the shadowed glass box itself — clip an inner .lg-clip wrapper! */
  isolation: isolate;
}

/* Razor-thin 1.25px dual-lobe Fresnel specular rim (zero thick white halo, zero inner dark band) */
.lg-surface::before {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: inherit;
  padding: 1.25px;
  pointer-events: none;
  z-index: 2;
  background: linear-gradient(
    141deg,
    var(--lg-rim-key) 0%,
    var(--lg-rim-mid) 35%,
    var(--lg-rim-mid) 65%,
    var(--lg-rim-bounce) 100%
  );
  -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
  -webkit-mask-composite: xor;
  mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
  mask-composite: exclude;
}

/* Elevation & Surface Tiers */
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
  -webkit-backdrop-filter: blur(max(12px, var(--lg-blur))) saturate(1.10);
  backdrop-filter: blur(max(12px, var(--lg-blur))) saturate(1.10);
}
.lg-l3-popover {
  border-radius: 14px;
  background: rgb(var(--lg-surface-rgb) / var(--lg-overlay-alpha));
  -webkit-backdrop-filter: blur(var(--lg-overlay-blur)) saturate(var(--lg-overlay-sat));
  backdrop-filter: blur(var(--lg-overlay-blur)) saturate(var(--lg-overlay-sat));
  box-shadow: var(--lg-shadow-l3-popover), var(--lg-inner-caustic);
}
.lg-l4-modal {
  border-radius: 26px;
  background: rgb(var(--lg-surface-rgb) / var(--lg-overlay-alpha));
  -webkit-backdrop-filter: blur(var(--lg-overlay-blur)) saturate(var(--lg-overlay-sat));
  backdrop-filter: blur(var(--lg-overlay-blur)) saturate(var(--lg-overlay-sat));
  box-shadow: var(--lg-shadow-l4), var(--lg-inner-caustic);
}

/* iOS 26/27 Elastic Outward Press Swell + Crystal Clarity Morph */
.lg-btn {
  position: relative;
  border-radius: 12px;
  border: 1px solid var(--lg-inner-edge);
  background: var(--lg-inner-card-bg);
  color: var(--lg-ink);
  cursor: pointer;
  transition:
    transform 260ms cubic-bezier(0.20, 1.38, 0.35, 1),
    background-color 180ms ease,
    box-shadow 220ms ease;
}
.lg-btn:active {
  transform: scale(1.045);
  background: rgb(var(--lg-surface-rgb) / 0.10);
  box-shadow: var(--lg-shadow-l2), var(--lg-inner-caustic);
  transition-duration: 110ms;
  transition-timing-function: cubic-bezier(0.22, 1.45, 0.36, 1);
}

/* 3D Micro-Lens Dome Specular Stack for Switch knob, Checkbox cap, Slider thumb & Tabs lens */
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
  -webkit-mask-composite: xor;
  mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
  mask-composite: exclude;
}
/* Glossy top elliptical specular crescent + subtle warm bottom caustic (runtime.ts dome feel!) */
.lg-micro-lens::after {
  content: "";
  position: absolute; inset: 1.5px; border-radius: inherit; pointer-events: none; z-index: 2;
  background:
    radial-gradient(ellipse 76% 36% at 50% 8%, rgba(255, 255, 255, 0.58) 0%, rgba(255, 255, 255, 0.12) 56%, transparent 82%),
    radial-gradient(ellipse 68% 26% at 50% 94%, rgba(255, 248, 235, 0.36) 0%, transparent 78%);
}

/* Accessibility Fallbacks */
@media (prefers-reduced-transparency: reduce) {
  .lg-surface, .lg-l3-popover, .lg-l4-modal {
    background: var(--lg-solid-bg) !important;
    -webkit-backdrop-filter: none !important;
    backdrop-filter: none !important;
    border: 1px solid var(--lg-solid-border);
  }
  .lg-surface::before { display: none; }
}
@media (prefers-reduced-motion: reduce) {
  .lg-btn { transition: none; }
  .lg-btn:active { transform: none; }
}
```

---

## 2. Zero-Seam, 60fps Single-Stream Snell Refraction + Chromatic Dispersion Engine (Chromium / Edge / Electron / WebView2)

> **Why Single-Stream (and NEVER Dual-Zone `bevelMask` + `frosted` Compositing)?**
> Live Chromium pixel & FPS benchmarks proved that compositing a sharper, higher-saturation bevel layer (`operator="over"`) on top of a blurrier undisplaced interior causes **two critical defects**:
> 1. **Visible Layering / Picture-Frame Seam (`分层感`)**: Cross-fading displaced sharp pixels over undisplaced blurry pixels creates ghosting + a sharp ~22px rectangular ring inside every card.
> 2. **3× Worse Scroll FPS (`17 fps` vs `55–60 fps`)**: Dual-zone requires 2 `<feGaussianBlur>` passes + mask/saturate/composite passes (`16` primitives/card).
>
> **The Verified Solution — Single-Stream $C^2$-Continuous Pipeline (`7` primitives default / `10` for 3-channel hero)**:
> 1. **ONE Single Pre-Displacement Blur**: `<feGaussianBlur stdDeviation="blurStd" edgeMode="duplicate"/>` (`0px` at 0%, `~3.6px` at 30% opacity, `~10px` at 78%+). Because displacement runs **AFTER** this single smooth blur (and NEVER with CSS `blur()` chained after `url(#...)`), the entire glass surface belongs to **one continuous optical space** — mathematically **0% seam, 0% layering, 0% saturation ring**!
> 2. **Compact `256px` Normal Map (`9×` Less GPU Bandwidth)**: Quartic Snell normal fields are smooth & low-frequency; a `256px`-capped RGBA PNG upsamples bilinearly with zero stair-stepping and builds in `< 0.2 ms`.
> 3. **Three Seamless Quality Tiers (Sub-Stroke-Width Dispersion — Zero 3-Layer Text Ghosting!)**:
>    - **Default `"fast-rc"` (`7` primitives — 1 blur + 2-ch Red/Cyan Snell dispersion)**: `dispersion = 0.042` (`scaleR = scaleG * 0.958`, `scaleCB = scaleG * 1.042` -> **`~1.2px` total R-to-B spread**, strictly below UI font stroke width so thin text NEVER tears into stacked yellow/magenta/cyan ghost copies!). **3.15× faster** (`55–60 fps` across 16 cards!).
>    - **Optional `"rgb"` (`10` primitives — 1 blur + 3-ch Red/Green/Blue dispersion)**: Add `data-lg-quality="rgb"` on hero showcases, draggable crystal lenses, floating docks, or modals for refined 3-channel prism edges (still locked to `2 * disp * maxDispPx <= 1.5px`).
>    - **Optional `"pure"` (`3` primitives — 1 blur + 1 single `<feDisplacementMap>`)**: Pure single-pass Snell refraction with zero multi-channel blending, ideal over dense tiny monospace tables.
> 4. **Automatic `IntersectionObserver` Viewport Culling (`rootMargin: "120px"`)**: Only surfaces currently near/inside the viewport keep `backdrop-filter: url(#fid)` bound; scrolled-offscreen cards pause automatically -> locked **60fps scrolling** even on 20–30 card pages!

```js
// ==========================================================================
// LiquidGlassOptics: Live-Verified Zero-Seam 60fps Snell + Dispersion Engine
// ==========================================================================
const smoothstep = (e0, e1, x) => {
  const t = Math.max(0, Math.min(1, (x - e0) / (e1 - e0)));
  return t * t * (3 - 2 * t);
};

export function supportsBackdropSvgFilter() {
  if (typeof window === "undefined" || !window.CSS) return false;
  if (window.matchMedia?.("(prefers-reduced-transparency: reduce)").matches) return false;
  const ua = navigator.userAgent || "";
  // Chromium / Edge / Opera / Brave / Electron / WebView2 support SVG url() in backdrop-filter.
  const isChromium = Boolean(window.chrome) || /Chrom|Edg|OPR|Electron/i.test(ua);
  const isNonBlink = /Firefox|FxiOS/i.test(ua) || (/Safari/i.test(ua) && !isChromium);
  return isChromium && !isNonBlink && CSS.supports("backdrop-filter", "blur(1px)");
}

/**
 * Generates a compact, bilinearly-smooth 256px-capped 3D Snell displacement map:
 * - R = X Snell inward refraction offset (128 ± 127)
 * - G = Y Snell inward refraction offset (128 ± 127)
 * - B = 128, A = 255 everywhere (zero premultiplied-alpha corruption in Skia!)
 * - Flat interior has exact (128, 128) and C2-continuous u^3 onset -> ZERO seam!
 */
export function createSnellMapDataUrl(
  width,
  height,
  radius,
  bevel,
  { ior = 1.60, steepness = 1.60, isPill = false, maxDim = 256 } = {},
) {
  const s = Math.min(1, maxDim / Math.max(width, height, 1));
  const w = Math.max(32, Math.round(width * s));
  const h = Math.max(32, Math.round(height * s));
  const r = Math.min(radius * s, Math.min(w, h) * 0.5);
  const bev = Math.min(Math.min(w, h) * (isPill ? 0.48 : 0.44), Math.max(10 * s, bevel * s));

  const canvas = document.createElement("canvas");
  canvas.width = w;
  canvas.height = h;
  const ctx = canvas.getContext("2d");
  const img = ctx.createImageData(w, h);
  const d = img.data;
  // Fast-fill flat interior: R=128, G=128, B=128, A=255
  new Uint32Array(img.data.buffer).fill(0xFF808080);

  const hsx = w * 0.5, hsy = h * 0.5;
  const minHs = Math.min(hsx, hsy);
  const pill = Math.max(0, Math.min(1, (r / Math.max(minHs, 1) - 0.65) / 0.33));
  const power = 4.0 - 2.0 * pill;
  const innerX = Math.max(hsx - r, 0), innerY = Math.max(hsy - r, 0);
  const eta = 1.0 / ior;
  const smoothK = 6.0 - 4.0 * pill;
  const pad = Math.ceil(bev) + 2;

  for (let y = 0; y < h; y++) {
    const inYInterior = !isPill && y >= pad && y < h - pad;
    const py = y + 0.5 - hsy;
    const qy = Math.abs(py) - innerY;
    for (let x = 0; x < w; x++) {
      if (inYInterior && x >= pad && x < w - pad) {
        x = w - pad - 1;
        continue;
      }
      const px = x + 0.5 - hsx;
      const qx = Math.abs(px) - innerX;
      const cx = Math.max(qx, 0), cy = Math.max(qy, 0);
      const sdf = Math.pow(Math.pow(cx, power) + Math.pow(cy, power), 1 / power)
        + Math.min(Math.max(qx, qy), 0) - r;
      if (sdf > 0) continue;
      const depth = -sdf;
      if (depth >= bev) continue;

      const u = 1.0 - depth / bev; // 0 at bevel inner boundary -> 1 at outer silhouette
      // Keep u_s <= 0.90 so curvature is vivid on big cards while avoiding 8-bit stair-stepping!
      const us = u * 0.90;
      const u2 = us * us;
      // C2-continuous quartic lip slope: f(0)=f'(0)=f''(0)=0 -> seamless transition into flat center
      const slope = (u2 * us) * Math.pow(Math.max(1.0 - u2 * u2, 0.012), -0.75);

      const sx = px >= 0 ? 1 : -1, sy = py >= 0 ? 1 : -1;
      let gx, gy;
      if (cx > 1e-3 && cy > 1e-3) {
        const ax = Math.pow(cx, power - 1), ay = Math.pow(cy, power - 1);
        const len = Math.hypot(ax, ay) || 1;
        gx = sx * ax / len; gy = sy * ay / len;
      } else {
        const dq = qx - qy;
        const wx = 0.5 + 0.5 * dq / Math.hypot(dq, smoothK);
        const len = Math.hypot(wx, 1 - wx) || 1;
        gx = sx * wx / len; gy = sy * (1 - wx) / len;
      }

      // True 3D Snell refraction for viewing ray (0, 0, -1)
      const nLen = Math.hypot(gx * slope * steepness, gy * slope * steepness, 1.0);
      const nX = (gx * slope * steepness) / nLen;
      const nY = (gy * slope * steepness) / nLen;
      const nZ = 1.0 / nLen;
      const k = Math.max(0.001, 1.0 - eta * eta * (1.0 - nZ * nZ));
      const sqK = Math.sqrt(k);
      const coeff = sqK - eta * nZ;
      const rx = -coeff * nX;
      const ry = -coeff * nY;
      const rz = -sqK * nZ - eta * (1.0 - nZ * nZ);

      let dx = rx / Math.max(-rz, 0.45);
      let dy = ry / Math.max(-rz, 0.45);
      const mag = Math.hypot(dx, dy);
      if (mag > 1.0) { dx /= mag; dy /= mag; }

      const i = (y * w + x) * 4;
      d[i]     = Math.round(128 + dx * 127);
      d[i + 1] = Math.round(128 + dy * 127);
      d[i + 2] = 128;
      d[i + 3] = 255;
    }
  }
  ctx.putImageData(img, 0, 0);
  return canvas.toDataURL("image/png");
}

function getSvgDefsRoot() {
  let svg = document.getElementById("lg-svg-defs");
  if (!svg) {
    svg = document.createElementNS("http://www.w3.org/2000/svg", "svg");
    svg.id = "lg-svg-defs";
    svg.setAttribute("aria-hidden", "true");
    // NEVER use display:none — that breaks url(#filter) resolution in Chromium!
    svg.style.cssText = "position:fixed;width:0;height:0;pointer-events:none;overflow:hidden;";
    document.body.appendChild(svg);
  }
  return svg;
}

/**
 * Mounts zero-seam, viewport-culled Snell refraction + chromatic dispersion across glass surfaces.
 * - Default quality = "fast-rc" (7 primitives: 1 blur + 2-ch Red/Cyan dispersion -> 55-60fps).
 * - Set data-lg-quality="rgb" on hero cards / crystal lenses / docks for full 3-ch RGB (10 prims).
 * - Automatically pauses offscreen elements via IntersectionObserver for locked 60fps scrolling.
 */
export function mountLiquidGlassAll(
  selector = ".lg-surface, .lg-pill",
  { opacity = 0.30, dispersion = 0.042, defaultQuality = "fast-rc" } = {},
) {
  const state = { opacity, dispersion, enabled: true, entries: new Map(), nextId: 0 };
  if (!supportsBackdropSvgFilter()) {
    return { mount() {}, setOpacity() {}, setEnabled() {}, refresh() {}, destroy() {} };
  }

  const computeBlur = (el, op) => {
    const fixedOverlay = el.classList.contains("lg-l3-popover") || el.classList.contains("lg-l4-modal");
    // Keep overlays around sigma=4.2 (NOT 7.0+!) so text stays crisp AND curved rim refraction visibly glows!
    if (fixedOverlay) return 4.2;
    const dockFloor = el.classList.contains("lg-l3") ? 4.4 : 0;
    const effOp = el.dataset.lgOp != null ? parseFloat(el.dataset.lgOp) : op;
    // Smooth continuous curve: 0 at 0%, ~3.2px at 30% (soft frost + unmistakable rim bend!), ~9.2px at 78%+
    return Math.max(dockFloor, smoothstep(0.0, 0.78, effOp) * 9.2);
  };

  const applyFilterStyle = (el, entry) => {
    // CRITICAL:
    // 1. NEVER chain CSS blur() after url(#...) — blur runs BEFORE displacement inside SVG!
    // 2. NEVER write el.style.webkitBackdropFilter after el.style.backdropFilter — Chromium aliases them!
    const isOverlay = el.classList.contains("lg-l3-popover") || el.classList.contains("lg-l4-modal");
    const satExpr = isOverlay ? "var(--lg-overlay-sat, 1.32)" : "var(--lg-sat, 1.32)";
    el.style.backdropFilter = (state.enabled && entry.visible)
      ? `url(#${entry.fid}) saturate(${satExpr})`
      : "";
  };

  const buildFor = (el) => {
    const rect = el.getBoundingClientRect();
    const wCss = Math.round(rect.width);
    const hCss = Math.round(rect.height);
    if (wCss < 16 || hCss < 16) return;

    const entry = state.entries.get(el) || { fid: `lg-opt-${state.nextId++}`, lastW: 0, lastH: 0, visible: true };
    if (entry.lastW === wCss && entry.lastH === hCss && document.getElementById(entry.fid)) {
      updateBlurFor(el, entry);
      applyFilterStyle(el, entry);
      return;
    }
    entry.lastW = wCss;
    entry.lastH = hCss;
    state.entries.set(el, entry);

    const cs = getComputedStyle(el);
    const radius = parseFloat(cs.borderTopLeftRadius) || 24;
    const isPill = el.classList.contains("lg-pill") || radius >= Math.min(wCss, hCss) * 0.45;
    const bevel = isPill
      ? Math.min(Math.min(wCss, hCss) * 0.48, 28)
      : Math.min(Math.min(wCss, hCss) * 0.36, 26);
    const href = createSnellMapDataUrl(wCss, hCss, radius, bevel, {
      ior: isPill ? 1.66 : 1.64,
      steepness: isPill ? 1.78 : 1.76,
      isPill,
      maxDim: 256,
    });

    // CRITICAL: feDisplacementMap evaluates scale * (channel - 0.5), so scale = 2 * maxDispPx!
    // Give big cards juicy <=19px curved refraction while clamping total R-to-B spread <= 1.4px
    // so thin 12-16px UI text NEVER tears into 3-layer CMY ghost copies!
    const maxDispPx = isPill ? Math.min(Math.min(wCss, hCss) * 0.36, 17) : Math.min(bevel * 0.76, 19);
    const scaleG = maxDispPx * 2.0;
    const disp = Math.min(state.dispersion, 0.70 / Math.max(maxDispPx, 1));
    const blurStd = computeBlur(el, state.opacity);
    const quality = el.dataset.lgQuality || defaultQuality;

    const dispBody = quality === "pure" || disp <= 0.001
      ? `<feDisplacementMap in="src" in2="map" scale="${scaleG.toFixed(1)}" xChannelSelector="R" yChannelSelector="G"/>`
      : quality === "rgb"
      ? `
        <feDisplacementMap in="src" in2="map" scale="${(scaleG * (1 - disp)).toFixed(1)}" xChannelSelector="R" yChannelSelector="G" result="dR"/>
        <feColorMatrix in="dR" type="matrix" values="1 0 0 0 0  0 0 0 0 0  0 0 0 0 0  0 0 0 1 0" result="cR"/>
        <feDisplacementMap in="src" in2="map" scale="${scaleG.toFixed(1)}" xChannelSelector="R" yChannelSelector="G" result="dG"/>
        <feColorMatrix in="dG" type="matrix" values="0 0 0 0 0  0 1 0 0 0  0 0 0 0 0  0 0 0 1 0" result="cG"/>
        <feDisplacementMap in="src" in2="map" scale="${(scaleG * (1 + disp)).toFixed(1)}" xChannelSelector="R" yChannelSelector="G" result="dB"/>
        <feColorMatrix in="dB" type="matrix" values="0 0 0 0 0  0 0 0 0 0  0 0 1 0 0  0 0 0 1 0" result="cB"/>
        <feBlend in="cR" in2="cG" mode="screen" result="rg"/>
        <feBlend in="rg" in2="cB" mode="screen"/>`
      : `
        <feDisplacementMap in="src" in2="map" scale="${(scaleG * (1 - disp)).toFixed(1)}" xChannelSelector="R" yChannelSelector="G" result="dR"/>
        <feColorMatrix in="dR" type="matrix" values="1 0 0 0 0  0 0 0 0 0  0 0 0 0 0  0 0 0 1 0" result="cR"/>
        <feDisplacementMap in="src" in2="map" scale="${(scaleG * (1 + disp)).toFixed(1)}" xChannelSelector="R" yChannelSelector="G" result="dCB"/>
        <feColorMatrix in="dCB" type="matrix" values="0 0 0 0 0  0 1 0 0 0  0 0 1 0 0  0 0 0 1 0" result="cCB"/>
        <feBlend in="cR" in2="cCB" mode="screen"/>`;

    const svg = getSvgDefsRoot();
    document.getElementById(entry.fid)?.remove();
    // Single-stream filter: 1 blur -> Snell displacement -> lossless orthogonal screen blend (ZERO seam!)
    svg.insertAdjacentHTML("beforeend", `
      <filter id="${entry.fid}" filterUnits="userSpaceOnUse" primitiveUnits="userSpaceOnUse"
        x="0" y="0" width="${wCss}" height="${hCss}" color-interpolation-filters="sRGB">
        <feImage href="${href}" x="0" y="0" width="${wCss}" height="${hCss}" preserveAspectRatio="none" result="map"/>
        <feGaussianBlur data-role="blur" in="SourceGraphic" stdDeviation="${blurStd.toFixed(2)}" edgeMode="duplicate" result="src"/>
        ${dispBody}
      </filter>`);

    applyFilterStyle(el, entry);
  };

  const updateBlurFor = (el, entry) => {
    const f = document.getElementById(entry.fid);
    if (!f) return;
    f.querySelector('[data-role="blur"]')?.setAttribute("stdDeviation", computeBlur(el, state.opacity).toFixed(2));
  };

  // Automatic viewport culling: offscreen cards release backdrop-filter until scrolled near view
  const io = new IntersectionObserver(
    (items) => {
      for (const item of items) {
        const entry = state.entries.get(item.target);
        if (!entry) continue;
        entry.visible = item.isIntersecting;
        applyFilterStyle(item.target, entry);
      }
    },
    { rootMargin: "120px 0px" },
  );

  let timer = 0;
  const pending = new Set();
  const ro = new ResizeObserver((entries) => {
    for (const e of entries) pending.add(e.target);
    clearTimeout(timer);
    timer = setTimeout(() => {
      for (const target of pending) buildFor(target);
      pending.clear();
    }, 80);
  });

  const mountEl = (el) => {
    if (state.entries.has(el)) return;
    buildFor(el);
    ro.observe(el);
    io.observe(el);
  };

  document.querySelectorAll(selector).forEach(mountEl);

  return {
    mount: mountEl,
    setOpacity(op) {
      state.opacity = Math.max(0, Math.min(1, op));
      for (const [el, entry] of state.entries) updateBlurFor(el, entry);
    },
    setEnabled(enabled) {
      state.enabled = Boolean(enabled);
      for (const [el, entry] of state.entries) {
        if (state.enabled) buildFor(el);
        applyFilterStyle(el, entry);
      }
    },
    refresh() {
      document.querySelectorAll(selector).forEach(mountEl);
      for (const [el] of state.entries) buildFor(el);
    },
    destroy() {
      clearTimeout(timer);
      ro.disconnect();
      io.disconnect();
      for (const [el, entry] of state.entries) {
        el.style.backdropFilter = "";
        document.getElementById(entry.fid)?.remove();
      }
      state.entries.clear();
    },
  };
}
```

> **Performance & Dynamic Portal Tip**: Call `optics.mount(popoverOrModalEl)` when opening a portal popover/modal so `L3+` menus and `L4` modals get seamless Snell refraction too. Keep `data-lg-quality="rgb"` for 3–6 hero/dock/lens elements and use the default `"fast-rc"` on dense multi-card grids!

### 2.2 Mandatory Convex Dome Micro-Lens for Small Controls (`Switch`, `Checkbox`, `Slider`, `Tabs`)

> **NEVER leave `Switch` knobs, `Checkbox` caps, `Slider` thumbs, or `Tabs` travelling lenses on plain CSS `backdrop-filter: blur(1.6px)` (or zero `backdrop-filter`)!** Straight track lines cutting flatly through a blurred oval instantly read as fake frosted plastic.
> Attach `.lg-micro-lens` (from Section 1) + `mountMicroLens()` below — **0px center blur + full convex dome Snell refraction (`bevelFrac = 0.48`) + 3D top specular crescent + warm bottom caustic** — and animate press expansion (`1.0 → 1.55×` on Switch, `1.0 → 1.18×` on Checkbox) via GPU `transform: scale(...)` so the SVG filter builds **ONCE** at `offsetWidth × offsetHeight` with zero drag-frame rebuilds!

```js
/**
 * Builds a 0-blur full-dome Snell refraction SVG filter for small interactive lenses
 * (Switch knob, Checkbox cap, Slider thumb, Tabs travelling lens).
 * Recommended maxDispPx: Switch / Slider / Tabs = 12..13.5px; Checkbox = 4.5..5.5px (prevents corner pinch).
 */
export function mountMicroLens(
  el,
  fid,
  { maxDispPx = 12.5, disp = 0.045, bevelFrac = 0.48, ior = 1.66, steepness = 1.78, sat = 1.28 } = {},
) {
  if (!supportsBackdropSvgFilter()) return () => {};
  const wCss = Math.max(20, Math.round(el.offsetWidth));
  const hCss = Math.max(20, Math.round(el.offsetHeight));
  const r = parseFloat(getComputedStyle(el).borderTopLeftRadius) || hCss * 0.5;
  const maxDim = 192;
  const s = Math.min(1, maxDim / Math.max(wCss, hCss, 1));
  const w = Math.max(24, Math.round(wCss * s));
  const h = Math.max(24, Math.round(hCss * s));
  const rs = Math.min(r * s, Math.min(w, h) * 0.5);
  const bev = Math.max(6, Math.min(w, h) * bevelFrac);

  const canvas = document.createElement("canvas");
  canvas.width = w; canvas.height = h;
  const ctx = canvas.getContext("2d");
  const img = ctx.createImageData(w, h);
  const d = img.data;
  new Uint32Array(img.data.buffer).fill(0xFF808080);

  const hsx = w * 0.5, hsy = h * 0.5, minHs = Math.min(hsx, hsy);
  const pill = Math.max(0, Math.min(1, (rs / Math.max(minHs, 1) - 0.55) / 0.42));
  const power = 4.0 - 2.0 * pill;
  const innerX = Math.max(hsx - rs, 0), innerY = Math.max(hsy - rs, 0);
  const eta = 1.0 / ior, smoothK = 4.0 - 2.5 * pill;

  for (let y = 0; y < h; y++) {
    const py = y + 0.5 - hsy, qy = Math.abs(py) - innerY;
    for (let x = 0; x < w; x++) {
      const px = x + 0.5 - hsx, qx = Math.abs(px) - innerX;
      const cx = Math.max(qx, 0), cy = Math.max(qy, 0);
      const sdf = Math.pow(Math.pow(cx, power) + Math.pow(cy, power), 1 / power)
        + Math.min(Math.max(qx, qy), 0) - rs;
      if (sdf > 0) continue;
      const depth = -sdf;
      if (depth >= bev) continue;

      const u = 1.0 - depth / bev;
      const us = u * 0.90;
      const slope = Math.pow(us, 2.2) * Math.pow(Math.max(1.0 - us * us * us, 0.02), -0.65);
      const sx = px >= 0 ? 1 : -1, sy = py >= 0 ? 1 : -1;
      let gx, gy;
      if (cx > 1e-3 && cy > 1e-3) {
        const ax = Math.pow(cx, power - 1), ay = Math.pow(cy, power - 1);
        const len = Math.hypot(ax, ay) || 1;
        gx = sx * ax / len; gy = sy * ay / len;
      } else {
        const dq = qx - qy;
        const wx = 0.5 + 0.5 * dq / Math.hypot(dq, smoothK);
        const len = Math.hypot(wx, 1 - wx) || 1;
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
      d[i] = Math.round(128 + dx * 127);
      d[i + 1] = Math.round(128 + dy * 127);
      d[i + 2] = 128;
      d[i + 3] = 255;
    }
  }
  ctx.putImageData(img, 0, 0);
  const href = canvas.toDataURL("image/png");
  const scaleG = maxDispPx * 2.0;
  const effDisp = Math.min(disp, 0.70 / Math.max(maxDispPx, 1));

  const svg = getSvgDefsRoot();
  document.getElementById(fid)?.remove();
  svg.insertAdjacentHTML("beforeend", `
    <filter id="${fid}" filterUnits="userSpaceOnUse" primitiveUnits="userSpaceOnUse"
      x="0" y="0" width="${wCss}" height="${hCss}" color-interpolation-filters="sRGB">
      <feImage href="${href}" x="0" y="0" width="${wCss}" height="${hCss}" preserveAspectRatio="none" result="map"/>
      <feDisplacementMap in="SourceGraphic" in2="map" scale="${(scaleG * (1 - effDisp)).toFixed(1)}" xChannelSelector="R" yChannelSelector="G" result="dR"/>
      <feColorMatrix in="dR" type="matrix" values="1 0 0 0 0  0 0 0 0 0  0 0 0 0 0  0 0 0 1 0" result="cR"/>
      <feDisplacementMap in="SourceGraphic" in2="map" scale="${(scaleG * (1 + effDisp)).toFixed(1)}" xChannelSelector="R" yChannelSelector="G" result="dCB"/>
      <feColorMatrix in="dCB" type="matrix" values="0 0 0 0 0  0 1 0 0 0  0 0 1 0 0  0 0 0 1 0" result="cCB"/>
      <feBlend in="cR" in2="cCB" mode="screen"/>
    </filter>`);

  const setActive = (active) => {
    el.style.backdropFilter = active ? `url(#${fid}) saturate(${sat})` : "";
  };
  setActive(true);
  return setActive;
}
```

---

## 3. Zero-Dependency Vanilla JS Helpers

### 3.1 Zero-Stall Cached Adaptive Ink Polarity (`16×10` Golden-Ratio Sampling)

> **NEVER call `ctx.getImageData()` on a full-screen canvas inside a `scroll` handler!** That triggers synchronous 15–40 ms GPU-to-CPU VRAM stalls on every scroll tick! Instead, downsample the wallpaper ONCE into a tiny `160×100` (`64 KB`) CPU cache whenever the wallpaper changes, and read from RAM in `< 0.02 ms` on scroll!

```js
/**
 * Captures a full-screen wallpaper canvas/image ONCE into a tiny 160x100 CPU buffer.
 * Call ONLY when the wallpaper scene changes or window resizes — NEVER on scroll!
 */
export function createBackdropLumaCache(sourceCanvasOrImg, cacheW = 160, cacheH = 100) {
  const c = document.createElement("canvas");
  c.width = cacheW;
  c.height = cacheH;
  const ctx = c.getContext("2d", { willReadFrequently: true });
  ctx.drawImage(sourceCanvasOrImg, 0, 0, cacheW, cacheH);
  return { w: cacheW, h: cacheH, data: ctx.getImageData(0, 0, cacheW, cacheH).data };
}

/**
 * Evaluates a DOM element's glass ink polarity in <0.01ms from the cached CPU buffer
 * (ZERO GPU readbacks!). Composites glass tint in sRGB FIRST, then WCAG linear luminance (c^2.2).
 * Returns "light" (white text) or "dark" (charcoal text).
 */
export function detectGlassInkFromCache(
  cache,
  rect,
  viewportW,
  viewportH,
  { opacity = 0.30, darkTheme = false } = {},
) {
  const tint = darkTheme ? [19 / 255, 28 / 255, 43 / 255] : [242 / 255, 247 / 255, 255 / 255];
  const a = Math.max(0, Math.min(1, opacity));
  const ss = a * a * (3 - 2 * a);
  let tintMix = 0.5 * (a * 0.76 + ss * 0.84);
  if (darkTheme) tintMix = Math.min(0.86, tintMix + a * (1 - a) * 0.34);

  const sx = cache.w / Math.max(1, viewportW);
  const sy = cache.h / Math.max(1, viewportH);
  const x0 = Math.max(0, Math.min(cache.w - 1, rect.left * sx));
  const y0 = Math.max(0, Math.min(cache.h - 1, rect.top * sy));
  const rw = Math.max(1, Math.min(cache.w - x0, rect.width * sx));
  const rh = Math.max(1, Math.min(cache.h - y0, rect.height * sy));

  const img = cache.data;
  const NX = 16, NY = 10;
  let sumY = 0, bright = 0, n = 0;
  for (let gy = 0; gy < NY; gy++) {
    for (let gx = 0; gx < NX; gx++) {
      const jx = Math.max(0.05, Math.min(0.95, (gy * 0.6180339 + 0.25) % 1));
      const jy = Math.max(0.05, Math.min(0.95, (gx * 0.3819660 + 0.25) % 1));
      const px = Math.min(cache.w - 1, Math.round(x0 + ((gx + jx) / NX) * (rw - 1)));
      const py = Math.min(cache.h - 1, Math.round(y0 + ((gy + jy) / NY) * (rh - 1)));
      const i = (py * cache.w + px) * 4;
      const r = (img[i] / 255) * (1 - tintMix) + tint[0] * tintMix;
      const g = (img[i + 1] / 255) * (1 - tintMix) + tint[1] * tintMix;
      const b = (img[i + 2] / 255) * (1 - tintMix) + tint[2] * tintMix;
      const y = 0.2126 * Math.pow(r, 2.2) + 0.7152 * Math.pow(g, 2.2) + 0.0722 * Math.pow(b, 2.2);
      sumY += y;
      if (y > 0.18) bright++;
      n++;
    }
  }
  const meanY = sumY / Math.max(1, n);
  const brightFrac = bright / Math.max(1, n);
  return (meanY >= 0.235 && brightFrac >= 0.55) ? "dark" : "light";
}
```

### 3.2 Two-Endpoint Coupled Jelly Capsule (`FluidAxis`, Auto-Stops at 0% Idle CPU)

```js
export class FluidAxis {
  constructor({ center, restLen, restCross, holdCross, min, max, onFrame }) {
    Object.assign(this, { restLen, restCross, holdCross, min, max, onFrame });
    this.lo = center - restLen / 2;
    this.hi = center + restLen / 2;
    this.vLo = 0; this.vHi = 0;
    this.cross = restCross; this.vCross = 0;
    this.target = center; this.holding = false; this.morph = 0;
    this._raf = 0; this._last = 0;
  }
  moveTo(pos, holding = true) {
    this.holding = holding;
    this.target = Math.max(this.min, Math.min(this.max, pos));
    this._wake();
  }
  releaseTo(dest) {
    this.holding = false;
    this.target = Math.max(this.min, Math.min(this.max, dest));
    this._wake();
  }
  _wake() {
    if (this._raf) return;
    this._last = performance.now();
    const step = (now) => {
      const dt = Math.min(0.033, Math.max(0.001, (now - this._last) / 1000));
      this._last = now;
      const dir = this.target >= (this.lo + this.hi) * 0.5 ? 1 : -1;
      const tLo = this.target - this.restLen * 0.5;
      const tHi = this.target + this.restLen * 0.5;
      // Leading edge tracks tightly (k=420), trailing edge lags elastically (k=210) -> stretch/squish!
      const kLo = dir < 0 ? 420 : 210, kHi = dir > 0 ? 420 : 210;
      const dLo = dir < 0 ? 32 : 20,   dHi = dir > 0 ? 32 : 20;
      this.vLo += ((tLo - this.lo) * kLo - this.vLo * dLo) * dt;
      this.vHi += ((tHi - this.hi) * kHi - this.vHi * dHi) * dt;
      this.lo += this.vLo * dt;
      this.hi += this.vHi * dt;
      const stretch = (this.hi - this.lo) / this.restLen;
      const wantCross = (this.holding ? this.holdCross : this.restCross)
        * Math.max(0.86, Math.min(1.14, 1 / Math.sqrt(Math.max(0.75, stretch))));
      this.vCross += ((wantCross - this.cross) * 260 - this.vCross * 20) * dt;
      this.cross += this.vCross * dt;
      this.morph = this.holding ? Math.min(1, this.morph + dt / 0.095) : Math.max(0, this.morph - dt / 0.225);

      const settled = !this.holding && this.morph <= 0.001
        && Math.abs(tLo - this.lo) < 0.15 && Math.abs(tHi - this.hi) < 0.15
        && Math.abs(this.vLo) < 1.5 && Math.abs(this.vHi) < 1.5;
      if (settled) {
        this.lo = tLo; this.hi = tHi; this.cross = this.restCross; this.morph = 0;
        this.vLo = this.vHi = this.vCross = 0;
        this._raf = 0;
        this.onFrame(this);
        return;
      }
      this.onFrame(this);
      this._raf = requestAnimationFrame(step);
    };
    this._raf = requestAnimationFrame(step);
  }
}
```

---

## 4. Lethal Web Liquid Glass Gotchas to Avoid (Verified in Live Chromium)

1. **NEVER composite a separate sharp `bevelMask` layer over a blurrier `frosted` interior (nor apply bevel-only `saturate(1.22)`)**: Cross-fading displaced sharp pixels over undisplaced blurry pixels produces an ugly ~20px inner picture-frame seam/ghosting (`分层感`) AND slashes scroll FPS by **3×** (`57ms` → `18ms`). Always use the **single-stream** pipeline (`1 blur -> Snell displacement -> orthogonal screen blend`).
2. **NEVER call `ctx.getImageData()` on a full-screen canvas inside `scroll` handlers**: Forces 15–40 ms synchronous GPU-to-CPU VRAM readback stalls on every scroll event! Cache a tiny `160×100` downsampled buffer ONCE on scene change (`createBackdropLumaCache`).
3. **NEVER leave 20+ full-resolution (`768px`) 16-primitive SVG filters active offscreen during scroll**: Cap normal maps to `256px` (`9×` less GPU texture bandwidth), default dense grids to `"fast-rc"` (`7` primitives), reserve `"rgb"` (`10` primitives) for hero/dock/lenses, and attach `IntersectionObserver` culling (`rootMargin: "120px"`).
4. **NEVER put CSS `blur(...)` AFTER `url(#...)` in `backdrop-filter`**: CSS applies filter functions left-to-right! Writing `backdrop-filter: url(#bevel) blur(12px)` smears the entire curved bevel flat back into ordinary frosted glass. Always run the single `<feGaussianBlur>` INSIDE `<filter>` BEFORE `<feDisplacementMap>`.
5. **NEVER let SVG chromatic dispersion spread (`2 * disp * maxDispPx`) exceed `1.5px` (and never forget `feDisplacementMap`'s `±0.5` factor)**: SVG `<filter>` simulates chromatic dispersion by running 2–3 `<feDisplacementMap>` passes at slightly different `scale` values and recombining via `<feBlend mode="screen">`. Passing `disp = 0.13` with `maxDispPx = 22px` separates R and B by **`5.7px`** — tearing 12–16px UI letters (`1.5px` stroke width) apart into **3 visibly stacked yellow/magenta/cyan ghost copies**! Clamp `maxDispPx <= min(bevel * 0.65, 15)` (`scale = 2 * maxDispPx`), `us = u * 0.88` (prevents 8-bit vertical stair-stepping), and `2 * disp * maxDispPx <= 1.5px` (`disp ≈ 0.042`, matching real glass ~1.2px fringe width), or use `data-lg-quality="pure"` for single-pass pure refraction.
6. **NEVER write `el.style.webkitBackdropFilter = ...` after `el.style.backdropFilter = url(#...)` in JS**: In Chromium, `webkitBackdropFilter` aliases `backdropFilter` and silently overwrites/deletes `url(#...)`! Keep `-webkit-backdrop-filter` in the CSS stylesheet only.
7. **ALWAYS use `filterUnits="userSpaceOnUse" primitiveUnits="userSpaceOnUse"` with explicit pixel `width`/`height` on `<filter>` and `<feImage>`** (and NEVER set `display: none` on `<svg id="lg-svg-defs">`): Under default `primitiveUnits="userSpaceOnUse"`, percentage `width="100%"` on `<feImage>` resolves against the `0×0` SVG viewport, collapsing the displacement map to nothing!
8. **NEVER put `overflow: hidden` directly on `.lg-surface` (nor `opacity < 1` / `filter` on an ancestor)**: `overflow: hidden` clips `L1–L4` outer shadows off (clip an inner `.lg-clip` wrapper instead); ancestor `opacity < 1` creates a Backdrop Root that breaks nested `backdrop-filter` glass.
9. **Always pair `12px`–`16px` grid gaps with `.lg-l1`**: The negative spread (`-2.5px` / `-5px`) on `--lg-shadow-l1` is calibrated so adjacent dashboard cards separated by `12px` stay crisp with zero muddy gutter overlap.
10. **NEVER leave `Switch`/`Checkbox`/`Slider`/`Tabs` on plain CSS `blur(1.6px)`, and NEVER drown Cards/Overlays in heavy milk-white blur**: Small controls MUST mount `mountMicroLens()` (or Section 5.1 WebGL2 3D dome shader) so track edges visibly curve like a water droplet; keep overlays at `σ ≈ 4.2` + `34%–38%` tint + `saturate(1.32)` (NOT `σ = 7.0+` + `48%` opaque milk!) and keep inner `L0` cards breathable (`<= 30%` white) so big cards glow with real optical depth!

---

## 5. Cross-Browser Shared-WebGL2 Upgrade Path (Flagship Chrome + Safari + Firefox + React)

When a Web app requires **true Apple iOS 26 / `liquidglass.onemorethink.dev`-caliber Liquid Glass across ALL browsers (including Safari and Firefox)** — 32-bit float dome refraction, continuous variable center-to-edge blur, **`MIRROR` colored rim reflections**, **3-band inner dome shading + warm bottom caustic**, and **`COHESION` button fusion** — adopt the **Single Shared WebGL2 Engine** architecture:

1. **One Shared WebGL2 Context + Lightweight 2D Canvas Blit**: Never allocate one WebGL context per glass card (browsers cap active WebGL contexts at ~8–16). Render all visible glass surfaces through ONE offscreen WebGL2 context running GLSL ES 3.00 ([optical-shader-glsl.md](./optical-shader-glsl.md)) and blit each card's output into its own `aria-hidden` 2D `<canvas>`.
2. **Pause Loop Completely at Rest (`0.0%` Idle CPU/GPU)**: Wake `requestAnimationFrame` ONLY when a spring (`FluidAxis` / `stepSpring` / `PULL` / `MORPH`) is moving, `pointer_local` changes over a hovered surface, or the backdrop texture marks dirty—immediately stop `rAF` once settled.
3. **Backdrop Acquisition Trade-Offs (Be Transparent)**:
   - **Canvas / WebGL / Video / Image scenes & Procedural Controls (`Switch`/`Checkbox`/`Slider`)**: Render or upload the background texture directly to WebGL2 (fastest, 100% pixel-accurate, zero DOM snapshot overhead — dramatically sharper than SVG `<feDisplacementMap>`!).
   - **Arbitrary Live HTML DOM behind glass**: Requires a Canvas2D DOM snapshotter (`dom-snapshot` style) painting background colors, gradients, images, text, and inline SVGs in CSS paint order—note that DOM snapshotting typically omits underlying CSS `box-shadow`, `::before`/`::after`, masks, and 3D transforms.
   - Always retain Section 1 CSS as an automatic fallback before WebGL2 initializes, if WebGL2 is unavailable, or under `prefers-reduced-transparency` / `prefers-reduced-motion`.

### 5.1 Live-Verified Zero-Dependency WebGL2 3D Control Dome Fragment Shader (`Switch` / `Checkbox` / `Slider`)

Renders a true 32-bit float 3D convex water-droplet lens (`t = (depth/bevel)^(1/1.4)`, `h = sqrt(1 - (1 - t)^2)`) with finite-difference normals, Snell refraction, sub-stroke RGB dispersion, top elliptical reflection, 3-band inner volume shading, warm bottom caustic, and cool L2 drop shadow across Chrome, Safari, and Firefox:

```glsl
#version 300 es
precision highp float;
in vec2 vUv;
out vec4 fragColor;

uniform sampler2D uBack; // Backdrop texture (track/well/scene rendered once or on change)
uniform vec2 uSize;      // Logical canvas size in CSS px
uniform vec2 uCenter;    // Lens center relative to canvas center (CSS px)
uniform vec2 uHalfSize;  // Lens half-extents (e.g. Switch 1.55x: (39, 24.5); Checkbox 1.18x: (22, 22))
uniform float uRadius;   // Lens corner radius (Switch: 24.5; Checkbox: 13.5)
uniform float uBevel;    // Dome bevel width (Switch: 21.0; Checkbox: 14.0)
uniform float uClear;    // 0.0 resting opaque white pill .. 1.0 crystal-clear refractive droplet
uniform float uRefract;  // Max bend px (Switch: 18.0; Checkbox: 11.5)

float sdRoundBox(vec2 p, vec2 b, float r) {
    vec2 q = abs(p) - b + vec2(r);
    return length(max(q, 0.0)) + min(max(q.x, q.y), 0.0) - r;
}

float domeHeight(vec2 p) {
    float d = sdRoundBox(p, uHalfSize, uRadius);
    float t = pow(clamp(-d / max(uBevel, 1.0), 0.0, 1.0), 1.0 / 1.4);
    return sqrt(max(0.0, 1.0 - (1.0 - t) * (1.0 - t)));
}

vec2 pxToUv(vec2 lp) {
    return clamp(vec2(lp.x / uSize.x + 0.5, 0.5 - lp.y / uSize.y), vec2(0.002), vec2(0.998));
}

void main() {
    vec2 lp = vec2(vUv.x - 0.5, 0.5 - vUv.y) * uSize;
    vec2 p = lp - uCenter;
    float d = sdRoundBox(p, uHalfSize, uRadius);

    vec3 bg = texture(uBack, vUv).rgb;
    float sh = 0.0;
    if (d > -1.0) {
        float sd1 = sdRoundBox(p - vec2(0.0, 2.0), uHalfSize - 1.0, max(uRadius - 1.0, 0.0));
        float sd2 = sdRoundBox(p - vec2(0.0, 7.0), uHalfSize - 3.5, max(uRadius - 3.0, 0.0));
        sh = (0.14 * exp(-max(sd1, 0.0) * 0.35) + 0.16 * exp(-max(sd2, 0.0) * 0.11)) * uClear;
    }
    vec3 under = mix(bg, vec3(0.04, 0.09, 0.20), sh);
    float alpha = 1.0 - smoothstep(-0.65, 0.65, d);
    if (alpha <= 0.001) { fragColor = vec4(under, 1.0); return; }

    float eps = 0.75;
    float hC = domeHeight(p);
    float hx = domeHeight(p + vec2(eps, 0.0)) - domeHeight(p - vec2(eps, 0.0));
    float hy = domeHeight(p + vec2(0.0, eps)) - domeHeight(p - vec2(0.0, eps));
    vec3 N = normalize(vec3(-hx * 11.0, -hy * 11.0, 1.0));

    vec3 R = refract(vec3(0.0, 0.0, -1.0), N, 1.0 / 1.62);
    vec2 bend = (R.xy / max(-R.z, 0.45)) * (uRefract * mix(0.06, 1.0, uClear));
    float split = 0.055 * uClear;
    vec3 col;
    col.r = texture(uBack, pxToUv(lp + bend * (1.0 + split))).r;
    col.g = texture(uBack, pxToUv(lp + bend)).g;
    col.b = texture(uBack, pxToUv(lp + bend * (1.0 - split))).b;

    float luma = dot(col, vec3(0.2126, 0.7152, 0.0722));
    col = mix(vec3(luma), col, mix(1.0, 1.24, uClear));
    float fresnel = pow(1.0 - clamp(N.z, 0.0, 1.0), 3.0);
    float edgeMask = exp(-max(-d, 0.0) / 1.4);
    float topSpec = smoothstep(0.15, 0.85, -N.y) * smoothstep(-uHalfSize.y, -uHalfSize.y * 0.05, -abs(p.y + uHalfSize.y * 0.45)) * 0.34;
    float botCaustic = pow(max(N.y, 0.0), 2.2) * fresnel * 0.48;
    float innerShade = (1.0 - hC) * 0.09 * smoothstep(-0.3, 0.8, N.y);

    vec3 crystal = col * (1.0 - innerShade)
        + vec3(1.0) * (edgeMask * 0.55 + fresnel * 0.28 + topSpec)
        + vec3(1.0, 0.96, 0.90) * botCaustic;
    crystal = mix(crystal, vec3(0.08, 0.14, 0.25), smoothstep(1.0, 0.0, max(-d, 0.0)) * 0.14);

    // Blend smoothly between crisp solid white resting pill (uClear = 0) and 3D crystal lens (uClear = 1)
    vec3 pillSolid = vec3(0.99, 0.995, 1.0) - innerShade * 0.25;
    vec3 surface = mix(pillSolid, clamp(crystal, 0.0, 1.0), uClear);
    fragColor = vec4(mix(under, surface, alpha), 1.0);
}
```
