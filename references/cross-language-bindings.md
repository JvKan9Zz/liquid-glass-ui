# Multi-Language & Cross-Framework Liquid Glass Guide (Python, C++, Java/Kotlin, C#, Flutter)

Drop-in architecture routing, reusable physics/ink helpers, and GPU shader integration patterns for building authentic **Liquid Glass UI** (Snell refraction, dispersion, `MIRROR` rim reflections, `L0–L4` 3-layer shadows, `FluidAxis` jelly physics, and `c^2.2` adaptive ink) across desktop and cross-platform languages.

> **Golden Rule Across Every Language**:
> 1. **Tier 1 (True GPU Liquid Glass)** — Whenever the framework exposes OpenGL/GLES/Vulkan/Metal/WebGL2/SkSL/Impeller fragment shaders, reuse `BLUR_FRAG` + `GLASS_V2_FRAG` from [optical-shader-glsl.md](./optical-shader-glsl.md) + [multi-layer-shadows.md](./multi-layer-shadows.md) directly (only syntax differs: GLSL 330 ↔ GLSL ES 300 ↔ SkSL ↔ WGSL/HLSL).
> 2. **Tier 2 (2D Toolkit Fallback)** — If a GUI toolkit (e.g., Tkinter, plain Swing, plain JavaFX `Node` without JOGL/LWJGL) cannot run custom backdrop fragment shaders, deliver **frosted blur + crisp `1.25px` dual-lobe Fresnel rim + inner grazing caustic + `L0–L4` 3-layer negative-spread cool shadows + `FluidAxis` + `c^2.2` adaptive ink**, and clearly tell the user that real-time curved Snell refraction requires a GPU canvas/shader host.

---

## 1. Framework Routing Matrix

| Language | Recommended Tier 1 (True GPU Shader) | Tier 2 (2D Canvas / Native Fallback) | Shader Dialect |
| --- | --- | --- | --- |
| **Python** | **PySide6 / PyQt6** (`QOpenGLWidget` / Qt Quick 6 `ShaderEffect` + `qsb`), **`moderngl` + `glfw`/`pygame`**, **Kivy** (`RenderContext` GLSL) | PySide6/PyQt6 `QPainter` + cached blur, CustomTkinter / Pillow offscreen blur | GLSL 330 / ES 300 / Qt 6 `qsb` (GLSL 440) |
| **C++** | **Dear ImGui** (`ImDrawList::AddCallback` inline Z-order GL3/Vulkan/DX11), **Qt 6 C++** (`QOpenGLWidget` / QML `ShaderEffect`), **SDL2/3 + OpenGL**, **Skia (`SkRuntimeEffect`)** | Qt `QPainter` + cached blur, Win32 DWM Acrylic/Mica | GLSL 330 / HLSL / SkSL / WGSL |
| **Java / Kotlin** | **Compose Multiplatform / Desktop** (Skiko `RuntimeEffect.makeForShader`), **LWJGL 3 / JOGL** (OpenGL 3.3 Core), **libGDX** | **JavaFX** (`GaussianBlur` + `DropShadow` + `Canvas` rim), **Swing** (`Graphics2D` + cached blur) | SkSL (Compose/Skiko) or GLSL 330 (LWJGL/JOGL) |
| **C# / .NET** | **Avalonia UI / MAUI** (`SkiaSharp.SKRuntimeEffect` SkSL), **Silk.NET / OpenTK** (OpenGL), **WinUI 3 + Win2D** (`PixelShaderEffect` HLSL) | WinUI 3 `DesktopAcrylicController` / `MicaController`, WPF `BlurEffect` + multi-drop shadows | SkSL / HLSL / GLSL 330 |
| **Flutter / Dart** | **Flutter 3.24+ Impeller** (`BackdropFilter(filter: ImageFilter.shader(shader))` + `FragmentProgram.fromAsset`) | `BackdropFilter(filter: ImageFilter.blur(...))` + custom `BoxShadow` L0–L4 + `CustomPainter` Fresnel rim | Flutter GLSL (`#include <flutter/runtime_effect.glsl>`) |
| **Rust** | **FemtoVG / Slint / wgpu / egui (`egui_glow`)** — direct inline Z-order `glBlitFramebuffer` / render pass | Software WCAG AAA fallback + OS `NSGlassEffectView` on macOS | GLSL 330 / ES 300 / WGSL |

---

## 2. Python (PySide6 / PyQt6 / `moderngl`)

### 2.1 Choosing the Python Path
- **Production Desktop Apps (Best)**: Use **PySide6 / PyQt6**.
  - For **Qt Quick 6 (QML)**: Compile `GLASS_V2_FRAG` (ported to Vulkan-style GLSL 440 with `layout(std140, binding=0) uniform buf`) via `pyside6-qsb` and attach it to `ShaderEffect` backed by `ShaderEffectSource` (works identically on D3D11, Metal, Vulkan, and OpenGL!).
  - For **Qt Widgets**: Subclass `QOpenGLWidget` (or embed an OpenGL viewport), run `BLUR_FRAG` + `GLASS_V2_FRAG` with `QOpenGLShaderProgram` on local `glBlitFramebuffer` sub-rects, and paint crisp Qt widgets/text on top via `QPainter(self)`!
  - For **Data/Creative Apps (`moderngl` / `PyOpenGL` / `pygame`)**: Load `BLUR_FRAG` and `GLASS_V2_FRAG` verbatim from [optical-shader-glsl.md](./optical-shader-glsl.md).

### 2.2 Reusable Python Core (`FluidAxis` + `16×10` Linear-sRGB Adaptive Ink + `L0–L4` Shadow Tokens)

Zero external dependencies beyond Python stdlib (`math`, `time`). Works identically with `PySide6` (`QImage` / `QTimer`), `Pillow`, `pygame`, or `moderngl`:

```python
from __future__ import annotations
import math
from dataclasses import dataclass

# L0-L4 cool slate-indigo (Light) / obsidian-navy (Dark) shadow tuples:
# Each layer is (offset_y, blur_radius, spread_inset, rgba_tuple)
SHADOW_TIERS_LIGHT = {
    "L0": (),
    "L1": ((1.0, 3.0, 0.5, (9, 19, 42, 0.068)), (4.0, 11.0, 2.5, (17, 32, 65, 0.082)), (8.0, 22.0, 5.0, (17, 32, 65, 0.055))),
    "L2": ((1.5, 4.0, 0.5, (9, 19, 42, 0.082)), (5.0, 14.0, 3.0, (17, 32, 65, 0.100)), (10.0, 26.0, 6.0, (17, 32, 65, 0.070))),
    "L3": ((1.5, 5.0, 0.5, (9, 19, 42, 0.097)), (8.0, 20.0, 4.0, (17, 32, 65, 0.122)), (15.0, 34.0, 8.0, (17, 32, 65, 0.090))),
    "L3+": ((2.0, 5.0, 0.5, (9, 19, 42, 0.108)), (9.0, 23.0, 4.5, (17, 32, 65, 0.136)), (18.0, 38.0, 9.0, (17, 32, 65, 0.102))),
    "L4": ((2.0, 6.0, 0.5, (9, 19, 42, 0.125)), (12.0, 29.0, 5.5, (17, 32, 65, 0.158)), (22.0, 46.0, 10.5, (17, 32, 65, 0.122))),
}
SHADOW_TIERS_DARK = {
    "L0": (),
    "L1": ((1.0, 3.0, 0.5, (0, 2, 6, 0.20)), (4.0, 11.0, 2.5, (2, 6, 15, 0.22)), (8.0, 22.0, 5.0, (2, 6, 15, 0.14))),
    "L2": ((1.5, 4.0, 0.5, (0, 2, 6, 0.23)), (5.0, 14.0, 3.0, (2, 6, 15, 0.26)), (10.0, 26.0, 6.0, (2, 6, 15, 0.17))),
    "L3": ((1.5, 5.0, 0.5, (0, 2, 6, 0.27)), (8.0, 20.0, 4.0, (2, 6, 15, 0.30)), (15.0, 34.0, 8.0, (2, 6, 15, 0.21))),
    "L3+": ((2.0, 5.0, 0.5, (0, 2, 6, 0.29)), (9.0, 23.0, 4.5, (2, 6, 15, 0.33)), (18.0, 38.0, 9.0, (2, 6, 15, 0.24))),
    "L4": ((2.0, 6.0, 0.5, (0, 2, 6, 0.33)), (12.0, 29.0, 5.5, (2, 6, 15, 0.38)), (22.0, 46.0, 10.5, (2, 6, 15, 0.28))),
}


def detect_glass_ink(
    rgba_bytes: bytes | memoryview,
    img_w: int,
    img_h: int,
    rect: tuple[int, int, int, int],
    *,
    opacity: float = 0.35,
    dark_theme: bool = False,
) -> str:
    """16x10 golden-ratio stratified linear-sRGB (c^2.2) ink detector (<0.1ms in pure Python).
    Returns 'light' (white text) or 'dark' (charcoal text).
    """
    tint = (19 / 255.0, 28 / 255.0, 43 / 255.0) if dark_theme else (242 / 255.0, 247 / 255.0, 255 / 255.0)
    a = max(0.0, min(1.0, opacity))
    ss = a * a * (3.0 - 2.0 * a)
    tint_mix = 0.5 * (a * 0.80 + ss * 0.86)
    if dark_theme:
        tint_mix = min(0.88, tint_mix + a * (1.0 - a) * 0.34)
    inv = 1.0 - tint_mix

    rx, ry, rw, rh = rect
    x0 = max(0, min(img_w - 1, rx))
    y0 = max(0, min(img_h - 1, ry))
    rw = max(1, min(img_w - x0, rw))
    rh = max(1, min(img_h - y0, rh))

    nx, ny = 16, 10
    sum_y, bright, n = 0.0, 0, 0
    for gy in range(ny):
        jx = max(0.05, min(0.95, (gy * 0.6180339 + 0.25) % 1.0))
        for gx in range(nx):
            jy = max(0.05, min(0.95, (gx * 0.3819660 + 0.25) % 1.0))
            px = min(img_w - 1, x0 + round(((gx + jx) / nx) * (rw - 1)))
            py = min(img_h - 1, y0 + round(((gy + jy) / ny) * (rh - 1)))
            idx = (py * img_w + px) * 4
            r = (rgba_bytes[idx] / 255.0) * inv + tint[0] * tint_mix
            g = (rgba_bytes[idx + 1] / 255.0) * inv + tint[1] * tint_mix
            b = (rgba_bytes[idx + 2] / 255.0) * inv + tint[2] * tint_mix
            y = 0.2126 * (r ** 2.2) + 0.7152 * (g ** 2.2) + 0.0722 * (b ** 2.2)
            sum_y += y
            if y > 0.18:
                bright += 1
            n += 1
    mean_y = sum_y / max(1, n)
    bright_frac = bright / max(1, n)
    return "dark" if (mean_y >= 0.235 and bright_frac >= 0.55) else "light"


@dataclass
class FluidAxis:
    """Two-endpoint coupled jelly capsule physics. Returns False from step(dt) at rest (0% idle CPU)."""
    center: float
    rest_len: float
    rest_cross: float
    hold_cross: float
    min_pos: float
    max_pos: float

    def __post_init__(self) -> None:
        self.lo = self.center - self.rest_len * 0.5
        self.hi = self.center + self.rest_len * 0.5
        self.v_lo = 0.0
        self.v_hi = 0.0
        self.cross = self.rest_cross
        self.v_cross = 0.0
        self.target = self.center
        self.holding = False
        self.morph = 0.0

    def move_to(self, pos: float, holding: bool = True) -> None:
        self.holding = holding
        self.target = max(self.min_pos, min(self.max_pos, pos))

    def release_to(self, dest: float) -> None:
        self.holding = False
        self.target = max(self.min_pos, min(self.max_pos, dest))

    def step(self, dt: float) -> bool:
        dt = max(0.001, min(0.033, dt))
        mid = 0.5 * (self.lo + self.hi)
        direction = 1.0 if self.target >= mid else -1.0
        t_lo = self.target - self.rest_len * 0.5
        t_hi = self.target + self.rest_len * 0.5
        k_lo, d_lo = (420.0, 32.0) if direction < 0 else (210.0, 20.0)
        k_hi, d_hi = (420.0, 32.0) if direction > 0 else (210.0, 20.0)
        self.v_lo += ((t_lo - self.lo) * k_lo - self.v_lo * d_lo) * dt
        self.v_hi += ((t_hi - self.hi) * k_hi - self.v_hi * d_hi) * dt
        self.lo += self.v_lo * dt
        self.hi += self.v_hi * dt
        stretch = (self.hi - self.lo) / max(self.rest_len, 1.0)
        want_cross = (self.hold_cross if self.holding else self.rest_cross) * max(
            0.86, min(1.14, 1.0 / math.sqrt(max(0.75, stretch)))
        )
        self.v_cross += ((want_cross - self.cross) * 260.0 - self.v_cross * 20.0) * dt
        self.cross += self.v_cross * dt
        self.morph = min(1.0, self.morph + dt / 0.095) if self.holding else max(0.0, self.morph - dt / 0.225)
        if (
            not self.holding
            and self.morph <= 0.001
            and abs(t_lo - self.lo) < 0.15
            and abs(t_hi - self.hi) < 0.15
            and abs(self.v_lo) < 1.5
            and abs(self.v_hi) < 1.5
        ):
            self.lo, self.hi, self.cross, self.morph = t_lo, t_hi, self.rest_cross, 0.0
            self.v_lo = self.v_hi = self.v_cross = 0.0
            return False  # Stop QTimer / animation loop!
        return True
```

> **PySide6 / PyQt6 Tip**: Never call `grabFramebuffer()` on scroll/idle! Cache a downsampled `160×100` `QImage` of the wallpaper whenever the wallpaper changes (`QImage.Format.Format_RGBA8888`), pass `img.constBits()` into `detect_glass_ink()`, and **stop your `QTimer` immediately** when `FluidAxis.step(dt)` returns `False`.

---

## 3. C++ (Dear ImGui / Qt 6 C++ / SDL + OpenGL / Skia)

### 3.1 Dear ImGui Inline Z-Order GPU Glass (`ImDrawList::AddCallback`)
Dear ImGui maps **1-to-1** onto PortCanvas's inline Z-order architecture because `ImDrawList::AddCallback` executes right inside the active OpenGL/Vulkan/DX11 render pass at the exact window/card Z-order:

```cpp
struct LiquidGlassCmd {
    float cx, cy, w, h, corner_radius;
    float opacity = 0.35f;
    float shadow_elevation = 1.0f; // 0=L0, 1.0=L1, 1.6=L2, 2.4=L3, 2.95=L3+, 3.8=L4
    float shadow_pad = 24.0f;      // 24 (L1), 32 (L3), 36 (L3+), 56 (L4)
    float press_boost = 1.0f;
    float clarity_morph = 0.0f;
    float pointer_lx = 0.0f, pointer_ly = 0.0f; // local pointer offset for cursorLight
    float hover_light = 0.0f, press_glow = 0.0f;
    bool  dark_theme = false;
};

// Inside ImGui frame, before drawing panel widgets:
//   ImDrawList* dl = ImGui::GetWindowDrawList();
//   dl->AddCallback(RenderLiquidGlassCallback, &cmd_pool[idx]);
//   dl->AddCallback(ImDrawCallback_ResetRenderState, nullptr);
// Inside RenderLiquidGlassCallback(const ImDrawList*, const ImDrawCmd* pcmd):
//   1. Cap backdrop capture pad to clamp(cmd.shadow_pad, 18.f, 28.f) — NEVER 56px!
//   2. glBlitFramebuffer(active_fbo -> capture_fbo) for ONLY the local padded sub-rect.
//   3. Run 3-pass Dual-Kawase blur (capped <= 640px long edge) if opacity > 0.005 && cm < 0.96.
//   4. Bind GLASS_V2_FRAG (from optical-shader-glsl.md + Section 3.5 Living Glass optics)
//      over the expanded draw viewport (+shadow_pad), premultiplied blend (GL_ONE, GL_ONE_MINUS_SRC_ALPHA).
```

### 3.2 Header-Only C++17 `FluidAxis` & `evalAdaptiveDarkDeterministic`

```cpp
#pragma once
#include <algorithm>
#include <cmath>
#include <cstdint>

struct FluidAxis {
    float rest_len, rest_cross, hold_cross, min_pos, max_pos;
    float lo, hi, v_lo = 0.f, v_hi = 0.f;
    float cross, v_cross = 0.f;
    float target, morph = 0.f;
    bool  holding = false;

    FluidAxis(float center, float rlen, float rcross, float hcross, float lo_lim, float hi_lim)
        : rest_len(rlen), rest_cross(rcross), hold_cross(hcross), min_pos(lo_lim), max_pos(hi_lim),
          lo(center - rlen * 0.5f), hi(center + rlen * 0.5f), cross(rcross), target(center) {}

    void moveTo(float pos, bool is_holding = true) {
        holding = is_holding;
        target = std::clamp(pos, min_pos, max_pos);
    }
    void releaseTo(float dest) {
        holding = false;
        target = std::clamp(dest, min_pos, max_pos);
    }
    // Returns false when completely settled -> caller stops frame timer (0.0% idle CPU/GPU!).
    bool step(float dt) {
        dt = std::clamp(dt, 0.001f, 0.033f);
        const float dir = (target >= 0.5f * (lo + hi)) ? 1.f : -1.f;
        const float t_lo = target - rest_len * 0.5f;
        const float t_hi = target + rest_len * 0.5f;
        const float k_lo = (dir < 0.f) ? 420.f : 210.f, d_lo = (dir < 0.f) ? 32.f : 20.f;
        const float k_hi = (dir > 0.f) ? 420.f : 210.f, d_hi = (dir > 0.f) ? 32.f : 20.f;
        v_lo += ((t_lo - lo) * k_lo - v_lo * d_lo) * dt;
        v_hi += ((t_hi - hi) * k_hi - v_hi * d_hi) * dt;
        lo += v_lo * dt; hi += v_hi * dt;
        const float stretch = (hi - lo) / std::max(rest_len, 1.f);
        const float want_cross = (holding ? hold_cross : rest_cross)
            * std::clamp(1.f / std::sqrt(std::max(0.75f, stretch)), 0.86f, 1.14f);
        v_cross += ((want_cross - cross) * 260.f - v_cross * 20.f) * dt;
        cross += v_cross * dt;
        morph = holding ? std::min(1.f, morph + dt / 0.095f) : std::max(0.f, morph - dt / 0.225f);
        if (!holding && morph <= 0.001f
            && std::fabs(t_lo - lo) < 0.15f && std::fabs(t_hi - hi) < 0.15f
            && std::fabs(v_lo) < 1.5f && std::fabs(v_hi) < 1.5f) {
            lo = t_lo; hi = t_hi; cross = rest_cross; morph = 0.f;
            v_lo = v_hi = v_cross = 0.f;
            return false;
        }
        return true;
    }
};

// Returns true -> white ink, false -> charcoal ink (deterministic for explicit UI changes).
inline bool evalAdaptiveDarkDeterministic(float mean_linear_y, float bright_frac) {
    return !(mean_linear_y >= 0.235f && bright_frac >= 0.55f);
}
```

> **Qt 6 C++ / QML Note**: Compile `GLASS_V2_FRAG` (Vulkan GLSL 440) with `qsb --glsl "100 es,120,150" --hlsl 50 --msl 12` so Qt RHI runs natively on Direct3D 11, Metal, Vulkan, and OpenGL. Keep `ShaderEffectSource.live: false` for static wallpapers and call `scheduleUpdate()` only on wallpaper/resize changes (matches PortCanvas's Slot 1 cache!).

---

## 4. Java & Kotlin (Compose Multiplatform / LWJGL / JavaFX / Swing)

### 4.1 Choosing the JVM Path
- **True GPU Refraction + Dispersion (Tier 1)**:
  - **Compose Multiplatform Desktop (Kotlin/Java + Skiko)**: Compile `GLASS_V2_FRAG` as SkSL (`org.jetbrains.skia.RuntimeEffect.makeForShader(sksl)`) and bind via `ImageFilter.makeRuntimeShader(...)` on `Modifier.graphicsLayer { renderEffect = ... }` — runs natively on GPU across Windows (D3D/OpenGL), macOS (Metal), and Linux!
  - **LWJGL 3 / JOGL**: Runs `BLUR_FRAG` and `GLASS_V2_FRAG` directly on OpenGL 3.3 Core (`GL30.glBlitFramebuffer`).
- **JavaFX & Swing (Tier 2 2D Fallback)**:
  - JavaFX `Node` and Swing `JComponent` do not support arbitrary GLSL backdrop shaders without embedding a GL surface. Use a cached downsampled blurred backdrop + `1.25px` dual-lobe Fresnel gradient stroke + 3-layer cool-tinted shadows + `FluidAxis` + `detectGlassInk` below, and never clip outer shadows with a tight parent clip!

### 4.2 Reusable Java `detectGlassInk` & `FluidAxis` (Zero Dependencies, Java 17+)

```java
import java.awt.image.BufferedImage;

public final class LiquidGlassCore {
    /** 16x10 golden-ratio linear-sRGB (c^2.2) ink detector. Returns true for white ink, false for charcoal. */
    public static boolean detectDarkInkNeeded(
            BufferedImage cache, int rx, int ry, int rw, int rh, double opacity, boolean darkTheme) {
        double a = Math.max(0.0, Math.min(1.0, opacity));
        double ss = a * a * (3.0 - 2.0 * a);
        double tintMix = 0.5 * (a * 0.80 + ss * 0.86);
        if (darkTheme) tintMix = Math.min(0.88, tintMix + a * (1.0 - a) * 0.34);
        double inv = 1.0 - tintMix;
        double tr = (darkTheme ? 19 : 242) / 255.0;
        double tg = (darkTheme ? 28 : 247) / 255.0;
        double tb = (darkTheme ? 43 : 255) / 255.0;

        int w = cache.getWidth(), h = cache.getHeight();
        int x0 = Math.max(0, Math.min(w - 1, rx));
        int y0 = Math.max(0, Math.min(h - 1, ry));
        int cw = Math.max(1, Math.min(w - x0, rw));
        int ch = Math.max(1, Math.min(h - y0, rh));

        double sumY = 0.0;
        int bright = 0, n = 0;
        for (int gy = 0; gy < 10; gy++) {
            double jx = Math.max(0.05, Math.min(0.95, (gy * 0.6180339 + 0.25) % 1.0));
            for (int gx = 0; gx < 16; gx++) {
                double jy = Math.max(0.05, Math.min(0.95, (gx * 0.3819660 + 0.25) % 1.0));
                int px = Math.min(w - 1, x0 + (int) Math.round(((gx + jx) / 16.0) * (cw - 1)));
                int py = Math.min(h - 1, y0 + (int) Math.round(((gy + jy) / 10.0) * (ch - 1)));
                int argb = cache.getRGB(px, py);
                double r = (((argb >> 16) & 0xFF) / 255.0) * inv + tr * tintMix;
                double g = (((argb >> 8) & 0xFF) / 255.0) * inv + tg * tintMix;
                double b = ((argb & 0xFF) / 255.0) * inv + tb * tintMix;
                double y = 0.2126 * Math.pow(r, 2.2) + 0.7152 * Math.pow(g, 2.2) + 0.0722 * Math.pow(b, 2.2);
                sumY += y;
                if (y > 0.18) bright++;
                n++;
            }
        }
        double meanY = sumY / Math.max(1, n);
        double brightFrac = (double) bright / Math.max(1, n);
        // true => white foreground text; false => charcoal foreground text
        return !(meanY >= 0.235 && brightFrac >= 0.55);
    }

    public static final class FluidAxis {
        public final double restLen, restCross, holdCross, minPos, maxPos;
        public double lo, hi, vLo, vHi, cross, vCross, target, morph;
        public boolean holding;

        public FluidAxis(double center, double restLen, double restCross, double holdCross, double minPos, double maxPos) {
            this.restLen = restLen; this.restCross = restCross; this.holdCross = holdCross;
            this.minPos = minPos; this.maxPos = maxPos;
            this.lo = center - restLen * 0.5; this.hi = center + restLen * 0.5;
            this.cross = restCross; this.target = center;
        }
        public void moveTo(double pos, boolean holding) {
            this.holding = holding;
            this.target = Math.max(minPos, Math.min(maxPos, pos));
        }
        public void releaseTo(double dest) {
            this.holding = false;
            this.target = Math.max(minPos, Math.min(maxPos, dest));
        }
        /** Returns false at rest -> stop Swing Timer / JavaFX AnimationTimer for 0% idle CPU. */
        public boolean step(double dt) {
            dt = Math.max(0.001, Math.min(0.033, dt));
            double dir = target >= 0.5 * (lo + hi) ? 1.0 : -1.0;
            double tLo = target - restLen * 0.5, tHi = target + restLen * 0.5;
            double kLo = dir < 0 ? 420.0 : 210.0, dLo = dir < 0 ? 32.0 : 20.0;
            double kHi = dir > 0 ? 420.0 : 210.0, dHi = dir > 0 ? 32.0 : 20.0;
            vLo += ((tLo - lo) * kLo - vLo * dLo) * dt;
            vHi += ((tHi - hi) * kHi - vHi * dHi) * dt;
            lo += vLo * dt; hi += vHi * dt;
            double stretch = (hi - lo) / Math.max(restLen, 1.0);
            double wantCross = (holding ? holdCross : restCross)
                * Math.max(0.86, Math.min(1.14, 1.0 / Math.sqrt(Math.max(0.75, stretch))));
            vCross += ((wantCross - cross) * 260.0 - vCross * 20.0) * dt;
            cross += vCross * dt;
            morph = holding ? Math.min(1.0, morph + dt / 0.095) : Math.max(0.0, morph - dt / 0.225);
            if (!holding && morph <= 0.001 && Math.abs(tLo - lo) < 0.15 && Math.abs(tHi - hi) < 0.15
                    && Math.abs(vLo) < 1.5 && Math.abs(vHi) < 1.5) {
                lo = tLo; hi = tHi; cross = restCross; morph = 0.0;
                vLo = vHi = vCross = 0.0;
                return false;
            }
            return true;
        }
    }
}
```

> **Swing / JavaFX Performance Tip**: Downsample the wallpaper once to a `160×100` `BufferedImage` / `WritableImage` for `detectDarkInkNeeded()`. For 3-layer shadows in JavaFX, chain 3 `DropShadow` effects (cool slate `#0A162C` on Light, `#020610` on Dark) with `setSpread()` / inset inner bounds — never a single pure-black drop shadow!

---

## 5. Quick Porting Notes for C# (.NET) & Flutter (Dart)

- **C# · Avalonia UI / MAUI (`SkiaSharp`)**:
  - Port `GLASS_V2_FRAG` to **SkSL** (`half4 main(float2 fragCoord)` using `uniform shader source; uniform shader blurred;`), compile once via `SKRuntimeEffect.CreateShader(sksl, out var err)`, and execute inside a custom `ICustomDrawOperation` (Avalonia) or `SKCanvasView` (`OnPaintSurface`).
  - For **WinUI 3 / Win2D**: Pair `DesktopAcrylicController` (for OS-level transparency) or compile `GLASS_V2_FRAG` to HLSL SM 5.0 (`dxc` / `fxc`) and bind to `CanvasControl` via `PixelShaderEffect`.
- **Flutter / Dart (Impeller)**:
  - Flutter 3.24+ natively supports `BackdropFilter(filter: ui.ImageFilter.shader(shader))` on Impeller! Declare `#include <flutter/runtime_effect.glsl>`, `uniform sampler2D uTexture;` (the live backdrop captured automatically by Impeller!), evaluate the exact `sdGlass` + Snell bevel + `MIRROR` + RGB dispersion + 1.25px Fresnel rim directly in the fragment shader, and pair with 3 `BoxShadow` entries using negative `spreadRadius` (`-0.5`, `-2.5`, `-5.0` for `L1` up to `-0.5`, `-5.5`, `-10.5` for `L4`) from [multi-layer-shadows.md](./multi-layer-shadows.md).
- **GLSL → SkSL / WGSL / HLSL Quick Translation Map**:
  - `texture(src, uv)` → `src.eval(uv * size)` (SkSL) / `textureSample(src, samp, uv)` (WGSL) / `src.Sample(samp, uv)` (HLSL)
  - `mix(a, b, t)` → `mix` (GLSL/SkSL/WGSL) / `lerp` (HLSL)
  - `fract(x)` → `fract` (GLSL/SkSL/WGSL) / `frac` (HLSL)
  - `gl_FragCoord.xy` → `fragCoord` (SkSL) / `@builtin(position) pos.xy` (WGSL) / `SV_Position.xy` (HLSL) — remember to check whether Y points **up** (OpenGL) or **down** (SkSL/WGSL/HLSL/Metal/Impeller) before flipping `refract_px.y`!
