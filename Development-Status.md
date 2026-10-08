# Development status

**ALPHA.** This wiki documents HDR API 0.9.11 / Client Renderer
0.9.14. Native rendering requires live testing and is not a
promise of driver stability or final visual quality.

## Available in the documented release

Retained drawing, SVG/text/geometry, LCD and world-space surfaces, effects,
native look-and-Use buttons, numeric interactive controls, consumer-owned mod
HUD/world contexts, optional raster UI, direct camera panoramas and native visual
portals are documented
in their [feature guides](https://github.com/PommesMitChips/HDR-API/wiki/Documentation-Index). Each guide states bounds,
ownership, dependencies and validation limits.

The optional HTML Frontend **0.2.2** and JavaScript Runtime **0.1.0** provide
mod-native parsing/layout and scoped client-local ES5.1 events/timers. Callback
errors drop unflushed changes. Confirmed restoration preserves the prior frame;
uncertain publication retires visible output and input. Native source features
retain their provider checks. Broader CSS timelines, DOM features and Canvas remain
planned; the [JavaScript guide](https://github.com/PommesMitChips/HDR-API/wiki/JavaScript-Prototype) records that expansion
policy separately from implemented capabilities.

## Supported, experimental: numeric interactive controls

The interaction API includes bounded numeric values, sliders, constrained
line/polyline paths and rotation handles, event polling, revision-checked writes
and local mod value bindings. Programmable-block controls use server-validated
declarations and canonical values. Mod consumers retain local contexts and supply
their own cooperative input.

For native block mouse interaction, use HDR API **0.9.9+** with optional
HDR Client Renderer **0.9.13+**. Press **Use** on an authored control to focus its
bundle, then click or drag controls on the original display. Mouse-up ends the
current gesture and releases its value lock; it keeps the viewer session open.
**Escape** or context loss releases the viewer session and input ownership.
Missing native pointer support remains inactive and explains the plugin
requirement. Cooperative mod pointer handling does not require that plugin.

Offline checks cover interaction math, declaration/value admission, ownership,
revision and gesture lifetimes, transport, and the pointer-provider state machine.
These checks do not certify actual in-game GUI behavior or real multiplayer
delivery. See [interactive controls](https://github.com/PommesMitChips/HDR-API/wiki/Interactive-Controls) for the exact
commands, examples and supported display/input scopes.

## Live acceptance still pending

Native mouse acquisition/release, cursor placement on moving artwork, multiplayer
gestures and final GPU visuals/performance need live-game acceptance. ALPHA APIs
can change. Supported controls should not be read as a promise of browser-style
text editing, arbitrary global input access or general curved-surface picking.

## Rendering and multiplayer limits

Offline compilation, geometry, lifetime and ABI checks do not replace live GPU,
input or multiplayer acceptance. Camera images are viewer-local; the server
replicates declarations, not video. Portals are visual ray mappings and do not
transport players or physics. Source mods own scanning and reconstruction.

Consult [performance and troubleshooting](https://github.com/PommesMitChips/HDR-API/wiki/Performance-and-Troubleshooting)
and [API boundaries](https://github.com/PommesMitChips/HDR-API/wiki/API-Boundaries) when integrating a feature.
