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
