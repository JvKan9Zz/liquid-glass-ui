# Liquid Glass UI — Agent Skill

[中文](./README.md) | [English](./README.en.md)

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-liquid--glass--ui-2563eb?style=flat-square)](./SKILL.md)
[![Version](https://img.shields.io/badge/Version-v2.3.0-0ea5e9?style=flat-square)](./SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-0f172a?style=flat-square)](./LICENSE)
[![Languages](https://img.shields.io/badge/Languages-Rust%20%7C%20C%2B%2B%20%7C%20Python%20%7C%20Java%20%7C%20C%23%20%7C%20Flutter%20%7C%20Web-0284c7?style=flat-square)](#多语言与跨平台支持矩阵)

从 [PortCanvas](https://github.com/JvKan9Zz/PortCanvas) 提炼的跨平台 Agent Skill，用于设计、实现和验收液态玻璃界面。

## v2.3.0 核心升级

- [22 项组件与动效](references/component-recipes.md) 逐一说明折射对象、运动几何、交互状态和恢复条件，标明已提供的帮助函数与需宿主组合的能力。
- [Web 接入](references/web-html-css.md) 直接使用独立源码资产 [glass.mjs](assets/glass.mjs) 和 [glass.css](assets/glass.css)（安装时请完整保留 `assets/`）。独立卡片采用连续曲面折射、统一着色、低不透明度棱镜色散与远投影；密集工作台使用 `workbench` 紧凑阴影；弹层统一使用固定 50% 材质档（`{ mode: "card", opacity: 0.50 }`）、`popupHandoff` 收起交接与 Dialog 整面同步退场。
- 跨平台语义对齐：暗色模式采用独立三阶色盘（`#121418` / `#1B1E24` / `#252931`），原生 GPU 管线保留 640px Dual-Kawase、平坦内区早退、就地 Z 序抓帧与 macOS 原生材质路线；Web 使用径向采样近似，性能与视觉验收均以目标平台实测为准。

## 快速安装

本仓库将 `SKILL.md`、`assets/` 与 `references/` 置于根目录，可直接通过 CLI 或 `git clone` 一步安装：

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

- **Web** · 用 liquid-glass-ui 做一张可拖动的液态玻璃音量卡片，带音量滑块和静音开关。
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
| **Web** | Shared WebGL2 · card / workbench / menu | SVG · CSS · native HTML |

---

## 目录结构（渐进式按需加载）

| 文件 | 说明 |
| --- | --- |
| [`SKILL.md`](./SKILL.md) | 任务入口、平台选择与验收原则 |
| [`assets/glass.mjs`](./assets/glass.mjs) & [`assets/glass.css`](./assets/glass.css) | **Web 端源码事实基准**：共享 WebGL2 光学引擎（`card` / `workbench` / `menu`）、3D 控件、`FluidAxis`、`popupHandoff`、`createDomBackdropSnapper` 与深浅主题 CSS 变量 |
| [`references/component-recipes.md`](./references/component-recipes.md) | **22 项组件配方速查**：逐一定义折射对象、运动几何、交互状态、恢复条件与本地导出覆盖度 |
| [`references/web-html-css.md`](./references/web-html-css.md) | Web 端集成指南、档位选择、`popupHandoff`、胶囊几何与回退策略 |
| [`references/cross-language-bindings.md`](./references/cross-language-bindings.md) | **多语言迁移指南（Rust / C++ / Python / Java & Kotlin / C# / Flutter）**：框架路由、Shader 方言映射与零依赖 `FluidAxis` / `stepSpring` / 线性亮度自适应字色示例 |
| [`references/optical-shader-glsl.md`](./references/optical-shader-glsl.md) | 原生 GPU 光学管线（GLSL 330 / ES 300）：640px Dual-Kawase 模糊、平坦内区早退、Snell 折射、掠射唇边 `MIRROR`、`card`/`workbench` 分档与性能边界 |
| [`references/multi-layer-shadows.md`](./references/multi-layer-shadows.md) | 三光路解析式高斯 CDF 多层阴影数学、精确预乘合成、小控件尺寸保护与纯 CSS `L0–L4` 变量 |
| [`references/component-choreography.md`](./references/component-choreography.md) | **组件交互与动效规范**：解析式 `stepSpring(ω, ζ)`、`QUICK` 节拍，以及 15+ 核心控件与弹层状态机 |
| [`references/interaction-and-adaptive-ink.md`](./references/interaction-and-adaptive-ink.md) | iOS 26/27 弹性按压、`FluidAxis` 果冻胶囊、暗色三阶色盘、`8/12/16px` 布局节奏与线性亮度自适应字色 |
| [`references/pitfalls-and-qa-checklist.md`](./references/pitfalls-and-qa-checklist.md) | 15 条生产实战深坑复盘 + 完整视觉、折射、弹层退场、聚焦环与性能 QA 验收清单 |

---

## 致谢与许可

- 核心 GPU 管线、三光路阴影与核显优化提炼自桌面工作台项目 [**PortCanvas**](https://github.com/JvKan9Zz/PortCanvas)。
- `v1.1.0` 活体玻璃边缘光学（`MIRROR`、`cursorLight`/`GLOW`、`COHESION`）、按钮拉拽（`PULL`）及单共享 WebGL2 架构思路借鉴学习自开源项目 [**bilalgursen/liquid-glass**](https://github.com/bilalgursen/liquid-glass)（MIT）。
- 基于 [MIT License](./LICENSE) 开源，欢迎自由使用、二次定制与贡献改进。
