# Canvas2D: direct quadratic and cubic path control editing

Tracked implementation: [#1370](https://github.com/barocss/barocss/issues/1370). Planned scope and actual implementation receipts remain separate.

## Product outcome and evidence

Select an authored quadratic or cubic path, drag its control points, undo/redo the completed drag, save/open and edit the restored original commands. This is a real design-tool interaction rather than another detached image filter.

Planned example leaf under #664/#660. Fresh all-state searches found no direct path-control editor. Closed #669/#760/#762 provide command/render/handle/build APIs; #703 covers object transforms, not Q/C control-point authoring. Preserve all existing native image/Unicode/sampling work and its actual evidence. Canvas chooses ready order.

## Actual providers and scope

At inspected b97647a7: PathHandle.setPath, copied path commands, toLocal/toWorld, native scene validation and public renderer admission, document-v1 Save/Open and existing examples/canvas2d-scene/scene-history.mjs.

Canvas owns proposed new consumer/path-edit.html, path-edit.mjs, optional pure copied-command adapter and narrow typed/example/evidence files. Reuse the existing host styles and history/file/lifecycle code. No core/schema/tree/renderer/scene version or public primitive API change is needed. Exact parent, paths, command limits, error/status and one actual flow are owner-frozen before code. Primary owns final host/export/docs/build integration; helpers own disjoint adapter, host and flow files.

## Coordinate and editing contract

Two original paths and one unrelated object form the fixture. Select one path and one Q control or either C control. Edit only that copied command's control coordinates in local logical pixels; retain node ID, other command values, paint, transforms, parents, source order and unrelated objects.

Convert DOM CSS points through the actual view/backing/DPR mapping, then the existing toLocal inverse. Use toWorld for control overlays. Freeze whether the first host has a fixed view or supported pan/zoom; do not treat screen coordinates as path-local coordinates. Singular or changed transforms, resize and stale generation cancel/refuse rather than clamp or invent coordinates. Handles are host overlays, excluded from document files.

Keep current native path command/coordinate/scene/history/file caps. No smoothing, degree conversion, snapping, arbitrary point insertion, topology/fill changes or new numerical certificate. Use actual document canonicalization rules; do not promise signed-bit preservation if the existing codec normalizes a number.

## Candidate, drag and history lifecycle

Capture accepted document/path/control/generation at pointerdown. Construct and validate a copied candidate tree before changing accepted CPU state. Preview through the actual renderer admission; commit accepted tree and one history entry only for a completed successful drag. Do not mutate the live accepted PathHandle before candidate admission.

Freeze actual public renderer presentation/failure semantics. If update/render is not a combined transaction, explicitly retain/restore the accepted candidate and report recovery failure; no invented pixel-retention guarantee. Malformed coordinates or over-cap commands retain previous accepted commands/frame and corrective draft. Escape, pointercancel, lost capture, blur, scene replacement or viewport/transform change must leave no partial history step. Dispose releases exact listeners/overlays/owned resources; late callbacks cannot edit disposed state.

## One observable completion flow

Start with two native Q/C paths plus an unrelated object, including one nontrivial existing transform. Drag each supported control and observe changed curves; undo/redo the completed command edit. A real invalid-coordinate candidate is refused with accepted state retained. Save once, separate actual chooser/Open into a fresh tree/renderer, compare complete commands/IDs/paint/transforms/unrelated object under the actual file policy, then edit the restored path. Verify existing fill/hit behavior and exact owned disposal.

One affected build and one actual source/emitted/browser/file flow with selected declarations, original failures and clean native SHA. Broader geometry, glyph shaping/caret/IME, device/performance/packed/whole-gallery campaigns remain separate. No new Work, remote fonts or publication.
