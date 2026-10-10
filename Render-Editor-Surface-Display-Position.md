# Native Surface Display Position on Three Axes

Status: merged at1b8707a8; integration validation pending. Native740c998e execution remains separate. Parent #1048/#1099, over actual native-file import #1113. Owner selects ready order; no Planner approval gate.

## Actual source gap and public dependency

Current reusable mixed-react.tsx exposes Native Z through display.translate[2]. Asset settings already exposes Scene units / mm; do not duplicate that feature. Public mixed-session setDraftDisplay(display) already accepts all three translation components. Native #1113 merged6a04c2bfea969c438fa6453e98dd54881a414d0a and original complete-frame preparation/update/history/file are available. No Viewer1061/1075/precise picking, new AST writer or renderer is required.

Existing document semantics: original CAD XYZ/mm * positive mmToSceneUnit then display.translate in scene units. Each translation component finite in[-1000,1000]; actual transformed GPU coordinates must also satisfy current finite/±1000/zero-loss/geometry admission. Sphere source/camera/world-source authority remain separate.

## Functional and UX contract

- Reuse packages/barocss-render-editor and apps/render-editor only. Own mixed React Position XYZ controls, narrow component/session raw-field support only if needed, Help/manual and one scoped actual flow. Exact clean native/merged parent and final API/paths/commands frozen by primary before code.
- Replace the Z-only label with Position · scene units and named X/Y/Z fields. Scene units / mm remains the existing advanced setting. No rotation, nonuniform scale, gizmo, snapping, canvas picking, geometry kernel, provider/root/lock/manifest changes.
- Keep raw intermediate/invalid numeric input and focus. Invalid/empty/nonfinite/out-of-range axes must prevent Apply; do not silently coerce empty to0 or erase a partially typed minus. Freeze how this local field validity participates in existing draft/file/route/cancel actions; do not create a generic forms/transaction framework.
- Valid staging preserves other translation axes, conversion ratio, color/samples, camera, Sphere source and entire original native source/IDs/weights/knots/selectedSurface. No rendering while typing. Actual complete candidate updateFrame precedes accepted/history commit; one accepted translation edit is one history operation.
- Invalid field or real reached GPU refusal retains accepted document/history/frame and correction input. XYZ is authored DISPLAY placement, not native CAD coordinates or shape editing. Native source/reference association revision must follow existing actual semantics, not be changed just by display placement.
- Existing Undo/Redo, Save/fresh Open/re-edit restore XYZ through the existing original-source document codec. Unrelated drafts/import/candidate/disposal guards remain; no hidden auto-apply.
- Contextual Help topic Surface position binds the Position controls, original-mm versus scene-unit mapping, limits and correction path. Closing Help returns focus and preserves raw inputs. Main task panels show useful labels/units/actions/errors only; API/evidence/prototype prose stays in Help/manual/Wiki.

## One actual smoke and evidence

Use the current actual imported original Model with two Surfaces and retained Curve. Change X then Y independently; prior pixels remain during draft, actual Apply changes projected Surface placement while original native data/Sphere/camera/ratio stay exact. Edit Z and retain existing ratio behavior; Undo/Redo; genuine Save/fresh native-picker Open restores XYZ/fulloriginalsource/qualified selection, then re-edit.

Exercise partially typed negative/empty/bad/range input, cancel/discard/import/route transitions and a genuine reached candidate/GPU refusal, checking accepted history/live pixels/rawfocus. Keep field errors distinct from source diagnostics/presentation unavailable. Scope actual keyboard/focus checks to this same user workflow; no OS-wide IME claim or additional visual campaign.

Affected package/app build and ONE new source/API/file/actual permitted browser flow, proposed new apps/render-editor/surface-position-flow.mjs or a scoped existing driver extension. Primary records exact driver/host/compiled-map scope before code; proposed commands are not already executed. Preserve first failures. Native implementation/verified scope, exact local code merge, later current-provider integrated UI/file/recovery and full commercial validation/publication remain separate. No broad suites/readers/packed/parity/Review/old-producer replay or product publish.


Tracking: [#1122](https://github.com/barocss/barocss/issues/1122). UX: [Commercial Editor UI and UX Contract](Editor-Commercial-UX-Contract).

## Native completion and exact observed scope

[Native1122 receipt](https://github.com/barocss/barocss/issues/1122#issuecomment-6092205955): clean accepted parent `1713840d7d0b34239580dbcac29aab3635b79ee0` → child `740c998e87a0c8e8adc0b479ee078f5eb01a429b`, branchcodex/render-editor-surface-position-1122, attached managed worktree. Exactly7owned package/appfiles,1commit; no publicAPI/session/schema/provider/root/dependency edit. Older52047/52049/52051previews/nativefailures are preserved.

Private raw-text NativeSurfacePosition controls use existing setDraftDisplay. Invalid syntax/nonfinite drafts becomeNaN, finite out-of-range values staynumeric; existing dirty/preparation/Apply-and-continue guard refuses, in-panelApplydisabled. Rawtext/focus stays through otheraxis/source/import/Help changes; Discard/Open/history sync acceptednumbers. Axis-specific errors are separate from source/previewnotices. Position/XYZ/sceneunits stay in taskcontrols; conversion/nativeauthority/limits stay in collapsed/menuHelp/manual. No geometrycoordinates/sourceassociation revision change follows displayplacement.

First affectedpackagebuild0, appbuild0 and first actualsource/API/nativefile/ChromeGLflow0 atcleanchild; firstfailures:none. Bundle204source/0dist, fivepurecandidate refusals. Actual1771-byte1113file holds2Surfaces/Curve/rear. X.7Apply4 andY.4Apply5 independentlymoveSurfacepixels; Z-.3Apply6, Undo7/Redo8. Drafts do notrender. Rawminus/empty/bad/Infinity/1001/partialexponent retain8/livepixels/focus; physicalminuscorrection and SaveApplyrefusal/Cancel/Help/import/projectCancel/Discard/return preserve the correct raw/acceptedauthority. Axis1000passesfieldbounds thenreachestransformedmeshboundsrefusal, retaining8/frame/raw. Actualthirdbuffer allocation refusal atX-.9 retains8/fullpixels; Retry9 andY.6Apply10 succeed. Ratio.1/source/camera/Sphere/fullasset/source-revision1 remainexact. Genuine1780-byteSave10→freshnativepickerOpen→XYZrestore→X-.5Apply11→Save/coldpreparation retainsfull3objects/weights/native signedzero. Bothpageerrors[]. Actualnormal/coordinatefailure/retainedfailure screenshots were inspected inside this sameflow; ownedbrowser/serverclosed.

Immutable manifest `/Users/user/.barocss-ai/v3/render-editor-1122/handoff-740c998e.json` records7nativeblobs/log/file/imagehashes. Actualfiles/screens/receipt are under `render-editor-1122/evidence/first-native-flow/`. This is nativeactualsource/app proof plus emittedbuild, not compiledreader, globalgeometry/device/IME/recoverycertification. Newrawstrings are editingpresentation only; files continue the current numericdocumentformat. Whole1048multiassetViewer/1049appearance and plannedcommercialrename/duplicate/remove/assetreplacement remain separate scopes.

## Serial merged-code availability

Actual local merge `1b8707a887c29ca5bd007fe3e190f1f834aad78d` has parents `d22f62de08c12cf49dd2a7cb0f856098c09761c1` and immutable native `740c998e87a0c8e8adc0b479ee078f5eb01a429b`. Render Editor verified native ancestry and7/7exact child file identities. Status: **merged; integration validation pending**. This read-only check adds no new Root build/UI/file/recovery or compiled-reader flow. First native build/flow/source/file/field/history/refusal/Help receipts are retained. Third-buffer null is a controlled actual-WebGL createBuffer injection, not a natural device failure. Author checkout and52047/49/51/53previews remain preserved. Current1113+1122code is available for nextboundedwork; later integrated current-provider checks stay under1122/674. No1099restoration/globalgeometry/device/IME/rotation-scale-gizmo or full1048composition claim is inferred.
