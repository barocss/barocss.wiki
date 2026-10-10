# Render Editor selected Source1 object duplication

## Planned product increment

Parent [editor plan #1029](https://github.com/barocss/barocss/issues/1029) and [library family #660](https://github.com/barocss/barocss/issues/660). The current source-object tools inspect/add/edit/remove supported objects but cannot duplicate one selected object. #1153 duplicates a mixed workspace/document identity, not an object. All-state duplicate-object/clone-scene/render-editor title searches found no matching leaf. This candidate does not interrupt active #1306 direct handles or assign global order.

At inspected local ee87676c7b08e675dcbe426e9fc9ca9b72ff0939, public `inspectRenderSceneObjects`, `addRenderSceneObjectSource` and `editRenderSceneObjectSource` use own `compileGpu` Source1 AST/SDF results. Supported kinds are sphere, box, cylinder, capsule, rounded-box and torus. Existing app/session draft Apply, actual presenter admission, history and source files provide the transaction. No Source2 backend or #1095 pixel-picking provider is needed to choose the already selected object.

## Functional scope

Provide a public source helper, proposed `duplicateRenderSceneObjectSource(source, objectId, newId): string`, and a concise Duplicate selected action. The owner freezes the actual API/types/errors before implementation. Create one fresh1..48 ASCII object ID under existing32object/64KiB source budgets. Preserve all original source rules/comments/IDs/object order and effective original semantics. The new object's actual kind, effective position/Euler rotation/color and kind-specific size/radius/height/endpoints are copied through explicit ID overrides so type-level cascade cannot silently change the copy.

The unchanged writer's numerical spelling/zero policy must be explicit. Preserve original signed-zero text; do not promise that a newly serialized copy preserves every original numeric spelling/bit unless its actual compiler/writer proves it. Original animation tracks/references remain untouched; the new object gets no implicitly copied track. A later animation-copy contract is distinct. No native CAD Model copy, mesh/GLB copy, shared object alias, implicit placement shift, mixed-document/schema expansion or unsupported Source2 profile.

Duplication stages draft source only. Select the copy only after complete actual Apply succeeds; retain accepted frame/source/history on compilation or presenter refusal/cancel/stale failure. Keep existing hidden raw/key/transform/playback/file-decision/capture/disposal guards. An explicit later native edit moves or sizes the copy. Undo/Redo and genuine Save/Open preserve distinct original/new IDs. Use concise task labels and contextual Help, not an API lesson in the product UI.

## Owner and before-code freeze

Execute Render Editor owns `packages/barocss-render-editor/**` and `apps/render-editor/**`. Expected source-object helper/public barrel, React action/app glue as needed, one dedicated source/API/file flow and README. Preserve active #1306 exact native/shared-file ownership; source work may proceed only with disjoint claims or after current writers stop. Up to three bounded helpers, primary exact composition. GPU kernel/shared/root/lock/dependencies remain untouched; Integration is sole serial integrator.

Before code: freeze clean immutable parent, exact allowed paths, compiler/request/error/ID/budget/cascade/new-copy numeric and animation contracts and literal affected build plus one actual flow. Existing source services are available; duplicate function/UI is PLANNED. Owner chooses ready order. No Planner permission or hardware/picking prerequisite is invented for implementation. Actual graphics proof still requires the original authorized native target; preserve any actual policy denial rather than trying an alternate target.

## Observable prototype checkpoint

Affected `pnpm --filter @barocss/render-editor build:library` and `pnpm --filter @barocss/render-editor-app build`, then one original default desktop Source1 flow from a clean child: select an asymmetric rotated Box with type cascade/comment/original -0; Duplicate freshID stays an unrendered draft; move the copy explicitly and Apply, observe both contributions and unchanged original; edit only copy size/color; Undo/Redo; genuine Save/fresh picker Open/re-edit/save. Pure public-source controls cover six kinds, cascade, unrelated originals and animation refs, collision/count/source budgets and accessor/malformed refusal. No new renderer, alternate GPU-policy target, full suite, gallery or packed compatibility campaign.

Native completion/adoption/current #1254/#674 acceptance/registry publication remain distinct. No product push/PR/npm/deploy/release.

