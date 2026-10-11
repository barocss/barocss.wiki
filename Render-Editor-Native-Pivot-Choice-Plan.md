---
work_id: render-editor-native-pivot
artifact_type: before-code-contract
status: ready_for_build
owner_role: Execute Render Editor
source_request: Continue 3D editing and explain/fix the floating origin through explicit pivot choice
last_updated: 2026-10-11
---

# Native Origin / Bounds center pivot

Exact native parent6ab32d152940d6b220c677b93bb752013fd57548, completed1531 proof. Isolated managed /Users/user/.codex/worktrees/render-editor-native-pivot/barocss, branchcodex/render-editor-native-pivot. Sole Integration adoption/currentRoot acceptance separate. Preserve old user67/52129, new1531tab68/server and all source/pose/file proofs. No source recentering, CAD/provider/root/lock/dependency/schema/newapp changes, or responsive tests.

## Public API and mathematics

Export RenderNativeSceneGizmoPivot='origin'|'bounds-center'. Add an optional final pivot argument default'origin' to prepareRenderNativeSceneGizmo and deriveRenderNativeSceneGizmoPose. Existing calls and Source1 behavior keep original math. Invalid modes refuse DOCUMENT_INPUT before extra bounds work.

For bounds-center, use actual authored.native + bodyId through public createCadGeometryReference/queryCadDocumentBounds/validateCadDocumentBounds; take owned boxCenterMM c. Bounds are original positive-rational control-hull bounds, not tight extrema, mass center or exact Surface centroid. Geometry/source remain authoritative. Never derive pivot from fake triangles or copied renderer internals.

Use existing public prepareEngineScene group worldMatrix with UNIT scale to obtain the real normalized quaternion rotation. Authored q stays original; no q normalization/storage rewrite or second rotation kernel. Scale c in original mm by current native S manually, rotate with the public unit-scale matrix, then pMM=t+R*S*c. Convert to scene units ONCE for projection. Existing local axes and captured camera remain. Public EngineScene scale limits must not narrow Native scale .001..100, so the rig itself stays unit-scale.

After a non-noop Rotate or Scale, preserve pivot via t1=t0+R0*S0*c-R1*S1*c; use the same public rotation matrix for each q. Compensate each changed nonzero offset component only, preserving original zero/-0 where offset is identical. Local/world Rotate composition remains existing Hamilton order; XYZ scale changes one original component, All multiplies all three. Move keeps original world translation delta. Noop from==to skips compensation and keeps all original numbers/q/-0. Original-origin mode is bit-identical old behavior. Full resulting Native appearance re-admission retains actual numeric/F32/camera/pose limits; translation outside±10000mm or any real provider refusal preserves original authored data. No clamp or fallback to origin.

## Actual UI lifecycle

Shared GizmoSurface adds optional onTogglePivot?:()=>void. A provided pivotLabel remains read-only span unless this callback is supplied; then existing toolbar displays a guarded Pivot button. Disabled/active/pending/retained/localHelp blocks it. Default Source callers unchanged. No new global listener or key binding.

Native app defaults local pivot to bounds-center so this original offset Surface receives a centered tool. Pivot button explicitly switches Bounds center / Object origin. The choice is local UI, excluded from files/history, and does not move the body. Preserve it across normal same-component file/layout/history changes. Native Capture freezes pivot mode with document/body/camera/mode/space/viewport; forbid switching during capture or refused pending preview. Snapshot/raw/busy guards remain. Shown preview recomputes the source-bound point against its actual preview pose; compensated Rotate/Scale keeps that point fixed. Label/help distinguishes bounds-box center from original origin and warns bounds center need not lie on every curved Surface. Position fields still describe original body-origin translation, which legitimately changes under compensation.

## Exact nine owned paths

- packages/barocss-render-editor/src/native-scene-gizmo.ts: studio_layout owns public pivot query/projection/compensation ONLY.
- packages/barocss-render-editor/src/gizmo-surface.tsx: app_shell owns guarded optional pivot button ONLY.
- apps/render-editor/src/native-scene-gizmo.tsx: app_shell owns local pivot state/capture and label/help wiring ONLY.
- apps/render-editor/src/native-scene-pivot-flow.ts: cpu_session owns focused source/emitted/public file protocol proof ONLY.
- packages/barocss-render-editor/src/index.ts, packages/barocss-render-editor/README.md, apps/render-editor/src/material-app.tsx, apps/render-editor/src/native-transform-inspector.tsx, apps/render-editor/README.md: root owns export/help/origin-position clarification/docs and all gates/GUI/commit/handoff.

Agents are not alone; preserve peers. Helpers no builds/GUI/commits/remotes/deps/provider edits. Root checks exact parent five package trees and retains qualified1531 compiled providers, then rebuilds changed SDK and app once; no old full campaigns. Meaningful new maths/protocol tests are required, not label/CSS mirrors.

## Focused proof and one actual flow

Use real1531SECOND32 as original file. CPU source and actual five emitted maps prove public CAD center/control-hull report, old omitted/default origin parity, different projected pivots with unchanged input, analytical source plane c=[0,-550,0], independent normalized matrix/geometry witnesses, asymmetric/nonuniform/q and local/world Rotate/XYZ/All scales keeping derived world center within bounded binary64 tolerance, Move delta, .001 scale, noop -0/rawq preservation, invalidmode/ref/source/pose/domain/F32 refusal with original input unchanged. CPU is not pixels.

Normal desktop new production NativeCreate→physical Open32. Default Bounds center visibly places pivot at this planar Surface center. Toggle Origin shows the actual offset origin; toggle back leaves whole accepted32/raw/history/camera equal. Tight Fselected now centers geometry and its tool. One real local Rotate release→one real Scale Y release preserves original CAD Source/otherbody/material/light/camera and captured center with legitimate translation compensation; All behavior is separately CPU-qualified. Genuine FIRST actual revisions→physical fresh Open/historyreset→one further supported pivot Scale/parameter reedit→SECOND. Qualify whole native files, all TEN and exact allowed pose/material deltas, original q/source/-0 preservation where unchanged. Invalid input/cancel/pending guards retain corrective state. Record actual screen center and binary64 state separately; no exact framebuffer/geometry error certificate. Preserve first failures and old denials/current1254/674/full1048_1049/mesh/animation/light/resource/parity/release gaps.


---

# Native Bounds-center / Origin pivot — #1535

Native verified: parent6ab32d152940d6b220c677b93bb752013fd57548→5f74d78a. One clean nine-path commit on codex/render-editor-native-pivot. Actual sole Integration/current acceptance remains separate.

Public RenderNativeSceneGizmoPivot optional finalargument defaults origin, preserving existing API and Source1 math. Bounds-center uses real CAD reference/query/validated boxCenterMM and public GPU normalized UNIT-scale group rotation matrix; original q is not normalized for storage. Rotate/Scale compensate t0+R0S0c−R1S1c to retain chosen world point. Move unchanged. Noop/equal offsets retain original bits/-0. Full Native appearance admission preserves original range/F32 refusals. No source recentering/new rotation kernel/provider/schema/dependency change.

Native app defaults Bounds center, with guarded Pivot button to Object origin. Choice is local and excluded from files/history. Capture freezes enum and uses actual preview pose; active/retained/localHelp guards prevent switching. Origin position fields are explicit because compensation legitimately changes t. Control-hull box center is not a mass center, tight extrema or certified Surface centroid; it can lie off curved Surfaces.

## Executed evidence

Same exact five parent package trees/all853 qualified1531 compiled bytes checked and retained, not new dependency qualification. Changed SDK FIRST0/App FIRST0. Final focused-flow strict types0 because the new flow was saved9seconds after App FIRST completed. No product repair/gate replay. Source FIRST376/dist0 and emitted FIRST0/dist239 passed;7named refusals/browserglobals0. Real CAD c=[0,-550,0]/hull report, known90deg/independent normalized-quaternion/public-unit-matrix and primitive point/normal witnesses; old default/explicit Origin parity, distinct projections, local/world RotateXYZ, ScaleXYZ/All, Move100mm, native.001/nooprawq/-0/realF32 source retention and bounded declared host preview/history/raw/Cancel-retry protocol. Matrix center tolerance1e-8mm and independent quaternion tolerance2e-4mm are bounded CPU witnesses, not global geometry/display certificates.

Actual IAB3/tab69/52133 normaldesktop NativeCreate→physical original32 Open: centred tool lies on this planar Surface. Toggle Origin shows offset and toggleback gives full observed state equality. Fselected centres the geometry/tool. Actual Rotate Z582,393→604,402 accepts33 with q+compensated t; actual Scale Y531,306→537,288 accepts34 with Sy2.1149747388184443+compensated t. Projected center remains[511.49998932561726,280.75002385512744] within observed rounding. This plane has constant localY, so normal-axis scaling changes authored pose/compensation while its plane footprint stays fixed; subsequent ScaleX proves displayed extent change.

Genuine FIRST7383B34→physical fresh Open34 clears history/restores authored camera and keeps local Bounds mode. Invalid Source remains exact through Origin/Bounds toggles; explicit Discard restores; Pivot button disabled in transform Help. Actual Scale X579,413→597,424 accepts35/Sx1.009080550181772 while q/t and pivot remain. Genuine SECOND7382B35. Browser errors/warnings0, no viewport/responsive override. Existing user67 and1531tab68/hosts preserved.

FIRST SHA2562cfb85d45d58f35ed9f648e3d0e190bebd96c3593ebb1a4e63d927295cc96fab; actual /Users/user/Downloads/original.native-scene.json.
SECOND SHA256730a91810747b5b35be9510a9b85952a81732c1a45baeab6140b21675ec01276; actual /Users/user/Downloads/first.native-scene (12).json.

Actual public emitted Native codec/appearance FIRST file qualifier passed with dynamic observed real34/35 poses. Whole-object comparison preserves original source/assets/TEN/otherbody/material/global light/authored camera; only selected observed pose and outer revisions differ. Source-bound center invariant verified independently after reconstruction. No guessed revision or GPU-buffer file substitution.

Artifacts: before-code, retained-dependency-dist, FIRST SDK/App/final-flow-types logs, source-first/emitted-first/files-first receipts/metafiles/actual bundles, browser/original/first/second genuine files, toggle.json, rotate.json, first-state.json, open-state.json, observed.json, second-state.json, final-dom.txt, console.json, receipt.json and actual final.jpg. No first product/runtime failure occurred; expected refusals retained in CPU receipts.

Original graphics denials/general mesh/topology/animation/light/UV/resource/current1254/674/full1048_1049/parity/publication remain separate. This is real Native pivot authoring on the qualified Surface route, not full Blender parity. Parent1531 actual c3b83f6c has eight exact blobs/path delta independently verified outside its immutable manifest. Current child still awaits sole adoption.

Immutable handoff-5f74d78a.json SHA256da7ee5f7e14517bcc3070419d15b86c6e7cdc510c564c4a0b66968f08d4ae24d.


## Exact local adoption independently verified — 2026-10-11

Author inspected fixed local `82ac4c4d356d9d4c4d22640c51c0869848b12ecb` for native `5f74d78a5a3a71651383948b9ad2fd85e86cca86`: all 9 native path blobs and exact aggregate path delta match. Receipt `/Users/user/.barocss-ai/v3/render-editor-native-pivot/actual-adoption-82ac4c4d.json`. Code is available locally. This fixed-commit audit is not a current Root UI/build/recovery pass; #674 remains separate. Original immutable native manifest and prior failures are unchanged.
