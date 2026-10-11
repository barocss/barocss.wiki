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
