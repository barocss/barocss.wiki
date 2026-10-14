# Canvas2D SVG arc physical QA — 2026-10-14

Issue: [#1451](https://github.com/barocss/barocss/issues/1451). The source was already adopted at `94a2a776254a73b496431ab6cbb49ea07900bef7`. This later read-only Chromium/WebGL2 run used develop `443870e6ea12725a06c478b412709037f6546626` and the single route `examples/canvas2d-scene/svg-v5.html?arcs=1`.

The one flow physically uploaded the committed SVG once, edited its generated C controls, saved one JSON document, opened that genuine file through a separate chooser, and edited the restored C controls. It recorded five accepted canvases/renderers and five WebGL2 contexts. Each context ended with created and deleted shader/program/buffer/VAO counts equal, zero live resources, and GL error zero. All 23 owned DOM listener identities (15 canvas, eight controls) were removed. Three trusted pointer routes reached `ArcPath`; there were no page errors, rejected promises, native GL errors, external requests, or PNG exports. The original lost browser session and duplicate-input failure remain historical first records; this is a later successful run, not a rewrite of those records.

- [Full receipt](evidence/canvas2d-svg-arcs-2026-10-14/receipt.json) — SHA-256 `b8952310afe920dc3868fd6ecf9efd561a0dc2ab09bc51435012a9cd38bc7867`.
- [Screenshot](evidence/canvas2d-svg-arcs-2026-10-14/screenshot.png) — SHA-256 `6dc5e4eca7607a55bf2f0b3562c73ceca2474ce7adbc5841bed96d93821baf46`.
- [Saved JSON](evidence/canvas2d-svg-arcs-2026-10-14/svg-arcs-document.json) — SHA-256 `fd9a964d3d01a4ac62058b021593afb0ddaf5336cd8067e9196c77d4ca6c5b3f`.

The run verifies this bounded SVG-arc path and its terminal cleanup. Approximate C geometry is checked at specified interior pixels and sampled control curves. It does not prove universal ellipse accuracy, whole-frame native SVG parity, or the broader integrated acceptance tracked by [#1254](https://github.com/barocss/barocss/issues/1254) and [#674](https://github.com/barocss/barocss/issues/674).
