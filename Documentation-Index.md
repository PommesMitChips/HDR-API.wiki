# HDR API wiki

HDR API **0.9.11**, scene protocol **20**, optional Client Renderer **0.9.14**.

Optional HTML Frontend **0.2.2** provides plain Custom Data authoring with a tiny PB invocation; JavaScript Runtime **0.1.0** adds explicit client-local document scripting. The core and native renderer versions are unchanged.

> **ALPHA:** Native rendering and input remain experimental. Offline compilation and checks do not establish live GPU, GUI/input or multiplayer acceptance.

Start with the API boundary for your caller. Programmable blocks declare shared displays on blocks; mods can own local HUD/world contexts; source providers supply content; renderer backends own GPU preparation.

![Execution and API boundaries](https://raw.githubusercontent.com/wiki/PommesMitChips/HDR-API/assets/diagrams/architecture-boundaries.svg)

## Guides and reference

| Page | Covers |
| --- | --- |
| [Getting started](https://github.com/PommesMitChips/HDR-API/wiki/Getting-Started) | Installation, first display and examples |
| [API boundaries](https://github.com/PommesMitChips/HDR-API/wiki/API-Boundaries) | Caller scopes, capabilities, ownership and optional plugins |
| [Programmable blocks](https://github.com/PommesMitChips/HDR-API/wiki/Programmable-Blocks) | LCD/Projector/Console selection, queries and lifecycle |
| [Drawing](https://github.com/PommesMitChips/HDR-API/wiki/Drawing) | Geometry, text, SVG, images, layers, animation and block UI |
| [Hologram effects](https://github.com/PommesMitChips/HDR-API/wiki/Special-Effects) | Flicker, refresh bars, depth layers, particles, projector rays and transitions |
| [Interactive controls](https://github.com/PommesMitChips/HDR-API/wiki/Interactive-Controls) | Numeric values, line/polyline/rotation constraints, two-way bindings and the persistent bundle viewer |
| [HTML/CSS frontend](https://github.com/PommesMitChips/HDR-API/wiki/HTML-Frontend) | Optional plugin-free UI prototype, supported profile, backends and consumer-owned input |
| [JavaScript prototype](https://github.com/PommesMitChips/HDR-API/wiki/JavaScript-Prototype) | Source-vendored Jint, scoped document scripts, events, timers, licenses and execution allowances |
| [Display surfaces](https://github.com/PommesMitChips/HDR-API/wiki/Display-Surfaces) | LCD backends, floating/curved/mesh surfaces and raster UI |
| [Cameras and portals](https://github.com/PommesMitChips/HDR-API/wiki/Cameras-and-Portals) | Direct camera images, panorama composition and capture shells |
| [Mod integration](https://github.com/PommesMitChips/HDR-API/wiki/Mod-Integration) | HUD/menu consumers, source providers and renderer backends |
| [Composition recipes](https://github.com/PommesMitChips/HDR-API/wiki/Composition-Recipes) | Complete combinations of data, artwork, surfaces and input |
| [Composition API](https://github.com/PommesMitChips/HDR-API/wiki/Composition) | Ordered source slots, curved HTML interfaces and shared surface input |
| [API reference](https://github.com/PommesMitChips/HDR-API/wiki/Api-Reference) | Exact versions, message channels, envelopes and command indexes |
| [Performance and troubleshooting](https://github.com/PommesMitChips/HDR-API/wiki/Performance-and-Troubleshooting) | Budgets, missing plugins, detail, cadence and diagnostics |

## Choose an example

- **First PB:** [DrawDemo.cs](https://github.com/PommesMitChips/HDR-API/blob/main/Examples/DrawDemo.cs), generated as `artifacts/DrawDemo.pb.cs`.
- **LCD:** [LcdDemo.cs](https://github.com/PommesMitChips/HDR-API/blob/main/Examples/LcdDemo.cs).
- **SVG and animation:** [SvgDemo.cs](https://github.com/PommesMitChips/HDR-API/blob/main/Examples/SvgDemo.cs), [SvgFramesDemo.cs](https://github.com/PommesMitChips/HDR-API/blob/main/Examples/SvgFramesDemo.cs).
- **Hologram effects:** [HologramEffectsDemo.cs](https://github.com/PommesMitChips/HDR-API/blob/main/Examples/HologramEffectsDemo.cs), generated as `artifacts/HologramEffectsDemo.pb.cs`.
- **Interactive artwork:** [InteractiveControlsDemo.cs](https://github.com/PommesMitChips/HDR-API/blob/main/Examples/InteractiveControlsDemo.cs), generated as `artifacts/InteractiveControlsDemo.pb.cs`; native PB mouse requires Client Renderer 0.9.13+.
- **General surfaces:** [GeneralSurfaceDemo.cs](https://github.com/PommesMitChips/HDR-API/blob/main/Examples/GeneralSurfaceDemo.cs).
- **Direct camera sphere:** [DirectCameraSphereDemo.cs](https://github.com/PommesMitChips/HDR-API/blob/main/Examples/DirectCameraSphereDemo.cs).
- **Native portal:** [PortalDemo.cs](https://github.com/PommesMitChips/HDR-API/blob/main/Examples/PortalDemo.cs).
- **HUD/menu mod:** [HudMenuModExample.cs](https://github.com/PommesMitChips/HDR-API/blob/main/Examples/Mods/HudMenuModExample.cs), with [HdrModApi.cs](https://github.com/PommesMitChips/HDR-API/blob/main/Api/Mods/HdrModApi.cs).
- **Cooperative mod controls:** [InteractiveControlsModExample.cs](https://github.com/PommesMitChips/HDR-API/blob/main/Examples/Mods/InteractiveControlsModExample.cs); local getter/setter bindings and consumer-owned input need no client plugin.

See the [categorized examples](https://github.com/PommesMitChips/HDR-API/blob/main/Examples/README.md) and [contributor/build guide](https://github.com/PommesMitChips/HDR-API/blob/main/docs/Contributing.md). Historical defaults and repairs are kept in the [release history](https://github.com/PommesMitChips/HDR-API/blob/main/CHANGELOG.md); they are not the current API reference.

## Validation limits

The build checks compile mod/PB/consumer examples against installed game assemblies, exercise ownership and failure paths, and verify renderer ABI/shader paths offline. These checks do not replace live visual/GPU testing or real multiplayer acceptance. Each feature page states its current implementation and limitations.
