> **2026-10-17 Rendering priority correction:** [Rendering Studio roadmap](Rendering-Studio-Roadmap) is the current product sequence. [Its Issue/Wiki index](Rendering-Studio-Backlog-Index) separates new Editor work from103 historical Render Editor Issues. Rendering feature delivery leads the Studio queue; completed data handoffs do not complete the Editor. Current next feature: [#2113 authored lights](https://github.com/barocss/barocss/issues/2113). Earlier planning status below is historical where superseded by current routing and receipts.

> **2026-10-17 startup routing:** The owner has now authorized dedicated Studio Execute chats. Rendering starts the first working-product increment; other products start their independent contracts and bounded work. [Dedicated roles, IDs, ownership and dependency rules](Studio-Execute-Operations). Current execution scope and receipts are in the linked Issues. The earlier planning baseline below is retained.

# Four Studio product roadmap

Status: **PLANNING ONLY — IMPLEMENTATION NOT STARTED**. Recorded on 2026-10-17 KST.

Baseline: remote `develop` at `7bd82291afe9fedaedd7b92b940623604209ec70`. This is a source review. No new build, browser, GPU, file-dialog, or Physics test ran. Existing test files and old receipts do not prove acceptance at this head.

The owner requires a new **Rendering Editor**. Do not extend, copy, restore, or rename the legacy Render Editor. Reuse only qualified engine APIs and data contracts. CAD Studio has another owner. Its app, Render workspace, modeling tools, and history are outside this plan. No deletion occurs in this planning task.

## Decision and scope

Rendering Studio, Game Studio, World Studio, and Virtual Studio are four product targets. They share engines and asset contracts. Each product has its own document and user workflow. This plan does not authorize execution, assign an existing lane, change the Integration queue, or mark an issue `v3:ready`.

The old `apps/render-editor` and `packages/barocss-render-editor` are absent from this baseline. The CAD handover records their earlier removal [E1]. Do not schedule a second deletion of absent files. At future startup, inventory any surviving docs, routes, scripts, tests, and package references. Remove active legacy product references only within an explicit implementation contract. Retain history and original user files. CAD Studio's current Render workspace is not that legacy app.

Proposed host paths are `apps/rendering-editor`, `apps/game-studio`, `apps/world-studio`, and `apps/virtual-studio`. These paths do not exist at the baseline and are not created now. Do not create four new engine packages. Extract shared code only after a second real consumer proves the need. Shared root, workspace, lock, and public API changes remain with their existing owners.

## Product goals and priority

| Product | User outcome | First deliverable | Priority | Product boundary |
|---|---|---|---|---|
| Rendering Studio / new Rendering Editor | Turn a CAD model into a saved visual scene and a still image | CAD import, selection, placement, material, light, camera, Save/Open, PNG | P0 / 10 | No CAD modeling. No reuse of the legacy Editor. Offline path tracing and video rendering are later decisions. |
| World Studio | Compose a reusable space from referenced assets | Hierarchy, instances, groups, placement, visibility, environment, bookmarks, Save/Open | P1 / 20 | Own spatial content. Do not own game rules or duplicate the renderer. Terrain generation and streaming are later gates. |
| Game Studio | Build and run one small interactive scene | Input, explicit behavior rules, Play/Pause/Step/Reset, a bounded interaction | P1 / 30 | Own rules and runtime state. Do not claim general Physics, AI, multiplayer, or console export. |
| Virtual Studio | Assemble a navigable or directed virtual experience from a World and optional Game behavior | Desktop walkthrough, viewpoints, one camera sequence, start/stop/reset, saved experience | P2 / 40 | Working product definition. XR, avatars, presence, and live production are undecided. This plan makes no WebXR or multiplayer commitment. |

Priority numbers apply only to this proposed product portfolio. They do not override global engine priorities or the active Integration queue.

The World/Game order is a proposed delivery order. Game can use a small saved scene after M2. It does not need World streaming or completion of all World tools. Virtual needs a stable World asset contract. It needs Game runtime only when an experience uses behavior.

## Current source evidence

| Ref | Verified source fact | Source |
|---|---|---|
| E1 | Legacy CAD/Render editors were folded into CAD Studio and removed. | [apps/cad-studio/handover/README.md:144–145](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/apps/cad-studio/handover/README.md#L144) |
| E2 | The current core is WebGPU. It exposes camera, materials, lights, texture, instancing, picking, and device recovery. Old mount renderers were removed. | [packages/barocss-gpu/README.md:10–74](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-gpu/README.md#L10) |
| E3 | The native Viewer uses the same GPU core. Controls, clear, and disposal have separate ownership rules. | [packages/barocss-viewer/README.md:3–57](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-viewer/README.md#L3) |
| E4 | CAD document display bindings retain document, asset, body, source, and geometry identity. The default selected-body profile is bounded. | [packages/barocss-cad-interop/src/document.ts:18–59](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-cad-interop/src/document.ts#L18) |
| E5 | The native CAD document profile is direct geometry. Its feature and constraint arrays are empty in that profile. | [packages/barocss-cad/src/cad-document.ts:18–50](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-cad/src/cad-document.ts#L18) |
| E6 | CAD Studio uses `barocss-cad-model`, schema 1, mm, feature nodes, outputs, and optional render data. This is a different schema from E5. | [apps/cad-studio/src/engine/doc.ts:68–84](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/apps/cad-studio/src/engine/doc.ts#L68) |
| E7 | CAD Studio render data declares Z-up. Props scene data is Y-up. | [apps/cad-studio/src/engine/render.ts:1–42](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/apps/cad-studio/src/engine/render.ts#L1) |
| E8 | GLB is derived preview data. It does not retain editable native CAD authority. | [packages/barocss-cad-interop/src/document-glb.ts:11–78](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-cad-interop/src/document-glb.ts#L11) |
| E9 | Physics is a bounded fixed-step service. Display geometry and collision proxies are separate. | [packages/barocss-physics/README.md:3–16](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-physics/README.md#L3) |
| E10 | The public capsule controller has a 32-box, 240-step profile at 1/120 s. It is not an unrestricted game controller. | [packages/barocss-physics/README.md:164–194](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-physics/README.md#L164) |
| E11 | EngineScene data defines hierarchy and transforms. This data contract is not a complete Studio project format. | [packages/barocss-gpu/src/engine-scene.ts:22–51](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-gpu/src/engine-scene.ts#L22) |
| E12 | Viewer has document/appearance staging. Rendering authored file Open is a separate host obligation. | [packages/barocss-viewer/README.md:825–904](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-viewer/README.md#L825) |
| E13 | Current GPU exports include bounded clip sampling. No independent Motion package is present in this baseline's package tree. | [packages/barocss-gpu/src/index.ts:64–110](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-gpu/src/index.ts#L64) |
| E14 | `@barocss/render` is a profile-form renderer. It is not the 3D Rendering engine. | [packages/barocss-render/README.md:3–6](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-render/README.md#L3) |
| E15 | CAD Studio uses a Z-up GPU host. A Viewer import must declare its basis explicitly. | [apps/cad-studio/src/viewport/gpuRenderer.ts:1–54](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/apps/cad-studio/src/viewport/gpuRenderer.ts#L1) |
| E16 | PreviewPacket is approximate display data in mm, right-handed Y-up, with CCW triangles. | [packages/barocss-cad-interop/src/packet.ts:1–14](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-cad-interop/src/packet.ts#L1) |
| E17 | A Viewer example file codec is example-owned. It is not a global Rendering project codec. | [packages/barocss-viewer/README.md:987–995](https://github.com/barocss/barocss/blob/7bd82291afe9fedaedd7b92b940623604209ec70/packages/barocss-viewer/README.md#L987) |

The four new Studio apps were not found in the pinned app tree. Their product capabilities below are proposals. Old Issues #1029, #1048, #1049, #1050, and #1236 describe earlier contracts. They are history and requirement inputs, not current API availability. Engine issue headings can also predate E2. Recheck source and current receipts before any future dependency decision.

## Shared capabilities

| Capability | Shared contract | Product use | Initial owner boundary |
|---|---|---|---|
| GPU and camera | One core per canvas, explicit update, picking, resize, errors, dispose, lost-device recovery | All four products | GPU owns the backend. Apps own controls and workflow. E2/E3. |
| CAD input and assets | Immutable source, asset ID, source digest/revision, body/instance ID, import profile, units, basis, bounds | Rendering first; others consume its assets | CAD owner owns evaluation. Interop owns admitted conversion. E4–E8/E16. |
| Scene content | Versioned asset references, instances, hierarchy, transforms, materials, lights, cameras | All four | Common contract first. Product extensions remain separate. E11/E12. |
| Editing | Selection, inspector, commands, Undo/Redo, unsaved-state guard, keyboard focus, cancel | All four editors | Design together. Do not copy legacy Editor controllers. |
| Files | Validate → stage → accept; asset manifest; missing/stale diagnostics; explicit refresh; Save/Open | All four | No silent CAD or legacy-file conversion. E6/E12/E17. |
| Runtime | Host clock, bounded clips, explicit input, edit/run separation, reset, collision proxy declaration | Game; Virtual when needed | GPU/Physics own supported services. Apps own runtime. E9/E10/E13. |
| Evidence | Exact source head, fixture, command/flow, result, first failure, limits | All four | Track source availability, software checks, real browser checks, and release separately. |

No universal scene codec is declared implemented. M1 must decide the common asset/scene envelope and which data belongs only to a product. A GPU buffer, a CAD feature graph, a collision proxy, and a Rendering project are different records.

## Dependency graph

```mermaid
flowchart TD
  CAD[CAD owner: model and source revision] --> C[M1: asset and CAD-to-Rendering contract]
  GPU[Current GPU / Viewer / Interop] --> C
  C --> R[M2: new Rendering Editor core]
  R --> W[M3: World authoring]
  R --> G[M4: Game interaction]
  PHY[Qualified Physics profile or explicit no-Physics interaction] --> G
  W --> V[M5: Virtual experience]
  G -. optional behavior .-> V
  R --> V
```

A geometry replacement must not reset an unrelated camera, material, or gameplay rule. All products pin source revisions. A source update is an explicit candidate operation with remap diagnostics and Undo support. A deleted body produces a broken binding, not an automatic match by display name.

## Milestones and exit criteria

These are ordered gates, not calendar promises. No staffing or duration has been approved. Freeze estimates after M1 identifies schema and provider gaps.

| Gate | Priority | Entry | Deliverable and measurable exit |
|---|---|---|---|
| M0 — this planning task | P0 | Latest remote `develop` read | Six Wiki pages and six linked planning Issues; source SHA, scope, assumptions, dependencies, and checks recorded. No code started. |
| M1 — first future step: CAD → Rendering | P0 / 5 | Separate execution authorization; CAD owner identifies supported output | Approve a versioned contract for one CAD Studio model plus a separate native Surface fixture. Define source/identity/revision/unit/basis/remap/error/files and budget fields. Specify every step in the first browser scenario. Do not imply the two CAD schemas are interchangeable. |
| M2 — new Rendering Editor core | P0 / 10 | M1 frozen; actual public providers available | One CAD model → scene → select/place → material/light/camera → Undo/Redo → Save → fresh Open → re-edit → PNG. Invalid input retains accepted source, scene, and file. Real GPU/pointer/focus/resize/dispose checks have named results. Legacy active references are resolved; CAD Studio is unchanged. |
| M3 — World composition | P1 / 20 | M1 references and M2 scene/file rules | A test space uses 3 assets and 10 instances, hierarchy/group edits, hide/show, a view bookmark, shared material, and explicit asset refresh. Save/Open preserves IDs and transforms. A missing asset keeps other content. These are test fixtures, not capacity claims. |
| M4 — Game interaction | P1 / 30 | M2 scene; chosen behavior/input contract | One scene supports input, one trigger/action rule, and a visible success state. Play does not alter authored state. Pause/Step/Reset and fresh Open restore the specified initial state. If Physics is used, only an admitted profile and run length can pass. A controller run beyond 240 steps needs a new gate. |
| M5 — Virtual experience | P2 / 40 | World references; optional Game behavior; definition confirmed | Load one World with pinned assets, use 2 named viewpoints, run one camera sequence and one optional interaction, stop/reset, Save/Open. Desktop access, keyboard focus, missing dependency, and runtime cleanup pass. XR remains separate. |
| M6 — combined acceptance and release decision | P2 | Relevant product gates pass | Refresh one CAD asset and inspect its Rendering, World, Game, and Virtual consumers. Record retained bindings or explicit breakage. Check exact integrated heads, actual files, device recovery, and cleanup. Link #674/#1254 acceptance debt. Publication and release require their own decision. |

## First future workflow

1. CAD owner supplies a supported `barocss-cad-model` fixture and its output manifest. Rendering reads it without mutating CAD Studio.
2. Determine whether public CAD evaluation can produce the required display payload. If a CAD-only app helper is required, record a public adapter gap with the CAD owner. Do not import CAD Studio UI or copy its mesh/controller code.
3. Import a native direct-geometry document through its separate qualified route. Declare its supported body count. Never treat it as the feature-model schema.
4. Place both asset types in a new Rendering project. Show their source revision, import profile, and conversion. Preserve original source bytes or an explicit immutable source reference.
5. Edit appearance and camera. Save and open a new file. Update the CAD source through explicit refresh and inspect matched, changed, missing, and rejected bindings.

The detailed contract is in [CAD-to-Rendering-Connection-Plan](https://github.com/barocss/barocss/wiki/CAD-to-Rendering-Connection-Plan). Product plans: [Rendering-Studio-Roadmap](https://github.com/barocss/barocss/wiki/Rendering-Studio-Roadmap), [World-Studio-Roadmap](https://github.com/barocss/barocss/wiki/World-Studio-Roadmap), [Game-Studio-Roadmap](https://github.com/barocss/barocss/wiki/Game-Studio-Roadmap), [Virtual-Studio-Roadmap](https://github.com/barocss/barocss/wiki/Virtual-Studio-Roadmap).

## Risks and required decisions

- Two CAD schemas: select the producer format with the CAD owner. Keep each import profile explicit. E5/E6.
- Axis or scale applied twice: document one matrix and one scale; test an asymmetric model with known dimensions and placement. E7/E15/E16.
- Unstable topology IDs: use revision-bound mappings; show unresolved targets. Do not guarantee stable face identity across every feature edit.
- Legacy code returns through convenience imports: prohibit imports from absent legacy Editor packages and CAD Studio app internals. Reuse E2/E3/E4 only through their public entries.
- Physics overclaim: choose a supported case or use a non-Physics interaction. Stable stacking, arbitrary terrain, long runs, and exact CAD collision need separate evidence. E9/E10 and existing #1572.
- Premature World scope: terrain, chunk streaming, LOD, large coordinates, networking, and collaboration stay later until a bounded consumer and budget exist.
- Ambiguous Virtual scope: confirm desktop walkthrough/directed-experience scope before M5. XR/live production require separate requirements.
- Old roadmap automation: all new Issues are planning only. No `v3:ready`, assignment, dispatch, build, or deletion follows from publication.

## Verification and record rules

For M0, check source links against the pinned Git objects. Read all six remote Issues and Wiki files after writing. Check both directions of parent/child links. Confirm no product-source diff. Do not run product tests for these documentation changes.

For future implementation, each Issue must freeze exact paths, APIs, support limits, input fixtures, budgets, and a reproducible verify block. Record actual output files, real pointer/keyboard flow, GPU errors, failure retention, and resource/device lifecycle separately from software tests. A closed legacy Issue or a merged commit is not a current product acceptance result.

## Issue index

<!-- STUDIO_ISSUE_INDEX -->
- [#2096 — plan(studios): roadmap for Rendering, Game, World and Virtual products](https://github.com/barocss/barocss/issues/2096)
- [#2097 — plan(rendering): define the CAD model connection before a new Editor](https://github.com/barocss/barocss/issues/2097)
- [#2098 — plan(rendering): build a new Rendering Editor and retire the legacy direction](https://github.com/barocss/barocss/issues/2098)
- [#2099 — plan(world): define source-linked spatial authoring milestones](https://github.com/barocss/barocss/issues/2099)
- [#2100 — plan(game): define bounded interactive authoring and play milestones](https://github.com/barocss/barocss/issues/2100)
- [#2101 — plan(virtual): define desktop experience and directed-view milestones](https://github.com/barocss/barocss/issues/2101)
<!-- /STUDIO_ISSUE_INDEX -->
