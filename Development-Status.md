# Development status

**ALPHA.** This wiki documents HDR API 0.9.8 / Client Renderer
0.9.12. Native rendering requires live testing and is not a
promise of driver stability or final visual quality.

## Available in the documented release

Retained drawing, SVG/text/geometry, LCD and world-space surfaces, effects,
native look-and-Use buttons, consumer-owned mod HUD/world contexts, optional
raster UI, direct camera panoramas and native visual portals are documented
in their [feature guides](https://github.com/PommesMitChips/HDR-API/wiki/Documentation-Index). Each guide states bounds,
ownership, dependencies and validation limits.

## In development: numeric interactive controls

The next interaction work introduces numeric values, sliders, constrained
path/rotation handles, event polling and local mod value bindings. A native
pointer provider is intended to support entering a block UI with **Use**, then
clicking or dragging its controls until **Escape** or context loss.

These features are being integrated and tested. They are **not part of the
documented release**, and the wiki does not yet present them as a stable public
contract. Existing buttons continue to use the look-and-Use behavior described
in [Drawing](https://github.com/PommesMitChips/HDR-API/wiki/Drawing#live-construct-and-interface-actions).

## Rendering and multiplayer limits

Offline compilation, geometry, lifetime and ABI checks do not replace live GPU,
input or multiplayer acceptance. Camera images are viewer-local; the server
replicates declarations, not video. Portals are visual ray mappings and do not
transport players or physics. Source mods own scanning and reconstruction.

Consult [performance and troubleshooting](https://github.com/PommesMitChips/HDR-API/wiki/Performance-and-Troubleshooting)
and [API boundaries](https://github.com/PommesMitChips/HDR-API/wiki/API-Boundaries) when integrating a feature.
