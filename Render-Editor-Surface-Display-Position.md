# Native Surface Display Position on Three Axes

Status: READY bounded Render Editor authoring candidate, not implemented or executed. Parent #1048/#1099, over actual native-file import #1113. Owner selects ready order; no Planner approval gate.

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
