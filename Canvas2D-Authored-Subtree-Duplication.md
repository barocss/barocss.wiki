# Duplicate an authored Canvas2D subtree

Tracking: [#1425](https://github.com/barocss/barocss/issues/1425). Status: PLANNED new functional candidate; no helper implementation or run. Owner: Execute Canvas2D, under #664/#703/#660. Owner selects ready order and freezes exact names, paths and clean native parent before code. Do not interrupt current work or repeat already completed1392/1393/1394/1406/1410 flows.

## Actual gap and providers

At audited local Integration ebae6a1409467638b3c2aeaac7049991c368180e there is no public selected-subtree duplication operation. Public tree `snapshot`, `parseSceneJSON`, `stringifySceneJSON`, `createDisplayTreeFromScene` and individual factories copy/reconstruct complete Scene data but do not supply selected fresh-ID/asset remapping. Existing702/703/747/753/705 infrastructure is not this delivery; ALL-state subtree/duplicate/clone title audit found no matching leaf.

Current root exports actual SceneV29, NodeV29 and all seven node kinds. Public renderer `getImageAsset(id)` returns an independent Uint8Array pixel copy. Existing schema validation is internal and may be reused inside the package; do not invent a root-exported copyScene API.

## Proposed reusable CPU contract

Proposed `duplicateSceneSubtree(scene, sourceId, {nodeIds, assetIds, offset})` returns `{scene:SceneV29, duplicateRootId, nodeIdMap, assetIdMap}`. These are proposed names until owner freeze. Input Scene29 only for the first current-schema increment; preserve every admitted group/frame/rect/line/path/image/glyphRun field. Older schema migration and future versions remain separate compatibility requirements.

Duplicate exactly the selected node plus all descendants under its same parent, immediately after its original sibling in the authored array; root-level nodes follow the same rule. Preserve layer values, tie-order semantics, contextId/unit and all unrelated nodes. Require an exact caller-supplied mapping for every subtree node and every distinct referenced imageId/atlasId. Keys must match the complete selected inventory, no missing/extra mappings; new IDs unique, grammar-valid and absent from all existing scene node/context/asset references in their actual namespaces. Freeze map shape, descriptor/copy/error priority and budgets before code; no getter/coercion-based admission.

Apply only the declared parent-local logical-pixel offset to the duplicate root's transform.x/y. Preserve its remaining transform and descendant transforms/pivots, commands, fill/gradient/stroke, clips/masks, visibility/alpha, sampling/Sprite fields, complete glyph semantic text/quads/UTF16 ranges. Offset is not a world translation; no inverse mapping is fabricated. Revalidate the complete new candidate against unchanged current node/depth/geometry/coordinate/1MiB serialization bounds. Return independently owned copied Scene/maps; failures produce no partial result and never mutate input.

Asset mapping changes references, not pixel acquisition. Repeated references within the duplicate share the same fresh mapped ID; originals remain under old IDs. The host copies each original asset through public getImageAsset, registers independently copied data under fresh IDs in a candidate renderer, admits/renders the whole candidate and only then replaces accepted scene/host state. Current16assets/32MiB/device texture caps remain; full duplication may legitimately refuse. Shared mutable registry IDs are not independent duplication. Do not clone pointer capture/listeners/selection/history/font preparation/GL resources.

## Ownership and prototype checkpoint

New `packages/barocss-canvas2d/src/scene-subtree-duplicate.ts`, additive root export/README, package-local consumer/types/evidence. Freeze the actual finite path list before implementation. No schema/version, renderer, document-format, root/lock/workspace/static/policy changes. Integration alone reconciles exact aggregate deltas.

Node22 affected build `pnpm --filter @barocss/canvas2d build:library`; new focused consumer command and source/emitted declaration mapping must be frozen before code using existing package-local host conventions. One short real source/API plus physical Canvas/file flow: transformed subtree containing all seven admitted kinds and genuine image/glyph assets → Duplicate with exact fresh IDs → independently edit copied path/text/image → preserve originals/unrelated marker → genuine refusal for collision/map/budget → Save once → fresh Open restores both complete subtrees and mapped asset bytes → owned candidate/handle/listener cleanup. Test actual overlap/layer, parent-local offset, asset ownership and refusal retention; do not infer all device/performance quality from one fixture. No successful prior provider campaign replay.

Record native parent/head, actual affected build and executed consumer commands/exits, first failures, actual file/pixel/lifetime observations and separate Integration adoption. Public helper/result not yet implemented or qualified. Current #1254/#674 and broader units/readers/packed/archive/parity/full guards/gallery/performance/Review remain separately pending/deferred. No product push/PR/npm/deploy/release or permanent Work/schedule change.

## Further design-tool requirements

This is object duplication, not clipboard transport, cross-document paste, multi-selection/gizmo, constraint layout or a full Figma-class editor. Track those unmet outcomes in existing interaction/design-tool parents and create only genuine missing bounded children. Source geometry/text/assets and display resources remain distinct.
