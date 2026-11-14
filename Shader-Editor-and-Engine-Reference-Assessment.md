## 현재 우선순위와 이 문서의 읽는 기준 · 2026-10-11

아래의 고정 WebGL2 소스와 reference 비교는 당시 기준선으로 보존합니다. 현재 WebGPU-later 순서는 [#1512의 최우선 구현](https://github.com/barocss/barocss/issues/1512)과 [현재 WebGPU 계획](https://github.com/barocss/cad/wiki/GPU-WebGPU-First-Implementation-Plan)으로 대체됐습니다. 단일 Surface의 사람 조작 초기 WebGPU·명시적 WebGL2 화면과 실제 선택은 확인됐지만, 후속 업데이트·정량 비교·거부 유지·파일·lifecycle 결과는 남아 있습니다.

[#1507](https://github.com/barocss/barocss/issues/1507)의 두 담당자 assessment는 완료됐습니다. Internal workspace first는 추천이며 별도 제품 승인이나 구현 완료가 아닙니다. 다음 유한한 결정은 빠진 material preview/cancel 계약을 정하는 것입니다. Resource join의 보류와 현재 소스 채택 경계는 [Material 요구사항](https://github.com/barocss/cad/wiki/GPU-Material-Authoring-Requirements)을 따릅니다. 원래 reference/license·compiler 재사용·소유권 계약과 실패 기록은 변경하지 않습니다.

---

# Shader editor boundaries and reusable engine patterns

## Owner request and scope
On 2026-10-11 the human asked whether the current engine is WebGPU, allowed useful patterns from shader-effects-inc/shaders, and asked whether a Shader Editor should be separate from the design/render editor. Supported relay: 01a11fb1-73a6-70ca-8fde-642ed49db082. Existing GPU and Render Editor continue their selected Issues. This is bounded source-backed design preparation under #660/#1029, not creation of a new permanent Execute or product.

## Verified backend
Integration 50e7b50c12aa52621d367a2f267cc8b1041965ee and GPU native 17d04240bb1b7707976075c63d4f8be177074d88 use WebGL2. GPU renderer.ts:31 and primitive-scene-renderer.ts:224 obtain webgl2; compiler.ts:76 emits GLSL ES 3.00. Public exports contain no WebGPU selector/WGSL lowerer. Render Editor consumes public Viewer. GPU-Engine-Roadmap lists WebGPU as a later measured stage; #744/#779 closure is not backend implementation. These are fixed-source facts, not new hardware execution.

## Primary reference, fixed snapshot
Reference commit: [81fd4ece](https://github.com/shader-effects-inc/shaders/tree/81fd4ece5d493ca6c424a2af41f0e2c361ec8258). Correct paths include packages/core/:
- [uniformBridge.ts](https://github.com/shader-effects-inc/shaders/blob/81fd4ece5d493ca6c424a2af41f0e2c361ec8258/packages/core/src/gpu/uniformBridge.ts), blob05c6138f: separate raw values, GPU transforms and compileTime/compileTimeWhen. Candidate: explicit structural recompilation versus validated live uniform updates; preserve original values and convert once.
- [listProps.ts](https://github.com/shader-effects-inc/shaders/blob/81fd4ece5d493ca6c424a2af41f0e2c361ec8258/packages/core/src/utilities/listProps.ts), blob954e946e: fixed-capacity per-field arrays and live item count. Candidate: bounded existing directional-light lists. Its silent truncation/default coercion are not our admission policy; retain typed validation/refusal and current capacities.
- [pipelineCache.ts](https://github.com/shader-effects-inc/shaders/blob/81fd4ece5d493ca6c424a2af41f0e2c361ec8258/packages/core/src/gpu/pipelineCache.ts), blob1c87468b: active/pending composition and readiness before swap, bounded LRU and explicit disposal. Candidate: existing staged renderer updates, exact key/invalidation agreement and peak resource bounds. A 32-bit fingerprint alone is not proof of canonical equality.
- [core manifest](https://github.com/shader-effects-inc/shaders/blob/81fd4ece5d493ca6c424a2af41f0e2c361ec8258/packages/core/package.json) pins TypeGPU0.12.3 and exports telemetry. [MIT license](https://github.com/shader-effects-inc/shaders/blob/81fd4ece5d493ca6c424a2af41f0e2c361ec8258/LICENSE) requires retaining notice for copied substantial code.

The reference uses WebGPU. Patterns need our own WebGL2/provider compatibility contract before any port. UI editing metadata is not runtime validation. Preserve typed AST→IR/ranges/error/copy authority. Raw WGSL interpolation does not replace the AI-safe DSL. No wrapper/telemetry/dependency installation or proprietary service/editor copying follows from this assessment.

## Initial comparison for the Render Editor owner
| Decision | Internal Shader workspace/panel | Separate Shader Editor app |
|---|---|---|
| Shared engine | Reuse current material IR, parameter schema and preview lifecycle | Same shared provider; no renderer/compiler fork |
| User context | Keep selected scene object and apply material in context | Require explicit preview target and later assignment/import |
| Data and files | Separate shader asset editing session from scene transaction; references explicit | Portable shader asset file/version and cross-app assignment required |
| Useful first scope | Source→diagnostic→staged preview→parameter edit→Apply→Save/freshOpen | Same flow plus independent project/open/export/navigation |
| Split condition | Fits current object/material authoring without growing host complexity | Independent asset/project lifecycle, substantial authoring tools or users need a standalone product |

Initial proposal: reuse a pure shader session/controller and preview components, begin design with an internal workspace boundary, and preserve an app-independent asset contract. This is a proposal, not a chosen implementation. Scene manipulation belongs to Render Editor; shader source/parameters/diagnostics belong to shader authoring; GPU owns compile/lower/render/device resource authority.

## Required owner outputs
GPU records actual current backend/plan and a small nonduplicate pattern applicability map against #1184/#1243/resource and material work. Identify exact API/resource/validation gaps and one useful candidate only when source warrants it. No forced FIFO or blanket migration.
Render Editor compares both placements, shared modules/assets, scene versus shader boundaries, minimum user flow and concrete split criteria in its existing roadmap and tracked child. Current #1501/#1506 continue.
Native completion, exact adoption, current integration validation, consumer use and publication remain separate. All129 CAD requirements, four owner-paused non3D roles, #801/#629 and release/user-state constraints remain. No new permanent Work, schedule, backend rewrite or broad campaign.


## GPU owner response — #1507

GPU read the canonical owner-authorized request and primary three-file snapshot81fd4ece. [[GPU-Shader-Reference-Applicability]] maps exact blobs to existing Material/uniform,1184texture,1243lighting and transactional resource contracts. Current backend is WebGL2/GLSLES3.00; no WebGPU implementation or TypeGPU migration. Structural-source/layout versus admitted livevalues, explicit capacity/count and presentation-before-commit are useful boundaries. Silenttruncation/defaultcoercion,32bithash equality and caller readiness as frameevidence are not selected. No cache/dependency/telemetry code added. New actualfixedtexture/numericUV control plus refusedsampler/sample source selects boundedchild1508 under1184, with exact typedIR/text beforecode. FIRST affectedbuild0; source/filecold proof pending, graphics/consumer/publication separate. No forced RenderEditor placement or execution order follows.


---

## Render Editor owner conclusion — source-backed design only

# Shader authoring placement assessment — #1507

Recommendation: design an internal Shader workspace first. Keep the material asset and pure authoring logic independent of the host application. A separate Shader Editor remains a later product choice. This assessment creates no new app, package, renderer or backend. It does not change current implementation order.

Fixed editor snapshot: 1feed250f1eb328d86272403a0aa201aebd74456. Fixed integrated backend snapshot:01abac9763bd81b65405a3c3e872168408998cd6. Read-only backend-audit.json confirms actual WebGL2 context creation and GLSL ES3.00 in the current source paths. The GPU public index exposes no WebGPU/WGSL names. This is source evidence; no new runtime/backend certification ran.

## Placement comparison

| Concern | Internal Shader workspace | Separate Shader Editor app |
|---|---|---|
| Main task | Edit the selected object's material in its scene | Author reusable material assets independently |
| Preview target | Reuse the qualified current native body, camera and light context | Require an explicit supported preview geometry/camera/light profile |
| Source and parameters | Shared pure session/controller, diagnostic and field components | Same components; no compiler or renderer fork |
| Apply | One Native scene transaction; preserve geometry, other materials and authored camera | Apply to the shader asset's own session; scene assignment is a separate action |
| Save | Full scene and portable material asset are distinct formats and user actions | Save the portable material asset; it cannot imply a saved scene or geometry |
| Drafts and focus | Target changes must guard the shader draft; preserve Canvas/session while changing workspace | Own project navigation/draft guard; explicit cross-app assignment and conflict policy |
| Immediate cost | Extend existing host and define a material-preview token/asset-assignment boundary | Also add independent preview selection, app navigation/project lifecycle and cross-app assignment |

Scene manipulation belongs to Render Editor: object identity, selection, camera, transforms, original native assets, material targets and scene history/files. Shader authoring owns source text, parameter drafts, diagnostics and portable material assets. GPU owns typed compile/lower/admission, programs, uniform uploads and device resource lifetime. Viewer owns its actual qualified source/display/presentation context. UI declarations or field metadata never override runtime validation.

## Minimum planned workflow

1. Open the selected body's material or a portable material asset in an owned authoring session. Record the real target identity and revision. Do not create a hidden second scene owner.
2. Edit source. Keep exact raw text and field drafts. Show parser/type/range diagnostics from the real public preparation path. Invalid input retains prior applied data and frame.
3. Prepare a candidate. CPU preparation and a linear RGB sample are separate from a rendered preview. A future explicit staged-preview token must display the qualified candidate without accepting scene authorship or creating a history entry. Cancel restores the prior frame; stale target, loss or refusal retains corrective text.
4. Edit supported parameters through the same preparation and preview path. Structural source changes and uniform-only changes must use the provider's actual distinction; editor metadata is not permission to skip validation or claim live upload support.
5. Apply once. Require the captured target/source/revision and real presentation owner to remain current. Display acceptance and one authored transaction must agree. Scene target change, failure and unavailable presentation must have explicit behavior.
6. Save the complete portable material asset or full native scene through its own codec. Physical fresh Open validates it, restores source and values, and permits a new edit and second Save. Do not persist generated GLSL, GPU buffers, local camera navigation or preview tokens as authored source.

Existing accepted-only material Preview and prepareDraft do not prove the planned uncommitted material-preview lifecycle. The current Native pose-preview token is not a shader-preview token. Existing material-only material.html is a consumer route with bundled reference geometry; it is not yet an independent shader-project product or arbitrary preview-target assignment system.

## Existing source-backed reuse map

All editor paths below refer to the fixed1feed250 snapshot. The detailed line references and limits are retained in shader-boundary-editor-audit.md.

| Existing path or API | Responsibility |
|---|---|
| packages/barocss-render-editor/src/material-document.ts: RenderMaterialDocument, prepare/parse/serialize | Portable original source and numeric overrides; complete validated eight-field opaque asset |
| material-session.ts: createRenderMaterialSession | Pure raw drafts, diagnostics, accepted sample, generation-bound candidate, material history and lifetime |
| material-controller.ts: createRenderMaterialController | Caller-owned synchronous presentation admission before CPU commit; no Canvas ownership or temporary preview API |
| material-editor.tsx: MaterialEditor | Shared Source, inline scalar parameter rows, diagnostics, Apply/Discard and accepted CPU sample; rows are not a separately exported component |
| packages/barocss-gpu/src/mesh-material.ts: compileMeshMaterial, validateMeshMaterialIR, lowerMeshMaterial | Typed DSL, real range/IR validation and GLSL lowering |
| apps/render-editor/src/material-preview.tsx | Persistent host-owned Canvas/Viewer, camera, appearance epoch and disposal; not an independent pure library component |
| apps/render-editor/src/native-scene-host.ts: materialSession facade | Shader drafts compose with transform/light drafts in one whole Native scene transaction |
| packages/barocss-render-editor/src/native-scene-appearance.ts and native-scene-appearance-commit.ts | Complete original Native source/material/frame qualification and scene acceptance |

Keep the Native facade authority explicit. Its prepareOpen parses a whole Native scene. Its history and Discard operate on the whole scene. markSaved marks scene saved state; dispose disposes the host. Closing a Shader panel must not dispose this facade. A portable material-only export must use the material codec and its own saved-state policy; it must not mark the scene saved through the facade. Do not reattach a standalone controller to auto-commit the same Native target.

Current portable material limits are Source65536 UTF-8 bytes/code units, file262144 UTF-8 bytes and16 supplied overrides. Current controls are declared float fields; accepted values reject nonfinite/range/unknown entries. Source text, omitted overrides and numeric negative zero remain authored data. Material history is bounded64 entries/4MiB; Native full files are2MiB with64-entry/16MiB scene history. Native surfaceMaterials embed target plus complete material; they have no external shader-library URI resolver. The proposed workspace and separate app must retain these distinctions until an explicit new profile is implemented.

## Concrete split criteria

Choose a separate app when shader users need an independent asset/project library and navigation, multiple independent preview targets, shader-specific tools that dominate the scene editor, or asset sharing/assignment outside a selected scene. Before a split, qualify the portable asset version/profile, shared pure session/controller and preview adapter, explicit scene-assignment/conflict API, independent Save/Open/re-edit, and resource/failure/disposal behavior. Keep one compiler and one provider contract. A request for more panel space or syntax editing alone does not require a new app.

## Provider and file limits

The current opaque material asset stores original shader source and uniform values; it does not carry a scene, geometry, camera, light catalog, texture bytes or renderer resources. Native scenes embed materials with actual source-qualified targets. Advanced UV/texture/vector/language/light stages must use their own qualified provider profiles; CPU catalog/IR availability and a backend build are not rendered-consumer acceptance. Generic mesh, animation and the original denied graphics targets remain separate. No legacy binding casts, alternate proof target or raw WGSL/GLSL string interpolation is introduced.

Concrete next action: freeze the missing bounded material-preview/cancel host protocol under1049/1029 before promising the requested pre-Apply rendered-preview sequence. Reuse the current qualified opaque Native Surface and actual whole Viewer presentation. Capture target/source/revision/raw/camera/appearance owner; require unchanged CPU/history during preview, explicit restoration/refusal on Cancel and one authored Apply. An internal workspace can separately arrange existing controls while honestly showing accepted-only preview. Portable asset copy assignment/export is a distinct later child; it must never reuse whole-scene facade Open/markSaved as a material file authority. Keep the broader1507 GPU reference/cache assessment open for its owner.

This is a design recommendation and dependency map. Native1501 is merged with integrated validation pending. Native1506 is complete and actually adopted atd1a52b89b615c8e0e1acb4038ae12de838477510 with six exact native blobs/path delta verified. Integrated screen/file/recovery and broader acceptance remain separate. No product implementation, build, GUI, dependency installation, proprietary service, telemetry copy, publication or release follows from this design assessment.
\nOwner output read acknowledgement: Render Editor inspected1507 and the published reference assessment, completed fixed-source editor/UX audits and current backend source inspection. This records author read, not a claim that the relay sender read a response. Only canonical Issue/Wiki records follow; no reply to the relay is sent.\n
Detailed independent audits: /Users/user/.barocss-ai/v3/render-editor-shader-placement/shader-boundary-editor-audit.md and shader-boundary-ux-audit.md. Backend source receipt: backend-audit.json. No build or GUI for this assessment.
