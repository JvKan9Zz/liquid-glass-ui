# Interactive Liquid Physics & Linear-sRGB Adaptive Ink

Rules and math for tactile iOS 26/27 interactive glass morphing and zero-flicker, zero-readback text legibility over arbitrary wallpapers and videos.

---

## 1. Interactive Liquid Physics

### 1.1 Outward Elastic Button Press & Crystal Clarity Morph
When a user presses any secondary/glass button, icon tool, or nav button:
- **Elastic Outward Scale**: `transform-scale: 1.0 → 1.045..1.06` (`110ms` press, `260ms` spring release with overshoot cubic-bezier `cubic-bezier(0.22, 1.45, 0.36, 1)`).
- **Crystal Clarity Morph (`clarity_morph: 0 → 1`)**: `95ms` press in, `220ms` release out. While held, frost blur & tint clear (`amount = raw_amount * (1 - cm)`), refraction swells (`press_boost = 1.34..1.44`), chromatic lip dispersion increases (`cm * 0.12`), and L2 shadow lifts smoothly.
- **Smooth Optical Settle (`settle_att`)**: Multiply refraction, dispersion, rim specular, and shadow by `settle_att = min(clamp(press_boost, 0, 1), global_alpha)` so fading glass droplets melt to `0%` without double-vision or snap frames.

### 1.2 Two-Endpoint Coupled Jelly Capsule (`FluidAxis`)
For horizontal segmented tabs and vertical navigation rails:
- Model the sliding glass droplet with **two coupled endpoints (`edge_lo`, `edge_hi`) + a perpendicular thickness spring (`cross_size`)**:
  - Leading edge tracks pointer nearly 1:1; trailing edge chases via an underdamped spring → fast drags stretch sleek & long, while braking/turnarounds/wall-hits compress along the slide axis and pop cross-axis thickness round & full.
  - **Hold-to-Glide, Release-to-Commit**: Pressing anywhere in the track launches the droplet to the held pointer and keeps it swollen & crystal-clear while held; releasing commits the destination tab and triggers a `225–285ms` continuous settle into exact resting inset bounds.
  - **Single-Layer Zero-Ghosting Refraction**: Render icons/labels once underneath the sliding crystal droplet (never duplicate text above and below with opacity crossfades!).
  - **Strict `0%` Idle CPU**: Once `|target - edge| < 0.15`, `|vel| < 1.5`, and `morph_t <= 0.0001`, snap exactly to rest and stop the animation timer completely.

### 1.3 iOS 26/27 Liquid Slider (`LiquidSlider`)
- Track: `6px` rounded thin track (accent blue fill left, subtle neutral trough right).
- Resting thumb: crisp white solid pill (`~32×19px`, soft subtle drop shadow).
- Active (pressed/dragged) thumb: expands smoothly (`135ms` in / `245ms` out) into a `~45×29px` crystal-clear lens (`clarity_morph = 1.0`, `press_boost = 1.44`, L2 shadow) that refracts the colored track seam underneath in real time, then shrinks back cleanly to solid white on release.

### 1.4 Tactile Button Pull (`PULL`), Spring Popover Morph (`MORPH`) & Layout Rhythm
- **Damped Pointer Pull (`PULL`) on Held Buttons**: While holding down a glass button or action pill and nudging the pointer, let the surface subtly lean toward the pointer (`reach = 3–6px`, `resistance = 0.55`, directional stretch capped `<= 12%`) and spring cleanly back on release (`ω = 16, ζ = 0.6`) — halting completely at rest (`0.0%` idle CPU).
- **Spring Popover/Menu Morph (`MORPH` / `MENU`)**: Open dropdowns, context menus, and popovers with a crisp spring scale + slight lift (`0.94 → 1.0`, `openBounce ~ 0.18`) from the trigger anchor while keeping **Frame 1 `opacity = 1.0`** (prevents offscreen opacity-layer black flash — Pitfall #4).
- **Layout Spacing Grammar & Suitability**:
  - Standard rhythm: **`8px`** between sibling controls, **`12px`** between rows and adjacent `L1` panels (calibrated directly to our negative-spread `L1` shadows!), **`16px`** inner panel padding. Place glass buttons closer than `6px` **only** when intentional SDF `COHESION` fusion is enabled.
  - **Use glass for**: floating shells, toolbars, media/status widgets, popovers, dialogs, sliders, and capsules over color, imagery, gradients, or scrolling content. **Avoid heavy clear-glass refraction on**: dense multi-column data entry forms over flat solid grey backgrounds (nothing to refract, hurts form scanability — use `L0` inset cards instead).
  - For complete analytical `stepSpring(ω, ζ)`, `rubberBand`, `QUICK` tempo, and exact state machines for **Checkbox, Switch, Tabs, Button `PULL`/`COHESION`, Action Button `BUD`, Menu, Dropdown `GOOEY`, Popover `MORPH`, Dialog, Toast, Accordion, Slide to Confirm, Date Reel, and Sweep**, load [component-choreography.md](./component-choreography.md).

---

## 2. Adaptive Foreground Ink System (Zero GPU Readback)

### Dark palette

Set the theme on the document root. Use #121418 for the page, #1B1E24 for panels and #252931 for raised surfaces. Pair increasing lightness with a subtle single 1 px contour. Avoid duplicate inset bands. Use #E6E8EC for body text, #B6BDCA for secondary text and #A4C7FF for accents. Use dark ink on light accent fills. Preserve the light palette and local foreground adaptation.

In Web projects, keep CSS variables in glass.css synchronized with the darkGlass palette used for WebGL tint and ink estimation. Test at least 4.5:1 for ordinary text including muted labels against the actual composited surface. Use the piecewise sRGB transfer function for contrast verification. The fast estimator below only selects ink. For a busy image, adjust the local text backing when polarity alone is insufficient.

### 2.1 Strict Separation: Theme RGB vs. Ink Polarity
**Never conflate Theme (`dark`) with Foreground Polarity (`effective_dark`):**
- **Surface Tint RGB is ALWAYS locked to Theme**:
  - Light Theme (`!dark`): luminous white/ice RGB (`rgba(255, 255, 255, ...)` / `#F2F7FF`), even over a black wallpaper!
  - Dark Theme (`dark`): the corresponding dark surface token, even over a pure white wallpaper!
- **Foreground Text/Icon Color (`ink`, `muted`, `accent_ink`, `edge`) is locked to per-region `effective_dark`**:
  - `effective_dark == true` → soft off-white in dark mode (`#E6E8EC`, muted `#B6BDCA`, subtle single-layer `y: 1px` dark text shadow at low opacity).
  - `effective_dark == false` → deep charcoal ink (`rgb(11, 18, 32)`, muted `#273549`, **never** 4-way white/black text strokes!).
- When `!inline_glass` (software / OS solid / high-contrast mode), always force `effective_dark = dark` (and use system `Palette` colors in High Contrast).

### 2.2 Anti-Aliased 16×10 Golden-Ratio CPU Sampling (< 2 µs per region)
Sample the CPU wallpaper/video frame directly inside each region's projected UV rect:
1. **Golden-Ratio Stratified Jitter (`NX=16, NY=10`)**:
   ```rust
   let jx = ((gy as f32 * 0.6180339 + 0.25) % 1.0).clamp(0.05, 0.95);
   let jy = ((gx as f32 * 0.3819660 + 0.25) % 1.0).clamp(0.05, 0.95);
   ```
   Every sample lands on a distinct X and Y scanline, eliminating periodic beat-frequency flicker on striped/text backdrops.
2. **Exact GPU Compositing Order**:
   - First model spatial blur averaging toward the region mean (`blur_smooth = smoothstep01(blur_mix / 0.48)`).
   - **Composite in sRGB FIRST** using the exact same `glass_tint_mix_for_tint(opacity, tint_rgb)` formula as the fragment shader (`mix(srgb_pixel, tint_srgb, tint_mix)`).
   - **THEN decode WCAG linear-light luminance**:
     `Y = 0.2126 * r^2.2 + 0.7152 * g^2.2 + 0.0722 * b^2.2`
   - Compute `eff_mean = avg(Y)` and `bright_frac = fraction(Y > 0.18)`.

### 2.3 Deterministic Control Changes vs. Live Video Hysteresis
Using hysteresis on manual theme/opacity toggles causes **path-dependent bugs** (e.g., Light 25% → Dark → Light 25% getting stuck on white ink inside the hysteresis deadzone!). Split the two paths cleanly:

- **Static / Explicit User Control Changes** (startup, Light↔Dark↔System switch, wallpaper/crop/color change, opacity slider):
  Use **zero-memory deterministic crossover**:
  ```rust
  pub fn eval_adaptive_dark_deterministic(eff_mean: f32, bright_frac: f32) -> bool {
      !(eff_mean >= 0.235 && bright_frac >= 0.55)
  }
  ```
  Guarantees identical `(backdrop, theme, opacity)` ALWAYS yields the exact same ink polarity regardless of prior state!
- **Live Animated Video Frames Only**:
  Apply `0.35s` EMA smoothing + `[0.235, 0.275]` hysteresis (`bright_frac` `[0.55, 0.65]`) + `0.80s` dwell cooldown + `220ms` sampling throttle to prevent text flashing during video playback.

### 2.4 Independent Multi-Layer & Simultaneous Overlay Modeling
- **Stacked Glass Layers** (e.g., fixed 50% card material-control Settings modal over 13% dark scrim over base workbench glass over wallpaper): composite all stacked layers sequentially in sRGB using each layer's actual material curve before decoding linear luminance!
- **Simultaneously Visible Floating Surfaces**: Every simultaneously visible floating glass surface (e.g., top-right preview card AND bottom-right scroll-to-bottom FAB AND open context menu) MUST report its own rect and consume its own independent `*-surface-dark` polarity—never let a top overlay's polarity leak onto a bottom button over opposite-colored wallpaper!
- **Visibility-Gated Sampling**: Skip sampling hidden regions (modals, menus, tooltips, preview cards) completely on idle/video frames; trigger an immediate deterministic sample on the exact frame an overlay opens (cuts idle/video sampling passes by ~70%).
