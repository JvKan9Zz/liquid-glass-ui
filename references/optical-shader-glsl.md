# Liquid Glass Optical Shader & iGPU Pipeline (GLSL 330 / ES 300)

Verified production parameters for inline Z-order GPU Liquid Glass (adaptable directly to OpenGL 3.3 Core, OpenGL ES 3.0, WebGL 2, WGSL, or Metal).

---

## 1. Pipeline Architecture (Zero CPU Readback, iGPU-Friendly)

Execute Liquid Glass inline at each widget's exact Z-order:

1. **Local VRAM Capture (`glBlitFramebuffer`)**:
   - Copy ONLY the widget's bounding box expanded by backdrop padding (`pad = clamp(shadow_pad, 18..28px)` — **never** expand capture/blur padding to a `56px` modal shadow pad!).
   - **MSAA Safety (GLES 3.0)**: If the active read FBO has `SAMPLES > 0`, first resolve 1:1 into a format-matched single-sample renderbuffer before sub-rect blitting; check `glGetError()` after both blits and trip `fallback_mode` immediately on failure.
   - **Persistent Backdrop Caches** (eliminates >90% of hover/typing/animation blits & blurs):
     - **Slot 1 (Full-window Wallpaper Cache)**: Capture & blur the static wallpaper viewport ONCE; all primary shell panels (`nav`, `header`, `work`, `drawer`) reuse it with zero per-panel blits. Keyed on `(wallpaper_rev, crop, bg_color, dark_theme, dpi, win_size)`.
     - **Slot 2 (Modal/Settings Overlay Cache)**: Capture an extra `±28px` vertical slide margin on open so slide-in animation frames hit the SAME cached capture & blur. Reclaim immediately when the modal closes or after 12 idle frames.
2. **Dual-Kawase Blur Pyramid (3-Pass, DPI-Normalized, 640px Long-Edge Cap)**:
   - Compute first downsample dimensions `d1 = ceil(cap_px / (2 * dpi))`, then **cap `max(d1.w, d1.h) <= 640px`** preserving aspect ratio (slashes 1440p/4K fullscreen blur fill-rate & VRAM with visually identical softness).
   - Skip blur completely when `quality == 0`, `(eff_opacity <= 0.005 && backdrop_kind == 0)`, or `clarity_morph >= 0.96`.
   - Reuse a high-water-mark texture pool rounded up to multiples of `64px` (zero per-frame `glTexImage2D` allocations).
3. **Single-Pass Composite**:
   - Expand ONLY the final draw viewport by `ceil(shadow_pad * dpi)` (clamped to screen bounds), enable premultiplied alpha blending `glBlendFunc(GL_ONE, GL_ONE_MINUS_SRC_ALPHA)`, and render glass + 3-layer outer shadow in one fullscreen-triangle draw call.

---

## 2. Dual-Kawase Blur Fragment Shader

```glsl
#version 330 core
out vec4 pixel;
uniform sampler2D source;
uniform vec2 src_valid;
uniform vec2 src_alloc;
uniform vec2 dst_valid;
uniform float offset;
uniform int mode; // 0 = downsample, 1 = upsample

vec2 clamp_uv(vec2 u) {
    vec2 lo = vec2(0.5) / src_alloc;
    vec2 hi = (src_valid - vec2(0.5)) / src_alloc;
    return clamp(u, lo, max(lo, hi));
}

void main() {
    vec2 base_px = gl_FragCoord.xy * (src_valid / max(dst_valid, vec2(1.0)));
    vec2 u = base_px / src_alloc;
    vec2 h = (vec2(1.0) / src_alloc) * offset;
    if (mode == 0) {
        vec4 sum = texture(source, clamp_uv(u)) * 4.0;
        sum += texture(source, clamp_uv(u - h));
        sum += texture(source, clamp_uv(u + h));
        sum += texture(source, clamp_uv(u + vec2(h.x, -h.y)));
        sum += texture(source, clamp_uv(u - vec2(h.x, -h.y)));
        pixel = sum * 0.125;
    } else {
        vec4 sum = texture(source, clamp_uv(u + vec2(-h.x * 2.0, 0.0)));
        sum += texture(source, clamp_uv(u + vec2(-h.x, h.y))) * 2.0;
        sum += texture(source, clamp_uv(u + vec2(0.0, h.y * 2.0)));
        sum += texture(source, clamp_uv(u + vec2(h.x, h.y))) * 2.0;
        sum += texture(source, clamp_uv(u + vec2(h.x * 2.0, 0.0)));
        sum += texture(source, clamp_uv(u + vec2(h.x, -h.y))) * 2.0;
        sum += texture(source, clamp_uv(u + vec2(0.0, -h.y * 2.0)));
        sum += texture(source, clamp_uv(u + vec2(-h.x, -h.y))) * 2.0;
        pixel = sum / 12.0;
    }
}
```

---

## 3. Core Liquid Glass Optical Shader Pieces

### 3.1 Squircle SDF & Pre-SDF Ultra-Fast Path (~85% of Panel Pixels)

```glsl
// Smooth superellipse squircle (power = 4.0 for panels, smoothly -> 2.0 for pills/circles).
float sdGlass(vec2 p, vec2 hs, float r, float power) {
    vec2 inner = max(hs - vec2(r), vec2(0.0));
    vec2 q = abs(p) - inner;
    vec2 c = max(q, vec2(0.0));
    float outside = pow(pow(c.x, power) + pow(c.y, power), 1.0 / power);
    float inside = min(max(q.x, q.y), 0.0);
    return outside + inside - r;
}
```

Before computing `pow()` SDFs, normals, refraction, or shadows, check if the pixel lies strictly inside the flat interior (`hs - abs(p) >= bevel + 1.5`) when `fallback_mode == 0 && clarity_morph < 0.01 && pillness < 0.05`. Those ~85% of pixels execute only 1–2 texture lookups + `mix(color, tint, tint_mix)` and return immediately—using the **exact same `smoothstep(0.02, 0.92, blur_mix)` curve** as the bevel region so `depth == bevel` has zero C0 seam!

### 3.2 Smooth `0% → 100%` Optical Curve & Dark-Mode Glare Guard

```glsl
float amount = clamp(opacity, 0.0, 1.0) * (1.0 - cm);
float dark = 1.0 - step(0.5, dot(tint, vec3(0.2126, 0.7152, 0.0722)));

// Smooth 0%..72% blur ramp; UI overlays (backdrop_kind == 1) enforce 0.58 readability guardrail.
float base_blur = smoothstep(0.0, 0.72, amount) * 0.96;
float ui_guardrail = (backdrop_kind == 1) ? 0.58 : 0.0;
float blur_mix = max(base_blur, ui_guardrail) * (1.0 - cm);

// Smooth tint veil + dark-mode perceptual sRGB gamma boost (25..75% stays rich smoked glass, 0% stays pure clear).
float base_tint_mix = mix(amount * 0.80, smoothstep(0.0, 1.0, amount) * 0.86, 0.5);
float tint_mix = (dark > 0.5)
    ? min(base_tint_mix + amount * (1.0 - amount) * 0.34, 0.88)
    : base_tint_mix;

// Soft-knee glare guard on dark clear glass (0..42%): suppresses harsh #FFF hotspots under white text.
float glare_guard = (dark > 0.5 && cm < 0.25) ? (1.0 - smoothstep(0.0, 0.42, amount)) * 0.55 : 0.0;
// protectExtremeGlare(c, strength): excess = smoothstep(0.76, 1.0, luma); return mix(c, c * 0.78, excess * strength);
```

Recommended theme tint RGBs:
- **Light Mode**: `vec3(242, 247, 255) / 255.0` (luminous ice white)
- **Dark Mode**: `vec3(19, 28, 43) / 255.0` (deep obsidian slate)

### 3.3 Bevel Geometry, Crease-Free Normal & Non-Inverting Snell Refraction

```glsl
float pillness = smoothstep(0.65, 0.98, r / max(min_hs, 1.0));
float max_bevel = mix(24.0, min_hs * 0.68, pillness);
float bevel = min(min_hs * 0.76, max(14.0, min(r * 1.15, max_bevel)));
float power = mix(4.0, 2.0, pillness);

// Analytic crease-free outward normal (no diagonal crease artifacts near corners).
float smooth_k = mix(6.0, 2.0, pillness);
vec2 sgn = vec2(p.x >= 0.0 ? 1.0 : -1.0, p.y >= 0.0 ? 1.0 : -1.0);
vec2 grad;
if (c.x > 0.001 && c.y > 0.001) {
    grad = sgn * normalize(vec2(pow(c.x, power - 1.0), pow(c.y, power - 1.0)));
} else {
    float dq = q.x - q.y;
    float wx = 0.5 + 0.5 * dq / sqrt(dq * dq + smooth_k * smooth_k);
    grad = sgn * normalize(vec2(wx, 1.0 - wx));
}

// Quartic lens lip profile: strictly flat at depth == bevel, juicy steep drop near rim.
float t = clamp(max(-d, 0.0) / bevel, 0.0, 1.0);
float u = 1.0 - t;
float u_s = u * mix(0.925, 0.942, cm);
float u2 = u_s * u_s;
float slope = (u2 * u_s) * pow(max(1.0 - u2 * u2, 0.006), -0.75);
float steepness = mix(1.78, 1.88, pillness) * max(clamp(press_boost, 0.0, 1.55), 0.01);
vec3 N = normalize(vec3(grad * slope * steepness, 1.0));

// Physical Snell refraction capped strictly below inversion (never flips text upside-down at edges!).
float ior = (quality == 2) ? mix(1.62, 1.68, cm) : 1.42;
float max_safe_thick = min(bevel * 0.92, min_hs * 0.50);
float thickness = ((quality == 2) ? max_safe_thick : max_safe_thick * 0.68) * mix(1.0, 1.14, cm) * settle_att;
vec3 R = refract(vec3(0.0, 0.0, -1.0), N, 1.0 / ior);
vec2 refract_px = (R.xy / max(-R.z, 0.50)) * thickness;
float r_cap = min(bevel * 0.95, min_hs * 0.50) * settle_att;
if (length(refract_px) > r_cap) refract_px *= (r_cap / length(refract_px));

// Subtle upright convex magnification inside active pills/droplets.
float mag = (mix(0.035, 0.085, cm) * pillness + 0.03 * cm * (1.0 - pillness))
    * (1.0 - amount * 0.7) * float(quality == 2) * settle_att;
vec2 total_px = refract_px - p * mag;
vec2 sample_uv = base_uv + vec2(total_px.x, -total_px.y) * dpi_scale / cap_alloc;
```

### 3.4 Zero-Mean Optical Carry + Razor-Thin Dual-Lobe Fresnel Specular Rim

```glsl
// Preserve bent refraction & RGB chromatic dispersion through frosted tint WITHOUT creating
// any ring over uniform colors (over uniform backgrounds, refract_delta == 0 and disp_delta == 0!).
float eff_disp = max(dispersion, cm * 0.12) * settle_att; // resting Full: 0.095, Balanced: 0.045
float edge_blur = blur_mix * (1.0 - smoothstep(0.38, 1.0, u) * 0.65);
vec3 g_ref = sampleBackdrop(sample_uv, edge_blur, u);
vec3 refract_delta = (u > 0.28 && tint_mix > 0.05) ? (g_ref - flat_ref) : vec3(0.0);
// RGB dispersion tap along refract_px * (eff_disp * smoothstep(0.28, 0.98, u)) -> disp_delta

// Uniform center-to-bevel frost mix (NO inner dark meniscus!).
color = mix(color, tint, tint_mix);
if (quality >= 1 && tint_mix > 0.02) {
    float bevel_env = smoothstep(0.30, 0.95, u) * settle_att;
    color += refract_delta * (tint_mix * ((quality == 2) ? 0.34 : 0.22) * bevel_env);
    color += disp_delta    * (tint_mix * ((quality == 2) ? 0.72 : 0.45) * bevel_env);
}

// Fixed dual-lobe studio lighting (top-left key + bottom-right bounce).
vec2 L1 = vec2(-0.6224, -0.7827);
vec2 L2 = vec2( 0.6224,  0.7827);
float ndl1 = dot(grad, L1);
float ndl2 = dot(grad, L2);
float fresnel = pow(1.0 - clamp(N.z, 0.0, 1.0), 2.0);

// Razor-thin (1.0-1.5px) optical rim + tight u^11 outer grazing caustic (NEVER a wide 8px white ring!).
float razor_rim = exp(-max(-d, 0.0) / (0.85 + 0.25 / max(dpi_scale, 1.0)));
float spec_key = pow(max(ndl1, 0.0), 1.65);
float spec_bounce = pow(max(ndl2, 0.0), 2.20) * 0.65;
float spec_ambient = mix(0.08, 0.12, dark) + cm * mix(0.05, 0.12, dark);
vec3 spec_tint = mix(vec3(1.0), vec3(0.86, 0.95, 1.0), dark * 0.55);
float clear_weight = (1.0 - amount * 0.18) * (1.0 + cm * 0.38) * settle_att;

// Full quality:
float edge_spec = razor_rim * (spec_ambient + spec_key * 0.85 + spec_bounce * 0.50);
float u11 = pow(u, 11.0);
float bevel_caustic = u11 * fresnel * 0.24 * (0.16 + spec_key * 0.84 + spec_bounce * 0.40);
float spec_l = (edge_spec * mix(0.72, 0.68, dark) + bevel_caustic * mix(0.45, 0.50, dark)) * clear_weight;
color = (dark > 0.5)
    ? (color + spec_tint * spec_l)
    : mix(color, spec_tint, clamp(spec_l * 0.82, 0.0, 0.76));

vec4 out_glass = vec4(clamp(color, 0.0, 1.0) * alpha, alpha);
pixel = (out_glass + out_shadow * (1.0 - alpha)) * eff_global_alpha;
```

### 3.5 Living Glass Optics (Near-Zero iGPU Cost Enhancements)

Distilled from production desktop tuning and open-source WebGL2 Liquid Glass studies (`bilalgursen/liquid-glass` v3.2). Every enhancement below runs **strictly in the ~15% outer bevel pixels** (completely skipped by the 85% flat interior fast path!) and adds **zero extra FBO captures**:

1. **Outward Neighbor Rim Mirroring (`MIRROR` — Colored Rim Reflections, 1 Cached Tap)**:
   - Because local VRAM capture ALREADY pads `18–28px` outside the widget silhouette into `blurred`, sample `blurred` outward along `+grad` on outer rim pixels (`u > 0.45`) to bounce adjacent colored buttons and wallpaper accents softly onto the curved glass sidewall:
     ```glsl
     if (quality == 2 && u > 0.45) {
         vec2 mirror_uv = base_uv + vec2(grad.x, -grad.y) * (14.0 * dpi_scale) / cap_alloc;
         vec3 rim_env = texture(blurred, capToBlurUv(clampCapUv(mirror_uv))).rgb;
         float mirror_w = smoothstep(0.45, 0.98, u) * fresnel * mix(0.28, 0.22, dark) * settle_att;
         color = mix(color, max(color, rim_env * 1.15), mirror_w);
     }
     ```
2. **Cursor-Reactive Rim Highlight (`cursorLight`) & Press Internal Caustic Glow (`GLOW`)**:
   - Pass `uniform vec2 pointer_local;` (logical px relative to widget center), `uniform float hover_light;` (`0..1`), `uniform float press_glow;` (`0..1`, driven by fast exponential rise `60/s` → `0.2s` hold → decay `5.5/s` on click/select, or `0.05s` hold / `11/s` decay for `GLOW_BRIEF`), and `uniform float glow_radius;` (`clamp(max(surface_size.x, surface_size.y) * 0.9, 36.0, 180.0)`). **Halts completely at rest (`0.0%` idle redraws!)**:
     ```glsl
     // Cursor-lean studio specular along the 1px Fresnel rim (runs ONLY in ~15% bevel pixels!)
     if (hover_light > 0.001) {
         vec2 to_ptr = pointer_local - p;
         float ptr_dist = length(to_ptr);
         vec2 L_ptr = to_ptr / max(ptr_dist, 1.0);
         float ptr_falloff = exp(-(ptr_dist * ptr_dist) / max(glow_radius * glow_radius * 0.45, 1.0));
         float ptr_rim = razor_rim * pow(max(dot(grad, L_ptr), 0.0), 1.4) * ptr_falloff;
         color += spec_tint * (ptr_rim * mix(0.30, 0.16, dark) * hover_light * settle_att);
     }
     // Press / selection internal caustic luminance lift: L^(1 / (1 + amount)) around click point
     if (press_glow > 0.001) {
         float g_dist = length(p - pointer_local);
         float g_env = exp(-(g_dist * g_dist) / max(glow_radius * glow_radius, 1.0)) * press_glow;
         float lift = g_env * mix(0.55, 0.42, dark);
         color = mix(color, pow(max(color, vec3(0.001)), vec3(1.0 / (1.0 + lift * 2.2))) + spec_tint * (lift * 0.18), g_env);
     }
     ```
3. **Luminous Frosted Saturation Curve (Milk-Glass Vibrancy)**:
   - On Light-mode frosted cards (`30%–85%` opacity), lifting backdrop saturation slightly (`mix(1.14, 1.32, smoothstep(0.15, 0.75, amount))`) keeps underlying colors glowing warmly through the frosted veil instead of washing out grey—while keeping Dark mode protected by `protectExtremeGlare`.
4. **Optional Adjacent-Button SDF Cohesion (`COHESION`, `melt(a, b, k)`)**:
   - Strictly for small grouped toolbar buttons placed `<= 6px` apart (never large shell cards): blend neighbor SDF `d_near` via polynomial smooth-min `float h = clamp(0.5 + 0.5 * (d_near - d) / k, 0.0, 1.0); d = mix(d_near, d, h) - k * h * (1.0 - h);` (`k = 2..6px`) to form a seamless liquid meniscus bridge with subtle light bleed (`~0.07`) across hovered neighbors.
5. **What NOT to Port on Laptop iGPUs**:
   - Keep **640px Dual-Kawase** blur (do NOT replace with a per-pixel 32-tap golden-angle spiral blur on large fullscreen panels).
   - Keep **per-region linear-sRGB adaptive ink** (never hardcode static light/dark card text colors over user wallpapers).

---

### 3.6 Guaranteed Readable Fallback (`fallback_mode != 0`)

If live VRAM capture fails, skip all backdrop texture reads on Frame 1 and paint a WCAG AAA frosted fallback matching the surface's active foreground ink polarity (`fallback_mode == 2` → `#181D26` for white ink; `fallback_mode == 1` → `#F4F7FD` for charcoal ink) at `0.95 * alpha`, composited over `out_shadow`.
