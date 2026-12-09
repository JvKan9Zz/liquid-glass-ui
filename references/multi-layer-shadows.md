# Physically Grounded Multi-Layer Shadows & Elevation Hierarchy (`L0–L4`)

Synthesizes senior UI shadow methodology (Josh Comeau's hue-tinted light geometry, Tobias Ahlin's geometric multi-layer decay, Evan Wallace / Figma analytical Gaussian box blur, and Apple Liquid Glass optical transmission) into a zero-extra-pass GPU algorithm and matching CSS tokens.

---

## 1. Why Single-Layer Shadows Fail

A single `smoothstep^3` or single CSS `box-shadow` cannot simultaneously provide:
1. **Crisp edge separation** right under the bottom edge without forming a flat dark shelf;
2. **Directional downward weight** without bulging muddy dark wings into `12px` lateral gutters;
3. **Long atmospheric air fade** without abruptly clipping at a visible rectangular boundary;
4. **Unmistakable Z-depth separation** between grounded shell panels, floating popovers, and top-level modals.

---

## 2. Analytical 3-Layer Gaussian-CDF GPU Algorithm (Single Pass)

Instead of rendering 3–6 blurred offscreen shadow textures, evaluate the exact closed-form Gaussian CDF tail (`0.5 * erfc(d / (sqrt(2) * sigma))`) directly on the shifted, negatively-spread squircle SDF—**only on outer fringe pixels (`alpha < 1.0`)**:

```glsl
// Matches 0.5 * erfc(d / (sqrt(2) * sigma)) to <0.0005 error in 3 ALU ops.
// C-infinity smooth across d == 0 (zero flat shelf under edges); clamp prevents driver tanh overflow.
float glassShadowCdf(float d_layer, float sigma) {
    float u = clamp(d_layer / max(sigma, 0.5), -6.0, 6.0);
    return 0.5 * (1.0 - tanh(u * (0.79788456 + 0.0356774 * u * u)));
}
```

### Continuous `L0–L4` Elevation Parameterization

Pass `shadow_elevation` (`0.0` = off, `1.0` = L1 Shell, `1.6` = L2 Active Crystal, `2.4` = L3 Floating Dock, `2.95` = L3+ Popover/Menu/Tooltip/FAB/Toast, `3.8` = L4 Modal) and `shadow_pad`:

```glsl
vec4 out_shadow = vec4(0.0);
if (shadow_pad > 0.5 && shadow_elevation > 0.01 && alpha < 1.0) {
    float e = clamp(shadow_elevation, 0.0, 4.0);
    float e_scale = smoothstep(0.0, 1.0, e);          // smooth 0->1 fade for animated pills
    float t = clamp((e - 1.0) / 2.8, 0.0, 1.0);
    float t_key = pow(t, 1.15);
    float t_amb = pow(t, 1.20);
    // Proportionally restrain long tails on compact pills & 34px circular FABs (min_hs < 22px).
    float size_s = clamp(min_hs / 22.0, 0.48, 1.0);

    // Layer 1: Contact AO (tight bottom-edge separation, anchors silhouette crisply).
    float y1  = mix(0.8, 2.0, t) * mix(1.0, 1.25, cm);
    float in1 = min(mix(0.6, 0.25, t), min_hs * 0.12);
    float s1  = mix(1.8, 3.0, t);
    vec2 hs1  = max(hs - vec2(in1), vec2(0.5));
    float d1  = sdGlass(p - vec2(0.0, y1), hs1, min(max(r - in1 * 0.85, 0.0), min(hs1.x, hs1.y)), power);

    // Layer 2: Directional Key Cast (overhead soft key + negative spread to keep 12px gutters clean).
    float y2  = mix(3.5, 12.0, t_key) * size_s * mix(1.0, 1.18, cm);
    float in2 = min(mix(2.6, 5.5, t), min_hs * 0.24);
    float s2  = mix(5.8, 14.5, t_key) * mix(0.75, 1.0, size_s);
    vec2 hs2  = max(hs - vec2(in2), vec2(0.5));
    float d2  = sdGlass(p - vec2(0.0, y2), hs2, min(max(r - in2 * 0.85, 0.0), min(hs2.x, hs2.y)), power);

    // Layer 3: Atmospheric Ambient Diffusion (wide airy float, deep negative spread).
    float y3  = mix(8.0, 22.0, t_amb) * size_s * mix(1.0, 1.12, cm);
    float in3 = min(mix(4.8, 10.5, t), min_hs * 0.36);
    float s3  = mix(11.0, 22.0, t_key) * mix(0.70, 1.0, size_s);
    vec2 hs3  = max(hs - vec2(in3), vec2(0.5));
    float d3  = sdGlass(p - vec2(0.0, y3), hs3, min(max(r - in3 * 0.85, 0.0), min(hs3.x, hs3.y)), power);

    // Viewport-edge feather guarantees exact 0.0 alpha before draw_rect border (zero clip seam).
    float box_out = max(max(abs(p.x) - hs.x, abs(p.y) - hs.y), 0.0);
    float edge_fade = 1.0 - smoothstep(shadow_pad * 0.80, shadow_pad, box_out);

    // Optical glass transmission: crystal-clear (0%) transmits more light (~0.84); frosted (50..100%) casts full density.
    float glass_mod = mix(0.84, 1.0, smoothstep(0.0, 0.75, amount)) * mix(1.0, 1.14, cm);
    float env_scale = glass_mod * settle_att * e_scale * edge_fade;

    float a1 = glassShadowCdf(d1, s1) * mix(mix(0.068, 0.125, t), mix(0.20, 0.33, t), dark) * env_scale;
    float a2 = glassShadowCdf(d2, s2) * mix(mix(0.082, 0.158, t), mix(0.22, 0.38, t), dark) * env_scale;
    float a3 = glassShadowCdf(d3, s3) * mix(mix(0.055, 0.122, t), mix(0.14, 0.28, t), dark) * env_scale;

    // Cool hue-tinted shadow palette (never muddy grey!).
    vec3 col_contact = mix(vec3(0.035, 0.075, 0.165), vec3(0.0, 0.008, 0.025), dark);
    vec3 col_ambient = mix(vec3(0.065, 0.125, 0.255), vec3(0.008, 0.022, 0.058), dark);

    // Exact premultiplied energy-conserving over-composition: Contact over Key over Ambient.
    float a23 = a2 + (1.0 - a2) * a3;
    float sh_a = a1 + (1.0 - a1) * a23;
    vec3 sh_rgb = col_contact * a1 + col_ambient * ((1.0 - a1) * a23);
    out_shadow = vec4(sh_rgb, sh_a);
}
```

---

## 3. Elevation Tier Reference Table

| Level | `elevation` | `shadow_pad` | Layer 1 (Contact) `Y / inset / σ` | Layer 2 (Key) `Y / inset / σ` | Layer 3 (Ambient) `Y / inset / σ` | Target UI Surfaces |
| --- | :---: | :---: | :---: | :---: | :---: | --- |
| **L0** | `0.0` | `0px` | — | — | — | Inset cards, inputs, list items inside glass panels |
| **L1** | `1.0` | `24px` | `0.8 / 0.6 / 1.8` | `3.5 / 2.6 / 5.8` | `8.0 / 4.8 / 11.0` | Base shell: sidebar, header, main workspace, side drawer |
| **L2** | `1.6` | `18–22px` | `1.1 / 0.5 / 2.1` | `5.0 / 3.2 / 7.3` | `10.2 / 6.0 / 12.9` | Active pressed buttons, sliding jelly pills, slider thumb |
| **L3** | `2.4` | `32px` | `1.4 / 0.4 / 2.4` | `7.3 / 4.1 / 9.7` | `14.1 / 7.7 / 16.0` | Floating docks, scroll-through composer, floating toolbar |
| **L3+** | `2.95` | `36px` | `1.6 / 0.4 / 2.6` | `9.2 / 4.6 / 11.6` | `17.3 / 8.8 / 18.4` | Context menus, dropdowns, tooltips, FABs, preview cards, toasts |
| **L4** | `3.8` | `56px` | `2.0 / 0.25 / 3.0` | `12.0 / 5.5 / 14.5` | `22.0 / 10.5 / 22.0` | Settings modal, dialogs, diff/approval modals (over dimmed/blurred backdrop) |

---

## 4. Drop-In CSS Equivalent (Web / React / Tailwind / Fallback)

Use these exact multi-layer `box-shadow` tokens (notice negative spread on Layers 2–3 and cool slate-indigo tint on Light):

```css
:root {
  /* Light Theme — Cool Slate-Indigo Optical Shadows */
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
  /* Dark Theme — Deep Obsidian-Navy Contact + Soft Ambient */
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
```

### Non-GPU Single-Layer Fallback Tokens (e.g. Slint `drop-shadow-*`)

When a toolkit only supports a single drop shadow (software/high-contrast fallback):
- **L1**: `offset-y: 4px`, `blur: 16px`, `rgba(12, 26, 54, 0.09)` (Light) / `rgba(0, 4, 12, 0.24)` (Dark)
- **L3 / L3+**: `offset-y: 8px`, `blur: 24px`, `rgba(12, 26, 54, 0.16)` (Light) / `rgba(0, 4, 12, 0.40)` (Dark)
- **L4**: `offset-y: 16px`, `blur: 42px`, `rgba(12, 26, 54, 0.24)` (Light) / `rgba(0, 4, 12, 0.56)` (Dark)
- **High-Contrast Mode**: Always `transparent` (rely on crisp `1px` system borders).
