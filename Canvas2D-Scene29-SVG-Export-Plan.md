# Scene29 public tree SVG export

## READY parallel implementation freeze: Scene29 SVG subset

Direct owner requests concurrent implementation. Integration reserves this new bounded Scene29 increment under existing #985. Original Scene24 native c731a0fd -> acb129d5 and its first failures remain immutable and pending separately; this change does not relabel that old gate.

Parent c07e56a2c8aba59f167aecc062eb6eefd4b3e2f9. Three transient implementation helpers share one isolated checkout, each with disjoint files. Integration alone runs final gates, commits and adopts shared develop. No active Canvas1317/1324 files are touched.

1. Export implementation: ONLY packages/barocss-canvas2d/src/svg-export.ts.
2. Fixture and public CPU probe: ONLY examples/canvas2d-scene/current-v29-svg-fixture.mjs and current-v29-svg-probe.mjs under that package.
3. Actual consumer and browser flow: ONLY consumer/current-v29-svg.html, current-v29-svg.mjs and current-v29-svg-flow.mjs.
Integration owns README and generated evidence/flow results.

Keep existing exportSceneSVG(input, logicalSize) result/error shape and exact Scene5 behavior. Add Scene29 representable solid group/path subset. Reuse actual validateScene/importSVG and original Scene24 implementation as reference, without schema/importer/renderer expansion or silently version-retagging accepted source.

Enumerate every current group/path field. Admit supported positive scale/translation/rotation, inherited visibility and alpha, evenodd/nonzero solid 8-bit-grid paint, default butt/bevel/empty-dash/default miter settings, sibling-index layer and importer-compatible IDs. Flatten inherited paint alpha/visibility only by an explicit mapping supported by existing importer. Retain hidden geometry/IDs only where actual imported paint/hit semantics agree. Refuse masks, hitArea, nondefault hitMode, nonzero pivot, signed scales, gradients, unsupported stroke, image/text/frame/rect/line or other later semantics. Respect actual generated wrapper IDs/depth/nodes/path-command/size limits; importer qualification must happen before returning success. Reject unsupported source with useful diagnostics and malformed/accessor source with existing errors/getter0.

One meaningful source-first public-tree -> SVG -> unchanged importer -> public-tree CPU flow, affected Node22 build/type check, and the same emitted flow. One real browser flow: create/edit current tree with transformed group/solid paths/hidden controls, export/download original SVG, actual file Open, compare bounded paint/hits/IDs under explicit normalization, edit original and repeat Save/Open once. Unsupported/refusal preserves source/tree/data/accepted frame. No broad SVG/device/parity campaign, source-editability/all-version/general-feature claim or publication.

Preserve first failure and fix narrowly. Exact scoped native parent/child, actual gate logs and code availability are distinct from current integrated acceptance #1254/#674. #1247 broader docs and #801/629/Release0.12.2 stay unchanged.


Published before-code contract: https://github.com/barocss/barocss/issues/985#issuecomment-6098616908 .

Isolated branch: codex/integration-svg-scene29. Current implementation helpers own disjoint exporter, fixture/probe and consumer/flow files. No current-head acceptance is claimed before executed gates.
