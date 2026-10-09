# Native Source Import in the Render Editor

Status: READY bounded child of #1048; no implementation or execution claim. Owner: Execute Render Editor. Commercial editor UX and source authority follow [Editor Commercial UX Contract](Editor-Commercial-UX-Contract).

## User result and real dependencies

Import one genuine original Source0 CAD text file, inspect its complete object inventory, explicitly choose a Surface, stage it and Apply it to the existing mixed scene. Save, fresh Open and re-edit preserve the entire original source and selected qualified reference.

Actual #1099 is locally merged at04613b328e01d0efe802cac56de2d791f424361c; its native09b02f44 actual Chrome/file proof is retained separately. Current public compileCadModel(source,{sourceVersion:0}), prepareRenderMixedDocument, mixed-session source/reference drafts, controller Apply/Open and public GPU updateFrame are available. This direct one-Sphere/one-Surface route does not require Viewer1061/1075 or denied GPU1095 picking. Full #1048 multi-asset Viewer composition and #1049 appearance remain distinct later work.

## Frozen functional boundary

- Own only packages/barocss-render-editor/** and apps/render-editor/**. Proposed new pure native-source-import.ts/types/root export and app native picker/Surface selector/Help/one focused flow; primary records exact names/paths and clean merged parent before code.
- Pure module accepts source text and returns copied original source, actual model identity and complete ordered native object/Surface inventory through actual CAD compile. No browser transport, duplicate parser/kernel, supplied fake model, source truncation, first-object auto-selection or geometry reorientation.
- Retain all Curves/unselected Surfaces, original IDs, weights, knots, domains, comments/whitespace and signed-zero spellings. Source/schemaVersion0; source UTF8/codeunits<=65536; existing document<=524288 and samples2..17 each axis remain unchanged. Actual selected profile/qualification is finally admitted by prepareRenderMixedDocument.
- The host owns file size/read/decode/cancel/stale-generation handling. Inventory and explicit selection precede staging. A canceled read/selection does not change accepted or pending data. A late read after newer edit/Open/route/import refuses; preserve unrelated drafts and explicitly resolve replacement of an existing native draft.
- Stage source and model/Surface reference consistently. Use existing complete candidate/updateFrame then accepted/history commit; do not render during typing/selection or partially accept source alone. Actual refusal keeps authored/history/live viewport state under the existing controller protocol. No v0/v1 format weakening.
- New task copy is Import CAD source, Surface, Use Surface, Cancel, Apply and short actionable errors. Contextual Help explains the admitted source/profile/units/selection and returns focus without discarding drafts. File/API/revision/evidence explanations stay in Help/manual/Wiki.
- No new viewport, picking, per-asset gizmo, AST writer, native Boolean admission, native geometry kernel, root/lock/dependency change or external CAD runtime.

## One observable flow

Use a genuine original file with two distinct Surfaces and one retained Curve. Import -> explicitly select second Surface -> Apply -> change explicit selection -> Apply -> genuine Save -> fresh session/native picker Open -> exact original source/full inventory/selected ref -> re-edit and Save. Wrong source/no Surface/foreign selector/oversize/stale read/cancel and genuine reached preparation/display refusal preserve the correct accepted/draft/file state. Keep original source/model/unit bits and visible selected-only behavior distinct. Observe concise normal/failure UI and Help/focus in this same flow.

Affected package build and app build, proposed new node apps/render-editor/native-source-import-flow.mjs for one actual public API/file/browser flow. The author freezes exact command/host/evidence and compiled map scope before code; don't claim the proposed driver already exists. Preserve first failures. Native checkpoint, exact merge, later current-provider integrated screen/file/recovery and full commercial validation remain separate. No broad suites/readers/packed/parity/Review or publication. Module selects its own ready order; this is not a Planner approval gate.


## Tracked execution candidate

[Issue #1113](https://github.com/barocss/barocss/issues/1113) was created after this Wiki contract was published at0694c64199a35de5d296c527d0b5ba9d3cf23d38. Exact scope/dependencies/observable flow are in the Issue. One handoff to the existing responsible Execute is recorded; implementation and target completion are not inferred from creation.
