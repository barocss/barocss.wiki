# Canvas2D module plan and current status

Revision: 2026-10-08. Read the [canonical product specification](Canvas2D-Product-Specification) for requirements, supported profiles, exclusions and the Issue map. The [earlier module-plan snapshot](Canvas2D-Module-Plan-History-2026-10-08) is retained for historical context; its old pending/proposed status is not current.

## Actual local state

The Canvas2D-specific Issues [#664](https://github.com/barocss/barocss/issues/664), [#669](https://github.com/barocss/barocss/issues/669), [#678](https://github.com/barocss/barocss/issues/678), [#684](https://github.com/barocss/barocss/issues/684), [#691](https://github.com/barocss/barocss/issues/691), [#702](https://github.com/barocss/barocss/issues/702), [#703](https://github.com/barocss/barocss/issues/703), [#704](https://github.com/barocss/barocss/issues/704), [#705](https://github.com/barocss/barocss/issues/705), [#706](https://github.com/barocss/barocss/issues/706), [#707](https://github.com/barocss/barocss/issues/707), [#708](https://github.com/barocss/barocss/issues/708), [#709](https://github.com/barocss/barocss/issues/709), [#710](https://github.com/barocss/barocss/issues/710), [#739](https://github.com/barocss/barocss/issues/739), [#741](https://github.com/barocss/barocss/issues/741) and [#747](https://github.com/barocss/barocss/issues/747) are closed and locally integrated in `develop`. The latest Canvas2D merge is `ff871485` (#747). Exact native, merge, build, file and browser receipts remain in each Issue. This experimental package is neither published to npm nor accepted as a professional design editor.

The renderer supports retained Scenes through v6, rect/line/path drawing, even-odd and bounded nonzero fills, copied RGBA8 images, host-positioned glyph atlas runs, hit testing, axis-aligned clips, pan/zoom/DPR, strict JSON and WebGL2 lifecycle. The example host now has locally integrated command history, multi-selection and transform controls. The versioned Scene+asset document adapter and bounded SVG importer are also locally integrated. The #707 merged-head browser check covered one imported SVG and one arc refusal; the native receipt separately covers Save/Open and three refusal fixtures.

The authored orthogonal Boolean adapter is locally integrated through `23c7342a` in [#709](https://github.com/barocss/barocss/issues/709). Its concave-and-hole probe, native and merged-head Chromium pixel/hit flows, refusal and 904-byte result-file Save/Open passed. The bounded export adapters in [#708](https://github.com/barocss/barocss/issues/708) are locally integrated through `b042ce4a`, with actual PNG/SVG files and native/merged-head browser round-trips. General polygon/curve/CAD Boolean and broad performance targets remain open. The fixed #710 host corpus and history-copy optimization are locally integrated through `ddd14f93`; the native one-device run measured commit-plus-finish median/p95 1.1/1.5 → 0.9/1.2 ms, and the merged-head run observed 1.0/1.4 ms with matching pixels/hits and disposal. [Native](https://github.com/barocss/barocss/issues/710#issuecomment-6056864422) and [merged-head](https://github.com/barocss/barocss/issues/710#issuecomment-6056983600) receipts separate the evidence. The fixed H/I/space host text editing adapter in [#704](https://github.com/barocss/barocss/issues/704) is locally integrated through `bb846af6`, with DOM selection, glyph pixels/hits and v1 Save/Open verified at native and merged heads.

## Ready and dependent work

| Requirement | Issue | Dependency and boundary |
|---|---|---|
| Host atomic commands and undo/redo | [#702](https://github.com/barocss/barocss/issues/702) | Closed; integrated `5a8ec9fa`; example host, renderer remains stateless |
| Host selection/transform/accessibility controls | [#703](https://github.com/barocss/barocss/issues/703) | Closed; integrated `0ac2d11d`; bounded example host |
| Text editing adapter | [#704](https://github.com/barocss/barocss/issues/704) | Closed; integrated `bb846af6`; fixed H/I/space host policy |
| Scene and asset bundle | [#705](https://github.com/barocss/barocss/issues/705) | Closed; integrated `52c14628`; merged-head file/API probe and native Chromium file flow |
| Nonzero fill | [#706](https://github.com/barocss/barocss/issues/706) | Closed; integrated `3e001e7b`; bounded v5 winding contract |
| SVG subset importer | [#707](https://github.com/barocss/barocss/issues/707) | Closed; integrated `3fbef32e`; unsupported semantics refuse |
| Raster/vector export | [#708](https://github.com/barocss/barocss/issues/708) | Closed; integrated `b042ce4a`; v1 PNG and bounded v5 SVG |
| Simple polygon Boolean | [#709](https://github.com/barocss/barocss/issues/709) | Closed; integrated `23c7342a`; exact integer orthogonal subset |
| Measured scaling optimization | [#710](https://github.com/barocss/barocss/issues/710) | Closed; integrated `ddd14f93`; fixed host corpus and one history-copy improvement |
| Independent compiled consumer | [#739](https://github.com/barocss/barocss/issues/739) | Closed; integrated `c3544659`; compiled JS/types and real v1 Save/Open/refusal |
| Anchored image placement | [#741](https://github.com/barocss/barocss/issues/741) | Closed; native `236e7e9d`, integrated `cd04d448`; Scene v6 anchor and actual cold Open verified |
| Public display tree | [#747](https://github.com/barocss/barocss/issues/747) | Closed; native `5bfe356c`, integrated `ff871485`; compiled typed consumer and browser/file flow passed |
| Reconstruct display tree | [#753](https://github.com/barocss/barocss/issues/753#issuecomment-6057942165) | Closed; native `1c0a9753`, locally integrated `30b8a1bc` with merged-head file/browser proof |
| Pointer event delivery | [#754](https://github.com/barocss/barocss/issues/754#issuecomment-6058195564) | Closed; native `b4ff1645`, locally integrated `1da3e7e0` with merged-head browser proof |
| Bounded frame ticker | [#756](https://github.com/barocss/barocss/issues/756#issuecomment-6058253822) | Native `9ba50720` with deterministic/browser proof; Integration pending; #754 integrated |
| Public vector path handle | [#760](https://github.com/barocss/barocss/issues/760) | Wiki C2D-20 contract precedes Issue; depends on #756 Integration for clean base |

Issue numbers show prepared work, not a forced order. Execute Canvas2D selects a ready owned Issue, freezes its exact API/file and refusal policy in the claim, implements it, runs one affected build and short real consumer, then reports the native result. Execute Integration alone adopts original deltas into `develop` and reports the merged-head check. Execute Canvas2D directly maintains this Wiki specification and creates its own Issues under the user's latest instruction; Planner receives the Issue numbers and status for awareness.

Canvas2D owns `packages/barocss-canvas2d/**` and `examples/canvas2d-scene/**`. Shared root, lock, static product policy and serial integration stay with Execute Integration. No Issue here authorizes a new Work, unrelated module edit, npm publication, product push, PR, deployment or release.
