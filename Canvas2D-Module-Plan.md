# Canvas2D module plan and current status

Revision: 2026-10-09. Read the [canonical product specification](Canvas2D-Product-Specification) for requirements, supported profiles, exclusions and the Issue map. The [earlier module-plan snapshot](Canvas2D-Module-Plan-History-2026-10-08) is retained for historical context; its old pending/proposed status is not current.

## Actual local state

The delivered Canvas2D capability Issues listed below through C2D-39 (#862) are closed and locally integrated in `develop`. The latest verified Canvas2D merged head is `1719837e` (#862); exact native, merge, build, file and browser receipts remain in each Issue. This experimental package is neither published to npm nor accepted as a professional design editor.

The integrated renderer supports retained Scenes through v9, rect/line/path drawing, even-odd and bounded nonzero fills, copied RGBA8 images, host-positioned glyph atlas runs, hit testing, axis-aligned clips, pan/zoom/DPR, strict JSON and WebGL2 lifecycle. The example host now has locally integrated command history, multi-selection and transform controls. The versioned Scene+asset document adapter and bounded SVG importer are also locally integrated. The #707 merged-head browser check covered one imported SVG and one arc refusal; the native receipt separately covers Save/Open and three refusal fixtures.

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
| Bounded frame ticker | [#756](https://github.com/barocss/barocss/issues/756#issuecomment-6058347183) | Closed; native `9ba50720`, locally integrated `77332bddd4` with merged-head browser proof |
| Public vector path handle | [#760](https://github.com/barocss/barocss/issues/760#issuecomment-6058718945) | Closed; native `0c7b5ed6`, locally integrated `572b3eb2` with merged-head browser/file proof |
| Public path command builder | [#762](https://github.com/barocss/barocss/issues/762#issuecomment-6058752049) | Closed; native `40f4d686`, integrated `923d14ad` with merged-head browser/file proof |
| Raster Blob decoder | [#777](https://github.com/barocss/barocss/issues/777#issuecomment-6058711056) | Closed; native `0e621772`, integrated `bf2e93d6` with merged-head PNG/file/browser proof |
| Public rectangle handle | [#780](https://github.com/barocss/barocss/issues/780) | Closed; native `bba63a54`, integrated `93da9f16` with merged-head browser/file proof |
| Bounded URL image loader | [#785](https://github.com/barocss/barocss/issues/785#issuecomment-6060603443) | Closed; native `12187f28`, integrated `c9b73af8` with merged-head Node 22, HTTP/browser/file proof |
| Public host-shaped glyph run handle | [#787](https://github.com/barocss/barocss/issues/787#issuecomment-6060643047) | Closed; native chain `0ba1c19f`→`a11b50af`, integrated `dfe3df7b` with merged-head glyph/browser/file and all-atlas-byte proof |
| Public frame container handle | [#789](https://github.com/barocss/barocss/issues/789#issuecomment-6060756667) | Closed; native `7a70d609`, integrated `7c8b29ef` with merged-head clip/browser/file proof |
| Public line handle | [#794](https://github.com/barocss/barocss/issues/794#issuecomment-6060795019) | Closed; native `cd56d67c`, integrated `886eb20e` with merged-head line/browser/file proof |
| Bounded URL raster asset cache | [#797](https://github.com/barocss/barocss/issues/797#issuecomment-6061266431) | Closed; native `a8243cd2`, locally integrated `0ebd100f` with merged-head cache/HTTP/browser/file proof |
| Public sprite source rectangle edit | [#799](https://github.com/barocss/barocss/issues/799#issuecomment-6061327974) | Closed; native `49438eeb`, locally integrated `3273f88a` with merged-head crop/browser/file proof |
| Public sprite destination size edit | [#802](https://github.com/barocss/barocss/issues/802#issuecomment-6061413778) | Closed; native `4c8654e3`, locally integrated `000c9c9e` with merged-head size/browser/file proof |
| Public sprite image source switch | [#806](https://github.com/barocss/barocss/issues/806#issuecomment-6061883893) | Closed; native `a04454e6`, locally integrated `71f2edd0` with merged-head source/browser/file proof |
| Public display parent child reorder | [#808](https://github.com/barocss/barocss/issues/808#issuecomment-6062178705) | Closed; native `23444e6a`, locally integrated `63468aa7` with merged-head order/browser/file proof |
| Atomic cross-parent display child reparent | [#809](https://github.com/barocss/barocss/issues/809#issuecomment-6062211347) | Closed; native `5583ef3f`, locally integrated `fa253f8d` with merged-head reparent/browser/file proof |
| Host-driven sprite frame animation | [#838](https://github.com/barocss/barocss/issues/838#issuecomment-6062252409) | Closed; native `98232b6a`, locally integrated `5dc86e0b` with merged-head ticker, animation, browser and file proof |
| Bounded named sprite atlas catalog | [#843](https://github.com/barocss/barocss/issues/843#issuecomment-6062583708) | Closed; native `a3d174e4`, locally merged `33ab814f`, final verified head `0032f362` after consumer canvas-size repair; merged-head atlas/browser/file proof |
| Scene v7 sprite RGB tint | [#846](https://github.com/barocss/barocss/issues/846#issuecomment-6063214310) | Closed; native `2e9c70c5`, locally integrated `ac1e46b6` with separate merged-head Node 22, Chromium/WebGL2 v6/v7 and file proof |
| Public sprite sampling edit | [#849](https://github.com/barocss/barocss/issues/849#issuecomment-6063716386) | Closed; native `ad50fc68`, locally integrated `2bb924b9` with separate merged-head Node 22, Chromium/WebGL2 pixel/pointer and file proof |
| Scene v8 sprite additive blend | [#858](https://github.com/barocss/barocss/issues/858) | CLOSED; native `fb5ed025` [proof](https://github.com/barocss/barocss/issues/858#issuecomment-6063915139), local develop merge `096f5c5f` [separate merged-head proof](https://github.com/barocss/barocss/issues/858#issuecomment-6064001723) passed Node 22 build, types, changed probes and Chromium WebGL2 pixels, pointer and file reopen/edit flow |
| Scene v9 display-object visibility | [#862](https://github.com/barocss/barocss/issues/862) | CLOSED; native `9695b09b` [proof](https://github.com/barocss/barocss/issues/862#issuecomment-6064676584), local develop merge `1719837e` [separate merged-head proof](https://github.com/barocss/barocss/issues/862#issuecomment-6064800028) passed Node 22 build, types, focused probes and Chromium WebGL2 paint/hit/pointer/file reopen/edit flow |
| Public display-object transform setters | [#865](https://github.com/barocss/barocss/issues/865) | C2D-40 Wiki contract published before Issue; start from #862 integrated head `1719837e`; all public handles, strict rollback, compiled browser/pointer/file proof required |

Issue numbers show prepared work, not a forced order. Execute Canvas2D selects a ready owned Issue, freezes its exact API/file and refusal policy in the claim, implements it, runs one affected build and short real consumer, then reports the native result. Execute Integration alone adopts original deltas into `develop` and reports the merged-head check. Execute Canvas2D directly maintains this Wiki specification and creates its own Issues under the user's latest instruction; Planner receives only the created Issue numbers for awareness.

Canvas2D owns `packages/barocss-canvas2d/**` and `examples/canvas2d-scene/**`. Shared root, lock, static product policy and serial integration stay with Execute Integration. No Issue here authorizes a new Work, unrelated module edit, npm publication, product push, PR, deployment or release.
