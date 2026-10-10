# Canvas2D Sprite screen blending

Status: prepared C2D-83 Stage E functional candidate. Owner: Execute Canvas2D. No implementation, pixel or file acceptance is claimed. The owner chooses ready work; this is not a global priority or approval gate.

## User result and actual gap

A host can overlay a translucent highlight or glow texture on colored artwork using screen, retaining source RGBA, an editable Sprite handle and a native saved document. Existing normal/add blending and source-only RGB matrix cannot express this backdrop-dependent operation. Actual shared `06106f028b08fdb8141c10a96b729d58f311b3e2` has Scene27 and schema rejection for any image blend mode other than normal/add. Existing image shader emits RGB premultiplied by final alpha after source matrix/tint. Renderer changes additive factors for an image draw and restores source-over afterward.

Existing #858 is the completed additive operation; #1109 is the source RGB transform. All-state Canvas2D screen/blend title searches found no matching executable screen card. Native #1150 text-helper consumer changes no core Scene/renderer schema and is not a dependency. Pending #1115 Application initialization and #1052 atlas adoption are different workflows; preserve their claims and evidence.

## Proposed versioned public contract

- Add one strict Scene28 variant with image blendMode normal/add/screen. All previous Scene0..27 node shapes, admission rules and normal/add behavior remain unchanged. Older image Scene versions must not silently admit screen. Public latest display snapshots advance to28; older document reads retain their authority and upgrade only through the existing declared reconstruction rules.
- Sprite creation defaults to normal. Existing SpriteHandle.setBlendMode gains screen atomically, preserving identity, source asset, parent/order, transforms, hit settings and listeners. Invalid mode refuses without mutation. Freeze additive image/node/Scene28 types and current handle/snapshot return types before code; do not widen historical version types silently.
- Document envelope remains version1; it stores the real Scene28 and unchanged source image bytes/layout. Cold Open restores the mode, resources and editable handle; earlier native documents remain readable under their existing contracts.
- Reuse current source matrix/tint/opacity/sampling, image passes/programs/textures, clipping/masks and source-alpha hit testing. This is one Sprite mode, not group blend isolation, all-node filters, a new image decoder or a general CSS compositing engine.

## Blend semantics and implementation inference

Reference mathematics: [W3C Compositing and Blending, screen](https://www.w3.org/TR/compositing-1/#blendingscreen) and its source-over compositing formula. Screen mixes straight color channels as Cb+Cs-Cb*Cs. Combined with source-over and premultiplied inputs s=alphaS*Cs and d=alphaB*Cb, algebra gives output RGB s+d-s*d and output alpha alphaS+alphaB-alphaS*alphaB.

The premultiplied reduction is a design inference for our existing image output, not executed GPU proof. Proposed fixed-function RGB factors ONE_MINUS_DST_COLOR/ONE and alpha factors ONE/ONE_MINUS_SRC_ALPHA with FUNC_ADD can implement it without a new offscreen pass or shader. The author must verify actual canvas/framebuffer channel semantics and restore both RGB/alpha blend state before subsequent ordinary draws, including exceptional paths. No change to existing working channel/color-space or gamma semantics; no full browser-CSS parity claim. Preserve current normal/add alpha behavior, even though add has a different alpha policy.

## Ownership and observable prototype flow

Own only packages/barocss-canvas2d schema/display-tree/renderer/document/type exports/README and a new scoped consumer/recorded flow. Include only truly required library paths; image shader should remain unchanged unless an actual compatibility failure requires a tracked contract amendment. Freeze exact clean local parent, full owned paths, new version/type/error/copy rules, browser target and one flow before code. Root/lock/shared assets and other packages are not owned. Two helpers maximum, disjoint writes; primary owns the combined result.

Affected build command:

```sh
pnpm --filter @barocss/canvas2d build:library
```

One source/public/real WebGL2/file flow must exercise normal/add/screen over opaque and translucent backdrops, independent alpha-aware numerical oracle and real pixels, transparent source texel with pointer fall-through, matrix/tint/opacity and representative current clipping/mask behavior. Follow screen with an ordinary Sprite and Path to detect blend-state leakage. Change mode through the real handle, reject an invalid mode without source/tree/frame mutation, Save/Open the real version1 document and confirm original bytes/mode/IDs/pixels and restored handle editing. Read one genuine older normal/add document through current public reconstruction without relabeling its historical proof. Record the existing framebuffer quantization tolerance explicitly before pixel assertions; no relaxed oracle after failure.

Freeze exact focused source/compiled public-map commands at selection; one affected build and this short real flow suffice for the prototype. Preserve first failures, exact native parent/SHA and actual limits. Sole Integration adopts once and announces availability immediately; later integrated current UI/file/recovery and broad numerical/device/performance/package acceptance remain separately tracked. No broad suite/producer replay/gallery/pack/parity/Review, product push/PR/npm/deploy or additional Work/model/schedule.


## Tracked executable candidate

[Issue #1167](https://github.com/barocss/barocss/issues/1167) was created after c2f0592/published751ea47 preparation and the duplicate audit. Assignee easylogic, owner Execute Canvas2D. Scene28/core/public handle/document and one scoped real flow only. The author selects readiness/order and freezes the exact clean parent, public types, pixel oracle and actual browser command before code. Issue creation is not implemented screen support.
