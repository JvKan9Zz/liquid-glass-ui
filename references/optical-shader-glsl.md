# Liquid Glass Optical Shader & iGPU Pipeline (GLSL 330 / ES 300)

**v2.3.0 native migration specification.** These are shader fragments and integration targets. Web/Chromium visual checks do not establish native compilation, pixel parity, timing or device acceptance. Validate the actual renderer, DPI, capture failures and frame cost on each target. On macOS prefer AppKit materials with system accessibility settings.

- **card** — Standalone glass, continuous curved refraction and a longer cast shadow. Both themes map the raw 0–100% control once to 0–50% optical amount. Keep the clear endpoint prismatic. Avoid a separate bevel layer, inset trough or sharp frame over a blurred center.
- **workbench** — Dense shells use the full control range, compact shadows and clean 12 px gutters. Preserve local Z-order capture, texture reuse, the 640 px Dual-Kawase cap and the pre-SDF flat-interior early return. Never port the Web 24-tap spiral as a native full-screen pass.
- **Raised overlays** — Toasts, dialogs, Select, Menu, Dropdown and Popover use card at a fixed **50% controller position**. Pass 0.50 before mapping, giving 0.25 optical amount. Neither tint nor blur mix is forced to 0.50. Capture visible lower layers without the overlay itself. Keep elevation and palette separate from the optical profile. See [bindings and motion](cross-language-bindings.md).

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

Before computing `pow()` SDFs, normals, refraction, or shadows, check if the pixel lies strictly inside the flat interior (`hs - abs(p) >= bevel + 1.5`) when `fallback_mode == 0 && clarity_morph < 0.01 && pillness < 0.05`. On large flat panels the eligible fraction can be ~85%, depending on geometry. Only take this path where all edge terms vanish. Eligible pixels execute only 1–2 texture lookups + `mix(color, tint, tint_mix)` and return immediately—using the **exact same `smoothstep(0.02, 0.92, blur_mix)` curve** as the bevel region so `depth == bevel` has zero C0 seam!

### 3.2 Smooth `0% → 100%` Optical Curve & Dark-Mode Glare Guard

```glsl
// Uniforms: bool is_card, raised, dark_theme. The host passes opacity=0.50
// and is_card=true for protected overlays. cm is zero on static surfaces.
float dark = dark_theme ? 1.0 : 0.0;
vec3 tint = (dark_theme ? (raised ? vec3(37,41,49) : vec3(27,30,36))
                       : (is_card ? vec3(255) : vec3(248,251,255))) / 255.0;
float a = clamp(opacity, 0.0, 1.0) * (is_card ? 0.50 : 1.0);
float amount = a * (1.0 - cm);
float blur_mix = smoothstep(0.0, 0.72, amount) * 0.96;
float tint_mix;
if (is_card) {
    float anchor = dark_theme ? 0.62 : 0.58;
    float slope_t = ((dark_theme ? 0.92 : 0.91) - anchor) / 0.70;
    float f = a / 0.30;
    tint_mix = a >= 0.30 ? anchor + (a - 0.30) * slope_t
        : anchor * f + (anchor - 0.30 * slope_t) * f * (1.0 - f);
} else {
    tint_mix = dark_theme
        ? min(0.06 + 0.74 * pow(a, 1.12) + 0.30 * a * (1.0 - a), 0.84)
        : 0.04 + 0.70 * pow(a, 1.25);
}
tint_mix *= 1.0 - cm;

// Soft-knee glare guard on dark clear glass (0..42%): suppresses harsh #FFF hotspots under white text.
float glare_guard = (dark > 0.5 && cm < 0.25) ? (1.0 - smoothstep(0.0, 0.42, amount)) * 0.55 : 0.0;
// protectExtremeGlare(c, strength): excess = smoothstep(0.76, 1.0, luma); return mix(c, c * 0.78, excess * strength);
```

Use the same tint, blur weights and glare guard on both sides of the early-return boundary. Precompute uniform material terms on the host when possible. Reserve the clarity morph for manipulated controls. For a static card at 50% the automatic tint is about **0.5442 light / 0.5849 dark**. Compute foreground polarity from the actual composite.

Dark tokens progress from page `#121418` to panel `#1B1E24` to raised `#252931`. Use `#E6E8EC` body, `#B6BDCA` secondary and `#A4C7FF` accent with local contrast checks. Light RGBs are white for card and `#F8FBFF` for workbench.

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
// flat_ref is the same unbent, filtered interior sample used by the fast path.
// sampleBackdrop must use the sharp source when the blur pyramid is absent.
// flat_ref and g_ref use compatible source filtering. Compute disp_delta
// from paired ±refract_px * eff_disp taps relative to the green sample.
// Use identical weights and LOD. Both deltas vanish on uniform input.
float edge = smoothstep(0.28, 0.98, u);
if (quality >= 1) {
    vec3 g_ref = sampleBackdrop(sample_uv, edge_blur, u);
    vec2 offset_uv = vec2(refract_px.x, -refract_px.y) * eff_disp * dpi_scale / cap_alloc;
    vec3 disp_delta = vec3(0.0);
    if (edge > 0.0 && eff_disp > 0.0) {
        disp_delta.r = sampleBackdrop(sample_uv + offset_uv, edge_blur, u).r - g_ref.r;
        disp_delta.b = sampleBackdrop(sample_uv - offset_uv, edge_blur, u).b - g_ref.b;
    }
    vec3 refract_delta = g_ref - flat_ref;
    float carry = mix(1.0, quality == 2 ? 0.34 : 0.22, tint_mix);
    float prism = mix(1.0, quality == 2 ? 0.72 : 0.45, tint_mix);
    color = mix(flat_ref, tint, tint_mix)
          + edge * settle_att * (carry * refract_delta + prism * disp_delta);
} else {
    color = mix(flat_ref, tint, tint_mix);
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

### 3.5 Living Glass Optics and iGPU Budget

Keep the extra optics in the bevel path and reuse captured textures. Native Full (0.095) and Balanced (0.045) are starting dispersion coefficients. Preserve the visible low-opacity fringe without tint gating. Check monochrome stripes, uniform gray and text at multiple scales. The flat center must stay neutral.

1. **Outward Neighbor Rim Mirroring (`MIRROR` — Colored Rim Reflections, 1 Cached Tap)**:
   - Because local VRAM capture ALREADY pads `18–28px` outside the widget silhouette into `blurred`, sample `blurred` outward along `+grad` on outer rim pixels (`u > 0.45`) to bounce adjacent colored buttons and wallpaper accents softly onto the curved glass sidewall:
     ```glsl
     if (quality == 2 && u > 0.45 && blur_valid) {
         vec2 mirror_uv = base_uv + vec2(grad.x, -grad.y) * (14.0 * dpi_scale) / cap_alloc;
         vec3 rim_env = texture(blurred, capToBlurUv(clampCapUv(mirror_uv))).rgb;
         float depth = max(-d, 0.0); // signed distance in logical pixels
         float mirror_w = exp(-depth / 3.2) * smoothstep(0.45, 0.98, u)
                        * fresnel * mix(0.28, 0.22, dark) * settle_att;
         color = mix(color, max(color, rim_env * 1.15), mirror_w);
     }
     ```
   - Set `blur_valid` only for a matching, current blur cache. Keep the contribution near the outer 3–6 logical px. For a physical-pixel SDF divide depth by dpi_scale once. Only the UV offset needs conversion back to texture pixels. A radius-relative mask alone produces shifted duplicate stripes on large corners. If blur was skipped, use a valid cached source mip for the same tap or skip MIRROR. Never read a stale blur texture or add a capture.
2. **Subtle Discrete Button Click Glow (`GLOW` — Buttons ONLY, NEVER Cursor-Following Flashlight on Cards!)**:
   - **Hard Rule**: NEVER apply a cursor-following radial white spotlight / hover-glow blob onto cards, panels, or behind slider tracks (that looks like dated reveal-flashlight UI, NOT clean Apple Liquid Glass — `GlassCard` ALWAYS uses pure fixed dual-lobe studio Fresnel + `MIRROR` only!).
   - Reserve brief fixed-point internal luminance lift (`GLOW`, anchored strictly at `pointerdown`, NEVER tracking cursor movement!) for **discrete small glass buttons / menu item selection** (`0.0%` idle redraws once decayed):
     ```glsl
     // Fixed-point button click luminance lift (buttons ONLY, never cards or dragged sliders!)
     if (press_glow > 0.001) {
         float g_dist = length(p - press_origin_local);
         float g_env = exp(-(g_dist * g_dist) / max(glow_radius * glow_radius, 1.0)) * press_glow;
         float lift = g_env * mix(0.45, 0.34, dark);
         color = mix(color, pow(max(color, vec3(0.001)), vec3(1.0 / (1.0 + lift * 1.8))) + spec_tint * (lift * 0.14), g_env);
     }
     ```
3. **Luminous Frosted Saturation Curve (Milk-Glass Vibrancy)**:
   - On Light-mode frosted cards (`30%–85%` opacity), lifting backdrop saturation slightly (`mix(1.14, 1.32, smoothstep(0.15, 0.75, amount))`) keeps underlying colors glowing warmly through the frosted veil instead of washing out grey—while keeping Dark mode protected by `protectExtremeGlare`.
4. **Optional Adjacent-Button SDF Cohesion (`COHESION`, `melt(a, b, k)`)**:
   - Strictly for small grouped toolbar buttons placed `<= 6px` apart (never large shell cards): blend neighbor SDF `d_near` via polynomial smooth-min `float h = clamp(0.5 + 0.5 * (d_near - d) / k, 0.0, 1.0); d = mix(d_near, d, h) - k * h * (1.0 - h);` (`k = 2..6px`) to form a seamless liquid meniscus bridge with subtle light bleed (`~0.07`) across hovered neighbors.
5. **What NOT to Port on Laptop iGPUs**:
   - Keep **640px Dual-Kawase** blur (do NOT replace with a per-pixel 24-tap golden-angle spiral blur on large fullscreen panels).
   - Keep **per-region linear-sRGB adaptive ink** (never hardcode static light/dark card text colors over user wallpapers).

---

### 3.6 Guaranteed Readable Fallback (`fallback_mode != 0`)

If live VRAM capture fails, skip all backdrop texture reads on Frame 1 and paint a WCAG AAA frosted fallback matching the surface's active foreground ink polarity (`fallback_mode == 2` → `#181D26` for white ink; `fallback_mode == 1` → `#F4F7FD` for charcoal ink) at `0.95 * alpha`, composited over `out_shadow`.
