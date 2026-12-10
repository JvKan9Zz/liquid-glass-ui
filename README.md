# Liquid Glass UI — Agent Skill

[中文](./README.md) | [English](./README.en.md)

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-liquid--glass--ui-2563eb?style=flat-square)](./SKILL.md)
[![Version](https://img.shields.io/badge/Version-v1.3.1-0ea5e9?style=flat-square)](./SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-0f172a?style=flat-square)](./LICENSE)
[![Languages](https://img.shields.io/badge/Languages-Rust%20%7C%20C%2B%2B%20%7C%20Python%20%7C%20Java%20%7C%20C%23%20%7C%20Flutter%20%7C%20Web-0284c7?style=flat-square)](#多语言与跨平台支持矩阵)

一套源自 [PortCanvas](https://github.com/JvKan9Zz/PortCanvas) 15 轮实窗光学调优、核显性能剖析、Web 实机像素/帧率基准验证，并融合 [`bilalgursen/liquid-glass`](https://github.com/bilalgursen/liquid-glass) 活体玻璃光学与微交互灵感的 **Apple 风格液态玻璃 UI（Liquid Glass UI）与 `L0–L4` 三光路多层阴影** 跨语言 Agent Skill。

装上这份 Skill 后，你的 AI 编程助手（Antigravity / Claude Code / Codex / Cursor 等）在 **Web、Python、C++、Java/Kotlin、C#、Flutter、Rust、macOS** 下构建界面时，不再只生成平面的“普通毛玻璃（`blur()`）”，而是按平台能力直接落地**真 3D Snell 边缘弯曲折射、亚笔画级棱镜色散（$\le 1.5\text{px}$）、邻近彩边反射（`MIRROR`）、光标联动高光（`cursorLight`/`GLOW`）、`L0–L4` 负扩散三层阴影、`FluidAxis` 果冻胶囊与按钮拉拽（`PULL`）物理、以及线性亮度自适应字色**。

---

## 核心特性

1. **拒绝平面毛玻璃：真 3D Snell 边缘折射 + 亚笔画级棱镜色散**
   - **原生 GPU / 跨语言着色器（GLSL 330 / ES 300 / SkSL / WGSL / HLSL / Impeller）**：Z 序就地帧缓冲捕获 + Dual-Kawase 640px 封顶模糊金字塔 + 85% 平坦内区预 SDF 极速早退 + 零均值色散穿透。
   - **活体玻璃边缘光学（`v1.1.0` 新增）**：复用外围已捕获的 `blurred` 显存带实现零额外 FBO 的 **`MIRROR` 邻近元素彩光倒影**、鼠标悬停偏转高光（**`cursorLight`**）与点击内焦散光晕（**`GLOW`**）、浅色柔光彩霜高饱和曲线、以及相邻工具栏胶囊 **`COHESION` SDF 液滴融合桥接**。
   - **Web / HTML / CSS（`v1.3.1` 默认即旗舰，实测 `277 fps` 滚动 + `0.0%` 空闲）**：
     - **默认直接交付复制即跑的零依赖共享 WebGL2 旗舰引擎**（`createSharedWebGL2CardEngine().mountCard(el)` 覆盖卡片/面板/按钮/Dock/手风琴/吐司与 Tabs 透镜，硬件 Mipmap 连续中心→边缘渐变模糊、零分层、零嵌套 `backdrop-filter` 灰黑块、`MIRROR` 彩边倒影、`1.48×` 发光彩霜；一行调用 `mountWebGL2Control` 生成零暗框 3D 宝石水滴 `Switch`/`Checkbox`；`ensureGooeyAdhesionFilter()` / SDF `melt()` 实现 `ActionButton`/`BUD` 真实水滴粘连，跨 **Chrome / Edge / Safari / Firefox** 一致）；
     - 浮层（`Menu`/`Popover`/`Dialog`）与动态 DOM 控件配套 Chromium 单流零分层 SVG（`σ=4.2` + `mountMicroLens`，严禁父子嵌套 `backdrop-filter`）；
     - `SKILL.md` 置顶 **7 条防平庸/防丑硬红线**（严禁纯 CSS `blur(1.6px)` 假开关、严禁嵌套 `backdrop-filter` 灰黑 Tabs 透镜与 Switch 暗框、严禁卡片/滑块光标跟随手电筒光斑、严禁厚乳白 `L0` 盒盖死玻璃、强制 `Slide to Confirm` 全包裹填充条 `width = thumbRightX + pad` 与 `thumbRightX + 4px` 提示字遮罩）+ 交付前自动代码自检闸门，一句简单提示词即可稳定出精品。
2. **多语言开箱即用（`v1.1.0` 新增 [`cross-language-bindings.md`](./references/cross-language-bindings.md)）**
   - 覆盖 **Python（PySide6/PyQt6/`moderngl`）、C++（Dear ImGui / Qt 6 / SDL / Skia）、Java & Kotlin（Compose Skiko / LWJGL / JavaFX / Swing）、C#（Avalonia / SkiaSharp / WinUI 3）、Flutter（Impeller `ImageFilter.shader`）、Rust（Slint / FemtoVG / wgpu）、macOS 原生 `NSGlassEffectView` 与 Web**，内置无第三方依赖的 Python / C++17 / Java / JS `FluidAxis` 物理与 `16×10` 线性亮度字色检测源码。
3. **连续平滑 `0% → 100%` 光学曲线与主题/字色彻底解耦**
   - `0%` 晶透无白雾、`0% → 72%` 平滑磨砂、`100%` 发光彩霜；深色模式中段自动补偿感知伽马，二级弹窗/菜单/吐司锁定 50% 可读护栏；主题底色与按区域独立计算的线性亮度字色（$Y = c^{2.2}$）彻底分离，滚动全程零 GPU 回读卡顿。
4. **默认 `L0–L4` 五级三光路多层阴影体系 + `8/12/16px` 间距语法**
   - **Contact AO + 负扩散 Directional Key + 长尾 Atmospheric Ambient**，冷调石板靛蓝 / 黑曜石藏青影色，精准配合 `12px` 卡片缝隙清爽无脏溢。
5. **全套液态组件交互状态机与解析式阻尼弹簧（`v1.2.0` 新增 [`component-choreography.md`](./references/component-choreography.md)）**
   - 内置精确闭式解析阻尼弹簧求解器 `stepSpring(ω, ζ)` 与 `rubberBand`、全套组件 `SPRINGS` 预设与工程工作台推荐的 `QUICK` 快节拍；
   - 完整覆盖 **`Checkbox`**（1.2× 外延清透玻璃帽 + 弹簧同步勾线）、**`Switch`**（按住/滑动期间自动 1.55× 晶透透镜化 + 轻甩惯性判定）、**`Slider` / `Tabs`**（静止零开销平面胶囊 → 移动态清透透镜 + 落位微闪）、**`Button`**（`PULL` 阻尼拉拽 + `COHESION` 融滴导光）、**`Action Button`**（`BUD` 多水滴错峰萌芽）、**`Menu` / `Dropdown` / `Popover`**（不对称液态倾倒 / `GOOEY` 液颈拉断 / 多弹簧 `MORPH`）、**`Dialog`**（居中 0.92→1.0 弹簧弹出 + 焦点陷阱 + `Cmd+.` / 首帧防黑闪）、**`Toast` / `Accordion` / `Slide to Confirm` / `Date Reel` / `Sweep`**，所有动画静止自动归零至 **0.0% 空闲 CPU/GPU**。

---

## 快速安装

本仓库将 `SKILL.md` 与 `references/` 置于根目录，可直接通过 CLI 或 `git clone` 一步安装：

### 方式 1：使用 `skills` CLI（支持主流 Agent 一键安装）

```bash
npx skills add JvKan9Zz/liquid-glass-ui
```

### 方式 2：Antigravity（全局生效）

```bash
git clone https://github.com/JvKan9Zz/liquid-glass-ui.git ~/.gemini/config/skills/liquid-glass-ui
```

> Windows（PowerShell / Git Bash）：
> ```bash
> git clone https://github.com/JvKan9Zz/liquid-glass-ui.git "$HOME/.gemini/config/skills/liquid-glass-ui"
> ```

### 方式 3：项目级共享（Antigravity / Codex / Cursor）

```bash
git clone https://github.com/JvKan9Zz/liquid-glass-ui.git .agents/skills/liquid-glass-ui
```

### 方式 4：Claude Code

```bash
git clone https://github.com/JvKan9Zz/liquid-glass-ui.git .claude/skills/liquid-glass-ui
# 或安装到用户全局：
git clone https://github.com/JvKan9Zz/liquid-glass-ui.git ~/.claude/skills/liquid-glass-ui
```

---

## 使用示例提示词

- **Web**：*「使用 `liquid-glass-ui` 给我做一个带零分层 Snell 折射、亚笔画微色散、L0–L4 多层阴影和果冻导航栏的 Web 控制台。」*
- **Python**：*「按 `liquid-glass-ui` 用 PySide6 + QOpenGLWidget 给我做一个支持深浅主题与自适应字色的液态玻璃仪表盘。」*
- **C++**：*「参考 `liquid-glass-ui` 的 `cross-language-bindings.md`，给我的 Dear ImGui OpenGL3 面板加上就地 Z 序液态玻璃、MIRROR 彩边倒影和三光路阴影。」*
- **Java / Kotlin**：*「按 `liquid-glass-ui` 在 Compose Desktop（Skiko SkSL）或 JavaFX 里实现液态玻璃卡片与 L0–L4 阴影层级。」*

---

## 多语言与跨平台支持矩阵

| 语言 / 平台 | Tier 1 真 GPU 折射+色散路线 | Tier 2 2D 工具包优雅回退 |
| --- | --- | --- |
| **Rust** | FemtoVG / Slint / wgpu / egui（就地 `glBlitFramebuffer` + Dual-Kawase + `GLASS_V2_FRAG`） | WCAG AAA 实底高对比回退 |
| **C++** | Dear ImGui（`ImDrawList::AddCallback`）/ Qt 6（`QOpenGLWidget` / QML `ShaderEffect`）/ SDL+GL / Skia `SkRuntimeEffect` | Qt `QPainter` 缓存模糊 + 3 层阴影 + C++17 `FluidAxis` |
| **Python** | PySide6 / PyQt6（`QOpenGLWidget` / Qt Quick 6 `ShaderEffect` + `qsb`）/ `moderngl` + `glfw` | PySide6 `QPainter` / CustomTkinter 缓存模糊 + Python `FluidAxis` & 自适应字色 |
| **Java / Kotlin** | Compose Multiplatform Desktop（Skiko `RuntimeEffect` SkSL）/ LWJGL 3 / JOGL | JavaFX（`DropShadow` 三层链 + 缓存模糊）/ Swing `Graphics2D` + Java `FluidAxis` |
| **C# / .NET** | Avalonia UI / MAUI（`SkiaSharp.SKRuntimeEffect`）/ Silk.NET / WinUI 3 + Win2D HLSL | WinUI 3 `DesktopAcrylicController` / WPF 多层阴影 |
| **Flutter / Dart** | Flutter 3.24+ Impeller（`BackdropFilter(filter: ImageFilter.shader(...))`） | `ImageFilter.blur` + 负扩散 `BoxShadow` L0–L4 |
| **macOS 13–26+** | 系统原生 `NSGlassEffectView` / `NSVisualEffectView`（Plan B） | 自动遵循系统 `Reduce Transparency` 策略 |
| **Web（HTML/CSS/JS/React）** | Chrome/Edge/Electron：单流零分层 SVG `<filter>`；全浏览器（含 Safari/Firefox）：单共享 WebGL2 上下文 | Safari/Firefox 纯 DOM 自动回退 CSS `blur()` + 内焦散 + 1.25px Fresnel 边 + L0–L4 阴影 |

---

## 目录结构（渐进式按需加载）

| 文件 | 说明 |
| --- | --- |
| [`SKILL.md`](./SKILL.md) | 主控规范：多语言/平台决策矩阵、核心光学与活体玻璃法则、`L0–L4` 阴影总表与 5 步实施工作流 |
| [`references/cross-language-bindings.md`](./references/cross-language-bindings.md) | **多语言实战指南（Python / C++ / Java & Kotlin / C# / Flutter）**：框架路由、Shader 方言映射与零依赖 `FluidAxis` / 线性亮度字色检测源码 |
| [`references/optical-shader-glsl.md`](./references/optical-shader-glsl.md) | 生产级 GLSL 330 / ES 300 光学管线：Dual-Kawase 模糊、85% 内区早退、Snell 折射、**`MIRROR` 彩边倒影、`cursorLight`/`GLOW`、`COHESION` 液滴融合** |
| [`references/web-html-css.md`](./references/web-html-css.md) | Web 全套代码：深浅主题 × 独立字色变量、**零分层 60fps 单流 SVG 引擎（$\le 1.5\text{px}$ 亚笔画微色散）**、`160×100` 缓存字色检测与 **跨浏览器共享 WebGL2 架构** |
| [`references/multi-layer-shadows.md`](./references/multi-layer-shadows.md) | 三光路解析式高斯 CDF 多层阴影数学、精确预乘合成、小控件尺寸保护与纯 CSS `L0–L4` 变量 |
| [`references/component-choreography.md`](./references/component-choreography.md) | **全套组件交互与动效规范（`v1.2.0` 新增）**：解析式 `stepSpring(ω, ζ)`、`QUICK` 节拍，以及 `Checkbox` / `Switch` / `Slider` / `Tabs` / `Button` / `Action Button (BUD)` / `Menu` / `Dropdown (GOOEY)` / `Popover (MORPH)` / `Dialog` / `Toast` / `Accordion` / `Slide to Confirm` / `Date Reel` / `Sweep` 完整状态机 |
| [`references/interaction-and-adaptive-ink.md`](./references/interaction-and-adaptive-ink.md) | iOS 26/27 弹性按压、`FluidAxis` 果冻胶囊、`8/12/16px` 布局节奏与线性亮度自适应字色 |
| [`references/pitfalls-and-qa-checklist.md`](./references/pitfalls-and-qa-checklist.md) | 15 条生产实战深坑复盘 + 11 项强制视觉/折射/性能 QA 验收清单 |

---

## 致谢与许可

- 核心 GPU 管线、三光路阴影与核显优化提炼自桌面工作台项目 [**PortCanvas**](https://github.com/JvKan9Zz/PortCanvas)。
- `v1.1.0` 活体玻璃边缘光学（`MIRROR`、`cursorLight`/`GLOW`、`COHESION`）、按钮拉拽（`PULL`）及单共享 WebGL2 架构思路借鉴学习自开源项目 [**bilalgursen/liquid-glass**](https://github.com/bilalgursen/liquid-glass)（MIT）。
- 基于 [MIT License](./LICENSE) 开源，欢迎自由使用、二次定制与贡献改进。
