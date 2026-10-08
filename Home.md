# HDR API

## ⚠️ ALPHA — experimental software

> HDR API is in active development. APIs and behavior can change. Native camera,
> raster and portal features have caused game freezes and GPU-driver crashes
> during development. Start with a small test world and keep backups.

HDR API is a **display and hologram rendering library for Space Engineers**.
Programmable blocks can draw on LCDs and project artwork from Console/Projector
anchors. Other mods can use HDR to build local HUDs, menus and world-space interfaces.

The documented release is **HDR API 0.9.11**, scene protocol
**20**, with optional **HDR Client Renderer 0.9.14**.

## What it can do

- Draw text, lines, shapes, SVG, images and 3D geometry.
- Wrap artwork onto planes, cylinders, spheres, ellipsoids or authored meshes.
- Add flicker, moving refresh bars, depth layers, cosmetic particles, projection
  rays and fade/wipe/dissolve transitions.
- Show a live grid preview and display content supplied by other mods.
- Create buttons, menus, sliders and constrained path/rotation handles with
  numeric values and script/mod value bindings.
- With the optional client renderer, show camera panoramas, raster interfaces
  and visual portals/capture shells.

Optional [HTML Frontend 0.2.2](https://github.com/PommesMitChips/HDR-API/wiki/HTML-Frontend) provides a bounded HTML/CSS
authoring profile. Put plain HTML and inline CSS in PB Custom Data; a short
invocation mounts it while the mod owns display setup, bindings, refresh and
cleanup. Larger C# helpers are optional. The separate [JavaScript Runtime 0.1.0](https://github.com/PommesMitChips/HDR-API/wiki/JavaScript-Prototype)
adds explicitly registered client-local ES5.1 scripts, closures, events and timers
without a plugin. It is a UI prototype, not a complete browser or PB JavaScript
endpoint. The source mod includes Jint's BSD 2-Clause license and dependency notices.

Ordinary vectors and hologram effects work without a client plugin. Plugin-only
features remain inactive and explain the requirement when the component is absent.
Native block UI mouse interaction requires **HDR API 0.9.9 or later** and
**HDR Client Renderer 0.9.13 or later** on each participating viewer. Look at a
control and press **Use** to enter its UI, then click or drag controls on the
original display. Releasing the mouse commits the current gesture while keeping
the UI focused; **Escape** or context loss exits. Other mods can provide their own
cooperative pointer input without the plugin. See
[interactive controls](https://github.com/PommesMitChips/HDR-API/wiki/Interactive-Controls) for setup, values and limits.
The feature is experimental; [development status](https://github.com/PommesMitChips/HDR-API/wiki/Development-Status)
separates offline checks from live acceptance.

## Simple setup

1. Download or clone [the repository](https://github.com/PommesMitChips/HDR-API).
2. Copy the contents of `Mod/` into `%APPDATA%\SpaceEngineers\Mods\HDR API`.
   The destination must contain `metadata.mod` and `Data/` directly.
3. Add **HDR API** to your world's mod list and enable **In-game scripts**.
4. Put a powered display and PB on the same construct. Name the display
   **Holo Map**. On an LCD select **HDR API** as its Content.
5. Paste the complete [DrawDemo.cs](https://github.com/PommesMitChips/HDR-API/blob/main/Examples/DrawDemo.cs)
   into the PB and run `demo`. Run `clear` to remove it.

For hologram effects, name a Console or Projector **HDR Effects** and use
[HologramEffectsDemo.cs](https://github.com/PommesMitChips/HDR-API/blob/main/Examples/HologramEffectsDemo.cs).
For interactive controls, follow the
[interactive controls guide](https://github.com/PommesMitChips/HDR-API/wiki/Interactive-Controls) and its complete examples.
Each viewer using native features installs the optional client renderer. A
dedicated server does not need that plugin. See [getting started](https://github.com/PommesMitChips/HDR-API/wiki/Getting-Started)
for builds, installation and backend checks.

## Guides and reference

- [Getting started](https://github.com/PommesMitChips/HDR-API/wiki/Getting-Started)
- [API boundaries](https://github.com/PommesMitChips/HDR-API/wiki/API-Boundaries)
- [Programmable blocks](https://github.com/PommesMitChips/HDR-API/wiki/Programmable-Blocks)
- [Drawing and animation](https://github.com/PommesMitChips/HDR-API/wiki/Drawing)
- [Interactive controls](https://github.com/PommesMitChips/HDR-API/wiki/Interactive-Controls)
- [HTML/CSS frontend prototype](https://github.com/PommesMitChips/HDR-API/wiki/HTML-Frontend)
- [JavaScript runtime prototype](https://github.com/PommesMitChips/HDR-API/wiki/JavaScript-Prototype)
- [Hologram effects](https://github.com/PommesMitChips/HDR-API/wiki/Special-Effects)
- [Display surfaces](https://github.com/PommesMitChips/HDR-API/wiki/Display-Surfaces)
- [Cameras and visual portals](https://github.com/PommesMitChips/HDR-API/wiki/Cameras-and-Portals)
- [Integrating other mods](https://github.com/PommesMitChips/HDR-API/wiki/Mod-Integration)
- [Composition recipes](https://github.com/PommesMitChips/HDR-API/wiki/Composition-Recipes)
- [Combining content, surfaces and input](https://github.com/PommesMitChips/HDR-API/wiki/Composition)
- [API reference](https://github.com/PommesMitChips/HDR-API/wiki/Api-Reference)
- [Performance and troubleshooting](https://github.com/PommesMitChips/HDR-API/wiki/Performance-and-Troubleshooting)

![API execution and ownership boundaries](https://raw.githubusercontent.com/wiki/PommesMitChips/HDR-API/assets/diagrams/architecture-boundaries.svg)

The [complete documentation index](https://github.com/PommesMitChips/HDR-API/wiki/Documentation-Index) includes the
maintained examples. [Source code](https://github.com/PommesMitChips/HDR-API), [release history](https://github.com/PommesMitChips/HDR-API/blob/main/CHANGELOG.md)
and [security notes](https://github.com/PommesMitChips/HDR-API/blob/main/Security.md) remain in the repository.
