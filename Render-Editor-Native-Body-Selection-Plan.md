---
work_id: render-editor-native-selection
artifact_type: before-code-contract
status: ready_for_build
owner_role: Execute Render Editor
source_request: Keep implementing direct object clicks and a professional editor UI without stopping
last_updated: 2026-10-11
---

# Native Surface click selection and body Outliner

Parents #1029/#1048/#1049/#1443. Native1443 was adopted at f8a30694; actual local parent for this child is 4dc211ada8bdba54cbb8f708362445b5148b31c5. Isolated managed worktree /Users/user/.codex/worktrees/render-editor-native-selection/barocss, branch codex/render-editor-native-selection. Preserve live native-gizmo checkout/server/tab58 and every immutable prior receipt. All-state title searches found no matching Native Render selection leaf; existing1332 is Source1 and waits originalGPU1095. NativeViewer is the already admitted separate Surface route, not a substitute for that denied scene.

## Exact available provider and interaction

Use actual Viewer.pickGeometry({xCss,yCss},{kinds:['surface']}) on this same mounted Viewer/Canvas. Coordinates are continuous canvas-local top-left CSS, with no DPR multiplication, rounding, pixel-center trick, alternate aspect or renderer. Pick uses sampled Number posed triangles and actual backing aspect; it is approximate, two-sided and near/far clipped. ambiguous1e-6 may also arise on same-Surface triangle edges. Refuse ambiguous/foreign/unsupported/stale results; background preserves the mandatory editing target. Never call Viewer.select/selectGeometry or remove material to imitate highlight. UI row accent and genuine body's existing gizmo express local editing context only.

Only unmodified primary left click, maximum excursion <=3 CSS px, may query. Orbit/pan excursion, changed displayed camera, wheel/key navigation, resize/CSS/backing change, Escape/blur/cancel/lost capture, body transform capture/pending, dirty material/native/light input, dialog/File busy, lost/unavailable/disposed Viewer or changed accepted scene/mount/appearance owner refuses selection. Shared gizmo captures first; unclaimed Canvas/background input remains with existing camera controls. Adapter owns no second pointer capture. Capture-phase move consumes only subthreshold <=3 CSS px micro-jitter; exceeding3 permanently clears the click candidate and delivers the full accumulated delta to existing camera controls. Before a qualifying query, clear the click candidate, use the existing bridge.beginTransition() to end held camera capture, then bridge.endTransition() after the query; genuine drag navigation remains unchanged. Pick only after this release and recheck all captured authority before query and before routing target. CSS/ancestor transform, perspective, zoom, canvas border/padding and over-budget ancestry refuse; current ordinary canvas has none. No responsive viewport test.

Map returned qualified kind+display modelId+surfaceId through CURRENT Viewer.documentBodies and actual accepted preparation.entries, with complete native document/body/asset/revision/model/geometry/frame pins. Surface ID alone is insufficient because both real original assets share reference_panel. Require one matching visible material-bound Surface target. Capture exact accepted/preparation and host snapshot, actual displayed camera numeric fields, mount epoch/appearance token, rect/backing and mode availability. Pure mapping checks retain prior target on null/refusal and call no provider setters. Same-body click is no-op.

## Local target and UI

Host.selectTarget retains signature and changes ONLY local editing-context admission: forbid pose capture/pending, authored native/material/light dirtiness, disposed/unavailable. Allow pending viewCamera because changing active body is not authoring. Same body does not replace the local material store or emit/generate history. Keep accepted Native document, pending camera, raw data, camera/material/pixels, revision/history/saved status exact. File, material/gizmo authoring and Use/Restore camera guards otherwise remain unchanged; local-camera-aware pose authoring is outside this child. Dirty target changes remain refused with corrective text preserved, without implicit Apply/Discard or camera adoption.

Add a compact flat body Outliner above Source in the existing left column through an app-private portal; no MaterialEditor SDK layout API or fourth dock. Rows derive from real preparation.entries/body names/visibility/material targets. Only supported visible material-bound Surface rows are interactive; unsupported/hidden real entries remain labelled read-only. No invented collection hierarchy, Add Cube, Camera or Light placeholders. Replace the redundant Material target select in right Properties with the actual active body title. Canvas header also names that body. Direct Canvas click and Outliner row use the same local onTarget path; displayed active row follows successful host state, never optimistic state. PreserveSource textarea/raw draft, existing right material/light controls, complete files and dominant Canvas.

## Private APIs and owned paths

NEW native-scene-selection.ts exports resolveNativeSceneBodyPick(snapshot, ViewerState, ViewerGeometryPick|null):string|null and createNativeSceneSelectionInput(canvas, host, bridge, options):{reset():void;dispose():void}. bridge has getState/getEpoch/getAppearanceToken and pickNativeSurface(point):ViewerGeometryPick|null. options has canSelect():boolean, onTarget(bodyId):void, onStatus(text):void, onError(cause):void. MaterialPreviewBridge adds pickNativeSurface through actual Viewer only. No public package/schema/profile addition.

NEW NativeSceneOutliner({host,disabled,onTarget}) owns the private left-column portal and flat rows. Preview props add onTarget(bodyId); app's target handler checks pure local guards directly, including allowed viewDirty; no file guard bypass for authoring.

Owned NINE app paths only: apps/render-editor/src/{native-scene-selection.ts,native-scene-outliner.tsx,native-scene-host.ts,native-scene-controls.tsx,material-preview.tsx,material-app.tsx,style.css,native-scene-selection-flow.ts} and apps/render-editor/README.md. app_shell owns selection.ts and host selectTarget-only; studio_layout owns outliner/controls/style; cpu_session owns flow; primary owns Preview/App/README and private verification. No overlap, provider/SDK/manifests/root/lock changes, new Work, installation, product push/PR/npm/deploy/release. All helpers know peers share the checkout and preserve their edits.

## One bounded author check

Node22 affected app type/build and actual owned dependencies, preserving first failures. One source/emitted private CPU protocol flow qualifies real accepted native seed+TEN mapping, same-local no-op, dirty/refusal/stale/ambiguous/miss and event arbitration; declared mock input/Viewer query callbacks are not GPU/Canvas proof. Fresh actual-file child reconstitutes original source/material/body/pose/camera data.

ONE ordinary desktop real native UI: reference bootstrap/Create2assets -> actual SurfaceB interior click -> active row/header/material and original body mapping; selection alone keeps revision/history/material/frame -> background orbit -> row/direct target switch without Use view and with pending camera retained -> Restore view -> B gizmo -> B material change -> genuine FIRST Save -> physical selected-file Open/history reset -> actual body clicks/reedit -> SECOND Save. Check original source/TEN/material/camera/unselected pose, honest failed picks and exact complete authoring files. Observe shared handle and drag arbitration; no originalGPU52215 code/query, Source1332 workaround, global light entity implementation, raw framebuffer precision, broad resources/loss/parity/integrated acceptance or responsive tests. One immutable native aggregate to sole Integration after actual author evidence.

## Native author completion1465

Actual native4dc211ada8bdba54cbb8f708362445b5148b31c5 -> c4e7846cded0135b4a1847677e35a61733343114: one commit/nine app-only paths. First allfive dependency andapp builds0; Source344/dist0 and emittedsource0/dist225 protocol/freshfile flows0, actual UI Viewer click confirmed. NativeB click changes only editing target; accepted/history/camera/material/Viewer source/TEN/pose data compared unchanged. Real Orbit then rowA andCanvasB selection keeps the pendingcamera withoutUseview.2.24CSS jitter selectswithoutOrbit; background/invalidraw '-' keep target and correctivedata.

Actual sameCanvas CUA: B click -> B Move/material.5 -> genuineFIRST3/5285B/72bef5a84e70c2e55c539898989a800b5255e5a8c95e4a1459cc6d5305db924e -> physicalOpen/historyreset -> A/Bclick -> BMove/material.35 -> genuineSECOND5/5285B/dfc027734f105fae72e790073e697034684dad653ab5ac8ff719303ee93243cd. Originalsources/TEN/camera/light/Apose/material preserved by actual emitted file qualification0 and fresh FIRST child0. No consolewarn/errors orresponsivechecks. Evidence /Users/user/.barocss-ai/v3/render-editor-native-selection/report.md andcompletion.json; handoff-c4e7846c.json SHA550585d7af4310311a855ead50084b1d292b4b2d9f8c543aa9f835219ba4816d (46artifacts/11compiledappfiles). Nativeauthorcomplete; soleIntegrationadoption/integratedvalidation remain separate.


## Exact serial adoption, 2026-10-11

Native `4dc211ada8bdba54cbb8f708362445b5148b31c5` to `c4e7846cded0135b4a1847677e35a61733343114` was adopted at `0a7b174a7ae2e0bb59aedfc550c2bf557c49e829`. Root compared all nine app modes/blobs: exact. Integration delivered the merged-code notice to the author and Planner once. Native Source/emitted protocol, actual Viewer Surface clicks and physical Save/Open/re-edit receipts above are preserved. Stage: **merged; integration validation pending**. Current assembly-loss differences and original Source1 #1095/#1332 denial remain separate; no highlight/raster precision/global graphics or release claim follows. Existing #1471 is the author-selected numeric position/scale Inspector child, not a new kernel or resumed paused Render role.
