# Native viewport shortcuts: before-code contract

Owner: Execute Render Editor. Parent: 1b0012b036331436d2fef76ee0b3e411292279b0, the clean completed Native workbench aggregate. Sole Integration adoption of this parent is separate and pending. Do not change shared integration, root, lock, dependencies, provider or file schemas. Preserve current Native Surface and original Source-profile behavior. No responsive tests.

## User outcome and public seam

The focused Native Canvas selects Move with W, Rotate with E, Scale with R and frames the visible scene with F. Click the Canvas to focus it. The real toolbar remains available. Existing Ctrl/Cmd S/O/Z and handle Arrow/Enter/Space/Escape behavior remain unchanged. No XYZ selector toolbar is added.

Add optional GizmoSurfaceProps viewportShortcuts?: boolean (default false) and onFrame?: () => void. Reuse the existing key listener, mode callback, gesture/retained/pending/disabled/localHelp state. No second global listener. Only the focused supplied Canvas or a handle belonging to this same SVG is eligible. Ignore composing, repeated, modified Ctrl/Meta/Alt/Shift keys and all text fields/menu/button/foreign targets. W/E/R use the same enabled mode action as existing buttons and clear hover/focus/notice. They do not mutate document/session/history. F calls the provided current callback once. Disabled, active gesture, pending preview, retained refusal or local transform Help blocks all four; existing Escape cancellation takes precedence. An absent callback does not consume F. Opt-out/default Source callers retain exact old behavior.

NativeSceneGizmo opts in and receives onFrame from MaterialPreview's existing fit function. Native Canvas gets tabIndex=0 and focuses on its own pointerdown without scroll. A hit captured by GizmoSurface also focuses Canvas when opted in, because its capture handler can stop React bubbling. Native-only Frame aria-keyshortcuts and transform mode aria-keyshortcuts communicate the actual bindings. Canvas focus does not alter geometry, accepted camera or selection; existing pointer arbitration remains. F uses existing actual Viewer fit/refresh/host.observeView and permits ordinary corrective drafts as existing Frame does, while pose/dialog/unavailable guards remain. Do not introduce a second camera/provider/control implementation.

## Exact six owned paths

- packages/barocss-render-editor/src/gizmo-surface.tsx: app_shell helper owns additive optional shortcut handling/ARIA/focus only.
- packages/barocss-render-editor/README.md: root owns additive public contract documentation.
- apps/render-editor/src/native-scene-gizmo.tsx and material-preview.tsx: studio_layout helper owns Native opt-in/current fit bridge/Canvas focus/Frame ARIA only.
- apps/render-editor/src/material-app.tsx and README.md: root owns Help and user documentation only.

All agents share the isolated managed worktree with disjoint file ownership. They are not alone; no peer reverts, helper builds/GUI/commits/remotes or shared root edits. cpu_session may inspect lifecycle/guards read-only. Root owns SDK+app affected builds, actual GUI, receipts, sole native commit and handoff. Dependencies are identical parent trees: retain own checked dependency dist; rebuild only changed SDK and app. No new low-impact mode/CSS implementation-mirroring tests and no old full source/emitted campaign.

## One actual desktop flow

Production Create Scene→physical Open genuine1501SECOND18. Background Canvas click focuses it. W/E/R update the real mode toolbar/actual handle labels with accepted revision/camera/data unchanged. F invokes the real local fit and retains authored camera/history/source. Numeric or Source typing containing these letters keeps corrective text and does not change mode. Local transform Help blocks shortcuts; closing Help restores focus. Escape/Arrow old handlers are preserved by source review; do not replay all prior gesture campaigns.

Use W then one real Move X drag through the same actual projected handle. One release creates19 and preserves new q/nonuniform scale/other objects/materials/source. Genuine FIRST Save19→physical OpenFIRST19 resets history and restores complete authored data/camera; keyboard E/R still selects mode on the same Canvas. Capture actual DOM/screenshot/console/download bytes and public Native codec/appearance qualification with exact allowed translation/revision delta. One affected SDK build and one app build, with first failures preserved. This proves the Native shortcut consumer only; original Source1 picking, generic authored mesh, UV/animation/light entities, framebuffer/loss/resource/global1254/674/parity/publication remain separate.


---

# Focused Native viewport shortcuts — #1506

Native implementation and one actual desktop flow are complete. Parent1b0012b036331436d2fef76ee0b3e411292279b0→native1feed250f1eb328d86272403a0aa201aebd74456. One clean commit/six owned paths; branch codex/render-editor-native-shortcuts. Sole Integration adoption and current integrated acceptance are separate.

Optional GizmoSurface viewportShortcuts defaults false; onFrame is optional. Native opts in. Focused supplied Canvas/same overlay handle uses W/E/R for existing mode action and F for the existing real fit callback. Composing/repeated/modified/foreign/editable/menu/dialog targets and disabled/gesture/pending/retained/localHelp states are guarded. Native Canvas clicks and captured hits focus without scroll. Source defaults remain opted out; old Escape/Arrow/Enter/Space and Ctrl/Cmd Save/Open/history are preserved. No new listener, renderer, file schema or dependency.

## Executed evidence

- Node22 FIRST affected SDK build:0; FIRST app build:0. Logs builds/sdk-first.log and app-first.log. Same provider dependencies/779 parent compiled files retained, then changed SDK rebuilt. No old full source/emitted/gizmo campaigns or responsive tests.
- Actual IAB3/tab67/production http://127.0.0.1:52129/material.html; Canvas1023×561.5/backing2046×1123. Physical Open genuine1501SECOND18. Real background click focuses Canvas. E→Rotate Z, R→Scale Z, W→Move; full observed accepted/camera/history state before/after modes is equal. F invokes actual local fit, not authored camera Apply.
- Position X typed r remains r, mode staysMove. F while invalid retains corrective raw/invalid flag/rev18. Explicit Discard restores. Transform Help blocks E/F; observed full before/after state equal. Close Help restores its button focus.
- First driver mistake is preserved: a supposed second background Orbit420,220→430,225 hit A's projected Move Y after Discard, accepting19 and moving A-Y to−87.66871681255495. Intended W/newbody Move X695,436→719,438 accepts20, X3192.4660983420013 with q and scales retained. Physical first-unintended-a-move.native-scene.json20 remains as first witness. Product code was not repaired; no successful gesture replay occurred.
- A-Y is restored through genuine numeric−0/Apply21. Corrected genuine FIRST21 Save→physical OpenFIRST21 clears history and restores authored camera. E/R still work, F frames actual scene. Current original A/B and new q/scales/materials are retained. Frame/keyboard changes stay local.
- Prepared file verifier's guessed19 revision was amended before its first execution; preparation-amendment.json records actual18→19accidentalA→20intendednewbody→21Arestored. Actual emitted public codec/completeNativeAppearance file reader FIRST execution passed: ownSDKsrc0/dist225, browser globals0. Exact whole baseline18→FIRST21 comparison allows only newbodytranslation and outerrev21, including actual A-Y negative zero. Original source/TEN/assets/nativeCADrev4/B/q/scale/material/light/authoredcamera remain exact. CPU reader is not GUI or GL proof.
- Corrected FIRST7266B/rev21/SHA2564285988f1944870dcd6b4431c1738d0f09c56ec7df53c5ef56890e77cc5fc07c, actual /Users/user/Downloads/second.native-scene (4).json. File-only receipt and actual GUI snapshots are separate. Browser warnings/errors0. Guard/lifecycle static audit has no concrete blocker.

Artifacts: before-code.md; retained-dependency-dist.json; guard-audit.json; preparation-amendment.json; file-qualification-first/receipt.json/metafile/public-consumer; builds; browser/mode-state.json, guards.json, after-move.json, corrected-state.json, open-state.json, final-state.json, final-dom.txt, final.jpg, console.json, first-unintended-a-move.native-scene.json and first.native-scene.json. Native author topology/material source/global light/backend are unchanged.

No original Source1 picking, generic authored mesh/UV/animation/multilight, framebuffer RGB, loss/resource, global1254/674/full1048_1049/commercial parity/publication is qualified. Live old tabs/hosts/receipts remain preserved. Parent1501 is actually adopted as01abac97 with exact five blobs/path delta; native ancestry is not included in that new local adoption commit. Initial ancestor audit assumption exited1; corrected fixed blob/path audit passes outside its immutable manifest.

Next owner-request design assessment is existing1507: compare internal Shader workspace with a separate app and record source-backed shared/asset/transaction/provider boundaries. This creates no new product or backend.

Immutable handoff-1feed250.json SHA25684450dd2efccb8721ab066003347e065d741698baa0b36fd1ddcc6fbdd99a249;6owned/22artifacts/81SDK+app compiled.
\n\nActual adoption d1a52b89b615c8e0e1acb4038ae12de838477510: six native1feed250 blobs and exact six-path delta independently checked; native ancestry false because adoption is a new local commit. Receipt actual-adoption-d1a52b89.json outside immutable handoff. Changed SDK was freshly built;710 unchanged provider files retain pinned bytes. Stage: merged; integration validation pending.\n