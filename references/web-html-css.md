# Web integration

## 1. Files and delivery

Use [glass.css](../assets/glass.css) and [glass.mjs](../assets/glass.mjs) together. They are the source of truth. Copy both into the target and import the named exports. For a single offline file embed the CSS, concatenate the module and caller in one inline module script, and remove the import. Avoid external file imports on file://. Keep the original app artwork and measured dimensions. Only use the demo painter for an isolated sample.

## 2. WebGL2 surfaces and controls

Minimal viewport demo, using the two copied assets over HTTP.

```html
<link rel="stylesheet" href="./glass.css">
<style>
  body { margin:0; min-height:100svh; display:grid; place-items:center; font:16px system-ui }
  #art { position:fixed; inset:0; width:100%; height:100%; z-index:-1 }
  #player { width:min(300px,68vw); padding:28px }
</style>
<canvas id="art" aria-hidden="true"></canvas>
<article id="player" class="lg-gl-card"><strong>Volume</strong><div id="level"></div></article>
<script type="module">
import {createSharedWebGL2CardEngine, drawLiquidGlassDemoBackdrop, mountLiquidSlider} from './glass.mjs'
const art = document.querySelector('#art')
const player = document.querySelector('#player')
drawLiquidGlassDemoBackdrop(art)
const engine = createSharedWebGL2CardEngine(art)
engine?.mountCard(player, {mode:'card', opacity:.30, thickness:1})
mountLiquidSlider(document.querySelector('#level'), {label:'Volume'})
window.addEventListener('resize', () => {
  drawLiquidGlassDemoBackdrop(art)
  engine?.uploadBackdrop()
})
</script>
```

### Choose a profile explicitly

| mode | Optical choice | CSS and interaction |
|---|---|---|
| card | Small standalone content. A radial displacement up to 36% of half the short side, capped at 72 CSS px before thickness scaling. As frost rises, the bend exponent moves from 11 to 7.5, and gentle magnification rises to 2.6%. Compensate the blur footprint continuously where refraction expands it. Use one continuous sampling pass and the same tint throughout. Keep the outer glint narrow. An inset bevel with its own highlight or dark trough creates a second contour even if its gradient is smooth. Split red and blue in opposite directions along the sampled bend. Use the original 0.14 radial coefficient and power 2.8, limiting the displacement scale to 8→4 CSS px in the source as frost rises. These are sampling distances, not the visible fringe width. Use the same weights as green. Fade the split toward the center and disable it with refraction. Shape broad lighting with normalized face coordinates, without an inset peak. | Long floating shadow from data-lg-profile. Leave space around the surface. |
| workbench | Dense controls, sidebars, navigation. Softer power 5.8, capped 34 px, small magnification. | Add lg-l1 through lg-l3 according to height. Retains compact shadows. |
| card, opacity 0.50 | Required for notifications, dialogs, selects, popovers and secondary menus. Use automatic tint. Capture the actual scene including lower glass layers without sampling the overlay itself. | Keep the appropriate L3+ or L4 shadow. |
| menu | Legacy protected profile only for explicitly requested custom surfaces. Boost dispersion near the lip only, up to 0.21 for frost and 0.12 for the crisp contribution. Avoid reducing tint behind labels. | lg-l3-popover or lg-l4-modal. Mount once after measuring. |

For compatibility, omitted mode on lg-l1, lg-l2, nav or role=toolbar uses workbench. Set mode explicitly for all other bars. The default for other elements is card. Use lg-glass-pill within a parent toolbar. Avoid a second wallpaper sample or nested backdrop filters on an inner button.

- `opacity` is a 0–1 material control. For standalone cards keep 0 clear and start at 0.30. Both themes map the full card slider to the original 0–50% optical range. Slider positions 0%, 30%, 60% and 100% reproduce the previous 0%, 15%, 30% and 50%. At 60% the light and dark curves reach 58% white and 62% dark coverage. At 100% they reach about 67% and 71%, with an 11.5 px sampling radius. Pass the unscaled value to both the engine and ink helper. Workbench and menu profiles keep their original ranges. `tint` overrides the default coupled tint curve, from 0 to 1. `thickness` scales displacement from 0 to 1.5. Remount the same element with changed options. Set `tint` explicitly to hold it steady while changing frost. Omit local opacity or dark for global setOpacity or setDark. Sync data-theme with the renderer. Use setRefract and setMirror to isolate effects.
- The 24-tap shader bends each sample before integrating the masked footprint. The [reference Card](https://liquidglass.onemorethink.dev/docs/card) uses different defaults. Compare it at similar apparent scale. Keep independent tests for a flat tint, a moving striped background and photography. Preserve corner continuity without an extra border or a second sharp frame.
- Feed a viewport-aligned, origin-clean texture. On movement call refresh. On changed pixels call uploadBackdrop. For scrolling content, createDomBackdropSnapper(engine, {root: content}) and mount the floating layer with domBackdrop:true. Exclude itself via data-glass-skip. Call capture after layout, content, theme or image changes. Scroll reuses the texture. This helper redraws a subset of DOM, approximates gradients, and skips SVG. For exact art, masks, transforms or video supply a matching canvas or uploadDomBackdrop directly. Keep source and output coordinates consistent.
- Per-region ink uses createBackdropLumaCache and detectGlassInkFromCache(cache, rect, width, height, {opacity, darkTheme, mode, tint, raised}). Pass the same optical settings and actual source. Use raised:true for dark popovers and modals using the card profile. Set data-ink on each region. Test contrast over moving content and raise tint if needed. Never read GPU pixels on every scroll.
- Use unmountCard for individual surfaces. On teardown destroy the snapper before engine.destroy(), disconnect host listeners and call component cleanup where supplied. Use the [component recipes](component-recipes.md) for gesture and focus responsibilities.

### Popup handoff

Use `mountGlassMenu` for a scaled menu with a visible anchor. It keeps text on the moving surface. For a custom expanding shape, use `popupHandoff(progress)` for glass coverage, original label and content. Use `popupHandoff(progress - i * 0.06).content` for later rows of a short list. Keep the host mounted until coverage reaches zero. At that point remove its hit area and restore the trigger. Never wait on a hidden spring tail or a fixed timeout. Keep material opacity at 0.50 independently of transient animation coverage. Do not apply a second CSS transition to the helper's animated properties.

### Capsule geometry and rendering

For a horizontal pill use `border-radius:999px` (effective radius height/2). The canvas inherits the clip and the shader limits its radius to half the shorter side. Avoid percentage ellipses. Keep text, hit area and material on the same final rectangle. Use uniform entry scale. Intentional stretch during manipulation should change both geometry and sampling, then settle exactly.

```js
toast.classList.add("lg-gl-card", "lg-capsule", "lg-l3-popover")
engine?.mountCard(toast, {mode:"card", opacity:0.50, domBackdrop:true})
if (!matchMedia("(prefers-reduced-motion: reduce)").matches) {
  toast.animate([{transform:"translateY(-12px) scale(.92)"}, {transform:"none"}], 300)
  engine?.refresh()
}
```

ResizeObserver alone misses transforms. The engine schedules a final draw for CSS end/cancel events on mounted surfaces and finite Web Animations observed during a draw. Call refresh after starting a programmatic animation. For ancestor transforms and custom spring loops, refresh on each changed position and once on settle or cancellation. Unmount before removal. No idle polling.

## 3. Fallback and host responsibilities

When the card engine returns null retain the solid CSS surface and working HTML. Prefer accessible native controls when a lens cannot render. Pass a localized label to mountWebGL2Control(host, "switch", {label, checked, onChange}). If the result is null use a labeled checkbox input. Drag only on a separate handle, use pointer capture, and call engine.refresh() after updating its transform. Bind the actual value to application state. Keep disabled, form and focus behavior in the application. Use native dialog semantics for modal content. The horizontal slider uses mountMicroLens with SVG support where available. mountLiquidGlassAll is an optional Chromium SVG path. Avoid applying it to existing GPU surfaces. Never stack CSS blur after an SVG displacement or nest backdrop-filter lenses.

Switch and Checkbox use a shared control renderer. Tabs and Slide to Confirm share that renderer for lens travel. The card renderer owns a separate context. Avoid creating engines inside lists. Stop decorative animation offscreen. Respect reduced motion and reconfigure on changed system preferences.

## 4. Delivery checks

Test the actual page with its background, labels, controls and theme. Use [QA](pitfalls-and-qa-checklist.md) and test canceled drags, pending and rejected actions, keyboard focus, resizing and no WebGL2. Distinguish visual approximation from a measured result.
