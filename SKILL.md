---
name: liquid-glass-ui
description: Design, implement or diagnose Liquid Glass (液态玻璃) surfaces, refractive controls, spring motion, adaptive text and elevation in WebGL2, native GPU or desktop apps. Use for Apple-inspired glass, PortCanvas glass, glass component behavior and visual audits.
---

# Liquid Glass UI

Start with the surface under the glass and the action a person takes. Preserve the app's language, data, behavior and platform. For a short prompt choose a coherent default yourself. For diagnosis inspect the actual rendered frame and its implementation before editing.

## Choose the surface

- Leave reading, tables and the main workspace clear. Float navigation or a small tool over content that actually moves underneath it. On flat backgrounds use a tinted surface. For a single Card demo, place a large, draggable, functional card over crisp directional artwork. Leave room for the shadow. Show the user's content, keep technical labels out of product UI.
- Standalone Card → `mode: "card"`. Show curvature through bending background detail and a longer cast shadow. Keep one continuous face. Reject inset shading bands or a second contour on flat gray. For a clear lens use opacity 0. Start at opacity 0.30 with automatic tint. Both light and dark cards spread their former 0–50% range across the full slider. Pass the raw slider fraction once to both rendering and adaptive ink. Keep 0% clear with visible prism fringes following the refracted background. Preserve the stronger clear-state dispersion as frost changes. Verify against the same artwork at 0%, 30% and 100%. Test 100% on both photography and stripes. Use broad face lighting, continuous optical curvature and a narrow outer glint. Preserve the slider mapping when tuning optics. For a text widget raise tint independently. Start with the supplied profile before changing the shader.
- Dense panels and bars → `mode: "workbench"`, compact L0–L4 shadows. Start with 8 px controls, 12 px gutters, 16 px padding. Match heights along a row. Use one or two accents. Keep pill buttons in a glass bar on its existing surface.
- Toasts, dialogs and secondary menus (including Select, Dropdown and Popover) use fixed `{mode:"card", opacity:0.50}` (the 50% material-control tier — never `tint=0.5`, CSS `opacity:0.5` or native `blur_mix=0.5`) in both themes. Omit tint overrides. Sample the visible content and underlying glass, excluding the overlay itself. Never inherit the main slider. Animate geometry on an already painted surface. Avoid a translucent parent that loses its backdrop.
- Close dialogs as one painted surface. Fade glass, shadow, labels and buttons together with the scrim. Never leave a blank pane waiting for a spring to settle.
- When a popup collapses, reveal the original trigger label as the covering glass recedes. Avoid a blank capsule. Use `popupHandoff` for custom geometry and preserve spring velocity on reversal.
- Moving controls → sample their track, labels or parent surface. Give the gesture a distinct resting, travel and settle state. Preserve an accessible control and keyboard path when the renderer is unavailable.

- Capsules use a uniform entrance scale, circular ends of radius half the short side and a final remeasurement after completion or cancellation. Use [capsule geometry and rendering](references/web-html-css.md#capsule-geometry-and-rendering) for Web.
- Give dark mode its own palette. Raise surfaces with lightness and a fine contour, soften text and accents, and preserve the light theme. Check text against the composited backdrop. Default theme switches to direct updates; use `Sweep` only when explicitly requested.

## Choose the implementation

1. Find each requested component in the [22 component recipes](references/component-recipes.md). Follow the interaction and optical model together. Read [spring and gesture details](references/component-choreography.md) when building the motion. Use quick timing for tools and full timing only when useful.
2. **Web** — read [Web integration](references/web-html-css.md). Copy the local [module](assets/glass.mjs) and [styles](assets/glass.css) into the deliverable or inline them for a single offline HTML. Use their exports directly. Avoid regenerating the engine from a description. The recipes distinguish available helpers from patterns requiring app code. Keep the host framework and existing accessible primitives.
3. **Native** — use [framework routes](references/cross-language-bindings.md) for Rust, C++, Python, JVM, C# and Flutter. For GPU renderers use [inline Z-order capture and Snell shader](references/optical-shader-glsl.md). Prefer AppKit materials on macOS, including secondary windows. Use a readable solid or frosted fallback when backdrop access is unavailable. Web radial sampling approximates a curved surface. Reserve claims of physical refraction for the actual optical model used.
4. Apply [three-layer shadow math](references/multi-layer-shadows.md) and [adaptive foreground](references/interaction-and-adaptive-ink.md). Compute ink per visible region after compositing. Manual theme changes are deterministic. Smooth only live imagery.

## Check the result

- Compare identical views at rest, in motion and after release. Look for a curved background crossing the edge, a calm readable face, separation from the page and unclipped shadows. Remove duplicated labels, opaque nested filters, flashlight blobs and hard rings. A uniform backdrop alone cannot verify refraction.
- Check pointer cancellation, keyboard focus (rings following control contours and staying visible), rapid reversal, async failure where relevant, reduced motion, increased contrast and reduced transparency. Stop unnecessary frame loops and release observers and graphics resources on teardown.
- Use the applicable [visual and performance checks](references/pitfalls-and-qa-checklist.md). State which environments and interactions you actually tested. Treat sample counts, presets and timings as implementation choices. Report performance only from the target run.
