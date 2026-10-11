---
work_id: render-editor-1443
artifact_type: before-code-contract
status: ready_for_build
owner_role: Execute Render Editor
source_request: Continue the professional 3D editor with native body gizmos and the complete light and file flow
last_updated: 2026-10-11
---

# Native body gizmos: frozen before code

Issue: https://github.com/barocss/barocss/issues/1443
Parent: c93ede744525753b32a608e63ed20b25aedef394 (verified local Integration checkpoint; later Integration commits are not adopted into this author checkout).
Worktree: /Users/user/.codex/worktrees/render-editor-native-gizmos/barocss
Branch: codex/render-editor-native-gizmos

## Owned paths and shared reuse

SDK: packages/barocss-render-editor/src/{gizmo-surface.tsx,gizmo-projection-common.ts,native-scene-gizmo.ts,scene-gizmo.tsx,scene-gizmo-projection.ts,index.ts,react.tsx}; package README.md. App: apps/render-editor/src/{native-scene-host.ts,native-scene-gizmo.tsx,native-scene-controls.tsx,material-preview.tsx,material-app.tsx,style.css,native-scene-gizmo-flow.ts}; app README.md. Private verification artifacts live outside the checkout. No manifests, lock, GPU/CAD/Viewer code, shared policy or original source assets change.

The existing SceneGizmo SVG and pointer arbitration become a typed GizmoSurface adapter seam. Its generic capture owns listeners, RAF, pointer capture, hover/focus, keyboard, 3 CSS px motion threshold, Escape/blur/resize cancellation, and the existing markers. A typed private capture token belongs to the adapter. Existing Source1 controller, Euler writer, numeric property policies, labels and test IDs remain their Source adapter. Shared projection must keep handle geometry and its depth WeakMap/hit test together. This extraction is necessary to reuse the existing event and projection behavior without synthetic Source1 bodies.

## Public additions and exact units

SDK root adds prepareRenderNativeSceneGizmo(document, bodyId, camera, viewport, mode, space) and deriveRenderNativeSceneGizmoPose(document, bodyId, camera, viewport, mode, space, key, from, to), returning existing RenderSceneGizmoPreparation and genuine RenderNativeScenePose respectively. space is explicitly 'world' or 'local'; no new file schema/profile. Scale requires space='local' for axis and uniform handles; world Scale is refused because Native SRT has no world affine/shear scale intent. React subpath adds GizmoSurface and its typed adapter props/action result, with capture/isCurrent/preview/finish/cancel/subscribe callbacks. These do not accept a fabricated Source primitive.

The selected body must be an original visible material-bound Surface with actual native body/asset/revision/TEN pins. UI reuses Material target as local editing context; no selection/highlight/picking promise. Native source origin is the pivot: translationMM * display.mmToSceneUnit, authored XYZ and existing Y-up contract. mm conversion occurs once. Move UI uses world axes, Rotate and Scale use local axes; an XYZ selector toolbar is not added. Original positive nonuniform scale components are independent; uniform handle scales all three. Empty display poses remain empty for zero-motion and expand to all selected original body identities only for a real edit.

Actual public validateMeshCamera/prepareCamera supply projection at actual backing aspect. Actual prepareEngineScene group-only unit-scale quaternion rig supplies axes; native scale .001..100 must not be passed into EngineScene .01..100 scale admission. No private provider rotation imports. The narrow adapter computes axis-angle sine/cosine and Hamilton quaternion multiplication: World delta * original, Local original * delta. It neither normalizes nor clamps input. Final quaternion/translation/scale must pass actual native appearance preflight, including unit quaternion 1e-9, ±10000mm translation, .001..100 scale, coordinate/normal/F32 limits.

Inherited bounded projection: CSS dimensions <=16384, real backing <=4096 and 4194304 pixels; rotate <=2048 per backing dimension; <=4 handles, 64 ring segments, 80 CSS px/radian, ring determinant >=24, projected axis >=4 CSS px, 12 CSS px origin exclusion. Near/horizon/off-canvas/degenerate axes refuse. Hit selection uses nearest CSS segment distance then actual depth/front/stable key. No generic scene pick fallback or ambiguous body retargeting.

## App transaction and lifetime

NativeSceneHost private methods: beginBodyPosePreview(bodyId): opaque object; previewBodyPose(token, pose); applyBodyPosePreview(token); cancelBodyPosePreview(token). Snapshot adds poseGestureActive and posePreview (selected body and last successfully presented pose, or null). setPresenter retains its first callback argument and adds an optional presentation-owner reader. MaterialPreviewBridge adds getAppearanceToken(): object, replaced on every successful whole appearance replacement and loss/unmount. Capture stores host/native/material authority, accepted object, original body/pose, presenter and owner token. Own successful previews update expected owner; other owner changes invalidate without restoring an old frame.

Begin requires clean available authority; capture itself blocks target/material/light/camera/File/history/Help changes and invalidates asynchronous Open. Preview constructs the complete temporary document from captured accepted authorship, validates with prepareRenderNativeSceneAppearance and presents through the existing one Viewer.replaceNativeSceneAppearance call. It does not stage SDK raw text, advance revision/history or replace material draft stores. Accepted source, pins, materials, light, camera, context, visibility and all unselected poses remain exact.

Release restores accepted actual appearance before staging the final pose and committing one genuine SDK candidate through commitRenderNativeSceneAppearanceCandidate. Only successful real commit replaces local material store/history. No-motion or return-to-origin restores without history. Cancel restores while host/owner authority remains current; rectangle equality is not required for resize cancellation. Failed restore retains pending preview and blocks editing. Final commit refusal after successful restore retains corrective SDK draft for Apply/Discard. Loss/unavailable/dispose invalidates capture without falsely claiming restoration. Reentry, foreign/stale/used token, invalid pose or async presenter refuses. The shell release/cleanup must not silently abandon a refused pending preview; expose retry/cancel status.

## One bounded actual flow and claims

Build actual affected dependencies, SDK and app with Node22, preserve first failures. Source and emitted flows exercise actual seed/appearance/session APIs with Move X, local quaternion Rotate, independent Scale X plus uniform, zero-motion, stale/reentry/failed preview and failed cancel retention. CPU callback protocol evidence stays separate from graphics. Narrow Source1 regression covers existing Move/Rotate/Scale math and extraction compatibility.

One ordinary current desktop GUI: reference bootstrap/Create two original Surface assets -> select B using existing target -> physical Move/Rotate/Scale handles -> existing global direction light edit -> whole Undo/Redo -> actual FIRST Save -> physical selected-file Open/history reset -> fresh body manipulation -> actual SECOND Save. Qualify genuine files in a fresh emitted process, with original source/pins/materials/camera/unselected poses and monotonic revisions retained. Same mounted Canvas. No responsive/alternateviewport tests. Capture actual screenshot and observed errors.

Light objects #1445, original denied GPU52215/#1095 picking, generic graphics #1183/#1184, native UV rendering, first mount, full loss/recovery/resource/parity and integration validation are separate. No product push, PR, npm, deployment or release. Sole Integration receives one immutable native aggregate after author verification; code availability and integrated UI acceptance remain separate.

## Before added seam: emitted bundle depth ownership

Actual library build bundles root index and React subpath independently. A module-private projection WeakMap therefore has two runtime instances in emitted consumers. Before editing this correction, extend the frozen additions with root export of the existing hitTestRenderSceneGizmo(preparation, CSSPoint): RenderSceneGizmoHandle|null. GizmoSurfaceAdapter requires hitTest(preparation, CSSPoint) so the adapter invokes the exact preparation module's hit test. Source adapter supplies its own React-bundle callback; Native app supplies the actual SDK-root callback. No new handle field/symbol, depth registry/global or file schema is introduced. Qualify the actual emitted SDK-root prepare/hit pair and React adapter seam; source tests alone cannot establish cross-bundle depth ownership.

## Native author completion

Native c93ede744525753b32a608e63ed20b25aedef394 -> 0c97b36109095690ec75c44ce7d0e1157b2e8411, one commit/sixteen owned SDK/app paths. Author GPU/CAD/Interop/Viewer/SDK/app builds and actual Source/emitted/fresh-file flows passed; first app optional-bodyIds refusal and private preparation/audit failures are preserved. Source343/dist0 and emitted source0/dist224, browser globals0. Shared root/React depth stays with exact adapter preparation/hit module.

Actual production Native CUA: Material targetB -> MoveX -> RotateZ -> ScaleX (Y/Z unchanged) -> existing directionY=-1 -> whole UndoRedo -> genuine FIRST5336B/rev7/13c6594d710b4ffdb03cf2e89c594547fc4ec6ab48886eeeb32c2a679359bf75 -> physicalOpen/historyreset -> no-motion unchanged -> freshMoveX -> genuine SECOND5336B/rev8/efd52ba242190187b87723e2c084f691da2e304c20b300e6645c0026d1098222. Same779x531.5 CSS/1558x1063 backing Canvas/mount; background camera drag/Restore and narrow old Source Box3-mode physical regression passed. No responsive viewport checks. Native materials/original322B sources/TEN pins/camera/unselected poses preserved by actual emitted file qualification.

Evidence /Users/user/.barocss-ai/v3/render-editor-1443-native-gizmos/report.md; completion.json; immutable handoff-0c97b361.json SHA256555f4d1e970ca78bb056beccaab33c4e6b770993022aa9e79a1422da83620a9f (55 artifacts/77 compiled files); actual browser final.jpg and files. Local native completion only; sole Integration adoption/integrated validation not inferred. Body picking/highlight1095/1332, Light objects1445, generic graphics1183/nativeUVframe/topology/animation/loss/resources/fullRoot acceptance remain separate.

## Verified local adoption

Integration adoption f8a30694c299f47e49ec223fbb396382f7981c42 is independently confirmed: all16 native0c97b361 owned file blobs match exactly, and adoption is an ancestor of current local Root8acc6f43354abffdb58b7f9464a3373a80d0ad94. Adoption has a single parent705ea16d17d23492900b92b3ff1e19e07125ef01; the native branch ancestry is not claimed. Receipt /Users/user/.barocss-ai/v3/render-editor-1443-native-gizmos/actual-adoption-f8a30694.json. Dirty Render/kiosk is preserved. Status **merged; integration validation pending**. Original immutable author UI/source/emitted/file/first-failure evidence remains available without replay; this fixed-Git check adds no integrated GUI/globalRoot/picking/Light/general-renderer claim.
