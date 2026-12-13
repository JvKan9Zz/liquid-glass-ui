# Liquid Glass Component Choreography, Springs & State Machines

Source-verified interaction physics, exact damped spring curves, and component state machines for **Checkbox, Switch, Slider, Tabs, Button (`PULL`/`COHESION`/`GLOW`), Action Button (`BUD`), Menu, Dropdown Menu (`GOOEY`), Popover (`MORPH`), Dialog, Toast, Accordion, Slide to Confirm, Date Reel, and Sweep** (distilled from PortCanvas & `bilalgursen/liquid-glass` v3.2).

> **Engineering Tempo Rule (Productivity Apps vs. Showcases)**:
> - **Desktop Workbenches / Productivity Apps / Dashboards**: Default to **`QUICK` tempo** (`200–400 ms` snappy settles, no page-wide `Sweep`/`Gather` distortion waves), keep **Frame 1 `opacity = 1.0`** on GPU glass modals/menus (Pitfall #4), and halt all timers/rAF loops completely at rest .
> - **Consumer Showcases / Hero Landing Pages**: Full theatrical timings (`MENU` `0.94 s`, `GOOEY` detach, `BUD` budding, optional `Sweep` theme wave) shine best here.
> - **Accessibility**: Under `prefers-reduced-motion: reduce`, snap every spring immediately to `target` with `v = 0` and disable distortion waves/wobble.

---

See [component coverage](component-recipes.md) before choosing a helper. These timings describe design targets and optional effects. The local module supplies a subset. For Slide to Confirm the local implementation starts at the thumb and commits on release, awaits onConfirm and resets on rejection. Use the host to present errors. The Web slider uses an SVG micro-lens where supported. For reduced transparency use a readable native control.

## 1. Exact Analytical Spring Solver, Rubber-Band & Preset Table

Never use naive Euler integration (`v += ...; x += v * dt`) for stiff springs (`ω = 30–40`) — it explodes on dropped frames! Use exact closed-form damped harmonic integration (works identically in JS/TS, Rust, C++, Python, Java, Dart):

```js
/**
 * Exact analytical damped spring integrator (critically damped when zeta >= 0.9995,
 * underdamped harmonic otherwise). Returns false when completely settled -> stop rAF/timer!
 */
export function stepSpring(state, target, omega, zeta, dt) {
  dt = Math.max(0.001, Math.min(0.05, dt));
  const x0 = state.x - target;
  const v0 = state.v;
  if (zeta >= 0.9995) {
    // Critically damped: (x0 + (v0 + w*x0)*t) * exp(-w*t)
    const e = Math.exp(-omega * dt);
    const c2 = v0 + omega * x0;
    state.x = target + (x0 + c2 * dt) * e;
    state.v = (c2 - omega * (x0 + c2 * dt)) * e;
  } else {
    // Underdamped harmonic: exp(-z*w*t) * (A*cos(wd*t) + B*sin(wd*t))
    const wd = omega * Math.sqrt(Math.max(1e-6, 1 - zeta * zeta));
    const e = Math.exp(-zeta * omega * dt);
    const b = (v0 + zeta * omega * x0) / wd;
    const cos = Math.cos(wd * dt);
    const sin = Math.sin(wd * dt);
    state.x = target + e * (x0 * cos + b * sin);
    state.v = e * ((b * wd - zeta * omega * x0) * cos - (x0 * wd + zeta * omega * b) * sin);
  }
  const scale = Math.max(1, Math.abs(target));
  if (Math.abs(state.x - target) < 5e-4 * scale && Math.abs(state.v) < 5e-3 * scale) {
    state.x = target;
    state.v = 0;
    return false;
  }
  return true;
}

/** Smooth iOS-style rubber-band resistance beyond bounds (0 < resistance < 1). */
export function rubberBand(offset, limit, resistance = 0.55) {
  if (limit <= 0) return 0;
  const sign = offset < 0 ? -1 : 1;
  const abs = Math.abs(offset);
  return sign * (1 - 1 / ((abs * resistance) / limit + 1)) * limit;
}

/** Verified component spring presets (omega rad/s, zeta damping ratio). */
export const SPRINGS = {
  press:      { omega: 16.0,  zeta: 0.60  }, // Crisp outward swell + gentle bounce
  fill:       { omega: 18.0,  zeta: 1.00  }, // Critically damped checkbox fill/stroke
  hoverX:     { omega: 17.0,  zeta: 0.42  }, // Mismatched X/Y freqs -> organic liquid wobble
  hoverY:     { omega: 12.0,  zeta: 0.34  },
  slide:      { omega: 14.0,  zeta: 0.75  }, // Tab lens & switch/slider snap-back
  drag:       { omega: 40.0,  zeta: 0.999 }, // Near-1:1 pointer tracking without overshoot
  dropletOut: { omega: 5.0,   zeta: 0.72  }, // Slow organic droplet separation
  dropletIn:  { omega: 13.0,  zeta: 0.70  }, // Snappy merge back into parent body
  budBody:    { omega: 9.0,   zeta: 0.60  }, // Parent recoil during droplet budding
  budOut:     { omega: 10.8,  zeta: 0.75  }, // Staggered child droplet emergence
  budIn:      { omega: 31.46, zeta: 1.00  }, // Crisp child retraction
  dialogOpen: { omega: 16.0,  zeta: 0.60  }, // Peaks ~1.094x on 0.92 -> 1.0 scale
};

export const QUICK_TEMPO = {
  stretchOpenMul: 2.12, stretchCloseMul: 1.12,
  morphOpenMul: 3.40,   morphCloseMul: 2.08,   // ~250ms open / ~200ms close
  menuOpenSec: 0.40,    menuCloseSec: 0.27,    // vs default 0.94s / 0.56s
  swapSec: 0.25,        letterSec: 0.25,
};
```

---

## 2. Core Controls: Checkbox, Switch, Slider, Tabs & Button

### 2.1 Checkbox (Clear Overhanging Glass Cap + Spring-Drawn Checkmark)
- **Geometry**: Design box `100×100` (`sm: 18px`, `md: 22px`, `lg: 28px`), corner radius `30%` (rounded) or `50%` (circle). A **clear refractive glass cap overhangs the box by `1.2×` (`CAP = 1.2`)** and stays clear at rest (`frostAtRest = 0`, `restRefraction = 0.55×`).
- **Springs**:
  - `fill`: `stepSpring(fill, checked ? 1 : 0, 18, 1.0, dt)` (critically damped, zero flicker).
  - `press`: `stepSpring(press, held ? 1 : 0, 16, 0.6, dt)`.
- **Choreography**:
  1. Recessed well (`well`) sits underneath; accent fill (`#3291FF`) fades in with `alpha = clamp(fill.x, 0, 1)`.
  2. When `fill.x > 0.02`, draw the checkmark polyline `[-0.27, 0.02] → [-0.08, 0.20] → [0.29, -0.20]` (`lineWidth = 0.13 * box`, round cap/join) with `dashArray = [L, L]`, `dashOffset = L * (1 - fill.x)` — so checking draws the tick smoothly in sync with the fill, and unchecking erases it backward!
  3. On press/hold, the overhanging glass cap swells to **`1.18×`** (`120 → 141.6` units), boosting refraction & rim specular while keeping the checkmark crisp underneath.
  4. **Mandatory Web Optical Lens**: NEVER render the Checkbox cap as a flat CSS radial-gradient div with zero `backdrop-filter`! On Web, call the 1-line drop-in **`mountWebGL2Control(host, "checkbox", ...)`** ([web-html-css.md §2](./web-html-css.md)) by default (or `.lg-micro-lens` + `mountMicroLens(capEl, fid, { maxDispPx: 5.0 })` in §3 when WebGL2 is unavailable).

### 2.2 Switch (Opaque White Pill → `1.55×` Clear Refractive Lens While Held OR Travelling!)
- **Geometry**: Track `137×60`, resting knob `81×51`, inset `4.5`, travel `47` design units (`heights: sm 22px / md 28px / lg 36px`).
- **Drag & Flick State Machine**:
  - `pointerdown`: capture pointer, set `pressed = true`, record pointer trail (`FLICK.window = 80 ms`).
  - `pointermove`: ignore jitter `< 3 px`; once `|dx| >= 3 px`, mark `moved = true` and track `dragPos = clamp(startPos + dx / travelPx, 0, 1)`.
  - `pointerup`: if `!moved` → toggle `!on`; else if `span <= 160 ms && |speed| >= 0.11 px/ms` → snap in flick direction (`speed > 0`); else snap via `dragPos > 0.5`. (`pointercancel` restores prior state.)
- **The Signature Liquid Glass Secret (`frostAtRest = 1`)**:
  - Position spring `pos`: while dragging `ω = 40, ζ = 1.0`; on release/toggle `ω = 15, ζ = 0.7` (`1 - knobBounce` where `knobBounce = 0.3`).
  - **Lens state `press`**: compute **`travelling = !dragging && |pos.x - target| > 0.08`**, and drive `stepSpring(press, (pressed || travelling) ? 1 : 0, 16, 0.6, dt)`!
  - Interpolate `frost = 1 - clamp(press.x, 0, 1)` and `clear = 1 - frost`:
    - **At rest (`press = 0`)**: Crisp solid white pill (`#FFFFFF` / `#E9EBEF`), `shadow = 0`, refraction attenuated (`0.06×`).
    - **While pressed, dragged, OR gliding across the track (`press → 1`)**: Knob expands to **`1.55×`** (`125.55 × 79.05` units) and turns **crystal clear (`frost → 0`)**, revealing full Snell refraction (`26`), chromatic dispersion, Fresnel rim, top elliptical reflection crescent, caustic glint, and L2 drop shadow refracting the colored track top/bottom borders underneath!
  - **Mandatory Web Optical Lens**: NEVER use plain CSS `backdrop-filter: blur(1.6px)` for the active Switch knob (that leaves track borders completely straight like frosted plastic)! On Web, call the 1-line drop-in **`mountWebGL2Control(host, "switch", ...)`** ([web-html-css.md §2](./web-html-css.md)) by default (or `.lg-micro-lens` + `mountMicroLens(knobEl, fid, { maxDispPx: 13.0 })` in §3 when WebGL2 is unavailable) so the track borders visibly bend inside the droplet!
  - Track accent color (`#C6C5C9 → #3291FF`) blends continuously by `clamp(pos.x, 0, 1)`.

### 2.3 Slider & Tabs (`GlassLens` Resting-Flat → Travelling-Crystal Pattern)
- **Slider**: Same `frostAtRest = 1` + mandatory optical lens (`WebGL2 3D Dome` or `mountMicroLens`) state machine as Switch (`32×19px` resting white pill → `45×29px` clear crystal lens while held/dragged with `refraction = 37`, `dispersion <= 1.5px` Web, L2 shadow). Keep the active fill bar strictly concentric with the track height & terminate its right edge cleanly at `thumbCenterX` (never protruding behind the thumb's right semicircle!).
- **Tabs (`mountGlassTabs` — Mandatory WebGL2 Crystal Droplet Lens!)**:
  - Use the drop-in shared-WebGL2 **`mountGlassTabs()`** ([web-html-css.md §2](./web-html-css.md)) instead of brittle CSS/SVG hacks: at rest it renders a **translucent ice-glass capsule at `z-index: 0` behind crisp HTML `<button>` text (`z-index: 1`)** with `lensCanvas` hidden (`opacity: 0`, animation stopped at rest — NEVER an opaque `>= 70%` white plastic block or a semi-opaque canvas washing out active text!).
  - **Full Gesture Support (Click + Hold + Pointer Drag Across Tabs!)**: Always attach `pointerdown` (`setPointerCapture`) + `pointermove` across the full track + `pointerup` commit. While held, dragged, or travelling (`|pos - target| > 6%`), `mountGlassTabs()` samples the **real parent `.lg-gl-card > canvas.lg-gl-layer` pixels** + track contour + labels into `backC` and swells (`TRAVEL_W = +12%`, `TRAVEL_H = +35%`, `slide = 14/0.75`, `drag = 40/0.999`) into a **32-bit float WebGL2 magnifying crystal droplet** (`refraction = 37`, `magnification = 0.12`, **7-tap RGB chromatic dispersion**, `0.5°` quantized pointer-tracking light, and `MIRROR` rim reflections — with zero dual-offset text ghosting!).

### 2.4 Button (`PULL` Elastic Drag, `COHESION` Fusion, `LIGHT`/`GLOW` & `GlassSwap`)
- **Hover & Press**: `HOVER_SCALE = 1.04` driven by out-of-phase `hoverX (17/0.42)` & `hoverY (12/0.34)` (subtle organic droplet wobble), `PRESS_SCALE = 1.08` (`16/0.6`).
- **Damped Pointer Pull (`PULL`)**:
  - Small controls (`maxSide <= 72px`): pull follows from press point up to `limit = 4 + 0.15 * maxSide` px; larger buttons pull past edge up to `min(10, 3 + 0.04 * maxSide)` px through `rubberBand(delta, limit, 0.55)`.
  - Axial stretch `s = 1 + min(maxStretch, 0.5 * |pull|/size + 7e-5 * speed)` (`maxStretch = 0.20` small / `0.12` large); cross-axis thins by **`1 / sqrt(s)`** (volume preservation!). Release springs home over `0.5 s` (`releaseBounce = 0.42`).
- **Adjacent SDF Cohesion (`COHESION`)**:
  - Two adjacent glass buttons closer than `k = clamp(1.2 * min(h1, h2), 2, 6)` px fuse via polynomial smooth-min (`melt(d1, d2, k)`), sharing bevel, refraction, tint, and shadow across the meniscus bridge; press `LIGHT` bleeds across the seam (`0.07`, fading to $1/3$ at `1 * halfHeight`).
- **Label Swap (`GlassSwap`)**: When button text changes (e.g., `"Deploy"` → `"Deployed ✓"`), animate characters in with `0.01 s` stagger from `opacity: 0; filter: blur(10px)` (`0.25 s` in `QUICK`, `0.40 s` default).

### 2.5 Action Button (`BUD` Multi-Droplet Budding & Merge-to-Success)
- **Async Action State Machine**: `idle` (parent pill + separated circular icon droplet) → `pending` (droplet merges into parent on `dropletIn 13/0.7`, label swaps) → `success` (merged pulse held for `max(entrance, 0.54s checkmark) + 0.60s` then settles; error separates back on `dropletOut 5/0.72`).
- **Multi-Droplet Budding (`BUD`, e.g., Speed Dial / FAB cluster)**:
  1. Parent body recoils briefly (`budBody 9/0.6`) for `wait = 0.117 s` before droplet 1 exits (`budOut 10.8/0.75`).
  2. Droplets $2 \dots n$ follow `lead = 0.05 s` later at `stagger = 0.02 s` intervals, spawning halfway (`from = 0.5`) at `seed = 0.35` scale, reaching `1.0` by `grown = 0.55` (`+0.05` per child) with `overshoot = 0.06` and SDF meniscus bridge `softness = 0.26 * restHeight`.
  3. Closing snaps all children back cleanly on critically damped `budIn (31.46/1.0)`.
- **Mandatory Liquid Adhesion Implementation**: NEVER render `Action Button` or `BUD` as disconnected plain CSS buttons separated by empty air, AND NEVER stack bordered CSS buttons on top of a flat SVG gooey layer (which causes bloated outer halos and double-ring borders slicing straight across liquid necks!). Physically fuse parent & droplet shapes using **unified 32-bit float WebGL2 SDF `smin(d1, d2, k)`** ([web-html-css.md §2 Option A](./web-html-css.md)) so the 3D bevel, studio Fresnel specular rim, and edge-faded shadow flow continuously across the meniscus, with crisp text/icons in borderless transparent foreground `<button>` overlays! **Anti-Bulge Merge Invariant**: When a droplet merges inside the parent pill (`hy`), shrink `dropR` until `hy - dropR >= smoothK` (or smoothly ramp `smoothK → 0` for `t > 0.65` while aligning `dropCx → mainCx`) so `smin` never inflates the merged pill's top/bottom edges into an asymmetric hump, and set the merged foreground `<button>` to **`opacity: 0; pointer-events: none`** so zero ghost icons or accidental clicks bleed through!

---

## 3. Overlays & Surfaces: Menu, Dropdown Menu, Popover, Dialog, Toast & Accordion

All floating overlays use **locked readability optics** (fixed 50% on the card material control — never `tint=0.5`, CSS `opacity: 0.5`, or native `blur_mix=0.5` — in either theme, independent of the workspace slider, with automatic tint) and **snap immediately without motion** when opened via keyboard (`byKey`) or `prefers-reduced-motion`.

### 3.1 Menu (`opening: 'grow'` — Asymmetrical Liquid Pour)
- **Single-Shape Pour**: Anchor flush (`sideOffset = 8px`, zero negative overlap). Drive one progress spring `p` (`MENU.open = 0.94s, bounce 0.18` default; **`0.40s` open / `0.27s` close in `QUICK` tempo**):
  - **Leading edge** (toward menu body) advances fast: `lead(p) = 1 - (1 - p)^1.6`.
  - **Trailing edge** follows smoothly: `follow(p) = p^1.4` → creates an unmistakable liquid-pouring outline from the button!
  - Corner radius stays generous (`>= 0.34 * shortSide`) until `p = 0.35`, easing to final menu radius by `p = 0.80`.
- **Trigger and content handoff** — Use one progress value from 0 (trigger) to 1 (open). Fade the covering surface over 0.07–0.68, reveal the first item over 0.20–0.56 and fade the trigger label only over 0.52–0.76. Reverse these same curves on close. Keep the first item legible until the trigger can be seen through the glass. Clear the overlay at zero coverage. Retain velocity when interrupted. Stagger later items only. Keep the fixed 50% material unchanged throughout.

### 3.2 Dropdown Menu (`opening: 'stretch'` — `GOOEY` Neck Detach)
- **Liquid Neck Separation**: Trigger and menu share a smooth SDF union (`neckSoftness = 50px`, or `14px` on compact triggers; `neckPull = 11px`; `triggerSag = 6px`; `openSpeed = 11`, `openDamping = 1`).
- At `detachAt = 0.1`, the liquid neck snaps (`snapSpeed = 5.6`) with a subtle recoil (`kick = 6`, `recoilSpeed = 4`), then items stagger in starting at `itemsAt = 0.85` (`gap = 0.06s`, `fade = 0.22s`).
- Reverse the neck and list together. Keep the detached trigger visible. A faster close may use closeSpeed 26 / openSpeed 11, with no independent timer hiding the list.

### 3.3 Popover (`opening: 'morph'` — Multi-Spring Surface Emergence)
- Anchored `center` or `edge` (`sideOffset = 0`). Primary axis opens crisp (`30 / 1.0`), cross axis bounces gently (`16 / 0.58`), corners/frost calm on `12`. Trigger throws slightly first (`openDelay = 0.1s`, `MAX_STRETCH = 1.06`), content resolves from `blur(5.5px)`, and close performs a calm zero-bounce return (`closeSpeed = 14`, `use the same trigger handoff as Menu`).

### 3.4 Dialog (Centered Spring Scale — Zero Backdrop Drift!)
- **Critical Alignment Rule**: Scale strictly around the dialog's **own center** (do NOT scale/shift the underlying page behind a live refractive dialog, or the backdrop capture will misalign!).
- **Backdrop Scrim**: `30%` dark scrim (`200ms ease-out` in / `150ms` out), explicitly **excluded** from the dialog's own glass refraction capture (`data-glass-skip` / sampled beneath scrim) unless modeling stacked layers.
- **Open & Close Curves**:
  - **Open**: `scale(0.92 → 1.0)` over `0.6s` on `SPRINGS.dialogOpen` (`ω = 16, ζ = 0.6`, subtle peak `1.094`, or snappy `0.30s` in `QUICK`).
    - *GPU / Slint / Offscreen-FBO Rule (Pitfall #4)*: Keep the glass surface itself at **Frame 1 `opacity = 1.0`** (animate `scale` + scrim opacity + inner content opacity `200ms ease-out` so the glass NEVER flashes black!).
  - **Close** — Stop the entrance spring at its current pose. For a Web dialog with a captured backdrop, drive one composite opacity for the entire painted pane (glass, shadow and content), and drive the scrim from the same progress. Keep the card material control fixed at 50% (never `tint=0.5`, CSS `opacity: 0.5`, or native `blur_mix=0.5`). Use elapsed time over 150 ms with a gentle scale toward 0.97. With a native offscreen renderer fade the cached composite. Never fade only the children while leaving the glass opaque. Close and release the surface once visually gone, immediately for reduced motion. Handle cancel, Escape, outside press, confirm and interrupted entry through the same exit path.
- **UX & Accessibility**: Focus trap, inert background, `Esc` AND `Cmd+.` (`metaKey && key === '.'`) dismiss, focus restoration to trigger, clearly visible focus rings matched to each control's rounded contour, outside-click disabled for `alert` dialogs, and automatic vertical button stacking when footer has `> 2` actions or wraps.

### 3.5 Toast & Accordion
- **Toast geometry** — Use `lg-gl-card lg-capsule lg-l3-popover` with fixed 50% card material. Keep the final footprint stable. Use uniform scaling and translation on entry and release. Hide covered text and controls while stacked. On narrow screens wrap between logical groups, keeping the value and unit together. Recompute the surface after animation finish, cancellation and stack changes.
- **Toast**: Enters `scale(0.8 → 1.0)` on `dialogOpen` (`16/0.6`) with soft content unblur (`haze`); collapsed stack peeks `10px` vertically and shrinks `-5%` scale per card behind the front toast; expanded stack opens with `10px` gap. Dismisses in `150ms` (`scale → 1.03`, content blurs `10px`, fades out).
- **Accordion**:
  - *Pills mode*: `56px` pill morphs to expanded card (`0.45s` / `0.30s` quick, `cubic-bezier(0.645, 0.045, 0.355, 1)`); content slides `translateY(16px → 0)` over `400ms` (`200ms` quick).
  - *Tiles mode*: Adjacent rows separate by `GAP = 10px` with `CORNER = 18px` on spring `stiffness = 300`, `damping = 20` (bouncy `11%` overshoot) or `35` (flat) — `QUICK`: `{ 545, 35 / 47 }` (`250ms` settle); body text unblurs from `blur(2px)` over `300ms`.

---

## 4. Specialized Showcase Controls (Optional — Do Not Force Onto Routine Workbench Views)

- **Slide to Confirm** — Start on the thumb. Commit on release at 90% or a recent forward flick over 0.60 px/ms past halfway. Cancellation always restores idle. The helper accepts Space or Enter once and awaits the action. Keep product-specific safeguards for sensitive operations. Early release springs back.
  - **Mandatory WebGL2 Liquid Glass Optics (Use `mountSlideToConfirm()` — NO Flat White Circle or Black-on-Blue Confirmed Text!)**:
    - Use the drop-in shared-WebGL2 **`mountSlideToConfirm()`** ([web-html-css.md §2](./web-html-css.md)) so the thumb renders via the exact same 32-bit float `GLASS_LENS_FRAG` water droplet (`refraction = 37`, `magnification = 0.12`, 7-tap RGB dispersion, velocity stretch `+20% W / -12% H`, top crescent & warm caustic) visibly refracting the translucent specular blue fill bar & hint text beneath it!
    - On `pending`/`success`, switch the confirmed label to **crisp `#FFFFFF` white text** on the vivid liquid fill (NEVER dark/black text on medium blue!), clear `clip-path`/`mask-image`, and apply track membrane bulge (`scaleY(1 + 0.043 * bulge)`) during drag!
  - **Full-Wrap Concentric Fill-Bar & Hint-Mask Geometry Rule (Different From Thin `6px` Sliders!)**:
    - On a **thin `6px` `Slider`**, the fill ends at `thumbCenterX` so the magnifying lens refracts the blue|grey seam cleanly.
    - On a **full-height `Slide to Confirm` capsule**, the blue fill bar MUST sit strictly concentric inside the track (`top: 0; bottom: 0; left: 0; border-radius: 999px;`, clipped by track `overflow: hidden`) AND **wrap completely around the right side of the thumb (`width = thumbRightX + pad`, i.e., `thumbLeft + thumbWidth + pad`)** — NEVER stop at `thumbCenterX` (which slices the transparent thumb awkwardly in half into blue-left / grey-right!).
    - Mask or fade the track hint label starting strictly at **`thumbRightX + 4px`** (`clip-path: inset(0 0 0 ${thumbRightX + 4}px)` or smooth linear gradient mask) during `idle` dragging so zero characters get half-sliced or ghosted behind the arrow thumb — and **ALWAYS clear `clip-path` / `mask-image` immediately when entering `pending` / `success`** so the confirmed label displays cleanly across the full capsule instead of being clipped invisible!
- **Date Reel (3D Drum Inertia — Use `mountDateReel()` in [web-html-css.md §2](./web-html-css.md)!)**: Cylinder `row = 36px`, `20°` per row (`radius = 3.36 * 36 = 121px`, `perspective = 4` radii, `cos^1.5` depth fade, `scale(p, p * cos(theta))` true vertical foreshortening, `5` rows each side). **Zero Hard-Chopped Rows & Zero Double-Vision Rule**: ALWAYS size container generously (`~216–242px`) AND render a **single drum at `z-index: 2` above the translucent `36px` glass center band (`z-index: 1`)** with a smooth vertical fade mask (`linear-gradient(180deg, transparent 0%, #000 22%, #000 78%, transparent 100%)`), dynamically styling center rows (`font-weight: 700`, `color: var(--lg-ink)`, `opacity: 1`) vs off-center rows (`520`, `var(--lg-muted)`, `cos^1.5`) — NEVER stack a second overlapping foreground text layer over a translucent band (which causes double-vision ghosted glyphs!). Drag `42px/row`, momentum flick decays as `exp(-3 * t)`, settles on `17.5/1.04`, bounds use `rubberBand(limit = 3, resistance = 0.5)`. **Mouse Wheel Detent Rule**: Standard Windows/Chromium mouse wheels fire `deltaY = 100` or `120` px (or `deltaMode === 1` with `3` lines) per single click — treat discrete wheel clicks (`deltaMode === 1` OR `48 <= |deltaY| <= 160`) as **strictly 1 row per notch** (resetting residual accumulator), and reserve `60px/row` pixel accumulation strictly for smooth precision touchpads (`|deltaY| < 48`) with `150ms` idle reset!
- **Sweep (Optional Theme / Hero View-Transition Wave)**: Default theme toggles switch directly without distortion waves. Reserve `Sweep` strictly for marketing demos or explicitly requested theme switches: pair the Web View Transitions API with a radial/directional cosine distortion wave (`exp(-d^2 * 28)`) and subtle page lean (`~1.2–1.7s`, abort immediately on user input). **NEVER put distortion waves on routine tab navigation in engineering tools!**
