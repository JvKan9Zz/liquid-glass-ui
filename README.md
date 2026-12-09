# Liquid Glass UI — Agent Skill

[中文](./README.md) | [English](./README.en.md)

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-liquid--glass--ui-2563eb?style=flat-square)](./SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-0f172a?style=flat-square)](./LICENSE)
[![Platforms](https://img.shields.io/badge/Platforms-OpenGL%20%7C%20WebGL2%20%7C%20Web%20CSS%2FSVG%20%7C%20macOS-0284c7?style=flat-square)](#平台与浏览器支持矩阵)

一套源自 [PortCanvas](https://github.com/JvKan9Zz/PortCanvas) 15 轮实窗光学调优、核显性能剖析与 Web 实机像素/帧率基准验证的 **Apple 风格液态玻璃 UI（Liquid Glass UI）与 `L0–L4` 三光路多层阴影** 工程化 Agent Skill。

装上这份 Skill 后，你的 AI 编程助手（Antigravity / Claude Code / Codex / Cursor 等）在构建桌面端或 Web 界面时，不再只生成平面的“普通毛玻璃（`blur()`）”，而是直接落地**真 3D Snell 边缘弯曲折射、棱镜色散、零分层单流光学管线、1.25px 双瓣 Fresnel 高光边、负扩散三层阴影层次、`FluidAxis` 果冻胶囊物理与线性亮度自适应字色**。

---

## 核心特性

1. **拒绝平面毛玻璃：真 3D Snell 边缘折射 + 棱镜色散**
   - **原生 GPU / WebGL2（GLSL 330 / ES 300）**：Z 序就地帧缓冲捕获 + Dual-Kawase 640px 封顶模糊金字塔 + 85% 平坦内区预 SDF 极速早退 + 零均值色散穿透。
   - **Web / HTML / CSS（Chromium 实机验证）**：**零分层单流 $C^2$ 连续 SVG `<filter>` 光学引擎**（单次前置柔霜模糊 → `256px` 轻量化法线图 → 3D Snell 弯曲折射 + 2 通道 `"fast-rc"` / 3 通道 `"rgb"` 棱镜色散 → `IntersectionObserver` 自动视口裁剪），彻底消除双区叠层相框感并实测将 16 卡同步滚动从 `17.3 fps` 提升至 `55–60 fps`。
2. **连续平滑 `0% → 100%` 光学曲线与主题/字色解耦**
   - `0%` 晶透无白雾、`0% → 72%` 平滑磨砂、`100%` 柔光彩霜（永不退化为死灰不透明块）；深色模式中段自动补偿感知伽马，二级弹窗/菜单/吐司锁定 50% 可读护栏。
   - 主题底色（浅色恒定冰白 `#F2F7FF`、深色恒定黑曜石 `#131C2B`）与前景字色极性彻底分离，按 `16×10` 黄金比例抖动线性亮度（$Y = c^{2.2}$）分区域独立判定，且 Web 端采用 `160×100` 离屏缓存零 `getImageData` 滚动阻塞。
3. **默认 `L0–L4` 五级三光路多层阴影体系**
   - **Contact AO（接触暗缝）+ Directional Key（负扩散主投影）+ Atmospheric Ambient（长尾环境漫射）**，使用冷调石板靛蓝 / 黑曜石藏青影色与精确负扩散，保证 `12px` 卡片缝隙清爽无脏溢，并提供 GPU 解析式高斯 CDF 着色器与开箱即用 CSS 变量。
4. **iOS 26/27 弹性交互物理**
   - 按压外扩缩放（`1.045–1.06×`）+ 晶透变形、`FluidAxis` 双端点耦合弹簧果冻胶囊与晶透滑块拇指，静止自动休眠至 **0.0% 空闲 CPU/GPU**。
5. **15 条实测避坑清单 + 11 项强制视觉/性能 QA 清单**
   - 覆盖 `clip: true` 离屏黑框、后置 `blur()` 抹平折射、`feDisplacementMap` `±0.5` 系数翻倍、`webkitBackdropFilter` 别名覆盖、双区 `bevelMask` 分层重影、`#999999` 中灰字色陷阱与 `Reduce Transparency` 无障碍回退。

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

安装完成后，在对话中直接点名或描述需求即可自动触发 `liquid-glass-ui`：

- 「使用 `liquid-glass-ui` 给我做一个带真实边缘弯曲折射、棱镜色散、L0–L4 多层阴影和深浅主题切换的 Web 仪表盘（含 0%–100% 不透明度调节与果冻导航胶囊）。」
- 「按 `liquid-glass-ui` 审计并优化我当前页面的液态玻璃卡片阴影层级与 12px 间距防脏溢。」
- 「参考 `liquid-glass-ui` 的 `optical-shader-glsl.md`，帮我把这个 OpenGL / WebGL2 面板升级成低开销双通 Kawase 液态玻璃与三光路高斯 CDF 阴影。」

---

## 平台与浏览器支持矩阵

| 目标平台 / 引擎 | 渲染路线 | 折射 & 色散 | 阴影 & 物理 |
| --- | --- | :---: | :---: |
| **OpenGL 3.3 / GLES 3.0 / WebGL2 / WGSL / Metal** | 就地局部帧缓冲 + Dual-Kawase + 单 Pass 光学着色器 | ✅ 完整 3D Snell + RGB 色散 | ✅ 三光路高斯 CDF + `FluidAxis` |
| **macOS 13–26+ 原生应用** | 系统原生 `NSGlassEffectView` / `NSVisualEffectView`（Plan B） | ✅ 系统原生液态玻璃 | ✅ 原生窗口阴影 + 无障碍策略同步 |
| **Chrome / Edge / Arc / Brave / Electron / WebView2** | 单流连续 SVG `<filter>`（`backdrop-filter: url(#...)`）+ 视口裁剪 | ✅ 实时 DOM 弯曲折射 + 棱镜色散 | ✅ CSS `L0–L4` 三层阴影 + JS `FluidAxis` |
| **Safari / Firefox（纯 DOM）** | 优雅回退至 CSS `backdrop-filter: blur() saturate()` + 内焦散 + Fresnel 边 | ⚠️ 浏览器内核暂不支持 `url(#...)`（需全浏览器真折射请走 WebGL2） | ✅ 完整保留阴影、高光边、物理与自适应字色 |

---

## 目录结构（渐进式按需加载）

| 文件 | 说明 |
| --- | --- |
| [`SKILL.md`](./SKILL.md) | 主控规范：平台路线决策表、核心光学法则、`L0–L4` 默认阴影层级总表与 5 步实施工作流 |
| [`references/web-html-css.md`](./references/web-html-css.md) | Web / HTML / CSS 全套代码：深浅主题 × 独立字色极性变量、1.25px Fresnel 刀锋边、**零分层 60fps 单流 Snell 折射+色散 SVG 引擎**、`160×100` 缓存字色检测与 `FluidAxis` |
| [`references/optical-shader-glsl.md`](./references/optical-shader-glsl.md) | 生产级 GLSL 330 / ES 300 光学管线：Dual-Kawase 模糊、超椭圆 SDF、85% 内区早退、非倒折 Snell 折射、零均值色散穿透与双槽位缓存 |
| [`references/multi-layer-shadows.md`](./references/multi-layer-shadows.md) | 三光路解析式高斯 CDF 多层阴影数学、精确预乘能量守恒合成、小控件尺寸比例保护、外缘羽化与纯 CSS `L0–L4` 阴影变量 |
| [`references/interaction-and-adaptive-ink.md`](./references/interaction-and-adaptive-ink.md) | iOS 26/27 弹性按压缩放与晶透变形、`FluidAxis` 双端点耦合果冻物理、确定性 vs 视频滞回自适应字色与多浮层独立极性 |
| [`references/pitfalls-and-qa-checklist.md`](./references/pitfalls-and-qa-checklist.md) | 15 条生产实战深坑复盘 + 11 项强制视觉/折射/性能 QA 验收清单 |

---

## 致谢与许可

- 本 Skill 提炼自桌面工作台项目 [**PortCanvas**](https://github.com/JvKan9Zz/PortCanvas) 的实际光学与性能调优经验。
- 基于 [MIT License](./LICENSE) 开源，欢迎自由使用、二次定制与贡献改进。
